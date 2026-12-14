---
type: research-note
title: "Two calculations over a directed base"
---

[Phase II](../index.md) · [Relative Kan extensions and base change (A5)](index.md) · Next → [kan-applications](kan-applications.md)

# Two calculations over a directed base

## 1. Indexed diagrams

Use small $\infty$-categories $S$, $I=S^{\mathrm{op}}$. Work first in the presheaf topos on $S$. The universe conventions and all three absent tags of Kan apply. An internal category is an $I$-diagram of categories, since the Segal and completeness limits are computed objectwise. Use the cartesian fibration convention over $S$. A map is coherent, preserving cartesian transport. For $e:i\to j$ in $I$ denote the transition by $A_e$ etc. Objects of $[A,C]$ at $i$ are coherent maps on $i\downarrow I$ between the pulled diagrams. Indeed maps out of the representable at $i$ times $A$ assign a map on each copy indexed by $i\to j$, coherently on further arrows. Equivalently the slice over the representable consists of families over these arrows, by taking fibers of the presheaf maps to the representable and inversely summing the fibers. Use the same calculation with each ordinal parameter to obtain the diagram category. In particular an object at $i$ need not be an arbitrary functor $A_i\to C_i$.

For $b\in B_i$ the **vertical** comma in that context is the entire diagram

$$
J_f=(B_f b\downarrow u_j),\qquad f:i\to j .
$$

The values are ordinary commas inside the fibers. The arrows are transition functors $J_f\to J_{ef}$ induced by $A_e,B_e$ and naturality of $u$. Testing the internal cone problem only at $1_i$ would discard the rest of this diagram.

Here is an exact calculation, including the compatibility needed to use separate ordinary limits. Let $K=i\downarrow I$, $D_f=G_jp_f$ on $J_f$. Write $\mathrm{Tw}^+(K)$ for the twisted arrows with morphisms extending an arrow on both ends, so $f\to g$ maps to $f'\to g'$ by $f'\to f$, $g\to g'$ and the comparison. Denote the target vertex in $I$ of $f$ by $t(f)$. For $z\in C_i$ the space of indexed legs with this apex is

$$
L_i(z)=\lim_{(f\to g)\in\mathrm{Tw}^+(K)}\mathrm{Map}_{[J_f,C_{t(g)}]}(\Delta C_g z,D_g J_{fg}).
$$

Here $C_g$ as a functor means transport from $i$ and $J_{fg}$ is the transition. Structure maps restrict in the first argument of the index and transport in the second.

For proof, the category of coherent maps between diagrams $X,Y$ on $K$ is the limit of $[X_f,Y_g]$ on these twisted arrows. Test by an arbitrary category $P$. Mapping into this limit gives the end of the spaces of functors $P\times X_f\to Y_g$, exactly the mapping space between $P\times X$ and $Y$ by the natural transformation end formula (Gepner–Haugseng–Nikolaus 5.1, with their twisted arrows opposed). Testing with ordinal $P$ also identifies this with the previous internal description. Mapping spaces between fixed points in a limit of categories are limits of the corresponding mapping spaces by the endpoint pullback. This proves the formula. The apex category of coherent objects is $\lim_K C_{t(f)}\simeq C_i$ by initiality of $1_i$. Consequently $L_i$ uses exactly the indicated apex.

**Exact test.** For each $i,b$, a cone with apex $z$ and legs $l\in L_i(z)$ must induce for every $h:i\to j$ and $c\in C_j$

$$
\mathrm{Map}_{C_j}(c,C_h z)\longrightarrow L_j(c)
$$

an equivalence, using the restricted legs and $B_h b$ in the definition on the right. This condition is necessary and sufficient for Kan §1. Indeed the representables and their arrows test equivalence of presheaves in the slice, so this is precisely the internal comparison. For existence it suffices to solve at these representable stages. The subobject of representability in Kan §3 is then full on every stage, so descent supplies all other contexts.

If the answer is to recover the separate fiberwise cones everywhere, additionally require that each identity component of these restrictions be an ordinary limiting cone. There is a useful exact version **before** a coherent cone is given. In the preceding twisted diagram replace each space by the category of cones on $D_gJ_{fg}$ with arbitrary apex in $C_{t(g)}$. Use the same transport and restriction. Its limit is the category of indexed cones. Indeed the apex diagram has limit $C_i$ by the end formula with $X=1$, and the category of arrows from diagonal to diagram is the corresponding pullback of arrow categories, which commutes with limits. Take the core of that limit and require ordinary limiting components on all identity indices. This is a pullback of spaces along the projections to the identity indices, with the full subspaces of ordinary limit cones. It tests assembly, including all higher compatibility. In that pullback require the displayed comparisons. Nonemptiness for each $i,b$ is equivalent to a pointwise indexed solution which also computes all the ordinary fiber answers, by the exact test and Kan §3. An equivalence of objects on overlaps omitting the legs is insufficient. Even the existence of a compatible system does not by this argument imply the comparison on the ends.

## 2. When the ordinary limits assemble automatically

Suppose the separate ordinary limits exist. For every transition $e:i\to j$ and $b\in B_i$ require both of the following.

* $C_e$ carries the cone for $b$ to a limiting cone on $C_eG_ip_b$ on the **old** index.
* The cone for $B_e b$ restricted along $b\downarrow u_i\to B_e b\downarrow u_j$ is limiting on that same diagram.

The second requirement is exactly Squares §1 for the transition square with target $C_j$ and input $G_j$. Initiality is a uniform sufficient and, for the unrestricted groupoid tests of Squares §2, necessary condition for that part. If the first condition holds, the second is necessary for recovery of all fiberwise cones, by compatibility of legs. Conversely given the second, the first is necessary for that recovery. Without either assumption use §1.

To prove sufficiency, on the twisted diagram of cone categories in §1 take the full spaces of limiting cones at **all** indices. Each is contractible. Indeed at $f\to g$ restrict the limit at $g$, which is limiting by the second test. Transitions preserve this property. Restriction further into the source gives another restriction of the same limit. For transport further out of $g$, first identify the cone with the image of the limit at $f$ by the first test and uniqueness. Its transport is again such an image for the composite. This verifies the restriction of the diagram on all arrows, hence on all simplices by fullness. Its limit is contractible. This constructs the compatible legs and apex. At each later stage apply the end formula. At every mixed index the map from maps of apices to legs is an equivalence by construction. Taking the limit gives the required comparison since the apex diagram computes maps in the category of coherent objects. This proves the exact test with all changes of parameters. Both hypotheses survive arbitrary reindexing of $I$ along functors. The resulting cone systems therefore remain solutions there. For a general indexed solution arbitrary change of indexing category must be checked by §1 on the new cones. It is different from restriction to an object of the presheaf topos.

In a groupoidal base all transitions are equivalences. Both conditions then hold, giving precisely assembly from ordinary fiberwise existence. For directed bases take $I=[1]$, $B=1$, $A_0$ empty, $A_1=1$, $C$ constant the chain $0<1$, $G_1=0$. Ordinary limits are $1,0$ and cannot be a coherent apex because transition in $C$ is identity. In fact the indexed answer is constant $0$. At the first stage the nonempty index at the later stage requires a map to $0$ and nothing else, and the second stage gives the same test. This also shows failure upon arbitrary reindexing to the first stage. Independently, let $A$ be constantly empty and take the same two fibers of $C$ with transition constant $0$. The second condition is automatic but no coherent pair of ordinary terminal objects exists. An indexed terminal object would have to be terminal at the second stage and lie in the image of that transition, which is impossible.

Compatibility of the chosen ordinary cones can itself hold while the end test fails. Keep $A_0$ empty and $A_1=B_0=B_1=1$. Take $C_0=1$, $C_1$ finite sets, transition selecting a two-element set $D$, and $G_1=D$. The unique apex at stage zero and the identity cone of $D$ at stage one are compatible, since the old index is empty. Yet at stage zero the space of maps of apices from the unique object to itself is a point and the space of legs is the discrete set of all four maps $D\to D$. In the end formula only the identity index of stage one contributes a nonterminal space, with all mixed restrictions landing in points. Thus no indexed limit exists. This is why the exact test retains comparison on mixed data.

## 3. Arbitrary functors over a category

Now let $p:A\to S$, $q:B\to S$ be arbitrary small categories over $S$ and $u:A\to B$ over $S$. Let $C\to S$ be cartesian with locally small fibers and small or large as in Kan. Use all functors over $S$ and transformations over the identity, retaining the specified base comparisons. Unlike §1 these diagrams need not preserve cartesian edges. For $G:A\to C$ over $S$ and $b$ over $s$ the appropriate index and diagram are

$$
J_b=b\downarrow u,\qquad D_b(a,\alpha)=(q\alpha)^*Ga\in C_s .
$$

This comma is in the **total** categories. Restricting $\alpha$ to project to an identity is generally wrong. An arrow in the index acts by the arrow of $G$ factored through cartesian transport and the triangle of base arrows. A cone is a system of legs over $q\alpha$ with fixed apex over $s$, equivalently vertical legs on $D_b$. A relative pointwise cone here means a limit of $D_b$ preserved by pullback along every $\beta:t\to s$. This stronger requirement is the variable-apex mapping test over base arrows. Indeed a map over $\beta$ into the apex factors through its cartesian pullback, and legs over $(q\alpha)\beta$ factor in the same way. The resulting comparison for all apices in $C_t$ is exactly the limit test there. The factorizations are coherent by the cartesian universal property, or by the following explicit construction.

**Theorem.** If each $D_b$ admits such a limit then there is a coherent relative pointwise $R$ with counit $Ru\to G$ over $S$, universal for transformations over $S$, also on the full category of eligible $G$. The cone of any proposed cell is tested by these same transported diagrams. The necessary and sufficient square criterion of Squares §1 uses $D_{wx}$ and its restrictions, tested also after all $\beta^*$ for pointwiseness. If both pointwise extensions exist, invertibility of the mate is detected already at identities.

**Proof.** Replace $A$ by the free cartesian fibration $A^+$ on $p$, with fiber $s\downarrow p$ and transition precomposition, and similarly for $B$. By Gepner–Haugseng–Nikolaus 4.5 the identity insertion induces an equivalence from cartesian maps $A^+\to C$ to all maps $A\to C$ over $S$. It gives the entire diagram categories. Indeed apply the mapping-space equivalence to $P\times A$ for each ordinal $P$. Its free completion is $P\times A^+$ and the cartesian edges have equivalence in $P$ and cartesian second component, as follows from the product mapping test. Thus the condition is precisely cartesian preservation for each parameter. This proves the claim on complete nerves. The inverse sends $(a,\gamma:s\to pa)$ to $\gamma^*Ga$, forced by the cartesian arrow to the identity insertion. Use cartesian straightening to read these as the coherent diagrams of §1. This also constructs the indicated action on $D_b$.

At $(b,\beta:t\to qb)$ the vertical comma of $u^+$ projects equivalently to $b\downarrow u$. The forgotten data at $\alpha$ are an arrow $\gamma:t\to pa$ and a triangle identifying it with $(q\alpha)\beta$. The space of completions is contractible on all diagram tests by composition in the power of $S$ with fixed initial object $t$ in the source of the triangle. In detail a diagram in the undercategory is a diagram with a natural arrow from constant $t$. Giving the remaining arrow from that constant and the triangle is exactly factoring the two-edge spine through the simplex, with long edge free. This proves equivalence by testing all powers. Under this projection the diagram is $\beta^*D_b$ and transitions of comma indices are equivalences. The two tests of §2 now reduce to the stated preservation for all $\beta$ and their composites. Hence the indexed theorem constructs the answer and restriction to identities gives the required universal property, including the partial functor by applying the natural equivalence of diagram categories to the full eligible domain. Conversely the vertical calculation on the free diagrams recovers exactly the transported tests for a proposed cell.

For a square over $S$ with vertical cell, free completion produces the square of §1. At $(x,\beta)$ the restriction functor is $k_x$ on the total commas by the triangle calculation. Transposition restricts to the same counit equation. This proves the square assertions, since equivalence of transformations over $S$ is detected by the components, by the arrow pullback and pointwise evaluation. Uniform exactness over all such targets is again equivalent to initiality of $k_x$. Sufficiency follows by S6 applied also to the transported diagrams. Necessity follows using the constant fibration of groupoids with all maps $A\to\Omega$, so Squares §2 applies in spaces.

For a change $S'\to S$, pulling a cartesian edge back gives the same transport at the new base arrow. The old cone restricts along the comparison of total commas of the pulled indices with the old ones. At each new object test that restriction on $D_b$ transported along every new base arrow into its base. This is necessary and sufficient by the theorem. In particular initiality of those comma comparisons suffices. Under arbitrary changes of additional topos parameters in Kan §4 the whole problem instead reindexes. Opposition gives the over-base left theorem with cocartesian target over $S$ by first working over $S^{\mathrm{op}}$.

For a small illustration take $B=S=[1]$, $q=1$, $A$ the final endpoint, $C$ any cartesian family and $G$ an object there. At the first endpoint the required value is its cartesian pullback, as the total index is a point and all transports preserve this limit. The strictly vertical index there is empty. Even for the constant two-element chain with $G=0$, using the vertical index would return $1$, and there is no leg $1\to 0$. Changing base to the first endpoint alone really does give the empty problem. This explains both the role of the base and the restriction on substitution.
