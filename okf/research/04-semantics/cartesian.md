---
type: research-note
title: "Cartesian transport and evaluation in context"
---

[Research](../index.md) · [Models and constructions](index.md) · Next → [directed](directed.md)

# Cartesian transport and evaluation in context

Use the models and $D,R,I,P$ of displays and relative. The horizontal interval is $I$, and $P$ is the vertical path shape. The notation $W$ is the core-power construction of sections §3. All simplicial data are small in a chosen Grothendieck universe. Quantification over tests can be taken in a larger ambient universe. The statements here are paper deductions. Source locators and the boundary of the comparison with other approaches are in design-evidence.

## 1. From analytic edges to a display of arrows

Take any CSS fibration $p:E\to B$ between complete Segal spaces such that the first row $r=Rp$ is a cartesian fibration in L 2.4.2.1. In particular we can take $W$ of **any** cartesian fibration of small quasicategories. Indeed an inner fibration over a quasicategory has quasicategory total space. The cartesian lift of an isomorphism class represented by an edge is an equivalence by L 2.4.1.5. Thus the induced functor of homotopy categories lifts isomorphisms (use inverses for the other orientation), giving a categorical fibration by JT 1.13–14. JT 5.11 now applies and $RW$ is the identity. This supplies actual instances without requiring a marked comparison as input.

Mark precisely the $r$-cartesian edges. Let $C\subseteq E^I$ be full on the corresponding vertices, so a simplex belongs just when all its vertices belong. In a square in $RE$ with the two connecting edges equivalences, the other two edges are marked together. Split the square by its diagonal. Equivalences are cartesian by L 2.4.1.5. Composition with a cartesian last edge preserves and reflects cartesianness by 2.4.1.7. For a first edge which is an equivalence we also need cancellation in the other order. Here are details.

In a triangle with edges $u,f,d$ in compositional order, suppose $u$ an equivalence and $d$ cartesian. Take a triangle $v,u,1$ exhibiting a right inverse to $u$. One may obtain such a triangle by the last outer horn test over a point for the equivalence $u$ (L 2.4.1.4), and $v$ is an equivalence. On four vertices use this triangle on 012, the original on 123 and the degenerate triangle $1,f,f$ on 023. The inner horn missing 013 fills, giving $v,d,f$, hence $f$ cartesian. This proves the square assertion.

The marking is invariant along vertical paths. In $Z=E^I$ use the walking isomorphism nerve $J$. Restriction from $Z^{DJ}$ to two vertices is a Reedy fibration by the fixed mono calculation. Start with the constant $J$ at the first vertex of the path and lift the pair consisting of a constant and the given path, using the acyclic initial vertex of $P$. At the end there is a horizontal $J$ in $Z$ connecting those two vertices. Its evaluations at the ends of $I$ are equivalences in $RE$, so the square applies. This proves the invariance required in relative §3.

Moreover $C$ is complete Segal. Its inclusion into $Z$ is a Reedy fibration, by the vertex zigzag argument of relative §3 with a point as domain. The Segal spine tests restrict by pullback since the spine contains every vertex. For completeness use JT 4.2. A $J$-diagram with first vertex in $C$ has both vertices in $C$ by the square assertion, also at each vertical vertex in a family. Thus restriction to the first vertex on the vertical mapping spaces is again a pullback of the trivial fibration for $Z$. This proves completeness. Here $Z$ is complete by cartesianness of the CSS model structure. By JT 4.1 the inclusion is therefore also a CSS fibration.

## 2. Uniform lifting and the two-horn test

The marked target comparison is

$$
t:C\longrightarrow B^I\times_{B} E,\qquad f\longmapsto (p f,f(1)),
$$

where $B^I$ is evaluated at 1. Also take the comparison from triangles in $E$ to a triangle in $B$ with lifted last and long edges, restricting **both** source and target to last edge in $C$. Call it $u$. Both $t$ and $u$ are Reedy trivial fibrations.

First they are CSS fibrations between complete Segal spaces. For $t$ compose the inclusion with the unrestricted power comparison. For $u$ pull the power comparison back on its target along the marking restriction. Each unrestricted comparison is a CSS fibration by the cartesian model axiom for the relevant mono. The unrestricted targets are fibrant by pullback along powers of $p$. The marking restriction is a pullback of $C\to E^I$, so its domain is fibrant too.

On rows, horizontal powers by $DK$ compute simplicial powers by $K$ exactly by $D\dashv R$ and preservation of products by $D$. For $Rt$ use the inclusion of the final vertex into the interval marked on every edge. For $Ru$ use the last outer two-horn with final edge marked on both sides, all other nondegenerate edges unmarked. Each inclusion is marked anodyne by L 3.1.1.1(2). A lifting problem against an arbitrary simplicial mono for either row map transposes to the pushout product of that mono, with only degeneracies marked, and the indicated marked inclusion, against $r$ with cartesian edges marked over the fully marked base. Indeed the marked edges in the product other than degeneracies are exactly copies of the designated edge at parameter vertices. This is why the full subobject in §1 suffices. L 3.1.2.3 gives marked anodyneness and 3.1.1.6 gives the lift. Hence both rows are trivial fibrations. JT 4.11 reflects equivalences between fibrant objects by $R$, so both original maps are CSS trivial fibrations. These have right lifting against all monos, as claimed.

Consequently there exists a section of $t$ on the entire parameter object of base arrows and targets, with arbitrary further parameters and prescribed compatible boundaries allowed in lifting problems. Its possible values contract in context by displays §3. This is existence with contractible choices. It gives no equality of independently chosen sections. The comparison $u$ gives the relative contractibility of the remaining edge and triangle with last and long edges prescribed. For the inner two-horn, and the vertex into the free bi-invertible arrow of S A.24, the unrestricted relative comparisons are trivial by JT 4.1, 4.11 and the Joyal trivial cofibrations used in S A.21, A.25. Pull back to diagrams constant in the base to obtain the corresponding internal fiber tests, including Rezk locality (restriction to a vertex has the constant diagram section). Reversal gives precisely the directions for B 4.2.3, 5.1.1 and 5.2.1–2 in this interpretation.

**Detection.** For an edge $f:x\to y$ let the test be triviality of the same outer comparison with final edge fixed to $f$, allowing all compatible long edges and base triangles. This test is equivalent to being marked. The forward construction for a marked edge is pullback of $u$. For the converse take a cartesian $c:z\to y$ over the same base arrow. In the row, using the base triangle with duplicated source, factor $c$ through $f$ by $g:z\to x$, and $f$ through $c$ by $h:x\to z$, each over identity. These are triangles with the specified diagonals. Compose $h,g$ in the fiber by inner lifting to get $k:x\to x$. Use vertices $x,z,x,y$ with faces 012 this composite, 123 the factorization of $c$ and 013 that of $f$. Fill the inner horn missing 023 over the twice duplicated source in the base. Thus $k,f,f$ is a triangle over the duplicate. It and the degenerate triangle belong to the same fixed filler object, which is contractible by hypothesis. A vertical path there identifies $k$ and $1_x$ in the row homotopy category relative to endpoints by sections §4 (lift a triangle boundary starting at the degenerate triangle). Interchanging $f,c$ uses the proved test for $c$ and gives $hg=1_z$ in that category. So $h$ is an equivalence, and $f$ cartesian by the triangle with $h,c$.

For an arbitrary bisimplicial parameter $Z$ and map $Z\to E^I$, the corresponding pulled test over the horn data with this last edge is trivial exactly when the map factors through $C$. Sufficiency is pullback. Necessity follows by testing every vertex of $Z$ as just proved. This includes substitutions and arbitrary precomposition. For simplicial $K$, the row description is also cartesianness of the edge of $(RE)^K$ over $(RB)^K$ by L 3.1.2.1. No identification of abstract cartesian 2-cells in all cosmoi is used.

## 3. Change of base and maps preserving lifts

For a map $B'\to B$ between complete Segal spaces, the pullback $E'$ satisfies §1 by L 2.4.2.3 and preservation of limits by $R$. Its marks are precisely the inverse images. One direction is L 2.4.1.3. Conversely for a cartesian $f'$ take a lift of its projected base edge and target in $RE$ and pair it with the given base edge in $RB'$, obtaining $c'$ cartesian. Factor $f'$ through $c'$ over identity by the last outer horn property. The first edge in this triangle is cartesian by cancellation, hence an equivalence by 2.4.1.5. Its projection is an equivalence, so the projected triangle shows the image of $f'$ cartesian. It follows directly that the new comparison $t$ is a pullback of the old one on base-arrow and target data, and likewise for $u$ on marked horn data. The base simplex fixes the entire extra coordinate. Thus a section chosen upstairs on the original data reindexes to the lift at the image arrow and target, with literal iterated substitution in tables. Along an arbitrary map of contexts the pullback formulas with inherited marks and triviality still hold. We use reflection as proved above for complete bases.

Now take CSS fibrations $E,F\to B$ satisfying §1 and a CSS fibration $B\to T$ with $T$ complete. Use relative §§2–3 with $X=E$, $Y=E\times_B F$, marks of $X$ as above and marks of $Y$ detected in $F$. The test for $S_f$ describes cartesian functors on each vertex fiber over $T$ by reflection. The test for $S_m$ also requires preservation for every moving parameter edge paired with a cartesian edge of $E$. A section over $T$ of the latter is exactly a map over $B$ preserving all cartesian edges. In both cases and for any CSS boundary $A\subseteq E$ over $T$ with prescribed map to $F$ over $B$, the restriction is a trivial Kan fibration to the specified simplicial mapping object over $RT$. Here the boundary condition means $A\to T$ is a CSS fibration. In particular for terminal $T$ and empty boundary the first target is the full subquasicategory of the slice functor object on cartesian maps. The unrestricted slice object is a quasicategory by powering $RF\to RB$ by $RE$ and taking a fiber. Full subsets are closed under inner filling.

The comparison is natural for changes of $T$, including arbitrary context substitutions with inherited marks. More generally for a change of $B$ over $T$ between such diagrams, there are restriction maps by pairing with the new base coordinate, for pulled boundaries where defined. Reflection and preservation of marks prove both restrictions still pass the tests. Evaluation proves commutation with row comparison. No assertion that the mapping objects themselves are unchanged by restriction of $B$ is intended.

## 4. Yoneda with non-groupoidal fibers and varying endpoint

Take $p$ as in §1. Over $T=B$ let $X=B^I$ project by target $d$, write $s$ for source and $e$ for the identity section. Mark **all** edges of $X$. Form $S_f$ for maps from $X$ to $E$ over $s$, using $Y=s^*E$ marked by projection to $E$. Thus a $Z$-point over $B$ is a map $Z\times_B X\to E$ over source whose restriction at each vertex of $Z$ sends every edge of the corresponding overobject to a cartesian edge. Denote the analogous simplicial object by $S_{0,f}$. There are trivial fibrations

$$
S_f\longrightarrow E,\qquad RS_f\longrightarrow S_{0,f},\qquad S_{0,f}\longrightarrow RE
$$

given by identity evaluation, restriction and identity evaluation. The first is vertical Reedy trivial, the others Kan trivial. The last two compose to the row of the first. The statement persists on reindexing the endpoint by any parameter. In particular the maps retain noninvertible transformations.

**Proof.** The middle map follows from relative since $d$ is a CSS fibration by the power axiom and the pullback of $p$ is one. Prove the first by lifting against a mono $L\to K$ over $B$. Let $N=K\times_B X$ and $M=(L\times_B X)\cup eK$ there. We have a map $w:M\to E$ over source by gluing the given section and the given center. The horizontal homotopy on $N$ induced by

$$
h(a,t)(i)=a(\mathrm{max}(i,t))
$$

preserves $M$ and goes from identity to the center, with endpoint $d$ fixed. Its source gives a base arrow at every generalized element of $N$. Its final value has the prescribed lift via the center. On $M$ lift the arrow by $w h$. This factors through $C$ since at every vertex on the first piece the homotopy is an edge of a fixed overobject, and on the center it is constant. Use $t$ of §2 (the marked comparison) to extend these lifted arrows over all $N$ with the given base arrows and final values. Their initial values give the required extension of $w$.

To check the marking condition, take an edge of $N$ over a constant vertex of $K$. The square of extended arrows on it has cartesian sides in the homotopy direction and constant final side. Its diagonal is cartesian by composition, hence its initial side is cartesian by cancellation with the last homotopy edge. This proves that the solution takes values in $S_f$. It would not permit an arbitrary edge of $K$ in place of a constant one since the final side could then be noncartesian. The row of the first map is trivial by adjunction since $D$ preserves monos. The middle map admits a section by triviality, making the last map a retract of the row evaluation in the arrow category. This proves all assertions.

At a vertex $b$ the row domain is the full subquasicategory of functors over $RB$ from the arrow fiber at $b$ to $RE$ preserving cartesian edges. Indeed the arrow fiber projects by source as a right fibration by the dual of sections §§2–3 applied to $B$ (the inner comparison is trivial). Every edge of a right fibration is cartesian by the last horn test. This is the cartesian Yoneda evaluation in the specified quasicategory presentation with the actual identity point. It is stronger than a bijection of classes. For reindexing the underlying base category by $B'\to B$, a new arrow at $b'$ maps to an old one at its image. Precompose and pair with the source in $B'$. This sends preserving sections to preserving sections by §3 and commutes with identity evaluation. The proof also dualizes. Nothing here asserts equality of arbitrarily chosen inverse functors.

### Audit of the lifting arguments

Put $H=D\Lambda^2_2$, $J_2=D\Delta^2$ and locally $P=B^{J_2}\times_{B^H}E^H$ using horn restriction. Write $P^c=P\times_{E^I} C$ by restriction to 12, and $Q^c=E^{J_2}\times_{E^I} C$ using the same edge. The squares

$$
\begin{matrix}
Q^c &\to&E^{J_2} &\qquad & P^c &\to&C\\
\downarrow u &&\downarrow &&\downarrow &&\downarrow\\
P^c&\to&P &&P&\to&E^I
\end{matrix}
$$

are pullbacks. The right square is definitional. In the left, a lifted triangle and a compatible marked horn give exactly the triangle with its 12 restriction in $C$, since that edge belongs to the horn. This transfers **fibrancy** of unrestricted restriction. The separate marked lifting proof of §2 gives triviality of $u$. The target comparison $t$ restricts only its source, so the same pullback argument does not apply to it. Its triviality uses the dimension one marked lifting proof. In both proofs the parameter mono has minimal marking. The source restriction tests only the marked edge at vertices.

For clarity, let $D_t=B^I\times_B E$, $D_u=P^c$, $F_t=C$, $F_u=Q^c$, and use primes for the base change of §3. For $v=t,u$ the square

$$
\begin{matrix}
F'_v &\to&F_v\\
\downarrow v' &&\downarrow v\\
D'_v &\to&D_v
\end{matrix}
$$

is cartesian. On each test object the new lower datum already contains the whole base interval or triangle in $B'$. Pair it with the old lifted interval or triangle. Its prescribed restrictions agree in both projections, the marks agree by inverse image, and these projections determine the unique new lift. The same reasoning with $P^c$ replaced in the lower left by $P^c\times_C Z$ and $Q^c$ in the upper left by $Q^c\times_C Z$ gives the square for fixing a marked last edge $Z\to C$ against $u$. Thus triviality survives these changes. Finally the evaluation proof uses an extension into $t$ along $M\subseteq N$ and **then** verifies the new edges by cancellation. It uses neither a triviality rule for all marked products nor a pullback description of evaluation. The restriction step there uses the square of relative §3. The retract uses any section $s$ of $c_f$, with arrow maps $(s,1)$ and $(c_f,1)$ whose composite on the simplicial evaluation is the identity.

## 5. A nonconstant calculation

Let the base be the ordinal $0<1$. Take a poset over it with fiber at 0 the chain $a<b<c$, fiber at 1 the chain $x<y$, and cross relations $z\leq w$ precisely for $z\leq t(w)$ in the first chain, where $t(x)=a$ and $t(y)=c$. There are no relations going back. Monotonicity of $t$ proves transitivity. Use nerves and then $W$, which gives vertically discrete objects here. In a nerve the comparison of cones at an edge $v\to w$ is the nerve of the map on lower sets from elements below $v$ to elements below $w$ whose images are below the image of $v$, in this poset case. Indeed a simplex on either side is a chain with the indicated terminal inequalities. A cross edge is therefore cartesian precisely for $v=t(w)$, by surjectivity at vertices and then equality of the two lower sets. Within a fiber only identities pass. This map is an inner fibration by unique nerve composition over the given base simplex, and these lifts supply every target.

At endpoint 1 the overobject is the chain from the crossing base arrow to the identity of 1. A preserving section picks $w$ and must take the first object to $t(w)$. A transformation over the base from the solution at $x$ to that at $y$ consists of $a\leq c$ and $x\leq y$, with interchange automatic in a poset. It belongs to the full subcategory and is not invertible. Requiring preservation over the transformation parameter as well would exclude it, since its component $x\to y$ lies over identity. At endpoint 0 the analogous evaluation is the first chain. Underlying transport back along the base arrow sends $x\leq y$ to $a\leq c$, as computed by the chosen lift and its square. Thus changing the marking test would change the evaluation theorem even in this finite instance.
