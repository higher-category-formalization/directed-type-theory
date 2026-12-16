---
type: research-note
title: "Cocartesian lifts, restriction and mapping categories"
---

[Cat_infty universe](../index.md) · [Cocartesian reflection and lattice criterion (L1–L4, R1–R7, N1–N4)](index.md) · Next → [nonlattice-sites](nonlattice-sites.md)

# Cocartesian lifts, restriction and mapping categories

**Tags for R1–R7 and all component claims. External choice** is classical background and small presentations as in L1, no choice of local lifts. **Vertex detection** is proved below in the stated cases only. **Strict pullbacks** are absent. **Universe hierarchy / resizing** is L1 throughout, no resizing. All categories and spaces are derived. We use the complete Segal space convention for categories. No comparison with a new split model is required.

## R1. The lifting problem

Use $I=L$ or $J$, and $F_n=D_n$ or $J_n$ respectively. Start with an inner map $p:Y\to X$ as in L3. Require vertical completeness. For any $x:K\to X$ the simplicial space of lifts on $K\times F_n$ over the projection followed by $x$ must be complete. It is Segal by L3. Concretely completeness means that the degeneracies from objects to the union of equivalence components of arrows form an equivalence of spaces. An arrow is an equivalence if it admits left and right inverses up to composition paths. Equivalently require that the constant diagrams on the shape made of one arrow and two triangles exhibiting separate left and right inverses with identity composites recover the objects by an equivalence. Indeed an arrow with both inverses induces equivalences on all mapping spaces by composition, so each inverse with its own law is a contractible fiber, and existence of both laws is exactly the equivalence condition. This finite shape is formed by pushouts imposing the named boundary data. Thus completeness is a limit test using vertical parameters. Call the joint condition iso-inner.

Let $O\subset F_2$ consist of edges $01,02$. A generalized edge $e:K\times I\to Y$ is universal if for every $V\to K$ and base triangle on $V\times F_2$ with first edge $pe$ restricted to $V$, restriction on lifts with first edge $e$ is an equivalence

$$
\mathrm{Lift}_e(V\times F_2)\longrightarrow\mathrm{Lift}_e(V\times O).
$$

All identifications, even over degenerate triangles, are part of the fibers. Equivalently pull back the outer triangle gap in powers along $e$ on the first edge and ask for an equivalence over $K$. The stable property defines a subobject $C_p\subseteq Y^I$ by taking the passing components at every stage, testing all substitutions. This description works on arbitrary domains by density and descent of equivalences. Equivalently use the largest locus where the pulled gap is invertible, computed by dependent products of the contractibility predicate on its fibers. Define

$$
B_p=X^I\times_X Y,\qquad \lambda_p:C_p\longrightarrow B_p
$$

by projection and source. Call an iso-inner map **weakly cocartesian** when this map is an equivalence. This adjective refers only to the omission of simpliciality of the ambient family. On the chain side this is our cocartesian condition. On the ambient side the categorical version additionally requires internal simpliciality of the fibers in L2. We distinguish it from the intermediate requirement of local complete Segal fibers over ordinary vertices only.

Here is a proof that $\lambda_p$ is always monic for iso-inner $p$. Fix a parameter, a base edge $u$ and source $a$. For a target $b$ over the end let $M(b)$ be the space of lifts with these endpoints. A vertical arrow $b\to c$ acts on $M$ by postcomposition over the repeated-end triangle on $u$. Associativity and units follow by lifting the three-arrow spine over the repeated-end tetrahedron and using degeneracies. For a universal $e$ ending in $b$, evaluation on $e$ gives

$$
\mathrm{Map}_{\mathrm{vert}}(b,c)\simeq M(c).
$$

Indeed the two-edge inner comparison identifies lifts of that triangle with a last edge and the outer comparison identifies the same lifts with a diagonal. These comparisons work with fixed target by taking fibers. For two such choices $e,e'$ the space of vertical arrows carrying $e$ to $e'$ with a path is contractible. Every such arrow is invertible by the reverse comparison, associativity and uniqueness applied to the two composites. By vertical completeness this is precisely the space of identifications of the pairs of target and lift. To see compatibility with transport along paths, first replace the vertical equivalence by a path via degeneracy, then use path induction and the unit law. Universality is a property. Thus each such fiber is empty or contractible at every parameter. In particular existence on a jointly effective cover of the **whole** start object suffices.

Under any pullback, iso-innerness persists by taking the same prescribed-base fibers. Universal edges remain universal with the new base data. For a weakly cocartesian family this supplies all required lifts, and monicity proves they are exactly the marked edges of the pullback. In formulas the new mark is the pullback of $C_p$ along the projection of edge objects. This also proves coherent stability by the universal property of subobjects. Identities are universal by degeneracy and the inner comparison. Over a constant base edge the universal arrows are precisely the vertical equivalences, since the triangle criterion tests precomposition, with the unit law for arbitrary outgoing base arrows. More explicitly, an inverse in the vertical category gives inverse precomposition by the repeated-start tetrahedron, and conversely the comparison above with the identity lift identifies a universal lift with the identity up to vertical equivalence.

## R2. Relative Segal calculations on chains

For a map of simplicial spaces, orthogonality to the ordinary spine inclusions in every degree implies innerness with all parameters. We give the combinatorics to make the use over arbitrary bases precise. First multiply the spine of $[n]$ by $J$. Triangulate $[n]\times[1]$ by maximal paths $P_k$ changing row at $k$, in order $0$ through $n$. Start with the product of the spine and $J$. The intersection of $P_k$ with this product contains its spine and adds just the triangles at consecutive steps projecting to at most one change in the first index, with their faces. They attach along adjacent pairs of edges. Restriction to the spine from this intersection is invertible on lifts by the degree-two hypothesis. For $k>0$ the intersection with all earlier paths is its face omitting $(k,0)$, since every earlier overlap lies in the overlap with $P_{k-1}$. This face projects isomorphically to $[n]$ and meets the starting product in its spine. Adjoining it again changes no lifts. By cancellation with the full path spine, adjoining $P_k$ changes no lifts. Here all unions are homotopy pushouts of discrete simplicial subobjects. This proves the assertion with one extra interval. Apply it to the powered map repeatedly, then retract $J_m$ from $J^m$ and use density for arbitrary parameters. The converse is L3.

Equivalently the relative spine tests say that the pullback total over every $J_n\to X$ is Segal. One direction follows by pullback and Segalness of $J_n$, the other by testing the tautological simplex. The same argument works in the forward direction for any Segal test base. If the vertical fibers at vertices are complete, the pullback total over a poset nerve is complete. Its equivalences must project to identities, and within each such fiber the inverse tests are the vertical ones because the base is a poset. Thus its equivalence space is the union over the vertices of the corresponding fiber spaces. This implies the vertical condition of R1 for arbitrary $K$ as follows.

For a Segal space $A$, the arrow space $A^J$ is Segal by the prism argument. Its mapping space from $f:a\to b$ to $g:c\to d$ is

$$
\mathrm{Map}_A(a,c)\times_{\mathrm{Map}_A(a,d)}\mathrm{Map}_A(b,d)
$$

with maps postcomposition by $g$ and precomposition by $f$. Indeed split the square into two triangles and retain the identification on the diagonal. An arrow of this category is an equivalence exactly when its two components are. Necessity follows by evaluation. For sufficiency, composing with such a square acts by equivalences on the three mapping spaces in the formula, compatibly with their comparison paths by pasting. The formula is natural for this action since restricting a composed prism to either triangle gives the pasted triangle by the Segal composition law. Hence it acts invertibly on mapping spaces, giving both inverses by evaluation at identities. Iterating over a string of arrows uses

$$
A^{J_m}\simeq A^J\times_A\cdots\times_A A^J
$$

by the prism result. Hence equivalences are pointwise. One can also check the limit step by taking the two-inverse test, whose space with laws has contractible fiber over equivalences, so compatible equivalences admit compatible inverse data. If $A$ is complete, $A^J$ is complete since by the square formula the space of equivalence squares with source $f$ allows two endpoint equivalences and then the transported target arrow with its identification, all contractible with endpoints and target varying. Thus $A^{J_m}$ is complete by the finite test and limits.

For $x:K\to X$, resolve $K$ by its simplices. Over each such $J_m$ use the complete total $A$ above. Vertical diagrams on that simplex form the fiber of $A^{J_m}\to (J_m)^{J_m}$ over the identity diagram. Both spaces are complete Segal and the condition is closed under limits by the finite tests. Taking the limit over simplices proves R1 vertical completeness.

## R3. Testing the outer triangle and producing the coherent lift

For a chain iso-inner map call an ordinary edge good when it passes the unparameterized outer comparison over every base triangle beginning with its projection. An equivalent test, by the inner comparison over a fixed triangle $(u,v,w)$, is that for every target $c$ the actual precomposition map is invertible,

$$
\mathrm{Map}_{v}(b,c)\longrightarrow\mathrm{Map}_{w}(a,c).
$$

The subscripts mean fibers over the named base edges, and the map uses the specified triangle. No composition on an arbitrary base is presupposed.

A generalized edge is universal exactly when all its vertex edges are good. Necessity uses restriction. For sufficiency it suffices by density to treat one triangle over $J_m\times J_2$. Pull back to this product and write $A$ for the resulting complete Segal total. In this total a first edge at a vertex is cocartesian over the product by the preceding mapping test applied to all triangles there. The vertical rows of our triangle are diagrams on $[m]$. In $A^{J_m}$ the precomposition map on spaces of arrows from the second row to a fixed third row, over the prescribed base transformation, is an equivalence onto the corresponding space from the first row. For $m=0$ this is the test just stated. For $m=1$ use the square formula of R2 over the same formula in the base. On its two end factors one precomposes by the corresponding component. On the common diagonal one precomposes by the component at zero, now with the mixed base edge to the last target. These are three equivalences by the triangle tests, and the homotopy in the first square supplies the compatibility. Concretely the diagonal path after precomposition is the original path whiskered by the first component followed by the first square whiskered by the target leg. This is the path in the composite square by the two triangulations and associativity. For $m>1$ take the pullback over the string by R2, with all specified base data. The inner comparison in $A^{J_m}$ now converts this result back to the desired outer comparison. Varying the third row takes sums of fiber equivalences. This proves the assertion even when $X$ itself is not Segal.

For an iso-inner map on chains, existence of a good edge at every ordinary start is sufficient for $\lambda_p$ to be invertible. At ordinary starts this follows from R1 and the previous paragraph. At a start over $J_m$, pull back along the specified $J_m\times J\to X$ and call the complete total $A$, the product poset nerve $P$. Consider the full subcategory of $A^J$ on edges whose images in $Y$ are good. Its source and projection map to $P^J\times_P A$ is fully faithful. In the square formula for maps out of a good $f$, the target leg together with its diagonal identification is uniquely recoverable up to contractible choice from the projected square and source leg by precomposition with $f$. This is exactly the displayed test, over the projected triangle. On objects this map is an equivalence by the ordinary-start result, since lifts with projected edge fixed are precisely the original lifts. Full faithfulness and object equivalence give equivalence in every degree by Segal. At degree $m$ take the fiber over the prescribed start diagram with the tautological projection. Its lifts have precisely the good components by fullness, hence are universal by the previous paragraph. This proves existence coherently. Conversely R1 supplies the ordinary lifts.

It follows also that cocartesianness is detected on all simplex pullbacks. To justify sufficiency, take the lift over an edge simplex and compare in any triangle containing it. A universal lift over the triangle restricts to a universal lift over its first edge, hence agrees there by R1. So the original lift passes the test on that triangle. Necessity uses pullback stability. The same reasoning shows that, for a cocartesian map, a given edge is good exactly when it is universal in its own edge pullback. These are tests on actual spaces of lifts, with no simultaneous choice of representatives.

## R4. The indexed reflection

Restriction takes every weakly cocartesian ambient map to a chain cocartesian one. Indeed the unparameterized spine tests are exactly the ambient $D_n$ tests by L3 and the pushout description of the spine. Completeness of vertex fibers uses R1 at the point. R2 gives iso-innerness. Each ordinary ambient lift supplies an ordinary good lift by the two-triangle comparison on the common probes, hence R3 applies. Moreover on ordinary edges the converse holds for the marks. A good chain edge is identified with the restricted ambient universal lift at that start by R1 on chains, and the space of ordinary edges with projections and sources is unchanged. For generalized ambient edges only the forward implication is needed here.

Reconstruction takes a chain cocartesian map $q$ to a relatively local weakly cocartesian map. A lifting problem on $K\times F$ over $X$ for $R_Xq$ transposes by L1 to the problem on $TK\times TF$ over $TX$ for $q$. This identifies spines and all vertical inverse diagrams, since $T$ preserves their pushouts. In particular innerness and vertical completeness transfer. A universal edge of $q$ in the transposed problem gives an ambient universal edge by applying the same correspondence after every substitution, including to both sides of the outer comparison. The starting data over $K$ correspond to those over $TK$ with the given base line. Thus there is such a lift at every start and it is unique by R1. Conversely every ambient universal edge here transposes to a universal edge, by comparison with this lift, or by R3 on its vertices. In particular

$$
C_{R_Xq}\simeq (R_Xq)_{\mathrm{tot}}^L\times_{E(Q^J)}E C_q
$$

where $Q$ denotes the total of $q$ and the first map is the transpose on edges induced by projection, using $(EQ)^L\simeq E(Q^J)$. The power formula follows by mapping out of each $K$ and using product preservation by $T$.

Thus for **any** ambient map $p$ the conjunction of internal simpliciality and weak cocartesianness is equivalent to invertibility of $u_p$ and chain cocartesianness of $Tp$. The direction from intrinsic conditions uses L2, without any classifier. For lattice sites even innerness suffices for the unit, by L3. These assertions include all ambient bases. On other sites local bases alone do not give the latter conclusion, by 03. For a weakly cocartesian $p$, the unit preserves universal edges by restriction to vertices and the mark formula. It follows from L1 that $T$ is a reflection even on the weak class with preserving maps, with the following more precise mapping statement.

## R5. Mapping categories

At a fixed base use the simplicial space

$$
\mathcal F_X(p,r)_m=\mathrm{Map}_X(Y\times F_m,Z)
$$

for $r:Z\to X$, projecting through $Y$. It is a complete Segal space by R1 for $r$ applied to the parameter $Y$. Composition uses the diagonal of each $F_m$ and evaluation, so is compatible with all ordinal maps and coherences. Let $\mathcal F_X^c$ be its full subcategory on functors preserving the subobjects of universal edges. This condition is invariant under paths, and fullness means precisely the pullback in degree $m$ imposing the condition at each of $m+1$ vertices. In particular this is a complete Segal space. The underlying category of families uses these objects and the spaces of preserving maps, the degree-zero spaces of these mapping categories. Composition and identities restrict. Equivalences over the base automatically preserve the mark in both directions by the definition through lifting problems.

For $p$ weakly cocartesian and $q$ chain cocartesian we have equivalences of mapping categories, plain and preserving,

$$
\mathcal F_X^c(p,R_Xq)\simeq\mathcal F_{TX}^c(Tp,q).
$$

Indeed L1 gives the plain comparison in every degree, natural under all ordinal maps. If a functor preserves then its restriction preserves ordinary good edges by R4, hence all by R3. Conversely a functor whose transpose preserves carries every generalized universal edge to a universal edge by the formula of R4, since all its vertices pass. Apply this at the vertices of the diagram to get the displayed comparison. The construction respects composition by naturality of evaluation, products and the counit. Taken with the units, counits and L1 coherence this gives the indexed equivalence on categorical families, including natural transformations and their higher paths. It gives an indexed reflective localization on the weak class. The maximal replete subcategory containing the reconstructed families on which restriction is fully faithful is exactly the relatively local one. Indeed such fullness and faithfulness reflect the invertibility of the unit there since both endpoints belong and $T$ inverts it.

## R6. Parameters and the stronger mark test

For any ambient presheaf $K$ the plain maps out of $K\times Y$ into a reconstructed target over $X$ correspond exactly to those out of $TK\times TY$ over $TX$. Requiring preservation for each vertex of $K$ cuts out on both sides the maps into the full mapping category just described, in the sense that the resulting space is

$$
\mathrm{Map}_{\mathcal P}(TK,\mathcal F_{TX}^c(Tp,q)).
$$

This follows by density on chains, since restriction of $T$ at zero is the common vertex functor. It also identifies the represented ambient object for this test as $E\mathcal F_{TX}^c(Tp,q)$. Even the requirement on edges of $Y$ with an arbitrary generalized parameter held constant along the tested edge is equivalent to this condition for reconstructed targets. Its necessity follows at vertices, and sufficiency follows by the vertex criterion R4 in the target. No comparison $K\simeq ETK$ enters.

Instead require preservation on every pair of a parameter edge and a universal edge of $p$. For reconstructed targets this selects exactly the diagrams above taking every parameter edge to an equivalence in the mapping category. Here are details. A mixed edge factors by the canonical triangle in the product into the parameter edge at the source and the given edge at the final parameter. A preserving map sends the latter to a universal edge. The former must be a vertical equivalence by testing against identities. Conversely vertical equivalences followed by universal edges are universal, by precomposition with an invertible map in each triangle test, using the degenerate first leg. This suffices on ordinary edges by R4, with the same proof on chains. To identify vertical equivalences with equivalences in the mapping category, resolve $TY$ by simplices as in R2. In each constituent arrow diagram the criterion is pointwise by the square formula, and limits preserve this detection by the two-inverse test. Fullness preserves the criterion on the specified subcategory.

For example over the point take the terminal source and target $[1]$ via their nerves and, in ambient mode, $E$. Both endpoint functors preserve and the unique nonidentity arrow gives a natural transformation. Its parameter edge paired with an identity is not universal over the point. This explains why the mixed requirement computes a different space. Also a parameter that is itself kept as a base for a family must use L1 on that actual base. For example the identity of the comparison union $W$ has nonlocal total since $TW=J^2$ and the identity square does not lie in $W$. Every identity is relatively local. Finally outside a relative target hypothesis even ordinary maps out of a nonlocal parameter need not compare, as in 03.

## R7. Size and scope

All tests of L1–R6 on a fixed representable and a fixed relatively small input use small spaces of labels and section limits when the contributing base data are small. A universal quantifier over a large base need not be small as presented. The edge predicate is a subobject, with empty or contractible fibers, and in a cocartesian family it is recoverable on the start object. We use no lowering of a large code. Mapping categories over a working base are taken in the working bound with room above. At small test bases with $i$-small totals their individual mapping spaces and simplicial diagrams are $i$-small. The collection of all such families uses $i+1$. L1–R6 use neither tininess nor straightening, and assert no syntax-level rule or strict marked lift.
