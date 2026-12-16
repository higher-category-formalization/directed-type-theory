---
type: research-note
title: "From cocartesian families to category codes, marked sections and operadic envelopes"
---

[Cat_infty universe](../index.md) · [Unified synthesis and dependency guide](index.md) · Next → [dependency-map](dependency-map.md)

**Key chapters**  [cocart](../00-specification/cocart.md) · [classifier](../00-specification/classifier.md) · [gateways](../00-specification/gateways.md) · [cocartesian-reflection](../01-cocart-reflection/cocartesian-reflection.md) · [direct-classifier](../02-cat-classifier/direct-classifier.md) · [marked-straightening](../03-marked-straightening/marked-straightening.md) · [split-extraction](../03-marked-straightening/split-extraction.md) · [fiberwise-colimits](../04-gateways/fiberwise-colimits.md) · [inert-envelope](../04-gateways/inert-envelope.md) · [small-base-sections](../04-gateways/small-base-sections.md) · [dependency-map](dependency-map.md)

# From cocartesian families to category codes, marked sections and operadic envelopes

## 1. Composite theorem

A family of categories on a space presheaf carries two sorts of information. Its transports say how objects vary. Its vertical arrows say how to compare a transported object with another possible endpoint. We retain both in a classifier built on simplicial spaces. A useful consequence concerns a category of inert-preserving maps. One can compute its colimits on the original input and present it by maps between full category codes. We give an exact test for when this second presentation still computes those colimits by evaluation.

This is a paper synthesis on specification d0a4379b7c9c3d7f. Papers 01 through 17 are proof appendices, cited by their local letters. Frozen Phase III C1 is 8c97f8ab716bc372. The archived Tiny and Transfer comparisons are used on their own domains. The ledger in Section 8 assigns hypotheses to the intermediate results as well as the composite.

**Assumption tags throughout, including proofs and examples. External choice** allows classical spaces and small presentations, with model replacements in V and external generic choices in split applications. There is no internal choice principle or selection of pointwise universal witnesses. **Vertex detection** uses only the reductions proved for each indicated test. **Strict pullbacks** are absent. All mapping fibers, limits and substitutions retain their paths. Literal table operations occur only in Section 6 and its application. **Universe hierarchy / resizing** uses nested strongly inaccessible heights, bottom-small sites and finite shapes, stage fibers at $i$, classifier and generic total at $i+1$, contexts in $j\ge i+1$ and room above for collections. A code for the classifier as a type uses the universe at $i+2$. Raise bounds for larger inputs as specified below. No resizing.

**Setting.** Chains mean space presheaves on nonempty finite ordinals, presented if desired by bisimplicial sets with the second direction presenting spaces. In ambient mode use space presheaves on a bottom-small full site of finite posets with least elements containing all Boolean cubes, with all monotone maps. Put $D(P)(S)=\mathrm{Hom}(S,P)$ and write $NP$ for the chain nerve of a poset. Let $F_n$ stand for $J_n=N[n]$ on chains or $D_n=D([n])$ in ambient mode, and $I=F_1$. Write

$$
(TX)_n=\mathrm{Map}(D_n,X),\qquad (EQ)(S)=\mathrm{Map}(NS,Q),\qquad R_X Q=X\times_{ETX} EQ
$$

where $Q$ in the last expression lies over $TX$. Relative locality of $p:Y\to X$ means $Y\to R_X TY$ is invertible. Relative smallness means small homotopy fibers at every stage, allowing a large base.

An iso-inner map has invertible restriction on lifts of every prescribed triangle to the two consecutive edges, with arbitrary parameters. In addition the vertical diagram space at every $K\to X$ with degrees given by lifts on $K\times F_n$ constant in the base along $F_n$ is complete Segal. A universal edge has invertible restriction on lifts of each triangle to edges $01,02$ with that first edge fixed, stably under every substitution. Write $C_p$ for the subobject of universal lines. A weak family is iso-inner with projection and source giving an equivalence $C_p\to X^I\times_X Y$. Use weak families on chains and relatively local weak families in ambient mode for $\mathrm{Cocart}_i(X)$, always relatively $i$-small. Maps preserve universal edges. Write $\mathcal F_X^c(p,q)$ for the full category on these maps in the vertical category of maps over $X$. Thus transformations over $X$ are unrestricted.

**Theorem.** With these conventions the following constructions compose.

1. Restriction and $R_X$ are indexed inverses on the stated categories and compare their full transformation categories over every ambient $X$. On weak families alone this is a reflection. Automatic relative locality for all weak families holds exactly on sites consisting of lattices.
2. There is a complete Segal pair $\mathcal U'_i\to V_i=\mathrm{Cat}'_i$ on chains with relatively $i$-small cocartesian projection, and the local pair obtained by $E$ in ambient mode. Write $V$ for the appropriate base. Pullback and ordinal transport give, naturally in $X$ and all ordinal operators,

$$
\mathrm{Map}(X\times F_n,V)\simeq\mathrm{Cocart}_i(X\times F_n)^{\simeq}\simeq\mathrm{Fun}([n],\mathrm{Cocart}_i(X))^{\simeq}.
$$

   The second comparison holds before taking cores. The edge fiber for $p,q^{[r]}$, with the vertical power of the target, gives $\mathcal F_X^c(p,q)_r$. Transposition by a right adjoint to interval power presents the same ambient pair when every site product with the interval retracts off a site object.
3. For an edge mark $M$ consisting of components and containing identities, require universal lifts only above $M$, still against **every** continuation. Keep iso-innerness and ambient relative locality. The resulting partial families transfer with their designated edges and full transformation categories. There is a relative core classifier for induced marks. Preservation is a condition on the whole map, tested via the full codes of its marked restrictions. Section 4 gives the exact lifting, observation, promotion and Chevalley tests.
4. For a fully classified family and a coherent small diagram of sections preserving any base mark, vertex colimits preserved by every transport assemble to a colimit detected by evaluation and stable by marked substitution. The same holds in unrestricted sections. Small colimits in $\mathrm{Cocart}_i(X)$ itself exist and are computed on vertices. Section 5 separates this from compactness, accessibility and the additional topos tests.
5. Over the complete nerve $B$ of a small skeleton of finite pointed sets with inert mark, any partial $p:A\to B$ has a fully classified envelope $q:W(A)\to B$. Its Segal equivalences characterize the tuple and operation axioms on $A$. Identity pairs recover the marked input. For any fully cocartesian $Z\to B$ at a common or raised bound there are equivalences

$$
\Gamma_{W(A)}^{L_q}(q^*Z)\simeq\mathrm{Fun}_B^c(W(A),Z)\simeq\mathrm{Fun}_B^{\mathrm{inert}}(A,Z)\simeq\Gamma_A^{L_p}(p^*Z).
$$

   Here $\Gamma^L$ is the full category of sections carrying $L$ to universal edges, $L_p$ consists of universal edges over inert maps and $L_q$ consists of all universal edges. Allow a raised common classification level. For a diagram satisfying part 4 on the right, evaluation of its extended colimit at $(x,a)$ computes the vertex colimit there **if and only if** active transport $a_!$ preserves the given colimit at $x$. This last assertion uses the comparison cone itself. Section 5 proves it and gives a small-base presentability consequence.
6. In the specified split presentations the codes restrict ordinary displays and admit a chosen generic fixed lift. Conditional on a certified polarized deduction, matching assignments and all observation tests, these data can be used in the frozen extraction theorem with $h\ge\mathrm{max}(n+1,p)$ in the notation of Section 6. This is a separate implication from semantic representability.

## 2. Why the family condition suffices

**Comparison of slices (L1 through L4, R1 through R7, N1 through N4).** Initial segments embed $[n]$ into the $n$-cube with retraction by cardinality. Hence evaluation against $D_n$ preserves colimits as a retract of representable evaluation, and limits by mapping. On site representables $T$ gives $NS$. Density gives $T\dashv E$ and $TD_n=J_n$ gives $TE\simeq 1$. Taking fibers over structure maps gives

$$
\mathrm{Map}_X(Y,R_X Q)\simeq\mathrm{Map}_{TX}(TY,Q).
$$

Pullback pasting compares $g^*R_X$ with $R_{X'}(Tg)^*$ for every $g:X'\to X$. On strings these are the comparisons of the same limit cones, hence coherent. Sections over a bottom-small test are limits of the stage fibers over its elements. This checks the relative bounds in both directions.

The internal simpliciality test is extension of sections across all inverse images of the union of the two coordinate comparisons in $I^2$. Restriction to chains inverts that inclusion, so reconstruction passes. Conversely test the relative unit on $D(P)$ over any base diagram. For incomparable elements take the two characteristic bits of their principal upper sets. Each comparison and their intersection is represented in the sense of $D$ by a smaller full subposet. Pass to the union by pullback of section spaces and extend on both sides. Induction ends with chains by the counit and the empty test by initiality. In particular the unit passes on every representable. The argument concerns moving contexts. For a local base the unit reduces to locality of the total, whereas the identity on an arbitrary base always has invertible relative unit.

For iso-inner maps projection and source on $C_p$ is mono. Over the triangle repeating the end of $u$, a lift $e:x\to y$ that passes represents arrows over $u$ from $x$ by vertical arrows from $y$, by comparing the inner and outer restrictions. Two such representatives compare by a contractible space of arrows with their laws. The reverse comparison and uniqueness make them invertible, and vertical completeness identifies these with paths of representatives. This works for the whole parameter. Over an identity the mark is exactly vertical equivalence.

Here are the reductions used to pass between ordinary and generalized tests. The two-edge test with parameters gives all spines by L3's retraction of each last-edge attachment from a product with the two-edge test. On chains R2 also upgrades ordinary relative spines by triangulating the prism with an interval, iterating and retracting each ordinal from a cube. Over poset nerves the pulled total is complete Segal once the vertex fibers are complete, since all equivalences project to identities. On these totals the square formula for maps from $f:a\to b$ to $g:c\to d$ is

$$
\mathrm{Map}(a,c)\times_{\mathrm{Map}(a,d)}\mathrm{Map}(b,d).
$$

The two triangles share the diagonal including its path. Use this formula also over the projected square. For precomposition with a transformation universal at each vertex, the two end comparisons and the diagonal comparison are equivalences by the ordinary triangle tests, the diagonal using a mixed continuation. For a string iterate over adjacent squares. Resolving a parameter by simplices proves the generalized test. In the same formula, for two eligible starts and chosen universal rows, a prescribed source leg and base square leave a contractible space of target legs with their comparison, by the first row's universal property. Spines and monicity now identify the universal lifts over the entire full restriction to eligible starts (R3, Y1). This proof uses every outgoing triangle in the original base.

Thus restriction of a weak family passes on chains by the common ordinary probes, and its ordinary mark agrees by uniqueness. For reconstruction transpose each prescribed problem, including every substitution, by the slice formula and preservation of products and shape colimits. This supplies universal lifts and detects the mark on vertices. In each degree the same formula on $Y\times D_r$ compares maps into a reconstructed target. Preservation in both directions follows on vertex functors by the mark calculation. Composition uses the same diagonal parameter on both sides. Hence even for weak $p$,

$$
\mathcal F_X^c(p,R_X q)\simeq\mathcal F_{TX}^c(Tp,q).
$$

The reflective subcategory is maximal among replete ones containing the reconstructed objects on which $T$ is fully faithful, since full faithfulness would reflect invertibility of the unit. Even an independent nonlocal parameter $K$ is allowed, by the same calculation with $TK$. There is no need to invert the unit of $K$.

**Sharp boundary.** In the lattice case L3 proves the unit for inner maps by splitting $[n]\times[1]$ between consecutive monotone cuts. To split a band at a cut $b$, use the graph of $2z$ for the bit $z$ and retract the three positions of a triangle to $\mathrm{min}(z,b),b,\mathrm{max}(z,b)$. Adjacent positions lie in a single subband. Adjoining the full triangle over the union leaves the spine restriction invertible by pullback, so this retraction proves extension across the union. Adjacent cuts give chains, and induction on cube factors followed by the downset embedding split by join gives every finite lattice test.

For a site object lacking a top, N1 excludes a joint occurrence of two incomparable new maxima over two different base vertices. With a top but a missing join it excludes additionally the two specified lower values below the two minimal upper bounds. All chains and each single base fiber survive. N2 clips triangle times into an adjacent pair preserving the forbidden pattern if it occurred. N3 uses the fact that a distinguished value at the end of a transport was already present at the start, so a forbidden pattern in a universal filler would already occur on the diagonal. Thus the subfamily is weak, yet the excluded site diagram belongs to its reconstruction. No map back restricting to identity exists, since the composite into the full poset presheaf would be identity on every vertex and hence everywhere. This failure occurs over a local categorical base with local categorical vertex fibers. Adjoining a two-branch poset with bottom to cubes, with or without all its interval products, gives failures with and without the additional power adjoint respectively.

## 3. The direct pair and its transport

**Representability (I1 through I4, D1).** On chains write $Y(p)$ for the total of a family $p$ and put

$$
(V_i)_m=\mathrm{Cocart}_i(J_m)^{\simeq},\qquad (\mathcal U'_i)_m=\sum_{p\in (V_i)_m}Y(p)_m(\mathrm{id}_{[m]}).
$$

Use small diagrams on the labels of $J_m$. An operator restricts the diagram and carries the element to its restriction at the new label. Composition uses the actual diagram comparisons, including the action of equivalences in the sum. Pullback to a simplex therefore recovers the named family in every degree. By presheaf density and slice descent, a compatible system of totals on simplices glues by colimit with cartesian comparison squares (HTT 5.1.5.3 and 6.1.3.9(4) with 6.1.3.10). Relative size and spines are detected there. A lift over an edge agrees with the one from each triangle by uniqueness on the edge, so passes all continuations. Section 2 gives coherent existence. Marks agree on overlaps and preserving maps descend by the same edge tests. This proves descent of the categories and, on cores, classification by actual pullback, including for the universal projection. Explicitly the small labels and each fixed small diagram fit at $i$, their collection at $i+1$. Increasing $i$ just retains each diagram, giving a cartesian comparison of decoders. No restriction on sizes of all representatives of one equivalence class is used.

**Diagram comparison (P1 through P6, D2).** For a finite poset $P$ and a diagram $F$ in the external category $\mathcal K_i$ of small complete Segal spaces, over $\sigma:[r]\to P$ take as total the space of maps of diagrams from the prefixes $k\mapsto J_k$ to $\sigma^*F$. Operators act by restriction and the induced maps on prefixes, also at repeated indices. Appending the last prefix adds an extension from $J_{r-1}$ to $J_r$ in $F(\sigma r)$ of the previous prefix transported there. Indeed the prefix diagram is obtained by repeating the penultimate term and pushing out at the last term along this inclusion. By Segal this adds just the last arrow. Over $u:b\to c$ the arrow from $x$ to $y$ is therefore

$$
a:F(u)x\to y,\qquad (e,a)\longmapsto e\circ F(v)a
$$

for a following arrow over $v$. Precomposition is invertible on every required fiber exactly when $a$ is an equivalence, by testing $v=1$ for necessity. The identities supply the universal lifts. Maps of diagrams preserve this test.

Conversely take the full category of sections preserving all edges on the upper set of each $b$, restricting along inclusions. Evaluation at $b$ is invertible. Lift the transformation from constant $b$ to the inclusion of its upper set with the whole input diagram as parameter. Cancellation in its squares gives a preserving section. Each such section already provides this lift from its value at $b$, so uniqueness gives both comparisons. Applied to the prefix total, the cones $F(b)\to F(t)$ for $b\le t$ give the inverse on diagrams, compatibly on strings by the transformation between the two projections of the poset of pairs.

For the inverse on totals use the full grid of pairs $(k,t)$ with $\sigma k\le t$, ordered coordinatewise. A grid diagram over $t$ must be universal at fixed $k$. Restriction to $(k,\sigma k)$ is invertible by lifting $\sigma k\to t$ from the given simplex and comparing with the contraction of any existing grid. Restriction to rectangles $[k]\times P_{\ge\sigma k}$ gives the prefix diagram of sections, since the restrictions to each earlier prefix over each later upper set agree. Both resulting simplicial objects are Segal by the diagonal comparison and the prefix calculation. On objects the rectangle map just reads a section. On arrows it reads a vertical arrow after transport, and the triangle through $(0,\sigma 1)$ identifies its precomposition with the diagonal, an equivalence of spaces by universality. Thus the rectangle map is invertible. This argument requires no assertion that the rectangles cover the grid nerve. All shapes restrict on strings of poset maps and ordinal operators, so the inverse comparisons are indexed.

Apply this result to $[m]\times[n]$, curry, and use the inverse in the first direction. Resolve arbitrary $X$ by its simplices times $J_n$ and use descent on both sides, since $\mathrm{Fun}([n],-)$ preserves limits. This discharges I4. Over a second-direction arrow the transformation from the starting diagram held constant to the given diagram has identity lift components in the prefix formula. Thus end evaluation of the lift starting with the **whole first family** is the preserving map in the comparison. Uniqueness on this parameter identifies the comparison after descent. In ambient mode apply Section 2 before and after this equivalence. Pullback of $E\mathcal U'_i$ along an ambient code is exactly reconstruction by pasting the unit square.

**Completeness and transformations (D3 through D6, T1).** For every $X$, $V^X$ tested on the ordinals is the complete Segal nerve of $\mathrm{Cocart}_i(X)$. This proves the internal spine and inverse tests by mapping out of arbitrary parameters, including the two separate inverse laws whose choices are contractible at equivalences. At the point the base presents $\mathcal K_i$. The total is complete Segal by relative spines and vertical completeness over a complete base, since equivalences in the base deform to identities. Transport over a functor is that functor on diagrams by the preceding identity lifts. This identifies directed univalence on the actual map.

For $q:Z\to X$ use $q^{[r]}$ with total $X\times_{X^{F_r}}Z^{F_r}$ along constant diagrams. Adding $F_r$ to the parameter proves the family tests and gives universal lifts componentwise. Uniqueness and vertex detection give the converse. Sections on a small test have size $i$ by the small limit calculation. Thus the classifier edge from $p$ to this code is degree $r$ of the full preserving mapping category by currying. Composition uses the diagonal of $F_r$. A path in the original edge fiber compares maps by equivalence. A general transformation uses this varying target. Over a point the arrow between the two functors from the terminal category to $[1]$ already distinguishes the two assertions.

**Exact contribution of tininess (T2 through T5, 08).** The functor $F=(-)^I$ in ambient mode has a right adjoint exactly if each $S\times[1]$ retracts off a site object. The retract makes the power preserve colimits stagewise, so density supplies the adjoint. Conversely preservation forces the identity of the product probe to factor through a representable in its density presentation by taking components. Discreteness gives an actual retract. On chains the square cannot retract off an ordinal, by incomparability. No such adjoint entered descent or the grid proof.

For the powered recipe let $F_a=(-)^{I^a}$ with right adjoint $R_a$, $a=1,2$, and $U_i$ the ordinary ambient universe. A predicate $M\to F_a U_i$ transposes to $U_i\times_{R_a F_a U_i}R_a M$. Mapping over a code tests $M$ on the **whole powered context** by adjunction. Impose internal simpliciality and vertical completeness unpowered. Transpose innerness and closure under composition on sorted squares and repeated-end lift contractibility on lines. Sorting by maximum and minimum retracts the square onto the ordinal triangle. Repeated-end representatives at all starts plus composition imply universality. Extend a first representative by a second one, then use the second and the diagonal to identify both sides of the missing precomposition comparison with the same vertical mapping space. Associativity identifies the maps. Conversely full universality supplies representation and composition, and monicity gives local uniqueness. Section 2 upgrades the ordinary tests after relative locality. This proves equality of the decoded predicates as subobjects over $U_i$, hence $\mathrm{Cat}_i\simeq E\mathrm{Cat}'_i$ with the same universal family. Powered representables are bottom-small, so section limits keep the proof fibers at $i$. Neither ordinary universes across modes nor chosen codes are identified.

## 4. Designated edges and coherent choices

**Partial classification and change of base (Z1 through Z3, Y1 through Y2, A1 through A2, G1 through G3).** For $p:A\to B$ partial over $M$, let $L_p$ denote the universal edges above $M$. For $b:D\to B$ and $N\subseteq b_1^*M$ a mark, with $\pi:b^*A\to A$, one has

$$
L_{b^*p}=\pi_1^*L_p\cap (b^*p)_1^*N.
$$

Every old lift there passes the new triangles and exhausts the new universal lifts by monicity. Section 2 applies to the full restriction of starts over $M$, allowing unmarked transverse edges. Hence the comparison is indexed in both modes and the full map categories compare degreewise. On chains take over a simplex of $B$ the core of partial families with its induced mark. Descent in Section 3 works on designated edges because each such edge and every triangle beginning with it are included in the resolution. This gives the relative core classifier at relative level $i+1$, reconstructed by $R_B$ in ambient mode. A smaller mark forgets requirements. The full code locus requires the repeated-end and composition tests at **all** starts. Relative Segalness of partial codes can fail. Over the triangle with identities marked, posets with a single object per degree, no adjacent arrows between degrees and optionally a long arrow agree on the spine.

Let $j:B[M]\to B$ retain simplices all of whose edges belong to $M$ (all edge restrictions of a probe in ambient mode). For two partial families let $H$ be the plain relative object of maps. On the restriction let $P$ be the pullback of $V^I$ along the two endpoint codes. Ordinary testing on each parameter over $B$ identifies the moving preserving problem with

$$
H\times_{\Pi_j j^*H}\Pi_j P .
$$

Indeed the new marked input is exactly the universal mark on the induced restriction. The restricted map factors through $P$ by the transport calculation precisely when it passes. Adjunction of pullback and $\Pi_j$ proves the formula. For transformations use the plain problem with the additional ordinal and the vertical target power on the restriction. This retains action on every unmarked arrow. Just the restricted code loses that action. Nor does it ensure eligibility before restriction. In the poset $a<b<d$, $a<c<d$ with degrees $0,1,2,2$ respectively for $a,b,c,d$, the successive end representatives reach $b,d$ but the long representative reaches $c$. There is no $b\to c$. The first edge alone misses precisely this continuation.

**Chevalley and the mate (G4 through G5).** On a complete Segal base, take the full subcategories of arrows of $A$ over $M$ and of starts over $M$. Projection and source $r$ admits a left adjoint with invertible unit exactly for partial families, given iso-innerness. For a universal row $e$ the map from squares to maps between starts is invertible against any row $g$ in this restriction. Its fiber over the base square and source leg is the missing target leg with its law by the square formula. Conversely $g=1_z$ recovers every continuation ending at $z$, even an unmarked one. Inverting $r$ on universal rows therefore supplies the adjoint, and an adjoint with that unit supplies such rows by its mapping equivalence. In a square over a marked $b$ with total map $G$, the mate has target leg $(bu)_!Gx\to G(u_!x)$ obtained by factoring the image lift through the new lift. Invertibility exactly detects preservation. For raw bases the repeated-end triangle gives the same factor and its law. Pasting follows from uniqueness with the law, including the pullback case.

**Three observation problems (Z2 through Z5, A3 through A4).** Over $B$ moving testing gives the displayed relative map problem, while fixed tests see only vertical equivalences. For an independent parameter with the base held fixed, fixed tests give the whole preserving mapping category. Moving tests additionally force every parameter edge to act by equivalences, by pairing it with identities. Conversely a mixed edge factors through this vertical equivalence and a preserved edge, which suffices by the triangle test.

For a marked line with prescribed start and the full interval as domain test, the fixed lift is contractible. Moving passage requires that the start carry all parameter edges to $L_p$ and that all sides and the diagonal of each projected square be in $M$. These conditions are necessary by evaluation and sufficient by composition on one triangle and cancellation on the other, in the pulled square where every edge is marked. The source alone suffices uniformly exactly when the projected implication holds for every square, as the identity family shows. On complete bases this means composition closure and $u,vu\in M$ implying $v\in M$, by inserting identities. Inert maps satisfy both by counting preimages of nonbase elements. With a prescribed end retain also the path fiber from the transported start.

**Promotion (Y1 through Y5, Transfer M1 through M7, C1 through C7 and P1 through P14).** For matched problems with plain object $H$ and translated object $H'$ over $TS$, preservation of the common degree-zero or degree-one evaluation test gives

$$
H^r\simeq H\times_{R_SH'}R_S((H')^r)
$$

for either observation tag $r$. Include boundaries, overlap paths and observer comparisons. The plain mate is invertible for relatively local body by transposition on domain and boundary. In general require contractible plain refinements over all passing translated answers for equivalence, or the requested refinement for one assignment. Changed predicates require passage of the corresponding universal evaluation. When every edge is universal the initial comparison holds, equivalently the fibers are groupoids. This recovers the positive classifier and its transport in Transfer C with its separate endpoint, cartesian and unit tests.

For terminal objects in a supplied cocartesian family of competitors, restrict fully to eligible vertices. Choices there are contractible by completeness, and arrows into the terminal target compare to maps from the transported source, also contractible. Relative spines give a section. Its edges are universal precisely where transport preserves terminality. Likewise for a coherent presheaf of competitors retain its representation equivalence, so full faithfulness of Yoneda gives a subterminal space of representatives with their comparisons. Changing competitors requires the actual mate on the new test. Universal arrows, relative extensions and cones keep all their legs and base identifications. An isolated list of fiber properties gives no action on competitors.

In general take the whole solution including laws and observations. For a mono terminal image suffices, by image factorization. Test by effective coverage, for example all representables and components. The endpoints alone miss the edge of $J_1$. For proof-relevant data require a section, equivalently compatible descent on all iterated intersections of an effective cover. Over the classifying space of a group of order two, prescribing paths from the variable point to the base point gives terminal image but a section would contract its nontrivial fundamental group. For Transfer P take a common input level $k$ containing the sites, contexts and data, at least $i+1$ for classifier input, with groupoid universe and presheaf calculations at $k+1$ and bookkeeping at $k+2$. Direct small problems stay at their actual bounds.

## 5. The two gateways and their composite

### 5.1. Colimits of marked sections (H1 through H6)

Let $A\to X$ now be fully classified and let $K$ be an $i$-small simplicial space. A coherent diagram of sections corresponds to a section $D$ of the vertical diagram family $X\times_{X^K} A^K$. Section 3's power argument works with $K$ by the same parameter test and smallness calculation. Its transports are postcomposition, its universal arrows are detected on components, and the constant diagram operation $d$ preserves them. Thus over $u:s\to t$ the data include a vertical transformation $\alpha_u:u_!D_s\to D_t$, invertible over marked edges for a diagram of marked sections.

Form the object of vertical cones $\lambda:D\to dc$ with variable apex, by pulling the vertical arrow object back along the given diagram and $d$. This object has relative spines and complete vertex fibers, by limits on each simplex. Assume colimits of $D_s$ exist and every $u_!$ preserves the source colimit. For a colimit cone $\lambda_s$ with apex $c_s$ and **any** cone $\mu_t$ with apex $y$ in the target, arrows of cones over $u$ are the homotopy fiber of

$$
\mathrm{Map}_{A_t}(u_!c_s,y)\longrightarrow\mathrm{Map}_{A_t^K}(u_!D_s,dy),\qquad b\longmapsto d(b)\circ u_!\lambda_s
$$

at $\mu_t\circ\alpha_u$. Indeed factor the apex arrow and diagram arrow through the two universal lifts in the square formula. The diagonal comparison is the path to this very composite. Preservation makes the displayed map invertible, so the fiber is contractible for arbitrary $\alpha_u$.

The full restriction to colimiting vertices has contractible vertex choices and contractible edge choices with fixed ends. Relative spines make its projection invertible. Its inverse is initial among sections of cones. To see this, compute maps to a competing section on simplices. The two end factors and the diagonal factor of each square are contractible by the calculation, then strings and the limit over simplices are contractible. The cone pullback identifies these spaces with the fibers of the colimit comparison in sections. Over a marked edge the transported and target diagrams are identified, so the comparison between their colimits is invertible. Fullness restricts the universal property to marked sections. Every other colimit cone is equivalent to this one, giving detection, and all hypotheses persist under marked substitution. For ambient mode use $TX$, since transposition with any extra shape $P$ with $TP\simeq K$ identifies the vertical diagrams and cones, including their evaluation maps.

If the fibers admit all $K$-colimits, apply this construction over the vertical diagram family to its tautological diagram. On universal edges the transitions are invertible, giving a preserving operation $L$ with vertical universal cone. Conversely its square on a universal edge forces transport preservation. For a preserving map $G$ of families the mate $L'G^K\to GL$ is the map from the new colimit to the image cone. It is invertible exactly for fiberwise preservation. At a base edge the corresponding comparison $L_t u_!^K\to u_! L_s$ has opposite direction to the transport factor of an operation over $X$. The composite on the target colimit is identity by its universal property. The other composite requires preservation (H6 gives a proper retraction). Even the empty colimit need not be computed pointwise without preservation. Constant-top transport between two copies of $[1]$ forces every section to end at the top.

For a category-valued diagram $K\to V_i$ with decoded $Y$ and universal edge space $M_Y$, take the complete Segal reflection of

$$
Y\cup_{M_Y\times J_1} M_Y .
$$

The two maps evaluate and collapse, with constant space coefficients. Mapping into a small complete Segal $Z$ forces the indicated edges to become equivalences, with contractible witnesses by completeness. This is precisely a preserving map to $K\times Z$ over $K$, hence a cone by Section 3, naturally in $Z$. The image of identity gives the universal cone. V1 and H4 give a small reflection by total-space comparison, countably iterated finite horn attachments and the right adjoint, each within the small bound. Now apply the section theorem to the constant family at $V_i$, which has size $i+1$ and uses codes at $i+2$. This gives small colimits in $\mathrm{Cocart}_i(X)$ on evaluation, stable by substitution, still decoding to relatively $i$-small families.

### 5.2. What changes with the size of the base (H5, V1 through V3, S1 through S4)

Fix small at $i$ and a small infinite regular $\kappa$. A $\kappa$-small simplicial set has fewer than $\kappa$ nondegenerate simplices. A small $\kappa$-filtered infinity-category admits a right cone on each such diagram. The ordinal $\kappa$ is filtered in this sense by regularity but exceeds the shape bound. The discrete pair meets the shape bound and has no common upper cone.

* If fibers admit all small $\kappa$-filtered colimits and all transports preserve them, Section 5.1 gives those colimits in marked sections. A preserving family map whose fiber functors preserve them does so on sections by the mate.
* In any category $C$ admitting these filtered colimits, take an **existing** colimit $c$ of a $\kappa$-small diagram $a$ of $\kappa$-compact objects. The functor $\mathrm{Map}_C(c,-)$ is the limit over the opposite shape of $\mathrm{Map}_C(a_k,-)$ by Yoneda and pointwise limits. Each term preserves the filtered colimits, which commute with this limit in spaces by HTT 5.3.3.3. The composite comparison is the canonical map since each projection restricts along the corresponding cone leg. Thus $c$ is $\kappa$-compact. Enlarge the mapping-space bound as needed without changing indexing sizes. This argument applies separately to sections and fibers. It gives neither a vertex test for compactness nor existence of $c$.
* If $X$ is small and fibers and transports are accessible, marked sections are accessible at some rank. Allow fibers at $i+1$ and codes at $i+2$. On each simplex V3 presents the total by a categorical fibration, with the actual transport span of evaluations on preserving edge sections. HTT 5.4.7.11 and 5.4.7.13 apply with **all** marked edges in that simplex. They give accessibility and detect accessible functors in by vertex evaluation. Thus simplex restrictions are accessible. The category of elements of $X$ is small, and the limit over its opposite computes marked sections degreewise by descent with the same marks. HTT 5.4.7.3 computes this limit among accessible categories. The vertex criterion for functors in follows by the limit property. In ambient mode the size condition here is on $TX$.
* Presentable fibers and preservation of small colimits by all transports now give presentable marked sections on a small base. For the topos conclusion assume topos fibers and additionally finite-limit preservation on marked transports. For limits of sections the cone comparison uses a limiting **target** and a transported competitor, so gives contractible arrow fibers even without preservation. Preservation on marked edges ensures the limiting apex passes there. The same spines and square proof as in Section 5.1 gives pointwise finite limits. Slice colimits are created on underlying objects by taking fibers of the colimit comparison at the map to the slice base. Thus pullback preserves them by evaluation and universality in the fibers. Disjointness is detected by the evaluated pullback squares of coproduct injections. A groupoid object remains one on evaluation by the intersection squares of HTT 6.1.2.6. Its realization is computed by evaluation, and the degree-one square over that realization is a pullback by effectiveness in each fiber. HTT 6.1.2.11 then gives the Cech nerve condition. This verifies HTT 6.1.0.6(3).

### 5.3. From partial inputs to full codes (O1 through O7, V4)

Return to $B$ and $p$ of part 5. An inert map has a singleton preimage of each nonbase target. An active map kills no nonbase input. Retaining the used inputs factors any map as an inert deletion followed by an active map, uniquely up to compatible isomorphism. Keep permutations in the complete nerve. Write $C_n$ for the fiber at $n_*$, and $\rho_j$ for target projections. Require realization of every tuple of colors in $C_1$ by inert projections, and the equivalence given by postcomposition

$$
\mathrm{Map}_{A,f}(x,y)\longrightarrow\prod_j\mathrm{Map}_{A,\rho_j f}(x,y_j).
$$

It suffices to test active $f$, since precomposition with deletion is invertible on both sides. At identities cancel the source projections to obtain full faithfulness of $C_n\to C_1^n$, hence equivalence by realization, also at zero. For a fully cocartesian input these fiber equivalences suffice by factoring each arrow through transport and projecting.

For direct classification of a partial input satisfying these axioms require representation of every fold operation $\mathrm{Mul}(w,-)$, including the empty fold, by an arrow from $w$ over that fold. Also require that for any active edge $e$ with representing output components, precomposition be invertible against every active continuation $g$ and every target over its end. The operation comparison and tuple realization construct such edges at all active starts. If a continuation first deletes outputs, project $e$ there and factor through deletion of the corresponding unused inputs. The remaining active edge still represents on each retained output, by projection and the universal deletion law. Cancelling the two deletion comparisons now reduces the required test to active substitution. This supplies all lifts. Conversely universal folds represent, and any active edge with representing components represents the end-fiber problem by the product formula. Uniqueness identifies it with the full lift. For a map between full operadic inputs the inert comparison reduces to projections by tuple detection. Test the folds as well for all-transport preservation, since each projection of an active map extracts a block and folds it.

Without either additional lift requirement form

$$
W(A)=A\times_{B,\mathrm{ev}_0}\mathrm{Act}(B),\qquad q(x,a)=\mathrm{ev}_1(a),
$$

using the full arrow subcategory on active maps. This is small at $i$ since $A$ is small over the small base and the finite-set data are bottom-small. The total is complete by limits and fullness, hence iso-inner over $B$. Arrows over $u$ to $(y,b)$ from $(x,a)$ have space

$$
\sum_{h:bh=ua}\mathrm{Map}_{A,h}(x,y).
$$

Indeed the square formula retains the path of composites, which at fixed base endpoints is an equality of functions. Factor $ua=a'm$ with inert $m$ and active $a'$. Use the inert lift of $m$ to reach $(m_!x,a')$. Against an outgoing $v$ and target $(z,c)$, indices $k$ with $ck=va'$ map bijectively to indices $h$ with $ch=va'm$ by $k\mapsto km$. Activity of $c$ forces $h$ to kill every deleted input. On corresponding summands precomposition is invertible by the chosen lift. Thus $q$ is fully cocartesian and Section 3 applies. Its universal arrows are exactly those with inert source leg and universal $A$-arrow there, by comparison with the constructed lifts.

Identity pairs give a fully faithful $j:A\to W(A)$ by the summand formula. Its replete image consists of invertible active labels and recovers the inert mark. Under the two operadic axioms, projection to output blocks gives equivalences $W(A)_n\simeq W(A)_1^n$. Concatenate input tuples for essential surjectivity. The indices in a vertical mapping space are independent functions on the corresponding blocks. For each index the operation comparison first on all outputs of its source-leg map and then on each block identifies the mapping space with the block product, proving full faithfulness. Conversely a pair projects to identity images precisely when all blocks have size one. The equivalences therefore restrict to the identity images, giving tuple realization. Testing full faithfulness on $(x,f),(y,1)$ for active $f$ leaves the single index $f$ and gives the operation comparison after cancelling block extractions. This proves both directions.

For a fully cocartesian target $Z\to B$, extend an inert-preserving $H$ by

$$
\bar H(x,a)=a_! Hx .
$$

Lift the tautological active line with the whole product of $W(A)$ and the category of such $H$ as parameter. For a universal envelope edge the starting leg is universal under $H$. Composition and cancellation with the two universal time edges make the end leg universal. Restriction at identities returns $H$. In reverse, the natural arrow $(x,1)\to(x,a)$ is universal. Its image under a preserving functor solves exactly the extension problem for its restriction. Uniqueness on the whole parameter proves a natural inverse, retaining noninvertible transformations. Between envelopes require preservation of the replete identity images to recover partial maps. This uses the specified full subcategories, with no claim that an unadorned code identifies its original input.

### 5.4. Colimits under extension to the envelope

**Corollary and proof of the composite.** The outer equivalences in part 5 follow by the graph of a map over $B$. In ordinal degree $r$ this is the pullback formula for a section on the source times $J_r$ with projection constant in $J_r$. The universal edges of the pulled target are detected on its $Z$-leg by Section 4. Imposing preservation at the vertex functors thus gives exactly the two marked section categories. The middle equivalence was proved in Section 5.3. The left category can now be read using the classifier edge calculation and its vertical powers. The right category retains all operations on the original input.

Take a coherent $K$-diagram $H$ in the right category and assume the colimits of $H(x)$ exist and transport along $p(e)$ preserves the source colimit for every edge $e$ of $A$. The pulled family is fully cocartesian even though $p$ is partial. Thus Section 5.1 gives a cone $\lambda$ with apex $H_*$ computed on $A$. The equivalence carries it to a colimit cone on the left, since the comparison on every target mapping space and its cone space is an equivalence. By the parameterized lift, evaluation of the extended cone at $(x,a)$ identifies the entire cone with $a_!\lambda_x$. It is colimiting precisely when $a_!$ preserves that colimit. If the new vertex colimit exists, the test is invertibility of

$$
\mathrm{colim}_{k\in K}a_!H_k(x)\longrightarrow a_!H_*(x).
$$

This proves the stated criterion without requiring any lift of $a$ inside $A$. Pulling back matched cone data commutes with the comparisons of Sections 2 and 4. No assertion of arbitrary base change for the envelope operation is needed.

In particular, with small fixed at $i$ and $A$ small, presentable fibers of $Z$ and preservation of small colimits on the images of **all edges of $A$** give presentability of both equivalent categories. Use Section 5.2 on $A$ and transport the conclusion by equivalence. For infinity-topos fibers require in addition finite-limit preservation on images of $L_p$. For a prescribed $\kappa$ the filtered computation on $A$ requires only the corresponding existence and preservation assumptions, and compactness closure follows separately. These conclusions allow $Z$ at $i+1$ with codes at $i+2$ by raising the common level for the functor comparison. The wider category of all targets and the presheaf of varying topos models play no role.

## 6. Split realization and the certified implication

**Presentations (Q1 through Q3, A5 through A6).** Use the terminal extra index in Phase III S, S', J1 through J3 and L, with Tiny AA through AD on full monotone cubes for simultaneous comparison. Use injective simplicial set diagrams, objectwise equivalences, monic cofibrations and fibrations as displays. For the simultaneous split construction take each inaccessible sharply above all three ordinary universe thresholds and above the sizes of the indices including the vertical index and chosen generating data with their domains and codomains. Each successor also exceeds earlier generic bases and totals. For chains alone retain S and J1's own thresholds. Use working and collection room above the segment. There is no split assertion here for all sites of Section 1.

Inside each ordinary fibrant classifier retain the codes on cells whose decoding satisfies the family test, including ambient locality. Pullback stability makes this a subtable. It presents the derived subobject since every horizontal component is detected at a vertical vertex on a representable, and the family predicate is invariant under slice equivalence. In a lifting square against a trivial mono the lower decoding passes because its restriction does. Thus the subtable inclusion is a fibration. The restricted decoder is a display and its derived pair is the one in Section 3. Pull the universal component mark back by inverse image.

For the actual interval, allowed guarded tuples with ordered patches, or the specified unprescribed display domains, use arrays of sections with the actual evidence of Q3. Along a trivial mono of parameters the old domain union the new prescribed boundary includes into the new domain by a trivial mono. This follows by right properness on the domain and boundary projections and pushout cancellation. Extend by the body display. The old tests hit all components of the new edge tests by their Kan projections, so the extension passes. This proves the display assertion, with literal prescription fibers presenting derived fibers by the mapping fibration. On the generic start parameter the fixed lift display is also an equivalence. Choose an external section against the empty inclusion once and reindex by precomposition. A5 repeats this on the full parameter of designated starts for a supplied partial display over a fibrant base. Moving factorization uses Section 4. This makes reindexing literal within the selected operations. It does not select representatives natural under arbitrary presentation isomorphisms or solve an independently prescribed endpoint.

For domain level $a$ and body level $b$ the entries cost $\mathrm{max}(a,b)$. The product over restrictions and domain entries stays below that height by regularity and strong limit, and equations and component tests select subsets. This uniform level is sharp. If $b\ge a$ and $b>0$, take a singleton domain and discrete body of size the preceding height. If $a>b$, take a discrete domain of size the height preceding $a$ and a two-element body. All functions occur. At zero there is no lower level. C1 shape tuples cost zero. An interval lift of the universal family costs $i$ relatively over starts at $i+1$. The collection of tables costs the successor and the whole classifier cannot be lowered uniformly, since discrete categories at cofinally many cardinalities below the height already give that many components. Keep separate observers, proof data and input parameters at their actual bounds.

**Extraction (Q4 through Q6, A6, Transfer F1 through F8).** Here $n,p$ denote expression and proof bounds only. Use a finite deduction in a single flat or directed input block, directed for marks. Use ordered equation-free D generators at zero over earlier ordinary arities at empty shape and true guard, sharpened to product variables ending in $U_0$ with decoded applications. Keep the frame, indices, chain entailment of guards, ordered patches and strict overlaps. The directed signature needs its bottom $D$, family $P$, mark and safe line. Marked introduction requires safety on the whole domain or the permitted fixed equality to a weakened base observation. Only moving evaluation supplies safety. Testing just $L_p$ cannot certify the full-domain premise.

Require $t:B^s$ over $X^s.\Psi$ with negative D declarations and positive result. Atoms have both signs, paths on arbitrary carriers only positive, products reverse the domain, sums preserve both signs of their respective inputs and sections preserve the body sign. Alternatively interleave free based pairs $y:A,e:I_A(a,y)$ with $A,a$ earlier. Test signs after successive replacements by base and reflexivity, package dependent results in one sum and retain the specialized extras. Extras are last and require O1 parses by universes, products with arbitrary domain and parsed body, sums of parsed fields, boxes with parsed child and plain extensions of parsed bodies with legal patches. No general action or lift data are erased by this rule.

Phase III D3, G1 and O1 give reflection, reification and the extra realizers needed by X1 through X3. One obtains a D answer $b:B$ with $b^s\equiv t$ on the extended strict source. In the based case extract at the specialization, abstract later declarations, and lift the answer and then the comparison by based induction as in X4. The path from $b^s$ to $t$ computes to reflexivity at the specialization with its extras. Pull certificates under actual cuts with the same lock word and prefix lists. For reruns use X5's squares including both based specialization lists. Mode comparison does not change lock words.

Give actual bottom presentations of frame families over their entire arities. At each reached prefix $R$ take the proposed solution $L$ and next display $A$ with maps to the common observation diagram $K$ over $R$. The next total is $L\times_K A$. Its section supplies exactly the data and comparison. Induction transports the next type and value together. Repeated occurrences use the same projections. The graph of a compared evaluation or Section 4's joint descent can supply the assignment. Compare matched operations and all boundary and observer paths before using a mode transfer. Use VI and its categorical application hypotheses on the required presentations. O erasure alone gives no assignment of extras. F8 suffices when no realization box lies below a plain extension along recursive parse edges. Otherwise give the assignments or compare over the extended source, descending to its image with the comparison-induced descent data. Independently prescribed comparisons require the full extension fiber of F6.

Run X6 separately on the source, answer and comparison after composition. Close under declarations, arities, lists, labels, cuts, branches, formation, conversion, safety, patch and intersection proofs, adding the semantic dependencies of assignments where used. Count all indexed expressions including upper code and lift levels and the frame at one in $n$. Count every level in all proof trees including auxiliary premises in $p$. Use

$$
h\ge\mathrm{max}(n+1,p).
$$

Type functionality for equal lists can require quotation into $U_n$ followed by decoding. Phase III L 1.1 through 1.3 gives the failure for distinct literal guards after equal shape substitutions at the ceiling and the uniform reserve for the quotient action. Provide the finite metatheoretic segments of G and N and semantic heights through $h$ with successor room. L 5.4 permits enlargement preserving the old support. This bound neither resizes the inputs nor turns a semantic observer, colimit or envelope into a derivation.

## 7. Worked comparisons

### 7.1. One arrow, an actual transformation and a fixed coordinate

Take $X=J_1$ and the functor $f:[1]\to[2]$ with $f(0)=0,f(1)=2$. The prefix formula gives two ordinal fibers, and a cross arrow $x\to y$ exactly for $f(x)\le y$. The marked cross arrows have equality, and the only vertical marked arrows are identities. Reconstruct over $D_1$ or substitute any parameter over this line using Section 2.

There is a preserving endofunctor $G$ with source component identity and target component $0,1,2\mapsto 0,0,2$. It commutes with $f$, hence preserves the two marked lifts. The inequalities $G\le 1$ give a natural transformation over $X$, noninvertible at the middle target. Naturality holds because both composites exist by monotonicity and there is at most one arrow between any two objects. Currying gives a preserving map to the vertical arrow power since both vertex functors preserve. It gives no path between these endofunctors in the original classifier edge fiber. Independent moving testing fails by pairing that middle identity with the transformation edge.

A section is $(x,y)$ with $f(x)\le y$, ordered coordinatewise. Mark the base generator. The preserving sections are exactly $(0,0),(1,2)$ with a nonidentity arrow between them. The coproduct of these two sections is $(1,2)$, since an upper bound is precisely an upper bound in both coordinates and $f$ preserves their joins. In fact $f$ preserves all joins including the empty one. For the two-point diagram the cone transition in Section 5.1 identifies the image of the source join with the target join. Apply evaluation at both ends to the arrow of marked sections. The resulting square has horizontal arrows the two universal lifts and vertical arrows $0\to1$ and $0\to2$. Thus the same functor that preserves this coproduct carries the first vertical arrow to the second.

For the split application take the bottom total as signature $D$, unit family $P$, the mark above and the cross lift at zero for the safe line. Use Q6's nullary generator for the base, dependent generator for its fibers, observer given by inclusion into the total and line $u$ the base generator. The finite nerves are discrete vertically and give displays by the component lifting test. Supply $l$ taking each start $x$ to its fixed lift with initial patch $x$. The unique square transports $0\to1$ to $0\to2$. Both generators, observer, line and fixed coordinate meet Q6's polarity tests. With a last extra $c:U_0$ the term $\lambda x.(\lambda z:U_0.l(x)@1)(c)$ reduces to the sharpened D answer $\lambda x.l(x)@1$, with forced initial value $l(x)@0\equiv x$. This certificate uses $n=1,p\le1$, so $h=2$ suffices as a reserve. Moving passage for $l$ on the whole start fiber fails at time zero on the nonidentity source arrow. The fixed calculation still acts on that arrow.

### 7.2. Two colors, deletion and a colimit lost by evaluation

Let $A$ be the complete nerve of the ordinary category of finite pointed sets with each nonbase element colored red or blue. Use only inert arrows preserving the colors at retained inputs. The projection to $B$ is iso-inner by completeness of both categories. Inert transport selects the retained colors. Precomposition by such a lift compares singleton or empty mapping fibers identically, since a continuation is inert exactly when its composite with the deletion is inert, and the remaining colors match exactly in the same cases. Every tuple is present. Over $f$ the mapping space is a singleton exactly when each output receives one input of the required color, so the product test holds including zero. No binary or empty fold has an arrow. Thus the partial code is operadic and direct classification fails the representation test. Even where representatives exist one must check active substitution as in Section 5.3.

In $W(A)$ an object over $n_*$ is a list of $n$ blocks of colored inputs. Over an identity, $bh=a$ with active $a,b$ forces the inert $h$ to retain every input, hence to be a color-preserving bijection on each block. Conversely every such list of bijections defines a vertical map. Thus the fibers are products of the groupoid of finite colored sets. Transport deletes unused blocks and concatenates those assigned to each output. The replete image of the identity pairs consists of tuples of singleton blocks, recovering $A$ with its original map spaces and inert lifts. The pair made from red and blue with the binary fold is reached by universal transport and lies outside that image. At the level of maps the required restriction between envelopes is preservation of singleton blocks, with all transformations between such functors.

Use as target $Z$ the full code of tuples in $0<1$ with transport by minimum on each input block, empty minimum one. Iterated minima agree with the minimum on the composite block, including missing inputs, so this defines a functor on all pointed maps. The corresponding ordered Grothendieck construction has arrows given by inequalities from these transported tuples. This realizes the code by the same composition and precomposition calculation as in Section 3, or by pulling back to every simplex. Inert transports are projections and preserve all joins. The fibers have the Segal equivalences. Two maps $H_0,H_1$ from $A$ assign respectively $(1,0)$ and $(0,1)$ to the ordered colors red and blue, applying these assignments to every entry of a tuple. Their comparisons on inert maps are identities. The coproduct in inert-preserving maps assigns one to both colors by Section 5.4, since every arrow of $A$ lies over an inert map.

Extend all three maps by active transport. At the red-blue block each of the first two extensions has value zero. The extension of the coproduct has value one. The comparison of Section 5.4 is $0\to1$, so evaluation there fails to preserve the coproduct even though the extended cone is a coproduct in preserving maps. The calculation takes place in finite ordered fibers with all small joins. It isolates the active preservation premise in the evaluation test. For a distinct failure at the level of maps, replace minimum by maximum with empty maximum zero. From the identity family on $B$, selecting all ones preserves inert arrows, but the comparison over the empty fold is $0\to1$. Even full operadic codes need the fold test to compare maps as all-transport maps.

## 8. Dependency and assumption ledger

Every row includes the four tags in Section 1. The following notation makes changes in assumptions explicit.

* **External choice.** C means classical spaces with small representatives, V adds external categorical replacements, Q adds split model, recoding and generic choices, F includes the frozen finite metatheory. Example rows indicate the strongest use.
* **Vertex detection.** The column names the actual reduction. A dash means none. Edge and triangle tests always include degenerate instances.
* **Strict pullbacks.** D means derived throughout, T allows only specified table computations in addition, F also allows the stated syntactic conversions. None assumes strict semantic pullbacks.
* **Universe hierarchy / resizing.** I denotes the $i,i+1,j$ convention of Section 1, with $i+2$ for coding the classifier itself. R raises the fiber level to $i+1$ and classifier to $i+2$ where needed while keeping small shapes at $i$. P adds $k,k+1,k+2$ of Section 4. Q and F add respectively the spacing and entry bounds and the full certificate reserve of Section 6. A small base for S1, S2 or S4 means small at $i$. There is no resizing in any row.

| Result | Necessary predecessors and additional hypothesis | External choice | Vertex detection | Strict pullbacks | Universe hierarchy / resizing |
| --- | --- | --- | --- | --- | --- |
| L1, L2 | Tiny 14 Sections 1 to 4, stated finite-poset site, slice density | C | none | D | I |
| L3, L4 and N1 to N4 | L1, L2, innerness, lattice retraction or excluded diagrams with R1 tests | C | N3 only in its examples | D | I |
| R1, R2 | L3 spine argument, vertical inverse laws, prism and square | C | R2 on chains | D | I |
| R3 | R1, R2, all ordinary outgoing triangles | C | square including mixed diagonal | D | I |
| R4 to R7 | L1 to L3, R1 to R3, reconstructed target for reflection | C | R3, R4, R6 | D | I |
| I1, I2 | R1 to R5, HTT presheaf descent | C | simplices and edges | D | I |
| I3, I4 | R1 to R4, I1, I2, repeated end, conditional reduction discharged by P6 and D2 | C | R3 | D | I |
| P1, P2 | R1 to R3, finite posets, prefixes | C | vertical factor | D | I |
| P3 to P6 | P1, P2, R1 to R5, upper sets, grid and currying | C | sections, grid degrees zero and one | D | I |
| D1, D2 | I1, I2, P6, simplex descent | C | R3 | D | I |
| D3, D4 | D1, D2, R1 to R6, vertical powers | C | power components | D | I |
| D5, D6 | D1 to D4, P3 to P5, categorical bases or normalized poset functor | C | R2, R3 | D | I |
| T1, 08 | L1, L2, R4 to R6, D1 to D4 | C | R4 | D | I |
| T2 to T5 | T1, Tiny 14 Section 2, interval-product retracts, I3 | C | repeated end and composition | D | I |
| Z1 to Z3 | R1 to R6, D1 to D4, T1, Transfer M1 to M4 | C | ordinary mark, power components | D | I |
| Z4, Z5 | Z1 to Z3, Transfer M1 to M7 and C1 to C7, actual evaluations | C | fixed or moving pairs | D | I |
| Y1, Y2 | R1 to R4, I3, L1, all continuations | C | full eligible starts | D | I |
| Y3 to Y5 | Y1, Z1, Z4, Z5, Transfer P1 to P14 with competitor actions | C | full terminal locus or effective coverage | D | I, P |
| A1, A2 | Y1, L1, R1 to R5, Z1 to Z3, D4, T1 | C | induced mark on all restricted edges | D | I |
| A3, A4 | A1, R2, R6, Z3 to Z5 | C | projected squares, cancellation for inert | D | I |
| Q1, Q2 | D1, T1, Z1, Phase III S, S', J1, L, Tiny AA and AD | Q | representable components | T | I, Q |
| Q3, A5 | Q1, Q2, Z1 to Z5, A1 to A3, Tiny AB and AD, Transfer C6 | Q | whole cell and edge tests | T | I, Q |
| Q4 to Q6, A6 | preceding marked rows, Phase III D3, G1, O1, X1 to X6, L, VI, Transfer F1 to F8 | Q, F | actual assignments and safety | F | I, P when used, Q, F |
| G1 to G3 | A1 to A4, I1, I2, Y1, Y2, D1, induced markings | C | simplex descent and edge tests | D | I |
| G4, G5 | G1, R2, Z2, complete bases for adjunction | C | identity targets, all mates | D | I |
| V1, V2 | Rezk, Joyal and Tierney, HTT cone comparison, R2, Y1 | V | relative matching and mapping square | D | I |
| H1 to H3 | D4, R1 to R3, G1, G5, L1, preservation on all edges | C | cone square and marked transitions | D | I |
| H4, H6 | V1, D1 to D3, Z1, H2, small reflection, explicit variance examples | V | H2 | D | I, R |
| V3, V4 | V1, V2, small count of H4, HTT cone and HA definitions, O3 for envelope comparison | V | actual transport span | D | I, R as needed |
| H5 | H2, V3, HTT Yoneda and interchange | V | H2 for filtered computation only | D | I, R as needed |
| S1, S2 | V1 to V3, G1, Z1, HTT marked sections, small limit, H2, H3, H5 | V | simplex evaluations for accessible functors | D | I, R |
| S3, S4 | H1, R2, target cones, S2, Giraud tests, finite-limit preservation on marks | V | limits and pullback squares | D | I, R |
| O1, O2 | A1, A2, G1, G5, Y2, finite pointed sets | C | tuple, projection and fold comparisons | D | I |
| O3, O4 | G1, R2, D1, O1 and O2 for Segal equivalence | C | active index and identity pairs | D | I |
| O5 to O7 | O3, G1, G2, Z2, Z3, A3, A4 | C | identity images, inert squares | D | I |
| Section 5.4 | O3, O5, D4, Z3, G1, H1 to H3, S1 to S4 for presentability and topoi | C, V for S | graph, actual extended cone | D | I, R |
| Section 7.1 | P2, D4, Z4, Q6, H2 | Q, F | ordered fibers and square | F | bottom, Q, F |
| Section 7.2 | G1, O1 to O5, Section 5.4 | C | colored preimages and actual joins | D | I |

## 9. Literature and scope of the conclusions

The edition register in [synthesis-evidence.md](synthesis-evidence.md) gives the primary pages and the role of each comparison. The density and descent input is external. Sections 2 and 3 prove the comparison on arbitrary simplicial parameters directly. On complete bases the mapping square of Sattler and Wärn is the ordinary triangle test after taking fibers, since composition with its diagonal has contractible choices. Restricting the classifier fully to any replete collection of small fibers gives their coverage condition. No sequential completion argument is assumed. Nuiten's source comparison in ordinary categorical dimension is recovered by testing against identity rows as in Section 4. On finite posets an indexed inverse normalized at the point agrees with the prefix inverse by applying it to the cones on upper sets and evaluating at their least elements (D6). This gives a comparison of functors without assuming uniqueness on raw bases. The transposed predicates reconstruct the Gratzer, Weinberger and Buchholtz recipe on the indicated sites. Only the powered presentation uses the root. Neither directed univalence for groupoids nor a marked cartesian model theorem supplies the prefix equivalence.

For the model dictionary V1 compares the two inverse laws with restriction from the walking isomorphism by Rezk 6.2 before using Joyal and Tierney 4.12. In V2 replace the fixed-apex cone square of dual HTT 2.4.4.3 by fat cones. Its top restriction sends a square from $e$ to $1_z$ to the source leg. Evaluating at the target of $e$ identifies the square space with arrows from that target to $z$, and the other leg with precomposition including the diagonal path. The same argument below gives the entire comparison. V3 applies this to transformations to constant diagrams and to both evaluations of lifting sections. V4 uses a categorical fibration over the finite-set nerve. Isomorphisms are inert and lift by equivalences, and the mapping components are the specified fibers since base homs are discrete. This gives the operations and maps in HA, including the full functor restriction. These comparisons require the stated replacements on categorical bases.

**Proved scope and remaining work.** The composite is a semantic construction with a conditional use of existing certified syntax. Weak nonlocal targets, arbitrary mixed testing for transformations, isolated end representatives, untested competitor actions and arbitrary endpoint descent all have the obstructions given above. The remedies require the indicated locality, power, composition, action or joint section hypotheses. None requires changing the frozen rules.

For Stage 4a supply the fiber and transport hypotheses on the intended diagrams. A prescribed rank needs its own accessibility or compact generation argument, with existence of the required colimits and local size. Already a discrete base of cardinality the height at $i$ and constant fiber of small spaces gives a mapping space from constant point to constant two-point section with too many components at $i$. For varying topos models establish the requisite internal cocompleteness and accessibility structures separately. For Stage 4b the envelope here is absolute over finite pointed sets. Relative operadic extensions, preservation for the intended operations, and any envelope relative to another operad require separate proofs. Direct coding of the original object and of its maps retains the active tests of Section 5.3. Both stages still need actual displays, assignments, certified deductions and the support ledger for any frozen C1 use.
