---
type: research-note
title: "Evidence and dependency map for the C1 evaluator"
---

[C1 algorithms](../index.md) · [Proof-producing directed NbE and conversion decision (replacing K §2 enumeration)](index.md)

# Evidence and dependency map for the C1 evaluator

The baseline is C1 8c97f8ab716bc372. I read the algorithm contracts and the Phase III originals. The two algorithms share the judgments. This argument refines an operation on certified inputs. It changes no rule, file in the specification, evidence choice or extraction claim.

## Sources checked

The following primary editions were checked directly in page-indexed originals. The cubical and simplicial page numbers are PDF pages.

* Sterling and Angiuli, *Normalization for Cubical Type Theory*, arXiv 2101.11479v2, 19 April 2021. Page 3 explains the endpoint contribution to instability of path application. Definition 18 on p. 8 pairs a neutral with the computability data on its exceptional region. On p. 12 see Construction 39 for variables, Theorems 41 and 42 for normalization and correctness, Lemma 44 and Corollaries 45 through 47 for tightness, effectivity and the equality test. The passage to a recursive tracker there uses enumerability. It does not specify an algorithm applying raw C1 closures.
* Weinberger, Ahrens, Buchholtz and North, *Towards Normalization of Simplicial Type Theory via Synthetic Tait Computability*, HoTT/UF 2022 abstract, §3 p. 2. The suggested test for an extension application involves the argument landing in the distinguished shape. This is a progress report. It gives motivation for the test, no termination result used below.
* Gratzer, *Normalization for multimodal type theory*, arXiv 2301.11842v4, LMCS 22(1), article 27 (2026), pp. 27:34–35, Theorems 6.4 and 6.5, Corollary 6.6 and Theorem 6.7. Distinguish equality invariance and representation from the induction computing the image of a normal or neutral input. The calculus and its modalities differ. In particular no theorem for C1 follows by supplying a mode decision procedure.

These are comparisons of methods. No external normalization, gluing or type checking theorem is a premise. The local sources cover the claims used here.

## Dependencies in proof order

* Structural §§1–6 supply the open proof convention, finite chain tests, substitution, context change, typed insertion and functionality. Conversion (C2a) §§1–3 supply generation, matching roots and replacement. C2a §§4–5 supply functionality at entailed shape equality, collapse with typed endpoints and constrained change of patterns. Separation (C2b) §5 gives the constrained calculation at section terms.
* Normalization (N) §1 fixes the grammar and comparison of witnesses. Sections 2–7 construct the world model, including neutral decoding, reflection at locks and patch union. The new termination argument extends those constructions and checks the extra conditions. N §8, especially tightness and Theorem 8.2, is used separately for equality of trees **already produced** at equal types and for the negative verdict. It precedes N §9's search. We use the finite grammar and verifier of §9 and the open tests of §10. No invocation of its proof enumeration.
* New work in conversion-machine and conversion-totality gives the executable values, reindexing by replay, trace semantics, local predicates on the fibers, proof reconstruction and comparison. Checking (K) §§1–6 supplies the caller invariant. Both certified comparison operations and hence all their consumers, including lists, safety instructions, overlap, maps and the later elaboration clients, may use the replacement. K §9 governs recording. The future extraction algorithm may call it only with certified inputs. Synthesis consumes both proof interfaces, costs and their example. No downstream algorithm approval is assumed.
* Assumptions. Classical external sets, finite segments of nested infinite Grothendieck universes with collecting room as in N. Full natural levels. External choice of representatives or fillers is unused. Vertex detection is unused, including for disjunction. Strict pullbacks in a categorical model are unused. The literal squares here are laws of finite substitution. Computation itself uses finite data and unbounded natural numbers. These are paper proofs.
