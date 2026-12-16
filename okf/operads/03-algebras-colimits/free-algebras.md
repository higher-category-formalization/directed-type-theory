---
type: research-note
title: "Free algebras, split realizations and presentability"
---

[Infinity-operads & HA](../index.md) · [Algebras, sifted/active colimits, free adjunctions and monadicity (A1–A9, AL1–AL4)](index.md)

# Free algebras, split realizations and presentability

Use A1's map $b:A\to P$, OP2 fibration $t:D\to P$, algebra category $\mathcal A$, and unary collection category $\mathcal C$. Regard $A$ as the total operad. An algebra includes coherence on every sequence of operations. We first construct universal maps, then isolate the much smaller realization requirement for monadicity.

**Tags for A6 through A9, including applications and proofs.** **External choice** allows classical spaces, external presentations and replacements as in A1. No internal choices of free objects or of splittings are assumed. **Vertex detection** uses A1 through A4, G1 and V1 through V4 on chains and relatively local reconstructions, with Stage 3 S1 in A9. **Strict pullbacks** are absent. Keep the entire cone, its legs and comparison paths. Use the fibration presentations of K2. **Universe hierarchy / resizing** fixes bottom-small sites, $B$, nested strongly inaccessible cuts $\theta_i$, small standard $i$ for $A,P$, any additional indexing operads and shapes, and a common bound $l\ge i$ for all totals, including operation spaces. All the diagram categories here are bounded at $l$ by small powers and limits, also with the functor and endofunctor parameters at $l$ using closure at that cut. Codes at $l+1$, contexts at least there with collection room, classifier codes at $l+2$. Raise the bound if necessary for collections of modules and auxiliary categories. No resizing. Presentable fibers relative to $i$ are given with larger presentations, ordinarily at $i+1$. **Inert/active** uses OP1 through OP4 and EN1 through EN3, distinguishing active slice arrows from squares and universal edges from inert ones. **Presentability** is only invoked in A9. Small regular accessibility ranks there are below $\theta_i$.

## A6. The free construction with unary data retained

Take $j:A^u\to A$ as in A1. Given $V\in\mathcal C$, denote the corresponding algebra on $A^u$ by $V^u$. At each color $y$ take the category

$$
I_y=A^u\times_A(A_{\mathrm{act}})_{/y}.
$$

Here the second factor is the slice in the wide active subcategory. It is the fiber of $W_A(A^u)$ at $y$. An object is a list $x$ and an operation $\alpha:x\to y$. A triangle over a list arrow necessarily has active list arrow, since no nonbase input is discarded in the composite. For $A^u$ it therefore lies over a bijection. By extraction the arrows include permutations with component unary arrows, with the paths identifying composites. Dropping noninvertible unary arrows would generally change this index. Lists of length zero contribute all the nullary operations with their space of identifications.

Apply E5 to $j,b,t,V^u$. The precise existence condition for an operadically free pair is that for every color $y$ the diagram of $V^u(x)$ on $I_y$ have an operadic $t$-colimit lifting the base cone $b\alpha$. This tests active cocones after adjoining every fixed tuple, with the continuation and all compatibility data in $P$ retained. No active lifts are required for this form. When $t$ has full transport the test of E6 becomes the existence of the following ordinary colimit **with** preservation of its cone by all further operations in $P$ with arbitrary fixed extra inputs in $D$:

$$
(FV)(y)\simeq\mathrm{colim}_{(x,\alpha)\in I_y}(b\alpha)_! V^u(x).
$$

In this formula $V^u(x)$ is the tuple of $V(x_j)$. The diagram on triangles is the restriction of the strong extension of $V^u$ over $A$ into $b^*D$. In particular it uses the maps of $V$ and composition in the base, as follows from the lifting square of E1. The identity label gives $\eta_y:V(y)\to (FV)(y)$. For a tuple of outputs E5 constructs the independent operadic cones. One cannot compute the tuple by taking an ordinary colimit in the tuple fiber without further hypotheses. For an operation between lists of inputs and one output, substituting the labels into that operation gives the defining cocone for the algebra structure by E6. The identity and substitution comparisons are those of the glued extension.

For any $H\in\mathcal A$ the map is

$$
\mathrm{Map}_{\mathcal A}(FV,H)\longrightarrow\mathrm{Map}_{\mathcal C}(V,UH),\qquad h\longmapsto U(h)\eta_V.
$$

Indeed the category of extension triples of E5 has maps from $(V^u,FV,\eta)$ to $(Hj,H,1)$ described by $h$ and a start map with a path identifying it with $(hj)\eta$. Forgetting that start map with its identification has contractible fibers. Restriction of these maps of triples to their starts is an equivalence by the boundary lifting result in E5, and A1 identifies the latter mapping space with the right side. Thus this is a natural equivalence of spaces. E5 on solution triples gives functoriality on the full admitting subcategory and supplies the unit without a choice of representatives at every object. When all collections pass the test this proves $F\dashv U$. Exactly the same argument for $r:A'\to A$ constructs a left adjoint to restriction when E5 holds for all $A'$-algebras. These tests characterize operadic extensions, with no converse assertion from an abstract adjunction.

One sufficient regime is a regular uncountable $\kappa\le\theta_i$ bounding the indexing operads strictly in size, full transport and $\kappa$-small colimits in all color fibers of $D$ preserved separately by all operations of $P$. Use small presentations for the active slices and pullbacks, including the mapping data. For the size step take the active slice via a right fibration on the given small quasicategory and pull it back directly as in E5. No powering by an arbitrary $\kappa$-small exponent below a merely regular $\kappa$ is needed. The same regime on the pullback $q:E\to A$ over $A$ alone suffices for an adjoint to $U$ by applying E5 with base $A$ and using A1. That route tests continuations in $A$ and does not assert the stronger operadic extension over $P$.

For example, when $A=P=B$ the indexing category is the disjoint sum of the groupoids of finite sets of cardinality $m$ with their permutations. There is exactly one active pointed fold to $1_*$ for each size. The free commutative algebra thus has underlying object

$$
\mathrm{colim}_{m\in\mathbb N_{\mathrm{disc}}}(V^{\otimes m})_{h\Sigma_m}.
$$

The outer index is the discrete set of natural numbers including zero. The subscript on a tensor power denotes the colimit over the permutation groupoid, with the action from the actual transported diagram. The $m=0$ term is the unit. For the associative operad of ordered input fibers over $B$, labels additionally specify a linear order, and order-compatible bijections between two labels of the same size are unique. Its unary category is terminal and each size contributes one tensor power with no coinvariants. Both formulas assume the preceding sufficient regime. These identifications use the usual operator categories, where concatenation of the ordered blocks defines substitution and is associative because it orders first by the outer block and then within that block. Output blocks are independent and singleton projections are universal by deletion, verifying OP1 for the ordered model.

## A7. Colorwise split realizations for partial targets

A simplicial object is split if it extends through the opposite of the augmented ordinal category with an extra least element fixed by the maps, allowing other elements to map to that least element. This is HA 4.7.2.2. Its augmentation is a colimit and remains one under any functor, by HTT 6.1.3.16 with the order reversed in the ordinal convention. A diagram equivalent to a split diagram has the same property with the transported augmentation.

**Theorem.** For an arbitrary fibration $t$ as above, a simplicial object $H$ of $\mathcal A$ split on evaluation at each color in its fiber has a realization created and detected by the colors. It is preserved by every restriction of input operads. A restriction $R=r^*$ along an essentially surjective map on colors is monadic whenever it admits a left adjoint. This includes $U$.

**Proof.** For each color take a split augmentation as a witness. At a tuple the diagram is equivalent by A1 to the product tuple of these diagrams. Finite tuples of split augmented objects are split in the product by taking the extensions componentwise, including the terminal empty tuple. The resulting augmentation is the vertex colimit of A3. For any arrow $u:x\to y$ of $A$ and any $z\in E_y$ the functor

$$
E_x\longrightarrow\mathcal S^{\mathrm{op}},\qquad v\longmapsto [v,z]_u
$$

sends this split colimit to a colimit in the opposite of spaces. Use a larger space bound if necessary. In spaces this says exactly (C). Thus A2 constructs the realization and A3 proves the preservation assertion, with no need for splittings coherent between colors. Any choices used to verify (C) give the same test on all vertex colimits by invariance under equivalence of cocones.

If $R H$ is split, each color diagram in the image of $r$ is split by evaluation. For a color equivalent to such an image the diagram is obtained up to equivalence by transport along the base equivalence. Such transport exists by K2 and is an equivalence of fibers. Naturality of $H$ identifies the diagrams since every algebra carries equivalences to equivalences. This proves the hypothesis for all colors. The same transport argument and A1 show that $R$ is conservative. For $U$ every color is already present. Hence every $R$-split simplicial object has a realization preserved by $R$. HA 4.7.3.5(c) now applies exactly when we have the left adjoint. Conversely monadicity in that sense entails a left adjoint. This deduction extends the setting of HA 4.7.3.11 by using only split tests. It gives no existence claim about arbitrary realizations for partial targets.

For $F\dashv U$ let $T$ be the endomorphism monad of $U$ supplied by HA 4.7.3.1 through 4.7.3.4. Its underlying endofunctor is $UF$, the action at $H$ is $U\epsilon_H$ for counit $\epsilon$, and multiplication uses $U\epsilon F$. In fact transformations $S\to UF$ correspond to $SU\to U$ by composition with this action, with inverse given by inserting $\eta$ and evaluating at $F$. The triangle identities give the two composites. The cited monad construction supplies the associative coherence. The comparison

$$
\mathcal A\longrightarrow\mathrm{LMod}_T(\mathcal C),\qquad H\longmapsto(UH,U\epsilon_H)
$$

is therefore an equivalence over $\mathcal C$. When $F$ is from A6, its substitution on free generators is determined by the counit, since the adjunct of $\epsilon_H$ is the identity of $UH$. This identifies the comparison with the adjunction actually constructed.

**A monadic example with no binary transport.** Use the binary corolla $A=P$ on distinct inputs $x_1,x_2$ and output $y$, and $b$ the identity. Above each input take one color with only the identity unary arrow. Above $y$ take two disjoint copies of a small skeleton of finite sets with all functions within each copy. Over the generator let operations to $(j,S)$ be elements of $S$, for either copy $j$. Permuting the distinct input colors transports this set identically over the permuted generator. Postcomposition by functions acts on elements. There are no further operations beyond these, the unaries and identities. This is an ordinary colored symmetric operad since the only nonidentity substitutions beyond unary composition are that action and permutations, which commute. Its operator nerve over $P$ is a fibration of operads. Indeed its projection respects singleton extractions and isofibration holds by lifting permutations of lists. No lift of the generator can be universal, since any proposed output belongs to one copy, has no maps into the other, and there is an operation into a singleton in that other copy.

The collection category is the disjoint union of the two categories of finite sets, and algebras are the two categories of pointed finite sets with no maps across copies. This follows directly from the action condition on an algebra map and unique reconstruction on lists in these ordinary operator categories. The left adjoint adds a disjoint new point in the same copy. A pointed map out is precisely a function on the old set in that copy, and both mapping sets are empty for different copies. This is also the A6 operadic solution. At each input the cone is an identity. At $y$ the two incoming objects are the identity label with its old set and the generator label with its pair of inputs. They have no arrows between them and their automorphism groups are trivial, taking the permuted generator up to unique isomorphism. The cocone is inclusion of the old set and selection of the new point. For a continuation to a color, the base admits only the identity on $y$ and no additional inputs, since $y$ feeds no generator. The cocone comparison is the bijection between maps out of the enlarged set and pairs of a map on the old set and an element, including the empty comparison across copies. All these spaces are discrete. This verifies the continuation condition of E5. A7 gives monadicity despite the missing lift.

## A8. General colimits via a resolution of the entire diagram

Suppose $U$ has a left adjoint, $\mathcal C$ has $K$-colimits, and $\mathcal A$ has all simplicial realizations. Then $\mathcal A$ has $K$-colimits. We record the construction because general colimits need not be created in $\mathcal C$.

Postcomposition on $K$-diagrams gives an adjunction $F^K\dashv U^K$ using the pointwise unit and counit with their triangle identities. Its right adjoint is conservative. For a $U^K$-split diagram, each evaluated simplicial diagram has a realization preserved by $U$ by A7. These realizations assemble pointwise in the functor categories by A2 on the constant families with identity marks, since all transports are identities and the evaluated colimits exist. Thus the hypotheses of HA 4.7.3.14 hold for this adjunction. For $H:K\to\mathcal A$ take the resulting simplicial resolution $H_\ast$ in the functor category with realization $H$ and each $H_m$ equivalent as a diagram to $F V_m$ for some $V_m:K\to\mathcal C$.

For each $m$ a colimit of $H_m$ exists since $F$ carries the colimit of $V_m$ to one, by applying adjunction to the mapping comparison. Colimits are functorial on the full subcategory of diagrams admitting them. Indeed the category of universal cocones projects equivalently to this subcategory, because above a diagram map the space of compatible apex maps between two such cones is contractible by the source comparison. Hence there is a simplicial object $L_\ast$ of these colimits, even if the maps of the free diagrams were never lifted to maps of generators. For $Z\in\mathcal A$ we obtain

$$
\mathrm{Map}_{\mathcal A}(|L_\ast|,Z)\simeq\lim_{[m]\in\Delta}\mathrm{Map}_{\mathrm{Fun}(K,\mathcal A)}(H_m,\mathrm{const}(Z))\simeq\mathrm{Map}_{\mathrm{Fun}(K,\mathcal A)}(H,\mathrm{const}(Z)).
$$

The first equivalence is induced by the simplicial cocones and realization, the second by the resolution. They are natural in $Z$, so the image of the identity gives the required universal cocone.

In the sufficient regime of A6 for $q:E\to A$, the collection category has all $\kappa$-small colimits by A2 for unary sections, since each unary transport preserves them. Simplicial realizations exist by A4 since the ordinal nerve is countable and sifted. Thus the algebra category has every $\kappa$-small colimit. For non-sifted shapes this argument establishes existence with no assertion about the colimit of the underlying collection. A5 explains why such a distinction is necessary.

## A9. Presentability at the small standard

Use the graph family $q$ with full transport. The following statements use small $A$ and $i$ as the standard for small diagrams.

1. If each color fiber is accessible and each operation functor is accessible on the product, $\mathcal A$ and $\mathcal C$ are accessible. The same applies if color fibers are accessible and have small $\lambda$-filtered colimits preserved separately by the operations at a common sufficiently large small regular $\lambda$ for which the fibers are $\lambda$-accessible.
2. If each color fiber is presentable and each operation preserves all small colimits separately, $\mathcal A$ and $\mathcal C$ are presentable. The forgetful functor is accessible, conservative and monadic. It creates small limits and small sifted colimits. The monad preserves small sifted colimits.
3. In particular if $P=B$ and $D$ is symmetric monoidal with underlying category presentable and binary tensor preserving small colimits separately, the conclusion holds for every small $A$. This is the presentably symmetric monoidal hypothesis used here.

**Proof.** The tuple fibers are finite products of accessible categories, hence accessible by the small limits result used in Stage 3 S1. An arbitrary transport is a product into the output fibers of operation functors after input projections, by OP3. Projections and tupling of accessible functors are accessible by the same limit property. The empty output is terminal and a nullary operation is an accessible functor out of the terminal category because filtered shapes are weakly contractible. In the common rank version A4 gives simultaneous preservation of the required filtered colimits, since every $\lambda$-filtered shape is filtered. Thus S1 applies to the full family marked on the inert edges, and separately to unary sections. This is accessibility at some rank. The criterion for functors into the section category in S1 also gives accessibility of $U$ by its evaluations. This argument agrees with HA 3.2.3.4 and 3.2.3.5.

Under the second hypotheses every operation is accessible by the same diagonal argument on filtered diagrams, since both its domain and codomain admit all small colimits. Take $\kappa=\theta_i$ in A6 and A8 to obtain all small colimits, proving presentability together with accessibility. HTT 5.5.2.4 supplies small limits in the color fibers. A3 and A4 give the assertions about creation, and A7 supplies monadicity. Applying $F$ and then $U$ to a sifted colimit gives the corresponding colimit by adjunction and A4. For the third case, any operation with a specified varying input factors, up to permutations and associativity, as tensoring that input with the tensor of the others. The identity and nullary cases are automatic. This proves all three assertions.

**Relation to the marked presentability interface.** At the small standard fix the larger fiber presentations independently from the shape bound, as in Stage 4a synthesis Sections 1 and 4. The unary family under (2) has cocontinuous transports. For the whole operad, assumptions that require cocontinuity on every base arrow must be checked on **simultaneous** diagrams. A product-preserving formula for tuples and separate preservation do not supply it, by the set example in A5. Thus general presentability above uses A8 and S1. If every transport does preserve all small colimits, Stage 3 synthesis 5.2 applies directly, and with topos fibers and finite-limit preservation on the marks its topos clause applies as well. Any further uniform rank, compactness test or indexed comparison from Stage 4a requires its own size, diagram and preservation hypotheses. None is used here. No new C1 rule or split realization of these mathematical operations is inferred.
