---
type: research-note
title: "Checking the specified cell against both analytic definitions"
---

[Research](../index.md) · [Applications and comparisons](index.md) · Next → [synthesis](synthesis.md)

# Checking the specified cell against both analytic definitions

This comparison is downstream of the derivation. It is needed because a map out of a join encoding a given natural transformation only up to homotopy does not supply a literal extension of the specified cylinder map. H and K are the editions of [model](../04-semantics/model.md). Numbers in parentheses are PDF pages.

**Claim.** For the small functors of [assembly](assembly.md), the cone test on a specified e agrees with the right dual of H 4.3.3.2. Consequently the cells proved to exist there solve that problem too. No existence theorem for extensions enters this comparison.

First, K 7.3.1.2 (1537) uses the coslice diagonal to give its transformation. The comparison of slice and arrow presentations in [model](../04-semantics/model.md) respects this transformation and remains an equivalence after pullback along u. Pulling a cone along an equivalence preserves and reflects its limit test by the equivalence on powers. Thus (1) is precisely that condition. For the rest work in the left orientation, taking opposites of the input categories and reversing the cell. Taking opposites carries the coslice diagonal to the slice diagonal and reverses the mapping-space test, giving K 7.3.1.5 (1538).

Write δ:I→J, F:I→D, G:J→D and β:F⇒Gδ for these left-oriented data. Let M be the pushout of I × [1] and J along I × {1} by δ. Denote the resulting map to D by f. Put Q=I ⋆_J J, the relative join, with its two ends I,J. By K 5.2.3.15 (1084) it is a quasicategory over the interval and by K 5.2.4.5 (1090–1093) the canonical θ:M→Q is a categorical equivalence over the interval. K 7.3.2.11 (1548–1549) identifies the full inclusion test on a diagram g:Q→D with the pointwise test on its induced unit. Its proof restricts to each J-vertex, where a triangle over I/j identifies the cone edge with the composite involving the unit and the slice transformation. At I-vertices the identity is final in the slice, so the test is automatic. The full inclusion test of K 7.3.2.1 (1545) is H 4.3.2.2 (289–290) over a point, since both use the slice contraction and colimit cone.

By the endpoint-relative equivalence of functor categories in K 7.3.2.12 (1549), choose g restricting to F,G such that gθ and f are equivalent relative to the ends. This is exactly a homotopy of units with fixed endpoints. The pointwise predicate is unchanged under that homotopy: whiskering and composing preserve paths and being a colimit depends on equivalence of the resulting comparison maps. Thus β passes the pointwise test iff g passes the full inclusion test. We have not assumed gθ=f.

Factor θ in the Joyal model structure as a cofibration j:M→Z followed by a trivial fibration t:Z→Q (H 2.2.5.1, 107). Then j is also a categorical equivalence, Z is a quasicategory with the induced projection to the interval, and t restricts on its zero fiber to a trivial fibration Z₀→I by pullback. Each zero fiber is full. The restriction [Z,D]→[M,D] is an equivalence by H 1.2.7.3 (57) and an isofibration by K 4.4.5.1 (727). In particular f has a strict lift f_Z, and any such lift is equivalent to gt because their restrictions are equivalent and restriction reflects equivalence of objects by full faithfulness. H 4.3.2.6(1),(2) (291–292) now gives

    f_Z extended from Z₀  iff  gt extended from Z₀  iff  g extended from I,

where extended means left Kan extended in the full inclusion sense. If these hold, j and f_Z witness H 4.3.3.2 (303–304) literally. Conversely, if f satisfies that definition, H 4.3.3.4 (304) supplies a lift along this very j passing the test. In that proposition the comparison to an existing witnessing correspondence is obtained by lifting against the target quasicategory and using invariance under equivalence of the full subcategory and ambient category. This proves the claim after returning to opposites.

As a further check, if u induces equivalences Map_A(a,a')→Map_B(ua,ua') for every a', the canonical h_a→W_{ua} is an equivalence. At b=ua the test (4) becomes Map_C(c,F a) by restriction and Yoneda. Evaluation on id_a follows the displayed counit comparison at id_{ua}, hence sends t to ε_a t. Its invertibility for all c proves ε_a invertible, recovering the dual of H 4.3.3.8 without assuming full faithfulness everywhere.
