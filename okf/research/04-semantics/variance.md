---
type: research-note
title: "Two variances in the split model"
---

[Research](../index.md) · [Models and constructions](index.md) · Next → [representation](representation.md)

# Two variances in the split model

## 1. Judgments and parameters

Use the finite inaccessible tower, split tables and larger metatheory with choice of language and general-model. Write $D$ for vertical constancy, $V$ for horizontal constancy, $I=D\Delta^1$ and $P=V\Delta^1$. A category in this note is a complete Segal space. We write $[A,B]=B^A$, using the actual power and its evaluation. A vertical equivalence means a column weak equivalence. Write $\mathrm{Map}_X(U,W)$ for the **vertical simplicial set** of maps over $X$, with parameters $V\Delta^k$. It is Kan for $W$ a display. Use the simplicial slice axiom throughout. In particular restriction along a mono of sources is a fibration and a weak equivalence of sources induces a weak equivalence of mapping spaces into a display, since every source is cofibrant. Vertical paths of maps in slices mean homotopies in this enrichment. Write $m_C(a,b)$ for the vertical mapping space, the fiber of $C_1\to C_0\times C_0$ at the given vertices. This is the horizontal degree zero of the hom type. The latter is left over a point by sections §2. Maps of such types are equivalences if so in degree zero.

For $i<h$ and fixed level $i$ category $C$, the presheaf category is

$$
Q_C=[C^{\mathrm{op}},\mathcal S_i].
$$

It is a category at level $i+1$ by directed §5 and the cartesian complete Segal model structure. For arbitrary $T$ the maps $T\to Q_C$ are exactly level $i$ left tables over $T\times C^{\mathrm{op}}$ by currying and directed §1. For covariant diagrams replace $C$ by $C^{\mathrm{op}}$. This is a joint left condition, including parameter arrows. Reversing the whole table gives a right table over $T^{\mathrm{op}}\times C$. Equivalently right tables over $T\times C$ are coded by maps $T^{\mathrm{op}}\to Q_C$. Reversal of the total space does not reverse maps between tables. On mapping objects it reverses the horizontal simplex parameter too, leaving the vertical mapping spaces unchanged. No inference from separate covariances of an arbitrary Reedy table to joint covariance is needed.

The horizontal arrow with fixed ends in $[T,Q_C]$ compares by directed §§4,6 to the display of maps over $T\times C^{\mathrm{op}}$ between the decodings. This works over a further parameter by the same pointwise transport and abstraction. Explicitly, under a variable $t:T$ the hom type in $Q_C$ from $a(t)$ to $b(t)$ compares to the product of functions on their entries along $C^{\mathrm{op}}$. This identifies the two section displays up to vertical equivalence by abstracting the given inverse and its two paths. The forward map commutes with restriction of $T$ and precomposition on $C$ by evaluation. It preserves identities and composition up to vertical homotopy by the generic comparisons of directed §6. Maps of left tables can therefore also be encoded as transformations, with their prescribed action up to path. If a transformation acts by a vertical equivalence of tables it is invertible in the homotopy category, by encoding a homotopy inverse and using the two comparisons. Conversely invertibility supplies a homotopy inverse on tables. A map of left tables is a vertical equivalence if it is one on the vertical fibers over all vertices, by the Kan fibration test of general-model §3 and directed §1. This gives objectwise detection with no discrete replacement of the parameter.

For complete $T$ the row comparisons of directed §6 apply to the entire product. A simplicial left fibration over $RT\times (RC)^{\mathrm{op}}$ can be realized up to row isomorphism if **for each degree and each base simplex the set above that simplex has cardinality below the height of $V_i$**. The same holds for the reversed right statement. The grid count there uses these bounds at all restrictions and countable indexing. Neither a bound on vertex fibers alone nor a strictly natural selection of presentations is asserted. Arbitrary substitution pulls back an existing presentation. Analytic maps between presentations compare on the specified mapping spaces. Category-valued cartesian fibrations still use the marked rules, not this classifier.

## 2. A bifunctor with its fibers

For any category $C$ construct

$$
L_C=\mathrm{Tw}(C)\longrightarrow C^{\mathrm{op}}\times C,\qquad
\mathrm{Tw}(C)_{n,*}=C_{2n+1,*}.
$$

The indexing ordinal is $[n]^{\mathrm{op}}\star[n]$ in that order. Restrict to the two blocks for the projection. In degree $n$ the relative horizontal matching map is restriction to the union of the two blocks and the faces deleting both copies of one index. Indeed intersections of the paired faces are precisely further paired deletions, with the empty face contributing no condition. Their intersections with each block are the corresponding ordinary faces. This union includes by a mono so the map is a Kan fibration by Reedy fibrancy. This includes degree zero. The initial comparison further simplifies. Its specified data are exactly the two blocks joined by the single middle edge. Restriction from the large simplex to these data is a trivial Kan fibration. Both restrict to the spine by trivial fibrations, for the union by the two block Segal maps and gluing, and the restriction in question is a fibration. Thus $L_C$ is left. Its row is literally the reversed convention of Higher Algebra 5.2.1.1. The construction is functorial on maps and preserves products. Swapping the blocks identifies $L_{C^{\mathrm{op}}}$ with $L_C$ with the base factors exchanged, since reversing the joined order exchanges the blocks.

For small $C$ use the table whose entries are simplices with the specified block restrictions. This gives a code and its transpose

$$
y_C:C\longrightarrow Q_C .
$$

A map $f:C\to D'$ acts on the entire joined simplex, giving a map $L_C\to (f^{\mathrm{op}}\times f)^*L_{D'}$. These maps compose literally on entries. No inference that the resulting square is cartesian is intended.

Here is the fixed-argument comparison including its normalization. For a vertex $a$ write $U_a$ for the ordinary arrow display with source $a$, over $C$ by target. Choose

$$
u_a:U_a\longrightarrow L_C(a,-)
$$

over $C$ taking the identity to the middle identity edge. Evaluation is a trivial fibration by sections §§1–2, so this choice exists with contractible space of extensions. On horizontal degree zero this map is vertically homotopic over $C_0$ to identity on the common space of arrows out of $a$. Indeed let $g:a\to x$ vary over this vertical space. The minimum contraction of sections §2 supplies an edge in $U_a$ from identity to $g$ above $g$. Applying $u_a$ supplies a lifted edge in $L_C$ with the prescribed start. A second such lift is the degeneracy of $g$ on the chain $a,a,a,x$. Its last value is $g$. They are vertically homotopic over the start and base edge because the initial comparison is trivial, with all vertical parameters permitted. Taking their ends proves the assertion. Both projections are left, hence $u_a$ is a vertical equivalence. Swapping blocks gives the identical conclusion for a fixed target, using the ordinary underobject in $C^{\mathrm{op}}$. For a flat parameter of objects the same construction works over its horizontal constancy, using the identity edge and the same relative contraction. For a directed variable we use §4 below.

Consequently for any left $W$ over $C$ evaluation

$$
\mathrm{Map}_C(L_C(a,-),W)\longrightarrow (W_0)_a
$$

at the identity is a weak equivalence. Precomposition with $u_a$ followed by ordinary evaluation is this map. The analogous comparison of ordinary section types is a vertical equivalence by substituting the inverse homotopies of $u_a$ and sections §1. In particular for $X\in Q_C$ the composite

$$
m_{Q_C}(y_Ca,X)\longrightarrow \mathrm{Map}_{C^{\mathrm{op}}}(L_C(-,a),\mathrm{El}(X))
\longrightarrow \mathrm{El}(X)_{0,a}
$$

is an equivalence. The first arrow is the specified transport comparison. For $X=y_C b$, precompose with the actual $m_C(a,b)\to m_{Q_C}(y_Ca,y_Cb)$. Its evaluation is transport of the identity along the second coordinate $g:a\to b$ in $L_C$. The chain $a,a,a,b$ gives $g$ as above. Thus the composite is homotopic to identity on all vertical simplices and $y_C$ is fully faithful. In particular this proves full faithfulness for the functor actually used to classify the tables.

## 3. Restriction of maps with a varying source

This lemma supplies both the missing coherence and a way of recovering actual cells. Let $T$ be any context, $f:C\to B$ a map of categories, $A$ left over $T\times B$, $A'$ left over $T\times C$ and $d:A'\to f^*A$ a map over the latter base. Suppress identity factors. For every vertex $t$ assume that for **every** left $Z$ over $B$ the following map is a weak equivalence:

$$
\mathrm{Map}_B(A_t,Z)\longrightarrow\mathrm{Map}_C(A'_t,f^* Z),\qquad k\longmapsto f^*k\circ d_t.
$$

It is enough to quantify up to a bound containing the targets used below. For every left $W$ over $T\times B$ the corresponding comparison of displays over $T$ of maps along $B$ and $C$ is a vertical equivalence. The displays are dependent products of functions as in §1. In particular the comparison on vertical spaces of maps over the whole products is a weak equivalence. The result and forward map persist along every $T'\to T$.

**Proof.** In horizontal degree $n$ the displays are Kan fibrations over $T_n$. Their vertical fibers at a vertex $s$ of $T_n$ are precisely the mapping spaces on $D\Delta^n\times B$ and $D\Delta^n\times C$ after pulling to $s$. It suffices to prove the claim on these fibers by the Kan fibration argument in general-model §3. The last assertion on spaces of maps follows by taking sections of the equivalence between displays. We induct on $n$, using the assumption at zero.

Write $J=D\Delta^n$ and $K$ for the nonempty final face with vertices $1,\dots,n$. Use subscripts $[0]$ and $K$ for restrictions in this parameter. First replace $A_{[0]}$ by the vertical mapping cylinder $M$ of the map from $A'_{[0]}$ to $A_{[0]}$ over $f$, viewed over $B$ by composition. Thus $M$ contains $A'_{[0]}$ by a mono at one end and retracts by a vertical deformation to $A_{[0]}$ at the other end. Write $r$ for the retraction. The cylinder contracts using minimum or maximum on the vertical interval, fixing the attached end. This retraction remains a column equivalence after every base change.

Extend the identity at zero to $l':J\times A'_{[0]}\to A'$ over $J\times C$. Extend $r$ at zero to $l:J\times M\to A$ over $J\times B$, prescribing $d l'$ on the subobject $J\times A'_{[0]}$ over $f$. These extensions exist by contracting $J$ from zero to identity, using the initial endpoint lifting test with the zero face and the stated subobject held to their prescribed maps throughout the contraction by precomposition. They agree on the overlap by the definition of $r$. This use of a cylinder avoids any injectivity assumption on $d$ or $f$.

Form the pushout

$$
N=(J\times M)\cup_{K\times M} A_K
$$

using $l$ on the tail, and $N'$ by the primed formula with $A'_{[0]}$ instead of $M$. The maps to $A,A'$ commute with the comparison over $f$ strictly. Each is a column equivalence. In horizontal degree $q$ split by the maps $[q]\to[n]$. For maps landing in $K$ it is identity. Otherwise the initial index is zero. On this summand the map is induced by $l$ and can be checked by evaluation at zero. Its source is $M_q$, which maps by $r_q$ to $(A_{[0]})_q$ and then by the left test to $B_q\times_{B_0}(A_{[0]})_0$. Its target maps trivially to the same object by the left test for $A$ on that summand. The triangle commutes by the zero prescription. Two out of three applies. The primed proof uses identity in place of $r$. No left condition on the cylinder or the pushout is needed.

Map these pushouts into $W$ and $f^*W$. The resulting pullbacks of Kan complexes compute homotopy pullbacks since restriction from $J$ to $K$ on the product pieces is a fibration. The comparisons on the tails $A_K,A'_K$ are equivalences by induction. On a product piece for either ordinal $H=J,K$, evaluation at its first vertex is trivial by contraction of $H$ with the entire other factor fixed, as in sections §1. At that vertex the comparison is the given degree-zero hypothesis **for the sources at zero** tested against $W$ at the first vertex of $H$, after precomposing by $r$. That precomposition is an equivalence, and $r$ on the included end is exactly $d_{[0]}$. Thus all three comparisons are equivalences. Invariance of pullbacks of Kan complexes with a fibration leg follows by factoring the comparison of spans through pullback to the old base and using right properness and invariance of pullback of equivalences between fibrations. This proves the step by the equivalences from the two pushouts. All hypotheses at vertices pull back and the comparison is given by evaluation and composition, proving stability. The auxiliary extensions do not enter its formula.

## 4. Functorial evaluation

Apply §3 with $T=C^{\mathrm{op}}$, $B=Q_C$, $f=y_C$ and

$$
A=L_{Q_C}(y_C-,-),\qquad A'=L_C,\qquad d=\mathrm{Tw}(y_C).
$$

For each $a$, the comparison into any left $Z$ is an equivalence by §2 on both sides. Evaluation at identity commutes since $d$ preserves the actual identity. Put $W$ equal to the decoding of evaluation on $C^{\mathrm{op}}\times Q_C$. Its restriction along $y_C$ is $L_C$ by the coding equations. Lift the identity of $L_C$ through the resulting equivalence of mapping spaces up to a vertical path. Thus we have

$$
e:L_{Q_C}(y_C-,-)\longrightarrow W,\qquad y_C^* e\circ \mathrm{Tw}(y_C)\simeq 1 .
$$

The type of this lift with its path is contractible by the path fiber calculation. This is an actual map over both variables. In particular at $(a,y_C a)$ it sends the identity to the identity up to the specified path.

For fixed $a$ compare $e$ with the following map from the ordinary underobject of $y_Ca$ to $W(a,-)$ over $Q_C$. Take a transformation, act by its transport on the identity at $a$, and retain the resulting element. It is an ordinary map by the parameter version of §1. On the center its value is homotopic to identity by the transport unit law. Hence it is vertically homotopic to $e$ precomposed with $u_{y_Ca}$, since evaluation on that underobject is trivial. On vertical fibers this comparison is precisely the last equivalence of §2. Therefore $e$ is a vertical equivalence by the two left tests and vertex detection. This proves functorial Yoneda with the specified evaluation, together with its inverse and paths as maps of tables. At a larger code level one may classify the left hand side too and use §1 to obtain an invertible transformation of codes. There is no need to resize the left hand side into the level of the right hand side.
