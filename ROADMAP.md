# Battle Roadmap

Battle is built in five vertical slices. Each phase delivers a working, testable artifact before the next begins.

---

## Phase 0 — Specification & Vertical Slice *(Current)*

- [x] Initialize `rubum/battle` repository with core specifications, architecture, diagnostics protocol, `.bcert` spec, and ADR.
- [x] Define three canonical reference examples (`safe_buffer.btl`, `circuit_breaker.btl`, `kv_service.btl`).
- [ ] Scaffold Rust Cargo workspace (`battle-span`, `battle-diag`, `battle-syntax`, `battle-hir`).
- [ ] Parse all three reference examples and emit valid `battle.diag/v1` JSON diagnostics on syntax/type errors.

**Exit criterion:** `battle check` parses and type-checks `examples/*.btl` cleanly with zero external solver dependencies.

---

## Phase 1 — Incremental Query Engine, Ownership & Execution

- [ ] Implement `battle-db` content-addressed incremental query cache with `.battle/cache/` persistence.
- [ ] Implement `battle-ownership` lifetime-free move & view-provenance inference.
- [ ] Implement `battle-mir` SSA/CFG intermediate representation with canonical serialization and `fn_hash`.
- [ ] Implement `battle-codegen-rust` dev/app backend lowering MIR to safe Rust compiled via `rustc`.
- [ ] Wire `battle new`, `battle check`, and `battle run` in `battle-cli`.

**Exit criterion:** Warm `battle check` completes in `<200ms` on a single-function edit; `battle run` executes all examples.

---

## Phase 2 — Effects, Property Shrinking & Model Checking

- [ ] Full `needs` / `fails` / `provide` lowering with static monomorphized handler dispatch.
- [ ] Implement `battle-verify` Tier 1 engine: seeded property-based generators with automatic shrinking.
- [ ] Implement exhaustive BFS/DFS state-space model checker for `verify { ... }` blocks with minimal counterexample traces.
- [ ] Add dependency-scoped `battle test --affected` skipping unaffected tests via `battle-db` reverse edges.

**Exit criterion:** `verify` catches an injected invariant violation in `examples/circuit_breaker.btl` and outputs a minimal replay trace; `test --affected` skips unrelated tests.

---

## Phase 3 — Formal VCGen & Content-Addressed Proof Certificates

- [ ] Implement weakest-precondition (`wp`) VCGen over `battle-mir` in `battle-prove`.
- [ ] Implement pure-Rust `BuiltinLinearSolver` (intervals + linear arithmetic + congruence) with concrete counterexamples.
- [ ] Add optional `SmtLib2Emitter` (`z3` auto-detect + `--emit-smt`).
- [ ] Implement `.bcert` content-addressed proof certificate emission, verification, and `battle cert inspect`.
- [ ] Enable verified bounds-check elision in `battle-codegen-rust` under `--release --strict` only when a matching `.bcert` is present.

**Exit criterion:** `battle prove --strict` proves `examples/safe_buffer.btl`, caches its `.bcert`, and elides proven slice bounds checks in generated code.

---

## Phase 4 — Verified Native Backend & Agent Workflow Integration

- [ ] Define `Backend` trait seam and build `battle-codegen-verified` minimal ARM64 & x86-64 emitter for `#[verified]` pure kernel modules.
- [ ] Add optional Lean 4 / AnTT-style proof-term adapter for `ProofEngine`.
- [ ] Ship IDE/LSP protocol adapter and native coding-agent skill bindings consuming `battle.diag/v1` JSON directly.
