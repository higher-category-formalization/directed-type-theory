---
type: research-note
title: "Split presentation, stability under substitution, moving boundaries and comparison maps"
---

[Phase III](../index.md) · [Common specification (8c97f8ab716bc372)](index.md) · Next → [transfer](transfer.md)

# Split presentation, stability under substitution, moving boundaries and comparison maps

Interface summary for frozen specification `8c97f8ab716bc372`. This file records the established split presentation, joint realization and coherent comparison interfaces for C1 without adding or altering any rule in `judgments.md`, `equality-policy.md` or `assumptions.md`.

## Split tables, guards and marked lifts

- **Spaces instance** (`[01-strictification/c1-tables.md](../01-strictification/c1-tables.md)` T §§1–7): split table presentation on simplicial and bisimplicial sets with vertical homotopy theory, the four left actions ($C, H, Q, R$), generic vertical identity eliminator, code recoding and soundness without normalization.
- **General elegant Reedy presheaves and guard theorems** (`[01-strictification/split-guards.md](../01-strictification/split-guards.md)` S §§1–7, Theorem S):
  - Simultaneous split comprehension, level lift, dependent products, moving compatible patch systems, marked extensions and restricted coercions on simplicial presheaves over small elegant Reedy indices $I$ and $I \times \Delta$, with objectwise weak equivalences and injective fibrations as displays.
  - **Goodness and boundary guard** (S §3): a table domain $p : X \to T$ is *good* iff pullback along $p$ preserves trivial cofibrations, which is equivalent to columnwise goodness; finite patch unions with good intersections are good, and formation alone over all working-size displays is equivalent to the relative inclusion $J_K(h)$ being trivial for every trivial mono $h$.
  - **Marked lifts** (S §4): separate degree-one and vertex component tests justify fixed and moving marked extensions without selecting marked fillers.
- **Derived comparison on probes** (`[01-strictification/derived-guards.md](../01-strictification/derived-guards.md)` S' §§1–8): identifies strict products, prescribed restriction fibers, marked subobjects, modal transposes and discrete fibration base changes with their derived counterparts on all probes.

## Joint realization and strictness limits

- **Univalent universes and classifiers** (`[01-strictification/joint-universes.md](../01-strictification/joint-universes.md)` J1 §§1–5; `[01-strictification/joint-diagrams.md](../01-strictification/joint-diagrams.md)` J2 §§1–6): simultaneous realization of univalent code universes for the chosen $J$-eliminator, absolute left/right signed classifiers, first-vertex adjunction and coherent ordinal transport on arbitrary simplicial parameters.
- **Joint actions and strictness obstructions** (`[01-strictification/joint-actions.md](../01-strictification/joint-actions.md)` J3 §§1–8): simultaneous model of $C, H, Q, R$, mirrored boundaries, signed families, code reindexing and discrete fibration base change. J3 §5 proves that transport cannot commute literally with arbitrary isomorphisms and supplies the coherent replacement.

## Comparison with Phase II coherent semantics

- **Localization comparison** (`[04-comparison/localization.md](../04-comparison/localization.md)` L §§1.1–6.1, Lemma 1.2, Proposition 1.3, Lemma 5.1, Theorem L):
  - Comparing certified substitution lists at written level $n$ requires certificate proof bound $h \ge n + 1$ for quotation/decoding (Lemma 1.2), and a J3 tower for the proof bound (L §1.4).
  - Localization of the strict C1 interpretation agrees naturally with Phase II coherent semantics on terms, substitutions, boundaries, coercions and enlargements; unspecified top coherence remains free (Lemma 5.1).
- **Five shared applications** (`[07-applications/competitors.md](../07-applications/competitors.md)` A §§1–7.1, Theorem A; `[08-synthesis/applications.md](../08-synthesis/applications.md)` VA §§1–7): verifies Yoneda, cartesian transport, adjunction coherence, right Kan extensions and cofinality on the localized strict inputs.
