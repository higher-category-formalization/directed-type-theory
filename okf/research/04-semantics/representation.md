---
type: research-note
title: "Coherent representatives, universal arrows and density"
---

[Research](../index.md) · [Models and constructions](index.md) · Next → [flat-assembly](flat-assembly.md)

# Coherent representatives, universal arrows and density

This is a paper proof in the model of variance. Write $L_C$, $Q_C$, $y_C$, $m_C$ and $\mathrm{Map}$ as there. In particular $m_{[T,C]}(G,H)$ denotes the Kan complex of horizontal transformations with vertical simplex parameters and fixed endpoints. Use arbitrary ambient contexts $T$ and level $i<h$ categories $C,B$, unless otherwise stated. Powers into a category are categories even for an arbitrary context as exponent, by the cartesian complete Segal model structure. The hypotheses below test vertices of the actual parameter, with no natural choice attached.

## 1. The full image and the comparison

Let $M$ be a level $i$ left table on $T\times C^{\mathrm{op}}$, with transpose $k:T\to Q_C$. Suppose for every vertex $t$ some $c$ represents $M_t$, meaning a vertical equivalence of left tables with $L_C(-,c)$ in either direction. Equivalently $k(t)$ is isomorphic to $y_C c$ in the homotopy category by variance §1. Yet another test asks for an element at $c$ whose action on arrows into $c$ is an equivalence at every vertex. Indeed extend the element by ordinary Yoneda over $C^{\mathrm{op}}$ from sections §2 and use variance §2. Its value on each variable arrow agrees up to vertical homotopy with transport of the element by lifting the minimum contraction and comparing the two lifts with fixed start. Thus the test is exactly vertex detection for that extension. Conversely evaluate a representing equivalence at identity. A zigzag of table equivalences also suffices by taking inverse representatives.

Let $R_C$ be the full subobject of $Q_C$ on this invariant predicate. It is complete Segal by the full restriction rule of language §5. More explicitly, the predicate is constant on vertical components by completeness. In each horizontal degree it selects a union of vertical components. Relative matching problems against vertical horns have their vertices in that union and are solved in the ambient object. Spine tests restrict to the same vertex conditions. A walking isomorphism with one endpoint in the predicate has both endpoints there. The vertical mapping spaces between retained vertices are unchanged. Thus the factor $j:C\to R_C$ of $y_C$ is fully faithful by variance §2 and essentially surjective by construction. Rezk 6.5 and 7.4–7.6 give a vertical equivalence. There is no assumption that $j$ is a fibration.

Using vertical paths form the display

$$
p:E_C\longrightarrow R_C,\qquad E_C(X)=\sum_{c:C}\mathrm{Path}_{R_C}(j c,X).
$$

It is a trivial Reedy fibration. Endpoint restriction is a fibration, and projection from the total to $C$ is trivial by initial path evaluation. The constant path section followed by $p$ is $j$, so two out of three proves the claim. Any path in $Q_C$ starting at a represented vertex stays within $R_C$ by the component condition. Hence these are also the indicated ambient paths. Choose **one** section of $p$ over $R_C$. The diagram $k$ factors uniquely through $R_C$ by the vertex hypothesis, including all its higher simplices. Pulling back the section gives

$$
G:T\to C,\qquad \rho:y_C G\simeq k
$$

with $\rho$ a vertical homotopy. The entire display of such pairs over $T$ is trivial, including the ability to extend prescribed pairs on any subcontext included by a mono. For relative choices use the actual lifted pair after extension. A section fixed independently on $R_C$ need not realize every specified boundary.

To retain an actual transformation, work over $E_C$ with its tautological endpoints and path. Lift the vertical path of pairs (first endpoint constant, second moving) through the fibration of horizontal arrows onto endpoints, starting with the identity. This is lifting along the acyclic initial inclusion for the vertical interval. At the final end it yields a horizontal transformation with exactly the two endpoints, vertically connected as an arrow to an identity. In the power category it is invertible, since the subspace of equivalence edges is a union of components. The inverse direction can be treated by exchanging the endpoints. Alternatively in the category of diagrams its space of invertible arrows with these ends is equivalent to the vertical path space. To see the latter, let $Z$ be that category. The subspace $Z_{\mathrm{eq}}\subset Z_1$ projects by a Kan fibration to $Z_0^2$ since it is a union of components. Lift from the constant paths to all paths over $Z_0^2$ using the acyclic mono of constant paths into $Z_0^{\Delta^1}$ and identity arrows. The resulting comparison is a weak equivalence by completeness and two out of three, hence on fibers. No definitional conversion between paths and arrows is used.

Encoding this arrow by its action gives an actual equivalence of left tables on $T\times C^{\mathrm{op}}$ by variance §1. All endpoints and the vertical path, transformation and action just constructed reindex by precomposition when the generic choices are held fixed. Independent representatives with their vertical comparisons belong to a contractible space, since mapping a cofibrant object into a trivial fibration gives a trivial Kan fibration. We have not asserted this for data with arbitrary extra structures such as two independently chosen triangle homotopies.

One further consequence will be used below. Postcomposition by $y_C$ is fully faithful on $[T,C]$ for every $T$. Indeed powering the vertical equivalence $j$ preserves it, since the objects are Reedy fibrant and the vertical Reedy structure is cartesian. On vertical mapping spaces this gives weak equivalences by the endpoint fibrations and pullback to the fixed pair. The inclusion of $[T,R_C]$ in $[T,Q_C]$ does not change these spaces, since every vertex of a transformation simplex already belongs to one of its two ends. This argument does not infer essential surjectivity onto all diagrams.

## 2. Recovering the cell from a represented family

Fix $f:C\to B$ and $b:T\to B$. For every vertex $t$ suppose the left table $L_B(f- ,b t)$ on $C^{\mathrm{op}}$ is representable. Then there exist $G:T\to C$ and a transformation $\epsilon:fG\to b$ such that for **every** $\sigma:S\to T$ and $H:S\to C$ the actual comparison

$$
m_{[S,C]}(H,G\sigma)\longrightarrow m_{[S,B]}(fH,b\sigma),\qquad a\longmapsto(\epsilon\sigma)\circ f a
$$

is a weak equivalence. Likewise the comparison of ordinary hom types in that power is a vertical equivalence. In particular no smallness or completeness assumption beyond the ambient bound is needed for the test contexts. This statement concerns partial universal arrows and includes the case $T=B$, $b=1_B$. It does not ask for representability on objects outside the specified family.

**The comparison before choosing representatives.** Write $f^*:Q_B\to Q_C$ for restriction and $k=f^* y_B b$. The action on joined simplices from variance §2 gives a map of tables over $C\times C^{\mathrm{op}}$. Encode it by a transformation

$$
\delta:y_C\longrightarrow f^*y_B f
$$

and retain a homotopy from its action to that map. This uses the equivalence of variance §1 in the entire context $C$. For any $S,H$ and $b':S\to B$ we claim the map

$$
\Theta:m_{[S,B]}(fH,b')\longrightarrow m_{[S,Q_C]}(y_C H,f^* y_B b'),\qquad
v\longmapsto f^* y_B(v)\circ \delta H
$$

is a weak equivalence. Composition here and below uses any chosen section of the triangle restriction, which is trivial by the Segal power test. Two choices give homotopic maps through the same restriction.

Apply variance §3 over $S$ to the map $f^{\mathrm{op}}$, sources $L_B(-,fH)$ and $L_C(-,H)$ with variables ordered parameter first, and the joined simplex action. The vertex hypothesis follows by evaluating both sides at identity as in variance §4, since $f$ preserves identity. Take $W=L_B(-,b')$. Thus restriction followed by precomposition on the **whole vertical mapping spaces of tables** is an equivalence. Before this step apply $y_B$ to $v$, an equivalence on mapping spaces by §1, then use transport for $Q_B$. After the step compare with transport for $Q_C$. The square with $\Theta$ commutes up to vertical homotopy. In fact transport commutes with restriction by evaluation, transport on the selected triangle agrees with composition of actions by directed §6, and the action of $\delta H$ has the stipulated homotopy pulled back along $H$. These homotopies apply with $v$ varying over its whole vertical simplicial set. Two out of three proves the claim. This is the step that makes a comparison of presheaves into an actual universal cell.

**Construction.** By §1 obtain $G$ and an invertible $\beta:y_C G\to k$. Take a preimage of $\beta$ under $\Theta$ for $S=T,H=G,b'=b$, retaining a vertical path from $\Theta(\epsilon)$ to $\beta$. This is a homotopy fiber, hence contractible. The inverse image in the sense of literal equality is unnecessary. For arbitrary $\sigma,H$, the composite of the claimed comparison with $\Theta$ for $b'=b\sigma$ is homotopic to

$$
a\longmapsto (\beta\sigma)\circ y_C(a).
$$

Indeed whisker $\delta$ with $a$ to get the square with sides $\delta H,\delta G\sigma$ and other sides $y_C a,f^* y_B f(a)$. Its two triangles compare the composites by the common diagonal. Reassociate the three edges using a three-simplex, then use the pulled path for $\epsilon$. For clarity, the vertical homotopies used here exist with arbitrary simplicial parameters. Two choices of triangles over the same short edges are joined in the fiber of a trivial fibration. For three composable edges extend their spine, with the first two adjacent triangles prescribed if desired. Their union along the common edge restricts trivially to the spine by the two Segal tests, so restriction from the simplex to the union is trivial by two out of three and fibrancy. Its remaining triangles compare both associations with the same long edge. Apply these constructions with the vertical simplex parameter of $a$ or, together, its entire vertical space. This also compares pulled and independently chosen compositions. Postcomposition by an invertible arrow is a homotopy equivalence by the same associativity and unit paths applied to an inverse. Full faithfulness in §1 now proves the assertion, since $\Theta$ is an equivalence. The ordinary hom types are left over a point so degree zero suffices.

For the internal variable version on $C\times T$ consider the ordinary arrow types with source $x$, target $G(t)$ and with source $fx$, target $b(t)$. They are displays by the boundary rule. The map given by $\epsilon$ and composition is a vertical equivalence there. In horizontal degree $n$ its fiber at a base vertex consists of transformations of the corresponding $D\Delta^n$-diagrams. This is exactly the comparison just proved with $S=D\Delta^n$, including a possible different choice of triangles. Apply the Kan fibration test column by column and language §3. This avoids testing arbitrary dependent displays just at object vertices.

One may make a **single** choice for all $b$ with fixed $f$ by taking $T$ the full restriction of $B$ to the eligible vertices and $b$ the inclusion. Eligibility is invariant since $f^* y_B$ is a functor and representability is invariant. Pull back the resulting $G,\epsilon$ and comparison witnesses. This gives strict restriction of these terms even when $S$ has new tests not pulled from $T$. The theorem for those tests was proved independently above. Changing $f$ is a different operation. The joined simplex action is functorial, but no strict equality of freshly chosen universal arrows for different $f$ is imposed.

## 3. Density with its cocone

Take any $X\in Q_C$ and write $p:E\to C^{\mathrm{op}}$ for its decoding. The total $E$ is small and complete by directed §5. Then

$$
Y=y_C p^{\mathrm{op}}:E^{\mathrm{op}}\longrightarrow Q_C
$$

has a colimit cocone with vertex $X$. We prove the comparison for that particular cocone using only the preceding dependent operations.

For fixed $Z\in Q_C$ let $K_Z$ be the space of cocones, namely $m_{[E^{\mathrm{op}},Q_C]}(Y,\mathrm{const}\, Z)$. On reversing both the diagram and the horizontal arrow a cocone is exactly a section over $E$ of the pullback of the ordinary underobject at $Z$ in $Q_C^{\mathrm{op}}$. This bijection keeps all vertical parameters. Apply the fixed-target comparison of variance §2, then $e$ of variance §4 on $p$ and $Z$. Taking vertical spaces of sections gives equivalences

$$
K_Z\longrightarrow \mathrm{Map}_E(E,p^*\mathrm{El}(Z))\cong
\mathrm{Map}_{C^{\mathrm{op}}}(E,\mathrm{El}(Z)).
$$

Call this composite $q_Z$. The last identification simply pairs a map with its projection. Choose $\lambda\in K_X$ with $q_X(\lambda)$ connected by a vertical path to the identity on $E$.

We verify that composing $\lambda$ with an arrow $g:X\to Z$ corresponds under $q_Z$ to the transport action of $g$ on $E$. This requires compatibility along **all** of $E$. First work over $Q_C^{\mathrm{op}}$ before restriction along $y_C^{\mathrm{op}}p$. On the ordinary underobjects in that category the operation is composition with the reversed $g$ on the source side, obtained by choosing triangles. On the joined objects $L_{Q_C}(-,X)$ and $L_{Q_C}(-,Z)$ use transport over $g$ in the second argument, fixing the first. The two maps from the ordinary underobject at $X$ to $L_{Q_C}(-,Z)$ agree up to vertical homotopy. It suffices by sections §1 to check their evaluations on the identity at $X$. The ordinary side gives $g$ up to the unit path and the degree-zero normalization of variance §2. The joined side gives $g$ by the repeated-vertex chain of that section. The argument holds with parameter $V m_{Q_C}(X,Z)$, since evaluation is trivial and those normalizations hold on the whole vertical space. Thus the homotopy restricts over $E$. Reversing triangles and evaluating on the cocone computes the same postcomposition up to the triangle comparison of §2.

Next, the map $e$ commutes up to vertical homotopy with transport over $g$ by applying $e$ to lifted edges and comparing with chosen lifts having the same start by triviality of the initial comparison. Here the first variable ranges over $C^{\mathrm{op}}$ throughout, and the action on $W$ can use exactly the generic code transport. Restrict along $p$. Applying this homotopy to $\lambda$ and using its chosen path to identity proves the claimed compatibility. Hence the composite

$$
m_{Q_C}(X,Z)\longrightarrow K_Z\longrightarrow\mathrm{Map}_{C^{\mathrm{op}}}(E,\mathrm{El}(Z))
$$

is homotopic to the transformation comparison of variance §1. It is an equivalence. This proves density by the mapping-space definition, including the empty indexing case. Taking the opposite starting category gives the covariant version with the opposite of the total of a left display as indexing category. No preservation of colimits by an arbitrary restriction functor was used or concluded.

## 4. Integration and bounds

Use the operations of language §§1–6 and general-model §§1–4 without changing their conversions. The following are the additional rule schemata and their interpretation obligations.

* For fixed small categories admit the oriented powers, joined tables, maps on these tables, coding and abstraction of §1 of variance. The interpretation is the specified order operation, table restriction and ordinary exponentiation. Changes of variables in the product pull back the whole table. The map induced by a change of category is a comparison, with identity and composite laws on entries. It is not a rule commuting an arbitrary opposite across a dependent binder.
* Use §2 of variance for fixed arguments and §§3–4 there for mixed variance, with ordinary vertical equivalence proofs from language §3. The horizontal and vertical intervals use their existing boundary rules. Restriction of a comparison uses the same map and path. The cylinder in the proof is a context and needs no type formation rule. Generic lift choices are constants on the displayed data, and equality on substitution is precomposition, including on the prescribed endpoint equations. No equality between an independent triangle and a restricted triangle is used.
* Admit §1 above as an external inference to a pair of terms with comparison, and §2 as an external inference to a transformation and universal property with the stated substitution quantifiers. Context extension here is ordinary comprehension. Relative choice with a boundary is lifting for the path display, whose triviality was proved. Ordinary $\Sigma,\Pi$, path fibers, fixed and varying extensions and identity elimination use the existing split operations. No additional equation concerning an independently chosen filler enters conversion. Density uses sections along $E$, ordinary composition and equivalence tests. Its chosen cocone may be weakened like any witness. It does not supply a strict operator choosing all colimits.
* Marked sections are retained with the two distinct inverse image tests of language §2, the extra hypothesis for triviality, and the cartesian lifting proofs in cartesian. The new universal properties use all transformations of space diagrams and impose no extra marking filter. In particular a restriction to preserving transformations needs the separate proof for the given marking. The general category-valued Yoneda theorem in cartesian uses that proof. Replacing those categories with left tables would lose noninvertible transformations in the fibers.
* The flat mode, $DR$, $VH$ and reversal keep exactly the equations of general-model and language. A vertex test on maps of left displays suffices by the initial comparison. For full image detection completeness is essential to this proof. For arbitrary dependent transformations the simplex argument of §2 uses every horizontal degree as in general-model §3. Thus the needed flat-object selection step is replaced by testing the vertex predicate and lifting a trivial display over the **whole** full image. There is no rule of selection for general vertexwise inhabited families. Ordinary parameters include arbitrary maps from the flat contexts and their extensions. The twisted order is used on fixed categories, and the actual resulting bifunctor then accepts arbitrary parameter maps to both oriented factors. This suffices without unrestricted dependent modal operators, groupoid completion or a modal universe of all categories.
* The counts are as follows. $C,B,E$ and the joined tables on small categories are at $i$. $Q_C,Q_B,R_C,E_C$ and $L_{Q_C}$ are at most $i+1$. The latter table, the source of $e$, need not have level $i$ fibers in this presentation. The proof uses actual maps of displays there. Only if classifying that whole larger table by the same construction require $i+1<h$. The smaller decoding of evaluation is an equivalent replacement. A product along a larger parameter or a category of all its diagrams may use the maximum of the ambient input levels, up to $h$. No $\mathcal S_h$ inside the language is needed. Exact analytic realization retains the degreewise bound of variance §1. The generic identity and flat extensions still use the larger metatheory.

Thus the model operations coexist with the previously interpreted structural and marked rules. The new statements are derivable semantic inferences and witness constructions. No stronger definitional equalities, all-modal soundness theorem, equivalence of preselected higher straightening functors or formal verification is asserted. The proof does not use analytic Kan assembly. Deriving the Kan eligibility-to-representation implication within this presentation still requires the ambient comparison for restriction on spaces and the identification of its action on comma cones. The reviewed analytic transfer remains available separately.
