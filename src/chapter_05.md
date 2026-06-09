# Merkle Tree and Patricia Trie

One of Ethereum's core states is account balances — a set of address → balance mappings, where each Ethereum address corresponds to a balance. A core function of the Ethereum system is to store these states, and maintain state updates and queries.

Seeing this mapping structure, we might naturally think of using a hash table: address as key, balance as value, with both lookup and update requiring only constant time complexity. However, Ethereum is a distributed system, where every node stores a copy of the state, and copies on different nodes may differ (perhaps a node hasn't synced to the latest state due to network latency, or perhaps a program bug has caused it to store an incorrect state — any reason is possible). Suppose node A records address `0xabc...` as having 100 ETH, while node B records the same address as having 101 ETH. As a user, querying A gives 100 and querying B gives 101 — which should you believe? Worse yet, B could maliciously tell us the balance is only 90; how would we know it's lying?

Under the hash table approach, the only way to verify the authenticity of a balance is to obtain a complete authoritative state copy and compare entry by entry. But this is prohibitively expensive for ordinary users — Ethereum's full state now measures in the terabytes, and we might only want to check our own balance, not sync the entire Ethereum state.

A simple hash table data structure won't work; a more sophisticated data structure is needed. Ethereum uses a data structure that combines Merkle Tree and Patricia Trie to solve the query and verification problems described above. This chapter will independently explain the two fundamental data structures, Merkle Tree and Patricia Trie. The next chapter will explain how Ethereum combines the two.

## Merkle Tree

To solve the problem of efficient data verification, Ethereum uses the Merkle Tree.

A Merkle Tree consists of three types of nodes:

- **Leaf node**: The bottom level. Each leaf node stores the hash of a raw data block, $h_i = H(d_i)$, where $d_i$ is the $i$-th data block.
- **Intermediate node**: Each intermediate node stores the hash of the concatenation of its two children's hash values, $h_{parent} = H(h_{left} \| h_{right})$, where $\|$ denotes concatenation.
- **Root node**: The top level, i.e., the Merkle Root, which represents the "digital fingerprint" of all data in the tree. It is computed layer by layer from the leaf nodes upward, ultimately yielding a unique Merkle Root.

Any modification to a data block will cause all hash values along the path from that leaf node to the root node to change, ultimately altering the Merkle Root — this is the principle by which the Merkle Tree detects tampering.

### Construction Example

Suppose there are 4 accounts in Ethereum, and we use a Merkle Tree to store their balances:

| Account | Balance |
| ---- | ------ |
| A | 10 ETH |
| B | 20 ETH |
| C | 30 ETH |
| D | 40 ETH |

**Step 1: Compute leaf nodes**

Calculate the hash of each account's balance data separately:

$$h_A = H(\text{A's balance data})$$

$$h_B = H(\text{B's balance data})$$

$$h_C = H(\text{C's balance data})$$

$$h_D = H(\text{D's balance data})$$

**Step 2: Compute intermediate nodes**

Concatenate and hash the hash values of adjacent leaf nodes:

$$h_{AB} = H(h_A \| h_B)$$

$$h_{CD} = H(h_C \| h_D)$$

**Step 3: Compute the root node**

Concatenate and hash the hash values of the two intermediate nodes:

$$Root = H(h_{AB} \| h_{CD})$$

The complete tree structure is as follows:

```
            [Root]
           /      \
        [hAB]    [hCD]
        /   \    /   \
      [hA] [hB][hC] [hD]
       |    |    |    |
       A    B    C    D
```

This Root is the "digital fingerprint" of the balance data for all 4 accounts — if any account's balance is tampered with, the Root will change.

The example above has 4 leaf nodes (an even number), so every layer can be paired up. If the number of leaf nodes is odd, we can duplicate the last leaf node to make it even.

### Merkle Proof: Membership Proof

The most powerful capability of the Merkle Tree is the Merkle Proof: **verifying that a data block truly belongs to the tree without possessing the entire tree.**

Suppose you want to verify whether account C's balance is correct. You first obtain the correct Merkle Root through some means, but you don't trust the node you're currently querying for data.

**Verification process:**

1. The queried node returns: account C's balance data + Merkle Proof
2. The Merkle Proof contains the hash values of all **sibling nodes** along the path from account C to the Root

For a tree with 4 accounts, verifying account C's proof requires only two hash values: **$h_D$** (C's sibling) and **$h_{AB}$** (the sibling of $h_{CD}$).

Verification steps:

1. Compute C's hash: $h_C' = H(\text{C's balance data})$
2. Concatenate with sibling $h_D$ and compute: $h_{CD}' = H(h_C' \| h_D)$
3. Concatenate with sibling $h_{AB}$ and compute: $Root' = H(h_{AB} \| h_{CD}')$
4. Compare $Root'$ with the known correct Root: if they are equal, verification passes

```
            [Root']  ← compare with known Root
           /      \
        [hAB]    [hCD']  ← computed
        /   \    /    \
      [hA] [hB][hC']  [hD]
       ↑Proof  ↑computed   ↑Proof
              C's balance
```

Key point: The verifier only needs the sibling node hash values from the proof and the data to be verified itself, and can compute from the leaf node all the way to the root node. If any data has been tampered with along the way, the final computed root hash will certainly not match the correct Root. This ensures that the queried node must return correct data — if the data has been tampered with, the ultimately computed Merkle Root will not match the known one.

The efficiency of verification is also very high. Suppose Ethereum has 1 million accounts; the height of the Merkle Tree is $\lceil\log_2(1{,}000{,}000)\rceil = 20$. Verifying any single account's balance requires only **20 hash values**, rather than downloading the complete state data.

## Trie

The Merkle Tree solves the distributed verification problem, but it is inherently only a "verification structure" and does not provide efficient key-value lookup capability. The leaf nodes of a plain Merkle Tree are arranged sequentially and are not organized by key — to find data for a specific address, you need to traverse all leaf nodes, which is $O(n)$.

What Ethereum needs is: given an address, quickly locate the corresponding account data. That is, a **tree structure organized by key (address)** that supports fast lookup, insertion, and deletion, while also efficiently storing sparse key-value pairs. Ethereum addresses are 160 bits (20 bytes), which can theoretically represent $2^{160}$ different addresses, but only a tiny fraction are actually used.

The Trie (dictionary tree, also known as prefix tree) is a common data structure for organizing data by key. It expands each character of the key layer by layer along the path; the path from the root node to the value node is the key itself.

### Storing Ethereum Data with a Trie

Suppose there are 3 accounts in Ethereum, and we use a Trie to store their balances. For ease of demonstration, only the first 5 hexadecimal characters of each address are used (the principle is exactly the same as with full 20-byte addresses):

| Address | Value |
| --------- | ------ |
| `0xa3f7b` | 10 ETH |
| `0xa3f9d` | 20 ETH |
| `0xde12c` | 30 ETH |

The Trie expands each hexadecimal character of the address layer by layer along the path. The Trie structure storing these three addresses is as follows:

```
                root
               /    \
              a      d
              |      |
              3      e
              |      |
              f      1
             / \     |
            7   9    2
            |   |    |
            b   d    c
            |   |    |
           10  20   30
```

The three paths are: `root → a → 3 → f → 7 → b → 10 ETH`, `root → a → 3 → f → 9 → d → 20 ETH`, `root → d → e → 1 → 2 → c → 30 ETH`.

When looking up a specific account's balance, start from the root node and match character by character along the path until you reach the bottom to locate the target data. For an Ethereum address, the path length is 40, meaning data can be located in just 40 steps; whereas with a Merkle Tree, the number of lookups depends on the total amount of data, which is far less efficient than a fixed 40 steps.

## Patricia Trie

For a use case like Ethereum's, a plain Trie has extremely poor space efficiency. The problem is evident from the tree structure above: the paths `root → a → 3` and `root → d → e → 1 → 2` are single-branch chains with only one child node each, where each intermediate node consumes only one character and carries no useful information. A 20-byte Ethereum address has 40 hexadecimal characters, meaning the path length for a single address is 40. Storing millions of addresses would generate an enormous number of redundant single-branch chains.

Therefore, Ethereum adopted an improved Trie called the Patricia Trie (Practical Algorithm To Retrieve Information Coded In Alphanumeric). Its core idea: **merge consecutive single-branch chains into a single node**, i.e., prefix compression. The specific approach is:

1. Traverse the Trie and find all continuous paths with only one child node
2. Merge all characters along such a path into a "shared prefix"
3. Use an extension node to store this prefix, pointing directly to the end of the path

Applying prefix compression to the example above:

```
                root [a,d; nil] <- Branch
                     /   \
Extension -> [3,f; next] [e,1,2,c; 30] <- Leaf
                     |
                [7,9; nil] <- Branch
                /   \
          [b; 10]   [d; 20] <- Leaf
```

The Patricia Trie implements prefix compression through a combination of three node types:

- **Branch node**: Contains 16 child node slots (corresponding to hexadecimal characters 0-f) and 1 value slot, used for path branching. Entering a particular slot consumes one character from the path.
- **Extension node** `[prefix, child]`: Stores a consecutive shared prefix; `child` is a reference to the child node.
- **Leaf node** `[suffix, value]`: Stores the remaining portion of the path and the terminal data.

In the figure above, the `a` slot of the root branch consumes the first character `a` of the key, and the remaining portion is handed off to the child node for processing.

- The first characters of `a3f7b` and `a3f9d` are both `a`, so they converge at the `a` slot of the root branch. The remaining portion shares the prefix `3f`, which is stored by the extension node.
- The first character of `de12c` is `d`, occupying the `d` slot of the root branch alone. The remaining portion `e12c` has no other key sharing a prefix, so it is stored directly in a leaf node.

**Compression effect**: The number of nodes is reduced from 13 to 6 (root branch + extension node + internal branch + 3 leaf nodes), and the tree depth is reduced from 6 levels to 4 levels.

A Leaf node has a value slot for storing data. A Branch node is also designed with a value slot (in the example above, all Branch nodes have empty value slots). The reason Branch nodes need a value slot is that one key may be a prefix of another key. When the path branches at the end of the prefix, the shorter key has already ended and needs to store its associated data at that point. For Ethereum addresses, this situation cannot occur (address length is fixed at 40 nibbles), but Ethereum also stores other types of data whose keys may vary in length, making it possible for one key to be a prefix of another.

A Branch node actually has 16 child node slots, but due to the sparsity of addresses, most slots are empty. In the example above, the root Branch node only has child nodes at the `a` and `d` positions; the remaining 14 positions are all empty nodes, which are not shown in the figure.

### Nibble Encoding

In the example above, each step along the path corresponds to one hexadecimal character (0-f) in the address. An Ethereum address is a 20-byte hexadecimal representation, where each hexadecimal character occupies exactly 4 bits, i.e., half a byte, which is called a **nibble**. Therefore, a 20-byte address contains 40 nibbles.

Nibble encoding splits an address into a nibble sequence that serves as the path unit for the Trie. Since a nibble has only 16 possible values (0-f), a branch node needs only 16 child node slots:

```
[Nibble-encoded branch node]
┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───────┐
│ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │ 8 │ 9 │ a │ b │ c │ d │ e │ f │ value │
└───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───────┘
  16 slots, each corresponding to a nibble value
```

After nibble encoding, a 20-byte Ethereum address becomes 40 nibbles.

#### Termination Marker

A termination marker `0x10` (decimal 16) is appended to the end of a leaf node's nibble array to indicate that the path ends here. The reason for choosing `0x10` is that the nibble value range is `0x0`-`0xF` (0-15), and `0x10` is the first value outside this range, so it will never conflict with any nibble in the path. An extension node's nibble array does not have a termination marker — because the purpose of an extension node is to continue the path; it is never the endpoint of a path.

```
Leaf node's nibble array: [n1, n2, ..., nk, 0x10]
                                          ↑
                                      termination marker
Indicates: the path ends here, followed by the actual value

Extension node's nibble array: [n1, n2, ..., nk]
Indicates: the path has not ended, followed by a reference to another node
```

Without the termination marker, a leaf node `[0xa, 0x3, 0xf]` and an extension node `[0xa, 0x3, 0xf]` would look exactly the same and be indistinguishable. With the termination marker added, the leaf node becomes `[0xa, 0x3, 0xf, 0x10]`, while the extension node remains `[0xa, 0x3, 0xf]` — immediately distinguishable at a glance.

Note that the primary purpose of the termination marker is to distinguish node types; do not confuse it with nibble characters. `0x10` is not a combination of nibble characters `0x1` + `0x0`. When the context already distinguishes node types, the termination marker is unnecessary. For example, when the nibble array is serialized for storage, HP encoding (described in detail below) records the type information, and the termination marker is removed.

The termination marker provides one way to distinguish leaf nodes from extension nodes, but the termination marker alone is not enough — HP encoding is also needed.

### HP (Hex-Prefix) Encoding

Nibble-encoded arrays have two sources of ambiguity, both of which occur during the process of **packing the nibble array into a byte array** — we need to serialize the nibble array into bytes in order to store it on disk or transmit it over the network.

#### Ambiguity 1: Length Parity Ambiguity

When packing a nibble array into bytes, every two nibbles are merged into one byte. If the nibble array has odd length, a `0x0` needs to be prepended as padding. This can cause nibble arrays of different lengths to produce the same byte array:

```
Nibble array A: [0xa]         (length 1, odd)
          ↓ prepend zero
          [0x0, 0xa]
          ↓ pack
          bytes: 0x0a

Nibble array B: [0x0, 0xa]    (length 2, even)
          ↓ pack
          bytes: 0x0a

When decoding 0x0a, there is no way to know whether it was originally one nibble or two nibbles!
```

#### Ambiguity 2: Node Type Ambiguity

The termination marker `0x10` in a leaf node is not a valid nibble and cannot be packed. The termination marker must be removed before packing, but this causes the nibble arrays of leaf nodes and extension nodes to become identical:

```
Leaf node original array: [0xa, 0x3, 0xf, 0x10]
          ↓ remove termination marker
          [0xa, 0x3, 0xf] (length 3, odd)
          ↓ prepend zero
          [0x0, 0xa, 0x3, 0xf]
          ↓ pack
          bytes: 0x0a 0x3f

Extension node original array: [0xa, 0x3, 0xf] (length 3, odd)
          ↓ prepend zero
          [0x0, 0xa, 0x3, 0xf]
          ↓ pack
          bytes: 0x0a 0x3f

When decoding 0x0a 0x3f, there is no way to know whether it is a leaf node or an extension node!
```

#### HP Encoding Solution

The core idea of HP (Hex-Prefix) encoding: **use the high 4 bits of the first byte of the encoded result as a flag nibble, simultaneously recording both the node type and the parity of the original length**. The meaning of the 4 binary bits in the flag nibble is as follows:

```
Flag nibble: b3 b2 b1 b0
             │  │  │  │
             │  │  │  └─ Length parity bit: 0 = even, 1 = odd
             │  │  └──── Node type bit: 0 = extension node, 1 = leaf node
             │  └─────── Reserved bit: always 0
             └────────── Reserved bit: always 0
```

Four possible values:

| Flag value | Binary | Node type | Nibble array length |
| ------ | ------ | -------- | --------------- |
| 0x0 | 0000 | Extension node | Even |
| 0x1 | 0001 | Extension node | Odd |
| 0x2 | 0010 | Leaf node | Even |
| 0x3 | 0011 | Leaf node | Odd |

Let's verify HP encoding using the previous ambiguity examples:

```
The two previously conflicting cases no longer conflict after adding the flag:

Length parity ambiguity resolved:
  [0xa] (odd extension) → flag 0x1 → [0x1, 0xa]         → packed: 0x1a
  [0x0, 0xa] (even extension) → flag 0x0 → [0x0, 0x0, 0xa] → prepend zero → packed: 0x00 0x0a

Node type ambiguity resolved:
  Leaf [0xa, 0x3, 0xf] → flag 0x3 → [0x3, 0xa, 0x3, 0xf] → packed: 0x3a 0x3f
  Extension [0xa, 0x3, 0xf] → flag 0x1 → [0x1, 0xa, 0x3, 0xf] → packed: 0x1a 0x3f
```

#### Encoding Steps

1. If it is a leaf node, remove the termination marker `0x10` from the end of the nibble array
2. Determine the flag value based on node type and nibble array length
3. Construct the first byte: place the flag nibble in the high 4 bits; if the nibble array length is odd, place the first data nibble in the low 4 bits (and remove it from the array); if even, fill the low 4 bits with `0x0`
4. Merge the remaining nibbles pairwise into bytes (high 4 bits first, low 4 bits second)

A complete example demonstrating the full encoding process:

```
Original leaf node, nibble array: [0xa, 0x3, 0xf, 0x7, 0xb, 0x10]
                                                     ↑
                                                   termination marker

Step 1: Remove termination marker
        [0xa, 0x3, 0xf, 0x7, 0xb] (length 5, odd)

Step 2: Determine flag value
        Leaf node + odd length → flag = 0x3

Step 3: Construct first byte
        High 4 bits: flag 0x3; Low 4 bits: first nibble 0xa (odd length) → 0x3a
        Remaining nibbles: [0x3, 0xf, 0x7, 0xb]

Step 4: Pack remaining nibbles
        [0x3a, 0x3f, 0x7b]
```

```
Original extension node, nibble array: [0x3, 0xf] (length 2, even)

Step 1: No need to remove termination marker (extension nodes don't have one)

Step 2: Determine flag value
        Extension node + even length → flag = 0x0

Step 3: Construct first byte
        High 4 bits: flag 0x0; Low 4 bits: 0x0 (even length, fill with zero) → 0x00
        Remaining nibbles: [0x3, 0xf]

Step 4: Pack remaining nibbles
        [0x00, 0x3f]
```

From the process above, it can be seen that regardless of whether the nibble array length is odd or even, and regardless of the node type, the **high 4 bits** of the first byte after HP encoding are always the flag nibble. During decoding, extracting the high 4 bits of the first byte reveals the length and type information.

#### Decoding Steps

Decoding is the reverse of encoding:

1. Split the byte array into a nibble array
2. Extract the first nibble as the flag to determine node type and the parity of the original length
3. Even length: remove the first two nibbles (flag + padding zero); Odd length: remove the first nibble (flag)
4. If it is a leaf node, append the termination marker `0x10` at the end

Using `0x3a 0x3f 0x7b` as an example:

```
Step 1: Split into nibble array
        [0x3, 0xa, 0x3, 0xf, 0x7, 0xb]

Step 2: Extract flag
        0x3 → binary 0011 → leaf node, original length odd

Step 3: Remove flag (odd length removes only 1 nibble)
        [0xa, 0x3, 0xf, 0x7, 0xb]

Step 4: Because it is a leaf node, add termination marker
        [0xa, 0x3, 0xf, 0x7, 0xb, 0x10]
```

### Path Splitting

When inserting a new key-value pair, if the new key shares a partial prefix with an existing node's path but ultimately diverges, path splitting is required. The splitting process creates a new Branch node at the divergence point.

**Example**: Suppose the Trie already contains `0xa3f7b → A`, and we now insert `0xa3f9d → B`.

**Step 1: Find the common prefix**

`0xa3f7b` and `0xa3f9d` share the prefix `[0xa, 0x3, 0xf]`, then diverge.

**Step 2: Create a Branch node**

Split the original Leaf node into Extension + Branch + two Leaf nodes:

```
Original structure (single Leaf node):

[a,3,f,7,b; A] <- Leaf

    ↓ Insert 0xa3f9d → B, path splits after [a,3,f]

Extension -> [a,3,f; next]
                       |
                    [7, 9; nil] <- Branch
                    /    \
                [b; A]  [d; B] <- Leaf
```

The core idea of path splitting: when two paths diverge at a certain point, promote the divergence point to a Branch node, with the two paths becoming the Branch's child nodes respectively.

### Path Merging

When deleting a key-value pair, if after deletion a Branch node has only one remaining child node and no value of its own, path merging is required. The merging process combines the Branch node with its sole child node.

**Example**: Suppose the Trie already contains `0xa3f7b → A` and `0xa3f9d → B`, and we now delete `0xa3f9d`.

**Step 1: Delete the node**

Remove the Leaf node from position `0x9` of the Branch node.

**Step 2: Check merge conditions**

After deletion, the Branch node has only one child node at position `0x7` and no value of its own (`v = ∅`). The merge conditions are satisfied.

**Step 3: Execute the merge**

Merge Extension + Branch + Leaf into a single Leaf:

```
Original structure (after deleting 0xa3f9d, Branch has only one child node and no value):

Extension -> [a,3,f; next]
                  |
                [7; nil] <- Branch (only one child node, no value)
                /
            [b; A] <- Leaf

    ↓ Branch has only one child node and no value, merge into Leaf

[a,3,f,7,b; A] <- Leaf
```

**Merge conditions**: A Branch node can be merged with its child node if and only if:

1. The Branch node has only one non-empty child node
2. The Branch node's own value is empty

If a Branch node has a value, it cannot be merged even if it has only one child node, because merging would lose the node's own value. Here is a concrete example:

```
Branch has its own value D and only one child node [0x7]:

Extension -> [a,3,f; next]
                  |
                [7; D] <- Branch (has value, cannot merge)
                /
            [b; A] <- Leaf

    ✗ Cannot merge into [a,3,f,7,b; A] (<- Leaf)
      Because doing so would lose value D stored in the Branch itself
```

### Basic Operations

#### Get Operation

The Get operation looks up the corresponding value for a given key. The lookup process is a recursive traversal, starting from the root node and progressively consuming nibbles of the key until either the target value is found or the key is confirmed to not exist.

```
// get: look up the value corresponding to key in the subtree rooted at node
// Parameters:
//   node - current node
//   key  - complete nibble array
//   pos  - number of nibbles already consumed (i.e., the next position in key to match)
// Return value: target value (if exists) or nil (if not)
function get(node, key, pos):
    if node is nil:
        return nil  // empty node, key does not exist

    switch node.type:
        case Branch:
            if pos == len(key):
                return node.value  // all nibbles of key consumed, return Branch's own value
            nibble = key[pos]  // take the current nibble to match
            return get(node.children[nibble], key, pos + 1)  // enter corresponding slot, consume 1 nibble

        case Extension:
            prefix = node.encodedPath
            if !matchPrefix(key, pos, prefix):
                return nil  // the portion of key starting at pos doesn't match the extension prefix, key does not exist
            return get(node.next, key, pos + len(prefix))  // prefix matches, skip entire prefix length, recurse into child node

        case Leaf:
            suffix = node.encodedPath
            if matchSuffix(key, pos, suffix):
                return node.value  // remaining portion matches completely, return Leaf's stored value
            return nil  // remaining portion doesn't match, key does not exist
```

The `pos` parameter tracks the number of nibbles already consumed:

- Branch node: consumes 1 nibble, `pos + 1`
- Extension node: consumes prefix-length nibbles, `pos + len(prefix)`
- Leaf node: consumes all remaining nibbles, matching is complete

**Example**: Look up key `0xa3f9d` (nibbles: `[0xa, 0x3, 0xf, 0x9, 0xd]`)

```
Step 1: Start from root Branch, pos = 0
        nibble = key[0] = 0xa
        recursive lookup children[0xa] → Extension

Step 2: At Extension node, pos = 1
        prefix = [0x3, 0xf]
        match key[1:3] = [0x3, 0xf] ✓
        recursive lookup next → Branch, pos = 3

Step 3: At Branch node, pos = 3
        nibble = key[3] = 0x9
        recursive lookup children[0x9] → Leaf

Step 4: At Leaf node, pos = 4
        suffix = [0xd]
        match key[4:5] = [0xd] ✓
        return value B
```

#### Update Operation

The Update operation inserts or updates a key-value pair. The insertion process may trigger path splitting.

```
// insert: insert or update key → value in the subtree rooted at node
// Parameters:
//   node  - current node
//   key   - nibble array to insert (remaining portion from current position to end)
//   value - value to associate
// Return value: root node of the subtree after insertion/update
function insert(node, key, value):
    if node is nil:
        return Leaf(key, value)  // empty position, create Leaf directly

    switch node.type:
        case Leaf:
            if key == node.encodedPath:
                return Leaf(key, value)  // path matches completely, replace with new value
            // Path divergence: find common prefix length, create Branch to split at divergence point
            commonLen = prefixLen(key, node.encodedPath)
            branch = new Branch()

            // Insert the remaining path after the divergence nibble of the original Leaf into the Branch
            oldSuffix = node.encodedPath[commonLen+1:]
            if len(oldSuffix) == 0:
                branch.value = node.value  // original path ends at divergence point, value goes into Branch's value slot
            else:
                branch.children[oldSuffix[0]] = Leaf(oldSuffix[1:], node.value)  // consume divergence nibble, rest becomes Leaf

            // Insert the remaining path after the divergence nibble of the new key into the Branch
            newSuffix = key[commonLen+1:]
            if len(newSuffix) == 0:
                branch.value = value  // new path ends at divergence point, value goes into Branch's value slot
            else:
                branch.children[newSuffix[0]] = Leaf(newSuffix[1:], value)  // consume divergence nibble, rest becomes Leaf

            // If there is a common prefix, wrap Branch with Extension
            if commonLen > 0:
                return Extension(key[:commonLen], branch)
            return branch

        case Extension:
            extKey = node.encodedPath
            commonLen = prefixLen(key, extKey)

            if commonLen == len(extKey):
                // key fully matches extension prefix, recursively insert into child node
                newChild = insert(node.next, key[commonLen:], value)
                return Extension(extKey, newChild)
            else:
                // key only partially matches extension prefix, need to split Extension
                branch = new Branch()

                // Preserve the path after the divergence nibble of the original Extension
                oldSuffix = extKey[commonLen+1:]
                if len(oldSuffix) == 0:
                    branch.children[extKey[commonLen]] = node.next  // original path connects child node directly at divergence point
                else:
                    branch.children[extKey[commonLen]] = Extension(oldSuffix, node.next)  // remaining portion is still an Extension

                // Insert the path after the divergence nibble of the new key
                newSuffix = key[commonLen+1:]
                if len(newSuffix) == 0:
                    branch.value = value  // new path ends at divergence point
                else:
                    branch.children[newSuffix[0]] = Leaf(newSuffix[1:], value)

                // If there is a common prefix, wrap Branch with Extension
                if commonLen > 0:
                    return Extension(key[:commonLen], branch)
                return branch

        case Branch:
            if len(key) == 0:
                node.value = value  // all nibbles of key consumed, update Branch's own value
                return node
            nibble = key[0]  // take the current nibble to match
            node.children[nibble] = insert(node.children[nibble], key[1:], value)  // recursive insert, consume 1 nibble
            return node
```

**Empty node insertion**:

```
Original structure: nil
After inserting 0xa3f7b → A:
[a,3,f,7,b; A] <- Leaf
```

**Path splitting example**:

```
Original structure (single Leaf node):

[a,3,f,7,b; A] <- Leaf

    ↓ Insert 0xa3f9d → B, path splits after [a,3,f]

Extension -> [a,3,f, next]
                       |
                    [7, 9; nil] <- Branch
                    /    \
                [b; A]  [d; B] <- Leaf
```

#### Delete Operation

The Delete operation removes a key-value pair. The deletion process may trigger path merging.

```
// delete: remove the key-value pair corresponding to key in the subtree rooted at node
// Parameters:
//   node - current node
//   key  - nibble array to delete (remaining portion from current position to end)
// Return value: (updated subtree root node, whether deletion succeeded)
function delete(node, key):
    if node is nil:
        return nil, false  // empty node, deletion failed

    switch node.type:
        case Leaf:
            if key == node.encodedPath:
                return nil, true  // path matches completely, delete node (return nil to indicate node removed)
            return node, false  // path doesn't match, deletion failed

        case Extension:
            extKey = node.encodedPath
            if !startsWith(key, extKey):
                return node, false  // key doesn't start with extension prefix, key doesn't exist

            // Recursively delete from child node, passing remaining key with prefix stripped
            newChild, deleted = delete(node.next, key[len(extKey):])
            if !deleted:
                return node, false  // subtree deletion failed, overall unchanged

            if newChild is nil:
                return nil, true  // child node fully removed, Extension lost its child, remove itself too

            // Child node still exists, check if merging is possible (shorten path)
            if newChild is Leaf:
                return Leaf(extKey + newChild.encodedPath, newChild.value), true  // Extension + Leaf merge into new Leaf
            if newChild is Extension:
                return Extension(extKey + newChild.encodedPath, newChild.next), true  // two Extensions merge prefixes

            return Extension(extKey, newChild), true  // child is Branch, cannot merge, keep original structure

        case Branch:
            if len(key) == 0:
                node.value = nil  // all nibbles of key consumed, clear Branch's own value
            else:
                nibble = key[0]  // take the current nibble to match
                node.children[nibble], deleted = delete(node.children[nibble], key[1:])  // recursive delete, consume 1 nibble
                if !deleted:
                    return node, false  // subtree deletion failed, overall unchanged

            // Deletion succeeded, check if merge conditions are met after deletion
            pos = -1
            for i from 0 to 15:  // iterate over 16 child node slots
                if node.children[i] is not nil:
                    if pos == -1:
                        pos = i  // record position of first non-empty slot
                    else:
                        pos = -2  // found second non-empty slot, no merge needed
                        break

            if pos == -1:
                return nil, true  // all child node slots are empty and no own value, remove entire Branch
            if pos >= 0 and node.value is nil:
                // Only one child node and no own value, merge conditions met
                child = node.children[pos]
                if child is Leaf:
                    return Leaf([pos] + child.encodedPath, child.value), true  // Branch's divergence nibble + Leaf path merge into new Leaf
                if child is Extension:
                    return Extension([pos] + child.encodedPath, child.next), true  // Branch's divergence nibble + Extension prefix merge into new Extension
                // child is Branch: cannot merge directly, wrap divergence nibble with Extension
                return Extension([pos], child), true

            return node, true  // merge conditions not met, keep original structure
```

**Path merging example**:

```
Original structure:

Extension -> [a,3,f, next]
                      |
                   [7, 9; nil] <- Branch
                    /   \
                 [b; A] [d; B] <- Leaf

    ↓ Delete 0xa3f9d → B

Extension -> [a,3,f, next]
                  |
                [7; nil] <- Branch (only one child node, no value)
                /
              [b; A] <- Leaf

    ↓ Branch has only one child node and no value, merge into Leaf

[a,3,f,7,b; A] <- Leaf
```

#### Operation Efficiency Analysis

All three operations have time complexity $O(k)$, where $k$ is the key length (number of nibbles):

| Operation | Time Complexity | Description |
| ------ | ---------- | --------------------------------- |
| Get    | $O(k)$     | Traverses at most $k$ levels of nodes |
| Update | $O(k)$     | Traverses at most $k$ levels, may trigger path splitting |
| Delete | $O(k)$     | Traverses at most $k$ levels, may trigger path merging |

The path splitting and merging mechanisms ensure that the tree structure remains compact after dynamic operations, avoiding redundant single-branch chains.

## Summary

Merkle Tree and Patricia Trie each solve a core problem:

- **Merkle Tree** solves the **verification problem**: through Merkle Proof, a verifier only needs $O(\log n)$ hash values to prove that a piece of data belongs to the tree, without downloading the complete state. Any data tampering will cause the root hash to change, which can then be detected.
- **Patricia Trie** solves the **lookup problem**: through prefix compression, it expands each nibble of the key along the path, achieving $O(k)$ time complexity for lookup, insertion, and deletion ($k$ being the key length in nibbles), while avoiding the space waste of a plain Trie.

The three node types of Patricia Trie (Branch, Extension, Leaf) work together with the path splitting and merging mechanisms to ensure the tree structure remains compact after dynamic operations. Nibble encoding splits addresses into path units, and HP encoding resolves the length parity ambiguity and node type ambiguity that arise during nibble array serialization.

Combining the two yields the Merkle Patricia Trie — a data structure that supports both efficient lookup and efficient verification, which is the foundation of Ethereum's state storage. The next chapter will explain how Ethereum combines the two.
