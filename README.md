# Ethereum: Design and Implementation

> **Status: Work in Progress** — This book is actively being written. Chapters are published as they are completed.

[![Writing in Progress](https://img.shields.io/badge/Status-Writing%20in%20Progress-orange)](https://github.com/Defi-Research-Team/ethereum-design-and-implementation)

From design to source code — a deep dive into the core principles and engineering implementation of Ethereum.

## Status

This book is in active development. The following chapters are currently available:

- Preface
- Chapter 1: RLP Encoding
- Chapter 2: Secp256k1
- Chapter 3: Address
- Chapter 4: ECDSA
- Chapter 5: Merkle Tree and Patricia Trie
- Chapter 6: Merkle Patricia Trie

Additional chapters covering transactions, EVM, consensus, and more are being written and will be published incrementally.

## Read Online

| Language       | Link |
| -------------- | ---- |
| English        | [Read](https://defi-research-team.github.io/ethereum-design-and-implementation/) |
| Chinese (中文) | [阅读](https://defi-research-team.github.io/ethereum-design-and-implementation/zh/) |

## Build Locally

Install [mdBook](https://rust-lang.github.io/mdBook/):

```bash
cargo install mdbook
```

Build and serve:

```bash
# English version (primary)
mdbook serve --open

# Chinese version
mdbook serve zh --open
```

## License

This work is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
