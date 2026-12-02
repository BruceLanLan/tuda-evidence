# tuda-evidence

Measurement data for the TUDA research notes (TapeOut Unified Device Architecture: compiling NAND netlists to EVM code, with the on-chain TapeOut processor as referee). Data only: no source code, no bytecode.

TUDA 研究笔记的实验数据。只放数据，不含源码和字节码。

| Folder | Article |
|---|---|
| [`part1/`](part1/) | TUDA (Part 1): Our Own Compiler, 20 Packages on a Fork, and the Processor as Referee / 《TUDA（一）》 |
| [`leanseal/`](leanseal/) | leanSeal `keccak_chain` (from Vitalik's 26 Nov tweet) through our toolchain / 用我们的工具链跑 leanSeal 的 240 行 Verilog |
| [`multichain/`](multichain/) | Part 1 + leanSeal re-run on local Ethereum and Base forks, BSC control / 同一份编译产物在以太坊、Base、BSC 本地分叉上的对照 |
| [`rv32e-fib/`](rv32e-fib/) | A C program (`fib(10)` + CRC-8) on an RV32E core built from TapeOut NAND gates; one honest claim and five kinds of lie, each bisected to one beat / 一段 C 程序在 NAND 门搭的 RV32E 核上逐拍执行，五种说谎都被二分到那一拍并罚没 |

Research prototype · local BSC fork only · unaudited · 0 mainnet transactions · no token · community toolchain, not an official TapeOut product.

研究原型 · 只在本地 BSC 分叉上 · 未审计 · 主网 0 笔 · 无代币 · 社区工具链，非 TapeOut 官方。
