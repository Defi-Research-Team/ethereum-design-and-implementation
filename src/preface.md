# Preface

## Motivation and Background

I recently came across a job posting from Moonshot AI (the company behind the Kimi large language model) that listed the following requirement:

> The ability to trace the full end-to-end process of any operation in any software system, and break it down to whatever level of detail is needed.

I used this requirement for self-reflection and realized that while I had been studying various DeFi protocols, my understanding of the underlying blockchain technology that supports these protocols was far from comprehensive. For example, without a deep grasp of Ethereum transaction details and block production mechanisms, building a DEX arbitrage bot for the Ethereum ecosystem would be nearly impossible.

A quick online search yields an abundance of Ethereum learning materials, but I found during my own studies that these resources tend to fall into two extremes: one type provides high-level overviews that touch on core concepts without diving into the details; the other assumes the reader already has sufficient background knowledge and jumps straight into source code, making it unfriendly to newcomers.

This inspired me to write this book: on one hand, to document my own learning process for future reference; on the other hand, to strike a balance between theory and practice — explaining design principles and their rationale at an abstract level, while also diving into the go-ethereum source code to show how designs are translated into concrete implementations.

My goal is that after reading this book, readers will have a deep understanding of all core design principles and implementation details of Ethereum. If Ethereum's code were to suddenly disappear one day, we would be able to redesign and rebuild a complete Ethereum system from scratch — at least knowing theoretically how to implement it.

## Target Audience

This book is primarily aimed at two types of readers:

**The ideal reader**: Readers with a background in computer science or related fields. With existing knowledge (such as data structures, operating systems, networking, etc.), they can follow this book's content without difficulty.

**Also suitable**: People already using Web3 applications (such as wallet transfers) who want to understand the underlying mechanisms and principles. The content of this book is as self-contained as possible, and most readers should be able to follow along. Only when particularly specialized foundational knowledge is involved might readers need to look elsewhere to fill in gaps. However, in the age of AI, this is no longer a major obstacle — with AI tools, one can quickly grasp a new concept within minutes.

Regardless of your background, as long as you are willing to learn, you can follow along with this book.

> **About Programming Languages**
> When studying the concrete implementation of the Ethereum system, this book analyzes the official Ethereum client developed in Go (go-ethereum). All code examples include detailed annotations, and unfamiliar syntax can be quickly understood with AI tools. Therefore, even without prior Go experience, readers can understand the code logic and design rationale.

## Book Structure

### Progressive Exposition

Ethereum is a complex system with many carefully designed data structures, algorithms, and protocols. The most effective learning approach is to first understand "the reasons behind the design," and then examine the concrete implementation through the lens of the design logic.

To help readers better grasp Ethereum's design philosophy and implementation principles, most core concepts are presented using the following structure:

1. **Define the Problem**: First identify the core requirements to be addressed or the key problems to be solved;
2. **Analyze Limitations**: Explain why conventional solutions cannot meet Ethereum's specific needs;
3. **Deconstruct the Design**: Introduce how Ethereum's design specifically addresses the problems identified above;
4. **Implementation Details**: Dive into the go-ethereum source code to examine how the design is concretely implemented;
5. **Future Evolution**: Discuss the shortcomings of the current design, along with community improvement proposals and future directions.

Take the Ethereum state storage system as an example — we will proceed as follows:

1. Ethereum needs to record address → balance mappings
2. Hash tables can implement key-value storage but cannot satisfy verifiability requirements
3. Introduce the Merkle Trie structure, combining the advantages of prefix trees and Merkle Trees to achieve verifiable state storage
4. Analyze how go-ethereum implements account state storage and querying through the Trie structure
5. Discuss the performance bottlenecks of Tries and how the Verkle Tree proposal improves upon them

Through this approach, readers will not only understand "how the code is written," but also "why it was designed this way" and "how it will evolve in the future."

### DAG-Based Knowledge Construction

Ethereum's knowledge system can be decomposed into layers: lower-level core concepts are relatively independent, while upper-level complex concepts are derived from combinations of lower-level ones. To reduce the cognitive burden during learning, this book adopts a **Directed Acyclic Graph (DAG)** approach to knowledge organization, starting from foundational concepts at the bottom and gradually building up to a complete knowledge framework. The core principles can be summarized as:

- **Bottom-up, layer by layer**: Lower-level technical modules (such as RLP encoding, cryptographic algorithms, Trie data structures, etc.) have standalone functionality and serve as the "building blocks" for upper-level components; upper-level components (such as Transactions and the Ethereum Virtual Machine) are integrations and applications of these lower-level modules.
- **Avoiding circular dependencies**: When each concept is introduced, its prerequisite knowledge has already been covered in earlier sections. When studying a concept, readers will not be interrupted by suddenly appearing new concepts, nor will they need to jump elsewhere to fill in gaps.
- **Minimizing cognitive load**: This organizational approach follows the natural process of system construction. It is like building a house — first prepare materials such as bricks and cement, then use these materials to build walls and roofs, and finally complete the entire structure.

The following is a diagram of this book's knowledge hierarchy:

```mermaid
graph TD
    ETH[以太坊系统] --> Consensus[共识机制]
    ETH --> Client[客户端]

    Client --> TX[Transaction 交易]
    Client --> EVM[EVM 虚拟机]

    TX --> RLP[RLP 编码]
    TX --> State[状态管理]
    TX --> Crypto[加密算法]

    EVM --> State
    EVM --> Crypto
    EVM --> Opcode[操作码]

    State --> Trie[Merkle Patricia Trie]
    State --> DB[键值存储]

    Trie --> Merkle[Merkle Tree]
    Trie --> Patricia[Patricia Trie 前缀树]

    Crypto --> Hash[哈希函数 Keccak-256]
    Crypto --> Signature[数字签名 ECDSA]
    Crypto --> Curve[椭圆曲线 secp256k1]
```

The chapters of this book are written in a bottom-up order, first covering foundational components such as RLP, cryptographic algorithms, and Tries, then progressively exploring core concepts such as Transactions and the EVM, and finally diving into client architecture and consensus mechanisms.

## Book Plan

This book will unfold progressively from bottom to top, following the hierarchical structure of the DAG knowledge map:

- **Foundation Layer**: RLP encoding, cryptographic algorithms (hashing, digital signatures, elliptic curves), Merkle Patricia Trie, etc.
- **Core Concepts Layer**: Transactions, the Ethereum Virtual Machine (EVM), state management mechanisms, etc.
- **System Layer**: Client architecture, consensus mechanisms, P2P networking protocols, etc.

Ethereum is a complex system with many carefully designed components and mechanisms — its Go implementation alone exceeds 300,000 lines of code. Thoroughly dissecting the entire system is no small feat and requires a sustained effort over time.

This book will be written and published on an ongoing basis, continuing until the design logic and implementation details of the Ethereum system have been thoroughly explained. If you are interested, stay tuned. Additionally, the chapter plan may be adjusted as needed to present the content as clearly as possible.

## Version Information

Ethereum is a rapidly evolving project with a codebase that is continuously iterated upon. To avoid confusion caused by differences between versions, all code examples and analyses in this book are based on the following specific version:

- **Repository**: [ethereum/go-ethereum](https://github.com/ethereum/go-ethereum)
- **Version**: `v1.16.7`
- **Commit Hash**: `b9f3a3d964ed3d31e710ec7dd66da9181477ecb2`
- **Corresponding Fork**: Fusaka

Locking to a specific version ensures that the code examples, function signatures, implementation logic, and descriptions remain consistent throughout the book. Readers who wish to follow along with the source code locally are advised to checkout the commit above for the best reading experience.

Feedback and discussion are welcome through any channel — let's explore the design and implementation of Ethereum together.
