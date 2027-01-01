# Rakta

**A minimal, high-speed UCI chess engine written in [Blood](https://github.com/anomalyco/blood).**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Language: Blood](https://img.shields.io/badge/Language-Blood%200.0.30-crimson.svg)](https://github.com/anomalyco/blood)
[![Protocol: UCI](https://img.shields.io/badge/Protocol-UCI-green.svg)](https://www.chessprogramming.org/UCI)

*Rakta* (Sanskrit for **"Blood"**) is a compact (~3,500 LOC), zero-GC, bitboard-based chess engine designed for maximum playing strength per line of code. Built natively on Blood's LLVM backend with hardware bit intrinsics, stack-allocated move lists, incremental PeSTO evaluation, and modern selective alpha-beta search, **Rakta 0.2** performs around **~2770–2810 Elo** (single-threaded) against CCRL 40/15 benchmarks and scores `+58.5 Elo` over `v0.1`.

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
- **Staged MovePicker & Multi-Table History:** Zero-allocation staged move picker (`TT -> Good Captures -> Quiets -> Bad Captures`) with `is_pseudo_legal` TT move validation, **Continuation History** (1, 2, and 4 plies back), **Capture History**, Killer Moves, and Gravity History with fail-low malus
- **Transposition Table:** 4-slot cache-line bucketed TT (16-byte entries, 32-bit key verification, depth + age replacement, `static_eval` caching, and `tt_pv` tracking), probed in both main search and quiescence
- **Quiescence Search:** Stand-pat, delta pruning, `SEE < 0` capture pruning, and check evasions
- **Selectivity & Pruning:**
  - **Singular Extensions** (with double & negative extensions and multi-cut)
  - **ProbCut** (shallow capture verification pruning)
  - **Cuckoo Table Cycle Detection** (proactive in-tree repetition detection)
  - Fractional centi-ply **Late Move Reductions** (adjusted for PV, `tt_pv`, `improving`, `cut_node`, checks, and clamped history)
  - Null Move Pruning (adaptive `R` with high-depth verification search)
  - Reverse Futility Pruning (RFP), Razoring, Internal Iterative Reductions (IIR), Late Move Pruning (LMP), Futility Pruning, and quiet/capture SEE pruning
- **Responsive UCI & Time Management:** Non-blocking `std.tasks` stdin reader for instant `stop`/`quit` handling, plus node-fraction and best-move stability time management

### Evaluation
- **Tapered PeSTO MG/EG Material & Piece-Square Tables** (updated incrementally)
- **Bitboard Structural Terms:** Bishop pair, doubled/isolated/passed pawns, rook open/semi-open files & 7th rank, safe piece mobility, king pawn shield, and tempo bonus

---

## Benchmarks & Playing Strength (`v0.2`)

### Speed (Single-Threaded, Windows x86-64)
- **`perft 6`:** `119,060,324` nodes in `3,398 ms` (**`35.04M NPS`**)
- **`bench 10`:** `303,261` nodes in `149 ms` (**`2.75M NPS`**)

### Gauntlet Results (`cutechess-cli`, `8moves_v3.pgn`, `Hash=64`, `Threads=1`)

**`v0.2` vs `v0.1` Head-to-Head (`tc=6+0.06`, 60 games):**
- **`Rakta v0.2` vs `Rakta v0.1`:** `22 - 12 - 26` (**58.3%**, **`+58.5 ± 67.2` Elo**, `95.7%` LOS)

**`v0.2` Gauntlet vs 2700–2950+ Tier (`tc=6+0.06`, 80 games, 20 per opponent):**

| Opponent | CCRL 40/15 | Score (W-D-L) | Win % |
|---|---:|---:|---:|
| **Blunder 8.5.5** (`avx2`) | 2692 | `10 - 7 - 3` | **67.5%** |
| **Fridolin 4.00** | 2755 | `8 - 6 - 6` | **55.0%** |
| **CT800 V1.45** (`x64`) | 2734 | `7 - 5 - 8` | **47.5%** |
| **Spike 1.4** (`OwnBook=false`) | 3039 (4CPU) | `3 - 3 - 14` | **22.5%** |
| **Overall (`80` games)** | — | **`28 - 21 - 31`** | **48.1%** |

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
│   ├── cuckoo.blood     # Cuckoo cycle detection for upcoming repetitions
│   ├── pesto.blood      # Tapered PeSTO MG/EG values & PSQTs
│   ├── board.blood      # Bitboard + mailbox state, FEN, make/unmake
│   ├── movegen.blood    # Split captures/quiets movegen, is_pseudo_legal, SEE, perft
│   ├── eval.blood       # Tapered structural & mobility evaluation
│   ├── tt.blood         # 4-slot bucketed Transposition Table with eval & tt_pv
│   ├── search.blood     # Fail-soft PVS, MovePicker, ContHist, SE, ProbCut, LMR
│   └── uci.blood        # Non-blocking UCI protocol & node-fraction time manager
└── LICENSE
```

---

## License

MIT License — see [LICENSE](LICENSE).

---

## Acknowledgements & Architectural Lineage

Rakta draws inspiration, benchmark comparisons, and algorithmic ideas from the open-source computer chess community:

- **[Vajra](https://github.com/aroproduction/Vajra)** — Our predecessor engine written in V (TSCP-style `[64]int` mailbox, basic alpha-beta, ~1690 Elo). Rakta was built from scratch in Blood to overcome Vajra's mailbox and search bottlenecks using 64-bit magic bitboards, zero-allocation stack move lists, incremental tapered PeSTO evaluation, SEE, PVS, LMR, and modern selectivity.
- **[PeSTO](https://www.chessprogramming.org/PeSTO%27s_Evaluation_Function)** (Ronald Friederich) — Tuned middlegame/endgame piece-square tables and material weights used in Rakta's incremental tapered baseline evaluation.
- **[Blunder](https://github.com/deanmchris/blunder)** (Christian Dean) — Reference bitboard + search progression and benchmark sparring opponent (`8.5.5`).
- **[Coda](https://github.com/adamtwiss/coda)** (Adam Twiss), **[Stockfish](https://github.com/official-stockfish/Stockfish)**, **[Reckless](https://github.com/codedeliveryservice/Reckless)**, **[PlentyChess](https://github.com/Yoshie2000/PlentyChess)**, and **[Obsidian](https://github.com/gab8192/Obsidian)** — Inspiration for modern search engineering (staged move picking, bucketed TT with static-eval caching, continuation/capture history, Singular Extensions, ProbCut, Cuckoo cycle detection, and node-fraction time management).
- **Benchmarking Baselines:** [TSCP](http://www.tckerrigan.com/Chess/TSCP/), [Shallow Blue](https://github.com/GunshipPenguin/shallow-blue), [CT800](https://www.ct800.net/), Fridolin 4.00, Hermann 2.8, SOS 5.1, and Topas, evaluated via [Cute Chess](https://github.com/cutechess/cutechess) and `bayeselo`.
- **[Chess Programming Wiki](https://www.chessprogramming.org/)** — Essential reference for bitboards, magic bitboards, SEE, and alpha-beta search techniques.

