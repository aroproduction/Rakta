# Changelog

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
