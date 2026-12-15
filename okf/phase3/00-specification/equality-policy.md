---
type: research-note
title: "Reviewed rules · Judgmental equations, propositional equality and coherent equivalences for each rule"
---

[Phase III](../index.md) · [Common specification (8c97f8ab716bc372)](index.md) · Next → [assumptions](assumptions.md)

# Judgmental equations, propositional equality and coherent equivalences for each rule

## C1

Literal structural laws concern finite replacement up to bound names, including every annotation. Shape entailment is a side condition. Judgmental equality is typed reflexive, symmetric, transitive congruence, with term conversion and change of the common type along type equality. Type levels stay fixed. On a locally false directed guard all well-typed parallel terms and all types at a common level agree. No propagation of falsity across a lock is required.

Congruence compares identical constructor schemes with identical discrete parameters (including guard and patch formulas syntactically, order, tags, levels and lock letters). Compare expression arguments of $w$ and evaluation by entailed shape equality. Compare type and term slots in premise order at the left scopes and types, with explicit conversions as needed. Require both complete applications typed, the right result converted to the left type for term equality. Proofs of side conditions have no term positions. There is no extensional rule for replacing a guard by a logically equivalent formula in a type.

Compute application of an abstraction, both projections of a pair, $J$ on reflexivity at the given point, opening a box under its lock, decoding a quote, both up and down composites, and evaluation of a directed abstraction by the indicated substitutions, projections or local weakening. Use matching annotations. For **any** $s:E$ impose $s@r\equiv b_j[r]$ when the current guard entails $\psi[r]$ and $\phi_j[r]$. Substitution into a patch uses the same tuple on its restricted scope. No judgmental eta or equality reflection is imposed.

Identity terms and iterated identities carry path data. No directed interval induction is available. Univalence, classifier comparisons, transport of signs, adjunction comparisons and equivalences after localization are outside conversion. A strict model must validate the generated equations, including all annotations on which results depend. Equality of interpretations is never a new syntactic rule.
