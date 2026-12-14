---
type: research-note
title: "Dependency map for the general construction"
---

[Research](../index.md) · [Mathematical requirements](index.md) · Next → [design-map](design-map.md)

# Dependency map for the general construction

The earlier Kan map is unchanged. The evidence labels are defined in [survey](../01-literature/survey.md). Read [requirements](requirements.md) for the design comparisons. The arrows below are dependencies, not transfers assumed from the literature.

| Proof input | Judgment needed | Realization and soundness check | Output and first gap |
| --- | --- | --- | --- |
| Y and B quantify over dependent data | Context extension, sections, reindexing, sums, products | [displays](../03-language/displays.md) 1–2, table equations and proper Reedy lifting | Strict fragment at external levels. A stable choice for general path elimination is missing |
| Y uses endpoint extension, A uses triangles, B fixes two edges | Boundary, relative contraction, paths distinct from arrows | [displays](../03-language/displays.md) 2–3, pushout product, contraction criterion | Relative extensionality and selected base change. Need comparison with all cone tests for cartesian arrows |
| S 9.5 and V 6.0.1 in the groupoidal direction | Sections on a total underobject with variable source | [sections](../04-semantics/sections.md) 1–2, invariant union, relative covariance and identity center | Trivial evaluation and first-row comparison. General V requires marked maps |
| L 2.1.2.6 and Joyal–Tierney core powers | Interpret actual analytic families | [sections](../04-semantics/sections.md) 3, walking isomorphism lift, core of restriction map | Every small left fibration over the indicated quasicategories supplies data. No full indexed classifier |
| S 11.8 to Q 4.4.2 | Uniform transposes and specified inverse homotopies | [sections](../04-semantics/sections.md) 4 uses section 2 twice, then triangle restriction in powers | Analytic adjunction and hence fibered comma equivalence. Converse on structures open |
| K and modal annotations | Distinguish external witnesses, family terms and tests after restricting parameters | [displays](../03-language/displays.md) 4 proves only context operations. Prior [map](../06-applications/map.md) leads to external assembly | Missing internal category of spaces, detection theorem for chosen modes and indexed descent with the actual counit |

Common inputs are nested universes, the vertical Reedy theorem and ordinary presheaf operations. The first-row theorem needs no comparison of entire model categories. The analytic realization uses the Joyal model structure and core properties. The adjunction transfer does not require the Kan study or an internal universe. Neither the general application layer nor an integrated synthesis follows just from these branches.
