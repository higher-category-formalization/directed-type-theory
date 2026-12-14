---
type: research-note
title: "Sections over a comma and the specified universal transformation"
---

[Research](../index.md) · [Applications and comparisons](index.md) · Next → [assembly](assembly.md)

# Sections over a comma and the specified universal transformation

This is a deduction in the split model with the external inferences of Soundness. The new ingredient is an indexed product calculation. It avoids a general colimit preservation theorem for restriction and does not import analytic assembly. References to sections of other notes use their titles. We work with vertical spaces of maps, including their higher simplices.

## 1. Two restrictions

Let $U=VK$ be any flat base as in Flat assembly, possibly terminal. All products of objects over it are relative unless specified. For a map $u:A\to B$ of relative complete categories write

$$
q:E\to B,\qquad p:E\to A,\qquad E=B^I_U\times_{B,1,u}A,\qquad \alpha:q\to up .
$$

Here the arrow coordinate is $\alpha$ with source $q$ and the pullback fixes its target. Write $j:A\to E$ for the identity arrows at $u$, so $pj=1$, $qj=u$. Both $E\to B\times_U A$ and $q$ are displays by boundary restriction and composition. This is a relative category by the power and pullback tests (on fibers pull back the trivial relative spine and completeness tests for the endpoint fibration, or use the cartesian complete Segal structure). A product with a further $T\to U$ throughout is understood in the next two claims. Write $\mathrm{Map}$ for vertical mapping spaces in the indicated slice.

**Product.** For any absolute left display $D$ over $T\times_U A$,

$$
N(D)=\Pi_q p^*D
$$

is absolute left over $T\times_U B$. The notation includes the unchanged $T$. Display formation follows from product along a display. To prove the initial interval comparison take a mono $L\subseteq M$, a map $M\times I\to T\times_U B$ written $(z,b)$, and the prescribed lifts on $L\times I$ and at zero. Put $W=(M\times I)\times_B E$ with coordinates $(m,t,a,s:b(m,t)\to ua)$. The lifting problem is to give a section of $D$ over $(z(m,t),a)$ on $W$, extending one over the union $W'$ of $t=0$ and $m\in L$.

There is a homotopy of $W$ over $(m,a)$ with new time $r$, replacing $t$ by $\mathrm{min}(t,r)$, ending at identity, fixed on $t=0$. Indeed lift

$$
(m,t,a,s,r)\longmapsto (b(m,\mathrm{min}(t,r)),a)
$$

to $E$, prescribing $s$ at $r=1$ and constantly at $t=0$. All coordinates have the same image in $U$ since horizontal intervals there are constant. This final-end lift keeps $a$ fixed. It is the dual of Sections §2 for arrows into a fixed target, with that target parameterized by $a$. Explicitly the square with given final arrow, source side and constant target side first uses the inner triangle on the source side and final arrow, then the triangle with constant last side and prescribed diagonal. Both choices extend relative to arbitrary parameter monos by the inner and degenerate comparisons there. This works also for relative categories by Flat assembly §1.

The homotopy starts inside $W'$ and preserves $W'$. Along it read the known section at the start on all of $W$ and throughout on $W'$. Apply the initial lifting property of $D$ along $(z(m,\mathrm{min}(t,r)),a)$ to extend. Its final value solves the original problem. This proves the claim for moving $z$, even when $T$ is no category. The argument only uses the displayed contraction property of $q$ with $p$ fixed. Thus it gives the same product rule for any such span of displays with that relative contraction on every test.

**Restriction.** For left $H$ on $T\times_U B$ and $D$ as above, there is a weak equivalence

$$
\mathrm{Map}_{T\times_U B}(H,N(D))\cong\mathrm{Map}_{T\times_U E}(q^*H,p^*D)\to\mathrm{Map}_{T\times_U A}(u^*H,D).
$$

In fact the restriction is a trivial Kan fibration. The first identification is the defining product adjunction on each vertical simplex. For the second, $j$ is monic, so restriction of maps out of the total of $q^*H$ to its part over $j$ is fibrant. Write $Z$ for this total, $Z_0$ for that part. On $E$ deform identity to $jp$ by the arrow $s(\mathrm{max}(r,-))$, fixed on $j$, keeping $p$ fixed. Lift to $Z$ from identity and constantly on $Z_0$ by the initial test of $H$ along the moving source with $T$ fixed. At the end this gives a retraction $d:Z\to Z_0$ over $T\times_U A$. For $D$, restriction of maps over that base therefore has a section by precomposition with $d$.

Here the homotopy on $Z$ is horizontal. To see the required vertical comparison, let $P$ be the vertical Kan space of all maps $Z\to D$ over $T\times_U A$. Evaluate its universal member after the homotopy on $Z$, and also constantly in homotopy time. These are two lifts in $D$ on $VP\times Z\times I$ over the same fixed base, with identical initial end. They are vertically homotopic there fixing that end by trivial initial comparison (extend along the vertical interval with both endpoints prescribed). Evaluation at the final end gives the inverse homotopy on $P$. Thus the restriction is a weak equivalence and hence trivial. No path was inferred directly from a directed homotopy in a general category.

Both comparisons apply after arbitrary changes of $T$ or flat base. The forward map is evaluation at identities. The proof also gives an equivalence of the corresponding displays of maps along $B$ and $A$ over $T$, since at every horizontal simplex of $T$ the vertical fiber calculation is the same proof with parameter that simplex. Apply the column test. For small $H,D$ one may use the directed classifier and Variance §1 to read this as the transformation comparison for space diagrams. In particular evaluation at $j$ acts on the entire family, without producing a collection of pointwise adjunctions that would still need assembly.

## 2. The cone calculation

Let $A,B,C$ have level $i<h$ over $U$. Put $L=C^B_U$, $D_0=C^A_U$, and $r:L\to D_0$ for precomposition. Let $F:T\to D_0$. Use §1 with parameter $T\times_U C^{\mathrm{op}}$ and the left table

$$
D(t,c,a)=L_C(c,F(t,a)).
$$

Here $L_C$ denotes the joined table of Variance §2, in its relative form. Denote the resulting product by $N_F$. It is small over its base since the products use the small comma fibers, their restrictions and the small entries of $D$. Thus it codes a map $T\times_U B\to Q_C$ by Flat assembly §2. At a vertex above $k$ it is the section table over $J_b=(b\downarrow u_k)$, with projection $p_b$ to $A_k$. This is a pullback identity of tables, with no comparison between colimits of diagrams required.

For a fixed $t,b$ and $z\in C_k$, a cone $\lambda:\mathrm{const}\,z\to F_t p_b$ gives a map

$$
L_C(-,z)\longrightarrow N_F(t,-,b).
$$

Apply $y_C$ to the cone, take its transport action as a map of left tables over $J_b\times C_k^{\mathrm{op}}$, then transpose the section. This map is a vertical equivalence exactly when the cone is limiting, in the sense that for each $c$ composition with it identifies $m_{C_k}(c,z)$ with the vertical space of cones from $c$. The latter is the mapping-space universal property, with a specified cone.

Here are the details of that identification. Fix $c$ and suppress $k$. The vertical space of cones from $c$ is precisely the space of sections of the ordinary source-$c$ arrow family pulled along $F_t p_b$. Map this family to the joined one by $u_c$ of Variance §2. This induces an equivalence of section spaces since it is a vertical equivalence of displays. Its value at $z$ identifies the vertical space of maps from $c$ to $z$ with the joined fiber, by a map homotopic to identity in degree zero. We must compare composition on the ordinary side with action on the joined side over the **whole** diagram.

Over the arrow category of $C$ take as domain the ordinary arrows $g:c\to x$ at the source of $l:x\to y$, and as target the joined fiber at $y$ with first coordinate $c$. Choose triangles for $l\circ g$ and use their squares from $g$ to the diagonal with left edge constant at $c$. Applying $u_c$ to these squares gives lifts in the joined family over $l$ starting at $u_c(g)$. The other lifts use the generic transport for the code of $L_C$, with that same start and base edge $(1_c,l)$. Trivial initial comparison gives a vertical homotopy of the final values over this entire domain. Restrict to $\lambda$ and evaluate with $g$ varying over its full vertical space. The choice of triangles agrees up to homotopy with any composition in the diagram category by Representation §2. Thus the map on fibers really is composition with $\lambda$ under the two equivalences. Both sides of the transposed map are left on $C_k^{\mathrm{op}}$, so the vertex test proves the assertion. In particular a single limiting cone gives a representation including a comparison, without any separate naturality hypothesis in $c$.

## 3. Detecting the actual cell

For $G:T\to L$ use $H_G(t,c,b)=L_C(c,G(t,b))$. Write $m$ for the vertical mapping space in a relative enrichment of Flat assembly §1. There is an equivalence

$$
\Phi:m_{[T,D_0]_U}(rG,F)\longrightarrow\mathrm{Map}_{T\times_U C^{\mathrm{op}}\times_U B}(H_G,N_F).
$$

For $e:rG\to F$ compose on $T\times_U E$ to form

$$
Gq\to Gup\to Fp,\qquad (G\alpha,ep).
$$

Apply $y_C$, act on the decoded tables, then transpose along $q$. This defines $\Phi$ with all vertical parameters. Following it by §1 gives, up to homotopy, just $y_C$ on $e$ followed by action. Indeed restriction at $j$ replaces the first short edge by identity, and the unit triangle comparison applies on the full vertical space. This last map is an equivalence by full faithfulness on arbitrary diagrams (Flat assembly §2) and the transformation comparison of Variance §1 on the product. Thus $\Phi$ is an equivalence.

Two consequences fix the strength of this assertion. First $\Phi(e)$ is a vertical equivalence of tables exactly when every pasted cone at $t,b$ is limiting. Its restriction there is the map of §2, with any difference of triangles removed by a path. Detect the comparison on all vertices of the joint base by leftness. Second, for $a:G'\to G$ the two maps

$$
\Phi(e\circ r a)\simeq \Phi(e)\circ H(a)
$$

are vertically homotopic with $a$ varying on its whole space. Here $H(a)$ is the action after Yoneda. To check this, apply §1 to the common mapping space with source $H_{G'}$. Evaluation at $j$ commutes with precomposition by $H(a)$ by substitution. The unit paths above, and the transport composition and restriction paths of Directed §6, identify both results with the action on $e\circ r a$. The trivial restriction lifts this homotopy with the two prescribed ends, using the boundary of the parameter cylinder. This establishes exactly the compatibility needed for descent. Restriction of $\Phi$ itself to a new parameter agrees up to the triangle comparison with its formula there, literally when using the same generic triangles and transport.

## 4. Descent, stability and comparison of choices

In $D_0$ select the vertices $F$ over $k$ such that **for each** $b$ of $B_k$ the diagram $F p_b$ has a limit. By §2 and the converse below this is the eligible subcategory. To avoid assuming invariance across the fibers of $K$, first take the full restriction on the predicate that $N_F(-,b)$ be representable for all $b$ in that fiber. It is invariant along vertical edges. Given such an edge, lift its base edge in $B_0$ with any prescribed final object, using the Kan fibration to $K$. The simultaneous edge is sent by the classified product to an edge in $Q_C$, and the representable predicate is invariant there by Flat assembly §2. Reverse the test by lifting with initial object fixed. Hence the full restriction $M\to D_0$ is a relative category by the same component and matching argument. Write $i_M$ for its inclusion.

In fact these vertex predicates agree. For the converse fix an invertible comparison $L_C(-,z)\to N_F(-,b)$ of left tables, meaning a vertical equivalence. Its transpose is a table map over $J_b\times C_k^{\mathrm{op}}$ out of the constant-in-$J_b$ representable. Full faithfulness on $J_b$-diagrams and the transformation comparison give a cone whose action is this transpose up to a vertical path. Transposition carries the path to one between maps of presheaves. Section 2 now proves that the cone is limiting. There is no condition on the limits of other diagrams of this shape.

Apply the full image and trivial path display of Flat assembly §2 over $M\times_U B$ to the product for $i_M$. This gives

$$
R:M\to L,\qquad \beta:H_R\to N_{i_M}
$$

with $\beta$ a vertical equivalence over all variables, using the action of the representing isomorphism. Lift $\beta$ through $\Phi$ up to a vertical path, yielding $\epsilon:rR\to i_M$. By §3 the cones of this very cell are limiting. For every $P:X\to M$ over $U$ and $G:X\to L$, composition gives an equivalence

$$
m_{[X,L]_U}(G,RP)\longrightarrow m_{[X,D_0]_U}(rG,i_M P),\qquad a\longmapsto(\epsilon P)\circ r a .
$$

Indeed after $\Phi$ this is homotopic to $a\mapsto(\beta P)\circ H(a)$ by the pulled path and §3. The latter is an equivalence by full faithfulness on diagrams, transformation comparison and the vertical inverse of $\beta P$. Two out of three proves the claim. Testing each horizontal simplex of $L\times_U M$ gives the internal equivalence of the ordinary hom displays there by the column test of Representation §2. The same proof works for any specified cell with limiting cones. When all diagrams qualify, one obtains the right adjoint, including its counit. Reversing $A,B,u$ gives the orientation of Synthetic Category Theory I, 13.1.8.

Conversely, on eligible inputs a cell satisfying the universal comparison is pointwise. In the diagram categories compare it to the constructed pair by taking preimages of the two cells under the two universal comparisons. The resulting arrows have composites equal to identities in the homotopy category by associativity and injectivity on classes. They are equivalences. One comparison identifies the cells up to path after composition. By §3 the corresponding table map is therefore invertible up to vertical homotopy, giving limiting cones. Only the comparisons in the given diagram categories are needed here. For a vertex this uses ordinary tests against all functors at that vertex. Without eligibility there is no such conclusion in this proof.

The space of representing pairs with path is contractible by mapping to the trivial display. The lift through $\Phi$ with path is a contractible homotopy fiber. For the space of solutions retaining just a functor and a universal cell, one can also apply Representation §1 to the joined presheaf of restriction on $L$ for a fixed eligible $F$. Indeed the ordinary fixed-target comparison of Variance §2 and composition give the normalized representing map at a universal cell, an equivalence by left detection. Conversely evaluation at identity recovers such a cell with its path by Yoneda. More explicitly over the vertical object space of $L$ the evaluation from maps of the two joined tables to cells at $rG$ uses the middle identity and has contractible homotopy fibers by Variance §2. This is a comparison over a flat parameter, so the spaces are Kan fibrations over the object space by the product and boundary rules. On the target the joined fiber in horizontal degree zero is precisely the vertical arrow space. Restrict to the components of equivalences on the map side and universal cells on the arrow side. The comparison still has contractible homotopy fibers since a map is universal on evaluation exactly when it is an equivalence by the representing test in Representation §1. Transport and completeness identify these equivalence maps with the representing paths over the same parameter, as in Recovery §5. This proves contractibility with the cell. For a whole fixed diagram use the same argument in the two relative enrichment categories at a sufficient external level, or use it only for small such categories. No assertion about unrelated extra triangle witnesses follows.

All constructions of the product and forward comparisons use the split tables. They commute with flat change and with arbitrary parameter maps for the diagrams. For a uniform choice use the generic flat data of Flat assembly §3 augmented by the third small category $C$ (same simplex test on three tables and one map). Form $M$ and choose $R,\beta,\epsilon$ and the path there once. The eligible predicate commutes with flat change since the fiber data coincide. Thus pulled solutions and witnesses compute by precomposition. The proof of the universal property at the new base applies to all new diagrams, even when they are not restrictions. The classes of the generic data and presheaves require level $i+1$, all input categories, individual powers and comma products are small at $i$, and arbitrary test parameters obey the ambient bound of Soundness. The external metatheory supplies choice. No classifying code for a joined table on the large category of presheaves was needed.

## 5. Terminal cones with both variables free

Synthetic Category Theory I, Definition 7.1.1, uses terminality in a slice. The limit input in the Rzk comparison likewise retains the cone and the finality proof. We verify this reading even for the **moving** comma shape. The following argument also works with an arbitrary display of shapes $J\to S$ and a diagram $f:J\to C$ over the flat base. Use $C$ pulled back to $S$, relative arrows over $S$, and the diagram type $C^J$ in this slice. The latter is Segal over $S$. Indeed the relative spine lifting problem transposes to the spine problem for $C$ with the parameter mono pulled back along $J$, still a mono. Display formation uses that $J$ is a display.

For $x:C$ in this context put $P_f(x)=M_{C^J}(\mathrm{const}\,x,f)$. This family is right relative to $S$ by the dual of Sections §2, pulled back along the constant diagram. Given $\lambda:P_f(z)$ the map

$$
M_C(x,z)\to P_f(x),\qquad a\mapsto\lambda\circ\mathrm{const}\,a
$$

is its reverse transport from $\lambda$ up to path. Indeed a composition triangle forms the square into the final arrow $\lambda$ with target side constant. Compare with any chosen lift by trivial final comparison. By the dual path fiber calculation of Applications §1, equivalence of this map over $x$ is exactly finality of $(z,\lambda)$ in $\sum_x P_f(x)$, including contractibility for every competing cone. For a single diagram over a point the two right displays on $C$ admit vertex detection. Thus terminality is equivalent to the mapping-space hypothesis used in §2. This also works starting from terminality defined on vertical hom spaces since the incoming representable in the cone category is right and hence detected at vertices (the total is Segal by the right test over a Segal base).

More explicitly, Definitions 2.1.8–9 and 4.3.7 of that draft (PDF 66 and 124) make the source test an equivalence of the projection from the slice into the proposed terminal object. For the fixed diagram in a complete category the cone total $Z$ above is the strict pullback of the endpoint map of the diagram category along $x\mapsto(\mathrm{const}\,x,f)$. The incoming slice at $l=(z,\lambda)$ is likewise the strict pullback of the endpoint map of $Z$ along $w\mapsto(w,l)$. These compute the required pullbacks since endpoint restriction of a complete object is a fibration in the cartesian complete Segal structure. All the objects are complete. The slice projection is a right display. If it is a categorical equivalence it is a vertical equivalence by detection between complete objects, hence trivial as a display and each vertical fiber is contractible. Conversely if the vertical hom spaces into $l$ are contractible then the projection is an equivalence by right detection applied over $Z$ against the identity display. This establishes both implications for the actual source test without imposing an extra cone hypothesis.

Now take $S=M\times_U B$, $J=S\times_B E$ and $f=F p$ for the tautological eligible diagram. Use $z=R(F)b$ and $\lambda$ the cone of $\epsilon$ on this pullback. To prove the displayed equivalence one cannot use right detection on $x$ to discard the moving parameters in $S$. Instead test every $\sigma:T\to S$ with $x:T\to C$ and write $J_T=T\times_S J$. On vertical spaces of sections the source is the space of transformations from $x$ to $z\sigma$ on $T$, and the target that of cones from the pullback of $x$ to the restricted $f$ on $J_T$. Apply Yoneda and the action comparison to both. By full faithfulness on both diagram categories these are equivalences. On the target transpose the maps of left tables on $J_T\times_U C^{\mathrm{op}}$ by the product adjunction of §1. The resulting comparison over $T\times_U C^{\mathrm{op}}$ is postcomposition from maps into $L_C(-,z\sigma)$ to maps into the pullback of $N_{i_M}$, with common domain $L_C(-,x)$. The postcomposing map is exactly the restriction of $\Phi(\epsilon)$ up to the triangle and action paths. This follows by acting on the composition defining the displayed map, using Directed §6 and transposing precomposition by a pulled map. It is an equivalence by §4. Thus the section comparison is an equivalence. Taking the horizontal simplices of the total parameter including $x$ proves the required column assertion. The dual path fiber proof now supplies a term of finality in the whole context.

In particular, when all $F$ qualify this constructs the ordinary family of final cones indexed by $F,b$ in this model. Its legs are the chosen composites of the pointwise arrows with $\epsilon$. At the identity arrow the unit comparison gives a path to $\epsilon$ over all $F,a$. The apex projection computes by pairing. The last two statements have different equality strengths. For a partial solution only the eligible binder is justified.

**Recovering a supplied family and its counit.** Conversely suppose a family of final cones is already given over $T\times_U B$ with apex $G$ and legs $\lambda:Gq\to Fp$ on $T\times_U E$. Its identity leg is $e=\lambda j$. Restriction

$$
m_{[T\times_U E,C]_U}(Gq,Fp)\longrightarrow m_{[T\times_U A,C]_U}(Gu,F)
$$

along $j$ is an equivalence. Indeed apply Yoneda and action to both sides with $C^{\mathrm{op}}$ included on the table side. Both vertical comparisons are equivalences by full faithfulness and the action theorem, the square commutes by restriction, and the bottom comparison is §1. Thus the unit path on restriction identifies $\lambda$ with $(ep)\circ G\alpha$ up to a vertical path on the **whole** comma, since the two legs have the same class after restriction. One may retain this path with its comparison to the unit path by taking a homotopy preimage on path spaces (an equivalence of Kan spaces induces equivalences of fixed-end path spaces by the path-object fibration and homotopy pullback). Hence $e$ passes §3 and induces the universal equivalence. In particular two such coherent families give equivalent solutions by the comparisons in §4, respecting the identity legs up to path. This proves the implication at the size and completeness hypotheses here independently of how a library constructs the family. A replacement leg already connected to the chosen one by a path in the cone family, as in the Rzk construction, gives the same conclusion by restriction of that path.

## 6. Comma pasting

For $v:X\to B$ of small relative categories set $E_v=v\downarrow u$ with projections $q_v,p_v$ and arrow $\alpha_v$. A pointwise cell $e:rG\to F$ yields the pasted cell $(e p_v)\circ G\alpha_v$ for restriction along $q_v$ with proposed extension $Gv$. Work in each vertex fiber and fix $x$. Let $J=x\downarrow q_v$ and $I_x=vx\downarrow u$. Write a datum of $J$ as $t:x\to y$ and $s:vy\to ua$. There is an inclusion $d:I_x\to J$ using $1_x$. Compose $vt,s$ by a triangle over all $J$ to define $m:J\to I_x$. Choose the triangle degenerate on the subobject $d$ by the relative spine lifting property. Thus $md=1$. There is a transformation $dm\to 1_J$ over $A$. In the $t$ coordinate use minimum contraction from $1_x$ to $t$. In the $s$ coordinate take the square with rows the diagonal and $s$, with source side $vt$ and target side identity, by the monotone map to the triangle taking successive rows to $(0,2)$ and $(1,2)$. The common $y$ coordinate agrees exactly. These are transformations of the entire diagrams.

Restriction along $d$ gives an equivalence of vertical spaces of cones from each $c$ on the diagram via $A$. Indeed precomposition with $m$ is an inverse. To compare the other composite, use the transformation just built. The cone targets and sources are constant along it. More explicitly identify the cones with sections of the ordinary left arrow family as in §2. The two lifts obtained by evaluating the section on the transformation and constantly at its start agree initially. The initial lifting argument with the vertical space of sections as parameter, as in §1, compares the final sections vertically. Thus this inverse works on spaces. The cone of the pasted cell restricts along $d$ to the original cone at $vx$ up to the unit and triangle paths. Restriction also commutes up to those paths with inserting any map from the test apex. Two out of three proves its limit property. Section 4 gives the entire universal comparison for the paste. All steps apply to extra diagram parameters by the vertex criterion. No assertion of stability under arbitrary squares or strict agreement with a freshly chosen solution is involved.

Applying a functor preserving the specific cones also produces a pointwise solution by the specified-cell test. Under the all-shapes hypotheses of Corollary 13.1.10 the comparison to the new right adjoint is the transpose of the image counit. It is invertible by the two universal comparisons in §4 applied to the image solution and the new solution, with the original diagram variable as parameter. This identifies the mate, not merely its endpoints.
