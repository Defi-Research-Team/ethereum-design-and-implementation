# Merkle Patricia Trie

上一章我们分别介绍了 Merkle Tree 和 Patricia Trie 两种数据结构。Merkle Tree 将大量数据的完整性压缩到一个固定大小的根哈希中，支持对任意单条数据的高效验证；Patricia Trie 通过 Branch、Extension、Leaf 三种节点类型的组合实现前缀压缩，支持高效的键值查找、插入和删除。以太坊将二者结合，设计了 Merkle Patricia Trie（MPT），同时满足快速查找账户数据和对查询结果进行密码学验证的需求。

上一章已经详细讲解了 Patricia Trie 的三种节点类型、路径分裂与合并机制、以及 Get/Update/Delete 三种操作的递归实现，本篇在此基础上展开 MPT 特有的设计和实现：从 MPT 数据的存储与节点引用方式开始，逐步展开惰性加载机制、证明生成等核心内容，最后结合 go-ethereum 源码剖析工程实现。

## MPT 的存储

整个以太坊的状态数据目前已经达到 TB 级别，这些数据绝大部分都存储在 MPT 树中，无法全部加载到内存，需要持久化到磁盘。存储到磁盘需要解决的核心问题是：节点以什么格式存储，节点之间如何保留引用关系。

### 节点的 RLP 编码

以太坊使用 RLP 编码将节点序列化为字节数组。三种节点的 RLP 编码结构不同，解码时根据列表元素数量即可判断节点类型：

**Leaf / Extension 节点**：2 元素列表 `[encodedKey, value]`

- `encodedKey`：HP 编码后的键（COMPACT 格式），同时编码了节点类型和长度奇偶信息（详见 0x05）
- Leaf 的 `value` 是终端数据；Extension 的 `value` 是子节点引用

**Branch 节点**：17 元素列表 `[child0, child1, ..., child15, value]`

- 前 16 个元素是子节点引用，最后一个元素是 Branch 自身的值（可能为空）

### 节点引用与持久化

Branch 和 Extension 节点需要引用子节点。编码过程中，子节点以什么形式出现在父节点的 RLP 列表里？MPT 有两种方式，区别发生在 **RLP 编码层面**：

- **直接嵌入**：子节点的**完整 RLP 编码**直接作为父节点 RLP 列表的一个元素
- **哈希引用**：子节点的 **keccak256 哈希值**（32 字节）作为父节点 RLP 列表的一个元素

Branch、Extension、Leaf 都可以被嵌入或哈希引用，取决于它们的 RLP 编码长度。判定规则：

- 子节点 RLP 长度 < 32 字节 → 嵌入到父节点
- 子节点 RLP 长度 ≥ 32 字节 → 计算哈希，父节点存储哈希值
- 根节点例外：无论大小都计算哈希，作为整棵树的"数字指纹"

阈值选 32 字节是因为 keccak256 哈希值恰好 32 字节：RLP < 32 字节时直接嵌入比存 32 字节哈希更省空间且无需额外数据库读取；RLP ≥ 32 字节时存 32 字节哈希比嵌入整个节点更省空间。编码过程是**自底向上**的：先编码子节点，计算其 RLP 长度，决定嵌入还是哈希引用，再编码父节点，逐层向上。

哈希引用指向的正是子节点的 RLP 编码，因此将每个需要独立存储的节点以 `keccak256(RLP(node)) → RLP(node)` 的格式写入 key-value 数据库（底层是 LevelDB，可简单理解为磁盘中的 hash table），引用关系就自然保留下来了。只需保存根节点的哈希值（State Root），就能从数据库逐步恢复整棵树——从根哈希查数据库得根节点 RLP，解码后得到子节点引用，再从数据库加载对应节点，如此递归。

### 示例

用两个键值对演示存储过程：`"a" → "x"`，`"b" → "y"`。

键转 nibble：`"a"`(0x61) → ASCII编码 → 0x61（十六进制） → `[0x6, 0x1]`，`"b"`(0x62) → ASCII编码 → 0x62（十六进制） → `[0x6, 0x2]`。共享前缀 `[0x6]`，树结构为：

```
Extension -> [6; next]
                  |
                [1,2; nil] <- Branch
                /   \
          [; "x"]   [; "y"] <- Leaf
```

自底向上编码：

**1. 两个 Leaf 节点**

结构：`[HP编码, 值]`。Leaf 节点，路径长度 0（偶数），HP 编码为 `0x20`。

- Leaf₁：`[0x20, 0x78]` → RLP 为 `c2 20 78`（3 字节）
- Leaf₂：`[0x20, 0x79]` → RLP 为 `c2 20 79`（3 字节）
- 3 < 32 → **嵌入到 Branch 节点**

**2. Branch 节点**

结构：17 元素列表。索引 1、2 是两个 Leaf 的 RLP（各 3 字节），其余 15 个位置为空字节串 `0x80`（各 1 字节）：

- 元素总长度：15 × 1 + 2 × 3 = 21 字节
- RLP 列表前缀：`c0 + 21 = d5`
- 总 RLP 长度：1 + 21 = 22 字节 < 32 → **嵌入到 Extension 节点**

**3. Extension 节点（根节点）**

结构：`[HP编码, Branch的RLP]`。Extension 节点，路径长度 1（奇数），HP 编码为 `0x16`。

- 元素总长度：1 + 22 = 23 字节
- RLP 列表前缀：`c0 + 23 = d7`
- 总 RLP 长度：1 + 23 = 24 字节
- 根节点特殊处理：**不嵌入，计算哈希** `hash_root = keccak256(rlp_extension)`

**最终数据库状态——整个 MPT 只有一个条目：**

```
key   = hash_root (32 字节)
value = rlp_extension (24 字节)
```

恢复过程只需 1 次数据库查询：用 `hash_root` 查询得到 `rlp_extension`，解码 Extension 节点，其中嵌套了完整的 Branch RLP，Branch 中又嵌套了完整的 Leaf RLP——全部在一次解码中完成，无需额外的数据库读取。

### 当节点变大：从嵌入变为哈希引用

在上述例子中再添加 8 个键值对（第二个 nibble 从 0x3 到 0xa），Branch 现在有 10 个子节点：

- 10 个 Leaf RLP：10 × 3 = 30 字节
- 6 个空子节点 + 1 个空值：7 × 1 = 7 字节
- 元素总长度：37 字节，加 RLP 前缀共 38 字节 ≥ 32 → **Branch 变为哈希引用**

现在数据库中有两个条目：

1. `hash_root → rlp_extension`（Extension 中 Branch 从嵌入变为哈希引用）
2. `hash_branch → rlp_branch`（10 个 Leaf 仍然嵌入在 Branch 中）

恢复过程需要 2 次数据库查询：第 1 次用 `hash_root` 查询得到 `rlp_extension`，解码 Extension 节点，此时发现其子节点引用是 32 字节的哈希值而非嵌入的 RLP；第 2 次用该哈希值 `hash_branch` 查询得到 `rlp_branch`，解码 Branch 节点，其中嵌套了 10 个完整的 Leaf RLP——后续的 Leaf 数据在第二次解码中一并完成，无需更多数据库读取。

### 状态的多版本管理

到目前为止，我们讨论的是单个状态下的 MPT 存储。但 MPT 的一个核心特性是**不可变性**：每次修改不是就地更新节点，而是沿修改路径创建新节点，产生一棵新的 MPT（新的 State Root），它与旧的 MPT 会共享大量节点。旧版本的 State Root 仍然有效——它们可能被其他引用者持有，或者需要保留以支持回滚。因此还需要解决的核心问题是：**如何高效地存储这棵持续变化的树的多版本状态？**

先看状态变更的粒度。延续上面的例子，MPT 中有 10 个键值对，Branch 节点以哈希引用方式存储。假设修改了其中一个 Leaf 的值，级联效应如下：

1. Leaf 变了 → 哈希变了 → 需要写入新的 Leaf 条目
2. Branch 的子节点引用变了 → RLP 变了 → 哈希变了 → 需要写入新的 Branch 条目
3. Extension（根节点）同理 → 需要写入新的 Extension 条目

但注意：10 个 Leaf 中有 9 个没变，它们不需要任何更新。变化只沿着被修改路径的祖先链向上传播，两个相邻版本的 State Root 之间，绝大多数节点是共享的。

#### hashdb：以节点哈希为键

hashdb 采用 `keccak256(RLP(node)) → RLP(node)` 的存储方式——正是前面"节点引用与持久化"中描述的方式。查询时，从 State Root 出发，每遇到一个哈希引用，直接用 32 字节哈希值查数据库，一次定位。

hashdb 的优势是 **内容寻址天然去重**：如果两个 State Root 共享同一个节点（哈希相同），它们指向同一条数据库记录。上面例子中那 9 个未变的 Leaf，无论被多少个 State Root 引用，在 hashdb 中只占一个条目。

问题出在 **被修改路径的级联更新**。Branch 变了，新 Branch 有新哈希，写入新条目；旧 Branch 的条目因为键（哈希）不同，不会被覆盖，仍然留在数据库中。Extension（根节点）同理。这些旧条目无法轻易清理——因为 hashdb 不知道一条记录属于哪个 State Root，无法判断"哪些旧条目已经不被任何 State Root 引用"。只要还需要保留旧版本的 State Root，这些旧条目就不能删。结果：随着版本不断累积，被修改过的路径留下大量旧条目，磁盘占用持续膨胀。

#### pathdb：以状态根和路径为键

pathdb 的设计出发点是 hashdb 无法感知节点的"位置"。如果用 `(stateRoot, 节点路径)` 作为存储键，就可以按版本管理同一路径上的节点：

```
pathdb 存储：
  (stateRoot₁, [0x6]) → {hash: h₁, blob: RLP(branch_v1)}
  (stateRoot₂, [0x6]) → {hash: h₂, blob: RLP(branch_v2)}
```

同一路径 `[0x6]` 在不同 State Root 下有不同版本。pathdb 采用增量存储：每个 State Root 只记录相比前一个版本变化的节点。未变化的路径不需要新条目——9 个未变的 Leaf 在 `stateRoot₂` 下没有条目。查询时，先查 `stateRoot₂`，如果没有找到对应路径的条目，就向更旧的版本回退，直到找到为止。这是一种"层叠"查找：从最新层开始，逐层回退，首次命中即为当前版本的数据。写操作因此很高效——只写变化的节点；读操作的代价是可能需要多次回退查找，但实际上回退次数有限（每层最多查一次），且热点数据通常在最新层就能命中。

pathdb 另一个代价是查询时需要同时知道节点的路径。但 MPT 的递归遍历过程中路径是自然产生的（递归每深入一层，路径就延伸一个 nibble），所以这个代价可以忽略。

go-ethereum 默认使用 pathdb，因为它更适合 MPT 频繁产生新版本 State Root、需要回滚到历史版本的场景。

## 惰性加载机制

上一节我们知道，MPT 的节点以 `keccak256(RLP(node)) → RLP(node)` 的方式持久化在磁盘数据库中。对节点的查询和修改需要在内存中进行，那么一个自然的问题是：怎样把需要的节点加载到内存？

最直觉的做法是在创建 Trie 对象时递归加载整棵树。但这在以太坊中不可行：完整状态以 TB 计，节点数量巨大，而绝大多数场景下只需访问极小一部分数据——例如处理一笔转账交易时，只需读写发送方和接收方的账户数据，大约十几个节点。因此需要一种"按需加载"的机制。

### MPT 节点的内存表示

在理解按需加载方案之前，需要先了解 MPT 在内存中如何表示节点。go-ethereum 定义了五种逻辑节点类型，以下是它们的抽象数据结构（简化后的核心字段）：

```
Branch {
    children[17]: NodeRef   // 16 个子节点引用 + 1 个值
    flag: NodeFlag          // 状态标志
}

Extension {
    key:  byte[]            // 共享前缀（HEX 格式）
    child: NodeRef          // 子节点引用
    flag: NodeFlag          // 状态标志
}

Leaf {
    key:  byte[]            // 键的剩余部分（HEX 格式，带终止符）
    value: byte[]           // 终端数据
    flag: NodeFlag          // 状态标志
}

HashNode {
    hash: byte[32]          // 磁盘节点的 keccak256 哈希值
}

ValueNode {
    data: byte[]            // 终端值数据
}
```

Branch、Extension、Leaf 对应 0x05 中讲的三种 Patricia Trie 节点。后两种是 MPT 新增的用于工程实现的优化类型：

- **HashNode**：一个 32 字节的哈希值，代表"这个位置有一个节点，但它还在磁盘上，还没加载到内存"。它是惰性加载的核心——作为磁盘节点的"占位符"
- **ValueNode**：一段原始字节数据，是 Leaf 节点中的终端值

在内存中的 Trie 里，一个 Branch 节点的 `children` 数组可能混合着各种类型的引用：已加载的子节点（Branch/Extension/Leaf）、尚未加载的 HashNode、以及 nil（空槽位）。

**NodeFlag** 是每个节点附带的状态标志：

```
NodeFlag {
    hash:  byte[32]    // 该节点的缓存哈希
    dirty: bool        // 该节点是否被修改过
}
```

两个字段的用途：

- **hash 缓存**：节点的哈希值是 `keccak256(RLP(node))`，计算成本不低，将哈希结果缓存后避免重复计算。对于未被修改的节点，哈希值不会变，所以直接返回缓存的哈希即可
- **dirty 标志**：MPT 中的节点可能被 Update/Delete 操作修改，在适当的时机需要把修改过的节点写回数据库，但未修改的节点无需重新写入（避免浪费 I/O）。dirty 标记哪些节点需要写回

### 按需加载的工作机制

理解了节点的内存表示后，按需加载的机制就容易理解了：**用 HashNode 作为占位符，只在操作遍历到该位置时才从数据库加载真实节点。**

**初始状态**：Trie 对象创建时，只有根节点被加载。根节点的 `children` 中，哈希引用类型的子节点以 HashNode 形式存在——只保存 32 字节的哈希值，不加载实际内容。

**触发时机**：当 Get/Update/Delete 操作递归遍历到某个子节点，发现它是 HashNode 时，通过其中的哈希值从数据库加载对应的 RLP 编码，解码为内存中的真实节点（Branch/Extension/Leaf），替换掉原来的 HashNode。

**示例**：假设 MPT 中存储了 3 个账户：

```
key: 0xa1... → value: 100 ETH
key: 0xb3... → value: 200 ETH
key: 0xc7... → value: 300 ETH
```

Trie 结构（简化）：

```
            Branch (root)
           /    |    \
        [0xa] [0xb] [0xc]
          |     |     |
        Leaf   Leaf   Leaf
```

查询 key `0xb3...` 的过程：

```
步骤 1：加载根 Branch 节点
        root.children = [
            0xa: HashNode(h_a),    ← 子节点在磁盘上
            0xb: HashNode(h_b),    ← 子节点在磁盘上
            0xc: HashNode(h_c),    ← 子节点在磁盘上
        ]

步骤 2：key 首个 nibble 为 0xb，需要访问 children[0xb]
        发现是 HashNode(h_b)
        → 从数据库加载 h_b 对应的节点
        → 解码为 Leaf 节点
        → 替换 children[0xb] = Leaf(...)

步骤 3：在 Leaf 节点中匹配剩余 key
        → 匹配成功，返回 200 ETH
```

整个查询只加载了根节点和目标 Leaf，key `0xa` 和 `0xc` 对应的子节点始终停留在磁盘上（以 HashNode 占位）。如果接下来查询 key `0xa1...`，只需再加载 `h_a` 对应的节点，`h_c` 仍然是 HashNode。

惰性加载的代价是额外的数据库 I/O：每次 Get 操作可能触发路径上每个 HashNode 一次数据库读取。对于深度为 $d$ 的路径，最多需要 $d$ 次读取。go-ethereum 通过 Prefetch 预加载（提前加载一组键路径上的所有节点）和批量操作（多个操作共享已加载的节点）来缓解。

### 节点的完整生命周期

惰性加载只解决了一半问题——按需把节点从磁盘读进内存。但以太坊不只是查询状态，还会修改状态，例如每笔转账交易都会改变发送方和接收方的余额。修改首先发生在内存中，并需要在合适的时机写回磁盘，如果不落盘，下次重启数据就丢了。

一个节点从被加载到最终写回磁盘，经历以下生命周期：

**加载（Load）**：操作遍历到某个 HashNode 时，从数据库加载真实节点，替换 HashNode。此时节点的 `dirty = false`（因为还没被修改），`hash` 缓存了上次 Commit 时计算的哈希值（从磁盘加载的节点一定有缓存哈希）。

**修改（Modify）**：Update 或 Delete 操作改变了节点的内容——可能是更新了 Leaf 的 value，也可能是 Branch 的某个子节点被替换。被修改的节点以及它所有祖先节点的 `dirty` 被标记为 `true`（因为祖先节点的子节点引用变了，它们也需要重新计算哈希和重新写入）。

**提交（Commit）**：将内存中的脏节点持久化到数据库。以太坊在处理完一个区块中的所有交易后，调用一次 `Trie.Commit()`，将本区块产生的所有状态变更一次性写入磁盘。Commit 的步骤：

1. 递归遍历 Trie，找到所有 `dirty = true` 的节点
2. 将每个脏节点编码为 RLP 格式
3. 计算节点的哈希值（存入 nodeFlag.hash 缓存）
4. 将 (hash, RLP) 写入数据库
5. 将内存中的已提交节点替换为 HashNode（释放内存）

**释放（Release）**：Commit 后，脏节点对应的内存被释放，只保留 HashNode 引用。下次访问这些节点时，需要重新从数据库加载。这确保了内存使用与 Trie 的总大小无关，只与当前活跃的节点数量相关。

继续用上面 3 个账户的例子，假设执行一笔交易，将 key `0xb3...` 的余额从 200 ETH 改为 150 ETH：

```
                    Branch (root, dirty=true) ← 子节点变了，根也变脏
                   /    |    \
                [0xa] [0xb] [0xc]
                  |     |     |
    HashNode(h_a)     Leaf    HashNode(h_c)
                   (dirty=true) ← 只有这个 Leaf 被修改
                   value = 150 ETH
```

Commit 时，递归遍历发现两个脏节点：

```
1. Leaf(0xb3..., 150 ETH)  → RLP 编码 → keccak256 → h_b'
                                   写入数据库：h_b' → RLP(Leaf)
                                   内存中替换为 HashNode(h_b')

2. Branch(root)            → RLP 编码 → keccak256 → h_root'
                                   写入数据库：h_root' → RLP(Branch)
                                   内存中替换为 HashNode(h_root')
```

Commit 后，内存中只剩 `HashNode(h_root')` 一个引用。key `0xa` 和 `0xc` 对应的节点全程未参与——既未被加载，也未被提交。

可以认为内存中的 Trie 是磁盘上持久状态的一个"工作副本"，只包含当前操作涉及的少量节点。操作完成后，通过 Commit 将变更同步回磁盘，然后释放内存。

## 证明生成与验证

MPT 本身也是一棵 Merkle Tree，它提供的另一个核心功能就是在不拥有整棵树的情况下，验证某个数据块确实属于这棵树。

### 证明的基本概念

MPT 的证明机制是 Merkle Tree 证明的自然扩展。在 Merkle Tree 中，证明由从叶子到根路径上的兄弟节点哈希组成；在 MPT 中，证明由从根到目标节点的路径上所有节点组成。验证者拥有可信的根哈希，通过证明重建路径，最终验证计算出的根哈希是否与可信根哈希一致。

MPT 支持两种证明：

- **存在性证明**：证明某个键值对确实存在于 MPT 中
- **非存在性证明**：证明某个键不存在于 MPT 中

### Prove 操作

Prove 操作生成指定键的 Merkle 证明。证明数据是从根节点到目标键路径上的所有节点的 RLP 编码。

**算法概述**：

1. 从根节点开始，将键转换为 HEX 格式
2. 遍历从根到目标节点的路径，收集路径上的所有节点
3. 将每个节点的 RLP 编码以哈希为键存入证明数据库

**示例**：为键 `0xa3f9d` 生成证明

假设 MPT 结构如下：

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

证明收集过程：

```
步骤 1: 收集根 Branch 节点
        hash(rootBranch) → RLP(rootBranch)

步骤 2: 进入 [0xa] 的 Extension 节点
        hash(extNode) → RLP(extNode)

步骤 3: 进入内层 Branch 节点
        hash(innerBranch) → RLP(innerBranch)

步骤 4: 进入 [0x9] 的 Leaf 节点
        hash(leafB) → RLP(leafB)
```

最终证明包含 4 个节点的 RLP 编码，每个节点通过哈希值索引。

### VerifyProof 操作

VerifyProof 操作验证键值对是否属于 MPT。验证者只需要可信的根哈希、目标键和证明数据。

**算法概述**：

1. 从根哈希开始，通过根哈希从证明数据库中查找根节点
2. 解码根节点，沿目标键的 nibble 方向前进
3. 遇到哈希引用时，用该哈希从证明数据库查找下一层节点——查找成功即隐式验证了该节点与期望哈希一致
4. 重复步骤 2-3，直到到达终端节点

验证过程的核心保证：每一步查找都通过哈希值定位节点，如果证明数据被篡改（节点内容与哈希不匹配），查找就会失败。

### 存在性证明

存在性证明验证键值对确实存在于 MPT 中。验证步骤：

1. 从根哈希出发，沿目标键的 nibble 逐层前进
2. 每到达一个节点，根据节点类型消耗键的 nibble：Branch 消耗 1 个，Extension 消耗整个前缀
3. 最终到达终端节点，若路径完全匹配则提取值
4. 每一步都通过证明数据库中的哈希查找隐式完成验证

### 非存在性证明

非存在性证明验证某个键不存在于 MPT 中。这比存在性证明稍复杂，因为有三种情况可以证明键不存在：

**情况 1：路径中断**

遍历过程中，到达一个 Branch 节点，但目标 nibble 对应的子节点为空：

```
Branch(
  0x7: → Leaf([0xb], A),
  其余: ∅,    ← 目标 nibble 0x9 对应的位置为空
  v: ∅
)
```

验证者确认目标 nibble 位置为空，键不存在。

**情况 2：前缀不匹配**

遍历过程中，到达一个 Extension 节点，但目标键的 nibble 与 Extension 的前缀不匹配：

```
Extension([0x3, 0xf], → Branch)
目标键在 pos 处的 nibble 是 0x5，与 0x3 不匹配
```

验证者确认前缀不匹配，键不存在。

**情况 3：Leaf 路径不匹配**

遍历过程中，到达一个 Leaf 节点，但目标键的剩余路径与 Leaf 的路径不完全匹配：

```
Leaf([0x7, 0xb], A)
目标键的剩余路径是 [0x7, 0xc]，与 [0x7, 0xb] 不匹配
```

验证者确认路径不匹配，键不存在。

非存在性证明的关键：证明数据包含了足够的节点信息，使得验证者可以确认路径在某个点中断或与现有节点不匹配，从而证明键不存在。

### VerifyRangeProof 操作

VerifyRangeProof 验证一组连续键值对的正确性。这是一个批量验证操作，比逐个验证更高效。

**应用场景**：

当需要验证一段连续的键值对（如区块中某个地址范围的所有存储数据）时，逐个验证会产生大量重复的证明数据。VerifyRangeProof 可以用一份证明验证整段数据。

**算法概述**：

1. 验证起始键的证明，确认它是范围中的第一个键
2. 验证所有中间键值对按照正确顺序排列
3. 验证结束键的证明，确认它是范围中的最后一个键
4. 验证所有键值对属于同一棵 MPT

**边界检查**：

VerifyRangeProof 需要验证：

- `firstKey` 确实是范围内的第一个键（前一个键不在范围内）
- `lastKey` 确实是范围内的最后一个键（后一个键不在范围内）
- 所有中间键按字典序排列

### 证明的效率

证明包含从根到目标节点路径上的所有节点。路径长度取决于键的长度和树的结构。对于以太坊地址（40 nibble），最坏情况下路径长度为 40 层，每层一个节点。但由于 Extension 节点的前缀压缩，实际路径远少于 40 层。

假设以太坊状态树有 100 万个账户：树的高度约为 $\log_{16}(1{,}000{,}000) \approx 5$（因为 Branch 是 16-ary），加上 Extension 节点的压缩，典型路径长度约为 5-10 层，每个节点的 RLP 编码大小约为 100-500 字节，总证明大小约为 1-5 KB。

**验证的时间复杂度**：

- VerifyProof：$O(k)$，$k$ 是键的长度（nibble 数量）
- VerifyRangeProof：$O(n \times k)$，$n$ 是键值对数量，$k$ 是键的平均长度

## go-ethereum 中的实现

前面我们讲解了 MPT 的理论设计，包括数据存储与节点引用、惰性加载和证明生成。现在让我们深入 go-ethereum 源码，看看这些设计是如何在实际工程中落地的。

go-ethereum 的 MPT 实现涉及两个核心包：`trie/` 包实现 Trie 数据结构和算法，`triedb/` 包实现节点的持久化存储。本节按照编码、存储、Trie 结构、特殊优化的顺序展开。

### 编码实现

编码函数定义在 `trie/encoding.go` 中，实现了三种格式（KEYBYTES、HEX、COMPACT）之间的转换。KEYBYTES 是原始键的字节序列，不包含任何额外信息，是大多数 API 函数的输入格式；HEX 是将每个字节拆为两个 nibble 并在末尾附加可选终止符的格式，用于内存中的节点表示；COMPACT 即 HP 编码，包含键字节和类型/奇偶标志，用于节点的磁盘存储。

**keybytesToHex**——KEYBYTES → HEX。将每个字节拆为两个 nibble，末尾添加终止符 `0x10`：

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

`keybytesToHex` 总是添加终止符，返回的是 Leaf 节点的 HEX 格式。如果需要 Extension 节点的 HEX 格式，需要在使用时移除终止符。

**hexToCompact**——HEX → COMPACT。将 nibble 序列打包为字节序列，同时编码节点类型和长度奇偶信息：

```go
// trie/encoding.go:37
func hexToCompact(hex []byte) []byte {
	terminator := byte(0)
	if hasTerm(hex) {
		terminator = 1           // Leaf 节点，设置终止标志
		hex = hex[:len(hex)-1]   // 移除终止符 0x10
	}
	buf := make([]byte, len(hex)/2+1)
	buf[0] = terminator << 5     // 标志字节：终止位在第 5 位
	if len(hex)&1 == 1 {
		buf[0] |= 1 << 4         // 奇数长度标志
		buf[0] |= hex[0]         // 第一个 nibble 编入首字节
		hex = hex[1:]
	}
	decodeNibbles(hex, buf[1:])  // 剩余 nibble 两两打包
	return buf
}
```

`terminator << 5` 对应标志 nibble 中的节点类型位（$2\mathbf{t}$），`1 << 4` 对应长度奇偶位。首字节实际取值为：0x00（偶数扩展）、0x10（奇数扩展）、0x20（偶数叶子）、0x30（奇数叶子），其高 4 位即上一章表格中的标志 nibble 值（0x0、0x1、0x2、0x3）。

**compactToHex**——COMPACT → HEX。实现巧妙：先用 `keybytesToHex` 将整个字节数组（包括标志字节）拆成 nibble，然后根据标志位调整：

```go
// trie/encoding.go:82
func compactToHex(compact []byte) []byte {
	if len(compact) == 0 {
		return compact
	}
	base := keybytesToHex(compact)
	// 非叶子节点（base[0] < 2）去掉 keybytesToHex 自动添加的终止符
	if base[0] < 2 {
		base = base[:len(base)-1]
	}
	// 根据奇偶位决定去掉几个 nibble
	chop := 2 - base[0]&1
	return base[chop:]
}
```

`base[0]&1` 提取奇偶位，偶数时 `chop = 2`（去掉标志 + 补零），奇数时 `chop = 1`（只去掉标志）。注意 `base[0] < 2` 的判断：`keybytesToHex` 将首字节拆为两个 nibble，`base[0]` 是首字节的高 nibble。Extension 节点的高 nibble 为 0 或 1，需要去掉 `keybytesToHex` 自动添加的终止符；Leaf 节点的高 nibble 为 2 或 3，终止符是有意义的，保留。

**辅助函数**：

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

编码相关的内容主要是 0x05 中 HP 编码的实现，如有疑惑可回顾上一章对应部分。

### 数据库设计

Trie 的节点需要持久化到磁盘，go-ethereum 将存储逻辑抽象为接口层和实现层。

#### 接口定义

数据库接口定义在 `triedb/database/database.go` 中：

```go
// triedb/database/database.go:25
// NodeReader 从数据库读取单个节点
type NodeReader interface {
	Node(owner common.Hash, path []byte, hash common.Hash) ([]byte, error)
}

// triedb/database/database.go:37
// NodeDatabase 提供特定状态根的 NodeReader
type NodeDatabase interface {
	NodeReader(stateRoot common.Hash) (NodeReader, error)
}
```

`NodeReader` 读取单个节点，需要三个参数：

- `owner`：Trie 的所有者（账户地址的哈希，区分不同账户的存储树）
- `path`：节点在 Trie 中的路径（nibble 序列）
- `hash`：节点的哈希值（用于验证）

`NodeDatabase` 是工厂接口，根据状态根创建对应的 `NodeReader`。不同的状态根对应不同的 Trie 状态快照。

#### Database 结构体

`Database` 是存储层的主要入口，定义在 `triedb/database.go` 中：

```go
// triedb/database.go:85
type Database struct {
	disk      ethdb.Database    // 持久化存储（LevelDB）
	config    *Config           // 配置（选择 hashdb 或 pathdb）
	preimages *preimageStore    // 哈希原像缓存
	backend   backend           // 后端实现（hashdb 或 pathdb）
}
```

`backend` 是一个接口，对应 hashdb 或 pathdb 两种实现。`Database` 在初始化时根据配置选择后端。

#### Reader

`Reader` 是 Trie 直接使用的读取器，定义在 `trie/trie_reader.go` 中，封装了底层的 `NodeReader`：

```go
// trie/trie_reader.go:27
type Reader struct {
	owner  common.Hash
	reader database.NodeReader
	banned map[string]struct{} // 禁止加载的节点路径（用于测试）
}

// trie/trie_reader.go:57
func (r *Reader) Node(path []byte, hash common.Hash) ([]byte, error) {
	if _, ok := r.banned[string(path)]; ok {
		return nil, &MissingNodeError{Owner: r.owner, Path: path, Hash: hash}
	}
	return r.reader.Node(r.owner, path, hash)
}
```

Reader 在 `NodeReader` 之上增加了一层 banned 过滤——被标记为 banned 的路径直接返回错误，避免无意义的数据库查询。

#### hashdb 后端

hashdb 实现位于 `triedb/hashdb/database.go`，对应上节介绍的以节点哈希为键的存储方式。它的实现最简洁——写入时以 `keccak256(RLP(node))` 为键存入 LevelDB，读取时直接用哈希值查询。

#### pathdb 后端

pathdb 实现位于 `triedb/pathdb/`，对应上节介绍的以 `(stateRoot, path)` 为键的存储方式。相比 hashdb，它的实现更复杂：需要维护多层状态之间的差异，处理版本间的继承关系（查询时如果当前 State Root 下没有某个路径的条目，需要回溯到更早的版本）。

### Trie 结构

#### 节点定义

节点类型定义在 `trie/node.go` 中。go-ethereum 用四种类型实现了所有节点：

```go
// trie/node.go:30
type node interface {
	cache() (hashNode, bool) // 返回缓存的哈希和脏标记
	encode(w rlp.EncoderBuffer)
	fstring(string) string
}

// trie/node.go:37
type (
	fullNode struct {
		Children [17]node // 16 个子节点 + 1 个值槽位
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

**shortNode 统一 Extension 和 Leaf**：go-ethereum 没有为 Extension 和 Leaf 定义独立的类型，而是用 `shortNode` 统一表示。区分方式是 `hasTerm(n.Key)`：

- `hasTerm(Key)` 为 `true`（Key 以 `0x10` 结尾）→ Leaf 节点，`Val` 是 `valueNode`
- `hasTerm(Key)` 为 `false` → Extension 节点，`Val` 是子节点引用

这个设计的关键在于：Extension 和 Leaf 的 RLP 编码都是 2 元素列表，结构完全一致，区别仅在 Key 的编码方式。用同一个 struct 表示消除了代码重复。

| 理论定义  | go-ethereum                  | 区别                        |
| --------- | ---------------------------- | --------------------------- |
| Branch    | fullNode                     | Children 是 `[17]node` 数组 |
| Extension | shortNode（hasTerm = false） | Key 是 HEX 编码             |
| Leaf      | shortNode（hasTerm = true）  | Key 带 0x10 终止符          |
| —         | hashNode                     | 工程类型：惰性加载引用      |
| —         | valueNode                    | 工程类型：终端数据包装      |

**nodeFlag**：

```go
// trie/node.go:79
type nodeFlag struct {
	hash  hashNode // 缓存的哈希值
	dirty bool     // 是否有未提交的修改
}
```

`hash` 缓存节点上次计算的哈希值，避免 Commit 时重复计算；`dirty` 标记节点是否被修改，Commit 只处理脏节点。

#### 节点编解码

`decodeNode` 根据列表元素数量判断节点类型：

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
		return decodeShort(hash, elems) // 2 元素 → Extension 或 Leaf
	case 17:
		return decodeFull(hash, elems)  // 17 元素 → Branch
	default:
		return nil, fmt.Errorf("invalid number of list elements: %v", c)
	}
}
```

`decodeShort` 通过 `hasTerm` 区分 Extension 和 Leaf：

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

`decodeRef` 解析子节点引用，根据 RLP 类型判断嵌入节点、空节点还是哈希引用：

```go
// trie/node.go:218
func decodeRef(buf []byte) (node, []byte, error) {
	kind, val, rest, _ := rlp.Split(buf)
	switch {
	case kind == rlp.List:
		return decodeNodeUnsafe(nil, buf)      // 嵌入节点
	case kind == rlp.String && len(val) == 0:
		return nil, rest, nil                   // 空节点
	case kind == rlp.String && len(val) == 32:
		return hashNode(val), rest, nil         // 哈希引用
	default:
		return nil, nil, fmt.Errorf("invalid RLP string size %d", len(val))
	}
}
```

嵌入节点的 RLP 长度必须小于 32 字节（通过 `hashLen` 常量检查）。

#### Trie 结构体

```go
// trie/trie.go:41
type Trie struct {
	root           node           // 根节点
	owner          common.Hash    // 所有者（区分账户存储树）
	committed      bool           // 是否已 Commit（Commit 后不可用）
	unhashed       int            // 未哈希的叶子数量
	uncommitted    int            // 未提交的修改数量
	reader         *Reader        // 数据库读取器
	opTracer       *opTracer      // 追踪插入/删除操作
	prevalueTracer *PrevalueTracer // 追踪节点的原始值
}
```

构造函数从数据库加载根节点：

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

`newFlag` 为新创建或修改的节点生成脏标志：

```go
// trie/trie.go:66
func (t *Trie) newFlag() nodeFlag {
	return nodeFlag{dirty: true}
}
```

#### 惰性加载

惰性加载通过两个函数实现。`resolve` 是安全包装，处理已加载和未加载两种情况：

```go
// trie/trie.go:674
func (t *Trie) resolve(n node, prefix []byte) (node, error) {
	if n, ok := n.(hashNode); ok {
		return t.resolveAndTrack(n, prefix)
	}
	return n, nil // 已加载，直接返回
}
```

`resolveAndTrack` 执行实际的数据库加载和追踪：

```go
// trie/trie.go:681
func (t *Trie) resolveAndTrack(n hashNode, prefix []byte) (node, error) {
	blob, err := t.reader.Node(prefix, common.BytesToHash(n))
	if err != nil {
		return nil, err
	}
	t.prevalueTracer.Put(prefix, blob) // 记录原始值，用于 commit 时追踪变更
	return decodeNodeUnsafe(n, blob)
}
```

`resolveAndTrack` 做三件事：(1) 通过 Reader 从数据库加载节点 RLP；(2) 记录原始值到 prevalueTracer（Commit 时需要知道节点之前的值）；(3) 解码为内存节点。注意使用 `decodeNodeUnsafe` 而非 `decodeNode`——因为从数据库读出的 blob 不会被修改，无需深拷贝。

#### 核心操作

上一章已经讲解了 Get、Update、Delete 的抽象算法。go-ethereum 在此基础上集成了惰性加载，所有递归函数都增加了处理 `hashNode` 的分支。此外，insert 和 delete 多了一个 `prefix` 参数——它记录从根到当前节点的路径，供 pathdb 定位和变更追踪使用。`key` 则是剩余的 nibble 序列，递归中不断缩短。

**get 递归函数**：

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
			return nil, n, false, nil  // 前缀不匹配
		}
		value, newnode, didResolve, err = t.get(n.Val, key, pos+len(n.Key))
		if err == nil && didResolve {
			n.Val = newnode  // 替换已解析的节点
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

`didResolve` 返回值的作用：当惰性加载发生时，解析出的节点需要替换父节点中的 hashNode 引用，避免下次访问时重复加载。

**insert 递归函数**：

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
			// 完全匹配，递归更新子节点
			dirty, nn, _ := t.insert(n.Val, append(prefix, key[:matchlen]...), key[matchlen:], value)
			if !dirty { return false, n, nil }
			return true, &shortNode{n.Key, nn, t.newFlag()}, nil
		}
		// 部分匹配，路径分裂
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

insert 的核心逻辑是路径分裂：当新键与现有 shortNode 部分匹配时，在分叉点创建 Branch 节点，两条路径分别成为 Branch 的子节点。

**delete 递归函数**：

```go
// trie/trie.go:511
func (t *Trie) delete(n node, prefix, key []byte) (bool, node, error) {
	switch n := n.(type) {
	case *shortNode:
		matchlen := prefixLen(key, n.Key)
		if matchlen < len(n.Key) {
			return false, n, nil    // 前缀不匹配
		}
		if matchlen == len(key) {
			return true, nil, nil   // 完全匹配，删除节点
		}
		dirty, child, _ := t.delete(n.Val, append(prefix, key[:len(n.Key)]...), key[len(n.Key):])
		if !dirty { return false, n, nil }
		switch child := child.(type) {
		case *shortNode:
			// 路径合并：子节点也是 shortNode，合并前缀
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
		// 只剩一个子节点时，合并为 shortNode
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

delete 的核心逻辑是路径合并：当 Branch 节点只剩一个子节点且自身无值时，将 Branch 合并为 shortNode，合并前缀 nibble。

#### Commit 过程

Commit 分两个阶段：先计算所有脏节点的哈希，再收集脏节点写入数据库。

**第一阶段：哈希计算**（`trie/hasher.go`）。

hasher 使用 `sync.Pool` 管理，避免频繁内存分配：

```go
// trie/hasher.go:30
type hasher struct {
	sha      crypto.KeccakState
	tmp      []byte
	encbuf   rlp.EncoderBuffer
	parallel bool // 是否并行哈希子节点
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

`hash` 函数是核心，决定节点是嵌入还是哈希引用：

```go
// trie/hasher.go:59
func (h *hasher) hash(n node, force bool) []byte {
	if hash, _ := n.cache(); hash != nil {
		return hash // 使用缓存
	}
	switch n := n.(type) {
	case *shortNode:
		enc := h.encodeShortNode(n)
		if len(enc) < 32 && !force {
			buf := make([]byte, len(enc))
			copy(buf, enc)
			return buf // 小于 32 字节，嵌入父节点
		}
		hash := h.hashData(enc)
		n.flags.hash = hash
		return hash
	case *fullNode:
		enc := h.encodeFullNode(n)
		if len(enc) < 32 && !force {
			buf := make([]byte, len(enc))
			copy(buf, enc)
			return buf // 小于 32 字节，嵌入父节点
		}
		hash := h.hashData(enc)
		n.flags.hash = hash
		return hash
	case hashNode:
		return n // 已是哈希，直接返回
	}
}
```

`force` 参数用于根节点——根节点无论大小都需要计算哈希。

`encodeShortNode` 区分 Leaf 和 Extension：

```go
// trie/hasher.go:108
func (h *hasher) encodeShortNode(n *shortNode) []byte {
	if hasTerm(n.Key) {
		// Leaf：Val 直接存储值
		var ln leafNodeEncoder
		ln.Key = hexToCompact(n.Key)
		ln.Val = n.Val.(valueNode)
		ln.encode(h.encbuf)
		return h.encodedBytes()
	}
	// Extension：Val 递归哈希子节点
	var en extNodeEncoder
	en.Key = hexToCompact(n.Key)
	en.Val = h.hash(n.Val, false)
	en.encode(h.encbuf)
	return h.encodedBytes()
}
```

`encodeFullNode` 支持并行哈希子节点——当子节点数量较多时，为每个子节点启动独立的 goroutine：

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
		fn.Children[16] = n.Children[16].(valueNode) // value 槽位直接嵌入，不哈希
	}
	fn.encode(h.encbuf)
	fnEncoderPool.Put(fn)
	return h.encodedBytes()
}
```

**第二阶段：收集脏节点**（`trie/committer.go`）。

```go
// trie/committer.go:30
type committer struct {
	nodes       *trienode.NodeSet  // 脏节点集合
	tracer      *PrevalueTracer    // 原始值追踪
	collectLeaf bool               // 是否收集叶子节点
}
```

`commit` 递归提交脏节点，将它们替换为 hashNode：

```go
// trie/committer.go:51
func (c *committer) commit(path []byte, n node, parallel bool) node {
	hash, dirty := n.cache()
	if hash != nil && !dirty {
		return hash // 干净节点，返回缓存的哈希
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

`store` 判断节点是嵌入还是独立存储：

```go
// trie/committer.go:133
func (c *committer) store(path []byte, n node) node {
	var hash, _ = n.cache()
	if hash == nil {
		// 嵌入节点（< 32 字节），不独立存储
		// 如果之前存在于数据库中，标记为删除
		origin := c.tracer.Get(path)
		if len(origin) != 0 {
			c.nodes.AddNode(path, trienode.NewDeletedWithPrev(origin))
		}
		return n
	}
	// 独立存储节点
	nhash := common.BytesToHash(hash)
	c.nodes.AddNode(path, trienode.NewNodeWithPrev(nhash, nodeToBytes(n), c.tracer.Get(path)))
	return hash
}
```

**Trie.Commit 方法**串联两个阶段：

```go
// trie/trie.go:727
func (t *Trie) Commit(collectLeaf bool) (common.Hash, *trienode.NodeSet) {
	defer func() { t.committed = true }()

	if t.root == nil { /* 空树处理... */ }
	rootHash := t.Hash() // 第一阶段：哈希所有脏节点

	if hashedNode, dirty := t.root.cache(); !dirty {
		t.root = hashedNode
		return rootHash, nil // 无脏节点
	}
	// 第二阶段：收集并提交脏节点
	nodes := trienode.NewNodeSet(t.owner)
	t.root = newCommitter(nodes, t.prevalueTracer, collectLeaf).Commit(t.root, t.uncommitted > 100)
	t.uncommitted = 0
	return rootHash, nodes
}
```

并行提交的阈值是 `t.uncommitted > 100`——当未提交的修改超过 100 时，子节点的提交会并行执行。

#### 证明实现

证明函数定义在 `trie/proof.go` 中。

**Prove** 遍历从根到目标键的路径，收集节点 RLP：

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

注意 Prove 遇到 hashNode 时直接通过 Reader 加载，不使用 `resolveAndTrack`——因为证明操作只是读取，不需要追踪变更。嵌入节点（< 32 字节）通常不单独放入证明，因为它们已包含在父节点的 RLP 中，但根节点例外——根节点必须包含在证明中作为验证起点。

**VerifyProof** 从根哈希逐层验证：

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
			return nil, nil      // 键不存在
		case hashNode:
			key = keyrest
			copy(wantHash[:], cld)
		case valueNode:
			return cld, nil      // 找到值
		}
	}
}
```

验证逻辑简洁：循环查找、解码、前进，每一步都通过 `wantHash` 验证节点哈希与期望值一致，确保证明未被篡改。

### 特殊优化的 Trie

#### StateTrie

以太坊的账户地址是用户可控的。如果直接用地址作为 MPT 的键，攻击者可以构造一系列前缀越来越长的地址，使 MPT 退化为一条长链（深度攻击）。StateTrie 的解决方案是对地址进行 keccak256 哈希，用哈希值作为 MPT 的键。StateTrie 定义在 `trie/secure_trie.go` 中：

```go
// trie/secure_trie.go:66
type StateTrie struct {
	trie        Trie
	db          database.NodeDatabase
	preimages   preimageStore
	secKeyCache map[common.Hash][]byte // hash → 原始地址缓存
}
```

StateTrie 在每次访问前自动将地址哈希化：

```go
// trie/secure_trie.go:104
func (t *StateTrie) MustGet(key []byte) []byte {
	return t.trie.MustGet(crypto.Keccak256(key))
}
```

`crypto.Keccak256(key)` 对地址做哈希，用哈希值作为 Trie 的键。由于 keccak256 的输出是伪随机的，哈希化后的键均匀分布在键空间中，攻击者无法构造出共享长前缀的键。

`secKeyCache` 缓存 `hash → 原始地址` 的映射，避免重复哈希计算，同时支持从哈希值恢复原始地址（反向查找）。由于 keccak256 是单向哈希函数，反向查找完全依赖于缓存——如果某个地址从未被访问过，就无法从哈希值恢复。

#### StackTrie

StackTrie 定义在 `trie/stacktrie.go` 中，是一种内存高效的 Trie 变体。核心约束是**键必须按字典序插入**——这允许在确定某个子树不会再被访问时，立即计算其哈希并释放内存。

**stNode 结构体**：

```go
// trie/stacktrie.go:121
type stNode struct {
	typ      uint8       // 节点类型
	key      []byte      // 键（Leaf/Extension）
	val      []byte      // 值（Leaf: 数据; Hashed: 哈希）
	children [16]*stNode // 子节点（Branch）
}

const (
	emptyNode  = iota // 空
	branchNode        // 分支
	extNode           // 扩展
	leafNode          // 叶子
	hashedNode        // 已哈希（内存已释放）
)
```

`hashedNode` 状态是 StackTrie 独有的——表示子树已完成哈希计算并释放了内存。

**即时哈希的核心优化**：

StackTrie 的 insert 函数在遇到 Branch 节点时，会**立即哈希所有"左兄弟"节点**——因为键是按字典序插入的，左兄弟节点不会再被访问：

```go
// trie/stacktrie.go:189
func (t *StackTrie) insert(st *stNode, key, value []byte, path []byte) {
	switch st.typ {
	case branchNode:
		idx := int(key[0])
		// 关键优化：哈希左兄弟节点（不会再被访问）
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
	// ... extNode, leafNode, emptyNode 处理节点分裂
	}
}
```

hash 函数在确定子树完整后立即计算哈希并释放内存：

```go
// trie/stacktrie.go:338
func (t *StackTrie) hash(st *stNode, path []byte) {
	// ... 根据节点类型编码 ...
	st.typ = hashedNode
	st.key = st.key[:0]

	// 小于 32 字节且非根节点：嵌入父节点
	if len(blob) < 32 && len(path) > 0 {
		st.val = blob
		return
	}
	st.val = t.h.hashData(blob)  // 计算哈希
	if t.onTrieNode != nil {
		t.onTrieNode(path, common.BytesToHash(st.val), blob)
	}
}
```

| 特性     | 普通 Trie          | StackTrie                |
| -------- | ------------------ | ------------------------ |
| 插入顺序 | 任意               | 必须按字典序             |
| 删除     | 支持               | 不支持                   |
| 随机访问 | 支持               | 不支持                   |
| 内存使用 | 高（保留所有节点） | 低（即时释放已哈希子树） |
| 适用场景 | 状态存储、读写操作 | 批量构建、只需根哈希     |

StackTrie 的典型应用场景：区块 receipt root 计算、交易 root 计算，以及任何只需要根哈希而不需要随机访问的场景。

## 总结

本文从理论和实践两个维度，全面讲解了 Merkle Patricia Trie 的设计和实现。

**理论部分**：

- **数据存储与节点引用**：MPT 节点通过 RLP 编码序列化，以 `keccak256(RLP(node)) → RLP(node)` 的格式存储在 key-value 数据库中；子节点通过 32 字节阈值决定嵌入（节省空间）还是哈希引用（支持验证和惰性加载）
- **惰性加载**：HashNode 作为占位符按需加载节点，nodeFlag 追踪哈希缓存和脏状态，实现内存高效
- **证明机制**：存在性证明、非存在性证明、范围证明，基于 keccak256 的抗碰撞性保证安全

**实现部分**：

- 编码实现通过 `keybytesToHex`、`hexToCompact`、`compactToHex` 完成 KEYBYTES、HEX、COMPACT 三种格式转换
- 数据库层通过 `NodeReader`/`NodeDatabase` 接口抽象存储，hashdb 和 pathdb 两种后端分别优化查找速度和状态管理
- `shortNode` 统一 Extension 和 Leaf，通过 `hasTerm(Key)` 区分；惰性加载通过 `resolve`/`resolveAndTrack` 按需加载节点
- 递归的 get/insert/delete 在上一章算法基础上集成惰性加载，`prefix` 参数用于 pathdb 定位和变更追踪
- Commit 分两阶段：`hasher` 计算哈希（并行阈值 `uncommitted > 100`），`committer` 收集脏节点写入数据库
- StateTrie 通过地址哈希化防止深度攻击；StackTrie 通过即时哈希实现低内存的顺序构建

MPT 是以太坊状态管理的基石。理解了 MPT 的设计和实现，就理解了以太坊如何在大规模分布式系统中高效地存储、查找和验证状态数据。
