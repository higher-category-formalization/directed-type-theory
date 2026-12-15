---
type: research-note
title: "Core reductions, evaluation, normal forms, constraint decisions, checking and elaboration"
---

[Phase III](../index.md) · [Common specification (8c97f8ab716bc372)](index.md) · Next → [presentation](presentation.md)

# Core reductions, evaluation, normal forms, constraint decisions, checking and elaboration

Interface summary for frozen specification `8c97f8ab716bc372`. This file records the established computational interface and chapter locators for C1 without adding or altering any rule in `judgments.md`, `equality-policy.md` or `assumptions.md`.

## Structural rules, reduction and separation

- **Structural metatheory** (`[02-metatheory/structural.md](../02-metatheory/structural.md)` §§1–7): finite entailment of positive tope formulas over nonempty increasing Boolean chains (`Entails`), simultaneous capture-free replacement, weakening, typed cut, rebuilt shape telescopes, context conversion, functionality over identical shape lists and coherence of the restricted coercion order (ordered position deletion and mark weakening $m \to f \to \mathrm{plain}$, excluding strict fixed-to-fixed deletion).
- **Typed conversion and reduction** (`[02-metatheory/conversion.md](../02-metatheory/conversion.md)` C2a §§1–5): finite rule schemas, regularity and generation, subject reduction in typed scopes, functionality on entailed-equal shape lists (Lemma 4.1), propagation of parallel equality after an inconsistent block (Lemma 4.2) and ordered pattern congruence for guards (C2a §5).
- **Constructor separation without normalization** (`[02-metatheory/separation.md](../02-metatheory/separation.md)` C2b §§1–9, Theorem 6.1, Corollary 6.2, Proposition 8.1): sieve-supported displayed interpretation proving rigid constructor separation on live scopes, explicit failure of $\mathrm{quote}_n(\mathrm{El}_n(a)) \equiv a$ and worked moving-boundary overlap behavior (`[02-metatheory/overlap.md](../02-metatheory/overlap.md)` C2c §§1–3; `[02-metatheory/moving-example.md](../02-metatheory/moving-example.md)` §§1–3).

## Normalization and decision procedures

- **Normalization and conversion criterion** (`[02-metatheory/normalization.md](../02-metatheory/normalization.md)` N §§1–10, Lemma 1.1, Lemma 3.1, Lemma 6.1, Theorem 7.1, Theorem 8.2, Corollary 10.1):
  - Computable normal representatives for typed C1 judgments over classical sets with arbitrarily long finite segments of nested infinite Grothendieck universes.
  - Neutral evaluations that become forced on a patch are handled by taking the union of the old prescription sieve and forced patch restrictions (N §6, Lemma 6.1).
  - Live extension labels retain ordered pattern lists with maximal tuple-free leaves compared at the extension base; inconsistent fields are truncated and a dead base erases the label from the normal tree (N §1, §9).
  - Typed conversion is decided by equality of normal trees (`Convert`); mode words, tope entailment, ordered boundary patterns and indexed coercions are finitely decidable (N §§8–9). Scoped canonicity holds on closed live scopes (N §10, Corollary 10.1).

## Annotated checking and elaboration

- **Core checker** (`[03-normalization/checking.md](../03-normalization/checking.md)` K §§1–6, Theorem K, Lemmas 6.1–6.2): terminating, sound and complete decision procedures (`Form`, `Synth`, `At`, `EqualTypes`, `EqualTerms`, `Entails`) on fully annotated finite inputs with explicit evidence choices for marked abstractions and safety requests (`line`, `moving`, or `base` for fixed abstractions). Conversion is called only on independently formed parallel judgments.
- **Elaboration and inference** (`[03-normalization/checking.md](../03-normalization/checking.md)` K §7, Theorem 7.1, Proposition 7.2): separate reconstruction of elimination labels (including level slots over inconsistent scopes) and bounded inference for line evidence and fixed descent with a section. Arbitrary omitted witnesses or general proof search for unspecified moving generators are outside scope.
- **Proof accounting** (`[03-normalization/checking.md](../03-normalization/checking.md)` K §§8–9; `[08-synthesis/synthesis.md](../08-synthesis/synthesis.md)` VI §3): worked derivations and level/occurrence inventories consumed by comparison (`L`) and extraction (`X`).
