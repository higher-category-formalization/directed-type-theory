---
type: research-note
title: "The relative Day operad and its transport test"
---

[Infinity-operads & HA](../index.md) · [Relative envelopes, operadic left Kan extensions and Day convolution (E1–E10, EN1–EN4)](index.md)

# The relative Day operad and its transport test

**Assumption tags for E8–E10 and all steps, consequences and examples.** **External choice** is classical with small model replacements. All lift comparisons use their full spaces. **Vertex detection** uses G1, V1–V4 and OP1–OP4 on chains or their relatively local reconstructions, plus the quasicategory norm results specified below. **Strict pullbacks** are absent as axioms. Use the indicated fibrations for strict models. **Universe hierarchy / resizing** is as in E5 with $\kappa$ the inaccessible bound at $i$, $P,C$ small there and $D$ allowed at $l\ge i$. A test operad may be handled in a larger common universe. Codes use the successor level of the total bound, contexts at least there with collection room, classifier codes one level further. No resizing. **Inert/active** uses all operadic tests, including the empty operation when present. **Presentability** is unused. The size and colimit criteria enter only in E9–E10.

## E8. Construction and evaluation

Let $C\to P$ be a $P$-monoidal category and $D\to P$ a fibration of operads. Use K2 and V4 to present these by a cocartesian fibration of operads and a categorical fibration of operads. Then $C\times_P D\to C$ is a fibration of operads by K7 and the pullback of a categorical fibration. We construct an operad $N\to P$ with evaluation $N\times_P C\to D$. For every operad $T\to P$ evaluation gives

$$
\mathrm{Alg}_{T/P}(N)\ \simeq\ \mathrm{Alg}_{(T\times_P C)/P}(D).
$$

Here and below the transformations in these categories need not be invertible. For colors $X$ the fiber is $\mathrm{Fun}(C_X,D_X)$. At a tuple one takes the product of these functor categories, which need not contain all functors on the product of the source fibers.

**Construction.** Write $\mathrm{In}(P)$ for the full subcategory of arrows on inert arrows. In simplicial sets, for a simplex $K=\Delta^n\to P$ use

$$
H_K=K\times_{P,\mathrm{ev}_0}\mathrm{In}(P)\times_{\mathrm{ev}_1,P} C.
$$

Take as simplices functors $H_K\to D$ over $P$ via the $C$ projection. At every vertex $v$ require that edges of $H_v$ with inert $C$-projection go to inert edges. Pullback of the functors gives all face and degeneracy maps. This is HA Construction 2.2.6.18 with output over $C$ paired with the projection to $C$. Identity inert lines give evaluation. The size bound follows since for each simplex of $P$ one forms a small simplicial set, then a subset of a product of sets of maps of degrees at level $l$. Sum over the simplices of $P$ and take the countable union of degrees. No power by a proper class of operads is used.

We import HA 2.2.6.19–20 for the cartesian source evaluation, operad fibrancy of $N$, the inert test and the evaluation map. In particular the pullbacks in $H_T$ for categorical $T$ compute derived ones by HTT 3.3.1.7 and its dual, used first on source evaluation and then on $C\to P$. We spell out the evaluation equivalence of HA 2.2.6.22 in this case. Mapping $T$ into the displayed construction over $P$ gives functors $H_T\to D$ over $P$, taking edges with **both** $T$ and $C$ legs inert to inert edges. The vertex condition is included here. This is the marked condition from 2.2.6.20 and the proof on p. 240, using the actual domain $H_{\Delta^1}$ for an edge. The simplicial description follows by gluing over simplices (pullback in simplicial sets preserves these colimits). For transformations use $H_{T\times\Delta^n}=H_T\times\Delta^n$ over a constant parameter in $P$. Only the vertices of the transformation need satisfy the mark restriction. Thus this identifies full categories.

Replace $H_T$ by

$$
H'_T=\mathrm{In}(T)\times_{\mathrm{ev}_1,P} C.
$$

The comparison sends $m:x\to y$ to $(x,bm)$ for $b:T\to P$, keeping the $C$ coordinate. It is an equivalence by the start and projection calculation of E1 restricted to inert lifts, available by K2. Indeed the same proof only uses lifts with prescribed marked base and tests them against arbitrary squares. The equivalence respects and reflects the indicated mark by source and $C$ projection. In a square between inert lines, an inert source leg forces an inert target leg. Its underlying pointed map is inert by cancellation after the first inert line, and universality follows by the same cancellation for lifts over $B$. Thus end projection $p:H'_T\to T\times_P C$ takes marked edges into inert pairs. Identity insertion $e$ preserves marks and $pe=1$. The natural transformation $1\to ep$ has component the square from $m$ to the identity of its end, with constant $C$ leg. It is marked, and lies over an identity of $P$ for the projection through $C$. Hence any of the indicated functors sends it to an equivalence, since inert edges over identities are equivalences. This gives the two inverse comparisons for restriction along $e$ and extension along $p$, with every transformation parameter. Under the comparison to $H_T$ this restriction is evaluation. This proves the formula.

For a color $X$ one can also recover the fiber directly. The category of inert arrows out of $X$ with fixed source has, up to equivalence, the identity and deletion to the empty tuple with one arrow from the former to the latter. In fact the space of inert lifts from $X$ of either pointed arrow with variable end is contractible, and the spaces of triangles are computed by precomposition with the chosen universal lift. The corresponding $H_X$ has the fiber $C_X$ followed by one terminal object up to equivalence, since transport for deletion has contractible end fiber. In the marked functors to $D$ the value after deletion and the arrows there have contractible choices by the same tuple condition for $D$ and inert universality, for diagrams of transformations as well. Restriction to $C_X$ gives the claimed equivalence, as in HA 2.2.6.4 and 2.2.6.8. At higher arity apply the fiber tuple rule. For example on a pair of two-element discrete fibers with two-element discrete outputs, a first output depending on the second input is excluded.

**Consequences.** Evaluation determines the pair up to contractible choice by applying the equivalence with each candidate as $T$, lifting the evaluations, then using full faithfulness on composites. Precomposition in $C$ and postcomposition in $D$ by maps of operads over $P$ therefore induce the indicated contravariant and covariant maps of operads whenever both source inputs are monoidal over $P$. More explicitly curry evaluation after the given maps. Identities, composition and their coherences follow because uncurrying gives the actual composition operations and is fully faithful on all parameters. Strength of these induced maps is a further condition. For $v:Q\to P$ one has

$$
v^*N_P(C,D)\simeq N_Q(v^*C,v^*D).
$$

Indeed $v^*C$ is $Q$-monoidal and for every $T\to Q$, a map into the pullback over $Q$ is a map into $N$ over $P$ by the derived pullback. Mark preservation is equivalent on the two sides by K7. Apply evaluation and identify $T\times_P C$ with $T\times_Q v^*C$. This proves the assertion without assuming the active-slice condition of E4.

Taking $T=P$ gives algebras in $N$ as operad maps $C\to D$ over $P$ with all transformations. At $P=B$ and monoidal $D$ these are the lax symmetric monoidal functors. For an arbitrary operad $A\to P$, $C=W_P(A)$ is admissible. With $D$ monoidal, the full subcategory of these algebras whose evaluated map preserves relative transport is $\mathrm{Alg}_{A/P}(D)$ by E1. Thus even a partial source admits this envelope presentation. The functor fibers here use $W_P(A)_Y$, with all the active labels. We make no exponential assertion for an arbitrary nonmonoidal source in place of $C$.

## E9. Operations and the exact test

For an operation $\alpha:(X_i)\to Y$ in $P$, write $c_\alpha:\prod_i C_{X_i}\to C_Y$ for its transport. For functors $F_i:C_{X_i}\to D_{X_i}$ and $G:C_Y\to D_Y$, an operation in $N$ over $\alpha$ is a natural family of arrows in $D$ from the tuple $(F_i x_i)$ to $G(c_\alpha x)$ over $\alpha$. Precisely this is a mapping space in the functor category with source $\prod_i C_{X_i}$ and target $[1]\times_P D$ along $\alpha$, between the two functors at the two ends. We import HA 2.2.6.11 for this comparison by evaluation. The map evaluates the operation together with the universal $C$-arrow at the input, so it retains the specified operation and all its paths.

Now assume also $D$ monoidal over $P$ and write $d_\alpha$ for its transport. Factor the family through the $D$-lifts with the input product as parameter as in E1. With $U_\alpha=d_\alpha\circ\prod_i F_i$ one gets

$$
\mathrm{Mul}_{N,\alpha}((F_i),G)\simeq\mathrm{Map}_{\mathrm{Fun}(\prod_i C_{X_i},D_Y)}(U_\alpha,Gc_\alpha).
$$

For substitution, first evaluate the inner operations on their universal $C$-arrows, then the outer operation on the universal arrow at their targets. The composite $C$-arrow is universal by K4 (block transport followed by the operation), and evaluation preserves composition. Factoring the resulting arrow in $D$ identifies the comparison with pasting of natural transformations, using the composition identifications of both sets of transports. These identifications preserve the triangles by the parameter calculation of E1. This proves compatibility with substitutions and permutations, including families of base operations.

It follows that $N$ is $P$-monoidal exactly under the following tests for every $\alpha,(F_i)$.

1. There is $L:C_Y\to D_Y$ and $\lambda:U_\alpha\to Lc_\alpha$ universal against all $Gc_\alpha$ by precomposition from $\mathrm{Map}(L,G)$. This means an ordinary left extension universal in the functor category.
2. For every additional tuple of functors $J_j:C_{W_j}\to D_{W_j}$, every $\beta:(Y,(W_j))\to Z$ and $H:C_Z\to D_Z$, substitution induces an equivalence

$$
\mathrm{Map}(d_\beta(L,J),Hc_\beta)\to\mathrm{Map}(d_\beta(U_\alpha,J),Hc_\beta(c_\alpha,1)).
$$

On the left take transformations on $C_Y\times\prod_j C_{W_j}$ and on the right on $\prod_i C_{X_i}\times\prod_j C_{W_j}$. The map restricts and precomposes with $d_\beta(\lambda,1)$. Indeed the identity continuation in OP3 gives the first test and all continuations give exactly the second by the substitution calculation. Conversely they give OP3. In particular the test is independent of a choice of representative. A partial target still has the first operation formula and OP3 applies with that formula directly.

## E10. Pointwise construction and its boundary

For any $y\in C_Y$ put $K_y=(\prod_i C_{X_i})\times_{C_Y}(C_Y)_{/y}$ using $c_\alpha$ and the slice source. Suppose for every input of E9 the following colimit exists

$$
L(y)=\mathrm{colim}_{(x,c_\alpha x\to y)\in K_y} d_\alpha((F_i x_i)_i).
$$

Here the integrand means $d_\alpha$ applied to the entire tuple of values. Require that every subsequent $d_\beta(-,w)$ in E9 with fixed extra values $w$ preserves this particular cone. Then the operation with unit $\lambda$ given by the identity labels is universal with all extra inputs. Hence $N$ is $P$-monoidal and this is its Day convolution transport.

We detail the ordinary Kan fact being used. For a functor $c:S\to V$ and $U:S\to E$, use the same mixed cylinder replacement as E5 in ordinary infinity-categories. At $y\in V$ the incoming slice from $S$ is $S\times_V V_{/y}$ by the collapse and time transformation proof, now on all arrows. At $s\in S$ the slice has the final identity. HTT 4.3.2.13 with the full start and $E\to *$ gives an extending diagram precisely when the indicated colimits exist. Its end $L$ and time map $\lambda$ have the indicated pointwise cones. For any test $G:V\to E$, take the cylinder diagram $(Gc,G,1)$. HTT 4.3.2.12, applied to the boundary of dimension $m+1$ for right mapping $m$-simplices as in E5, gives equivalence of maps from the extending diagram to this test with maps $U\to Gc$. The comma description identifies the former with maps $L\to G$, with comparison given by $\lambda$. The same argument between solutions gives functoriality on the admitting subcategory. This proves the fact even when other diagrams have no extensions.

Apply this fact first to $c_\alpha,U_\alpha$. Next set $R=\prod_j C_{W_j}$ and apply it to $c_\alpha\times 1_R$. The comma at $(y,r)$ is $K_y\times R_{/r}$. At fixed first argument restriction to the identity of $r$ computes a colimit over the second variable, since any cocone is determined there by composition with the terminal arrows, with inverse given by that composition (naturality along the terminal transformation gives the other law). The remaining colimit is exactly the assumed preserved cone with $w=J(r)$. Iterating computes the product colimit by currying cocones. Thus $d_\beta(\lambda,1)$ exhibits the pointwise extension to $d_\beta(L,J)$ along $c_\alpha\times 1_R$. Its mapping property with competitor $Hc_\beta$ is E9(2). This proves the required substitution result without presuming that pointwise existence supplies global lifts. Empty input products are terminal and give the unit formula indexed by arrows from the $C$-unit in the symmetric case.

In particular it suffices that all $D_Y$ have $\kappa$-small colimits and the operation functors preserve them separately, since these comma categories are $\kappa$-small. This recovers HA 2.2.6.16–17 with the chosen universe bounds. At $B$ the binary formula is the colimit of $F(x)\otimes G(x')$ over $x\otimes x'\to y$. The mapping characterization is E9, and the algebra characterization is E8. One can also test preservation of convolution by postcomposition with a strong map $D\to D'$ when both satisfy the pointwise hypotheses. The canonical comparison from the convolution of the images to the image of the convolution is induced by the images of the pointwise cocones, by evaluation and E9. It is invertible precisely when these image cones remain colimiting. By OP4 this tests strength, and in the symmetric case binary and empty tests suffice.

**Failure with pointwise existence.** Let $C$ be the discrete two-element group with additive tensor and unit $0$, and $D$ the two-element chain with maximum tensor and unit $0$. Both are symmetric monoidal. Every pointwise extension exists. The empty operation is represented by the constant zero functor $L$, since the comma is empty off the unit and at the unit the value is zero. Put $J(0)=0$, $J(1)=1$, and take $H=J$. Substitute the empty operation beside $J$ into the binary operation. The right side of E9(2) is the space of transformations $J\to J$, a point. The left would require $J(r)\le J(y+r)$ for every pair. It fails at $y=r=1$. Therefore even though all one-output functor-category representatives exist, the Day operad is not fully cocartesian. The empty comma colimit was not preserved by taking maximum with one.

These arguments use the norm construction for a monoidal source. They do not assume that all operads are monoidal, that evaluation is strong, or that arbitrary pointwise colimits of algebras are algebra colimits.
