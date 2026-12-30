# ADR 0002: Battle v0.1 Core Language Constraints

- **Status:** Accepted
- **Date:** 2026-12-30

## Context

Synthesizing Rattle and Blood creates four sharp design seams where maximal generality would explode compiler complexity, slow incremental checking past the `<200ms` target, or confuse AI coding agents during repair loops:

1. Lifetime-free view provenance across `struct`/`enum` fields and recursive types.
2. Full dependent types (AnTT-style) vs. refinement contracts over simple types.
3. Effect annotations on higher-order closures (`map`, `filter`, etc.).
4. Debug vs. release integer overflow divergence.

## Decision

For **Battle v0.1**:

1. **No views inside `struct`/`enum` fields (`E_OWN_VIEW_IN_STRUCT`).** Views (`&T`, `&mut T`, `&[T]`) are permitted only at function boundaries and in locals; aggregates own their data or use handles/indices.
2. **Simple types + SMT-friendly refinement contracts.** Use `requires`/`ensures`/`invariant`/`decreases` over simple monomorphic/parametric types instead of full dependent types. Optional length-indexed aliases remain future sugar.
3. **Implicit effect-row polymorphism for local closures.** Require explicit `needs`/`fails` annotations only at `pub` and `#[verified]` boundaries; closures inside `#[verified]` must be pure (`needs ∅`).
4. **Overflow-checked arithmetic everywhere by default.** Standard `+`, `-`, `*` emit proof obligations in `#[verified]` and trap deterministically in non-verified code across both debug and release builds. Wrapping and saturating semantics must be explicit (`wrapping_*`, `saturating_*`).

## Consequences

- Eliminates ~80% of Rust's borrow-checker complexity and structural aliasing in proofs.
- Keeps Tier 0 incremental checking fast and proof obligations small, local, and SMT-decidable.
- Prevents silent release-mode wraparound bugs in agent-generated code.
