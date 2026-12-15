---
type: research-note
title: "A powered lock with computation at a supplied line"
---

[Tiny intervals](../index.md) · [Powered locks, normalization and split realization (X–AD)](index.md) · Next → [powered-conversion](powered-conversion.md)

# A powered lock with computation at a supplied line

## X. The presentation

This and the next two chapters constitute one extension relative to frozen C1. The rule choices are local to this paper. The judgments of C1, its equality policy and the explicit open premise and label conventions of structural section 1 and C2a section 1 are included. The notation in the evidence note fixes these references. In particular formation of all fields, endpoint judgments, result formation, both sides of congruences and conversions into the left scopes are premises. A substitution stores terms, not proofs of computation. Executing a bracket is metasyntax.

**Tags for X and Y, including examples.** External choice absent. Vertex detection absent. Strict pullbacks absent. Universe hierarchy / resizing uses natural levels with successor codes and no resizing. Semantic motivations use L and Q with their own four tags. The realization theorem is in [10-split-realization.md](split-realization.md).

Retain flat and directed, and add an ambient cube mode. Allow any of the three initial blocks. The entire transition table, read as context actions from left to right in a word, is

| input | letter | output | intended action |
| --- | --- | --- | --- |
| flat | $C$ | directed | constant |
| directed | $H,Q$ | flat | zero, diagonal respectively |
| directed | $R$ | directed | reversal |
| flat | $c$ | cube | constant |
| cube | $T$ | directed | chain restriction |
| cube | $F$ | cube | power by the cube interval |

There are no path equations. Append a fresh block with empty telescope and true empty shape. Give every letter the C1 type $M_\mu A$ over $X$ for $A$ of level $n$ over $X.\mu$, at the same level, with box from a child term and open from a parent term to the child with arbitrary local suffix. Opening a matching box computes to the child body weakened by the suffix projection. Only the last block gives lookup. In particular a term before a lock cannot be read as a term of its former type after it. In a flat prefix $K$, crisp data of cube type $A$ over $K.c$ can be submitted as terms of $M_c A$ in $K$ and accessed by opening. A crisp code at level $n$ can thus be a variable of $M_c U_n$ at level $n+1$. Substituting it takes a flat-prefix term, never a term in the subsequent local telescope. This gives parameter dependence without crisp induction.

All modes use the ordinary rows including explicit $\mathrm{Lift}$ and $\mathrm{El}_n(\mathrm{quote}_n A)\equiv A$. No new cumulativity. The cube mode has its own copy of the directed rows $D,P,w$, safety, and plain, fixed and moving extensions, including evaluation at an arbitrary section on an entailed boundary. Retain literal guard formulas, ordered patches, observers and all the C1 side conditions. The sole change to these rows in this copy is the shape test. In $k$ coordinates test every monotone tuple $B_d\to B_k$ with $B_d=[1]^d$, evaluating each inequality on the whole tuple image before taking the positive logical operations. This interprets the actual union of cubical faces. In directed mode keep exactly the nonempty chain test. Flat has no shapes. For instance the disjunction of $a\le b$ and $b\le a$ holds on every chain since the two failures require incomparable entries, but fails on the identity square. Treating the directed test as cubical would force an arbitrary-section equation even on the uncovered square. No exchange of a guarded extension with $T$ is postulated.

**Finite test lemma.** It suffices to use $d\le 2^k$. For each distinct image point of a given tuple choose its lexicographically first preimage. With one bit per such point, map the smaller cube to the old domain by joining the selected preimages indexed by the bits set, using bottom on the empty subset. This is monotone and hits every selected preimage on a singleton. The composite has precisely the old image. All truth tests and equality on that test depend only on that image. This proves the bound including empty coordinate lists. Restrictions preserve truth by image inclusion and positivity. Evaluating a substituted formula on a test gives its original truth on the composite, by structural recursion. These arguments also show that all entailed component equalities can be used in a further tuple or formula. A guard is live exactly when it has a test, equivalently a satisfying singleton by restriction. Stack liveness requires this in each block. No inhabitance of declarations is required.

### The extra three rows

Write $X^+=X.F$ and $p:X.x:A\to X$ for projection, with $p^+$ its empty child lift. An actual child $Y$ of $X$ includes a local suffix, with $\pi:Y\to X^+$. In a row with result in $Y$ the parent is determined by dropping the whole last block. The following are new object constructors. All parameters and levels shown or determined by the displayed formations are recorded. The superscript on a context or map is structural.

1. For $A$ at level $i$ in $X$ form $\mathrm{Tr}(A)$ at $i$ in $Y$. This displays all lines over the given line of base points.
2. For $a:A$ in $X$ take $\mathrm{tr}_A(a):\mathrm{Tr}(A)$ in $Y$. Both fields are in the parent. This line results from applying the power to a section.
3. Take $A$ as above, $B$ of level $j$ over $X^+.z:\mathrm{Tr}(A)$, and form the **derived** list and type

$$
d_A=(p^+,\mathrm{tr}_{A[p]}(x)):(X.x:A)^+\to X^+.z:\mathrm{Tr}(A),\qquad B^\ast=B[d_A].
$$

   The variable has type $A[p]$ and the expected last type is literally $\mathrm{Tr}(A[p])$. Given $t:M_F B^\ast$ over $X.x:A$ and $s:\mathrm{Tr}(A)$ over $Y$, take

$$
\mathrm{run}(A,z.B,x.t,s):B[\pi,s]\quad\mathrm{in}\quad Y.
$$

   Here $t$ is a binder body in the **parent**. Its annotation $B$ is a binder body in the **fresh child**. Neither includes the actual suffix. The levels $i,j$ are independent. No restriction to constant motives or constant bases is made.

Congruence compares the fields in the indicated order in their own scopes, converting successive declarations and term types as in C1. Use the one extra computation with matching $A$, writing $a^+$ for the lift of the substitution $(1,a)$:

$$
\mathrm{run}(A,z.B,x.t,\mathrm{tr}_A(a))\equiv\mathrm{open}_F(B^\ast[a^+],t[a]).
$$

On the right open into the actual suffix. The result type is literally the required instance since $d_A a^+=(1,\mathrm{tr}_A(a))$ in the fresh child. No computation on an arbitrary line variable is included, even for a boxed body. All other equality generators remain exactly those of C1, including local falsehood on either shaped mode. No eta, equality reflection, new guard congruence or lock cancellation. In particular $M_F$ differs from $M_R$ even in notation and source mode. This finite family of schemas does not adjoin a signed classifier constant.

### Transposition in the rules

Take any $b:B$ in $X^+.z:\mathrm{Tr}(A)$. Cut along $d_A$, box and abstract. In the other direction weaken to the line variable and run the parent body at it. In formulas the two operations are

$$
b\mapsto\lambda x.\mathrm{box}_F(B^\ast,b[d_A]),\qquad f\mapsto\mathrm{run}(A,z.B,x.f[p]{}(x),z)
$$

where $f:\Pi_{x:A}M_F B^\ast$ and its application uses the reindexed label. In the reverse direction one can start directly with the open body $t$ instead of a function. Substituting $\mathrm{tr}_A(a)$ for $z$ in the return trip starting at $b$ computes by run, application and opening to $b[1,\mathrm{tr}_A(a)]$. This works after arbitrary parent reindexing. For the other trip starting with $t$, use $p$ and the last variable as the test section. After cutting the output at $d_A$ the body computes to $\mathrm{open}_F(B^\ast,t)$. Boxing it gives a box of an opening, without an eta step.

For the crisp case put $X=K.c$, take $A$ there, and $Z$ in $X^+$. Use $B=Z$ weakened. Semantically both bases are constant on $K$. Syntactically specify the target on the powered side, for example by opening a flat variable of $M_c M_F U_j$ twice and decoding, so no identification of words is needed. A flat input of $M_c M_F(\Pi_{z:\mathrm{Tr}(A)} Z)$ opens twice to $g$. Supply $b=g(z)$ above and box the resulting lambda by $c$. Its type is $M_c(\Pi_{x:A} M_F Z)$ with the constant codomain weakened. Conversely open this last type's term by $c$, use the second operation, abstract $z$ and box by $F$ then $c$. The counit is the second body with $A=M_F Z$ and $t=x$, of type $Z$ on $\mathrm{Tr}(M_F Z)$. This realizes the two directions on flat inputs and the indicated computation. An internal proof of inverse laws is not asserted.

In each direction one may take the flat input as the last variable over $K$, weakening $A,Z$ from before that variable by the respective lifted projections. Abstraction then gives an ordinary flat function. To obtain the target code example uniformly, first take the crisp code variable over a shorter flat prefix, then take the map variable. In particular no term from a later cube telescope is inserted into a flat slot.

For dependent rar take $u:U_j$ at $X^+$ and use $\mathrm{quote}_j(M_F(\mathrm{El}_j u))$ at $X$. It decodes at $j$ and its sections box and open by the first computation. A varying example takes $A=U_i$ and a predicate code $h:U_i$ over $X^+.z:\mathrm{Tr}(U_i)$. At $X.x:U_i$ take $u=h[d_{U_i}]$. The resulting type and its sum over $x$ are at $i$ and $i+1$ respectively. For the predicate of section R this is the classifier operation at the stated levels, conditional on supplying that predicate. There is no construction of the predicate from the safety signature alone. An ordinary natural hom-object adjunction without the powered context would force a terminal interval by B and M. The variable $z$ ranges over all lines, with no rule expressing it as a trace of a parent section. In fact with empty base and $A$ interpreted by the interval, the identity line is not the constant line of either closed endpoint.

### Exact comparison by trace tests

For fixed $X,A,B$ compare bodies $b$ on the child side by equality after every parent change $u:W\to X$ and insertion of $\mathrm{tr}_{A[u]}(a)$ for each $a:A[u]$ over $W$. Compare parent bodies $t$ over $X.x:A$ by equality after every such change and argument, followed by opening at the fresh child. One can also allow arbitrary suffix weakenings in these tests. These are external comparisons of terms at fixed types, with no congruence imposed on the calculus.

Both tests reduce to single open judgments. For $b$ the test is equality after $d_A$. For $t$ it is equality of the openings over $(X.x:A)^+$. Indeed take $u=p$ and $a=x$ for necessity. Conversely a given pair $(u,a)$ determines a list $w:W\to X.x:A$ with $p w=u$. Then

$$
d_A w^+=(u^+,\mathrm{tr}_{A[u]}(a)).
$$

The name of the parent variable is immaterial. Apply cut to the respective generic comparison along $w^+$ and weaken if needed. These comparisons are equivalence relations preserved by every parent substitution, since the tests after substitution are among the original tests.

There is a natural bijection of the two sets of classes, even with a varying motive. Map $b$ to the body boxing $b[d_A]$ and $t$ to run at $z$. The opening of the former is $b[d_A]$, while the latter restricted along $d_A$ computes to the opening of $t$ by the variable instance of the run equation. These two identities prove preservation and reflection of each comparison and both inverse laws. They also prove naturality by the squares in Y. Thus the largest relation on each side preserving the values of all these tests is decidable on typed inputs by Z4. This assertion concerns precisely these tests. It does not license changing a line argument in an arbitrary dependent family on the strength of such a comparison.

## Y. Strict action, boundaries and reduction

**Theorem.** All X rows admit typed simultaneous substitution, strictly unital and associative up to bound names on every stored field. This includes dependent contexts, certificates in the sense of transported premises, and equalities in moving restrictions. No claim of literal equality between independently built proof trees is needed. Congruence is functional for componentwise equal lists. Literal contextual contraction preserves typing and gives conversion.

**Raw action.** Use C1 block lists at precisely equal words. Each target shape is assigned a tuple satisfying its guard. A term entry for a target declaration lives at the source end of that block, at the instance by earlier entries. Append fresh lists under locks, weaken old entries and append the variable under declarations, and retain fresh coordinates on a substituted restriction. At a child list $g:Y'\to Y$ write $u:X'\to X$ for its prefix. Tr and tr replace their fields by $u$. For run replace $A$ by $A[u]$, $B$ by its instance under $(u^+)^z$, $t$ under $u^x$, and $s$ under $g$. Superscript variables denote the declaration lifts with their respective domains. Thus only $s$ sees the suffix. The raw squares are

$$
\pi_Y g=u^+\pi_{Y'},\qquad d_A (u^x)^+=(u^+)^z d_{A[u]},\qquad u^x(1,a[u])=(1,a)u.
$$

The first drops identical last entries. The middle lists have equal old prefix by projection and both last entries are tr on the retained variable with label $A[u]$ weakened by projection. The last square just inserts the substituted argument. These are equalities of executed lists, independent of typing. In proving the middle square use the projection weakening identity for the smaller tree $A$.

For clarity, the simultaneous raw induction compares identity and consecutive replacement against replacement by the composite. At a variable this is the definition of the composite. The shape calculation is pointwise expression insertion. At a declaration the lifted composite retains the last variable and both preceding lists ignore it. This weakening identity follows by deleting unused positions through the tree, retaining each newly bound variable, truncating on any parent call. The same argument retains a bound tuple on a guarded domain and any intersection. Fresh lifts compose by empty append and truncation preserves composite by blockwise definition. Thus in the new rows the calls on each proper field have exactly the identity or composite input, including the two distinct run binders. At open use truncation and a fresh lift. All ordinary rows apply the induction to the fields under these same lifts. Applied repeatedly, the calculation covers nested locks with intervening declarations. The squares show that even the derived types $B^\ast$ and $B[\pi,s]$ agree literally after replacement.

**Typing.** As in structural sections 1–4 first work with open premise trees. For weakening by position maps require each image lookup at the replaced declaration, using the raw projection equalities. Induct on the open tree. The position case uses that lookup. Under a binder the weakened declaration forms by the smaller domain premise and gives the last lookup. Under a guarded extension pull the old declarations to the enlarged shape list in order and keep the new tuple. Under a lock lift by the empty list. A parent call drops local weakenings. The new row domains thus weaken at the parent and its fresh lift, the two binder bodies weaken by the respective extended position maps, and the displayed squares identify the results. No weakening through a lock is used. Rebuilding successively the declarations of a valid context with these position maps gives valid extended scopes.

Now induct on open trees for general typed lists. Lookup uses the supplied entry. The weakened entries for a binder are typed by the preceding weakening result and the last declaration lookup by the transported domain. Guard and patch lifts exist by the finite test lemma and weakening. The corresponding typed prefix, empty lift and projection justify the modal cases, with opening computation by the first square. Tr and tr need only the parent induction. In run the induction on $A$ forms both binder domains after replacement. On $B$ it gives the motive over the new line variable. The middle square identifies the type for the induction on $t$ with the required root. The induction on $s$ gives the last entry for the result substitution. The last square and its fresh lift carry run computation to precisely the new computation. The old application, pair, projection and identity eliminator instances use the same variable insertion square once or twice. Decoding, shifts and atomic rows operate on the transported premises. Conversion and congruence transport their endpoint premises at the left scopes by the same lifts. Local inconsistency pulls back by the image test. This proves cut, since every premise used above is smaller or a weakening. Extending a list into a further telescope uses cut on each next formation followed by the binder lift, and into a further block uses empty lift before the next shape map. Rebuilding on the source shapes with the target variable names gives the usual factorization into shape substitution and term substitution since the entry types agree by raw composition.

In detail for $E$, write $g^i$ for the domain lift and $g^i_j$ for its restriction to patch $j$. For an admitted tuple $r$ forced on $j$ the two lists $g^i_j(1,r[g])$ and $(1,r)g$ into that patch agree on old entries and new coordinates. The calculation also holds on the intersection with any second forced position. It identifies the type at $r[g]$, both boundary terms and the cut of their overlap proof. Abstraction agreement uses the restriction square before tuple insertion. For a mark, insert the body into the observer after extending the list by its argument, using the variable square. The base alternative for fixed pulls the witness along the base map. For moving elimination insert first the tuple and then the evaluated section. These two squares give the transported safe observation on the whole scope. This reasoning applies unchanged to terms containing run, whose parent may have changed as well.

**Functionality and reduction.** The target-stage proof of C2a Lemma 4.1 applies to arbitrary new trees. At a declaration abstract a quotation of the type, apply to the compared entries and decode. Then compare the abstracted term at its product by the already proved type result on the lists extended by the same converted variable. At a shape stage abstract over the entire guarded tuple with no patches, using evaluation congruence and the same type-first argument. At a lock box first the quotation and then the term, compare at the parent and open in the actual child. The annotation comparison uses the type result on the fresh lifts. These three cases prove functionality by stack induction without presuming label injectivity. Identity lists therefore transport successive converted declarations in both directions. The identical abstraction, boxing and decoding argument starting from local falsehood proves parallel collapse at any dead stack as in C2a Lemma 4.2. Equal base expression leaves in a label pattern can be compared by adjoining fresh coordinates constrained to the old leaves and inserting either tuple. The guard and patch projections exist by the shape lemma. Functionality gives the comparison even in occurrences inside abstraction and evaluation. As in C2a section 5 keep every formula node and every expression node involving the bound tuple, collapsing only maximal tuple-free expression subtrees to their base classes.

Use the literal steps of C2a section 2 plus the new run step, with descent in any stored term or type field at its actual scope. Discard terminal conversions by generation. For a matching trace, generation gives $a:A$ directly. Cut on $t$ and open, using the result square above. Both endpoints are typed so the equation applies. The old roots use their original insertion proofs, including the patch square for a neutral section. For descent, a changed $A$ converts both extended contexts by identity lists and compares Tr by congruence. The two lists $d$ compare by tr congruence at the converted variable, so functionality compares the required roots. A changed $B$ compares by cut at $d$ and at $(\pi,s)$. A changed $t$ uses body congruence and a changed $s$ also uses functionality on the result. Tr and tr use parent congruence and conversion. Thus rebuilding the outer row gives a typed equal term at the original result. For old rows the replacement proof of C2a section 3 needs only these same binder transports, functionality, overlap transitivity and safety transfer. Induction on depth proves preservation. The root squares show stability of each root under substitution, allowing additional redexes afterwards.

**Example with two computations.** In a cube parent take $a:A$ and $t:M_F 1$ weakened to $x:A$. In the actual child take coordinates $u,v,r$ with $u\le v$ and $u\le r\le v$. Use a moving section variable $e$ on $u\le i\le v$ with body $\mathrm{Tr}(A)$ and endpoint prescriptions both $\mathrm{tr}_A(a)$, observer $w(i)$. Overlap is reflexive. Run with constant motive $1$ and scrutinee $e@r$. Substitute $u=v=r=k$ retaining $e$ at the restricted label. Both boundary computations give the same trace, hence run gives the opening of $t$. If the parent list supplies the box of star for $t$ this further computes to star. The section variable stays neutral, and its safety conclusion substitutes to safety of $w(k)$. For a genuinely dependent motive use $A=U_0$, $a=\mathrm{quote}_0(1)$ and, in the parent before $t$, a variable $h:M_F(\Pi_{z:\mathrm{Tr}(U_0)}U_0)$. Take $B(z)=\mathrm{El}_0((\mathrm{open}_F h)(z))$ with the product label understood and declare a parent function $f:\Pi_{x:A} M_F B^\ast$, weakening $B$ along the fresh lift of its projection. Use $t=f(x)$. The merged result has type $B[\pi,\mathrm{tr}_A(a)]$ by the same two cuts. The construction can follow $R,Q,c$ or $R,H,c$ and the result can be boxed after abstracting local data. No pullback exchange with the diagonal occurs.
