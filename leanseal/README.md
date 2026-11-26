# leanSeal `keccak_chain` through the TUDA toolchain

On 26 Nov 2026 Vitalik Buterin posted "leanSeal ASIC in 240 lines of Verilog" as an image (`keccak_f.v`, `keccak_chain.v`). The files are not in github.com/leanEthereum/leanSeal (checked at commit 18fe786). We transcribed them from the image and ran them through our toolchain: Yosys → TapeOut NAND netlist (TAP-02) → evm256 (256 lanes in one EVM word) → dispute cost estimate. The Verilog itself is **not** included here; `results.json` records the SHA-256 of our transcription.

2026-11-26，Vitalik 发了一张 240 行 Verilog 的截图（leanSeal ASIC）。这两个文件不在 leanSeal 仓库里，我们照截图转录后跑了一遍自己的工具链。这里只放结果，不放他的 Verilog。

| | Result / 结果 | Kind |
|---|---|---|
| Synthesis, ROUNDS = 1 / 2 / 4 / 8 / 24 | 42,546 / 73,123 / 133,179 / 229,640 / 570,638 NAND | measured |
| Correctness vs reference Keccak-256 (Ethereum padding) | 21/21 chains for ROUNDS 1, 2, 4, 24, after one reset beat | measured |
| evm256, ROUNDS = 1, local anvil | 11 segments + router, 256/256 lanes equal Keccak-256; 588,078 exec gas per beat; 55,132 gas per hash per lane | measured |
| evm256, ROUNDS = 24 | 98 segments, 256/256 lanes; 19,756 gas per hash per lane | measured |
| One lane vs the EVM KECCAK256 opcode | equal | measured |
| Disputing one wrong beat (ROUNDS = 1, 86 blocks) | d=4: ~5.7M gas today, ~1.4M with 32-ary descent + one-gate last step; d=30: ~12.9M vs ~2.4M | **estimate**, nothing sent |
| Claim cost (every beat's 34-byte input on chain) | d=20: ~3.1e10 gas — the real bottleneck | estimate |

Notes / 说明
- The design needs one `rst` beat at power-up (it has a synchronous reset); without it, Yosys's ROM read register for the round constants starts at 0 and the first round uses RC = 0. 上电要先复位一拍，否则第一轮的轮常数读成 0。
- Emulating the circuit in EVM is ~550–1,500× dearer than the native KECCAK256 opcode (~36 gas). The point is a public netlist anyone can dispute gate by gate, not cheap hashing. 用电路模拟比原生操作码贵得多，目的不是便宜地算哈希。
- Local machine only: local anvil, no BSC fork for this run, no transaction sent to any public network. Research prototype, unaudited, no token, community toolchain, not an official TapeOut product.

Files: `results.json` (every number tagged measured / estimate), `transcript.txt` (commands and key output lines), `screenshot-en.png`, `screenshot-zh.png`, `SHA256SUMS`.
