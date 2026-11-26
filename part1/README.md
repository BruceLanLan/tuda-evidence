# TUDA Part 1 — measurement data / 第一部分实验数据

Data behind the article **"TUDA (Part 1): Our Own Compiler, 20 Packages on a Fork, and the Processor as Referee"** (Chinese: 《TUDA（一）：自己的编译器、20 个包上分叉，以及让处理器当裁判》). No source code and no bytecode.

本目录是第一部分文章用到的全部测量数据，不含源码和字节码。

| File / 文件 | Content / 内容 |
|---|---|
| `reports/*.json` | 7 acceptance reports, verbatim, generated on a local BSC fork: evm256, native comparison (advise), TapEquiv (equiv), multi-beat (batch, batch_native), five-way conformance (conformance), Solidity cost baseline (baseline). 7 份验收报告原样副本。 |
| `data.json` | Every number used in the article's tables and figures, extracted from `reports/*.json`. 文中表格和图用到的数。 |
| `evm256-code-hashes.json` | For each of the 20 packages: size, SHA-256 and keccak256 of every canonically compiled contract, plus the package contentId. 20 个包标准编译产物的哈希。 |
| `VERSION` | Commit and tree hash of the (private) toolchain that produced the reports. 生成报告的代码版本。 |
| `SHA256SUMS` | SHA-256 of the other files here. 其余文件的 SHA-256。 |

## How to check / 怎么核对

1. **Files unchanged**: `shasum -a 256 -c SHA256SUMS`.
2. **Every number has a source**: each table and figure value is a field in `data.json`, traceable to `reports/*.json`; reports record the BSC fork block of each measurement.
3. **Deterministic compilation**: `evm256-code-hashes.json` pins this compiler version's output for the 20 packages. If this code is ever deployed or staked on chain, `EXTCODEHASH` should equal the keccak256 here.
4. **Conformance**: `reports/conformance.json` records, per package, the SHA-256 of the whole trace on four legs (chain, ref, js, c); a package passes only if all four match. Four packages also have a source-semantics model leg (no trace hash).

## What you cannot check / 核对不了的

- The compiler and contract sources are not public, so you cannot recompile or rerun the fork yourself. 源码未公开，无法自行重编译、重跑分叉。
- All on-chain tests ran on a local anvil fork of BSC; transistor balances on the fork were set by writing storage directly. 0 mainnet transactions. Contracts are unaudited. No token. 全部在本地分叉上，主网 0 笔，合约未审计，无代币。
- TUDA is a community toolchain, not an official TapeOut product. 社区工具链，非 TapeOut 官方。

Reports were generated on 2026-11-20 by running `make test conform baseline evm256 advise equiv batch` in a fresh clone at the commit recorded in `VERSION`; all passed.

Note: fields such as `researchExecGas` / `notWorseThanResearch` in `evm256.json` refer to our own earlier research-branch implementation, not anyone else's work.
