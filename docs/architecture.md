# Battle Architecture

This document describes Battle's end-to-end compiler pipeline, content-addressed incremental query engine, formal intermediate representation (MIR), verification tiers, and dual-backend compilation strategy.

---

## 1. Compiler & Verification Pipeline

```mermaid
flowchart TD
    SRC["Battle Source (.btl) + battle.toml"] --> SYN["battle-syntax<br/>(Lossless Parser + Spans + Recovery)"]
    SYN --> DB["battle-db<br/>(Content-Addressed Incremental Query Engine)"]
    DB --> HIR["battle-hir<br/>(Name Resolution, Types, needs/fails Effects)"]
    HIR --> OWN["battle-ownership<br/>(Lifetime-Free View & Move Inference)"]
    OWN --> MIR["battle-mir<br/>(Formally Specified SSA/CFG MIR)"]

    MIR --> T0["Tier 0: battle check (<200ms)<br/>Types, Effects, Ownership"]
    MIR --> T1["Tier 1: battle test --affected / verify<br/>Property Shrinking + Finite Model Check"]
    MIR --> T2["Tier 2: battle prove<br/>VCGen + ProofEngine + .bcert Certs"]

    T2 --> CERT[("Content-Addressed<br/>Proof Certificates (.bcert)")]

    MIR --> BE1["Dev/App Backend: battle-codegen-rust<br/>(Safe Rust -> LLVM native / Wasm)"]
    MIR --> BE2["Kernel Backend (Phase 4): battle-codegen-verified<br/>(Minimal Verified ARM64 / x86-64)"]

    T0 --> DIAG["battle-diag<br/>(Terminal + battle.diag/v1 JSON)"]
    T1 --> DIAG
    T2 --> DIAG
```

---

## 2. Incremental Query Engine (`battle-db`)

To match Blood's ~0.2s incremental feedback loop while supporting formal proofs, `battle-db` separates **interface hashes** from **body hashes**:

- **`sig_hash(fn)`:** Canonical hash of parameter types, return type, `needs` row, `fails` row, `requires`, and `ensures`.
- **`body_hash(fn)`:** Canonical hash of the normalized `battle-mir` CFG for `fn`'s body (comments, whitespace, and formatting erased).
- **`fn_hash(fn)`:** Merkle hash combining `sig_hash(fn)`, `body_hash(fn)`, and the `fn_hash` of transitively referenced `#[verified]` callees.

Changing a function's *body* without altering its `sig_hash` never invalidates callers' type checks, effect checks, or ownership checks. Changing comments or formatting never changes `body_hash`, preserving `.bcert` proof cache hits in `<1ms`.

---

## 3. Formal Intermediate Representation (`battle-mir`)

`battle-mir` is the single source of truth shared by `battle-verify`, `battle-prove`, `battle-codegen-rust`, and `battle-codegen-verified`:

- **Explicit Control Flow:** Basic blocks ending in typed terminators (`Goto`, `Branch`, `Switch`, `Call`, `Fail`, `Return`, `Unreachable`).
- **Explicit Arithmetic Semantics:** Every arithmetic instruction carries its mode (`Checked`, `Saturating`, `Wrapping`).
- **Explicit Contract Nodes:** `Assume(pred)`, `Assert(pred, kind, span)`, `LoopInvariant(pred)`, and `Decreases(expr)`.
- **Explicit Effect Calls:** Capability calls reference typed `EffectOpId` tokens rather than opaque external symbols.
- **Canonical Serialization:** Deterministic binary/text encoding guarantees identical `fn_hash` values across machines and OSes.

---

## 4. Dual-Backend Strategy

1. **Dev & Application Backend (`battle-codegen-rust`):**
   - Lowers `battle-mir` into clean, readable Rust compiled via `rustc` / LLVM.
   - Emits runtime checks for `requires`/`ensures` and bounds checks during debug runs (`battle run`).
   - Elides proven bounds checks inside `#[verified]` functions **only** under `--release --strict` when a valid matching `.bcert` exists.
   - Supports full stdlib, HTTP, SQL, Wasm, and static monomorphization of `provide` effect handlers.

2. **Verified Kernel Backend (`battle-codegen-verified`, Phase 4):**
   - Targets only `#[verified]` pure modules with zero `needs` effects.
   - Small, auditable, semantics-preserving emitter targeting ARM64 and x86-64.
   - Grounded in formal machine-state semantics so proof guarantees carry closer to emitted bytes, following Rattle's end-to-end philosophy without forcing the entire application ecosystem through a verified backend.

---

## 5. Pluggable Proof Engines (`battle-prove`)

```rust
pub trait ProofEngine {
    fn engine_id(&self) -> &str;
    fn prove(&self, obligation: &VerificationCondition) -> ProofOutcome;
}
```

- **`BuiltinLinearSolver` (default, zero deps):** Interval propagation, linear arithmetic bounds, simple congruence, and concrete counterexample extraction.
- **`SmtLib2Adapter` (optional):** Emits standard SMT-LIB 2 and invokes `z3` if present on `PATH` (or writes `.smt2` with `--emit-smt`).
- **`Lean4Adapter` (Phase 3+/4):** Exports dependent proof obligations to Lean 4 / AnTT-style proof kernels for higher-order properties.
