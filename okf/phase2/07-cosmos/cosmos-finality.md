---
type: research-note
title: "3a III. Finality, restriction and reflection"
---

[Phase II](../index.md) · [General infinity-cosmos export and transfer (3a)](index.md) · Next → [cosmos-applications](cosmos-applications.md)

# 3a III. Finality, restriction and reflection

## 1. From module exactness to colimits

Use I, with the same tags. The following enhancement applies in every cosmos at the declared size. In testing a proposed composite of modules, bijections on components for all outputs and surrounding strings already give equivalences of the cell spaces in E 8.3.5. Indeed fix the outside objects $D,H$, strings and output $N$. For any working-small simplicial set $Z$, take the cotensor $N^Z$ and restrict its two endpoints along the constant functors $D\to D^Z,H\to H^Z$. This is still a module by cosmologicality of cotensor and restriction of modules. It is exactly the slice cotensor over $D\times H$ by the enriched pullback. Thus if a test is $a:P\to Q$ between Kan complexes, the new test is $a^Z$. Bijectivity on components at $Z=Q$ and injectivity at $Z=P$ give inverse homotopies for $a$. The converse is immediate, using restriction of the output to reduce arbitrary vertical sides to fixed sides. This proves the enhancement for all composites that exist, hence also for exact squares in II.3. It uses the full output quantifier. It gives no such argument for a fixed right extension with fixed output $G_*$. It also works for restriction of sections against all discrete cartesian fibrations, which are modules out of $1$.

For $u:A\to B$ finality in the sense of E 9.4.11 says that the pair of the terminal module $1\to A$ and $u_*$ has composite the terminal module $1\to B$ by the projection $q:E=B\downarrow u\to B$. Thus substitution of $q$ into any string induces equivalences of cell spaces. Without surrounding inputs, testing a discrete cartesian fibration $D\to B$ and then using generalized Yoneda gives

$$
K_B(B,D)\longrightarrow K_B(E,D)\longrightarrow K_B(A,D).
$$

The second arrow evaluates at $j$, so the composite is restriction. In particular the bare section test is necessary.

For $G:B\to C$ and $h:X\to C$, use the terminal module $X\to 1$ before the pair, with output the module of arrows $Gb\to hx$. The resulting comparison, after evaluation at identities, is

$$
\mathrm{Nat}_{X\times B}(G\pi_B,h\pi_X)\longrightarrow\mathrm{Nat}_{X\times A}(Gu\pi_A,h\pi_X).
$$

Indeed after substitution one has maps from $X\times E$ into this module. Over $X$ evaluate by I.2 for $1_X\times u$ in the slice at $X$, using the discrete cartesian fibration there given by the output over $X\times B$ (E 7.4.3). The relative incoming comma is $X\times E$. This identifies the displayed restriction with the cell test. These cocone tests need neither classification nor all the colimits of $C$.

By the dual of II.1 a colimit with apex $z:1\to C$ is tested by the comparison from $\mathrm{Nat}_X(z!,h)$ to the left side, for every $X,h$. We use the enriched version, or take components throughout for the usual pointwise notion. Therefore a given colimit restricts to one. Conversely given a colimit of $Gu$, lift its cocone at the given apex by the comparison at $X=1$. Its pullback to every $X$ restricts to the given pulled cocone, so the representing property follows by cancellation. If both exist, the map

$$
\mathrm{colim}_A Gu\longrightarrow\mathrm{colim}_B G
$$

is the transpose of the restricted cocone and is invertible. Even without finality, for this diagram with both colimits, invertibility of this map is equivalent to the displayed cocone tests by the same computation and Yoneda (already take $X=1$ for detection). The reverse variance uses initiality, incoming commas and limits.

## 2. Exactly what the converse needs

For a fixed outside string on each side of a slot from $1$ to $B$ and fixed output module, form the functor of a span $Y\to B$ that reads the cell space with $Y$ inserted. Then finality is exactly that each of these functors takes $q$ to an equivalence. A useful reduction is available if these functors on $B$ and $E$ are represented, compatibly with $q$, by maps into discrete cartesian fibrations over $B$. In fact only values and this naturality are used. In that case the bare section tests suffice by the first display. One can derive this condition by peeling off each outside input at the far left or far right. For a module with legs $l,r$ on the left, pull the output back along $l$ times the identity, then take the dependent product along $r$ times the identity. The analogous right operation interchanges legs and factors. If these products exist with module outputs as in II.2, enriched adjunction identifies the cell functor before and after peeling. Induction gives the desired discrete cartesian fibration. In quasicategories E 12.3.2, 12.3.6 and its proof give these products on slice isofibrations in both orientations, using cartesianness of $r$ and cocartesianness of $l$. The intermediate probes are spans with isofibrational outside maps, or are replaced as in II.2. Thus the reduction is instantiated. Biequivalence transfers finality and all section tests, by II.3 and equivalence of slice homs with lifting of modules. This includes the cosmoi of E 1.3.10.

For a second, independent reduction suppose $q$ has a reflection $E\to W$ over $B$ into discrete cartesian fibrations, meaning it induces equivalences on mapping spaces into every such fibration. Then the bare test is equivalent to invertibility of $W\to B$. Indeed it is precisely precomposition with this augmentation on maps into all such fibrations, so test at $W$ and $B$. For any selected family the exact requirement is detection of terminality of $W$ by these tests. If the allowed $u$ include all discrete cartesian fibrations of the chosen size then **every** such object occurs as $W$. For $u:D\to B$ discrete cartesian, $K_B(E,N)\simeq K_B(D,N)$ by identity insertion for every discrete cartesian $N$. Inverting this equivalence for $N=D$ at identity supplies the reflection map, with its universal property by naturality. This proves necessity of uniform detection. Restricted cocone tests at $X=1$ use just the incoming modules with entries $Gb\to c$. If the indicated colimits exist they have exactly the force given by their joint detection, by section 1. For variable $X$ use the corresponding outside cell functors. Any section test realized already by an incoming module is recovered. No general family of all groupoids is part of the axioms.

For a comma criterion one further needs to compute this reflection and detect its terminality. For example suppose a family of parameter tests sees the pullbacks of $W$ as the groupoid reflections of the corresponding outgoing commas, compatibly with augmentation, and jointly detects terminality of these weights. Then contractibility of those reflections is equivalent to the bare section condition. This can be limited to the given weights. A further reflector on groupoids preserving the terminal object detects the same answer precisely if it reflects terminality there. Indeed mapping to its local objects tests the reflected object by adjunction and Yoneda. With arbitrary groupoids occurring, e.g. by $D\to 1$, reflection of terminality is necessary uniformly. A point-set test after zero truncation misses a nontrivial connected groupoid, for instance the one-object group of order two. This is a loss about arrows even for ordinary nerves.

## 3. Derivation in the space case

Here is the explicit computation for $U$-small quasicategories in the $V$ cosmos. We use the space instance of S6 Comparison 1–5 and Applications 3, including right fibration classification and the normalized slice identification. In this paragraph vertex detection for space-valued diagrams is valid. The full mapping spaces, including ones into larger values, can be calculated after enlargement. By E F.4.9 discrete cartesian fibrations here are right fibrations. For small $u$ put

$$
W=\mathrm{colim}_{a\in A}y_B(ua),\qquad W(b)\simeq |b\downarrow u|.
$$

Indeed evaluation preserves this presheaf colimit. The left fibration of $a\mapsto\mathrm{Map}_B(b,ua)$ is the outgoing comma, whose total realizes to that colimit by testing maps into constant groupoids. For any presheaf $N$, maps from $W$ to $N$ are the limit over $A^{\mathrm{op}}$ of $N(ua)$ by evaluation at identities. This is exactly sections of the restricted right fibration, and the augmentation to the terminal presheaf acts by restriction, since its legs are the terminal maps. It gives the reflection of section 2 by the $j$ formula. Equivalences of presheaves are evaluated at vertices, giving the stated groupoid criterion. The same computation at the larger size shows sufficiency of small tests for arbitrary working-size right fibrations. For a map with arbitrary small simplicial source and quasicategory target use the raw outgoing slice criterion of HTT 4.1.3.1 as in S6. The general cosmos theorem only concerns objects and functors.

For the reverse implication from colimits it suffices to include the category of $U$-small spaces as a target in $V$ and the diagrams $\mathrm{Map}_B(b,-)$. Their comparisons compute $|b\downarrow u|\to |b\downarrow 1_B|$ by the same left total formula. The target contracts by identity insertion at $b$. These are the pointwise colimits of section 1 as well. For an ordinary colimit, testing at $X$ compares transformations into $h$ with transformations on $X\times B$. Currying to the functor quasicategory out of $B$ identifies this with applying the constant-diagram functor to $h$ and precomposing with the colimit cone. The equivalence follows from mapping out of a constant object into a varying diagram being the limit of the individual mapping spaces. Indeed a transformation is a section of the pulled outgoing representable left fibration, computed by that limit. Thus all the criteria agree. The sections, reflection and comma calculation in an internal topos instead use the generalized tests of S6, with the same maps. Identifying the full internal cosmos and its modules is a separate bridge obligation.

## 4. Transfer

Every right adjoint $u$ is final in any cosmos and remains so under every cosmological functor. Indeed if $l$ is left adjoint, $u_*$ is equivalent to $l^*$ by I.3. The preceding terminal module is the left representation of $A\to 1$. These left representations compose strongly to the left representation of $B\to 1$ by E 8.4.9. The cell into this terminal module is forced over its endpoints, so this gives exactly the projection of section 1. The same argument applies to the image adjunction. Dually left adjoints are initial.

In general the exactness to carry is precisely the terminal square of section 1. Cosmological functors carry its defining cell, by preservation of the comma projection. They carry its universality under biequivalence or when the target outside tests reduce as in section 2 and the image passes its bare tests. For a useful independent condition in this latter case suppose the source reflection exists and its reflection map is preserved as such, with no need for preservation of a classifier. Terminality then transfers since equivalences do. Equivalently in the comma computation it suffices to carry the groupoidification comparisons on a detecting family covering the target tests, e.g. the generic one with its reindexings in S6. Reflection back uses conservativity on the augmentations. Once finality holds in both places the cocone restriction squares on image data commute by enriched composition. To identify the two actual colimit arrows one also needs the colimit cells preserved, tested by dual II. The image comparison and the new comparison then have the same restriction path up to the unique comparison in the contractible fiber of the colimit property. This last assertion is for enriched colimits. IV gives a failure of unconditional transfer.
