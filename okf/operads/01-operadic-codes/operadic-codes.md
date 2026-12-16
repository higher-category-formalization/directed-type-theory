---
type: research-note
title: "Which operads have direct category codes?"
---

[Infinity-operads & HA](../index.md) · [Operadic codes, substitution criteria and fold tests (K1–K7, OP1–OP4)](index.md)

# Which operads have direct category codes?

## Theorem and standing assumptions

Let $B$ be the complete nerve of a skeleton of $\mathrm{Fin}_*$. Write $n_*$ for the pointed set with $n$ ordinary elements and use $M$ for the inert mark. An operad below is the total category with its projection, so that a map $q:A\to P$ of operads lies over $B$. Write $C=A_{1_*}$.

**Classification theorem (K1–K6).** The relatively $i$-small operads over $B$ are exactly the sections of the relative partial classifier satisfying the two tests of K1, understood on cores. Maps are preserving functors of the decoded families. Such an operad is decoded directly by a diagram $B\to\mathrm{Cat}'_i$ precisely when the following holds. For every finite list $w$ in $C$, including the empty list, there exists an operation $h:w\to t$ inducing equivalences for all colors $z,b$

$$
\mathrm{Map}_C(t,z)\longrightarrow\mathrm{Mul}_A(w,z),\qquad \mathrm{Mul}_A((t,b),z)\longrightarrow\mathrm{Mul}_A((w,b),z).
$$

Both arrows substitute $h$, retaining the identity of $b$ in the second. Here $(w,b)$ means concatenation. Equivalently test only binary and nullary lists $w$ but allow **every** finite list in place of $b$, including the empty one. On this locus the direct classifier recovers exactly the strong maps, detected among lax maps by preservation of binary and nullary lifts. K3–K4 give the relative criterion over $P$ with unrestricted additional inputs. K7 applies it and the inert calculus to the first relative envelope construction.

**Assumption tags for all statements including examples and corollaries.**

* **External choice.** Classical spaces and external small presentations, model replacements, and a fixed skeleton of finite sets. Existence of lifts or representing operations is local to each test. No simultaneous choice of a cleavage or internal choice.
* **Vertex detection.** Use Stage 3 R2–R6, Y1 and G1 on chains and their relatively local reconstructions, V1–V4 for categorical models. Test ordinary edges against all continuations. The coherent lift follows from the equivalence on the full space of starts. No inference about arbitrary weak ambient families.
* **Strict pullbacks.** All categorical products over a base and spaces over a specified arrow are derived. Include the path between composites in a square. Strict representatives enter only under the fibration checks of K2.
* **Universe hierarchy / resizing.** Nested strongly inaccessible heights with bottom-small sites and $B$. Relative smallness at $i$ in every simplicial degree includes operations, not just the categories at vertices. Unless stated otherwise take $A,P$ small at $i$, contexts at $j\ge i+1$ and larger collection room. Codes and universal totals at $i+1$, a universe coding that classifier at $i+2$. No resizing.
* **Inert/active.** Take the full operadic axioms of K1 from K2 onward unless a weaker input is specified. Distinguish the inert mark from the mark of all cocartesian edges. **Presentability.** None assumed or deduced.

The relative classifier, absolute operadic comparison and active test of Stage 3 G1, G3, O1–O2 and V4 are inputs. We detail their use to identify the maps in the criterion. The reduction to one operation at a time, its relative proof and the space-valued reductions below are arguments in this paper. For the ordinary skew multicategory antecedent of K5 see the edition register.

## K1. The two tests and the classifying objects

A pointed map is inert if the inverse image of each ordinary output is a singleton. It is active if every ordinary input survives. Write $\rho_j:n_*\to 1_*$ for projection and $\mu_r:r_*\to 1_*$ for the active fold. Retaining the surviving inputs gives an inert deletion followed by an active map. The retained inputs uniquely identify any intermediate set up to compatible bijection. In a commutative square with inert left side and active right side the top map must kill every input killed on the left. On the other inputs it specifies the unique diagonal, which satisfies the lower triangle by surjectivity of the left side. This also treats arity zero. Permutations are equivalences in $B$, including their action on choices of pointed labels.

Take an iso-inner partial family $p:A\to B$ for $M$. On chains this means relative Segal composition and vertical completeness, with universal lifts at every marked start. Over this complete base the total is complete Segal. Indeed the relative and base spine equivalences compose, and equivalences project to equivalences which completeness identifies with identities up to path, reducing completeness to the vertical test. Conversely maps of complete Segal categories have the relative spine and vertical completeness tests by taking fibers. Universal means that for $e:x\to y$ above $f$ and every $g:p y\to p z$ the following precomposition map is an equivalence

$$
\mathrm{Map}_{A,g}(y,z)\longrightarrow\mathrm{Map}_{A,g f}(x,z).
$$

For general categorical bases this means the fibers of the actual mapping square, including its composition homotopy. Use G1 to pass from this test to coherent transport. Mark exactly these edges over $M$ as inert in $A$. An edge in $A$ is active exactly when its image is active. Every arrow factors by lifting the inert part universally then factoring the arrow through that lift. The remaining factor and triangle form a contractible space. The diagonal argument above also lifts. Given the base diagonal, the top triangle has contractible fillers by universality and the other triangle with its prescribed compatibility is recovered by that same equivalence applied at the bottom target.

For $x\in A_{m_*}$ and $y\in A_{n_*}$ write $y_j$ for the transported color. Impose

1. Every tuple in $C^n$ occurs up to equivalence as $(y_j)_j$.
2. For every $f:m_*\to n_*$ postcomposition with the inert projections induces an equivalence

$$
\mathrm{Map}_{A,f}(x,y)\longrightarrow\prod_j\mathrm{Map}_{A,\rho_j f}(x,y_j).
$$

Testing active $f$ suffices by precomposition with deletion on both sides. At $f=1$, cancel the inert projections from $x$ on the right. The resulting comparison is the action of the projection functor $s_n:A_{n_*}\to C^n$ by its transport squares. Thus $s_n$ is fully faithful, and the first test makes it an equivalence. At zero one obtains inhabitedness and contractible mapping spaces. Conversely $s_n$ equivalences imply tuple realization. If $p$ already has all lifts they imply test 2 as well, by precomposing with the lift of $f$ and its successive projections.

Write $x[j]$ for extraction of the inputs of $f$ above $j$, and $\mathrm{Mul}_A(w,z)$ for maps over the fold from a realization of $w$ to $z$. Taking lists with identifications of their projections gives contractible spaces of realizations by $s_n$. Cancel extraction in each factor of test 2 to get

$$
\mathrm{Map}_{A,f}(x,y)\simeq\prod_j\mathrm{Mul}_A(x[j],y_j).
$$

Extraction for an empty block uses the unique object up to equivalence at zero. Inert maps act by selecting entries since their composites with projections are projections. All comparisons use the actual projection squares.

On a chain simplex $\sigma:J_m\to B$ the fiber of $P_i(B,M)$ is the core of small partial families on $J_m$ for the inverse image mark. G3 identifies its space of sections with the core of partial families, using restriction of the entire family on simplices. Conditions 1 and 2 select a union of components there. This is a test on the decoded section. No relative Segal property of that classifier is needed. The corresponding mapping category is the full subcategory of $\mathrm{Fun}_B(A,A')$ on functors preserving inert edges, with all transformations over $B$. One can compute it by imposing preservation on the restriction to the inert subcategory inside the plain functor problem on all of $B$, with the comparison path on restriction. Inert restriction by itself loses operations. Indeed the wide inert subcategory and $B$ over $B$ have the same restriction. For the first, $g f$ is inert exactly when $g$ is inert for inert $f$, giving its lifts. The mapping test there says that $u$ is inert exactly when all $\rho_j u$ are inert. Both have terminal fibers, but only the second has a binary operation.

By D1–D2 the map $B\times\mathrm{Cat}'_i\to P_i(B,M)$ forgets the all-edge condition. Its image on sections is exactly those partial families with all universal lifts. It is monic on cores because equivalences preserve every universal edge and there is no additional choice of lifts. On that locus classifier arrows preserve all lifts. The full category of such functors and transformations is recovered in degree $k$ by using the target vertical ordinal power by $[k]$ in the classifier edge problem. A path of codes alone sees equivalences.

For size, a small fiber in each degree over a bottom-small degree of $B$ gives an $i$-small total by dependent sum. Finite limits, the countable simplex indexing, powers between these small diagrams and restrictions to components stay small. The collection of small diagrams uses $i+1$. If only the new relative fibers over a larger $P$ are small, charge the base separately and take a common larger bound for total constructions. On the ambient finite-poset sites of Stage 3 use restriction to chains $T$, the right adjoint $E$ and relative reconstruction $R_X Q=X\times_{ETX} E Q$. Require relative locality. G1 compares the marked families and functor categories, and the projection, composition and fiber comparisons above agree on the common chain tests. Thus the results hold there, including after pulling back the classified families. This does not assert operadic Segal conditions on arbitrary new bases.

## K2. Presentations, maps and fibrations

The preceding tests model HA Definition 2.1.1.10. Here are the details behind the change of presentation. For a quasicategory over the ordinary nerve $S$ of finite pointed sets, inner fibrancy of the map is automatic by HTT 2.3.1.5. An inert lift over an isomorphism is an equivalence by dual HTT 2.4.1.5, so the operad projection is a categorical fibration by HTT 2.4.6.5. Under V1–V2 the complete diagram nerve computes the arrow and mapping spaces, and dual HTT 2.4.4.3 compares the outer test with the displayed precomposition map. In detail, restriction of cones on $e$ to its start with apex $z$ becomes evaluation at the start on maps from $e$ to $1_z$ in the arrow category. Evaluation at the end identifies this space with maps from the end to $z$ by the square formula. The remaining evaluation is composition with $e$, compatibly downstairs. This compares the square, and dually the maps to the projected targets. The mapping fibers in $B$ at fixed endpoints are over a discrete space, giving exactly HA's components. The categorical fibration computes derived fibers and starts, so realization up to equivalence gives the stated inert edges by postcomposition. Conversely V4 gives a small categorical fibration representative over $S$ for each complete total, and the comparisons reverse. The naturality on powers and the derived over-base functor fiber in V3–V4 identify the mapping categories of K1 with HA 2.1.2.7.

A **map** $q:A\to P$ preserves inert edges. For a **fibration of operads** in HA 2.1.2.10 the presenting map must also be a categorical fibration. Assuming it is an inner fibration of quasicategories, this is equivalent to admitting actual inert lifts of all inert arrows of $P$ at specified starts. Indeed such lifts of equivalences are equivalences by their images in $S$. Conversely first lift the underlying inert map in $A$. Its image and the prescribed inert arrow differ by a vertical equivalence and a triangle. Lift that equivalence by HTT 2.4.6.5 and fill the inner horn over the triangle. The composite remains inert. This reconstructs HA 2.1.2.22. For example take the inclusion of one color into the indiscrete groupoid on two colors, with only unary operations, and take categories of operators. The nerves give an inner fibration since the target is an ordinary nerve. The inclusion preserves inert edges but misses an isomorphism lift to the other color.

For an arbitrary map use a categorical fibration replacement over a fibrant presentation of $P$. First represent the functor over $S$ using the functor comparison above. Factor over $P$ by a trivial cofibration followed by a categorical fibration. One size-explicit construction interleaves inner horn fillings and adjoining the walking isomorphism along its first vertex for each map of that groupoid nerve into $P$ with specified start upstairs. These attachments are categorical trivial cofibrations by HTT 2.2.5.2 and equivalence of the walking isomorphism with a point. Every equivalence of $P$ extends to such a diagram since it belongs to the Kan core and the edge inclusion into that contractible nerve is a Kan trivial cofibration. Countably many rounds suffice as the source of each lifting demand upstairs is finite. The possible downstairs diagrams form a small space of simplicial data since the walking isomorphism nerve is countable. HTT 2.4.6.5 now applies. Composition to $S$ is fibrant and equivalence over $S$ transfers the two tests and the inert mark. The new projection preserves it by essential surjectivity on arrows up to equivalence. For any operad $D\to P$, powering the fibration by $D$ computes the derived functor fiber by cartesian closedness of the model. Its full restriction to inert-preserving vertices models HA 2.1.3.1.

Invariantly **every** map of operads has the partial family property over $P$ marked by its inert edges. Lift downstairs first in $B$ as above, retaining the identifying path in $P$. For an inert edge in $A$ the precomposition squares for $A$ and $P$ over $B$ are cartesian. Taking the fibers of the comparison between these squares over any continuation in $P$ gives the relative precomposition equivalence. Thus the constructed lifts are $q$-universal. Any other relative universal edge over an inert arrow differs from one of them by a fiber equivalence, hence is inert in $A$. This proves exact equality of the marks and explains why a derived test alone cannot detect a defective strict presentation.

## K3. Substitution over an operad

For $q:A\to P$ as in K2 and an operation $\alpha:q w\to T$ in $P$ over a fold, write $\mathrm{Mul}_{q,\alpha}(w,t)$ for the fiber of $\mathrm{Mul}_A(w,t)\to\mathrm{Mul}_P(qw,T)$ at $\alpha$, where $t$ lies over $T$. A list downstairs means its realization with the given projections. Paths identifying these data are implicit throughout. Write $A_T$ for the categorical fiber of $q$ at a color $T$.

For $Y$ of arity $n$ in $P$ the projections identify $A_Y\simeq\prod_j A_{Y_j}$ by taking fibers of the two tuple equivalences. For an arrow $u:X\to Y$ over $f$, let $\alpha_j$ be its extracted operations. Taking fibers of K1 gives

$$
\mathrm{Map}_{A,u}(x,y)\simeq\prod_j\mathrm{Mul}_{q,\alpha_j}(x[j],y_j).
$$

Indeed the comparison upstairs commutes with that downstairs by preservation of the projecting lifts and cancellation of the extracting lifts. This retains the paths at the $\alpha_j$ even when the spaces of operations in $P$ have higher homotopy.

Here is the composition law needed in the proof. For a continuation $v:Y\to Z$ over $g$ and an output $k$ of $Z$, take the subset $J$ of outputs of $Y$ sent to $k$. Project the intermediate tuple to $J$ and the initial tuple to the inputs of $f$ sent into $J$. The projection of a lift $e$ of $u$ so obtained factors through the latter extraction by its universal property. The residual arrow over the restricted function has precisely the components $e_j$ for $j\in J$, by projecting once more and cancelling extraction. The projection to $k$ of a lift of $v$ likewise factors through the extraction to $J$. Composing the two triangles proves that precomposition with $e$ on factor $k$ substitutes those $e_j$ into the operation at $k$. The same triangles in $P$ give the path specifying the new fiber over $v u$. This includes a discarded output of $u$, which contributes no factor, and $J$ empty, when no substitution occurs.

In particular substitution of one operation $h$ beside identity inputs is defined by assembling the corresponding arrow using the product equivalence and then composing. To substitute a finite family in succession, give each step the next operation on its own block and identities elsewhere. The composite has the specified components by the preceding projection calculation, hence agrees with simultaneous assembly by the product equivalence. This agreement is a comparison of maps of spaces. The inverse images of specified tuples under the product equivalences are contractible, and composition of a string uses the Segal equivalence with that spine. These operations can therefore be performed with the tuples varying, compatibly with projection to $P$. Permutations use the corresponding inert isomorphisms.

## K4. Relative classification and preservation

**Relative criterion.** The map $q$ is fully cocartesian precisely when for every $w,\alpha$ as in K3 there exists $h\in\mathrm{Mul}_{q,\alpha}(w,t)$ for some $t$ over $T$ such that for every list $d$ of extra colors of $A$, color $z$ of $A$ and operation $\beta:(T,qd)\to qz$ in $P$, substitution is an equivalence

$$
\mathrm{Mul}_{q,\beta}((t,d),z)\longrightarrow \mathrm{Mul}_{q,\beta\circ(\alpha,1)}((w,d),z).
$$

Both lists may be empty. With $d$ empty and $\beta=1_T$ this says that the maps from $t$ in $A_T$ represent operations over $\alpha$. Even at $d$ empty a general base can have other unary continuations.

**Proof.** Suppose the test holds. For any active $u$ choose at this start the finitely many witnesses for its outputs and assemble their targets and edge by K3. For any continuation, on each output the precomposition comparison of K3 is successive substitution of the relevant witnesses. At each step the other entries, including any blocks already expanded, give the extra list in the test. The intermediate operation downstairs is obtained by the same partial substitution. Each step is invertible. Taking the product gives universality, also for no outputs. General arrows are handled by lifting the inert first leg of K1 in $A$ over $P$ using K2 and then the active leg. The precomposition equivalences compose. G1 with all edges now supplies the coherent lift. D1 gives the diagram $P\to\mathrm{Cat}'_i$.

Conversely take full lifts. For any $u$ over $f$ and its universal lift $e$, each output of $e$ represents the problem over $\alpha_j$. To see this without cancelling possibly empty factors, postcompose $e$ with the lift of the projection $Y\to Y_j$. The resulting universal edge lies over extraction followed by $\alpha_j$. It factors through the universal source extraction and cancellation of precomposition equivalences shows that its residual arrow is universal over $\alpha_j$. In particular it represents the end-fiber problem. Two representatives for the same inputs are related by a vertical equivalence respecting the operation. Indeed apply their defining equivalences to each other's elements. The two composites act like identities on the elements, hence are homotopic to the identities. The space of comparisons with that action is contractible by the representing equivalence.

Take $h$ a universal lift of $\alpha$, and form the arrow consisting of $h$ and identities beside it over the operation tuple $(\alpha,1)$. Its components represent, so it represents the end-fiber problem by K3 and the fiber product decomposition of the target tuple. A full lift of the same arrow downstairs also represents that problem. The preceding uniqueness argument in the target fiber identifies the assembled arrow with a universal one. Testing it against $\beta$ gives exactly the required equivalence. This also proves that every end-fiber representative over an operation satisfies the test when full lifts exist.

For a fully cocartesian family over an operad $P$ given before its total is known to be operadic, the additional condition is the relative tuple equivalence via its lifts at each $Y$. Necessity was just proved for maps of operads. For sufficiency the relative lifts of inert arrows are universal over $B$ by composing mapping squares. The tuple comparison over $B$ is an equivalence on object spaces by the tuple equivalence in $P$ and the relative fiber equivalences. For the mapping test over $f$, take fibers over each $u$ above $f$ of the comparison with the mapping test in $P$. On the left use full transport to identify this fiber with maps in $A_Y$ from $u_!x$ to $y$. On the right use successive transport along $u$ and the projections to get the product of such maps at $Y_j$. The map is the relative tuple comparison on these maps, hence invertible. This proves both tests and the projection preserves inert lifts by uniqueness. This is the criterion of HA 2.1.2.12–13 in the present model.

**Maps.** A functor over $B$ between operads preserves the inert mark exactly when it preserves projection lifts. For an inert $\delta$ form the comparison $\delta_! Hx\to H(\delta_!x)$ by factoring the image edge through transport. Its projection followed by the projection comparison is the comparison at $\rho_j\delta$, a projection. Hence each component is invertible and $s_n$ detects equivalences, including $n=0$. Conversely projections are inert.

Between two fully cocartesian operads over $P$, an inert-preserving functor over $P$ preserves relative universal edges exactly when it preserves them over every one-output active operation of $P$. Indeed the components of a universal lift over $u$ are universal by the projection and cancellation proof above. The functor preserves their extraction squares. If it preserves those component lifts, the new components represent, so the image represents in the end fiber and is universal by comparison with a full lift. Necessity follows by restriction. This is the strong functor convention of HA 2.1.3.7. For $P=B$ call the inert-preserving maps lax symmetric monoidal and the preserving ones strong. In both cases take full subcategories on the indicated functors, with no new condition on transformations.

## K5. Sharper tests over finite pointed sets

Over $B$ there is only one operation of each arity. Write $h^*_{d}$ for the K4 comparison with extra list $d$. The case $d$ empty is precisely representability by $h$ against unary maps. In fact it already makes the **single fold edge** universal over $B$. An arrow out of $1_*$ either kills the input, in which case all output substitutions are identities on nullary operations, or places it at one output, where the substitution is the representing equivalence. This calculation uses K3 even if there are no other universal active lifts. The issue for full classification is putting a fold beside other inputs.

Suppose all lists have representatives satisfying the single additional color test in the theorem. Any representative of the same list has this property since the comparison of representing elements is an equivalence and substituting a unary equivalence is invertible by substitution of its inverse. We prove $h^*_{d}$ invertible for every representative by induction on the length of $d$, simultaneously for all represented lists. The empty case holds. Write the list as $(b,c)$ with $b$ a color. Let $k:(t,b)\to s$ represent the binary operations. Then $l=k\circ(h,1_b)$ represents $(w,b)$ by the single additional color test and representation by $k$. By K3 the composite

$$
\mathrm{Mul}_A((s,c),z)\longrightarrow\mathrm{Mul}_A((t,b,c),z)\longrightarrow\mathrm{Mul}_A((w,b,c),z)
$$

is $l^*_c$. Its first arrow is $k^*_c$. Both are invertible by induction, so the second arrow is invertible. K4 now applies. The converse is immediate from K4.

Alternatively assume only the existence of binary and nullary operations satisfying $h^*_{d}$ for all $d$. Use identities at length one. At length at least two contract the first pair and then contract the shorter list by induction. The composite passes every extra-list test since substitution first expands the shorter list and then the first pair with all remaining entries beside it. This proves the other equivalence of the theorem. In particular the nullary and binary statement does not require prior representability of higher arities.

If there are colors $[b,z]$ and evaluations inducing equivalences $\mathrm{Mul}_A(w,[b,z])\simeq\mathrm{Mul}_A((w,b),z)$ by adjoining $b$ and evaluating for every $w$, unary representability suffices. Substitution commutes with this equivalence by K3. Repeated removal of the last extra color reduces every extra-list test to unary representation. Under this closedness hypothesis it even suffices to represent the nullary and binary lists.

Finally among lax maps between symmetric monoidal categories it suffices to preserve nullary and binary universal folds. The preceding contraction constructs a representing fold of every positive arity from binary ones and identities. The functor carries each assembled operation to the corresponding assembly since it preserves the projecting and extracting arrows. The image contraction therefore represents by the same proof in the target. Uniqueness handles any other universal fold. Apply the relative preservation result with $P=B$. No binary generation assumption on operations of an arbitrary $P$ has been used.

## K6. Separating examples

We give direct small models. For a finite chain $L$ let $T$ assign a color to each finite list, invariant under permutations and equal to the entry for singleton lists. Require monotonicity in each entry and

$$
T(w_1,\ldots,w_r)\le T(T(w_1),\ldots,T(w_r)),
$$

where the left argument denotes concatenation. Use tuples as objects and a unique arrow over $f$ if $T(x[j])\le y_j$ for all outputs, with no arrow otherwise. The inequality and monotonicity give composition by grouping the inputs at each final output. The rule includes empty blocks and discarded inputs. It gives an ordinary category since composition over the base is unique. Its complete nerve passes K1. Inert selection has identity comparisons on retained entries and precomposition leaves every later inequality unchanged. The mapping comparison is exactly the conjunction of the output conditions. Every list has a representative at $T(w)$ by the order test.

1. **All individual folds can be universal without full transport.** Take $L=\{0,1,3,4\}$, sum with saturation at four, then round up to the next allowed value if necessary. These operations are monotone, and rounding each block up first can only increase the final value. A pair of ones represents at three. With one further input equal to one and target three the expanded triple admits an operation, whereas the list $(3,1)$ does not. Thus K5 fails. Concretely the edge grouping the first pair beside the third input represents in its end fiber, but fails against the next binary fold. No other lift can repair it by uniqueness of the end-fiber representative. The empty operation at zero is stable with every list.
2. **The two reductions in K5 cannot simply be combined.** Take $L=\{0,1,2,3,4\}$. For a list let $s$ be its ordinary sum and $a$ its number of ones. Put $T=\mathrm{min}(4,s-\mathrm{floor}(\frac{a}{4}))$. Increasing an entry by one increases the sum by one and the subtracted term by at most one. For grouping, before saturation the adjusted sum of a block is zero only for all zeros and one only for a single one with zeros. If any block saturates, the outer result is four since the penalty never exceeds the contribution of the singletons. Otherwise the total penalty after grouping is the sum of the block penalties and the penalty for blocks returning one. Each such block left its one unused in the block penalty. Thus the grouped penalty uses disjoint sets of four ones and cannot exceed the flat penalty. This proves the required inequality. Nullary substitution of zero is harmless and binary substitution beside at most one color is ordinary saturated addition. Yet four ones have value three while grouping the first pair gives $(2,1,1)$ of value four. Even with representatives in every arity, checking just binary and empty folds beside at most one extra color misses the defect.
3. **The empty fold matters independently.** On $L=\{1,2\}$ set $T$ equal to the sum capped at two on nonempty lists and to one on the empty list. Grouping can only add contributions from empty blocks, with the completely empty case also satisfying the inequality. All nonempty substitutions pass but inserting the empty representative beside one changes the value from one to two. A model lacking empty representatives altogether is obtained from the commutative operad by allowing only nonempty input blocks at every output. This rule is composition closed and inert selection preserves the block conditions. It has all positive fold lifts but no lift from zero to one.
4. **Lax maps.** Use tuples with block maximum on $0<1$ and empty value zero. Grouping preserves the value exactly so transport is full. The section from $B$ at the tuple of ones has all its comparison arrows by the order and preserves positive folds and inert selection. Its empty comparison is $0\to1$. Conversely on the chain $0<1<2$ with saturated addition and unit zero, the endofunctor sending $0,1,2$ to $0,0,2$ is monotone and the sum of the images is bounded by the image of the sum, with both sums saturated. It thus acts on the category of tuples and preserves inert selection and the empty lift. At $(1,1)$ the binary comparison is $0\to2$. These show the independence of the two preservation tests.

## K7. Application to the relative active-arrow construction

For a map $q:A\to P$ as in K2 take the full subcategory $\mathrm{Act}(P)$ of $\mathrm{Fun}([1],P)$ whose **objects** are active arrows. Its morphisms are all squares. Use the source evaluation to form the pullback and the target evaluation to project

$$
W_P(A)=A\times_{P,\mathrm{ev}_0}\mathrm{Act}(P),\qquad r(x,a:q x\to Y)=\mathrm{ev}_1(a)=Y.
$$

This is HA 2.2.4.1 after the replacement in K2. V1 compares the powers and full restrictions, and the categorical fibration representative of $q$ computes the derived pullback. The total is complete and small at $i$ by K1. The following gives a direct calculation of the marks and the relative tuple test, for comparison with HA 2.2.4.4 and 2.2.4.15.

Over $u:Y\to Z$ the mapping space to $(z,c:qz\to Z)$ is

$$
\mathrm{Map}_A(x,z)\times_{\mathrm{Map}_P(qx,Z)}\{u a\},
$$

with first leg $h\mapsto c\circ q h$. This is the square formula in the full arrow category. Factor $ua=a'm$ in $P$ with $m$ inert and $a'$ active and lift $m$ to an inert arrow $l:x\to x'$ by K2, retaining the endpoint identification. This gives a square over $u$ ending at $(x',a')$. Precomposition by $l$ gives a cartesian square of mapping spaces in $A$ and $P$ by relative universality. For any active $c:qz\to Z'$ the comparison

$$
\mathrm{Map}_P(qx',qz)\longrightarrow\mathrm{Map}_P(qx,qz)\times_{\mathrm{Map}_P(qx,Z')}\mathrm{Map}_P(qx',Z')
$$

given by restriction along $m$ and composition with $c$ is invertible by K1. Explicitly for each base square the diagonal in $B$ is unique. In its component the two restrictions along $m$ are equivalences onto the corresponding components by inert universality, so the space of diagonals with both homotopies and their agreement is contractible. Pasting and taking fibers at $v a'$ for any $v:Z\to Z'$ proves the desired universal property by the mapping formula.

Thus $r$ has full transport. Its universal edges are exactly the squares with inert $A$-leg. Indeed any such square gives the same kind of factorization. Conversely comparison with a constructed lift changes the source leg only by composition with an equivalence. The inert mark of the envelope additionally requires $u$ inert in $P$. Its active arrows are detected by the underlying pointed map of $u$.

To verify the relative tuple condition fix $Y$ over $n_*$. Each object over $Y$ projects to its input blocks with the corresponding one-output labels, since projecting $Y$ and factoring the result first extracts just that block. Conversely concatenate the input lists of any such tuple of labeled objects and realize it in $A$. Realize the prescribed operations in $P$ over the block function by K1. This produces the required label to $Y$, including for an empty tuple. For objects labeled $a,c$ over $Y$, a vertical map is an $A$-arrow $h$ with a path $c\circ q h\simeq a$. On finite sets this requires a function between input sets preserving output blocks, hence a tuple of independent functions on blocks. For a fixed function, K1 splits the space of $h$ into the product of the corresponding block arrow spaces by grouping its target projections. It splits the space containing the path into the product of the one-output operation spaces of $P$. Under these splittings the map $h\mapsto c\circ q h$ is the product of block compositions by K3. Taking the fibers at the projected labels and then summing over the independent functions gives precisely the product of vertical mapping spaces. These are the projection maps themselves by the extracting triangles used for transport. This proves full faithfulness and completes the relative tuple test. K4 identifies a $P$-monoidal operad and its direct code.

Identity labels give a fully faithful inclusion $j:A\to W_P(A)$ over $P$. Over $u$ its mapping formula is the fiber of $q$ at $u$. Its replete image consists of equivalence labels, since such a label gives an equivalence from the identity pair and equivalences of squares are pointwise. The inclusion preserves and detects the inert mark by the computation above. For $P=B$ all label paths at fixed ends reduce to equalities of pointed functions. The mapping formula becomes the sum over $h$ with $c h=u a$ of the spaces of $A$-arrows over $h$. The factorization of $ua$ is deletion followed by the surviving active map. This is exactly Stage 3 O3–O5 with the same identity inclusion and marks.

**Boundary for the next paper.** The relative restriction equivalence for functors out of this construction still needs an argument on whole transformation categories in this framework. Its predicted inverse transports the image of $x$ along $a$ in the target. The natural edge from the identity pair is universal by the calculation above. Under change $b:P'\to P$ the comparison from $W_{P'}(A\times_P P')$ to $W_P(A)\times_P P'$ sends a label to its $b$-image. For clarity, the pullback over $P$ in categories over $B$ is again an operad. Inert lifts in the two factors agree in $P$ by uniqueness with the given identification of starts. The resulting pair is universal by taking the limit of the precomposition comparisons over each base continuation. Tuple equivalences pull back because finite products commute with limits. The mapping comparisons pull back too, since maps with given endpoints and given pointed arrow are computed by limits, with paths in $P$ retained. This proves the assertion and identifies the pullback mark by uniqueness. A description of equivalence of this comparison must account for both lifting active labels and comparing the spaces of squares. Neither the classifier's substitution law nor full transport alone proves it. Also outstanding are functoriality with varying inputs, the operadic extension problems, Day convolution and the separate hypotheses for computing colimits by active transport. No new C1 rule or split assignment is used here.
