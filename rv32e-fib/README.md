# A C program on TapeOut NAND gates: rv32e-fib

A small C program (`fib(10)`, then CRC-8 over 5 bytes) compiled to RV32E machine code and run beat by beat on a single-cycle RV32E core built from TapeOut NAND gates. Memory, the 16 registers and the instruction fetch live in a Merkle tree outside the circuit. On a local BSC fork with the real TapeOut processor, one honest claim was finalized and five kinds of lie were each bisected to the beat where the lie was told and slashed. Data only: no source code, no netlist, no bytecode.

一段 C 程序（`fib(10)`，再对 5 个字节算 CRC-8）编译成 RV32E 机器码，在一颗用 TapeOut NAND 门搭的单周期 RV32E 核上逐拍执行。内存、16 个寄存器和取指都放在电路外的 Merkle 树里。在本地 BSC 分叉上用真处理器测试：一份诚实声明终结；五种说谎都被二分到说谎的那一拍并罚没。这里只放实验数据，不含源码、网表和字节码。

| | Result / 结果 | Field in `results.json` |
|---|---|---|
| Program | 297 instructions to halt, T = 300 beats, 15-instruction subset, 352-byte image | `program.*` |
| Result | [55, 33]; same as native C and the reference interpreter | `program.issResult`, `nativeResult`, `offline.circuitResult` |
| Circuit | 3,979 NAND in 5 blocks (largest 1,491); 4 read ports + 2 write ports per beat | `circuit.*` |
| Offline check | 297 beats equal to the interpreter; 2,000 random instructions, 0 mismatches | `offline.*` |
| Processor agrees | all 5 blocks, every beat, on the fork | `processorAgreesEveryBeat` |
| Claim | 450,374 gas | `gas.claim` |
| Honest dispute | 9 rounds to beat 206, all 10 checks ClaimantWon, claim Final | `honest.*` |
| ALU lie at beat 33 | 8 rounds, landed on 33; only block A3 fails; slash 431,234 gas; 19 txs, 1,767,746 gas in total | `lieAlu.*` |
| Same beat, largest block A1 | slash 3,650,238 gas; 4,986,906 in total | `lieAluDeep.*` |
| Port lies (beats 161 / 43 / 63) | rs1 read, missing rd write, missing store: each slashed by its port check | `lieRegRead`, `lieSkipRd`, `lieSkipStore` |
| Largest dispute tx | 3,653,174 gas (`resolveBlock`, A1); every tx under 16,777,216 | `gas.disputeMaxTx`, `gas.underCap` |
| Every transaction | 255 entries with name, gas, scenario, sender role | `ledger` |

Notes / 说明
- All gas values are `gasUsed` from receipts on the fork. Entries with `reverted: true` were run inside an EVM snapshot and rolled back, to measure all 10 checks of a beat. 所有 gas 都取自分叉上的交易回执；标 `reverted: true` 的是在快照里执行后回滚的，用来测一拍全部 10 项检查。
- `ledger[].from`: `…c1a1` claimant, `…c4a1` challenger, `…c011` third party, `deployer` setup. All are local test accounts. 都是本地测试账户。
- Date 2026-11-22. Local BSC fork only, no transaction sent to any public network. Research prototype, unaudited, 0 mainnet transactions, no token, community toolchain, not an official TapeOut product. 研究原型 · 只在本地 BSC 分叉上 · 未审计 · 主网 0 笔 · 无代币 · 社区工具链，非 TapeOut 官方。

Files: `results.json`, `SHA256SUMS`.
