---
type: research-note
title: "Where a root exists"
---

[Tiny intervals](../index.md) · [Site adjunctions, cube varieties and set-valued classifiers (A–K)](index.md) · Next → [probes](probes.md)

# Where a root exists

## Conventions and assumptions

The tags **external choice** none, **vertex detection** none, **strict pullbacks** none, **universe hierarchy / resizing** nested Grothendieck universes with no resizing apply to every statement below. Work in ordinary set mathematics. Fix a level containing the categories, functors and probe, and compute with set-valued presheaves of that level or any higher level. Categories of all such objects and their collections of codes are handled above that level. Use closure under small indexed families, subsets and quotients. All statements are about ordinary presheaves, with no sheaf condition, fibrancy or homotopy localization. Write $P C$ for presheaves on a small category $C$, $y$ for Yoneda and $\mathrm{Hom}$ for external maps in the indicated category.

## A. The criterion with its universal maps

Let $u:D\to C$ be any functor, $I\in P C$, and let $F:P C\to P D$ send $X$ to $u^*(X^I)$. Put $K_d=y(u d)\times I$. The following conditions are equivalent.

1. $F$ has a right adjoint.
2. $F$ preserves all small colimits.
3. For every $d$, $K_d$ is a retract of some $y c$.

When they hold the right adjoint, at any admitted level, is

$$
(R B)(c)=\mathrm{Hom}_{P D}(F(y c),B).
$$

**Proof.** For any presheaf $K$, the diagram of $y c$ indexed by pairs $(c,x\in K(c))$ and arrows $a:c\to c'$ with $K(a)x'=x$ has colimit $K$. At $b$, a representative $(c,x,f:b\to c)$ maps to $K(f)x$ and is identified with $(b,K(f)x,\mathrm{id})$. This gives surjectivity and injectivity compatibly with restriction. If $\mathrm{Hom}(K,-)$ preserves this colimit, the identity comes from a map $K\to y c$ at some stage, splitting the stage map. Conversely, evaluation preserves all small colimits, since they are pointwise. For a retract $K$ of $y c$, the colimit comparison for $\mathrm{Hom}(K,-)$ is a retract in the arrow category of that for evaluation at $c$, by precomposition. A retract of an isomorphism is invertible by composing the section on its codomain, the larger inverse and the retraction on its domain. This proves exactly the small-projective criterion, including the empty colimit.

Yoneda and currying give $(F X)(d)=\mathrm{Hom}(K_d,X)$ up to canonical isomorphism, with restriction along $a:d'\to d$ by precomposition with $y(u a)\times I$. Thus 2 and 3 agree. A left adjoint preserves colimits by the hom universal property, proving 1 implies 2.

In the displayed construction restrict along $h:c'\to c$ by precomposing with $F(y h)$, and act on $B$ by postcomposition. Associativity gives both functor laws and their compatibility. For $f:F X\to B$ send $x:y c\to X$ to $f\circ F x$. These components commute with restriction. Conversely $g:X\to R B$ supplies the compatible maps $g_c(x):F(y c)\to B$. Condition 2 makes $F X$ their source colimit, so they determine a unique map $F X\to B$. Both composites are identities by evaluation on the colimit cocone. Replacing $x$ by $k x$ for a map $k$ into $X$, or postcomposing every leg with a map out of $B$, proves both naturalities. The unit sends $x$ to $F x$. The counit is induced by all the maps represented by elements of $R B$. Thus the triangles also follow by the two inverse computations. No family of chosen splittings is used. Natural transformations are subsets of products indexed by small objects with small naturality conditions, so the formula stays at the input level. This proves A.

The full subcategory on good objects $c$ with $y c\times I$ small-projective is the largest test site through which every successful $u$ factors. This says nothing about density of those tests. For empty $D$ the right adjoint is constant terminal. If $C$ has a terminal object and $u$ hits it, $I$ itself must be a retract of a representable. The same follows from any one tested object with a point $1\to y(u d)$, by taking a retract. With finite products this condition suffices for every $u$, since multiplying the splitting by $y c$ gives a splitting through a representable. For $I=y t$, actual representability of $K_d$ is equivalent to existence of $u d\times t$ in $C$ by the product universal property. Given these products, their functoriality makes $F$ restriction along $d\mapsto u d\times t$. An adjoint alone only forces these products in the idempotent completion, where objects are retracts of representables. Indeed any ambient product lying in that full subcategory is a product there, and conversely testing a product there against each $y b$ identifies it with the ambient product.

## B. What the crisp assertion quantifies over

Take $u$ the identity first. For closed presheaves $A,B$, global sections of $B^{A^I}$ are precisely $\mathrm{Hom}(A^I,B)$. Hence A supplies the two mutually inverse crisp operations, natural under closed maps, together with the chosen object $R B$. Conversely a counit $(R B)^I\to B$ inducing bijections by applying the power to maps $A\to R B$ and composing, for every $A,B$, gives A. Naturality in $A$ is automatic and action on a map $B\to B'$ is represented by postcomposition, uniquely and functorially. It suffices to have this on all small objects of one level for the criterion at that level. If only a class of fibrant objects is allowed, this necessity argument no longer tests the required colimits.

For an explicit set-indexed crisp context $S$, objects over the constant presheaf on $S$ are exactly $S$-indexed families, by taking fibers and disjoint unions. Restriction preserves the index. Apply A separately at each index. Transposition and the equations commute with every reindexing of sets by evaluation at that index. With $C$ terminal-object equipped, constant presheaf followed in the opposite direction by global sections recovers the set, since global sections evaluate at that terminal object. Thus one can also apply constant presheaf to the global hom bijection, as in a flat modality. This interprets the set-valued representability content of crisp transposition, without asserting rules for arbitrary modal contexts or higher identifications. For general $u$ the exact judgment is an external map $u^*(A^I)\to B$ at $D$ transposed to $A\to R B$ at $C$, also with set indices. Restricting the output of the power changes its codomain. Merely requiring both maps to be global does not make this restriction.

In particular the global-sections functor applied to $X^I$ alone asks for a different adjoint, that of $\mathrm{Hom}(I,-):P C\to\mathrm{Set}$. It exists exactly for a small-projective $I$ by the proof of A with one test. It transposes set maps out of the set of paths, without transposing arbitrary presheaf maps out of the path object.

An ordinary internal hom isomorphism $B^{A^I}\cong (R B)^A$ natural in both variables forces $I\cong 1$. Substitution of $1$ for $A$ gives $R\cong\mathrm{Id}$ naturally. Global sections then give $(-)^I\cong\mathrm{Id}$ by ordinary Yoneda, so their left adjoints $(-)\times I$ and the identity agree. Evaluate at $1$. Conversely $I=1$ works. This argument concerns a natural isomorphism of hom objects without any lock.

## C. Two dependent constructions

**C1. Families over the image context.** For $\Gamma\in P C$ and a map $B\to F\Gamma$ in $P D$, the induced functor from the slice at $\Gamma$ to the slice at $F\Gamma$ has right adjoint given by pulling $R B\to R F\Gamma$ back along the unit at $\Gamma$. Indeed a map $F X\to B$ over $F\Gamma$ transposes to a map $X\to R B$ whose composite to $R F\Gamma$ is the unit after $X\to\Gamma$, exactly the required condition. Here and below assume A holds.

There is a split family presentation with literal reindexing. A family over $Z$ assigns sets to pairs $(d,z)$ with restriction along arrows preserving elements. Write $\mathrm{Sec}$ for compatible selections of elements. Define

$$
(L_\Gamma B)(c,x)=\mathrm{Sec}((F x)^*B),\qquad x:y c\to\Gamma .
$$

The section runs over $F(y c)$ and restriction along $h$ uses $F(y h)$. These sets are exactly the fibers of the preceding pullback, since a map to the total space over $F x$ is a section. Use the explicit hom presentation of $F$ in A and define family substitution by evaluation. For $\sigma:\Gamma'\to\Gamma$ the formulas for $(L_\Gamma B)[\sigma]$ and $L_{\Gamma'}(B[F\sigma])$ use the identical index $F(\sigma x')=(F\sigma)(F x')$ on every element and have identical restrictions. For a section $b$ the transpose at $x$ is $b[F x]$. Conversely evaluate a section of $L_\Gamma B$ as a compatible cocone as in A, now over $F\Gamma$. The two operations are inverse and commute with substitution by the same formula and uniqueness. This strict equality uses only the displayed implementation of families. It imposes no strictness on arbitrary chosen pullbacks.

**C2. Transpension and powers in a slice.** Fix a base $\Gamma$, write $p:\Gamma\times I\to\Gamma$, and take either $J=\Gamma\times I$ or $J=\Gamma$. In the first case put $H_\Gamma=u^*\Pi_p$ acting on the slice at $J$, and in the second put $H_\Gamma=u^*\Pi_p p^*$ there. Both land over $u^*\Gamma$. In the second case this is the restricted slice power. Each has a right adjoint exactly if $K_d$ is small-projective for all $d$ with $\Gamma(u d)$ inhabited.

Indeed a slice at $J$ is presheaves on its category of elements by the fiber description above. Evaluation at $(d,\gamma)$ of $H_\Gamma X$ is maps over $J$ from $K_d$, structured by $(\gamma\pi_1,\pi_2)$ in the first case and $\gamma\pi_1$ in the second. This follows by the defining property of dependent product, or directly by giving a section over the pullback of $p$ to $y(u d)$. A representable in this slice is $y c$ with a map $j:y c\to J$. A retract in the slice forgets to a retract, and a splitting of $K_d$ through $y c$ lifts by equipping $y c$ with the composite of the retraction and the structure map. Apply the evaluation and colimit proof of A. Explicitly the right adjoint $T_\Gamma$ evaluated at $(c,j)$ is maps over $u^*\Gamma$ from $H_\Gamma(y c,j)$ to the argument, with the same precomposition and cocone proof. For the first case at $u=\mathrm{Id}$ this gives dependent transpension. The right adjoint to the slice power then equals $\Pi_p T_\Gamma$ up to canonical isomorphism, with $T_\Gamma$ here denoting transpension.

**C3. Exact base-change test for C2.** Assume A. For $\sigma:\Gamma'\to\Gamma$ let $s$ be $\sigma\times I$ or $\sigma$ on the corresponding $J$. Both right adjoints of C2 have invertible canonical comparison

$$
s^* T_\Gamma B\longrightarrow T_{\Gamma'}(u^*\sigma)^*B
$$

for all $B$ exactly when the following holds. For every $d,\gamma:y(u d)\to\Gamma$, every $a:K_d\to\Gamma'$ with $\sigma a=\gamma\pi_1$ factors uniquely as $a=b\pi_1$ with $\sigma b=\gamma$.

To prove this, test the comparison against every $X$ over $J'$. By the slice adjunctions the map on hom sets is precomposition by

$$
\Sigma_{u^*\sigma} H_{\Gamma'} X\longrightarrow H_\Gamma\Sigma_s X ,
$$

where $\Sigma$ means composition of structure maps. At $(d,\gamma)$ the left side consists of a lift $b$ of $\gamma$ and a map $K_d\to X$ over the structure prescribed by $b$. The right side is a map $K_d\to X$ over the structure prescribed by $\gamma$. The comparison forgets $b$. The stated condition recovers it uniquely from the $\Gamma'$ component, proving sufficiency. Taking $X$ terminal over $J'$ gives exactly the factorization test. Yoneda in $B$ and $X$ proves necessity. The ordinary comparison for $H$ itself against pullback is invertible without this condition, directly by the fiber formula. For nonterminal $I$ with $u$ hitting a terminal object, take $\Gamma'=I$, $\Gamma=1$ and $a=\mathrm{id}_I$ at that test. It cannot factor, since this would split $I$ as a retract of $1$. Thus existence at every base does not give unrestricted base change for the extra right adjoint. C1 uses a different change of context.

For positive examples, with an endpoint $0:1\to I$ every monomorphism $\sigma$ passes the test. Restriction of $a$ at zero gives $b$, and monicity forces $b\pi_1=a$. Every projection from $\Gamma$ times a constant set also passes, since maps from $K_d$ to a constant set are constant by the splitting and Yoneda, and $y(u d)$ is representable. The test is closed under composition by factoring first through the intermediate base and then through the upper one. It is stable under pullbacks since a lift into a pullback is the pair of a lift into the original domain and the prescribed map into the new base, and factorization respects this pair. Thus C3 gives a substitution class with exact scope. The comparisons compose coherently since the maps on the left adjoints simply forget the intermediate lifts.
