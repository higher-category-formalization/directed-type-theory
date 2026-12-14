---
type: index
title: "Proof reuse in higher category theory"
---

# Proof reuse in higher category theory

[Publication status and review guide](../../README.md) · Phase I research draft

**[Read the integrated paper](00-program/integrated.md)** · [Proof dependencies](00-program/integration-map.md) · [Sources and editions](00-program/evidence-map.md) · [Phase II collection](../phase2/index.md)

The central question is whether a proof preserves the **specified comparison map** when its language or model changes. For example, can individual limits produce a right Kan extension without already supplying a coherent family of choices?

## Reading routes

- **Foundations.** Start with the [source requirements](02-foundations/requirements.md), then follow the [language](03-language/language.md), [joint model](04-semantics/general-model.md) and [soundness proof](05-results/soundness.md).
- **Kan extensions.** Compare the [internal comma calculation](06-applications/comma.md) with the [analytic construction](06-applications/assembly.md). [Export](05-results/export.md) identifies when the two agree, including the counit.
- **Implementation.** Read the [compatibility assessment](06-applications/interfaces.md), [implementation tasks](07-decisions/implementation.md) and [proposed Hub changes](07-decisions/hub-proposal.md).

## Scope

The paper uses choice, a finite hierarchy of universes at strongly inaccessible heights and a larger metatheory. Independent agent review covers the stated fragment. Machine verification, validation of the entire existing calculus and a certified implementation remain open.

## Collection

| Section | Notes | How to read it |
| --- | ---: | --- |
| [Paper and proof guide](00-program/index.md) | 3 | Read the integrated paper first. The dependency map orders its proofs, and the evidence map separates cited results from reconstructions. |
| [Literature and source checks](01-literature/index.md) | 9 | Compare the original hypotheses before reusing a theorem. The evidence notes identify editions and the scope of each comparison. |
| [Mathematical requirements](02-foundations/index.md) | 3 | Start with the universal properties that the language must express. Track how the formal requirements lead to the general construction. |
| [Language and judgments](03-language/index.md) | 4 | Read the dependent language alongside the earlier external calculus of diagrams. The two use different substitution principles. |
| [Models and constructions](04-semantics/index.md) | 11 | Follow the joint interpretation through dependent sections, classifiers, variance and representation. The separate analytic realization supports the second Kan extension argument. |
| [Soundness and analytic export](05-results/index.md) | 4 | Check the exact rule set covered by soundness, then the hypotheses under which the comparison survives passage to analytic diagrams. |
| [Applications and comparisons](06-applications/index.md) | 10 | Follow the recovery of Yoneda, transport and adjunctions. Compare the internal comma construction with the independent analytic proof before reading Export. |
| [Limitations and implementation](07-decisions/index.md) | 3 | The Hub proposal is the final recommendation. The earlier Kan study records the origin of some proposals. These are proposed changes to the Hub. |
