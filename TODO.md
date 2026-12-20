# Open questions for mRsk interpretation and theorem transfer

Working notes against [f003b1d](https://github.com/higher-category-formalization/directed-type-theory/tree/f003b1d560874d6623759042babd2cec0be2ade6), Phase III C1 8c97f8ab716bc372. “Open” means that the project still needs the indicated argument or an exact reference covering its hypotheses. No claim of novelty is intended. A paper solution can be a comparison theorem, a counterexample, or a reduction isolating the missing premise.

Start with **1**. Its endpoint and identity comparisons feed **2** and **3**. **4** and **5** can be studied independently. **6** asks when a result in one presentation travels to another. The [five stages of transfer](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories/issues/1977) distinguish using a function on a carrier from interpreting a categorical operation. Only the latter requires these comparisons.

## 1. Which composition does a checked term denote?

- [ ] Compare the actual C1 hom, identity and composition data with the Segal diagram, naturally in parameters.

For a Reedy fibrant complete Segal space $X$, take the ordered fiber
$M_X(x,y)=\operatorname{fib}_{(x,y)}((d_1,d_0):X_1\to X_0^2)$.
Work first over the entire object space of pairs, then pull back along variable endpoints. Identify the two-patch display with this fiber and the constant abstraction with $s_0$. For triples compare the source witness with the span

$$
X_1\times_{X_0}X_1 \xleftarrow{(d_2,d_0)} X_2 \xrightarrow{d_1} X_1.
$$

The Segal equivalence controls choices of fillers. What exhibits the **particular** interpreted composite as the image of such a filler with the prescribed boundary? Specify the space of comparisons relative to that boundary. Determine when the unit comparisons extend over both degeneracies and the two parenthesizations agree over $X_3$. Separate a coherent comparison from any demand for a strictly natural inverse.

**Test.** The nerve of $[1]$ detects reversed endpoints. Use $[2]$ for a nonidentity composite and a space with nontrivial loops to detect loss of higher data. Give the comparison after an arbitrary parameter pullback, including its compatibility with a second pullback.

[Phase III applications §1](okf/phase3/08-synthesis/applications.md) · [Localization §§2–3, 6](okf/phase3/04-comparison/localization.md) · [Hub #2771](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories/issues/2771)

## 2. Does the interpreted Yoneda map evaluate at the same identity?

- [ ] Exhibit a commuting square of spaces between source evaluation and the concrete derived slice evaluation.

Fix $a\in X_0$ and a Reedy left fibration $E\to X$. Write $X_{a/}$ for the outgoing representable over $X$. The bottom map should be
$\mathbf R\operatorname{Map}_{/X}(X_{a/},E)\to E_a$
given by restriction along the identity point. The top map is the interpretation of the checked evaluation term. Construct both vertical comparisons, tracking the chosen model of the comma object and the identity from **1**.

**First calculation.** Evaluate both composites on an arbitrary vertical simplex $\Delta^r$, including how the section is replaced when computing the derived mapping space. Check faces and degeneracies, then change $a$ in a family. Determine the precise fibrancy assumptions under which strict fibers compute the required derived fibers. Transport the inverse and both homotopies if the source proof uses them. An abstract equivalence between the two spaces leaves the identification of the map open.

[Applications §2](okf/phase3/08-synthesis/applications.md) gives the semantic evaluation argument. [#2309](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories/issues/2309) compares the initial-vertex test. [#1131](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories/issues/1131) concerns the source input. The remaining comparison belongs to [#706](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories/issues/706).

## 3. Which hypotheses carry constant finality through a function type?

- [ ] Give a relative proof comparing the source contraction with the contraction of the analytic mapping space.

For a final vertex $b$ of $B$ and $F:A\to B$, compare the interpreted ordered hom into the constant functor with
$\operatorname{Map}_{\operatorname{Fun}(A,B)}(F,\Delta b)$.
Identify the actual constant diagram by evaluation. Trace the center and contracting paths through the comparison, including the role of function extensionality.

**Question.** Can one derive the needed coherence from a contractible family of choices over the indexing diagram? Write down the diagram and its transition maps. Explain which step uses completeness, which uses fibrancy, and which only uses the Segal condition. Test $A=[1]$ to expose the naturality square and a one-object groupoid with automorphisms to test equivariance. Pointwise choices alone do not supply the square.

[Localization §2](okf/phase3/04-comparison/localization.md) · [Source calculation #1799](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories/issues/1799) · [Transfer #707](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories/issues/707)

## 4. When can external carrier change extend to a change of semantic universe?

- [ ] Find a sufficient preservation criterion for a specified fragment and a first failure outside it.

The two selectors at $U_0$ admit an external interpretation on each carrier. For either projection $p$, every map $f:A\to B$ satisfies $f(p_A(x,y))=p_B(fx,fy)$. This calculation alone supplies neither a code for every carrier in one small universe nor a comparison of dependent operations.

Start with a map of code families and a comparison of decodings. For dependent products write the comparison with evaluation before asserting it is invertible. Then add a boundary extension and track its prescribed section. Which pullback, dependent product and marked-lift comparisons make interpretation commute with substitution and two successive changes of height? Distinguish a bound on the visible judgment from a bound on its whole proof. Try to separate the conditions with an embedding preserving the decoded carriers but missing a required family of sections.

**Deliverable.** A table of preserved operations and comparison strengths for a stated fragment, with a worked dependent example. Keep the external selector generalization independent of this stronger question.

[Localization §§1.1, 5.4, 6](okf/phase3/04-comparison/localization.md) · [#2770](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories/issues/2770) · [#700](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories/issues/700)

## 5. How much stability of marks does the comparison actually require?

- [ ] Determine when restriction of the least marked lift suffices for the concrete comparisons in **1–3**, and where reflection would be needed.

[Split guards §4](okf/phase3/01-strictification/split-guards.md) supplies the marking construction. For a restriction $r$ between probes, separate $r(M_i)\subseteq M_j$ from $M_i=r^{-1}(M_j)$. The [varying-index discussion](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories/issues/1742) suggests collapsing the nerve of $[1]$ to a point. With only identity components marked, the nonidentity arrow becomes marked after collapse. Use this as a control for any proposed reflection step.

Trace the actual parameter and domain witness of a moving test through a pair of restrictions. Compare with the fixed test. At each use of an inverse comparison, determine whether it transports the witness, requires a new target test, or only preserves membership. Give either a proof with forward preservation alone or a concrete failing comparison and a local additional hypothesis.

[Marked transfer synthesis](okf/transfer/05-synthesis/synthesis.md) · [#1732](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories/issues/1732) · [#1886](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories/issues/1886)

## 6. Which comparison transports the same theorem to another model?

- [ ] Carry one named map from **2** or **3** across a specified model comparison and identify the resulting map on the other side.

Begin with the [gateway comparison V1–V3](okf/cat-universe/04-gateways/model-comparison.md). For a quasicategory $Q$, use the given presentation $(RQ)_m=k^!(Q^{\Delta^m})$. Trace the ordered endpoints, degeneracy and power comparison. For finality, compare the two routes from the constant diagram in $Q^K$ into the CSS power. For Yoneda, also identify the slice, the left fibration and its identity section. Indicate precisely where a derived comparison replaces a strict equality.

For an abstract ∞-cosmos, first specify the enriched functor and the limits, cotensors or comma objects it preserves. Which hypotheses identify the map on each represented test? Which further hypothesis allows detection of equivalences on all target competitors? Give a conditional theorem for one named functor or a counterexample to dropping a preservation condition. Avoid assuming every ∞-cosmos presents the same theory.

[Applications §1, external deductions](okf/phase3/08-synthesis/applications.md) · [#31](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories/issues/31) · [#2186](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories/issues/2186)

## How to record a paper result

For each answer give the source passage, model, universe bounds, parameters and marked data. Draw the comparison with its endpoints and name the homotopy or equality used. Say which part already follows from a cited theorem and which premise remains conditional. Include one discriminating example and link the first consumer. A complete reference with the hypotheses matched is enough to retire a question here. Lean verification and source applicability remain separate entries in the Hub.
