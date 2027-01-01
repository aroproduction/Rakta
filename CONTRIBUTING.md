# Contributing to Rakta

Thank you for your interest in contributing to **Rakta**!

## Development Workflow

Every PR or commit should keep the codebase minimal, fast, and clean under Blood's static checks and linter:

```sh
blood check
blood lint
blood test
blood build -o rakta.exe
```

### Verification Standards
- **Zero compiler/lint warnings:** `blood check` and `blood lint` must pass with `0` findings.
- **Perft & unit tests:** All tests in `src/*.blood` must pass via `blood test`.
- **Speed sanity:** Run `./rakta.exe bench 10` and `./rakta.exe perft 6` after release builds to verify there is no NPS regression.
- **Strength testing:** Evaluation or search changes should be validated using `cutechess-cli` (SPRT or fixed-game gauntlets against calibrated baselines) before merging.
