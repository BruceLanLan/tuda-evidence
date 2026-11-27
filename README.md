# tuda-evidence

Measurement data for the TUDA research notes (TapeOut Unified Device Architecture: compiling NAND netlists to EVM code, with the on-chain TapeOut processor as referee). Data only: no source code, no bytecode.

TUDA 研究笔记的实验数据。只放数据，不含源码和字节码。

| Folder | Article |
|---|---|
| [`part1/`](part1/) | TUDA (Part 1): Our Own Compiler, 20 Packages on a Fork, and the Processor as Referee / 《TUDA（一）》 |
| [`leanseal/`](leanseal/) | leanSeal `keccak_chain` (from Vitalik's 26 Nov tweet) through our toolchain / 用我们的工具链跑 leanSeal 的 240 行 Verilog |
| [`multichain/`](multichain/) | Part 1 + leanSeal re-run on local Ethereum and Base forks, BSC control / 同一份编译产物在以太坊、Base、BSC 本地分叉上的对照 |

Research prototype · local BSC fork only · unaudited · 0 mainnet transactions · no token · community toolchain, not an official TapeOut product.

研究原型 · 只在本地 BSC 分叉上 · 未审计 · 主网 0 笔 · 无代币 · 社区工具链，非 TapeOut 官方。
