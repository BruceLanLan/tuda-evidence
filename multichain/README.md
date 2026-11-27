# Same compiled code on BSC, Ethereum and Base (local forks)

On 27 Nov 2026 we re-ran the Part 1 experiments (20 circuit packages) and the leanSeal Keccak chain on local anvil forks of Ethereum mainnet and Base, next to a BSC control. Nothing was sent to any public network.

2026-11-27，我们把 Part 1 的 20 个电路包和 leanSeal Keccak 链，在以太坊主网和 Base 的本地 anvil 分叉上重跑了一遍，并用 BSC 分叉做对照。没有向任何公共网络发送交易。

| | Result / 结果 | Kind |
|---|---|---|
| evm256 bytecode, 20 packages | identical to the Part 1 release hashes on all three forks | measured |
| 256 lanes × 32 beats vs scalar C | 20/20 bit-exact on BSC, Ethereum, Base | measured |
| exec gas, tx gas, deploy gas (20 packages, total deploy 10,129,082) | identical on all three | measured |
| leanSeal ROUNDS = 1 | 256/256 lanes = Keccak-256 on all three; 2,182,530 tx gas per beat (EIP-7623 floor binds) | measured |
| TapeOut processor step on Base (processor #1) | exec gas identical to BSC for 20/20 packages; tx gas 12 lower (one fewer non-zero calldata byte in the circuit id) | measured |
| TapEquiv on Base | 20/20 tampered stakes slashed, 0 honest slashed, 20/20 trapdoors refused (bond = stand-in token) | measured |
| Fee of one leanSeal beat | Ethereum $0.906, BSC $0.062, Base $0.021 (Base incl. L1 data fee) | **derived**: gas × fork-block base fee, no tip; Chainlink price at fork block |
| Portable segment target 23,500 B vs max 24,576 B (leanSeal R1) | 11 segments both; max segment 23,429 vs 24,551 B; deploy 50,446,500 vs 50,770,742 | measured, one circuit only |

Forks: Ethereum #26,504,778, Base #62,855,327, BSC #135,992,057 (control) and #135,992,601 (processor / TapEquiv control).

Limits / 局限
- All three ran inside anvil under the same EVM rules; this shows the compiled code is portable, not that each chain's own client was tested. Real clients were checked only for the EIP-7623 calldata floor (read-only `eth_estimateGas`).
- There is no official TapeOut deployment on Ethereum, so processor and TapEquiv rows cover BSC and Base only. We did not deploy TapeOut anywhere.
- Fees are a single-block snapshot; gas prices move by the minute.
- Research prototype, unaudited, no token, community toolchain, not an official TapeOut product.

Files: `results.json` (every number tagged measured / derived / estimate, with fork block and RPC host), `fig-same*.png`, `fig-fee*.png`, `SHA256SUMS`.
