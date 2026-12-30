# AGENTS.md — Guide for Autonomous Coding Agents

This file defines repository conventions, design invariants, and verification workflows for AI coding agents contributing to **Battle** (`rubum/battle`).

---

## 1. Core Architectural Invariants

1. **Effect Boundaries = Proof Boundaries:**
   - Functions annotated with `#[verified]` **must not** declare or transitively invoke any `needs` effect.
   - Any change that weakens this check is a soundness regression and must be rejected.

2. **Progressive Verification Never Blocks Fast Iteration:**
   - `battle check` (Tier 0) must remain sub-second and incremental. Unproven `#[verified]` contracts warn in Tier 0/1 and fail hard only under `battle prove --strict` or `battle build --release --strict`.

3. **Zero Unsound Bounds-Check Elision:**
   - A backend may elide runtime bounds or overflow checks inside `#[verified]` code **only** when a cryptographically matching `.bcert` proof certificate exists for that function's canonical MIR hash.

4. **Frontend Safety:**
   - All compiler frontend, analysis, verification, and CLI crates should declare `#![forbid(unsafe_code)]`.

5. **Agents Are First-Class Diagnostics Consumers:**
   - Every user-facing compiler error, failed proof obligation, property counterexample, or model-check trace must emit both readable terminal text and valid [`battle.diag/v1`](docs/diagnostics-protocol.md) JSON under `--format=json`.

---

## 2. Planned Workspace Layout

```text
battle/
├── Cargo.toml
├── docs/
│   ├── spec-v0.1.md
│   ├── architecture.md
│   ├── diagnostics-protocol.md
│   ├── proof-certificates.md
│   └── decisions/
├── examples/
│   ├── safe_buffer.btl
│   ├── circuit_breaker.btl
│   └── kv_service.btl
└── crates/
    ├── battle-span/            # FileId, Span, Symbol interner, content hashing
    ├── battle-diag/            # Terminal + battle.diag/v1 JSON renderer
    ├── battle-syntax/          # Lossless parser & CST/AST with recovery
    ├── battle-db/              # Content-addressed incremental query database
    ├── battle-hir/             # Name resolution, types, needs/fails effect rows
    ├── battle-ownership/       # Lifetime-free move & view-provenance analyzer
    ├── battle-mir/             # Formally specified SSA/CFG MIR & canonical serializer
    ├── battle-verify/          # Tier 1 property shrinking & BFS model checker
    ├── battle-prove/           # Tier 2 VCGen, built-in solver, Z3/Lean adapters, .bcert
    ├── battle-codegen-rust/    # Dev/app backend lowering MIR -> safe Rust
    ├── battle-codegen-verified/# Phase 4 minimal verified ARM64/x86-64 emitter
    └── battle-cli/             # `battle` CLI binary
```

---

## 3. Target Toolchain & Commands

Minimum host tooling for Phases 0–2: `rustc` (stable, 1.90+) and `cargo`. External solvers (`z3`, `cvc5`, `lean4`) are **optional** adapters and must never be required for `cargo test --workspace`.

Once the Cargo workspace is initialized in Phase 0:

```bash
cargo test --workspace
cargo clippy --workspace --all-targets -- -D warnings
cargo run -p battle-cli -- check examples/safe_buffer.btl --format=json
cargo run -p battle-cli -- prove examples/safe_buffer.btl --strict --format=json
```

---

## 4. Documentation First Rule

Before implementing or modifying any language semantics, effect rule, diagnostic field, or certificate format, update the corresponding specification in `docs/` and keep `examples/*.btl` valid against `docs/spec-v0.1.md`.
