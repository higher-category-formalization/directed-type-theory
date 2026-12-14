---
type: research-note
title: "Reusing higher category proofs through a common interpretation"
---

[Research](../index.md) · [Limitations and implementation](index.md) · Next → [implementation](implementation.md)

# Reusing higher category proofs through a common interpretation

## Proposed synthesis

A proof can travel between presentations when we know which comparison it constructs, how parameters act on it and how much evidence the next proof needs. For example, dependent Yoneda evaluates at an identity with the endpoint and arrow varying together. Applying it to a family of paths compares two triangle witnesses with two inverse homotopies. Passing to classes too early would discard the data needed for that step.

The paper gives a language and one mathematical interpretation for such proofs. It uses bisimplicial sets with arrows in one direction and paths in the other. Dependent terms are compatible sections. Shape boundaries compute under substitution. A separate flat parameter can change the categories used by a diagram. Completeness and cartesian lifting enter as mathematical conditions where needed. The construction assumes choice and finitely many inaccessible universe levels with a larger metatheory.

The crucial step from pointwise existence to a usable term works for representable families. Let $C,B$ be small complete Segal spaces and $f:C\to B$. Suppose for every vertex $t$ of a diagram $b:T\to B$ the presheaf of arrows from $f(-)$ to $b(t)$ is representable. Then there is $G:T\to C$ and a transformation $\epsilon:fG\to b$. For every diagram parameter $\sigma:S\to T$ and $H:S\to C$, there is an equivalence on spaces of transformations

$$
\mathrm{Nat}(H,G\sigma)\longrightarrow\mathrm{Nat}(fH,b\sigma),\qquad a\longmapsto(\epsilon\sigma)\circ f(a).
$$

Yoneda with its actual action gives a full image of representables. The display of representatives with a path to the given presheaf is trivial over this image. Choosing there supplies a coherent diagram. A second comparison recovers the cell whose composition is being tested. These steps also work in families over a horizontally constant base, with a level available above the small data.

The applications distinguish what can be reused.

* Riehl and Shulman 9.5 and 11.8 in Higher Structures 1 (2017) give dependent evaluation and the comparison of structured adjunctions. The interpretation keeps both homotopies. For complete inputs it also recovers existence of uniform transposes from a row adjunction.
* Buchholtz and Weinberger 5.2.6 and 5.2.14 in Higher Structures 7 (2023) require the selected lift under base change. The interpretation reads it at the image arrow. The cone comparison and marked lifting give the quasicategory case of the category-valued Yoneda theorem of Riehl and Verity, Journal of Pure and Applied Algebra 221 (2017), 6.0.1. Arbitrary transformations between preserving maps remain available.
* The pointwise criterion of Gratzer, Weinberger and Buchholtz, version 4, Theorem 4.4, is recovered by representing the opposite diagram. A cartesian display of small complete categories with initial objects in each fiber has a strict section initial in context. Transport need not preserve those objects.
* For pointwise extensions, the separate comma limits of *Synthetic Category Theory* I, 10 December 2026 draft, 13.1.8, suffice on the full eligible domain. An internal product proof and an independent quasicategory argument agree there by an equivalence respecting the counit. An all-diagram adjunction follows when every diagram qualifies.

For a map between fibrations in the complete Segal space model over a complete base, the paper tests the equivalence judgment by all diagrams on the first row. This explains when a mathematical comparison can be used on analytic inputs. It does not certify a software implementation. A checked source proof needs a faithful record of its statement, a joint interpretation of its rules and an identification of the resulting comparison.

## Limitations and open problems

1. For more general modal syntax, prove substitution through dependent locks, formation of the affected motives and compatibility of elimination with directed codes. Whole-context reversal does not reverse just one dependent variable.
2. To transport higher adjunction structures back from classes, compare spaces of lifts with prescribed images of the higher homotopies. The existence proof only lifts the maps and supplies homotopies. For the stronger coherence of Riehl and Shulman 11.14, compare the transported higher paths.
3. For a general cosmos or internal topos, construct the indexed sections, classifiers, smallness control and a replacement for vertex detection, or prove the needed representation step directly. Abstract weak pullbacks still need comparison with the strict presentations used for reflection.
4. For arbitrary varying boundaries, show that pullback preserves the required acyclic inclusions. For more general coercions, identify the underlying leaf maps and prove their coherence. Even a trivial value display needs the quantified marking condition for triviality of its marked section projection.
5. For further base squares, prove that the induced functor between comma indices preserves the required cone tests by restriction. For relative extensions, identify the appropriate cone over the specified base. A mapping property alone gives no unrestricted pointwise converse.
6. For a general cofinality comparison, identify the discrete targets, reflection and section tests at the required levels. Cone terminality alone does not perform that comparison.

## Proposed Issue dependency diff

These are proposed changes to evidence and dependencies, with no assumption about current tracker state. Mathematical claims can be evaluated independently of implementation completion.

| Record | Add as evidence or prerequisite | Keep independent or still required |
| --- | --- | --- |
| #1387 | Record the binder, comparison, witnesses, level and export test separately for Yoneda, transport, adjunction and extensions | Keep #1392 independent pending the discrete reflection and section comparisons |
| #1391 | Divide into supplied dependent limits, eligibility from separate limits, and a full right adjoint. Record the two paper derivations and their common extent | A theorem in an existing source calculus still needs the source-specific modal and size interpretation |
| #1400 | Use identity restriction on the entire space of legs and the path to the pasted counit. Require the mate under preservation | Do not infer a computation rule from the path or a blanket base-change result from comma pasting |
| #696 | Add direct restriction by component guards, equality on all restrictions and comparison with guarded products | Separate the raw pullback comparison from coherence for general implicit coercions. Retain the leaf-value restriction |
| #703 | Require the prepared source judgment, joint rule interpretation, compatible section induction and comparison of the extracted map | Replay supplies its own bounded judgment. General trace realization is a separate obligation if that route is retained |
| #1402 | Keep the bounded example as a test of claimed realization laws. Require a comparison with the specific evaluation and forgetting maps | No prerequisite from the paper construction to unrestricted trace realization. Keep the bounded substitution and evaluation results available |
| #530 | Track boundary and substitution laws, classifier bounds, product comparison, rule induction and extraction as separate implementation deliverables | The paper supplies mathematical specifications. A verified implementation requires its own evidence |

The detailed implementation recommendations are separate. Existing infrastructure suffices for the paper and proposed tests. No additional repository is proposed.
