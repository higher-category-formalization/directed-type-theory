---
type: research-note
title: "Synthesis evidence and dependency map"
---

[C1 algorithms](../index.md) · [Integrated Theorem S, execution order and worked example](index.md)

# Synthesis evidence and dependency map

## 1. Primary checks

The following original PDFs were checked directly at the indicated pages, counted from one. These comparisons locate methods and distinguish the relevant conclusions. No result for C1 follows by specializing one of these papers. The local primary editions covered these points.

* Sterling and Angiuli, *Normalization for Cubical Type Theory*, arXiv 2101.11479v2, 19 April 2021, p. 8 Definition 18 and p. 12 Theorems 41 and 42, Corollaries 45, 46 and 47. The extra data at an unstable neutral concern its exceptional locus. Normalization, its correctness, uniqueness and computational consequences are separate steps. Here a restricted call has the original list and delayed syntax, even when a different earlier patch can become forced.
* Gratzer, *Normalization for multimodal type theory*, arXiv 2301.11842v4, LMCS 22(1), article 27, 17 March 2026, pp. 27:34 and 27:35, Corollary 6.6 and Theorem 6.7. Equality testing by normalization and the recovery of already normal inputs are distinct results there. Here tightness of the frozen grammar is used when verifying a difference without running the producer.
* Bocquet, Kaposi and Sattler, *For the Metatheory of Type Theory, Internal Sconing Is Enough*, arXiv 2302.05190v2, 9 May 2023, p. 14 Theorem 18. Their induction relative to renamings supplies a section computing on variables for the stated displayed model with a variable operation. The interpretation used here includes general diagram substitutions and specialized program obligations on fibers. We import the proof interpreter from the extraction construction.
* Riehl and Shulman, *A type theory for synthetic infinity-categories*, arXiv 1705.07442v5, 8 June 2023, p. 24 Definitions 5.1 and 5.3, p. 32 Definition 6.2, p. 48 Definition 9.6 and Theorem 9.7. Distinguish the endpoint condition for arrows, the Segal hypothesis, transformations of maps, and evaluation for covariant families at an initial object. Our comparison for finite orders is a direct proof on competitors. It uses no general theorem turning an arbitrary marked section into a universal cone.

## 2. Dependency order and scope of the work

Frozen basis C1 8c97f8ab716bc372. The two files in the shared specification remain unchanged. Internal section names refer to Phase III and the two approved algorithm constructions. S denotes synthesis-calculus, W denotes synthesis-example.

| Already established input | Use in the composite |
| --- | --- |
| Structural §§1–6, C2a conversion §§1–5, C2b separation §§5,7, D diagrams §§1–3 | Open rows, conversion of contexts, proof insertion, constrained pattern changes, sharpening and reflection for the common verifier and substitutions |
| N normalization §§1,6,8–10 | Grammar, patch behavior, tightness and Theorem 8.2, finite judgment checks. The search in §9 is excluded |
| Conversion-machine §§2–6, conversion-totality §§1–5, conversion-interface §§1–2 | Certified C1 calls in K, source comparisons and proof checking of readings. The trace theorem also supplies the simulation bound for diagram evaluation |
| K checking §§1–6,9, with the separate extensions of §7 | Written requests, instruction provenance, endpoint order and original recording requirements |
| D §§2–3, G relative interpretation §§1–7, O opaque codes §§1–4 | Separate D grammar, polarity, weakening reflection and semantics for extraction |
| Extraction-basis §§1–3, extraction-realizers §§1–6, extraction-certificate §§1–5 | Diagram conversion, proof interpreter, exact subject, lifting, reruns and support. The operational proof uses the earlier conversion results with no converse dependency |
| X effective §§1–6 | Domain, required spelling, comparisons, substitution and support contracts. The searches of §§2–5 are comparison targets only |
| Extraction-application §§1–4, X §7, D §4 and A competitors §§5,7 | W reuses the reviewed marked leg and ordinal data. It adds a joint run with shared branch checks, a separate strict safety and equation request, a generic comparison test, and accounting across requests |

New arguments in S concern verified composition on a finite graph, preservation of the requested proof dependencies across checking and extraction, the distinction between cutting a conclusion and regenerating evidence for a new request, and shared accounting. W exhibits the interfaces and proves the additional calculations. Conversion supplies K, diagram conversion, strict comparisons and their clients. Extraction supplies strict, based and reindexed outputs. S consumes both and changes neither. No approved goal requires reopening.

## 3. Assumption tags

* **External choice.** Use classical sets, the full syntax quotients and sufficiently long finite segments of nested infinite Grothendieck universes with collecting room as in N §1 and G §2, including the enlarged structures of the two totality proofs. No choice of representative proofs, sections of the extra telescope or fillers is an input to the algorithm. Semantic uniqueness of elements where used in the sign argument does not identify proof records.
* **Vertex detection.** None. Formula tests use entire chains. Only the order example reduces transformations to pointwise inequalities, by an explicit monotonicity argument on every simplex.
* **Strict pullbacks.** Raw replacement and the chosen display operations have their stipulated substitution laws. D §4 gives a reading by families on tests in the example. No assumption makes arbitrary external pullback choices strictly stable. Comparison in a higher model needs the appropriate common realization, sizes and preservation data.
* **Proof status.** Paper construction and pseudocode. No Lean implementation or machine proof. The earlier reviews concern the components, not this synthesis.
