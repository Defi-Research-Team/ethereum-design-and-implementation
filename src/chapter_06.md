# Merkle Patricia Trie

In the previous chapter, we introduced two data structures: the Merkle Tree and the Patricia Trie. The Merkle Tree compresses the integrity of a large amount of data into a fixed-size root hash, supporting efficient verification of any individual piece of data. The Patricia Trie achieves prefix compression through the combination of three node types — Branch, Extension, and Leaf — supporting efficient key-value lookup, insertion, and deletion. Ethereum combines the two, designing the Merkle Patricia Trie (MPT) to simultaneously satisfy the needs of fast account data lookup and cryptographic verification of query results.

The previous chapter covered the three node types of the Patricia Trie, path splitting and merging mechanisms, and the recursive implementation of Get/Update/Delete operations in detail. This chapter builds on that foundation to explore the design and implementation unique to MPT: starting from MPT data storage and node referencing, then progressively covering lazy loading, proof generation, and other core topics, and finally dissecting the engineering implementation through go-ethereum source code.

## Storage of MPT

The entire Ethereum state data has now reached the TB level. The vast majority of this data is stored in MPT trees and cannot all be loaded into memory — it must be persisted to disk. The core problem that disk storage must solve is: in what format should nodes be stored, and how should reference relationships between nodes be preserved.

### RLP Encoding of Nodes

Ethereum uses RLP encoding to serialize nodes into byte arrays. The three node types have different RLP encoding structures; when decoding, the node type can be determined by the number of list elements:

**Leaf / Extension nodes**: 2-element list `[encodedKey, value]`

- `encodedKey`: the HP-encoded key (COMPACT format), which simultaneously encodes the node type and length parity information (see Chapter 0x05 for details)
- For Leaf, `value` is the terminal data; for Extension, `value` is the child node reference

**Branch node**: 17-element list `[child0, child1, ..., child15, value]`

- The first 16 elements are child node references, and the last element is the Branch's own value (may be empty)

### Node References and Persistence

Branch and Extension nodes need to reference child nodes. During encoding, in what form do child nodes appear in the parent node's RLP list? MPT has two approaches, and the distinction occurs at the **RLP encoding level**:

- **Embedded**: the child node's **complete RLP encoding** is directly included as an element in the parent node's RLP list
- **Hash reference**: the child node's **keccak256 hash value** (32 bytes) is included as an element in the parent node's RLP list

Branch, Extension, and Leaf nodes can all be embedded or hash-referenced, depending on their RLP encoding length. The determination rules are:

- Child node RLP length < 32 bytes → embedded in parent node
- Child node RLP length ≥ 32 bytes → compute hash, parent node stores the hash value
- Root node exception: hash is always computed regardless of size, serving as the "digital fingerprint" of the entire tree

The threshold of 32 bytes was chosen because the keccak256 hash value is exactly 32 bytes: when RLP < 32 bytes, direct embedding is more space-efficient than storing a 32-byte hash and requires no additional database reads; when RLP ≥ 32 bytes, storing a 32-byte hash is more space-efficient than embedding the entire node. The encoding process is **bottom-up**: first encode child nodes, calculate their RLP length, decide whether to embed or hash-reference, then encode the parent node, layer by layer upward.

Hash references point to the child node's RLP encoding, so writing each node that needs independent stored to a key-value database in the format `keccak256(RLP(node)) → RLP(node)` (backed by LevelDB, which can be simply understood as a hash table on disk) naturally preserves the reference relationships. By saving only the root node's hash value (State Root), the entire tree can be progressively restored from the database — look up the root hash to get the root node RLP, decode it to get child node references, then load the corresponding nodes from the database, and so on recursively.

### Example

Let's demonstrate the storage process with two key-value pairs: `"a" → "x"`, `"b" → "y"`.

Convert keys to nibbles: `"a"`(0x61) → ASCII encoding → 0x61 (hexadecimal) → `[0x6, 0x1]`, `"b"`(0x62) → ASCII encoding → 0x62 (hexadecimal) → `[0x6, 0x2]`. Shared prefix is `[0x6]`, tree structure:

```
Extension -> [6; next]
                  |
                [1,2; nil] <- Branch
                /   \
          [; "x"]   [; "y"] <- Leaf
```

Bottom-up encoding:

**1. Two Leaf nodes**

Structure: `[HP-encoded key, value]`. Leaf nodes with path length 0 (even), HP encoding is `0x20`.

- Leaf₁: `[0x20, 0x78]` → RLP is `c2 20 78` (3 bytes)
- Leaf₂: `[0x20, 0x79]` → RLP is `c2 20 79` (3 bytes)
- 3 < 32 → **embedded in Branch node**

**2. Branch node**

Structure: 17-element list. Indices 1 and 2 are the two Leaf RLPs (3 bytes each), remaining 15 positions are empty byte strings `0x80` (1 byte each):

- Total element length: 15 × 1 + 2 × 3 = 21 bytes
- RLP list prefix: `c0 + 21 = d5`
- Total RLP length: 1 + 21 = 22 bytes < 32 → **embedded in Extension node**

**3. Extension node (root node)**

Structure: `[HP-encoded key, Branch RLP]`. Extension node with path length 1 (odd), HP encoding is `0x16`.

- Total element length: 1 + 22 = 23 bytes
- RLP list prefix: `c0 + 23 = d7`
- Total RLP length: 1 + 23 = 24 bytes
- Root node special handling: **not embedded, compute hash** `hash_root = keccak256(rlp_extension)`

**Final database state — the entire MPT has only one entry:**

```
key   = hash_root (32 bytes)
value = rlp_extension (24 bytes)
```

The restoration process requires only 1 database lookup: query `hash_root` to get `rlp_extension`, decode the Extension node, which nests the complete Branch RLP, and the Branch in turn nests the complete Leaf RLP — all accomplished in a single decode, without any additional database reads.

### When Nodes Grow Larger: From Embedded to Hash Reference

Add 8 more key-value pairs to the above example (second nibble from 0x3 to 0xa), the Branch now has 10 child nodes:

- 10 Leaf RLPs: 10 × 3 = 30 bytes
- 6 empty child nodes + 1 empty value: 7 × 1 = 7 bytes
- Total element length: 37 bytes, plus RLP prefix totals 38 bytes ≥ 32 → **Branch becomes hash reference**

Now there are two entries in the database:

1. `hash_root → rlp_extension` (Extension's Branch reference changes from embedded to hash reference)
2. `hash_branch → rlp_branch` (10 Leaves are still embedded in the Branch)

The restoration process requires 2 database lookups: the 1st lookup uses `hash_root` to get `rlp_extension`, decode the Extension node, and discover that its child node reference is a 32-byte hash value rather than embedded RLP; the 2nd lookup uses that hash value `hash_branch` to get `rlp_branch`, decode the Branch node, which nests 10 complete Leaf RLPs — the subsequent Leaf data is all decoded in the second step, with no further database reads needed.

### Multi-version State Management

So far, we have discussed MPT storage for a single state. But a core characteristic of MPT is **immutability**: each modification does not update nodes in place, but instead creates new nodes along the modification path, producing a new MPT (new State Root) that shares many nodes with the old MPT. Old State Root versions remain valid — they may be held by other references or need to be retained to support rollbacks. Therefore, the core problem that still needs to be solved is: **how to efficiently store the multi-version state of this continuously changing tree?**

First, consider the granularity of state changes. Continuing with the example above, the MPT has 10 key-value pairs with the Branch node stored as a hash reference. Suppose one Leaf's value is modified, the cascade effect is:

1. Leaf changed → hash changed → need to write a new Leaf entry
2. Branch's child node reference changed → RLP changed → hash changed → need to write a new Branch entry
3. Extension (root node) likewise → need to write a new Extension entry

But note: 9 out of 10 Leaves are unchanged and need no updates. Changes only propagate upward along the ancestor chain of the modified path. Between two adjacent State Root versions, the vast majority of nodes are shared.

#### hashdb: Using Node Hash as Key

hashdb uses the `keccak256(RLP(node)) → RLP(node)` storage approach — exactly the method described earlier in "Node References and Persistence." During queries, starting from the State Root, each time a hash reference is encountered, the 32-byte hash value is used to query the database directly, achieving single-step lookup.

The advantage of hashdb is **content-addressed natural deduplication**: if two State Roots share the same node (same hash), they point to the same database record. The 9 unchanged Leaves in the example above, no matter how many State Roots reference them, occupy only one entry in hashdb.

The problem lies in **cascade updates along the modified path**. The Branch changed, the new Branch has a new hash, and a new entry is written; the old Branch entry is not overwritten because its key (hash) is different, and it remains in the database. The Extension (root node) is the same. These old entries cannot be easily cleaned up — because hashdb does not know which State Root a record belongs to, it cannot determine "which old entries are no longer referenced by any State Root." As long as old State Root versions still need to be retained, these old entries cannot be deleted. The result: as versions accumulate, modified paths leave behind a large number of old entries, and disk usage keeps growing.

#### pathdb: Using State Root and Path as Key

The design starting point of pathdb is that hashdb cannot perceive a node's "position." If `(stateRoot, node_path)` is used as the storage key, nodes at the same path can be managed by version:

```
pathdb storage:
  (stateRoot₁, [0x6]) → {hash: h₁, blob: RLP(branch_v1)}
  (stateRoot₂, [0x6]) → {hash: h₂, blob: RLP(branch_v2)}
```

The same path `[0x6]` has different versions under different State Roots. pathdb uses incremental storage: each State Root only records nodes that changed compared to the previous version. Unchanged paths need no new entries — the 9 unchanged Leaves have no entries under `stateRoot₂`. During queries, first check `stateRoot₂`; if no entry is found for the corresponding path, fall back to older versions until one is found. This is a "layered" lookup: start from the newest layer, fall back layer by layer, and the first hit is the data for the current version. Write operations are therefore very efficient — only changed nodes are written; the cost of read operations is that multiple fallback lookups may be needed, but in practice the number of fallbacks is limited (at most one lookup per layer), and hot data is usually found in the newest layer.

Another cost of pathdb is that queries need to know the node's path at the same time. But during MPT's recursive traversal, paths are naturally generated (each recursive step extends the path by one nibble), so this cost is negligible.

go-ethereum uses pathdb by default because it is better suited for MPT's scenario of frequently producing new State Root versions and needing to roll back to historical versions.

## Lazy Loading

In the previous section, we learned that MPT nodes are persisted to a disk database in the format `keccak256(RLP(node)) → RLP(node)`. Querying and modifying nodes must be done in memory, so a natural question arises: how are the needed nodes loaded into memory?

The most intuitive approach is to recursively load the entire tree when creating a Trie object. But this is not feasible in Ethereum: the complete state is on the order of TBs, with an enormous number of nodes, while in most scenarios only a tiny fraction of data needs to be accessed — for example, when processing a transfer transaction, only the sender's and receiver's account data needs to be read and written, about a dozen or so nodes. Therefore, an "on-demand loading" mechanism is needed.

### In-memory Representation of MPT Nodes

Before understanding the on-demand loading scheme, we need to understand how MPT represents nodes in memory. go-ethereum defines five logical node types; the following shows their abstract data structures (simplified core fields):

```
Branch {
    children[17]: NodeRef   // 16 child node references + 1 value
    flag: NodeFlag          // status flag
}

Extension {
    key:  byte[]            // shared prefix (HEX format)
    child: NodeRef          // child node reference
    flag: NodeFlag          // status flag
}

Leaf {
    key:  byte[]            // remaining part of key (HEX format, with terminator)
    value: byte[]           // terminal data
    flag: NodeFlag          // status flag
}

HashNode {
    hash: byte[32]          // keccak256 hash of a disk node
}

ValueNode {
    data: byte[]            // terminal value data
}
```

Branch, Extension, and Leaf correspond to the three Patricia Trie node types discussed in the previous chapter. The latter two are optimization types newly added by MPT for engineering implementation:

- **HashNode**: a 32-byte hash value representing "there is a node at this position, but it is still on disk and has not been loaded into memory." It is the core of lazy loading — serving as a "placeholder" for disk nodes
- **ValueNode**: a raw byte data segment, the terminal value in a Leaf node

In an in-memory Trie, a Branch node's `children` array may contain a mix of various reference types: loaded child nodes (Branch/Extension/Leaf), unloaded HashNodes, and nil (empty slots).

**NodeFlag** is a status flag attached to each node:

```
NodeFlag {
    hash:  byte[32]    // cached hash of this node
    dirty: bool        // whether this node has been modified
}
```

The purposes of the two fields:

- **hash cache**: a node's hash value is `keccak256(RLP(node))`, which is not cheap to compute. Caching the hash result avoids repeated computation. For unmodified nodes, the hash value does not change, so the cached hash can be returned directly
- **dirty flag**: nodes in MPT may be modified by Update/Delete operations. At the appropriate time, modified nodes need to be written back to the database, but unmodified nodes do not need to be re-written (to avoid wasting I/O). The dirty flag marks which nodes need to be written back

### How On-demand Loading Works

Having understood the in-memory representation of nodes, the on-demand loading mechanism is straightforward: **use HashNodes as placeholders, only loading the real node from the database when an operation traverses to that position.**

**Initial state**: when a Trie object is created, only the root node is loaded. In the root node's `children`, hash-referenced child nodes exist as HashNodes — storing only the 32-byte hash value without loading the actual content.

**Trigger**: when a Get/Update/Delete operation recursively traverses to a child node and finds it is a HashNode, the corresponding RLP encoding is loaded from the database using the hash value, decoded into a real in-memory node (Branch/Extension/Leaf), and the original HashNode is replaced.

**Example**: suppose the MPT stores 3 accounts:

```
key: 0xa1... → value: 100 ETH
key: 0xb3... → value: 200 ETH
key: 0xc7... → value: 300 ETH
```

Trie structure (simplified):

```
            Branch (root)
           /    |    \
        [0xa] [0xb] [0xc]
          |     |     |
        Leaf   Leaf   Leaf
```

The process of querying key `0xb3...`:

```
Step 1: Load root Branch node
        root.children = [
            0xa: HashNode(h_a),    ← child node is on disk
            0xb: HashNode(h_b),    ← child node is on disk
            0xc: HashNode(h_c),    ← child node is on disk
        ]

Step 2: Key's first nibble is 0xb, need to access children[0xb]
        Found HashNode(h_b)
        → Load the node corresponding to h_b from database
        → Decode into Leaf node
        → Replace children[0xb] = Leaf(...)

Step 3: Match remaining key in Leaf node
        → Match successful, return 200 ETH
```

The entire query loaded only the root node and the target Leaf. The child nodes corresponding to keys `0xa` and `0xc` remained on disk the entire time (as HashNode placeholders). If key `0xa1...` is queried next, only the node corresponding to `h_a` needs to be loaded; `h_c` remains a HashNode.

The cost of lazy loading is additional database I/O: each Get operation may trigger one database read per HashNode along the path. For a path of depth $d$, at most $d$ reads are needed. go-ethereum mitigates this through Prefetch preloading (loading all nodes along a set of key paths in advance) and batching (multiple operations share already-loaded nodes).

### Complete Lifecycle of a Node

Lazy loading solves only half the problem — loading nodes from disk into memory on demand. But Ethereum does not just query state; it also modifies state, for example, each transfer transaction changes the sender's and receiver's balances. Modifications first occur in memory and need to be written back to disk at the appropriate time — if not persisted, data is lost on the next restart.

A node goes through the following lifecycle from being loaded to finally being written back to disk:

**Load**: when an operation traverses to a HashNode, the real node is loaded from the database, replacing the HashNode. At this point the node's `dirty = false` (since it has not been modified yet), and `hash` caches the hash value computed during the last commit (nodes loaded from disk always have a cached hash).

**Modify**: an Update or Delete operation changes a node's content — this could be updating a Leaf's value, or a Branch's child node being replaced. The modified node and all its ancestor nodes have `dirty` marked as `true` (because ancestor nodes' child node references have changed, and they also need their hashes recomputed and need to be re-written).

**Commit**: persist in-memory dirty nodes to the database. After processing all transactions in a block, Ethereum calls `Trie.Commit()` once to write all state changes produced by that block to disk in a single batch. The steps of Commit:

1. Recursively traverse the Trie to find all nodes with `dirty = true`
2. Encode each dirty node to RLP format
3. Compute the node's hash value (store in nodeFlag.hash cache)
4. Write (hash, RLP) to the database
5. Replace committed nodes in memory with HashNodes (freeing memory)

**Release**: after Commit, the memory for dirty nodes is released, keeping only HashNode references. The next time these nodes are accessed, they need to be reloaded from the database. This ensures that memory usage is independent of the Trie's total size and is only related to the number of currently active nodes.

Continuing with the 3-account example above, suppose a transaction changes the balance of key `0xb3...` from 200 ETH to 150 ETH:

```
                    Branch (root, dirty=true) ← child node changed, root also dirty
                   /    |    \
                [0xa] [0xb] [0xc]
                  |     |     |
    HashNode(h_a)     Leaf    HashNode(h_c)
                   (dirty=true) ← only this Leaf was modified
                   value = 150 ETH
```

During Commit, recursive traversal finds two dirty nodes:

```
1. Leaf(0xb3..., 150 ETH)  → RLP encode → keccak256 → h_b'
                                   Write to database: h_b' → RLP(Leaf)
                                   Replace in memory with HashNode(h_b')

2. Branch(root)            → RLP encode → keccak256 → h_root'
                                   Write to database: h_root' → RLP(Branch)
                                   Replace in memory with HashNode(h_root')
```

After Commit, only one reference `HashNode(h_root')` remains in memory. The nodes corresponding to keys `0xa` and `0xc` were not involved at all — neither loaded nor committed.

The in-memory Trie can be thought of as a "working copy" of the persisted state on disk, containing only the small number of nodes involved in current operations. After operations complete, changes are synced back to disk through Commit, and then memory is released.

## Proof Generation and Verification

MPT is itself a Merkle Tree, and another core function it provides is verifying that a certain piece of data indeed belongs to the tree without possessing the entire tree.

### Basic Concepts of Proofs

MPT's proof mechanism is a natural extension of Merkle Tree proofs. In a Merkle Tree, a proof consists of sibling node hashes along the path from leaf to root; in MPT, a proof consists of all nodes along the path from the root to the target node. The verifier possesses a trusted root hash, reconstructs the path through the proof, and finally verifies whether the computed root hash matches the trusted root hash.

MPT supports two types of proofs:

- **Existence proof**: proves that a key-value pair indeed exists in the MPT
- **Non-existence proof**: proves that a key does not exist in the MPT

### Prove Operation

The Prove operation generates a Merkle proof for a specified key. The proof data consists of the RLP encodings of all nodes along the path from the root node to the target key.

**Algorithm overview**:

1. Start from the root node, convert the key to HEX format
2. Traverse the path from root to target node, collecting all nodes along the path
3. Store each node's RLP encoding in the proof database, keyed by its hash

**Example**: generate proof for key `0xa3f9d`

Assume the following MPT structure:

```
            Branch (root)
           /            \
  [0xa] Extension    [0xd] Leaf
        |
  [0x3, 0xf]
        |
    Branch
   /       \
[0x7] Leaf  [0x9] Leaf
```

Proof collection process:

```
Step 1: Collect root Branch node
        hash(rootBranch) → RLP(rootBranch)

Step 2: Enter [0xa] Extension node
        hash(extNode) → RLP(extNode)

Step 3: Enter inner Branch node
        hash(innerBranch) → RLP(innerBranch)

Step 4: Enter [0x9] Leaf node
        hash(leafB) → RLP(leafB)
```

The final proof contains the RLP encodings of 4 nodes, each indexed by its hash value.

### VerifyProof Operation

The VerifyProof operation verifies whether a key-value pair belongs to the MPT. The verifier only needs the trusted root hash, the target key, and the proof data.

**Algorithm overview**:

1. Start from the root hash, look up the root node in the proof database using the root hash
2. Decode the root node, advance along the target key's nibble direction
3. When encountering a hash reference, use that hash to look up the next layer node in the proof database — a successful lookup implicitly verifies that the node is consistent with the expected hash
4. Repeat steps 2-3 until reaching a terminal node

The core guarantee of the verification process: each lookup locates a node by its hash value. If the proof data has been tampered with (node content does not match the hash), the lookup will fail.

### Existence Proof

An existence proof verifies that a key-value pair indeed exists in the MPT. Verification steps:

1. Starting from the root hash, advance layer by layer along the target key's nibbles
2. At each node reached, consume key nibbles based on node type: Branch consumes 1 nibble, Extension consumes the entire prefix
3. Finally reach a terminal node; if the path matches completely, extract the value
4. Each step implicitly completes verification through hash lookups in the proof database

### Non-existence Proof

A non-existence proof verifies that a certain key does not exist in the MPT. This is slightly more complex than existence proofs because there are three cases that can prove a key does not exist:

**Case 1: Path Interrupted**

During traversal, a Branch node is reached, but the child node for the target nibble is empty:

```
Branch(
  0x7: → Leaf([0xb], A),
  rest: ∅,    ← the position for target nibble 0x9 is empty
  v: ∅
)
```

The verifier confirms that the target nibble position is empty, and the key does not exist.

**Case 2: Prefix Mismatch**

During traversal, an Extension node is reached, but the target key's nibble does not match the Extension's prefix:

```
Extension([0x3, 0xf], → Branch)
Target key's nibble at pos is 0x5, which does not match 0x3
```

The verifier confirms the prefix mismatch, and the key does not exist.

**Case 3: Leaf Path Mismatch**

During traversal, a Leaf node is reached, but the target key's remaining path does not exactly match the Leaf's path:

```
Leaf([0x7, 0xb], A)
Target key's remaining path is [0x7, 0xc], which does not match [0x7, 0xb]
```

The verifier confirms the path mismatch, and the key does not exist.

The key to non-existence proofs: the proof data contains sufficient node information to allow the verifier to confirm that the path is interrupted at some point or does not match existing nodes, thereby proving the key does not exist.

### VerifyRangeProof Operation

VerifyRangeProof verifies the correctness of a set of contiguous key-value pairs. This is a batch verification operation that is more efficient than verifying individually.

**Application scenario**:

When a contiguous range of key-value pairs needs to be verified (such as all storage data for a certain address range in a block), individual verification would produce a large amount of redundant proof data. VerifyRangeProof can verify an entire range of data with a single proof.

**Algorithm overview**:

1. Verify the proof for the starting key, confirming it is the first key in the range
2. Verify that all intermediate key-value pairs are arranged in the correct order
3. Verify the proof for the ending key, confirming it is the last key in the range
4. Verify that all key-value pairs belong to the same MPT

**Boundary checks**:

VerifyRangeProof needs to verify:

- `firstKey` is indeed the first key in the range (the previous key is not in the range)
- `lastKey` is indeed the last key in the range (the next key is not in the range)
- All intermediate keys are arranged in lexicographic order

### Efficiency of Proofs

A proof contains all nodes along the path from the root to the target node. The path length depends on the key length and tree structure. For Ethereum addresses (40 nibbles), the worst-case path length is 40 layers, with one node per layer. However, due to the prefix compression of Extension nodes, the actual path is far fewer than 40 layers.

Assuming the Ethereum state tree has 1 million accounts: the tree height is approximately $\log_{16}(1{,}000{,}000) \approx 5$ (since Branch is 16-ary), and with the compression from Extension nodes, the typical path length is about 5-10 layers. Each node's RLP encoding is about 100-500 bytes, so the total proof size is about 1-5 KB.

**Time complexity of verification**:

- VerifyProof: $O(k)$, where $k$ is the key length (number of nibbles)
- VerifyRangeProof: $O(n \times k)$, where $n$ is the number of key-value pairs and $k$ is the average key length

## Implementation in go-ethereum

In the previous sections, we covered the theoretical design of MPT, including data storage and node referencing, lazy loading, and proof generation. Now let's dive into the go-ethereum source code to see how these designs are implemented in practice.

go-ethereum's MPT implementation involves two core packages: the `trie/` package implements the Trie data structure and algorithms, and the `triedb/` package implements node persistence storage. This section covers encoding, storage, Trie structure, and special optimizations in order.

### Encoding Implementation

Encoding functions are defined in `trie/encoding.go`, implementing conversions between three formats (KEYBYTES, HEX, COMPACT). KEYBYTES is the raw byte sequence of a key without any additional information and is the input format for most API functions; HEX is the format that splits each byte into two nibbles and appends an optional terminator at the end, used for in-memory node representation; COMPACT is HP encoding, containing key bytes and type/parity flags, used for node disk storage.

**keybytesToHex** — KEYBYTES → HEX. Splits each byte into two nibbles, appending terminator `0x10` at the end:

```go
// trie/encoding.go:96
func keybytesToHex(str []byte) []byte {
	l := len(str)*2 + 1
	var nibbles = make([]byte, l)
	for i, b := range str {
		nibbles[i*2] = b / 16
		nibbles[i*2+1] = b % 16
	}
	nibbles[l-1] = 16
	return nibbles
}
```

`keybytesToHex` always adds a terminator, returning the HEX format for Leaf nodes. If the HEX format for Extension nodes is needed, the terminator must be removed at the point of use.

**hexToCompact** — HEX → COMPACT. Packs the nibble sequence into a byte sequence while encoding the node type and length parity information:

```go
// trie/encoding.go:37
func hexToCompact(hex []byte) []byte {
	terminator := byte(0)
	if hasTerm(hex) {
		terminator = 1           // Leaf node, set terminator flag
		hex = hex[:len(hex)-1]   // Remove terminator 0x10
	}
	buf := make([]byte, len(hex)/2+1)
	buf[0] = terminator << 5     // Flag byte: terminator bit at position 5
	if len(hex)&1 == 1 {
		buf[0] |= 1 << 4         // Odd length flag
		buf[0] |= hex[0]         // First nibble encoded into leading byte
		hex = hex[1:]
	}
	decodeNibbles(hex, buf[1:])  // Remaining nibbles packed in pairs
	return buf
}
```

`terminator << 5` corresponds to the node type bit ($2\mathbf{t}$) in the flag nibble, and `1 << 4` corresponds to the length parity bit. The actual values of the first byte are: 0x00 (even extension), 0x10 (odd extension), 0x20 (even leaf), 0x30 (odd leaf), whose high 4 bits are the flag nibble values (0x0, 0x1, 0x2, 0x3) from the table in the previous chapter.

**compactToHex** — COMPACT → HEX. Implemented cleverly: first use `keybytesToHex` to split the entire byte array (including the flag byte) into nibbles, then adjust based on flag bits:

```go
// trie/encoding.go:82
func compactToHex(compact []byte) []byte {
	if len(compact) == 0 {
		return compact
	}
	base := keybytesToHex(compact)
	// Non-leaf nodes (base[0] < 2) remove the terminator automatically added by keybytesToHex
	if base[0] < 2 {
		base = base[:len(base)-1]
	}
	// Based on parity bit, decide how many nibbles to remove
	chop := 2 - base[0]&1
	return base[chop:]
}
```

`base[0]&1` extracts the parity bit. When even, `chop = 2` (remove flag + padding zero); when odd, `chop = 1` (remove only flag). Note the `base[0] < 2` check: `keybytesToHex` splits the first byte into two nibbles, and `base[0]` is the high nibble of the first byte. For Extension nodes, the high nibble is 0 or 1, and the terminator automatically added by `keybytesToHex` needs to be removed; for Leaf nodes, the high nibble is 2 or 3, and the terminator is meaningful, so it is kept.

**Helper functions**:

```go
// trie/encoding.go:154
func hasTerm(s []byte) bool {
	return len(s) > 0 && s[len(s)-1] == 16
}

// trie/encoding.go:140
func prefixLen(a, b []byte) int {
	var i, length = 0, len(a)
	if len(b) < length { length = len(b) }
	for ; i < length; i++ {
		if a[i] != b[i] { break }
	}
	return i
}

// trie/encoding.go:133
func decodeNibbles(nibbles []byte, bytes []byte) {
	for bi, ni := 0, 0; ni < len(nibbles); bi, ni = bi+1, ni+2 {
		bytes[bi] = nibbles[ni]<<4 | nibbles[ni+1]
	}
}
```

The encoding-related content is primarily the implementation of HP encoding from the previous chapter. If in doubt, review the corresponding section in the previous chapter.

### Database Design

Trie nodes need to be persisted to disk. go-ethereum abstracts the storage logic into an interface layer and an implementation layer.

#### Interface Definitions

Database interfaces are defined in `triedb/database/database.go`:

```go
// triedb/database/database.go:25
// NodeReader reads a single node from the database
type NodeReader interface {
	Node(owner common.Hash, path []byte, hash common.Hash) ([]byte, error)
}

// triedb/database/database.go:37
// NodeDatabase provides a NodeReader for a specific state root
type NodeDatabase interface {
	NodeReader(stateRoot common.Hash) (NodeReader, error)
}
```

`NodeReader` reads a single node and requires three parameters:

- `owner`: the owner of the Trie (hash of the account address, distinguishing storage trees of different accounts)
- `path`: the node's path in the Trie (nibble sequence)
- `hash`: the node's hash value (for verification)

`NodeDatabase` is a factory interface that creates the corresponding `NodeReader` based on the state root. Different state roots correspond to different Trie state snapshots.

#### Database Struct

`Database` is the main entry point for the storage layer, defined in `triedb/database.go`:

```go
// triedb/database.go:85
type Database struct {
	disk      ethdb.Database    // persistent storage (LevelDB)
	config    *Config           // configuration (select hashdb or pathdb)
	preimages *preimageStore    // hash preimage cache
	backend   backend           // backend implementation (hashdb or pathdb)
}
```

`backend` is an interface corresponding to either hashdb or pathdb implementations. `Database` selects the backend based on configuration during initialization.

#### Reader

`Reader` is the reader used directly by the Trie, defined in `trie/trie_reader.go`, wrapping the underlying `NodeReader`:

```go
// trie/trie_reader.go:27
type Reader struct {
	owner  common.Hash
	reader database.NodeReader
	banned map[string]struct{} // banned node paths (for testing)
}

// trie/trie_reader.go:57
func (r *Reader) Node(path []byte, hash common.Hash) ([]byte, error) {
	if _, ok := r.banned[string(path)]; ok {
		return nil, &MissingNodeError{Owner: r.owner, Path: path, Hash: hash}
	}
	return r.reader.Node(r.owner, path, hash)
}
```

Reader adds a layer of banned filtering on top of `NodeReader` — paths marked as banned return an error directly, avoiding pointless database queries.

#### hashdb Backend

The hashdb implementation is located in `triedb/hashdb/database.go`, corresponding to the node-hash-keyed storage approach described in the previous section. Its implementation is the simplest — on write, store with `keccak256(RLP(node))` as key into LevelDB; on read, query directly using the hash value.

#### pathdb Backend

The pathdb implementation is located in `triedb/pathdb/`, corresponding to the `(stateRoot, path)` keyed storage approach described in the previous section. Compared to hashdb, its implementation is more complex: it needs to maintain differences between multiple state layers and handle version inheritance relationships (during queries, if a path has no entry under the current State Root, it needs to fall back to earlier versions).

### Trie Structure

#### Node Definitions

Node type definitions are in `trie/node.go`. go-ethereum implements all nodes with four types:

```go
// trie/node.go:30
type node interface {
	cache() (hashNode, bool) // returns cached hash and dirty flag
	encode(w rlp.EncoderBuffer)
	fstring(string) string
}

// trie/node.go:37
type (
	fullNode struct {
		Children [17]node // 16 child nodes + 1 value slot
		flags    nodeFlag
	}
	shortNode struct {
		Key   []byte
		Val   node
		flags nodeFlag
	}
	hashNode  []byte
	valueNode []byte
)
```

**shortNode unifies Extension and Leaf**: go-ethereum does not define separate types for Extension and Leaf, but instead uses `shortNode` to represent both. The distinction is made by `hasTerm(n.Key)`:

- `hasTerm(Key)` is `true` (Key ends with `0x10`) → Leaf node, `Val` is `valueNode`
- `hasTerm(Key)` is `false` → Extension node, `Val` is a child node reference

The key insight of this design is that Extension and Leaf nodes both have 2-element RLP list encodings with identical structure, differing only in how the Key is encoded. Using the same struct eliminates code duplication.

| Theory     | go-ethereum                  | Difference                     |
| ---------- | ---------------------------- | ------------------------------ |
| Branch     | fullNode                     | Children is a `[17]node` array |
| Extension  | shortNode (hasTerm = false)  | Key is HEX-encoded             |
| Leaf       | shortNode (hasTerm = true)   | Key has 0x10 terminator        |
| —          | hashNode                     | Engineering type: lazy loading reference |
| —          | valueNode                    | Engineering type: terminal data wrapper   |

**nodeFlag**:

```go
// trie/node.go:79
type nodeFlag struct {
	hash  hashNode // cached hash value
	dirty bool     // whether there are uncommitted modifications
}
```

`hash` caches the node's last computed hash value, avoiding recomputation during Commit; `dirty` marks whether the node has been modified — Commit only processes dirty nodes.

#### Node Encoding and Decoding

`decodeNode` determines the node type based on the number of list elements:

```go
// trie/node.go:148
func decodeNode(hash, buf []byte) (node, error) {
	return decodeNodeUnsafe(hash, common.CopyBytes(buf))
}

// trie/node.go:155
func decodeNodeUnsafe(hash, buf []byte) (node, error) {
	elems, _, err := rlp.SplitList(buf)
	switch c, _ := rlp.CountValues(elems); c {
	case 2:
		return decodeShort(hash, elems) // 2 elements → Extension or Leaf
	case 17:
		return decodeFull(hash, elems)  // 17 elements → Branch
	default:
		return nil, fmt.Errorf("invalid number of list elements: %v", c)
	}
}
```

`decodeShort` distinguishes Extension from Leaf using `hasTerm`:

```go
// trie/node.go:175
func decodeShort(hash, elems []byte) (node, error) {
	kbuf, rest, _ := rlp.SplitString(elems)
	key := compactToHex(kbuf) // COMPACT → HEX
	if hasTerm(key) {
		val, _, _ := rlp.SplitString(rest)
		return &shortNode{key, valueNode(val), nodeFlag{hash: hash}}, nil
	}
	r, _, _ := decodeRef(rest)
	return &shortNode{key, r, nodeFlag{hash: hash}}, nil
}
```

`decodeRef` parses child node references, determining embedded nodes, empty nodes, or hash references based on RLP type:

```go
// trie/node.go:218
func decodeRef(buf []byte) (node, []byte, error) {
	kind, val, rest, _ := rlp.Split(buf)
	switch {
	case kind == rlp.List:
		return decodeNodeUnsafe(nil, buf)      // embedded node
	case kind == rlp.String && len(val) == 0:
		return nil, rest, nil                   // empty node
	case kind == rlp.String && len(val) == 32:
		return hashNode(val), rest, nil         // hash reference
	default:
		return nil, nil, fmt.Errorf("invalid RLP string size %d", len(val))
	}
}
```

Embedded nodes must have RLP length less than 32 bytes (checked via the `hashLen` constant).

#### Trie Struct

```go
// trie/trie.go:41
type Trie struct {
	root           node           // root node
	owner          common.Hash    // owner (distinguishes account storage trees)
	committed      bool           // whether Commit has been called (unusable after Commit)
	unhashed       int            // number of unhashed leaves
	uncommitted    int            // number of uncommitted modifications
	reader         *Reader        // database reader
	opTracer       *opTracer      // tracks insert/delete operations
	prevalueTracer *PrevalueTracer // tracks original values of nodes
}
```

The constructor loads the root node from the database:

```go
// trie/trie.go:90
func New(id *ID, db database.NodeDatabase) (*Trie, error) {
	reader, _ := NewReader(id.StateRoot, id.Owner, db)
	trie := &Trie{
		owner: id.Owner, reader: reader,
		opTracer: newOpTracer(), prevalueTracer: NewPrevalueTracer(),
	}
	if id.Root != (common.Hash{}) && id.Root != types.EmptyRootHash {
		rootnode, _ := trie.resolveAndTrack(id.Root[:], nil)
		trie.root = rootnode
	}
	return trie, nil
}
```

`newFlag` generates a dirty flag for newly created or modified nodes:

```go
// trie/trie.go:66
func (t *Trie) newFlag() nodeFlag {
	return nodeFlag{dirty: true}
}
```

#### Lazy Loading

Lazy loading is implemented through two functions. `resolve` is a safe wrapper that handles both loaded and unloaded cases:

```go
// trie/trie.go:674
func (t *Trie) resolve(n node, prefix []byte) (node, error) {
	if n, ok := n.(hashNode); ok {
		return t.resolveAndTrack(n, prefix)
	}
	return n, nil // already loaded, return directly
}
```

`resolveAndTrack` performs the actual database loading and tracking:

```go
// trie/trie.go:681
func (t *Trie) resolveAndTrack(n hashNode, prefix []byte) (node, error) {
	blob, err := t.reader.Node(prefix, common.BytesToHash(n))
	if err != nil {
		return nil, err
	}
	t.prevalueTracer.Put(prefix, blob) // record original value for change tracking during commit
	return decodeNodeUnsafe(n, blob)
}
```

`resolveAndTrack` does three things: (1) loads the node RLP from the database via the Reader; (2) records the original value to prevalueTracer (Commit needs to know the node's previous value); (3) decodes into an in-memory node. Note the use of `decodeNodeUnsafe` instead of `decodeNode` — because the blob read from the database will not be modified, no deep copy is needed.

#### Core Operations

The previous chapter covered the abstract algorithms for Get, Update, and Delete. go-ethereum integrates lazy loading on top of this, with all recursive functions adding branches to handle `hashNode`. Additionally, insert and delete have an extra `prefix` parameter — it records the path from the root to the current node, used by pathdb for positioning and change tracking. `key` is the remaining nibble sequence, which shortens during recursion.

**get recursive function**:

```go
// trie/trie.go:192
func (t *Trie) get(origNode node, key []byte, pos int) (value []byte, newnode node, didResolve bool, err error) {
	switch n := (origNode).(type) {
	case nil:
		return nil, nil, false, nil
	case valueNode:
		return n, n, false, nil
	case *shortNode:
		if !bytes.HasPrefix(key[pos:], n.Key) {
			return nil, n, false, nil  // prefix mismatch
		}
		value, newnode, didResolve, err = t.get(n.Val, key, pos+len(n.Key))
		if err == nil && didResolve {
			n.Val = newnode  // replace resolved node
		}
		return value, n, didResolve, err
	case *fullNode:
		value, newnode, didResolve, err = t.get(n.Children[key[pos]], key, pos+1)
		if err == nil && didResolve {
			n.Children[key[pos]] = newnode
		}
		return value, n, didResolve, err
	case hashNode:
		child, err := t.resolveAndTrack(n, key[:pos])
		if err != nil {
			return nil, n, true, err
		}
		value, newnode, _, err := t.get(child, key, pos)
		return value, newnode, true, err
	}
}
```

The purpose of the `didResolve` return value: when lazy loading occurs, the resolved node needs to replace the hashNode reference in the parent node, to avoid redundant loading on the next access.

**insert recursive function**:

```go
// trie/trie.go:405
func (t *Trie) insert(n node, prefix, key []byte, value node) (bool, node, error) {
	if len(key) == 0 {
		if v, ok := n.(valueNode); ok {
			return !bytes.Equal(v, value.(valueNode)), value, nil
		}
		return true, value, nil
	}
	switch n := n.(type) {
	case *shortNode:
		matchlen := prefixLen(key, n.Key)
		if matchlen == len(n.Key) {
			// Full match, recursively update child node
			dirty, nn, _ := t.insert(n.Val, append(prefix, key[:matchlen]...), key[matchlen:], value)
			if !dirty { return false, n, nil }
			return true, &shortNode{n.Key, nn, t.newFlag()}, nil
		}
		// Partial match, path splitting
		branch := &fullNode{flags: t.newFlag()}
		_, branch.Children[n.Key[matchlen]], _ = t.insert(nil, append(prefix, n.Key[:matchlen+1]...), n.Key[matchlen+1:], n.Val)
		_, branch.Children[key[matchlen]], _ = t.insert(nil, append(prefix, key[:matchlen+1]...), key[matchlen+1:], value)
		if matchlen == 0 {
			return true, branch, nil
		}
		return true, &shortNode{key[:matchlen], branch, t.newFlag()}, nil

	case *fullNode:
		dirty, nn, _ := t.insert(n.Children[key[0]], append(prefix, key[0]), key[1:], value)
		if !dirty { return false, n, nil }
		n.flags = t.newFlag()
		n.Children[key[0]] = nn
		return true, n, nil

	case nil:
		return true, &shortNode{key, value, t.newFlag()}, nil

	case hashNode:
		rn, _ := t.resolveAndTrack(n, prefix)
		dirty, nn, _ := t.insert(rn, prefix, key, value)
		if !dirty { return false, rn, nil }
		return true, nn, nil
	}
}
```

The core logic of insert is path splitting: when a new key partially matches an existing shortNode, a Branch node is created at the fork point, and both paths become children of the Branch.

**delete recursive function**:

```go
// trie/trie.go:511
func (t *Trie) delete(n node, prefix, key []byte) (bool, node, error) {
	switch n := n.(type) {
	case *shortNode:
		matchlen := prefixLen(key, n.Key)
		if matchlen < len(n.Key) {
			return false, n, nil    // prefix mismatch
		}
		if matchlen == len(key) {
			return true, nil, nil   // full match, delete node
		}
		dirty, child, _ := t.delete(n.Val, append(prefix, key[:len(n.Key)]...), key[len(n.Key):])
		if !dirty { return false, n, nil }
		switch child := child.(type) {
		case *shortNode:
			// Path merging: child is also a shortNode, merge prefixes
			return true, &shortNode{slices.Concat(n.Key, child.Key), child.Val, t.newFlag()}, nil
		default:
			return true, &shortNode{n.Key, child, t.newFlag()}, nil
		}

	case *fullNode:
		dirty, nn, _ := t.delete(n.Children[key[0]], append(prefix, key[0]), key[1:])
		if !dirty { return false, n, nil }
		n.flags = t.newFlag()
		n.Children[key[0]] = nn
		if nn != nil {
			return true, n, nil
		}
		// When only one child remains, merge into shortNode
		pos := -1
		for i, cld := range &n.Children {
			if cld != nil {
				if pos == -1 { pos = i } else { pos = -2; break }
			}
		}
		if pos >= 0 {
			cnode, _ := t.resolve(n.Children[pos], append(prefix, byte(pos)))
			if cnode, ok := cnode.(*shortNode); ok {
				k := append([]byte{byte(pos)}, cnode.Key...)
				return true, &shortNode{k, cnode.Val, t.newFlag()}, nil
			}
			return true, &shortNode{[]byte{byte(pos)}, n.Children[pos], t.newFlag()}, nil
		}
		return true, n, nil

	case hashNode:
		rn, _ := t.resolveAndTrack(n, prefix)
		dirty, nn, _ := t.delete(rn, prefix, key)
		if !dirty { return false, rn, nil }
		return true, nn, nil
	}
}
```

The core logic of delete is path merging: when a Branch node has only one child and no value of its own, the Branch is merged into a shortNode, combining the prefix nibble.

#### Commit Process

Commit has two phases: first compute hashes for all dirty nodes, then collect dirty nodes and write them to the database.

**Phase 1: Hash computation** (`trie/hasher.go`).

The hasher uses `sync.Pool` for management, avoiding frequent memory allocation:

```go
// trie/hasher.go:30
type hasher struct {
	sha      crypto.KeccakState
	tmp      []byte
	encbuf   rlp.EncoderBuffer
	parallel bool // whether to hash child nodes in parallel
}

// trie/hasher.go:38
var hasherPool = sync.Pool{
	New: func() any {
		return &hasher{
			tmp:    make([]byte, 0, 550),
			sha:    crypto.NewKeccakState(),
			encbuf: rlp.NewEncoderBuffer(nil),
		}
	},
}
```

The `hash` function is the core, deciding whether nodes are embedded or hash-referenced:

```go
// trie/hasher.go:59
func (h *hasher) hash(n node, force bool) []byte {
	if hash, _ := n.cache(); hash != nil {
		return hash // use cache
	}
	switch n := n.(type) {
	case *shortNode:
		enc := h.encodeShortNode(n)
		if len(enc) < 32 && !force {
			buf := make([]byte, len(enc))
			copy(buf, enc)
			return buf // less than 32 bytes, embed in parent
		}
		hash := h.hashData(enc)
		n.flags.hash = hash
		return hash
	case *fullNode:
		enc := h.encodeFullNode(n)
		if len(enc) < 32 && !force {
			buf := make([]byte, len(enc))
			copy(buf, enc)
			return buf // less than 32 bytes, embed in parent
		}
		hash := h.hashData(enc)
		n.flags.hash = hash
		return hash
	case hashNode:
		return n // already a hash, return directly
	}
}
```

The `force` parameter is used for the root node — the root node must always have its hash computed regardless of size.

`encodeShortNode` distinguishes Leaf from Extension:

```go
// trie/hasher.go:108
func (h *hasher) encodeShortNode(n *shortNode) []byte {
	if hasTerm(n.Key) {
		// Leaf: Val stores value directly
		var ln leafNodeEncoder
		ln.Key = hexToCompact(n.Key)
		ln.Val = n.Val.(valueNode)
		ln.encode(h.encbuf)
		return h.encodedBytes()
	}
	// Extension: Val recursively hashes child node
	var en extNodeEncoder
	en.Key = hexToCompact(n.Key)
	en.Val = h.hash(n.Val, false)
	en.encode(h.encbuf)
	return h.encodedBytes()
}
```

`encodeFullNode` supports parallel hashing of child nodes — when there are many child nodes, a separate goroutine is launched for each child:

```go
// trie/hasher.go:137
func (h *hasher) encodeFullNode(n *fullNode) []byte {
	fn := fnEncoderPool.Get().(*fullnodeEncoder)
	fn.reset()
	if h.parallel {
		var wg sync.WaitGroup
		for i := 0; i < 16; i++ {
			if n.Children[i] == nil {
				continue
			}
			wg.Add(1)
			go func(i int) {
				defer wg.Done()
				h := newHasher(false)
				fn.Children[i] = h.hash(n.Children[i], false)
				returnHasherToPool(h)
			}(i)
		}
		wg.Wait()
	} else {
		for i := 0; i < 16; i++ {
			if child := n.Children[i]; child != nil {
				fn.Children[i] = h.hash(child, false)
			}
		}
	}
	if n.Children[16] != nil {
		fn.Children[16] = n.Children[16].(valueNode) // value slot embedded directly, not hashed
	}
	fn.encode(h.encbuf)
	fnEncoderPool.Put(fn)
	return h.encodedBytes()
}
```

**Phase 2: Collect dirty nodes** (`trie/committer.go`).

```go
// trie/committer.go:30
type committer struct {
	nodes       *trienode.NodeSet  // dirty node set
	tracer      *PrevalueTracer    // original value tracking
	collectLeaf bool               // whether to collect leaf nodes
}
```

`commit` recursively commits dirty nodes, replacing them with hashNodes:

```go
// trie/committer.go:51
func (c *committer) commit(path []byte, n node, parallel bool) node {
	hash, dirty := n.cache()
	if hash != nil && !dirty {
		return hash // clean node, return cached hash
	}
	switch cn := n.(type) {
	case *shortNode:
		if _, ok := cn.Val.(*fullNode); ok {
			cn.Val = c.commit(append(path, cn.Key...), cn.Val, false)
		}
		cn.Key = hexToCompact(cn.Key)
		hashedNode := c.store(path, cn)
		if hn, ok := hashedNode.(hashNode); ok { return hn }
		return cn

	case *fullNode:
		c.commitChildren(path, cn, parallel)
		hashedNode := c.store(path, cn)
		if hn, ok := hashedNode.(hashNode); ok { return hn }
		return cn
	}
}
```

`store` determines whether a node is embedded or stored independently:

```go
// trie/committer.go:133
func (c *committer) store(path []byte, n node) node {
	var hash, _ = n.cache()
	if hash == nil {
		// Embedded node (< 32 bytes), not stored independently
		// If it previously existed in the database, mark for deletion
		origin := c.tracer.Get(path)
		if len(origin) != 0 {
			c.nodes.AddNode(path, trienode.NewDeletedWithPrev(origin))
		}
		return n
	}
	// Store node independently
	nhash := common.BytesToHash(hash)
	c.nodes.AddNode(path, trienode.NewNodeWithPrev(nhash, nodeToBytes(n), c.tracer.Get(path)))
	return hash
}
```

**Trie.Commit method** chains the two phases:

```go
// trie/trie.go:727
func (t *Trie) Commit(collectLeaf bool) (common.Hash, *trienode.NodeSet) {
	defer func() { t.committed = true }()

	if t.root == nil { /* empty tree handling... */ }
	rootHash := t.Hash() // Phase 1: hash all dirty nodes

	if hashedNode, dirty := t.root.cache(); !dirty {
		t.root = hashedNode
		return rootHash, nil // no dirty nodes
	}
	// Phase 2: collect and commit dirty nodes
	nodes := trienode.NewNodeSet(t.owner)
	t.root = newCommitter(nodes, t.prevalueTracer, collectLeaf).Commit(t.root, t.uncommitted > 100)
	t.uncommitted = 0
	return rootHash, nodes
}
```

The threshold for parallel commits is `t.uncommitted > 100` — when uncommitted modifications exceed 100, child node commits execute in parallel.

#### Proof Implementation

Proof functions are defined in `trie/proof.go`.

**Prove** traverses the path from root to target key, collecting node RLPs:

```go
// trie/proof.go:37
func (t *Trie) Prove(key []byte, proofDb ethdb.KeyValueWriter) error {
	key = keybytesToHex(key)
	var prefix []byte
	var nodes []node
	tn := t.root
	for len(key) > 0 && tn != nil {
		switch n := tn.(type) {
		case *shortNode:
			if !bytes.HasPrefix(key, n.Key) {
				tn = nil
			} else {
				tn = n.Val
				prefix = append(prefix, n.Key...)
				key = key[len(n.Key):]
			}
			nodes = append(nodes, n)
		case *fullNode:
			tn = n.Children[key[0]]
			prefix = append(prefix, key[0])
			key = key[1:]
			nodes = append(nodes, n)
		case hashNode:
			blob, _ := t.reader.Node(prefix, common.BytesToHash(n))
			tn = mustDecodeNodeUnsafe(n, blob)
		}
	}
	hasher := newHasher(false)
	for i, n := range nodes {
		enc := hasher.proofHash(n)
		if len(enc) >= 32 || i == 0 {
			proofDb.Put(crypto.Keccak256(enc), enc)
		}
	}
	return nil
}
```

Note that Prove loads via Reader directly when encountering a hashNode, without using `resolveAndTrack` — because proof operations are read-only and do not need to track changes. Embedded nodes (< 32 bytes) are typically not included separately in the proof because they are already contained in the parent node's RLP, but the root node is an exception — the root node must be included in the proof as the verification starting point.

**VerifyProof** verifies layer by layer from the root hash:

```go
// trie/proof.go:111
func VerifyProof(rootHash common.Hash, key []byte, proofDb ethdb.KeyValueReader) (value []byte, err error) {
	key = keybytesToHex(key)
	wantHash := rootHash
	for i := 0; ; i++ {
		buf, _ := proofDb.Get(wantHash[:])
		if buf == nil {
			return nil, fmt.Errorf("proof node %d (hash %064x) missing", i, wantHash)
		}
		n, _ := decodeNode(wantHash[:], buf)
		keyrest, cld := get(n, key, true)
		switch cld := cld.(type) {
		case nil:
			return nil, nil      // key does not exist
		case hashNode:
			key = keyrest
			copy(wantHash[:], cld)
		case valueNode:
			return cld, nil      // value found
		}
	}
}
```

The verification logic is clean: loop through lookup, decode, advance; each step verifies through `wantHash` that the node hash matches the expected value, ensuring the proof has not been tampered with.

### Specially Optimized Tries

#### StateTrie

Ethereum account addresses are user-controllable. If addresses were used directly as MPT keys, an attacker could construct a series of addresses with increasingly long prefixes, causing the MPT to degrade into a long chain (depth attack). StateTrie's solution is to hash the address with keccak256 and use the hash value as the MPT key. StateTrie is defined in `trie/secure_trie.go`:

```go
// trie/secure_trie.go:66
type StateTrie struct {
	trie        Trie
	db          database.NodeDatabase
	preimages   preimageStore
	secKeyCache map[common.Hash][]byte // hash → original address cache
}
```

StateTrie automatically hashes addresses before each access:

```go
// trie/secure_trie.go:104
func (t *StateTrie) MustGet(key []byte) []byte {
	return t.trie.MustGet(crypto.Keccak256(key))
}
```

`crypto.Keccak256(key)` hashes the address and uses the hash value as the Trie key. Since keccak256 output is pseudo-random, hashed keys are uniformly distributed in the key space, making it impossible for attackers to construct keys that share long prefixes.

`secKeyCache` caches the `hash → original address` mapping, avoiding repeated hash computation and supporting reverse lookup from hash values to original addresses. Since keccak256 is a one-way hash function, reverse lookup relies entirely on caching — if an address has never been accessed, it cannot be recovered from its hash value.

#### StackTrie

StackTrie is defined in `trie/stacktrie.go` and is a memory-efficient Trie variant. The core constraint is that **keys must be inserted in lexicographic order** — this allows immediate hash computation and memory release for any subtree that is certain not to be accessed again.

**stNode struct**:

```go
// trie/stacktrie.go:121
type stNode struct {
	typ      uint8       // node type
	key      []byte      // key (Leaf/Extension)
	val      []byte      // value (Leaf: data; Hashed: hash)
	children [16]*stNode // child nodes (Branch)
}

const (
	emptyNode  = iota // empty
	branchNode        // branch
	extNode           // extension
	leafNode          // leaf
	hashedNode        // hashed (memory released)
)
```

The `hashedNode` state is unique to StackTrie — it indicates that a subtree has completed hash computation and its memory has been released.

**Core optimization of immediate hashing**:

StackTrie's insert function, when encountering a Branch node, **immediately hashes all "left sibling" nodes** — because keys are inserted in lexicographic order, left sibling nodes will never be accessed again:

```go
// trie/stacktrie.go:189
func (t *StackTrie) insert(st *stNode, key, value []byte, path []byte) {
	switch st.typ {
	case branchNode:
		idx := int(key[0])
		// Key optimization: hash left sibling nodes (will not be accessed again)
		for i := idx - 1; i >= 0; i-- {
			if st.children[i] != nil {
				if st.children[i].typ != hashedNode {
					t.hash(st.children[i], append(path, byte(i)))
				}
				break
			}
		}
		if st.children[idx] == nil {
			st.children[idx] = newLeaf(key[1:], value)
		} else {
			t.insert(st.children[idx], key[1:], value, append(path, key[0]))
		}
	// ... extNode, leafNode, emptyNode handle node splitting
	}
}
```

The hash function immediately computes the hash and releases memory once a subtree is confirmed complete:

```go
// trie/stacktrie.go:338
func (t *StackTrie) hash(st *stNode, path []byte) {
	// ... encode based on node type ...
	st.typ = hashedNode
	st.key = st.key[:0]

	// Less than 32 bytes and not root: embed in parent
	if len(blob) < 32 && len(path) > 0 {
		st.val = blob
		return
	}
	st.val = t.h.hashData(blob)  // compute hash
	if t.onTrieNode != nil {
		t.onTrieNode(path, common.BytesToHash(st.val), blob)
	}
}
```

| Feature        | Regular Trie                 | StackTrie                              |
| -------------- | ---------------------------- | -------------------------------------- |
| Insert order   | Arbitrary                    | Must be lexicographic                  |
| Deletion       | Supported                    | Not supported                          |
| Random access  | Supported                    | Not supported                          |
| Memory usage   | High (retains all nodes)     | Low (immediately releases hashed subtrees) |
| Use case       | State storage, read/write ops | Batch construction, only root hash needed |

Typical use cases for StackTrie: block receipt root computation, transaction root computation, and any scenario where only the root hash is needed without random access.

## Summary

This chapter comprehensively covered the design and implementation of the Merkle Patricia Trie from both theoretical and practical perspectives.

**Theory**:

- **Data storage and node referencing**: MPT nodes are serialized via RLP encoding and stored in a key-value database in the format `keccak256(RLP(node)) → RLP(node)`; child nodes use a 32-byte threshold to determine embedding (saving space) versus hash referencing (supporting verification and lazy loading)
- **Lazy loading**: HashNodes serve as placeholders for on-demand node loading, nodeFlag tracks hash cache and dirty state, achieving memory efficiency
- **Proof mechanism**: existence proofs, non-existence proofs, and range proofs, with security guaranteed by the collision resistance of keccak256

**Implementation**:

- Encoding implementation completes KEYBYTES, HEX, and COMPACT format conversions through `keybytesToHex`, `hexToCompact`, and `compactToHex`
- The database layer abstracts storage through `NodeReader`/`NodeDatabase` interfaces, with hashdb and pathdb backends optimizing lookup speed and state management respectively
- `shortNode` unifies Extension and Leaf, distinguished by `hasTerm(Key)`; lazy loading loads nodes on demand through `resolve`/`resolveAndTrack`
- Recursive get/insert/delete integrate lazy loading on top of the previous chapter's algorithms, with the `prefix` parameter used for pathdb positioning and change tracking
- Commit has two phases: `hasher` computes hashes (parallel threshold `uncommitted > 100`), `committer` collects dirty nodes and writes them to the database
- StateTrie prevents depth attacks through address hashing; StackTrie achieves low-memory sequential construction through immediate hashing

MPT is the cornerstone of Ethereum's state management. Understanding the design and implementation of MPT means understanding how Ethereum efficiently stores, looks up, and verifies state data in a large-scale distributed system.
