# 以太坊设计与实现

> **状态：撰写中** — 本书正在持续撰写中，章节完成后逐步发布。

[![撰写中](https://img.shields.io/badge/状态-撰写中-orange)](https://github.com/Defi-Research-Team/ethereum-design-and-implementation)

从设计到源码，深入理解以太坊的核心原理与工程实现。

## 状态

本书正在积极撰写中，目前已有以下章节：

- 前言
- 第一章：RLP 编码
- 第二章：Secp256k1
- 第三章：地址
- 第四章：ECDSA
- 第五章：Merkle Tree 与 Patricia Trie
- 第六章：Merkle Patricia Trie

后续将陆续发布交易、EVM、共识机制等相关章节。

## 在线阅读

| 语言    | 链接       |
| ------- | ---------- |
| English | [Read](https://defi-research-team.github.io/ethereum-design-and-implementation/) |
| 中文    | [阅读](https://defi-research-team.github.io/ethereum-design-and-implementation/zh/) |

## 本地编译与阅读

安装 [mdBook](https://rust-lang.github.io/mdBook/)：

```bash
cargo install mdbook
```

编译并启动本地服务：

```bash
# 英文版
mdbook serve --open

# 中文版
mdbook serve zh --open
```

## 许可证

本书采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可协议。
