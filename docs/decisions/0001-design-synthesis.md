# ADR 0001: Synthesizing Rattle and Blood into Battle

- **Status:** Accepted
- **Date:** 2026-12-30

## Context

In December 2026, two landmark experimental systems languages arrived with sharply contrasting philosophies for AI-authored software:

- **Anthropic's Rattle** (`anthropics/rattle`) proved that Rust-like systems code can carry `requires`/`ensures` contracts and dependent-type proofs (via **AnTT**) all the way down to a formal x86-64/Linux machine model.
- **Anomaly/OpenCode's Blood** (`anomalyco/blood`) proved that AI coding agents thrive on sub-second incremental checking (~0.2s), lifetime-free ownership, explicit `needs`/`fails`/`provide` effect boundaries, property shrinking, and built-in finite model checking (`verify`).

Both projects are explicitly non-production previews, and each exposes the exact blind spot of the other: Rattle's mandatory global proof loop slows day-to-day engineering and complicates I/O code, while Blood's pre-alpha ownership checker lacks formal proof down to executable bytes.

## Decision

**Battle** will adopt a unified architecture with five core choices:

1. **Effect Boundaries Double as Proof Boundaries:** Adopt Blood's `needs`/`fails`/`provide` capability system and enforce that `#[verified]` code contains zero `needs` effects.
2. **Lifetime-Free Ownership Over Formal MIR:** Eliminate explicit `'a` annotations at the surface (Blood) and lower inferred view provenance into a formally specified SSA/CFG MIR (Rattle).
3. **Progressive 3-Tier Verification:** Replace all-or-nothing compilation with `battle check` (`<200ms`), `battle test --affected` / `battle verify`, and `battle prove --strict` backed by content-addressed `.bcert` proof certificates.
4. **Dual-Backend Bootstrapping:** Lower application code and early prototypes to safe Rust (`rustc`/LLVM) for immediate native execution with zero external solver/LLVM dependencies; isolate a minimal verified native emitter (ARM64/x86-64) strictly for `#[verified]` kernels in Phase 4.
5. **Native Agent Diagnostics:** Treat structured JSON (`battle.diag/v1`) with minimal `context_slice` and concrete counterexamples as a primary compiler output rather than an afterthought.

## Consequences

- **Positive:** Immediate developer/agent usability on standard `rustc` + `cargo` installs; clean separation between pure provable logic and mockable I/O; incremental proof caching avoids re-proving unchanged code.
- **Trade-offs:** Deferring the custom native backend until Phase 4 means early releases trust `rustc`/LLVM for codegen of `#[verified]` kernels while proving source-to-MIR contract correctness. This trade-off is documented explicitly in `.bcert` engine metadata and `ROADMAP.md`.
