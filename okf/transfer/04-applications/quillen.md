---
type: research-note
title: "Section restriction, Quillen A and the fibration comparison"
---

[Transfer & promotion](../index.md) · [Source-faithful HCFP benchmark upgrades (A0–A4, Q1–Q5, H1–H4)](index.md) · Next → [stability](stability.md)

# Section restriction, Quillen A and the fibration comparison

**Assumption tags for every claim Q1-Q5. External choice** as in A0, no internal choice. **Vertex detection** absent as a premise. **Strict pullbacks** absent apart from A0 computations. **Universe hierarchy / resizing** A0, no resizing. Keep the flat slice and all further flat changes. For the closed application $|-|$ takes values in spaces. Internally it is simplicial realization in the slice. All categories and maps in the finite terms are bottom-small with A0 presentations. The presheaf calculations use P1 at the common bound. In particular realization of a bottom input is bottom-small by the small simplicial index, and a relatively small right family over a small base has small total. In larger semantic instances run the arguments at their own heights.

## Q1. Finality, with necessity

Fix $u:A\to B$. In D use the generator $H$ over $b:B$ and the negative coordinates $u:A\to B$ and $k:\Pi_{b:B}H(b)$. Return $\lambda a.k(ua)$. For cocones form the same proof with body $H_C(Fb,c)$ using $F:B\to C,c:C$. A0 gives strict X for the positive products with no O extras. For the first case realize the generator by a right family, hence on all of $B$, then realize $k$ by the universal section over its product parameter. For the second use the arrow fiber of the incoming slice with the actual target $c$, pulled back by $F$. A0 identifies restriction in both cases. The parameter of sections is groupoidal in the first case since a right family raised to a power is right by the final interval comparison and its fiber over the base map is then right over a point.

Write $y_B$ for incoming Yoneda. Form in presheaves of groupoids

$$
W=\mathrm{colim}_{a\in A}y_B(ua),\qquad W(b)\simeq|b\downarrow u|,\qquad e:W\to 1.
$$

Pointwise colimits and the total formula of Martini and Wolf 4.3.1-2 and 4.4.1 give the middle equivalence. The left family on $A$ is the pullback of the outgoing slice. Its leg sends $\alpha:b\to ua$ to the point represented by $(a,\alpha)$. A base edge acts by precomposition, with the triangle of A0. For every presheaf $H$, mapping out and evaluating at identities gives

$$
\mathrm{Map}(W,H)\simeq\lim_{A^{\mathrm{op}}}H(ua)\simeq\mathrm{Map}(1_A,u^*H).
$$

The first equality uses that a cocone into a fixed target is a section of its incoming family, hence the limit of these mapping groupoids. The identity of $W$ gives the section $\eta_a$ represented by $(a,1_{ua})$. A map $k:1_B\to H$ precomposed with $e$ goes to $k(ua)$ since $u^*e\circ\eta$ is the unique endomorphism of the terminal family. This calculation of the precomposition map identifies it with the extracted restriction, naturally in families and their maps.

Thus the following conditions are equivalent.

* All outgoing commas $b\downarrow u$ have terminal realization.
* Restriction is invertible on sections of all small right families.
* For all allowed $F$, restriction on cocones with each apex is invertible.
* For every such diagram with both colimits the comparison $\mathrm{colim}_A Fu\to\mathrm{colim}_B F$ induced by the restricted legs is invertible.

Here the last two tests include $\Omega$ at the next height and $F=\mathrm{Map}_B(b,-)$ in each context. Indeed the first condition makes $e$ invertible by generalized evaluation. Conversely testing restriction with $H=W$ gives a left inverse in the sense $ke\simeq 1_W$, and $ek\simeq 1$ by terminality. Cocones for locally small targets are the right-family instance (increase the groupoid bound if needed). Restriction commutes with postcomposition in the apex by substitution. Consequently a representing colimit on either side represents on the other, transporting the cocone by restriction or its inverse with the path. The comparison is the transpose of the restricted legs, hence invertible by cancellation on all outgoing maps. Finally the stated test diagrams have colimits $|b\downarrow u|$ and $|b\downarrow 1_B|$ by the total formula, and the latter contracts by the initial identity. This proves necessity. The same argument factors a selected cocone comparison through the actual map of representing problems, so one may keep independently specified legs when their paths are given.

Taking the constant point diagram proves $|u|$ is an equivalence under finality. The converse to this consequence alone fails for the first point of $[1]$, whose comma at the last point is empty. Reversal gives initiality for limits with $u\downarrow b$ and comparison $\lim_B F\to\lim_A Fu$. The last inclusion in $[1]$ is final but fails this initiality test at zero. These are the Quillen A and opposite comparisons of the archived benchmark, in agreement with the convention of Gratzer, Weinberger and Buchholtz 5.6 and 5.12-13. In the closed presentation the right section test is the cofinality test of Phase II Cofinality Applications 3 by the row comparison there. Thus HTT 4.1.3.1 also identifies it with the join-slice condition. No pullback of a raw categorical replacement over an arbitrary map is assumed.

## Q2. The map to a homotopy pullback

Let $g:Y\to B$. The comma $g\downarrow u$ has projections to $Y,A$ and a directed cell from their images under $g,u$ in that order. Write

$$
c_g:|g\downarrow u|\to |Y|\times_{|B|}|A|
$$

for the map whose path is that cell after groupoid completion. For the categorical pullback $P_g=Y\times_B A$ there is an inclusion functor $i_g:P_g\to g\downarrow u$ using its specified equivalence. The comparison of the original square is $d_g=c_g|i_g|$ by construction. Here inclusion means the functor picking the invertible base arrows, with their identification. These arrows form a union of components on objects and all compatible squares between them.

**Finite operation.** Take generators $Y,A,B,K$, maps $g:Y\to B$, $u:A\to B$, $r:B\to K$, and the ordinary comma coordinates $y:Y$, $a:A$, $\alpha:H_B(gy,ua)$. Return the triple in

$$
\Sigma_{y:Y}\Sigma_{a:A} H_K(r(gy),r(ua))
$$

with the given first two entries and edge $t\mapsto r(\alpha@t)$. Transpose over the comma sum. To use the original square add a parameter object $P$ and its two projections and comparison edge as product coordinates and substitute that triple. This is a negative context and positive result by A0, with empty O telescope. The use of a directed edge avoids any assumption of a negative path coordinate. Interpret $K$ by the constant groupoid $|B|$ and $r$ by its unit on $B$. Interpret $P$ by the categorical pullback and its edge by the equivalence furnished by the pullback cone, read as an arrow by completeness. The input projections and cell are realized jointly by this cone with the endpoint identifications. The term itself does not enforce invertibility of the input cell.

The two projections then map by their realization units to $|Y|,|A|$. For a constant groupoid the interval power is equivalent to that groupoid by constant insertion since the ordinal realizes to a contractible space. Its endpoint map thus presents the diagonal, with the interval giving the path. The unit squares for $g,u$ transport the two endpoint identifications to $|g|,|u|$. The resulting map into the constant pullback transposes under realization to precisely $c_g$ or $d_g$. This proves comparison of the actual cell using A0, before any equivalence claim. In particular $d_g$ retains the square homotopy even if the chosen presentation commutes strictly.

## Q3. Replacing the second functor for comma tests

Let $R\to B$ be the right family classified by $W$ of Q1. The section $\eta$ gives $j:A\to R$ over $B$. For every small right family $N$, restriction

$$
\mathrm{Map}_B(R,N)\to\mathrm{Map}_B(A,N)
$$

is invertible, where these are spaces of functors over $B$. Indeed identify the left side by right classification and the right by sections on $A$. The formula for $\eta$ in Q1 identifies this very map. Taking $N=B\times K$ for arbitrary flat groupoids $K$ proves $|j|$ invertible by Yoneda.

We need more than the latter fact. We prove that $|g\downarrow u|\to|g\downarrow R|$ induced by $j$ is invertible for every $g$. Write $M=g\downarrow 1_B$ with $\pi:M\to B$ the target projection. For a flat groupoid $K$ form in simplicial objects the dependent product $N=\Pi_\pi(M\times K)$. For $V\to B$ maps over $B$ to $N$ are exactly maps $V\times_B M\to K$. This is again a small right family at a bound containing $K$.

To prove the last assertion test the final comparison at any $v:Z\times[1]\to B$. The pullback of $M$ consists of $(z,t,y,\alpha:gy\to v(z,t))$. Inclusion of the part at one has a retraction by postcomposing to time one. There is a deformation of identity to inclusion after retraction, over $Z$, using time $\mathrm{max}(t,s)$ and the segment from $t$ to this value. The segment is the monotone map $r\mapsto\mathrm{max}(t,\mathrm{min}(s,r))$. The universal spine comparison in the power gives the composite and its triangle, with the unit identifications on $s=0$ and $t=1$. Equivalently compose the arrow into $v(z,t)$ with the natural transformation from that endpoint to the new endpoint, in the power on all the variables. At the final part the unit triangles identify the retraction after inclusion with identity. Mapping to $K$ therefore gives inverse equivalences by interval contraction. This is the final comparison by transposition. The right-family criterion applies on the categorical base $B$, in particular the total is categorical. Testing the preceding restriction along $j$ with this $N$ and transposing proves the asserted equivalence by mapping out to every $K$. The maps used are induced by $j$ on the comma and hence preserve its projections and directed cell. The proof does not claim that $j$ stays an equivalence on ordinary pullbacks.

## Q4. Quillen B with the comparison specified

The following are equivalent, with all tests in further flat contexts.

1. Every $v:b\to b'$ induces an equivalence $|b'\downarrow u|\to|b\downarrow u|$ by precomposition.
2. $c_g$ is invertible for every $g$.
3. $c_b$ is invertible for each generalized point of $B$.
4. $d_g$ is invertible for every left fibration $g$.

In fact 1 also implies invertibility of $d_g$ for every cocartesian fibration $g$. For a cartesian fibration $u$ it implies that for **every** $g$. We use a cartesian fibration in the sense of coherent cartesian lifts, equivalently in this setting the final gap has the right adjoint section of VI Applications 3. Local existence on all generalized gaps with the full arrow competitor test suffices there. Use the dual for cocartesian lifts.

**First reduction.** If $u$ is cartesian, $|i_g|$ is invertible. Send $(y,a,\alpha)$ to $(y,\alpha^*a)$ with its specified base comparison. The cartesian lift supplies a transformation from inclusion of this image to the original triple, and at an invertible $\alpha$ it is an equivalence. Indeed the inverse base arrow gives an inverse by the cartesian factorization test and pasting, or apply that test on mapping spaces since composition with the base arrow is invertible. These transformations are coherent by the gap section. Realization gives both inverse laws. If $g$ is cocartesian push $y$ forward instead and reverse the transformation. This proves the same conclusion. In particular it applies to $R$ in place of $u$ because a right family has cartesian lifts by its final comparison.

**Descent.** Under 1 the simplicial map $R\to B$ is cartesian on every ordinal operator. Indeed the fiber on a simplex is $W$ at its last vertex by the right comparison. Restriction is transport back along the segment from the new last vertex to the old one, by restricting first to that edge and cancelling the final identifications. These transports are exactly 1 by Q1. Apply HTT 6.1.3.9(4) and 6.1.3.10 to the two augmented realization diagrams. Both are colimit diagrams and the transformation before augmentation is cartesian. It follows that

$$
R_n\simeq B_n\times_{|B|}|R|
$$

via the actual augmentation, for every $n$. Pulling back along $Y$ and using universality of colimits shows that $|Y\times_B R|\to |Y|\times_{|B|}|R|$ is invertible. The map is the augmentation comparison since the levelwise pullbacks retain both legs and their homotopy. Apply the first reduction to $R$, then Q3 to both comma and target of $c_g$. The square comparing the two $c_g$ maps commutes by the universal comma arrow and the path over $B$ of $j$. This proves 2, and the first reduction gives the stated consequences including 4.

**Necessity.** Condition 2 gives 3. For $v:b\to b'$ the square on $c_{b'},c_b$ compares comma precomposition with path transport between fibers of $|u|$ by precomposing with the realized $v$. The homotopy is the realized composition triangle. Transport is invertible, proving 1 from 3. Finally take for $g$ in 4 the outgoing slice at $b$ with target projection. Its pullback is $b\downarrow u$. Its realization contracts by identity insertion, and the arrows out of $b$ give the homotopy from the constant map at $b$ to the target projection. Under this contraction the image of the square comparison is exactly $c_b$. Thus 4 implies 3.

## Q5. Exact scope of fibration base change

For cartesian $u$, restriction from the fiber $A_b$ into $b\downarrow u$ induces an equivalence on realizations by the first reduction. For an arrow $v$ the transition in Q4 on an inserted object at $b'$ gives $(a,v)$, and the retraction takes this to $v^*a$. The comparison is the cartesian lift over $v$, natural in the fiber. Thus equivalence of all realized reindexing maps is necessary and sufficient for $d_g$ to be invertible for every $g$, even necessary if it holds only for every generalized point as tester. Equivalences of fiber categories suffice. They are stronger than required, as the cartesian construction on $[1]$ with contravariant transition $[1]\to 1$ shows. Its fibers both realize to points, and the transition fails to be fully faithful. Concretely adjoin one initial object to $[1]$ over zero, with the old chain over one. Arrows from that initial object give the cartesian lifts from the lower fiber test. Reversal preserves realization by reversing ordinal operators. This gives the covariant version for cocartesian $u$ with $u\downarrow b$ and postcomposition, and cartesian testers for general $u$.

The realized transport test cannot be discarded. The right family over $[1]$ with two points over zero and one over one, restricting to the first point, has total the disjoint union of an interval and a point. The fiber at one misses a component of the homotopy fiber after realization. Conversely taking $u$ the last point of $[1]$ makes both outgoing commas contractible, but pulling back along the first point gives the empty category with nonempty target homotopy pullback. Thus local constancy of the weight for a general functor controls the comma replacement. Precisely under that condition, for any specified $g$, the additional necessary and sufficient test for the original square is invertibility of $|i_g|$ by Q2 and cancellation. The two lifting constructions prove it without presupposing the square conclusion. Even without uniform constancy, Q3 and the first reduction for $R$ reduce the comma comparison for an individual $g$ to the ordinary pullback comparison for the right replacement. Marks impose the M4 and P11 tests on actual lifts. Marking every edge in either failure changes neither realization.

**A criterion without either lifting hypothesis.** There is also an exact test for $d_g$ to be invertible for *all* categorical $g$, even when the comma comparison is not being assumed. For each generalized simplex $b:[n]\to B$ in its flat context form the actual pullback and put

$$
D(b)=|[n]\times_B A|.
$$

Require for every ordinal operator $\theta:[m]\to[n]$ that $D(b\theta)\to D(b)$ induced by $\theta$ be invertible. It suffices to require all vertex inclusions into all simplices, by composing each operator with a vertex of its domain and cancelling. This is a condition on realized pullbacks of whole strings. Necessity follows from naturality of $d$ since every map of nonempty ordinals realizes to an equivalence. The tests use just categorical nerves of ordinals in the given slices.

Here is a proof of sufficiency which also identifies the comparison. Form $D_n$ in the flat slice over $B_n$ by applying the formula to the tautological simplex. This notation is local to this proof. It reindexes by universality of realization. For $\theta$ the canonical map from the pullback of $D_m$ to $D_n$ over $B_n$ is invertible by hypothesis. The maps compose coherently by functoriality of pullback and realization. Invert them to get a cartesian transformation $D_\cdot\to B_\cdot$ of simplicial diagrams. More explicitly the assignments already give a point of the limit of the slice cores over the simplicial diagram of bases, using the paths from the pulled objects to the source objects. All higher comparisons are present because the original maps were functorial on strings and all their edges lie in those cores. A point of this limit is a coherent family of objects identified with their pullbacks. Reading the identifications in the opposite direction gives the cartesian arrows to the target objects by pullback projection, with all compositions. This is inversion in groupoids, independent of any selection of unrelated inverses. By the descent calculation of Q4 this exhibits an object $D_* = |D_\cdot|$ over $|B|$ pulling back to $D_n$ on each $B_n$.

For a simplicial object $Y$ over $B$ compare two colimit-preserving constructions with values over $|B|$,

$$
Y\mapsto |Y\times_B A|,\qquad Y\mapsto |Y|\times_{|B|}D_* .
$$

They preserve colimits by universality of pullback and the realization adjunction. On a family $U\times[n]$ classified by $U\to B_n$ the first is exactly $D(b)$ over $U$, and the second is its descent identification since projection $|U\times[n]|\to U$ is invertible. The map $U\to |B|$ used here is the augmentation on the simplex, equivalently the realized evaluation after that projection is inverted. The two agree because the realization cocone on the simplex identifies the image of every restriction with the image of the original simplex. These comparisons respect flat changes and ordinal maps by the definition of the inverted transitions.

For detail on extension to $Y$, resolve it by the simplicial diagram with degree $r$ the coproduct over strings $[n_0]\to\cdots\to[n_r]$ of $Y_{n_r}\times[n_0]$. The map to $Y$ is evaluation after the string. Faces use the first ordinal map, composition or the final restriction of $Y$, and degeneracies insert identities. In degree $k$ of the object being resolved one has in addition a map $[k]\to[n_0]$. Prepending $[k]$ with this map and the new identity gives an extra degeneracy, also from the augmentation $Y_k$. Deleting the new term is identity, and every later face or repetition commutes with prepending by the shifted index. These identities contract the augmentation on realization, since adding the new initial vertex gives a cone on every simplex compatible on the other faces. Thus the resolution realizes to $Y$, also over $B$. The comparisons on its terms give a natural equivalence of the two constructions. At $Y=B$ it identifies $|A|$ with $D_*$ over $|B|$. The equivalence also lies over $|Y|$ by construction on the same resolution. Naturality for $Y\to B$ therefore identifies the original $d_g$, including its path, with an equivalence. This proves sufficiency even for simplicial testers. For cartesian or cocartesian $u$, Q4-Q5 reduce this whole condition to the respective transition test on fiber realizations.
