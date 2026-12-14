---
type: research-note
title: "Open problems and proposed Issue dependencies"
---

[Research](../index.md) · [Limitations and implementation](index.md)

# Open problems and proposed Issue dependencies

This proposal uses project evidence dated 14 December 2026. It describes dependencies between claims. It makes no changes to Issue state, priority or completion counts.

## Proposed changes

| Record | Proposed change | Evidence still required |
| --- | --- | --- |
| #1387 source audit | Add the right Kan comparison under #1391 as evidence. Record the input, the construction of directed action and the specified cell separately. | Check each downstream use against the strength it needs. Leave the Quillen A comparison in #1392 independent. |
| #1391 right Kan extension | List three results separately. Rzk uses a supplied family. Gratzer, Weinberger and Buchholtz assume completeness and use flat parameters. The paper constructs solutions on the full subcategory of eligible diagrams. | To claim the cited synthetic theorem in the existing calculus, derive the required action from the source assumptions and compare the resulting adjunction and formula. Retain the separate counit comparison in #1400. |
| #703 concrete soundness | Record the diagram model as evidence for a coherent interpretation strategy. Keep the construction of a sound interpretation of the actual rules as a prerequisite for transfer of checked proofs. | Establish natural evaluation and substitution in one intended model with the actual classifiers, coercions and size bounds. Compare the meanings of the theorem’s operations in that model. |
| #1402 restriction obstruction | Keep the obstruction and the bounded results as tests of a proposed realization law. Add no dependency from the external Kan proof to this law. | For a proposed presentation, exhibit the required section comparison or determine why it does not apply. A revised soundness proof must justify its own realization principle. |

The source comparison can proceed independently of #703. Transferring a checked proof requires source fidelity, concrete validity and identification of the interpreted conclusion.

## Open mathematics

1. **Recover the intended input in the calculus.** Can flat tests be expressed and used to derive a directed family, or can one bypass that family by representing the entire cone diagram? Show how the modal quantifiers, universe levels and relevant extensionality assumptions are interpreted. Identify the actual comma projection, cone and map given by counit composition. External vertices have no established identification here with the source’s flat variables.
2. **Realize the rules in context.** In the selected Reedy semantics, derive sections natural under all test maps for the expressions admitted by the rules. Prove that substitution, decoding, boundary evaluation and forgetting agree, including the product comparisons used by conversion. The diagram model starts from coherent maps and factors through a full subcategory. It supplies no way to turn an arbitrary family of values satisfying membership separately at each valuation into a section.
3. **Compare the restriction interpreter with the bounded example.** Given the selected hierarchy at height three, the decoded level-zero two-point restriction over the horizontal edge has a section exactly for matching endpoint colors. The telescope substitution, lookups, glued boundary and restriction comparisons in #1486, #1492, #1495 and #1500 support this test. With the value laws and product comparison, #1503 gives a pointwise member trace even though the selected telescope restriction lacks a section. For a presentation satisfying those laws and unrestricted realization, a map from its reindexed sections to the mixed instance suffices for the contradiction. This concerns the realization premise in #1402. It does not refute extension types with a fresh shape variable or every interpretation of the calculus.

   The bounded evaluator associated with #1504 reads the two variable branches under the specified endpoint guards and glues them on the union. Its tests commute with precomposition. The next comparison is to identify syntax-directed interpretation of the **whole restriction** and its forgetting map with the selected data. Even this comparison would leave general coherent evaluation open.
4. **Broader transport.** For a new base square prove the induced comparison on the relevant cones. Relative extensions need a cone test over the given base. Internal use needs stable detection of representability and descent in varying contexts. These are separate extensions of scope.

## Implementation and certification

For a checked transfer, specify the supported source fragment and link elaboration and replay to its judgments. Formalize the model laws and the translation of the designated cell and mapping equivalence. Check that the resulting theorem has the intended quantifiers at the same levels. These tasks can use existing project infrastructure. The paper result introduces no separate build or publication requirement.
