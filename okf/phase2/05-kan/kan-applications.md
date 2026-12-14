---
type: research-note
title: "Varying products, obstructions and the archived comparison"
---

[Phase II](../index.md) · [Relative Kan extensions and base change (A5)](index.md) · Next → [kan-evidence](kan-evidence.md)

# Varying products, obstructions and the archived comparison

## 1. A noninvertible square over a varying base

Use Indexed §§1–2 for $I=[1]$. All three Phase I concrete tags are absent. Take finite sets $E_0=\{a,b,c\}$ and $E_1=E_0\cup\{d\}$, discrete $A_i=E_i$, $B_i$ the poset of subsets of $E_i$ under inclusion, and $u_i(e)=E_i-\{e\}$. Transition includes labels and adjoins $d$ to subsets. These functors commute. Use $C_0=\mathcal S_U$ and $C_1=[\Delta^1,\mathcal S_U]$ with transition the constant arrow. Thus both the indices and the receiving family change nontrivially. The latter is locally small in the indexed sense. Indeed maps on each representable and its restrictions are small spaces and give a small presheaf there.

Choose arbitrary small spaces $X_a,X_b,X_c$ at stage zero. Send old labels to their identity arrows and the new label to an arbitrary arrow $Y\to Z$ at stage one, for instance the fold from two points to one. Write $G_i(e)$ for these entries. The vertical comma at $X\subseteq E_i$ is the discrete set of labels outside $X$. Thus

$$
R_i(X)=\prod_{e\notin X}G_i(e).
$$

Inclusions act by projections. The projection at the complement of $e$ gives the counit. Products of arrows are pointwise by the product universal property on squares, so constant arrow preserves these products. The old missing labels are exactly those missing after transition. Both conditions of Indexed §2 follow. At stage one on the empty subset the answer is the product of the three identity arrows with $Y\to Z$, which need not be invertible.

Here is a square with actual restrictions on the available factorizations. Let $F_i=E_i\times\{0,1\}$, $\pi:F_i\to E_i$ projection. Take $B'_i$ the subsets of $F_i$, $w_i$ direct image. In $A'_i$ put pairs $(e,L)$ with $L\subseteq F_i$ missing both copies of $e$ and satisfying

$$
(h,0)\in L\quad\Rightarrow\quad(h,1)\in L .
$$

Use inclusion for fixed $e$ and no arrows between different labels. Put $u'(e,L)=L$, $v(e,L)=e$. Transitions adjoin both copies of $d$ to subsets, preserving the label in $A'$. The comparisons $\pi L\subseteq E_i-\{e\}$ are natural, often strict, and commute with transition. This is neither a pullback nor the full comma square. For example a singleton of the form $(h,0)$ with $h\ne e$ supplies a comma object omitted from $A'_i$.

At $X'\subseteq F_i$ the functor $k$ maps the posets of admissible $L$ containing $X'$ to their labels outside $\pi X'$. Each such poset has terminal object the full complement of both copies of its label. Thus all incoming comma realizations are points. The same calculation after every transition proves internal initiality. Indeed the generalized incoming test can be checked on representables, and at each further representable the comma and its realization evaluate objectwise. By Squares §2 the mate is invertible uniformly. Concretely the primed product repeats one leg on all admissible supersets for that label. Its cone space from any apex is the product of the original factors' mapping spaces since each label poset has contractible realization and the entry there is constant. Restriction is the diagonal family of those maps. In particular the mate at the empty subset preserves the whole possibly noninvertible arrow computed above. This example derives exactness and compatibility without assuming either in the input.

## 2. Boundaries of the assertion

For $B=[1]$, $u$ the inclusion of $1$ and $w$ that of $0$, the derived pullback is empty since there is no equivalence between those objects. Take $C=[1]$, $G=0$. Both old indices are points. The new index is empty. The mate at the unique test is $0\to 1$, which fails the map test from $1$. On $G=1$ the same square passes. This separates diagram exactness from uniform exactness.

Even a universal property on all diagrams of competitors need not force pointwiseness without eligibility. Use instead $u$ the inclusion of $0$ in $[1]$ and target the discrete category with two objects. Restriction is an equivalence since the only arrows are identities. Its inverse is right adjoint, also under powers, yet the comma at $1$ is empty and the target has no terminal object. Thus a bare representability assertion cannot replace the comparison of cones.

For a positive pullback case in spaces take $A'=B'\times_B A$. At $(a,\alpha:wx\to ua)$ the incoming comma asks for $t:x\to y$, $a'$ over $wy$, $h:a'\to a$ and $uh\circ wt\simeq\alpha$. We prove two sufficient conditions by contracting this category.

If $u$ is **cartesian**, replace each such factorization by $(t,(uh)^*a,h_{\mathrm{cart}})$ where the base arrow is the given $uh$. There is a map from the original factorization to this one over $1_y$. Moreover the chosen pullback along $\alpha$ at $x$ maps to the replacement over $t$ by the cartesian property. These give a contraction. More explicitly project to factorizations $(t,\rho:wy\to ua,\rho\circ wt\simeq\alpha)$. The section by cartesian lifts is right adjoint since a map to such a lift is determined by the projected map and its triangle, with contractible remaining choices. This follows also in powers by straightening, where cartesian lifts evaluate pointwise. The projected category has initial object $(1_x,\alpha)$ by the undercategory unit law. Its realization, and hence that of the original, is contractible.

If $w$ is **cocartesian**, project instead to $(a',h:a'\to a,\tau:wx\to ua',uh\circ\tau\simeq\alpha)$ forgetting the lift of $\tau$. The section using cocartesian lifting from $x$ is left adjoint by the dual mapping test. The projected category has terminal object $(a,1,\alpha)$. This again gives contractibility. In both cases the square comes with the pullback identification, not an arbitrary new endomorphism of its composite. Thus these hypotheses imply the sharp uniform criterion. They are not required by that criterion.

## 3. Recovering the specified Phase I cell

Take spaces and a small space of parameters $S$. Categories in its slice are families with invertible transition, by the fiber description of spaces over $S$ applied degreewise. Hence Indexed §2 removes any extra compatibility premise on individual limits. In particular for the closed small comparison take $S=1$. Write $E=B\downarrow u$ using identity on $B$, with projections $q,p$, tautological arrow $\alpha$ and $j:A\to E$ insertion at identities. For a proposed $H$ the space of legs $Hq\to Gp$ restricts equivalently to that of $Hu\to G$. Indeed $pj=1$ and $1_E\to jp$ acts by $\alpha$ on $q$ and identity on $p$. Whisker by that transformation to obtain the homotopy from a leg to the extension of its restriction. The extension sends $e$ to $(ep)\circ H\alpha$ and the unit gives the other homotopy. All operations allow a diagram parameter. This recovers the identity leg and the entire comparison with the paste for supplied legs, not only its components.

The groupoid formula of Kan §2 is mapping out of the restricted covariant representable of Phase I Assembly. At $1_{ua}$ it gives exactly the component of the counit. Kan §3 therefore compares the same cone on competing apices. Squares §4 gives the terminal family with both variables free and the further comma paste. For the comparison with Assembly on the eligible subcategory, take the homotopy preimage of our counit under its universal comparison with our functor as competitor. This gives an equivalence with a path on counits, by applying the two comparisons to the two composites. No comparison of independently chosen classifiers is used. If $u$ is fully faithful on arrows out of $a$, then $W_{ua}$ is the covariant representable at $a$ by action of $u$. Evaluating on $1_a$ identifies the comparison with postcomposition by the counit component at $a$. Thus that component is invertible. The action calculation also gives the preservation mate of Integrated §8 by Squares §3.

For small quasicategories the arrow pullback is the coslice diagonal test with the cone just described. The comparison to the cylinder definition retains Phase I Comparison. Its essential additional step is to compare the relative join with the cylinder by a categorical equivalence relative to the two ends. A path of cells at fixed ends preserves the cone test. For the literal cylinder, factor the comparison as a trivial cofibration followed by a trivial fibration. Lift the given map to the target along the former. Its restriction to the zero fiber and the correspondence itself compare by equivalences to the join data via the latter, so invariance of the full-inclusion test gives the cylinder witness. Conversely the cylinder test on this replacement returns the join test. This use is confined to the scope proved there.

## 4. Retained concrete comparison

Only here retain **external choice** for presentations and generic lifts, **vertex detection** for the split fibrations and **strict pullbacks** for endpoint and relative row formulas. Do not transfer these tags to the general construction. At small level $i<h$ use the archived complete Segal presentations. The joint left product in Comma §§1–3 has at fixed $b,c$ the sections of the arrow family on $J_b$. The action there is composition by $(ep)\circ H\alpha$, checked on the whole comma by the identity restriction of §3. Thus the cone test and the counit normalization agree. To pass to rows use Export §§1–3. Both fixed-end objects for the test apex are complete left objects over a point, so their columns compare to degree zero. Row equivalence detects that comparison. The power comparison restricts trivially on the required endpoint fibers by the endpoint lifting test, giving also the converse by lifting the cone with prescribed ends. Therefore the eligible row is precisely the full pullback along the diagram comparison, including the empty index case.

For any allowed row parameter, lift the competitor and the eligible input along the two trivial power comparisons. Compare the two hom fibers by the same fixed-end argument. Evaluation carries the chosen triangle to a composition triangle up to the relative comparison, so the induced bottom map is composition with the projected counit. This gives the same universal map. Taking the preimage as in §3 on the full eligible row gives the comparison there even before choosing an inverse on objects. A square with a specified presentation likewise restricts to the same mate because its counit equation transports to the defining one and the space of transposes with that identification is contractible. The extra enlargements and external quantifiers of Integrated §9 remain in force. No new strict stability or translation of arbitrary syntax follows.
