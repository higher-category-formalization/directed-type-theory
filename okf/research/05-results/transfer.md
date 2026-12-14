---
type: research-note
title: "Detecting equivalences by transformation tests"
---

[Research](../index.md) · [Soundness and analytic export](index.md) · Next → [export](export.md)

# Detecting equivalences by transformation tests

This application uses the earlier analytic assembly theorem as a proved input. It gives a rule for transferring a whole family of universal arrows, and applies it to the original eligibility condition. The proof is external to the dependent language. Its conclusion includes a witness of an internal equivalence in that language.

## 1. A test on sections

Let $H,H'$ be CSS fibrations over a complete Segal $T$, and $a:H\to H'$ over $T$. For a quasicategory $X\to RT$ use strict simplicial maps over $RT$ from $X$ into $RH$ or $RH'$ and their simplicial mapping objects. Suppose postcomposition by $Ra$ gives a bijection on isomorphism classes of objects of these mapping quasicategories for every such small $X$. It suffices to use $RH'$ for surjectivity and $RH$ for injectivity. Then $a$ admits a witness of $\mathrm{isEquiv}$ over $T$.

Indeed lift the identity class at $RH'$ to a map $b$ in the other direction. Now $(Ra)b(Ra)$ and $Ra$ are isomorphic over $RT$, so $b(Ra)$ and the identity are isomorphic there by injectivity. Apply relative §4, keeping the actual map $a$ as the chosen lift on its side. This gives vertical inverse homotopies over $T$. The map is therefore a weak homotopy equivalence in each column and language §3 applies. The test quasicategories above must be allowed at the size of the two total spaces.

## 2. Lifting a universal arrow with its endpoints

Let $L,D,M$ be small complete Segal spaces with $r:L\to D$ and $i:M\to D$. Suppose on rows we have a map $k:RM\to RL$ and an arrow $e:(Rr)k\to Ri$ in the power by $RM$. Suppose for each small quasicategory $X$, $P:X\to RM$ and $G:X\to RL$ that restriction and composition with $eP$ give an equivalence

$$
\mathrm{Map}(G,kP)\longrightarrow\mathrm{Map}((Rr)G,(Ri)P)
$$

in the respective functor quasicategories. Here and below mapping spaces are arrow fibers. We get a map $K:M\to L$ and a horizontal transformation $\epsilon:rK\to i$ with **exact** rows $k,e$. In the dependent context $G:L,F:M$ the comparison

$$
\mathrm{hom}_L(G,KF)\longrightarrow\mathrm{hom}_D(rG,iF),\qquad a\longmapsto\epsilon_F\circ r(a)
$$

has an $\mathrm{isEquiv}$ witness, for any single composition operation with its triangles.

To lift $k$, apply relative §2 over the terminal parameter to the domain $M$ and the constant family with value $L$. To lift $e$, the row of the power $D^M$ maps trivially to $(RD)^{RM}$ by that same result. Use the two endpoints already fixed as $rK$ and $i$ and lift against the boundary of the interval. Adjunction gives the claimed transformation. The comparison is a map of CSS fibrations over $L\times M$ by endpoint restriction (the objects, not necessarily the comparison, are fibrations over that base). Composition with triangles exists by trivial inner restriction.

On a row test $X\to RL\times RM$, the two objects of sections are exactly the stated arrow fibers by exponential adjunction. In particular they are Kan complexes, as in the mapping space conventions of the analytic model. The induced map uses restriction and a family of triangles with prescribed short sides. This computes composition on the entire space. More explicitly the inner horn comparison of the target power is a trivial fibration by the cartesian Joyal structure. Two lifts of the family of short sides agree up to homotopy relative to those sides by lifting on the mapping space times the interval with both ends given. Their diagonals therefore give homotopic maps into the Kan fiber. The hypothesis gives a bijection on components and §1 applies. The resulting term is stable under every ordinary context substitution, even when the new context is not complete.

## 3. Recovering the eligible-diagram case

Take small complete Segal $A,B,C$ and $u:A\to B$. Use $D=C^A$, $L=C^B$, $r$ precomposition. Put $D_0=(RC)^{RA}$ and $L_0=(RC)^{RB}$, with $r_0$ the ordinary restriction. The maps $d:RD\to D_0$ and $l:RL\to L_0$ are trivial Kan fibrations by relative §2, and $d(Rr)=r_0l$ on rows. Let $M_0\subseteq D_0$ be full on all diagrams $F$ for which, at each vertex $b$ of $RB$, the restriction to the comma of $b$ under $Ru$ admits a limit. No diagram of choices is assumed. Form $M\subseteq D$ full on vertices mapping into $M_0$. This is complete Segal by the full restriction argument of cartesian §1. Indeed the property is invariant under equivalence by transport of limits, and hence under vertical paths by the walking isomorphism lift there. Thus $RM$ is the inverse image of $M_0$, with $m:RM\to M_0$ trivial. This formation uses a proved external predicate on vertices. Its inclusion $i$ is a display, with introduction by the vertex test and elimination by inclusion, just as for the full restriction in language §5.

Use the reviewed assembly statement and §§1–4 on the small quasicategories $RA,RB,RC$ with the stated universe enlargements for the analytic construction. Write $k_0,e_0$ for its output. Lift $k_0m$ through $l$ to $k$ by monomorphism lifting from the empty set. Lift $e_0m$ through $d$ with endpoints $(Rr)k,Ri$ prescribed using $RM$ times the boundary of the interval. For a test $X,P,G$ of §2 project its two mapping spaces along $l,d$. The vertical maps in the resulting square are trivial fibrations. In fact a trivial fibration raised to $X$ still lifts against all monos, and the relative endpoint comparison of that power lifts against all monos by the pushout product of monos. Pull back to the specified endpoints. The square commutes up to homotopy by the triangle argument of §2. Below it uses exactly the analytic comparison for $X,mP,lG$, an equivalence by assembly (2). Thus the top comparison is an equivalence. Section 2 now applies.

For precision about the cone, evaluate the lifted transformation at $F$ and paste the arrow of the comma at $b$ by the diagram $KF$ and then by $\epsilon_F$ on its projection. The comma built by horizontal arrow pullback has exactly the simplicial arrow comma on rows. Restricting evaluation to rows commutes with each map and with the projections, and sends a composition triangle to a triangle. Thus the row cone is assembly (1) up to the comparison of composition choices with the two short sides fixed. It is limiting by that theorem. The same calculation for any $v:Z\to B$ between small complete Segal spaces gives the pointwise row test for the pasted cell by assembly §5, applied to $Rv$. This conclusion concerns the actual pasted transformation. It does not infer stability under arbitrary squares.

This transfers the analytic construction and its comparison into complete Segal contexts, including $W$ of every indicated small analytic input. The code universe was not used as a category of spaces. A proof carrying out the density and representability steps internally would require a directed classifier with its evaluation and descent properties. Neither flat parameters of a source theory nor conversion for independently selected limits follow from this transfer.
