# Rakta

**A compact, zero-GC UCI chess engine written in [Blood](https://github.com/anomalyco/blood).**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Language: Blood](https://img.shields.io/badge/Language-Blood%200.0.30-crimson.svg)](https://github.com/anomalyco/blood)
[![Protocol: UCI](https://img.shields.io/badge/Protocol-UCI-green.svg)](https://www.chessprogramming.org/UCI)

*Rakta* (Sanskrit for **"Blood"**) is a fast, compact bitboard chess engine built from scratch on Blood's LLVM backend. It combines hardware bit intrinsics, stack-allocated move generation, selective alpha-beta search, and a pure-Blood SIMD NNUE evaluator trained from self-play using [Bullet](https://github.com/jw1912/bullet).

---

## Architecture & Features

### Board Representation & Move Generation
- **Bitboards & Mailbox:** 64-bit piece/occupancy bitboards paired with a `[u8; 64]` mailbox for $O(1)$ capture-victim lookup
- **Magic Bitboards:** Variable-offset magic bitboard tables (`102,400` rook + `5,248` bishop entries) using `@overflow(wrap)` and hardware `popcount` / `trailing_zeros`
- **Zero-Allocation Move Lists:** Stack-allocated `[Move; 256]` lists with packed 32-bit move encoding
- **Incremental State:** Full Zobrist hash, `pawn_hash`, per-side `nonpawn_hash`, tapered PeSTO MG/EG scores, and game phase updated incrementally in `make_move` / `unmake_move`
- **Static Exchange Evaluation (`see_ge`):** Capture ordering and pruning threshold verification

### Search
- **Fail-Soft Negamax PVS** with Iterative Deepening and **Aspiration Windows**
- **Staged MovePicker & History:** `TT Move -> Good Captures -> Quiets -> Bad Captures`, `is_pseudo_legal` TT move validation, **Continuation History** (1, 2, and 4 plies back), **Capture History**, Killer Moves, and Gravity History with fail-low malus
- **Cache-Line Bucketed Transposition Table:** 4-slot 64-byte buckets with 32-bit key verification, depth + age replacement, cached raw `static_eval`, and `tt_pv` tracking
- **4-Source Correction History:** Residual correction tables indexed by `pawn_hash`, per-side `nonpawn_hash`, and `[prev_piece][prev_to][curr_piece][curr_to]` continuation pairs (`corr_cont`), adjusting raw static evaluations in search without polluting TT entries; paired with `ply - 2` / `ply - 4` improving heuristics
- **Selectivity & Pruning:**
  - **Singular Extensions** (single, double, negative extensions, and multi-cut)
  - **ProbCut** (shallow capture verification pruning)
  - **Cuckoo Cycle Detection** (proactive in-tree repetition detection)
  - Fractional centi-ply **Late Move Reductions (LMR)** scaled by PV, `tt_pv`, `improving`, `cut_node`, checks, and clamped history
  - **Null Move Pruning** with high-depth verification search
  - Reverse Futility Pruning (RFP), Razoring, Internal Iterative Reductions (IIR), Late Move Pruning (LMP), Futility Pruning, and quiet/capture SEE pruning
- **Time Management & Non-Blocking UCI:** Background `std.tasks` stdin line reader for instant `stop`/`quit`, paired with best-move stability and root node-fraction time scaling

### Evaluation
- **Pure-Blood SIMD NNUE (`RKTN` v1):**
  - Perspective `(768x4 -> 256)x2 -> 8` architecture with symmetric half-board king buckets, horizontal mirroring, 8 material output buckets, and **SCReLU** activation (`QA = 255`, `QB = 64`, `SCALE = 400`)
  - Implemented natively via `std.simd.i16x16` (`madd`, `wrapping_add`, `wrapping_sub`) with a lazy per-ply accumulator stack and Finny cache refreshes
  - Self-contained training data pipeline (`datagen` exporting 32-byte `BulletFormat` self-play records), trained in Gen-2 on a mixed corpus of `6.94M` positions (`clean` + `1.28M` Gen-1 self-play) with [Bullet](https://github.com/jw1912/bullet) on CUDA
- **Classical HCE Fallback (`UseNNUE = false`):**
  - Tapered PeSTO MG/EG tables plus Texel-tuned structural terms (bishop pair, doubled/isolated/protected/phalanx/backward pawns, passed pawn king-distance and free-stop bonuses, outposts, bad bishop penalty, threats, quadratic king safety, opposite-colored bishop EG scaling, and 50-move dampening)

---

## Usage & UCI Options

Rakta implements the **UCI** protocol and works with standard chess GUIs such as [Cute Chess](https://github.com/cutechess/cutechess), [En Croissant](https://encroissant.org/), [BanksiaGUI](https://banksiagui.com/), and [Nibbler](https://github.com/rooklift/nibbler).

Place `rakta.nnue` in the same directory as the binary (or set `EvalFile` via UCI).

| Option | Type | Default | Description |
|---|---|---|---|
| `Hash` | `spin` | `64` | Transposition table size in MB (`1`–`1024`) |
| `Threads` | `spin` | `1` | Search thread count (`1`) |
| `EvalFile` | `string` | `rakta.nnue` | Path to the `RKTN` NNUE weights file |
| `UseNNUE` | `check` | `true` | Enable NNUE evaluation (`false` uses classical HCE fallback) |

### CLI Utilities

```sh
./rakta bench 10                                  # 8-position depth-10 search & NPS benchmark
./rakta perft 6                                   # Startpos perft(6) node verification & NPS
./rakta datagen ./data 50000 12 4000 20270101     # Self-play BulletFormat (.data) generation
```

---

## Testing & Rating

> [!NOTE]
> Rakta is not yet listed on public rating lists such as CCRL or CEGT. The figures below come from local `cutechess-cli` + `bayeselo` benchmarks (1 thread, `Hash=32`, `8moves_v3.pgn`, `concurrency 8` on Ryzen 7 7840HS) and include standard small-sample variance (`±55–79` Elo).

- **Engine Benchmark (`./rakta bench 10`):** `375,189` nodes
- **`v0.3.2` Self-Play Progression (`tc=10+0.1`, 40 games each):**
  - Gen-2 NNUE (`mixed_gen2_train.data`, `wdl=0.18`) vs `v0.3.1`: `13-8-19` (`56.3%`, `+43.7 ± 79.4` Elo)
  - `v0.3.2` (`corr_cont` + `ply-4 improving`) vs Gen-2 NNUE baseline: `12-5-23` (`58.8%`, `+61.4 ± 70.7` Elo)
- **CCRL Anchor Calibration (`tc=30+0`s sudden death, 80 games vs CCRL 40/15 1CPU anchors):**

| Opponent | CCRL 40/15 | Score (`W-L-D`) | Win% | Notes |
|---|---:|---:|---:|---|
| [Cheers 1.0.0](https://github.com/algorimos/cheers) | 3024 | `6-9-5` | `42.5%` | — |
| [Wahoo v4.0.0](https://github.com/spamdrew128/Wahoo) | 3059 | `5-10-5` | `37.5%` | includes `2` `30+0` time forfeits |
| [Bit-Genie 9](https://github.com/Aryan1508/Bit-Genie) | 3097 | `3-15-2` | `20.0%` | — |
| [Simbelmyne 1.10.0](https://github.com/sroelants/simbelmyne) | 3192 | `1-18-1` | `7.5%` | — |
| **Combined (`Rakta 0.3.2`)** | **3093 mean** | **`15-52-13`** | **`26.9%`** | **BayesElo `~2911`** (`-182` vs field mean) |

Across `v0.3.1` (`18-48-14`, `~2948`) and `v0.3.2` (`15-52-13`, `~2911`) at `30+0`s, Rakta calibrates in the **`~2910–2950` Elo** range against CCRL 3024–3192 anchors.

---

## Building from Source

Requires **Blood `0.0.30`** with an LLVM/Clang toolchain (Windows x86-64 or Linux x86-64).

```sh
git clone https://github.com/aroproduction/Rakta.git
cd Rakta

blood check
blood lint
blood test

# Windows x86-64
blood build --release --lto thin -o rakta.exe

# Linux x86-64
blood build --release --lto thin -o rakta
```

Prebuilt Windows (`x86_64`) and Linux (`x86_64`) binaries along with `rakta.nnue` are published on the [GitHub Releases](https://github.com/aroproduction/Rakta/releases) page.

---

## Project Layout

```text
Rakta/
├── main.blood           # Entrypoint & CLI dispatch (uci, bench, perft, datagen)
├── package.blood        # Blood package manifest
├── src/
│   ├── types.blood      # Packed 32-bit Move, MoveList, squares & constants
│   ├── attacks.blood    # Precomputed masks & compact magic bitboards
│   ├── zobrist.blood    # SplitMix64 Zobrist keys
│   ├── cuckoo.blood     # Cuckoo cycle detection for upcoming repetitions
│   ├── pesto.blood      # Tapered PeSTO MG/EG values & PSQTs
│   ├── board.blood      # Bitboard + mailbox state, FEN, make/unmake, hashing
│   ├── movegen.blood    # Split captures/quiets movegen, is_pseudo_legal, SEE, perft
│   ├── eval.blood       # Texel-tuned classical HCE fallback
│   ├── nnue.blood       # Pure-Blood std.simd SCReLU NNUE + lazy Finny accumulators
│   ├── tt.blood         # 4-slot bucketed Transposition Table with eval & tt_pv
│   ├── search.blood     # Fail-soft PVS, MovePicker, ContHist, CorrHist, SE, ProbCut, LMR
│   ├── datagen.blood    # Multi-threaded self-play generator (BulletFormat)
│   └── uci.blood        # Non-blocking UCI protocol & node-fraction time manager
└── LICENSE
```

---

## License

MIT License — see [LICENSE](LICENSE).

---

## Acknowledgements & Architectural Lineage

Rakta builds on ideas, training tooling, and design lessons from the open-source computer chess community:

- **[Vajra](https://github.com/aroproduction/Vajra)** — Our earlier chess engine in V (`[64]int` mailbox, basic alpha-beta). Rakta was built from scratch in Blood to overcome those representation and search bottlenecks with 64-bit magic bitboards, stack move lists, selective PVS, and SIMD NNUE.
- **[Bullet](https://github.com/jw1912/bullet)** (Jamie Whiting) — GPU NNUE training framework used to train Rakta's self-play networks.
- **[PeSTO](https://www.chessprogramming.org/PeSTO%27s_Evaluation_Function)** (Ronald Friederich) — Initial tapered piece-square table baseline for classical evaluation.
- **[Stockfish](https://github.com/official-stockfish/Stockfish)**, **[Coda](https://github.com/adamtwiss/coda)** (Adam Twiss), **[Reckless](https://github.com/codedeliveryservice/Reckless)**, **[PlentyChess](https://github.com/Yoshie2000/PlentyChess)**, **[Obsidian](https://github.com/gab8192/Obsidian)**, and **[Blunder](https://github.com/deanmchris/blunder)** — Design references for staged move picking, bucketed TT with eval caching, continuation & correction history, Singular Extensions, ProbCut, Cuckoo cycle detection, Finny NNUE caches, and self-play datagen filtering.
- **[Cute Chess](https://github.com/cutechess/cutechess)**, `bayeselo`, and the **[Chess Programming Wiki](https://www.chessprogramming.org/)** — Testing harness and foundational computer-chess references.
