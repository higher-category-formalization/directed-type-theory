---
type: research-note
title: "Choosing sections with substitutions and boundaries"
---

[Research](../index.md) · [Models and constructions](index.md) · Next → [relative](relative.md)

# Choosing sections with substitutions and boundaries

These lemmas supply the semantic choices used in soundness. They concern actual presheaves, including those in the outer universe. They make no inference from derivability. A column equivalence means a weak homotopy equivalence of simplicial sets in each horizontal degree. A display is a split table with Reedy fibration projection. The relative category and classifier constructions used below are those of flat-assembly and directed.

## 1. Partial sections as parameters

The issue is whether a section chosen after specifying a boundary can still be used under an arbitrary substitution which changes that boundary. The following stronger form of lifting suffices.

**Lemma.** Fix a trivial Reedy fibration $p:E\to R$ and a section $s$ over $R$. For every $k:T\to R$, subobject $M\subseteq T$ and lift $w:M\to E$ of the restriction of $k$, one can choose a lift $a$ of $k$ extending $w$, simultaneously with the equations

$$
a(k,M,w)\sigma=a(k\sigma,\sigma^{-1}M,w\sigma_M),\qquad a(k,\emptyset,!)=sk .
$$

Here $\sigma_M$ is the restriction of any $\sigma:S\to T$. Subobjects are actual subsets with inherited restrictions. For a presented mono use its image with the transported partial map.

**Proof.** At $c$ let $D$ consist of triples $(r,U,v)$ with $r:y c\to R$, a sieve $U\subseteq y c$ and a map $v:U\to E$ over $r$. Restriction takes inverse images of sieves and precomposes the maps. This is a presheaf over $R$. Inside it take the subobjects $D_1$ of maximal sieves and $D_0$ of empty sieves. They are disjoint since the identity belongs to the maximal sieve. On the former use $v(1_c)$ and on the latter $s(r)$ at that simplex. These are compatible sections of the pulled fibration, so lifting on their union gives one map $d:D\to E$ over $R$. For each $x:y c\to T$ take

$$
\chi(x)=(k x,x^{-1}M,w x_M).
$$

These triples are natural and reconstruct all the data. Indeed recover $M$ by testing whether the identity lies in the sieve and recover $w$ there by identity evaluation. Every member of every sieve is detected by that test after restriction. Thus $\chi$ is unique. Take $a=d\chi$. On $M$ the sieve is maximal, and for the empty boundary it is everywhere empty. Precomposition gives exactly the first equation. This also explains the constraint on any such choice where only a part of the input misses the boundary. For two choices of $d$, any vertical boundary of comparisons over $R$ constant on the prescribed union fills by applying $p$ to the union of that boundary and the cylinder on the prescribed union inside the full product. The inclusion is mono. This proves all relative vertical comparisons with these fixed data.

The result can be made uniform in a variable **split trivial display**. Use for $R$ the presheaf of top-bound trivial tables over representables and for $p$ its tautological projection. Pullbacks stay trivial. A lifting problem for the boundary of a representable projects to one classified table and is solved there. These boundaries generate monos by successively attaching nondegenerate bisimplices in increasing total degree, so $p$ is trivial. A section can be chosen once. This construction is in the outer metatheory. Over a fixed $R$ the sieve construction needs only the size of $E,R$ and countable indexing. For a variable display the classifying map uses entries, so no equality of differently presented total spaces is required. Normalization to an already chosen section uses the fixed version, or includes the supplied section as another field of the generic table. Exhausting these choices is unnecessary for the ordinary existential lifting rule.

This lemma requires a proof of triviality for the **actual projection being lifted into**. In particular the result about a marked comparison obtained by restriction to a row cannot be used to choose marked sections over every base point. For identity and flat elimination the target need only be fibrant. There the special acyclic inclusion is essential, and the lemma does not supply those eliminators.

## 2. Organizing the choices

Here is a general calculation used for all choices. Suppose a presheaf $D$ has a tautological premise $u$ and each instance $d$ at $\Gamma$ has a map $c_d:\Gamma\to D$ recovering it on entries. Require $c_{d[\sigma]}=c_d\sigma$. For a telescope $Z$ built over the premise, let $c_d^Z$ be its induced map from the instance, retaining each newly bound value. For a fixed section $v$ over the generic telescope define $v_d=v[c_d^Z]$. Then

$$
v_{d[\sigma]}=v_d[\sigma^Z]
$$

because the two maps of telescopes have the same base projection and identical last entries, successively. This proves congruence for identical inputs if their classifying maps are equal. The same calculation works with a boundary term, endpoints, an equation or a path, by pulling back the entire data together. It requires classification only of the **premises** and a solution for the single generic instance. For an external hypothesis used solely to factor through a subobject, monicity makes the map independent of its proof. A chosen witness used as a field of the premise is retained instead.

For flat changes take $U=VK$ and a display $C$ over $U$ whose fibers at vertices of $K$ are complete Segal. Fix a level $i<h$ for the presheaf construction. Use the simplicial parameter objects of flat-assembly §3 for one such $C$ and a triple $(C,B,f)$ of two such categories and an over-base map, with levels bounded by $i$. We record why these objects suffice even though the base is allowed to vary. At $\Delta^m$ store the tables on $V\Delta^m$ with their restrictions and entry functions. The universal table at $(n,m)$ uses the entry above the identity vertical simplex. A generating Reedy lifting problem over the base projects to a single vertical simplex, since the horizontal representable is connected. Hence it is solved by that simplex's table. Fibers at vertices are categories by the defining test. Restricting to the vertical simplices of $K$ reconstructs the data uniquely and precomposes the classifying map for every $l:K'\to K$. Forgetting a field of a triple commutes with this construction. The same proof works for pointed categories with a section over $VK$ and for categories at the top bound using an outer set. A flat object argument in a flat extension is just such a section over the extended base.

Make the following choices in dependency order.

1. Use the top-bound generic identity and flat eliminators from language §4 and general-model §2. At each code level fix the identity equivalence proof, then the ordinary univalence witness. For each directed classifier fix the initial lift, then its transport comparisons, inverse data and proof of equivalence from directed §§4–6. Make the unit comparison on the generic object and input and the composition comparison on the generic **triangle** and input.
2. For each relative category choose a section of the spine restriction on triangles, by pulling from the universal single category. One can use the largest bound for all these choices. This restriction is a trivial Reedy fibration by flat-assembly §1. The convention for $v\circ u$ is the edge $02$ of this section on $01=u,12=v$. For diagrams with fixed structural projection use its pointwise evaluation, hence it restricts strictly in the diagram variable. Indeed on $Z\times S$ use the pair of edges there and keep the map to $U$ through $S$. The result transposes to the diagram category. An independently supplied triangle is compared by a path relative to the two inputs. The same comparison applies if a separate section was used on an exponential category.
3. Form $Q_C$, the joined table $L_C$, $y_C$ and the full image $R_C$ as in flat-assembly §2. Fixed-argument comparisons of variance §2 can be chosen over the pointed generic category by its identity evaluation, since the underobject contraction and the left test operate over that base. Choose the two-variable map $e$ and its normalization over the one-category parameter as in variance §4 and flat-assembly §2. In particular the identity on $L_C$ lifts with a path through the restriction equivalence of vertical mapping spaces. Fix witnesses of ordinary equivalence on the generic displays wherever these are used as term operations. On the triple, encode the joined map induced by $f$ as $\delta:y_C\to f^* y_B f$, retaining the path from its action to that map. Pull the choices for single categories here by forgetting fields.
4. Choose the representing pair and horizontal comparison over the one-category parameter, then the universal arrow over the triple as below. A choice belonging to the directed classifier of level $i$ always uses that classifier in this construction, even if its result type is subsequently admitted at a larger bound.

No step needs to solve the same problem again over a restricted base. The parameter objects for level $i$ lie at $i+1$. A top-bound triangle choice over a larger parameter can be pulled to $Q_C$ by its classifying map in the outer metatheory. These observations avoid implicit enlargement of the language.

## 3. From the vertex predicate to a dependent term

Let $M$ be a level $i$ jointly left table over $T\times_U C^{\mathrm{op}}$ and $k:T\to Q_C$ its transpose over $U$. At each vertex $t$ above $z$ require that $M_t$ be vertically equivalent as a table on $C_z^{\mathrm{op}}$ to $L_{C_z}(-,c)$ for some $c$ there. No choice of a function on vertices is part of the rule. By variance §1 this is membership in the component of some $y_{C_z}c$ in horizontal degree zero of the corresponding presheaf category. In particular isomorphism via a transformation works by its action, including both inverse comparisons. A testing element with equivalent action on all fibers suffices by representation §1.

The full subobject $R_C$ keeps precisely the simplices passing at every vertex. Vertical invariance across fibers follows by lifting the edge of $K$ from a representative in $C_0$ and completing the three sides in $(Q_C)_0$ consisting of its image, the given edge and the initial path, over the base edge. The missing side stays in the final fiber. Lift from the opposite end for the converse. Thus the subset in each degree is a union of vertical components, so the inclusion is Reedy fibrant. The fibers are full complete subcategories by representation §1. Write $j:C\to R_C$ for the Yoneda factor. It is a column equivalence by normalized full faithfulness, the component test and the Kan fibration criterion in flat-assembly §§1–2. This reasoning uses completeness only on the strict fibers. Over $R_C$ form

$$
p:E_C\to R_C,\qquad E_C(X)=\Sigma_{c:C}\mathrm{Id}_{R_C}(jc,X)
$$

with the path taken in the family over $U$. This is a display by endpoint restriction and sum. Its total projects trivially to $C$ by single endpoint evaluation. The constant path section is therefore a weak equivalence, and its composite with $p$ is $j$. Hence $p$ is trivial.

The factor $\bar k$ exists because each vertex of every simplex of $T$ is tested. It is unique on entries. Apply the chosen section of $p$ to $\bar k$ and project to obtain $G$ and $\rho:y_C G\simeq k$ over $U$. These are ordinary terms in $T$ after writing over-base maps by their last components. For an arbitrary prescribed representing pair on a subobject use §1 on the **generic** $p$ with this section. The structural category coordinate is already specified by the map to its generic base. The resulting lift over the generic object reads as an actual pair on the instance by retaining its entries. Thus one can even choose the relative operation strictly under simultaneous changes of both parameters and boundary, agreeing with the original choice at the empty boundary. This is a derived semantic option. The original existential rule asserts no equality with a fresh lift.

For either choice pull back the following operation on $E_C$. Lift the vertical path of pairs $(jc,\rho(-))$ through the horizontal endpoint fibration in $Q_C$ over $U$, starting at the identity at $jc$. This is an acyclic initial-end problem. Final evaluation produces $\beta:y_C G\to k$ with both ends exact. In the diagram category it is connected vertically as an arrow to an identity, hence invertible. Its transport acts by an equivalence of tables. The construction imposes no freely specified boundary on this extra arrow.

All formulas above are stable under $\sigma:S\to T$ over $Vl$ after pulling the categories back along $l$. In particular the two predicates on an entry of the new $Q$ are identical since its vertex fibers are the original tables at the image vertices. Thus factoring $k$ commutes strictly on entries. Pulling $p$ back retains its path entries, and §2 applies. This reasoning does not identify spaces of global sections before and after the change of base.

## 4. Producing the cell that is tested

On the generic triple use $T$ full in $B$ on the objects where $k=f^* y_B b$ is represented, with $b$ the inclusion. This is the inverse image of $R_C$ and every eligible input factors through it after classification. Use §3 for $G,\beta$ with the empty boundary. For $S\to U$ let $m$ denote the vertical simplicial mapping space in the indicated category of diagrams over the given structural map. For $H:S\to C$, $d:S\to B$ over $U$ the comparison

$$
\Theta(v)= f^* y_B(v)\circ\delta H,\qquad v\in m_{[S,B]_U}(fH,d)
$$

lands in $m_{[S,Q_C]_U}(y_C H,f^*y_B d)$. It is a weak equivalence by representation §2 and flat-assembly §3. Specifically postcompose by fully faithful $y_B$, apply transport, restrict along the opposite of $f$ and precompose with the joined map. Restriction with this source change is an equivalence by variance §3, tested at identities for each vertex, including against arbitrary left targets there. The action of the chosen triangle agrees with that composite up to the transport path and the retained path of $\delta$. This identifies the specified $\Theta$ after the target transport equivalence.

Use $S=T,H=G,d=b$. Choose $\epsilon:fG\to b$ with a **vertical path** from $\Theta(\epsilon)$ to $\beta$, using the contractible homotopy fiber between Kan spaces. Pull both back. For every new $\sigma:S\to T$ and $H:S\to C$, compose the test map $a\mapsto(\epsilon\sigma)\circ f(a)$ with $\Theta$ at $H,b\sigma$. The image of the chosen triangle under $f^*y_B$ compares to its selected composite by fixing both short edges. Reassociate with $\delta H$. The two triangles of the square of $\delta$ at $a$ exchange $f^*y_B f(a)\circ\delta H$ with $\delta G\sigma\circ y_C(a)$ through their diagonal. Reassociate again and use the chosen path. This gives the map $a\mapsto(\beta\sigma)\circ y_C(a)$ up to vertical homotopy, an equivalence by invertibility and full faithfulness. This proves the test for the specified cell.

For these comparisons restriction from a triangle to its spine is trivial. For reassociation restrict a three-simplex to faces $012$ and $123$. Their union restricts trivially to the spine by two triangle tests, so restriction to the union is trivial by fibrancy and two out of three. The remaining faces compare the two results via edge $03$. This works with the entire vertical parameter of $a$. Any required such comparisons may be taken with the variable arrows on their generic parameter before substitution. The proof uses no equations of associativity or equality of different homotopies. The diagram category is complete by flat-assembly §1. For a flat base change, maps to the pulled categories with given projection are the old maps with that structural coordinate prescribed. This identification retains transformations and vertical simplices. Consequently the argument includes tests newly available over the changed base.

Finally apply the test to $S=D\Delta^n$ at every vertex of horizontal degree $n$ of the context of $(x,t)$ in $C\times_U T$. With a further vertical simplex the hom entries are exactly the corresponding transformation simplices. The pointwise triangles of §2 therefore give a column equivalence of displays

$$
\mathrm{hom}_C(x,Gt)\longrightarrow\mathrm{hom}_B(fx,bt),\qquad a\longmapsto\epsilon_t\circ f(a).
$$

Both projections are fibrations, so the vertex tests in each column suffice. Fix its $\mathrm{isEquiv}$ witness here on the generic triple by language §3. Every instance pulls back this witness, whose function is literally the indicated expression by §2. Neither the existence of this term nor that of $\epsilon$ was included in the input predicate. There is no conclusion prescribing arbitrary partial universal cells or comparing arbitrary independently selected adjunction structures.
