# Changelog

## [0.3.2] - 2027-01-02

Phase 3 Gen-2 self-play NNUE, 4-source continuation correction history, and `30+0`s CCRL calibration.

### Added & Changed
- **Gen-2 Mixed Self-Play NNUE (`rakta.nnue`):** Generated `1,375,574` quiet self-play positions (`30,000` `Rakta 0.3.1` games at `2,500` nodes/move) via `rakta datagen`, mixed `2x` `1,275,574` Gen-2 positions with `4,392,322` Gen-1 clean positions (`6,943,470` total), and trained `(768x4 -> 256)x2 -> 8` (`SCALE=400`, `wdl=0.18`, `24` superbatches) — scoring `13-8-19` (`+43.7 ± 79.4` Elo, `86.2%` LOS) over `v0.3.1` in `10+0.1` self-play
- **Continuation Correction History & `ply-4` Improving (`src/search.blood`):** Added `16,384`-entry 4th correction history table `corr_cont` indexed by `(prev_piece, prev_to, curr_piece, curr_to)` alongside `ply - 4` improving fallback when `ply - 2` static eval is unavailable — scoring `12-5-23` (`+61.4 ± 70.7` Elo, `95.5%` LOS) over the Gen-2 NNUE baseline in `10+0.1` self-play
- **CCRL Calibration & Documentation (`README.md`):** Added a `Testing & Rating` section summarizing `bench 10` (`375,189` nodes), self-play gains, and `30+0`s calibration matches (`15-52-13`, `26.9%`, BayesElo `~2911`) against CCRL 40/15 anchors (`Cheers 1.0.0`, `Wahoo v4.0.0`, `Bit-Genie 9`, `Simbelmyne 1.10.0`)

## [0.3.1] - 2027-01-02

Phase 3 Gen-1 pure-Blood SIMD NNUE & self-play `datagen` pipeline.

### Added & Changed
- **Pure-Blood `std.simd` NNUE (`src/nnue.blood`):** Implemented `(768x4 -> 256)x2 -> 8` perspective SCReLU inference (`QA=255`, `QB=64`, `SCALE=400`, symmetric half-board king buckets with horizontal mirroring, 8 material output buckets), lazy per-ply accumulator stack, and 16-slot Finny refresh cache
- **Multi-Threaded Self-Play `datagen` (`src/datagen.blood`):** Added `rakta datagen` exporting 32-byte `BulletFormat` positions using `std.tasks.PoolTasks` and generated `4,592,322` balanced, decorrelated self-play positions trained via [Bullet](https://github.com/jw1912/bullet) on CUDA
- **UCI & Build Upgrades:** Added `EvalFile` and `UseNNUE` UCI options (`rakta.nnue` auto-loaded from executable directory with HCE fallback), normalized `--lto thin` builds (`bench 10` = `367,585` nodes), and verified dual Windows + Linux (`x86_64`) builds
- **Documentation & Testing:** Refocused `README.md` around architecture, UCI options, CLI utilities, and Windows/Linux build instructions; excluded Spike 1.4 from test suites due to illegal PV output (`nm`); verified `10+0.1` gauntlet scores (`67.5%` vs Fridolin 4.00, `50.0%` vs Cheers 1.0.0, `61.25%` combined over `Rakta 0.3` across 40 games)

## [0.3] - 2027-01-01

Phase 2 classical evaluation, hashing, and Texel-tuning upgrade (`~2880–2940` Elo estimate at `10+0.1`, tying **Spike 1.4** at `50.0%` and scoring `60.0%` vs `v0.2` / `62.5%` vs **Fridolin 4.00** / `37.5%` vs **Cheers 1.0.0**).

### Added & Changed
- **Incremental Pawn & Non-Pawn Hashing:** Added `pawn_hash: u64` and `nonpawn_hash: [u64; 2]` in `Board` and `Undo`, maintained incrementally across `make_move` / `unmake_move`
- **3-Source Correction History:** Added `16,384`-entry `corr_pawn`, `corr_np_w`, and `corr_np_b` residual correction tables in `search.blood`, applying clamped correction on top of raw `static_eval` without polluting TT cached raw evals
- **Upgraded Classical Evaluation:** Added outpost and backward-pawn bitboard masks (`attacks.blood`) plus protected/phalanx/backward pawns, passed pawn king-distance & free stop-square bonuses, knight/bishop outposts, bad bishop penalty, pawn/minor/rook threats, quadratic king safety danger zone, opposite-colored bishop EG scaling, and 50-move dampening
- **Texel Tuning:** Tuned PeSTO material/PST tables and classical weights using AdaGrad (`K=400.0`, 300 epochs) across `35,718` unique quiet self-play positions (reducing validation MSE from `0.046446` to `0.042895`)

## [0.2] - 2027-01-01

Phase 1 search & UCI upgrade (`+58.5 Elo` over `v0.1` in 60-game head-to-head testing).

### Added & Changed
- **Non-blocking UCI & Node-Fraction Time Management:** Background `std.tasks` stdin reader for instant `stop`/`quit`, plus best-move stability & root node-fraction time scaling
- **4-Slot Bucketed TT:** 64-byte cache-line buckets storing 32-bit key tags, cached `static_eval`, and `tt_pv`
- **Staged MovePicker & History:** Split capture/quiet movegen, `is_pseudo_legal` TT validation, 1/2/4-ply Continuation History, and Capture History
- **Search Depth & Selectivity:** Singular Extensions (single, double, negative, multi-cut), ProbCut, Cuckoo cycle detection, NMP verification search, quiet SEE/history pruning, and fractional centi-ply LMR
- **Acknowledgements:** Added architectural lineage and open-source engine references in `README.md`

## [0.1] - 2027-01-01

Initial open-source release of **Rakta**, a minimal bitboard UCI chess engine written in Blood (`0.0.30`).

### Highlights
- 64-bit bitboard representation with variable-offset Magic Bitboards (`43.69M` `perft(6)` NPS)
- Incremental Zobrist hashing and Tapered PeSTO MG/EG evaluation
- Fail-soft Negamax PVS search (`3.74M` search NPS on `bench 10`) with TT, Aspiration Windows, LMR, NMP, RFP, Razoring, IIR, LMP, Futility Pruning, Quiescence Search with SEE pruning, Killers, Countermove, and Gravity History
- Bitboard evaluation terms for Bishop Pair, Doubled/Isolated/Passed Pawns, Rook Open/Semi-Open Files & 7th Rank, Safe Mobility, and King Pawn Shield
- Full UCI support (`Hash` option, soft/hard clock management, `perft`, `bench`)
- Verified `59.2%` overall score (`25-21-14`) in a 60-game `cutechess-cli` gauntlet against `Blunder 8.5.5` (2692), `CT800 V1.45` (2734), and `Fridolin 4.00` (2755)
