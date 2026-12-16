---
type: research-note
title: "Fiberwise colimits, sections and the category classifier"
---

[Cat_infty universe](../index.md) · [HTT Ch. 5–6 presentability and HA Ch. 2 Fin_* envelope gateways (G1–H6, O1–V4, S1–S4)](index.md) · Next → [inert-envelope](inert-envelope.md)

# Fiberwise colimits, sections and the category classifier

**Assumption tags on H1 through H6 and every application. External choice** uses classical spaces and small presentations including the model replacement of H4, no selection of a family of colimits. **Vertex detection** uses R2 through R6, Y1, G1 and the full restrictions and mapping tests below. **Strict pullbacks** are absent. **Universe hierarchy / resizing** uses G1 bounds with $K$ at $i$, and a regular infinite $\kappa$ below that height. Section categories may be large at the working level. An input category of size $i+1$ requires raising the fiber bound to $i+1$ and the corresponding code bound to $i+2$. Enlarge again for collections. No resizing. Work first on chains. Paper 15 compares the categorical model with HTT.

## H1. Vertical diagrams with transport

Let $F:X\to\mathrm{Cat}'_i$ be arbitrary with decoding $p:A\to X$. For any $i$-small simplicial space $K$ let $D$ be the vertical diagram object

$$
D=X\times_{X^K} A^K,\qquad d:A\to D
$$

using constant diagrams in the base and the diagonal on values. It is a cocartesian family, relatively $i$-small, with fiber $F(x)^K$. Indeed the spine test is the test for $A$ with $K$ among the parameters, and the same holds for vertical completeness. Over a base edge lift a diagram by taking its entire $K$ as parameter for R1. Its line in $D$ is universal because the outer triangle for that line is exactly the outer triangle with the parameter enlarged by $K$, with prescribed base constant on $K$. Conversely any universal line agrees with this lift by R1, and componentwise universal lines pass by R3. This gives transport by postcomposition with $F(u)$, including on maps, by lifting also with an ordinal parameter. The diagonal preserves. On each small base simplex, taking sections over its product with $K$ stays small by the small limit bound. This extends D4.

A cone on $a:K\to F(x)$ with apex $c$ means a map $\lambda:a\to d c$ in $D_x$. It is colimiting when the map below, given by $d$ and precomposition, is invertible for every $z$ in the same fiber.

$$
\mathrm{Map}_{F(x)}(c,z)\longrightarrow\mathrm{Map}_{D_x}(a,dz)
$$

Use the following hypotheses for a diagram of sections $a:X\to D$ over $X$.

1. At every vertex such a colimiting cone exists for $a_x$.
2. At every base edge $u:x\to y$, transport of a colimiting cone on $a_x$ is colimiting on $F(u)a_x$ in $F(y)$.

These tests concern the diagram actually supplied, including every transition $F(u)a_x\to a_y$ and all coherences given by the section. They ask for no separate coherent choice of cones. Condition 2 is equivalent to the same displayed comparison on **all** competitors over $u$, with codomain $z$ over $y$, namely

$$
\mathrm{Map}_{A,u}(c,z)\longrightarrow\mathrm{Map}_{D,u}(a_x,dz).
$$

Indeed precompose in each case by its universal lift and use the lift square of $\lambda$ with the preserving diagonal. This identifies the map with the colimit comparison in the target. This is the exact additional universality for arbitrary outgoing competitors.

## H2. Construction and proof on sections

The promotion input is Y4's requirement to retain the whole solution with its action. Y3 by itself concerns terminal objects in a supplied cocartesian family. Here the arrows between cones have to be constructed with the prescribed transition, and the universal objects will be initial. The following argument proves the necessary full restriction directly.

Write $\Gamma_X(A)$ for the complete Segal category of all sections, and $\Gamma_X^M(A)$ for its full subcategory on sections preserving a given base mark $M$ into universal edges. Take all identities for the unrestricted case. By H1 and currying, $K$-diagrams in these categories are respectively sections of $D$ and sections preserving $M$ in $D$. The assertion holds in every ordinal degree because fullness tests the vertices of both parameters.

Form $W$ of triples $(a,c,\lambda)$ over $X$ with $a$ in $D$, $c$ in $A$ and $\lambda:a\to dc$ vertical. Explicitly pull back the endpoints of the vertical arrow object of $D$ along $(1,d)$ on $D\times_X A$. Write $W_a$ for the pullback fixing the section $a$. These constructions commute with substitution. Over each base simplex they give complete Segal totals by R2 and limits. For the vertical arrow object use the pullback of the ordinary arrow category along constant arrows in the simplex. Hence $W_a$ has relative spines and complete vertex fibers. Its sections are cones with the whole given section as source diagram, by currying.

Over $u:x\to y$, an arrow from $\lambda_x$ to $\mu_y$ in $W_a$ consists of $t:c_x\to z_y$ over $u$ and the identification

$$
d(t)\circ\lambda_x\simeq \mu_y\circ a(u)
$$

over the prescribed base data. This is the square formula R2 on the edge pullback with the source transition fixed, including its identification. Write $u_!=F(u)$, also acting on diagrams, and write $\alpha_u:u_!a_x\to a_y$ for the vertical factor of $a(u)$. Under H1 the arrow space is the homotopy fiber of

$$
\mathrm{Map}_{F(y)}(u_!c_x,z_y)\longrightarrow\mathrm{Map}_{D_y}(u_!a_x,dz_y),\qquad b\longmapsto d(b)\circ u_!\lambda_x
$$

at $\mu_y\circ\alpha_u:u_!a_x\to dz_y$. Indeed $d$ preserves universal edges, so the square factors through the lifts of $a_x$ and $c_x$ with exactly this comparison path. If $\lambda_x$ is colimiting, preservation along $u$ makes $u_!\lambda_x$ colimiting. The map is then an equivalence and its fiber at the specified composite is contractible, even for a noninvertible $\alpha_u$ and arbitrary target cone. This takes place in the diagram category with the entire $K$ parameter.

For identities this proves initiality in each fiber. The space of colimiting objects in each fiber is contractible by existence, the two inverse comparisons between initial objects and completeness. Indeed the displayed test at identity is exactly contractibility of maps to all other cones, by varying the right side with $\mu_y$. Full restriction to colimiting vertices now gives an equivalence $W_a^{\mathrm{col}}\to X$. Its vertex fibers are contractible, its edge fibers with prescribed ends are contractible, and the relative spines give the claim in every degree.

Invert this equivalence to get a section $\lambda$ with contractible choice. It is initial in $\Gamma_X(W_a)$. To see this, compare maps to a section $\mu$ on each simplex of $X$. Over $J_m$ the two sections are diagrams in the complete total, with mapping space taken over the identity transformation of their projections. For a vertex the comparison space is contractible as proved. For an edge the two end factors and the common diagonal factor in R2 are contractible by the same test, the diagonal using the actual base edge. For a string use the iterated pullback over vertices of the adjacent arrow categories. Taking the limit over simplices computes the desired space by density, so it is contractible. Equivalently, for each section $z$, the fibers at every cone $\mu:a\to dz$ of the comparison

$$
\mathrm{Map}_{\Gamma_X(A)}(c,z)\longrightarrow\mathrm{Map}_{\Gamma_X(D)}(a,dz)
$$

are precisely these spaces by the cone pullback. Hence $c$ is a colimit in sections. Any other colimit cone is equivalent to this one and is therefore fiberwise colimiting. Conversely the argument works for any fiberwise colimit cone. Pullback of the constructed cone gives that construction on every new base by the same tests.

If $a$ preserves $M$, so does $c$. On a marked $u$ the transition of $a$ identifies the transported diagram with the next diagram. The equation for $t$ therefore exhibits its vertical factor $F(u)c_x\to c_y$ as the comparison between two colimits, an equivalence. Fullness then restricts the same universal property to $\Gamma_X^M(A)$ and gives the same detection there. For an unmarked transition the formula instead takes the colimit of the actual diagram map. This is why the action on cones must be retained.

## H3. Uniform operation and mates

Suppose every fiber admits $K$-colimits. All transports preserve them iff there is a preserving $L:D\to A$ with vertical cone $1_D\to d L$ exhibiting these colimits in every fiber at every object. For sufficiency of the transport hypothesis apply H2 over $D$ to the tautological diagram in the pulled family, initially in all sections. For each universal edge of $D$ the last comparison of H2 is invertible. This gives preservation by $L$ and the required coherent cone. The construction has contractible choice with its cone. Conversely take the universal lift in $D$ of $u$ from any diagram. The cone square shows that its transported cone agrees with the target colimit, since $L$ preserves. On each base change, including the original base, applying $L$ to sections is left adjoint to the diagonal, by the natural mapping equivalence of H2. This also holds with the specified section mark.

For a preserving map $G:A\to A'$ over a base map first pull the second family back. Comparing the image of the first universal cone with the second yields the mate

$$
L' G^K \longrightarrow G L .
$$

It is coherent by H2 on the parameter $D$, with target cone the actual image cone. It is an equivalence precisely when each such image is colimiting, by pointwise inversion and uniqueness. This supplies Beck–Chevalley for this operation, including reindexing. The indexed assertion follows by pullback of the cone with its law. One cannot replace the universal cone by an unrelated map between the two apices.

For ambient bases perform these constructions on $TX$ and reconstruct. More explicitly for an ambient shape $P$ with $TP=K$ up to equivalence, maps on $Z\times P$ with base through $Z$ transpose by L1 to those on $TZ\times K$ over $TX$. Thus the vertical diagram object agrees with reconstruction, including the diagonal, cone object and comparison, by testing on $Z$. The section mapping categories and marks compare by R5, G1 and G2. One can take $P=EK$ for a chain shape. The same argument does not identify unrestricted ambient powers of a raw base.

For clarity, the transport hypothesis in H3 is also a mate test. At $u:x\to y$ the map

$$
L_y\circ F(u)^K\longrightarrow F(u)\circ L_x
$$

is obtained by applying $F(u)$ to the cone at $x$ and using the cone comparison at $y$. Call this map $m$. Its direction matters. For a supplied operation over $X$ with fiberwise colimit cones, G5 gives a comparison in the opposite direction

$$
g:F(u)\circ L_x\longrightarrow L_y\circ F(u)^K .
$$

At any diagram the H2 equation on its universal lift in $D$ says that $g$ takes the transported cone to the target universal cone. By definition $m$ takes the target universal cone to the transported cone. Thus $g\circ m$ agrees with identity with the cone law by uniqueness at the target colimit. Under H3's preservation hypothesis the transported cone is also universal, so the other composite is identity with its law. Conversely if $g$ is invertible then the transported cone is universal, and if $m$ is invertible it exhibits the same fact. No cancellation of a mere one-sided inverse is used.

With both colimit operations and a preserving $G$, the mate for $G$ respects the transition identifications because it is a map of sections over $D$. For pasted functors the composite of the two mates carries the universal cone to its actual composite image. By H2 this specifies a contractible space of maps with that law over the diagram parameter. This also gives coherence for iterated pasting and substitution.

## H4. Actual colimits of category-valued diagrams

There is also a colimit construction **in** $\mathrm{Cat}'_i$. For $K$ as in H1 let $a:K\to\mathrm{Cat}'_i$ decode to $Y\to K$ and let $M$ be its universal ordinary edge space. Form the simplicial space pushout

$$
Q=Y \cup_{M\times J_1} M
$$

where spaces used as coefficients are constant, the first map evaluates and the second collapses the interval. Take its complete Segal reflection $C$. This is $i$-small. Indeed $Y$ is small by summation over $K$, so are $M$ and the pushout. In the presentation of paper 15 one may take a bisimplicial representative of $Q$, apply the left total-space functor $t_!$, fill all inner horns by successive free attachments to obtain a quasicategory, and apply $t^!$. The unit induces equivalences on mapping spaces into complete Segal spaces by the derived adjunction and equivalence there. The attachments are inner anodyne and hence categorical equivalences. There are countably many finite horn shapes, countably many rounds suffice, each has small sets of labels, and $t_!$ and $t^!$ use small colimits and small mapping sets. Thus this is a small presentation. No pointwise completion of a large code is involved.

For any $i$-small complete Segal $Z$, mapping the pushout into $Z$ imposes exactly that each marked edge go to an equivalence. Indeed $Z_0\to Z_1$ by degeneracy identifies the subspace of equivalences by completeness, and the space of factorizations from $M$ is empty or contractible. Consequently D2 and D3 give naturally

$$
\mathrm{Map}_{\mathrm{Cat}'_i}(C,Z)\simeq\mathrm{Map}_{\mathrm{Cocart}_i(K)}(Y,K\times Z)\simeq\mathrm{Map}_{(\mathrm{Cat}'_i)^K}(a,dZ).
$$

The first correspondence pairs a map on $Y$ with its projection and uses the exact product mark. The cone corresponding to identity is induced by the map from $Y$ into $C$. Postcomposition takes it to the indicated cone at every $Z$. This proves the colimit property with its map.

Apply H2 to the constant family with fiber $\mathrm{Cat}'_i$ at the raised bound. Thus $K$-colimits in $(\mathrm{Cat}'_i)^X$, equivalently in $\mathrm{Cocart}_i(X)$ by D2, are computed on vertices and preserved by all base substitutions. No smallness of $X$ at $i$ is needed. The resulting family again has relative size $i$ by decoding. This assertion uses the category of preserving maps. It says nothing about ordinary colimits of unmarked totals over $X$.

## H5. Two size tests and Stage 4a

Fix small at level $i$ and an infinite regular cardinal $\kappa$ below its height. Keep the same standard when the fibers or the section category require a larger presentation. In particular the diagrams in the following two tests are small at $i$.

Use $\kappa$-small simplicial indexing sets with fewer than $\kappa$ nondegenerate simplices, as discrete simplicial spaces. Independently use $i$-small $\kappa$-filtered quasicategories as indexing shapes, meaning every diagram from such a $\kappa$-small set extends to a right cone. Paper 15 gives the dictionary. H1 through H4 apply separately, with existence and preservation required for the shapes actually used in H1 through H3. For example the ordinal $\kappa$ has an upper bound for each fewer-than-$\kappa$ set of vertices by regularity, and the nerve extends each such diagram by that bound. It is not $\kappa$-small. The two-point discrete shape is $\kappa$-small and fails even the two-point cone test.

**Filtered diagrams of sections.** If each fiber admits all small $\kappa$-filtered colimits and every transport preserves them, H2 and V3 give these colimits in sections, including marked sections. Evaluation and the corresponding base changes preserve them. This supplies no general existence theorem for colimits of $\kappa$-small diagrams.

**Closure at the same rank.** Let $C$ be an infinity-category admitting all small $\kappa$-filtered colimits. Call $c$ $\kappa$-compact if $\mathrm{Map}_C(c,-)$ preserves these colimits. Use spaces at a bound containing a presentation of $C$, enlarging further to form functor categories. If $a:K\to C$ has $\kappa$-compact values, $K$ is a $\kappa$-small simplicial set and $c=\mathrm{colim}_K a$ exists in $C$, then $c$ is $\kappa$-compact. This is HTT Corollary 5.3.4.15. By Definition 5.3.4.5 unqualified compactness means $\omega$-compactness.

Here is the mapping-space argument. For any small $\kappa$-filtered $I$ and $b:I\to C$ put $z=\mathrm{colim}_I b$. The canonical comparison factors through natural equivalences

$$
\mathrm{colim}_{r\in I}\mathrm{Map}_C(c,b_r)\simeq\mathrm{colim}_{r\in I}\lim_{k\in K^{\mathrm{op}}}\mathrm{Map}_C(a_k,b_r)\simeq\lim_{k\in K^{\mathrm{op}}}\mathrm{colim}_{r\in I}\mathrm{Map}_C(a_k,b_r)\simeq\lim_{k\in K^{\mathrm{op}}}\mathrm{Map}_C(a_k,z)\simeq\mathrm{Map}_C(c,z).
$$

For the outer identifications use Yoneda on $C^{\mathrm{op}}$ at the enlarged bound and evaluate the resulting limit pointwise by HTT Proposition 5.1.3.2 and the dual of Corollary 5.1.2.3. The interchange is Proposition 5.3.3.3 in those spaces, since $K^{\mathrm{op}}$ is still $\kappa$-small and $I$ is $\kappa$-filtered. The next map uses $\kappa$-compactness of each $a_k$. Restricting along each leg $b_r\to z$ gives postcomposition by that leg, by naturality of cone restriction. Thus the composite is the preservation map. Enlarging the spaces leaves $I$, $K$ and the filtered-colimit hypothesis on $C$ unchanged. Fullness gives the same cone as a colimit in the subcategory of $\kappa$-compact objects. In particular this applies separately in each fiber and in the section category above. Compactness at rank $\kappa$ in sections is tested by mapping out in sections. No detection of this property by evaluation is used.

**Presentability.** To use the HTT presentability criterion one route requires an actual equivalence from the $\kappa$-Ind completion of a small category with $\kappa$-small colimits. Another requires local smallness, all small colimits and a small generating set of $\kappa$-compact objects generating by small colimits. The two calculations above supply neither the equivalence nor the generators or a uniform rank for a varying base. S1 in paper 17 proves accessibility under separate small-base and accessibility hypotheses, at some rank. S2 explains the additional premise for the specified-rank criterion. In particular mapping spaces of sections on a large base need their own size proof. A diagram of presentable categories at the larger height needs the larger classifier and the relevant accessibility and colimit conditions on its maps. For a Chapter 6 topos conclusion one still needs an accessible left exact presheaf localization or, with presentability, universal colimits inside the category, disjoint coproducts and effectiveness of groupoid objects. Reindexing sections is a different pullback test from universality of colimits inside a fiber.

## H6. Examples over one arrow

Take powerset posets of two small sets $S,T$ and transport by direct image along $f:S\to T$. Sections are pairs $(U,V)$ with $f(U)\subseteq V$, ordered componentwise, since a map over the edge is precisely that inclusion. A diagram has unions in both coordinates, since a cone into a pair is exactly containment of all its entries and all such comparison spaces are empty or contractible. Direct image preserves unions, so the new pair is a section, and equality sections stay equality sections. This computes both size tests, including the $\kappa$-sequence of initial segments for $S=\kappa$ and $f$ the constant map to a singleton.

For failure replace transport by the constant top map between two copies of $[1]$. Every section must end at the top. The initial section starts at zero and ends at one. Its end is not initial. The empty indexing shape witnesses exactly the missing preservation. The base and each fiber are complete categories and transport is coherent.

The two directions in H3 can even form a proper retraction. Use the empty shape again, with terminal source category and finite pointed sets at the target, on a small skeleton. Transport picks the pointed two-element set $P$. The vertical diagram family is the identity on the base. A section of the apex family choosing initial objects has transition given by $P\to 0_*$, where $0_*$ denotes the pointed singleton. This is $g$, while $m$ includes the base point $0_*\to P$. The cone law is automatic for empty diagrams. Their composite on $0_*$ is identity but on $P$ it is constant. The section with its fiberwise cones exists and fails preservation, precisely as the mate calculation predicts.
