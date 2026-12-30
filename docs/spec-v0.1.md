# Battle Language Specification (v0.1 Draft)

This document defines the normative surface syntax, type and effect system, lifetime-free ownership rules, contract clauses, and verification constructs for **Battle v0.1**.

---

## 1. Design Principles

1. **Familiar Surface, Stricter Core:** Rust-like braces, `fn`, `let`, `struct`, `enum`, and `match` maximize human readability and LLM pre-training recall.
2. **Effect Boundaries Are Proof Boundaries:** A function is either *pure* (no `needs` clause) or *effectful* (`needs ...`). Only pure functions may carry `#[verified]`.
3. **Zero Explicit Lifetime Parameters:** Functions never require `'a` annotations. Borrow provenance is inferred and checked automatically against caller moves.
4. **Progressive Correctness:** Contracts are checked at Tier 0 (syntax/types), exercised at Tier 1 (property shrinking + finite model checking), and formally discharged at Tier 2 (`battle prove`).

---

## 2. Lexical & Grammar Sketch (EBNF)

```ebnf
Module      := "module" Ident ";" Item*
Item        := Attr* ("pub")? (FnDecl | StructDecl | EnumDecl | EffectDecl | TestDecl | VerifyDecl)
Attr        := "#" "[" Ident "]"

FnDecl      := "fn" Ident "(" Params? ")" ("->" Type)? FnClauses Block
FnClauses   := (NeedsClause | FailsClause | RequiresClause | EnsuresClause)*
NeedsClause := "needs" Ident ("," Ident)*
FailsClause := "fails" Ident ("," Ident)*
RequiresClause := "requires" Expr
EnsuresClause  := "ensures" Expr

StructDecl  := "struct" Ident "{" (Ident ":" Type ",")* "}"
EnumDecl    := "enum" Ident "{" (Variant ",")* "}"
EffectDecl  := "effect" Ident "{" (FnSig ";")* "}"

TestDecl    := "test" StringLit Block
VerifyDecl  := "verify" StringLit "{" VerifyStmt* "}"
VerifyStmt  := "state" Ident ":" Type "=" Expr ";"
             | "step" "(" Ident "in" Expr ")" Block
             | "invariant" Expr ";"

WhileStmt   := "while" Expr LoopClause* Block
LoopClause  := ("invariant" | "decreases") Expr

ProvideStmt := "provide" Ident "=" Expr ";"
FailStmt    := "fail" Expr ";"
```

---

## 3. Types

### Primitives & Aggregates
- Unsigned integers: `u8`, `u16`, `u32`, `u64`, `usize`
- Signed integers: `i8`, `i16`, `i32`, `i64`, `isize`
- Boolean: `bool`
- Unit: `()`
- String slice/value: `Str`
- Views / slices: `&T`, `&mut T`, `&[T]`
- Fixed arrays: `[T; N]`
- User-defined: `struct`, `enum`

### Arithmetic Semantics
Standard `+`, `-`, `*` operators are **checked / overflow-free by default in both debug and release** (no silent release wraparound):
- Inside `#[verified]` functions, they generate compile-time overflow-free proof obligations (Tier 2).
- Outside `#[verified]`, overflow traps deterministically unless the caller opts into explicit `saturating_add`, `wrapping_add`, etc., which the prover models precisely.

---

## 4. Lifetime-Free Ownership & View Provenance

Battle eliminates explicit lifetime parameters (`'a`) while retaining compile-time memory safety without a garbage collector:

1. **Move-by-Default Ownership:** Non-`Copy` values have a single owner. Passing a value by value transfers ownership.
2. **Inferred View Provenance:** For any function returning a view (`&T`, `&[T]`), `battle-ownership` computes the provenance set:
   `Origins(result) ⊆ { param_i | param_i is a view or owned ref input }`
3. **Caller-Side Pinning:** When `let v = f(&owner, ...);` is evaluated, `owner` is **pinned** (cannot be moved or mutably borrowed) for the entire liveness range of `v`.
4. **No Escaping Locals:** Returning a view derived from a function-local binding is rejected at Tier 0 (`E_OWN_ESCAPE`).
5. **No Conflicting Aliasing:** An active `&mut T` prevents any simultaneous `&T` or `&mut T` to the same root (`E_OWN_ALIAS_CONFLICT`).
6. **No Views Inside Aggregates (v0.1):** `struct` and `enum` fields must hold owned values, handles, or integer indices—not `&T`, `&mut T`, or `&[T]` views (`E_OWN_VIEW_IN_STRUCT`). This avoids lifetime parameters on type declarations and eliminates structural aliasing during formal verification.

---

## 5. Effect & Failure System (`needs`, `fails`, `provide`)

- **Capabilities (`needs`):** Functions must declare every external capability they require (e.g., `Fs`, `Net`, `Clock`, `Env`, `Rand`, `Log`, or user-defined `effect`). Effects propagate transitively upward: a caller of `f` where `f` declares `needs Fs` must either declare `needs Fs` or handle it with `provide Fs = ...`.
- **Closure Effect Polymorphism:** Local closures and iterator adapters infer and propagate effect/failure rows implicitly so higher-order helpers like `map` require no generic effect annotations. Explicit rows are required only at `pub` and `#[verified]` boundaries.
- **Typed Failures (`fails`):** Functions list their exact failure variants (`fails IoError, TooShort`). Propagating via `?` merges the callee's error set into the caller's `fails` clause. Calling `fail Variant;` exits early with that variant.
- **Scoped Handlers (`provide`):** Inside any block (typically `main` or `test`), `provide Cap = Impl;` binds the capability statically for the lexical scope. In release builds, handlers are monomorphized for zero virtual-dispatch overhead.
- **Purity Constraint:** A function annotated with `#[verified]` may **not** carry a `needs` clause, may **not** call any function with a non-empty `needs` row, and may **not** pass effectful closures (`E_EFFECT_IN_VERIFIED`).

---

## 6. Formal Contracts & Verification Constructs

Battle v0.1 uses **SMT-friendly refinement contracts** over simple monomorphic/parametric types rather than full dependent types, keeping type checking `<200ms` incremental and agent retries minimal. Length-indexed aliases (e.g., `Slice<T, n>`) are deferred as optional syntax sugar.

- **`requires P`:** Precondition that **callers** must satisfy (Tier 2 proof obligation) and the callee may assume.
- **`ensures Q`:** Postcondition that the **callee** must guarantee on every normal return path. The identifier `result` refers to the return value.
- **`invariant I` (loop):** Must hold on loop entry and be preserved by every loop iteration.
- **`decreases M` (loop/recursion):** Non-negative integer measure strictly decreasing on every iteration/recursive call to prove termination.
- **`verify "name" { ... }`:** Declares a finite state-space model check explored exhaustively by Tier 1 (`battle verify`). Supports `prev(state)` to express transition invariants.

---

## 7. Reserved Diagnostic Categories

| Prefix | Meaning |
| :--- | :--- |
| `E_SYNTAX_*` | Lexical or grammatical error |
| `E_TYPE_*` | Type mismatch, missing return, invalid operator |
| `E_OWN_*` | Use-after-move, pinned move, escaping view, aliasing conflict |
| `E_EFFECT_*` | Missing `needs`, unhandled `fails`, effectful call inside `#[verified]` |
| `E_VERIFY_*` | Failing property test or violated `verify` state-machine invariant |
| `E_CONTRACT_*` | Unproven or falsified `requires`, `ensures`, `invariant`, or `decreases` |
