---
type: research-note
title: "Relative active arrows, restriction and base change"
---

[Infinity-operads & HA](../index.md) · [Relative envelopes, operadic left Kan extensions and Day convolution (E1–E10, EN1–EN4)](index.md) · Next → [operadic-extensions](operadic-extensions.md)

# Relative active arrows, restriction and base change

Throughout, $B$ is the complete finite pointed base of OP1. Operad letters denote total categories. Write $P_{\mathrm{act}}$ for the wide subcategory of active maps. In contrast $\mathrm{Act}(P)$ is the full arrow subcategory on active **objects**, with all squares. A color lies over $1_*$. A subscript $Y$ on a category over an operad indicates the fiber at that object.

**Assumption tags on E1–E4 and every argument, example and consequence.** **External choice** allows classical spaces, small models and replacements. There is no chosen system of lifts in the input. **Vertex detection** uses chain categories or Stage 3 relatively local reconstructions, G1 with arbitrary parameters, K1–K4 and V1–V4. **Strict pullbacks** are absent. Use derived fibers including their identifications, with categorical fibration representatives in the quasicategory comparison of K2. **Universe hierarchy / resizing** uses bottom-small sites and $B$, nested strongly inaccessible bounds, all totals and mapping data small at $i$ unless a higher common bound is declared. Finite diagrams, slices, full restrictions and powers by small shapes stay there by the degree bounds and closure under small products and sums. Codes live at $i+1$, contexts at $j\ge i+1$ with collection room, coding the classifier at $i+2$. Raise the common level for a larger target or parameter. No resizing. **Inert/active** uses OP1–OP4 including empty lists. **Presentability** is unused.

## E1. The relative mapping category

Take an operad map $q:A\to P$. Use K7, with $W=W_P(A)$, source $s:W\to A$, target $r:W\to P$ and identity insertion $j:A\to W$. Thus $r$ is fully cocartesian with relative tuple equivalences. Its universal edges are the squares with inert $A$-leg. To be inert in $W$ they must also have inert target leg in $P$. In particular $j$ preserves inert edges and is fully faithful. There is a natural arrow $d:js\to 1_W$ with component over the label $a:qx\to Y$, with identity source leg. This is the square from the identity of the source to the given arrow. Precomposition of a line with minimum on the square constructs this transformation naturally in the line. In particular $d$ is universal pointwise and $dj$ is constant.

For **any** fully cocartesian family $t:D\to P$, mark its universal arrows above inert edges of $P$. Write $c$ for preservation of all relative universal arrows and $M$ for sending inert edges to the specified mark. Take full categories on such objects, with arbitrary transformations over $P$. Then

$$
j^*:\mathrm{Fun}^{c}_P(W,D)\ \simeq\ \mathrm{Fun}^{M}_P(A,D).
$$

For $P$-monoidal $D$ the target is $\mathrm{Alg}_{A/P}(D)$ by K2. This recovers HA 2.2.4.9 for its stated fibrations. The proof extends Stage 3 O5. The operadic tuple condition on $D$ is unnecessary for this argument.

Here is the parameter calculation used in the proof. Restrict the arrow category of $D$ to the full subcategory $U$ of universal arrows. The map to $D\times_{P,\mathrm{ev}_0}\mathrm{Fun}([1],P)$ given by start and projection is an equivalence. It is essentially surjective by transport. For two lifts $e,e'$ a morphism above a given start arrow $k$ and base square asks for an end arrow with a triangle comparing its composite with $e$ to $e'k$ over the prescribed base homotopy. Its space is contractible by the precomposition pullback for $e$. This proves full faithfulness including all square paths. Pulling back to any functor problem gives the corresponding equivalence of parameterized choices. In particular a comparison of solutions over identical data has a contractible space when the comparison over the data is included.

Write $R=j^*$. For $H$ on the right lift $rd:qs\to r$ with start $Hs$. Take the product of $W$ with the entire right category as parameter, using evaluation. End evaluation gives a functor $L$ with

$$
(LH)(x,a)=a_!H(x).
$$

On a square with legs $h,u$ it uses the end arrow whose composite with the first lift is the second lift after $Hh$, over the square $ua\simeq a' qh$. For a universal square $h$ is inert, so $Hh$ is universal. Composition and cancellation of the initial universal edge prove universality of the end arrow by pasting the mapping pullbacks. Conversely a preserving functor restricts as asserted because $j$ sends inert edges to universal arrows above inert edges. Equivalently, a functor out of $W$ preserves all lifts exactly if its restriction passes the mark test and it preserves $d$. Use the naturality square of $d$ for sufficiency.

On the right the lift at $j$ gives $\eta:H\to RLH$ over identities, hence an equivalence. On the left, for $G$ preserving lifts, $Gd$ solves the lift problem with start $Gjs$. Comparison from the chosen solution to $Gd$ gives $\epsilon:LRG\to G$, an equivalence with $\epsilon_{(x,a)}$ carrying the chosen lift into $Gd_{(x,a)}$. Both comparisons are natural by the parameter calculation. The first triangle $R\epsilon\circ\eta R\simeq 1$ is the comparison at $dj$. For the second, the composite $\epsilon L\circ L\eta$ precomposed with the chosen lift for $H$ equals $(LH)d$ after $\eta_Hs$ by the defining squares. This is that same lift by its naturality along $d$ and $sd=1$. The parameter calculation identifies the composite with identity. For $G,G'$ the inverse on mapping spaces sends $\tau:RG\to RG'$ to $\epsilon_{G'}\circ L\tau\circ\epsilon_G^{-1}$. The triangles and naturality give both inverse laws for arbitrary such $\tau$ with all higher parameters.

The two marks cannot be interchanged. Take $A=P=B$. A color of $W_B(B)$ is a finite set of inputs. A map over $f$ gives for each output a function from the disjoint union of its incoming sets to the outgoing set, by K7. Use the maximum tensor on $0<1$ with unit zero. Sending each set to one, or sending it to one exactly when nonempty, gives inert-preserving functors on tuples. Indeed in the second case a nonempty incoming union forces a nonempty target, and in the first case every output bound holds. The two restrictions agree on singleton inputs. At the empty set the values differ, and the first functor fails to preserve the empty universal fold. Thus restriction from merely inert-preserving functors need not even detect distinct equivalence classes of objects with the same image.

## E2. Functoriality and the adjunction

For a commuting square with horizontal operad maps $A\to A'$ and $P\to P'$ denoted $f,b$, apply $f$ to the starting object and $b$ to the label, inserting the commuting equivalence at the source. Activity is preserved because the maps lie over $B$. This defines a map to $W_{P'}(A')$ above $b$ carrying universal squares to universal squares by their source legs, and inert squares to inert squares. Equivalently it is strong into the pullback along $b$. The pullback is monoidal by transport and the relative tuple test. This construction respects identities and composites with their coherences because it is induced on the limit diagram by the arrow functor, full restriction and evaluation. At fixed $P$ it acts on all over-base transformations by their source legs and identity on label targets, using the supplied paths in $P$. For variable bases each compatible transformation of squares supplies the corresponding transformation on labels by evaluation, including the transformation on target legs.

At fixed $P$, E1 is natural contravariantly in $A$ and covariantly in strong maps of targets. Restriction commutes with these operations by $j$. For the inverse, precomposing the lift, or applying a strong map to it, produces a solution for the new data. Comparison in $U$ supplies the coherent identification. This gives the left adjoint to forgetting to operads over $P$, with unit $j$ and counit $W_P(D)\to D$ evaluating transport on the identity functor for $P$-monoidal $D$. The triangles here are transport on identities and, at $W_P(A)$, transport of $jx$ along $a$ by $d$. They are the comparisons of E1 with those inputs. For maps between envelopes, preserving the replete identity images in addition to all transport recovers exactly the maps of operads between the inputs, on whole functor categories. Indeed restrict, then factor through the fully faithful $j'$ using K7 including detection of inert edges. For $P=B$ this is the absolute theorem with the Stage 3 identity-image constraint. No assertion that every strong map respects these images is needed.

## E3. A comparison for a specified input

For $b:Q\to P$ put $A'=A\times_P Q$ as in K7. The square of projections gives a canonical strong comparison over $Q$

$$
k_b:W_Q(A')\longrightarrow W_P(A)\times_P Q.
$$

It is also the E1 extension of the pulled-back identity inclusion. In particular $k_{bc}$ for $c:R\to Q$ is identified with $c^*k_b$ after the comparison for $c$ on $A'$, including all iterated comparisons by E2. Pulling a strong extension back and precomposing with $k_b$ gives the extension of the pulled-back map. This formula does not need $k_b$ invertible.

For $Y\in Q$ write $S_Q(Y)=(Q_{\mathrm{act}})_{/Y}$ with source to $Q$ and define $S_P$ similarly. The fiber comparison is exactly

$$
A\times_P S_Q(Y)\longrightarrow A\times_P S_P(bY).
$$

Indeed a vertical square compares labels to a fixed output. Its other leg is active since composing with an active arrow cannot restore a discarded input. The identification on higher diagrams follows by the arrow pullback with fixed target, that is the slice with all triangles. Thus the fiber functor is induced by $b$ on slices. The following conditions characterize essential surjectivity and full faithfulness respectively.

* For every $x\in A$ and active $a:qx\to bY$ there are $l:U\to Y$ active, an equivalence $e:qx\simeq bU$ and a path $bl\circ e\simeq a$.
* Take two lifted labels $(x,e,l)$ and $(z,e',l')$ ending at $Y$, with domains $U,V$. For each active $h:x\to z$ put $g=e' qh e^{-1}$. Require an equivalence

$$
\mathrm{Map}_{S_Q(Y)}(l,l')\times_{\mathrm{Map}_P(bU,bV)}\{g\}\longrightarrow\mathrm{Map}_{S_P(bY)}(bl,bl')\times_{\mathrm{Map}_P(bU,bV)}\{g\}.
$$

The right space is the path space from $bl'g$ to $bl$. The left includes the arrow lifting $g$, the lifting path and the triangle upstairs. The second test is imposed even for identity $h$. In both conditions it suffices to use colors $Y$.

Indeed an equivalence on the right of the fiber comparison can absorb a change in $x$ by transporting the identification $e$, giving precisely the first test. For the second, map both vertical mapping spaces to $\mathrm{Map}_A(x,z)$ and take fibers at $h$. Inactive $h$ gives two empty fibers. The remaining comparison is exactly the displayed test, and an equivalence over a space is equivalent to equivalences on its fibers. Relative tuple equivalences identify all fiber comparisons with products of those for colors because $k_b$ respects inert transport. A strong map is fully faithful on totals exactly when it is so on fibers, since mapping spaces over $u$ are vertical mapping spaces out of $u_!$ and total equivalences on homs over a base space restrict to equivalences of fibers. Essential surjectivity on totals reduces to that on fibers by transporting along the projected equivalence. This proves the tests also separately.

## E4. The uniform boundary

The comparison is invertible for **all** inputs over $P$ precisely when

$$
S_Q(Y)\longrightarrow S_P(bY)
$$

is an equivalence for every color $Y$. Indeed take $A=P$ in E3 for necessity. Sufficiency follows by pulling these equivalences back over $P$. By the same argument with $A=P$ and tuples the slice test then holds for all objects. One sufficient condition is full faithfulness of $b$ with image closed under domains of active maps into that image. On slices, lift the domain up to equivalence and use full faithfulness on the arrow for existence. Apply it on both mapping spaces defining each triangle fiber for full faithfulness.

More intrinsically this uniform condition means that $b_{\mathrm{act}}:Q_{\mathrm{act}}\to P_{\mathrm{act}}$ is a right fibration in the derived sense, namely existence of cartesian lifts with every edge cartesian. Here are details so that the meaning is independent of strict lifting conventions. If all slice comparisons are equivalences, for active $l:U\to Y$, $v:T\to Y$, fullness on the space of triangles from $v$ to $l$ gives

$$
\mathrm{Map}_{Q_{\mathrm{act}}}(T,U)\times_{\mathrm{Map}_{Q_{\mathrm{act}}}(T,Y)}\{v\}\simeq\mathrm{Map}_{P_{\mathrm{act}}}(bT,bU)\times_{\mathrm{Map}_{P_{\mathrm{act}}}(bT,bY)}\{bv\}.
$$

These are the fibers testing cartesianness of $l$. Slice surjectivity supplies lifts with identified domain downstairs. Conversely cartesianness gives the same comparisons and existence gives essential surjectivity. In particular the condition only tests the active categories. For instance take two colors with only their unary identities and collapse them to one color with only its unary identity. Each active slice at a color on either side is terminal, since a single input of the very same color is required. The operad map fails fullness between the two distinct colors. Still every envelope pulls back along it.

Two small examples separate the issues, taking $A=P=B$. First take the one-color operad with just identity unary operations. In each active slice at a color only a singleton domain occurs, with a unique arrow. Its image in finite sets over a singleton is fully faithful and misses the empty domain. Second take $Q$ the maximum tensor category of E1, with projection to $B$. Every finite arity has a label into either color by using all zeros, including the empty arity. Yet the two unary labels $1\to1$ and $0\to1$ have no triangle in that order, while their images admit one. This is a failure of full faithfulness even for fully cocartesian $b$. Thus neither reindexing the direct classifier nor just finding labels suffices.

The proofs of E3–E4 use the slice itself, with its noninvertible arrows. No discreteness of operation spaces or truncation of the starting identifications is assumed.
