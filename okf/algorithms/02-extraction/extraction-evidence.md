---
type: research-note
title: "Extraction dependency map and primary evidence"
---

[C1 algorithms](../index.md) · [Search-free evidence-preserving direct extraction (refining X3 on full X1)](index.md)

# Extraction dependency map and primary evidence

## 1. Primary checks

The indicated page-indexed texts of the primary editions were checked directly. Pages count from the first PDF page. These are methodological and scope comparisons. The algorithm and its proof here do not follow by instantiation of a theorem in these papers.

* Bocquet, Kaposi and Sattler, Relative induction principles for type theories, arXiv 2102.11649 v2, 19 July 2021, Lemma 12 p. 12 and §5.6 p. 15. The renaming lemma takes a displayed model without context extensions and the variable map and yields a relative section. Their conservativity discussion uses a congruence on intensional syntax in the comparison with extensional syntax. Here the index category allows all D substitutions over the parameters. Using quotient classes alone leaves open how to compute a safety derivation.
* Bocquet, Kaposi and Sattler, For the Metatheory of Type Theory, Internal Sconing Is Enough, arXiv 2302.05190 v2, 9 May 2023, §5.2 Theorem 18 p. 14. For the specified renaming functor the displayed higher-order model with a variable operation gives a section of the displayed contextualization computing on variables. Compare the separate tasks of realizing the frame, negative variables and extras in R §§3,5. None of the three program constructions is supplied by this induction principle.
* Gratzer, Normalization for multimodal type theory, arXiv 2301.11842 v4, LMCS 22(1), article 27, published 17 March 2026. Corollary 6.6 p. 34 characterizes the two conversions by normal forms, Theorem 6.7 p. 35 gives recovery of normal inputs. For C1 the corresponding dependencies are N §§1,8 and the reviewed conversion proofs. The D trace pruning, replay through marked obligations and recovery under the frame are separate arguments.
* Riehl and Shulman, A type theory for synthetic infinity-categories, arXiv 1705.07442 v5, 8 June 2023. Definitions 5.1 and 5.3 p. 24 distinguish an endpoint-constrained arrow from the Segal condition, Definition 6.2 p. 32 uses arrows in a function type for natural transformations of maps between Segal types. Definition 9.6 and Theorem 9.7 p. 48 use contractible outgoing hom-types for initiality and obtain the evaluation equivalence for covariant families at an initial point. The calculation in extraction-application §4 proves its own competitor comparison for nerves of orders. C1 typing of the marked leg imposes no general Segal or covariance hypothesis.

## 2. Dependency map

All internal locators refer to the frozen Phase III texts or the algorithm notes. Logical dependence runs from each left entry to its consumers on the right.

| Source | Use and consumers |
| --- | --- |
| C1 judgments, equality policy, assumptions, structural §§1–6 and C2a conversion §§1–5 | Scope and premise order, generation, raw substitution, observer transport, equal lists and constrained pattern change in extraction-basis §§1–3 and all certificate cuts |
| D diagrams §§1–3, N normalization §§1,8, C2b separation §7, O opaque codes §2 | D proof rules and sharpening, injectivity after weakening, label alignment and identity exchanges for basis §§2–3 and R §5 |
| conversion-machine §§2–6, conversion-totality §§1–5 and conversion-interface §§1–2 | Certified source normalization and proof comparison, D trace simulation and evidence interface. No dependency in the reverse direction |
| G relative interpretation §§1–6, O §§1–4 | Polarity, semantic interpretation of all C1 proofs, admissible extension and the two sign inductions rebuilt in R §§2–6. O §5 and G §§8–9 delimit additional hypotheses |
| X effective §§1–3 and K checking §§1–7 | Domain, erasure and supplied proofs, expression tables and exact subject in extraction-basis and extraction-certificate §§1,5. Neither Find nor Complete is a dependency of R |
| R and basis, G §7, O §4, X §§4–6 and K §9 | Extraction-certificate §§1–5 including both lifting computations, reindexing, reruns, support and costs |
| D §4, G §8, X §7, A competitors §§5,7 | Extraction-application §§1–4 changes the evidence, package and ordinal diagram and proves universality for that example. L localization §§1,3–6 and A §5 would be additional inputs for general semantic comparison |
| Both algorithm specifications and their consumers | The conversion specification governs certified calls in basis and certificate and the future shared verifier. The extraction specification governs basis, R, E, application and the future synthesis. No change to either, to conversion approval or to archived phases |

New work consists of D trace simulation and exact proof-bearing spelling, the additional sets of finite tokens and full proof interpreter with family calls, their compatibility with the opaque extensions and sign inductions, and the resulting replacement of all enumeration in X3. The lifting and substitution algorithms use X4–5 with the new strict procedure. The support fold specializes X6. No change to the class theorem of G or to the judgments is required.

## 3. Assumption tags

* **External choice.** Use the classical set and universe assumptions of G §2 and N §1 with collecting room and full syntactic quotients. In the semantic negative product each required element is unique if it exists. The graph of this relation supplies the array. No selection of a D proof family, choice of fillers, global sections of the extra telescope or internal choice rule is used by the program. The ordinal example gives explicit maps.
* **Vertex detection.** None for categorical equivalence or guards. The chain tests examine whole simplices. In the external example uniqueness in an order and the proof of monotonicity on a product simplex justify the particular pointwise test.
* **Strict pullbacks.** Formal replacement and the projections of D have the stipulated split action. Mathematical arrays reindex by precomposition. The example uses D §4's families on tests and their representations. No literal stability of arbitrary choices of pullbacks is assumed for an external category. A homotopical comparison still needs the specified realization, comparison diagrams and preservation hypotheses.
* **Verification.** These are original paper proofs and implementable pseudocode resting on the identified archived results and the reviewed conversion theorem. No machine verification of extraction or execution of a Lean kernel is asserted.
