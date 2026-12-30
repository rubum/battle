# Contributing to Battle

Thank you for contributing to **Battle**. This project prioritizes soundness, sub-second incremental tooling, and crystal-clear agent diagnostics over premature feature sprawl.

## Ground Rules

1. **Zero external solver dependencies in core tests.** Any PR touching `battle-prove` or `battle-verify` must pass `cargo test --workspace` with only `rustc` and `cargo` installed. Adapters for `z3`, `cvc5`, or Lean 4 / AnTT must be cleanly gated behind the `ProofEngine` trait.
2. **Soundness regressions are P0.** Every bug fix in `battle-ownership`, `battle-hir` (effects), or `battle-prove` must include a negative test proving the previously accepted unsound program is now rejected with the expected `E_*` diagnostic code.
3. **Keep specs and examples in sync.** Changes to syntax, effect rows, or `.bcert` formats require corresponding updates in `docs/` and `examples/`.
4. **No `unsafe` in compiler frontends.** All crates except future low-level runtime/emitter crates must maintain `#![forbid(unsafe_code)]`.

## Pull Request Checklist

- [ ] Updated `docs/` if language semantics, MIR, diagnostics, or `.bcert` schema changed.
- [ ] Added unit tests and negative soundness tests where applicable.
- [ ] Verified `battle.diag/v1` JSON output for any new or modified diagnostic code.
- [ ] Verified `cargo test --workspace` and `cargo clippy --workspace --all-targets -- -D warnings` pass cleanly.
