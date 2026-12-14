# Directed type theory

Can a directed dependent proof of a higher-categorical theorem—such as assembling a pointwise right Kan extension from local limits—be interpreted in a general Grothendieck infinity-topos without external choice or vertex detection, and extracted into model-independent infinity-cosmos theorems preserving the specified universal cells?

## Phase II (current draft)

**[Read the unified Phase II paper](okf/phase2/00-synthesis/synthesis.md)** · [Browse Phase II collection](okf/phase2/index.md) · [Proof dependencies and Phase I replacements](okf/phase2/00-synthesis/dependency-map.md)

Phase II extends and generalizes Phase I along eight independently reviewed directions and a unified synthesis:

- **Internal infinity-topos semantics (`3b`)**: coherent directed interpretation over a Grothendieck infinity-topos without external witness choice, blanket vertex detection, or strict pullbacks ([topos](okf/phase2/01-topos/topos.md)), including a nonconstant circle-sheaf application with no global index object.
- **Language extensions (`S4`, `S1`)**: derived and strict criteria for [moving boundaries and implicit coercions](okf/phase2/02-boundaries/boundaries.md), plus [dependent modal locks and individual direction reversal](okf/phase2/03-locks/locks.md) with explicit obstructions and maximal corrections.
- **Diagram changes and higher witnesses (`S6`, `A5`, `A2`)**: bidirectional [cofinality / Quillen A](okf/phase2/04-cofinality/cofinality.md), [relative Kan extensions and general-square base change](okf/phase2/05-kan/kan.md), and exact path-space obstructions for [higher adjunction coherence](okf/phase2/06-adjunction/adjunction.md).
- **Model-independent transfer and proof extraction (`3a`, `3c`)**: minimal-hypothesis [infinity-cosmos transfer](okf/phase2/07-cosmos/cosmos.md) and the [internal–external comparison and categorical proof-extraction bridge](okf/phase2/08-bridge/bridge.md) (Theorems I–V) demonstrated on Yoneda, cartesian transport, adjunctions, pointwise Kan extensions, and cofinality.

## Phase I (archived baseline)

**[Read the Phase I integrated paper](okf/research/00-program/integrated.md)** · [Browse Phase I collection](okf/research/index.md) · [Trace Phase I proofs](okf/research/00-program/integration-map.md) · [Check Phase I sources](okf/research/00-program/evidence-map.md)

Phase I remains preserved as the archived split vertical Reedy baseline referenced by the Phase II replacement ledger.

## Status

Both Phase I and Phase II are public research drafts generated and reviewed by AI agents. Independent human mathematical refereeing and machine verification remain open. Phase II internal semantics uses coherent (path-based) computation rather than raw syntactic strict conversion; unrestricted syntactic conservativity and the unrestricted directed internal-language theorem (`3d`) remain open. The papers do not certify the existing Rzk language or compiler.

## How to review a claim

1. Start from [Theorem 0.1](okf/phase2/00-synthesis/synthesis.md) and the acyclic proof order in [Appendix R / dependency-map](okf/phase2/00-synthesis/dependency-map.md).
2. Check internal semantics ([3b](okf/phase2/01-topos/topos.md)) against categorical transfer ([3a](okf/phase2/07-cosmos/cosmos.md)) and extraction ([3c](okf/phase2/08-bridge/bridge.md)) on the specified comparison maps and designated counits.
3. For concrete obstructions and scope limits, inspect [S4 strict/coercions](okf/phase2/02-boundaries/boundaries-strict.md), [S1 reversal](okf/phase2/03-locks/locks-reversal.md), [A2 lifts](okf/phase2/06-adjunction/adjunction-lifts.md), and [3a cotensor preservation](okf/phase2/07-cosmos/cosmos-applications.md).

## Relation to HCFP

The [Knowledge Hub](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories) coordinates formalization and integration. This repository holds the mathematical specifications and paper proofs. The [implementation notes](okf/research/07-decisions/implementation.md) and [open questions](okf/research/07-decisions/hub-proposal.md) are proposals and do not change project priorities or discharge formal obligations in [Rzk Lean Core](https://github.com/higher-category-formalization/rzk-lean-core).
