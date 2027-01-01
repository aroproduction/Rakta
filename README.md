# Rakta

**A minimal, high-speed UCI chess engine written in [Blood](https://github.com/anomalyco/blood).**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Language: Blood](https://img.shields.io/badge/Language-Blood%200.0.30-crimson.svg)](https://github.com/anomalyco/blood)
[![Protocol: UCI](https://img.shields.io/badge/Protocol-UCI-green.svg)](https://www.chessprogramming.org/UCI)

*Rakta* (Sanskrit for **"Blood"**) is a compact (~3,000 LOC), zero-GC, bitboard-based chess engine designed for maximum playing strength per line of code. Built natively on Blood's LLVM backend with hardware bit intrinsics, stack-allocated move lists, incremental PeSTO evaluation, and modern selective alpha-beta search, **Rakta 0.1** plays around **~2750–2780 Elo** (single-threaded) against CCRL 40/15 benchmarks.

---

## Features

### Board & Move Generation
- **64-bit Bitboards** with `[u8; 64]` mailbox for $O(1)$ capture-victim lookup
- **Variable-Offset Magic Bitboards** (`102,400` rook + `5,248` bishop entries) using `@overflow(wrap)` and hardware `popcount` / `trailing_zeros`
- **Zero-Allocation Move Lists** (`[Move; 256]` packed 32-bit moves on the stack)
- **Incremental State Updates** in `make_move` / `unmake_move` (Zobrist hash, MG/EG PeSTO scores, game phase)
- **Static Exchange Evaluation (`see_ge`)** for capture ordering and quiescence pruning

### Search
- **Fail-Soft Negamax PVS** (Principal Variation Search) with Iterative Deepening & **Aspiration Windows**
- **Transposition Table** (16-byte compact entries, depth + age replacement, mate-distance normalization, probed in both main search and quiescence)
- **Quiescence Search** with stand-pat, delta pruning, `SEE < 0` capture pruning, and check evasions
- **Selectivity & Pruning:**
  - Late Move Reductions (precomputed logarithmic LMR table adjusted for PV and `improving`)
  - Null Move Pruning (adaptive `R = 3 + depth / 4 + ...`)
  - Reverse Futility Pruning (RFP) & Razoring
  - Internal Iterative Reductions (IIR)
  - Late Move Pruning (LMP) & Futility Pruning
  - Check Extensions
- **Move Ordering:** TT move → Good Captures / Queen Promotions (MVV-LVA + SEE ≥ 0) → Killer Moves (2 per ply) → Countermove Heuristic → Gravity History Heuristic (with fail-low malus) → Losing Captures

### Evaluation
- **Tapered PeSTO MG/EG Material & Piece-Square Tables** (updated incrementally)
- **Bitboard Structural Terms:** Bishop pair, doubled/isolated/passed pawns, rook open/semi-open files & 7th rank, safe piece mobility, king pawn shield, and tempo bonus

---

## Benchmarks & Playing Strength (`v0.1`)

### Speed (Single-Threaded, Windows x86-64)
- **`perft 5`:** `4,865,609` nodes in `117 ms` (**`41.59M NPS`**)
- **`perft 6`:** `119,060,324` nodes in `2,725 ms` (**`43.69M NPS`**)
- **`bench 10`:** `190,743` nodes in `51 ms` (**`3.74M NPS`**)

### Gauntlet Results (`cutechess-cli`, `8moves_v3.pgn`, `Hash=64`, `Threads=1`)

**2700+ CCRL Tier (`tc=8+0.08`, 60 games, 20 per opponent):**

| Opponent | CCRL 40/15 | Score (W-D-L) | Win % | Bayeselo Δ |
|---|---:|---:|---:|---:|
| **Fridolin 4.00** | 2755 | `6 - 9 - 5` | **52.5%** | `+17` |
| **Blunder 8.5.5** (`avx2`) | 2692 | `9 - 6 - 5` | **60.0%** | `+64` |
| **CT800 V1.45** (`x64`) | 2734 | `10 - 6 - 4` | **65.0%** | `+98` |
| **Overall** | — | **`25 - 21 - 14`** | **59.2%** | **`+45 (+54/-52)`** |

**Calibration Gauntlet vs Earlier Baselines (`tc=6+0.06` / `10+0.1`):**
- vs **Hermann 2.8** (CCRL `2510`): `14 - 2 - 4` (**75.0%**)
- vs **SOS 5.1** (CCRL `2551`): `19 - 1 - 0` (**97.5%**)
- vs **Vajra 2.1**: `29 - 1 - 0` (**98.3%**)
- vs **Shallow Blue 2.0.0** (CCRL `1618`): `30 - 0 - 0` (**100.0%**)
- vs **TSCP 1.81** (CCRL `1601`): `30 - 0 - 0` (**100.0%**)

---

## Building from Source

Requires **Blood `0.0.30`** (with LLVM `clang` + `lld-link` on Windows, or Clang 16+ on Linux/macOS):

```sh
git clone https://github.com/aroproduction/Rakta.git
cd Rakta

blood check
blood lint
blood test
blood build -o rakta.exe    # or `-o rakta` on Linux/macOS
```

---

## Usage

Rakta supports the standard **UCI protocol** and can be loaded into CuteChess, Arena, BanksiaGUI, or Scid:

```text
setoption name Hash value 64
```

### CLI Helpers
```sh
./rakta.exe perft 6      # Run startpos perft(6) and measure NPS
./rakta.exe bench 10     # Run 8-position search benchmark at depth 10
```

---

## Project Layout

```text
Rakta/
├── main.blood           # Entrypoint & CLI dispatch
├── package.blood        # Blood package manifest
├── src/
│   ├── types.blood      # Packed 32-bit Move, MoveList, squares & constants
│   ├── attacks.blood    # Precomputed masks & compact magic bitboards
│   ├── zobrist.blood    # SplitMix64 Zobrist keys
│   ├── pesto.blood      # Tapered PeSTO MG/EG values & PSQTs
│   ├── board.blood      # Bitboard + mailbox state, FEN, make/unmake
│   ├── movegen.blood    # Move generator, SEE, and perft
│   ├── eval.blood       # Tapered structural & mobility evaluation
│   ├── tt.blood         # 16-byte Transposition Table
│   ├── search.blood     # Fail-soft PVS, Q-search, LMR/NMP/RFP/LMP
│   └── uci.blood        # UCI protocol & time manager
└── LICENSE
```

---

## License

MIT License — see [LICENSE](LICENSE).
