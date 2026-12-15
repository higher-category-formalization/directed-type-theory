---
type: research-note
title: "Simplices, cubes and products"
---

[Tiny intervals](../index.md) · [Site adjunctions, cube varieties and set-valued classifiers (A–K)](index.md) · Next → [triangulation](triangulation.md)

# Simplices, cubes and products

For each result the tags are **external choice** none, **vertex detection** none assumed, **strict pullbacks** none, **universe hierarchy / resizing** as in A, with no resizing. We prove the particular vertex tests used below. All powers are cartesian unless explicitly stated. Write $y_m$ for the representable at dimension $m$ in the factor under discussion.

## D. Simplicial presheaves

Use all monotone maps between finite nonempty chains $[m]=\{0,\dots,m\}$. Every $y_m$ has a point since $[0]$ is terminal and maps into $[m]$. Thus for any nonempty test category A forces $I$ to be a retract of $y_n$. Such a retract is $y_k$ for some $k$. The idempotent on $y_n$ corresponds by Yoneda to an idempotent monotone endomap, which splits through its ordered image. Two splittings have inverse comparison maps given by the section of one followed by the retraction of the other.

The product $y_m\times y_k$ is the nerve of $[m]\times[k]$, since a chain in it is a pair of chains. If $m,k>0$, its vertices $(1,0),(0,1)$ have no edge in either direction. A simplex has an edge in some direction between every two vertices, and a retract retains that property by lifting both vertices along the section and applying the retraction to the edge. Thus this product is not small-projective. If either index is zero it is representable.

Consequently the nonempty restrictions admit precisely the simplices when all tests have dimension zero, and precisely the terminal object otherwise. In particular full simplicial tininess collapses. The maximal successful mode for $I=y_1$ evaluates $X^I$ at zero, giving $X_1$. For a set $S$ the right adjoint has $m$-simplices the functions from monotone maps $[1]\to[m]$ to $S$, with restriction by postcomposition of the indexing maps. The product failure persists for crisp transposition over all closed objects by B.

## E. Cube conventions and sharp dimension tests

Use Buchholtz and Morehouse, arXiv 1701.08189v2, pp. 4–6, Definitions 1 and 2 and Proposition 1, for the canonical concrete sites. Write $J=[0,1]$ for the real interval. Dimension $k$ represents $J^k$. In addition to the nullary endpoints the six signatures allow respectively nothing, reversal alone, join alone, meet alone, both connections, or both with reversal. Join is maximum, meet is minimum and reversal sends $x$ to $1-x$. In particular neither single-connection signature includes reversal. Adding reversal to one connection generates the other by conjugation, using each input once in the same order.

Here is the tuple description used in the proof. An arrow $k\to m$ has a representative of $m$ expression trees. Read variable leaves across the whole tuple from left to right. Each input occurs unless weakening is available, the list is in input order unless exchange is available, and no input repeats unless contraction is available. Contraction always comes with exchange. Indeed, identities, the permitted structural maps and the operation generators have this property. Juxtaposition on disjoint consecutive blocks and simultaneous substitution preserve it. Conversely first produce the list of leaves by deleting unused inputs, duplicating repeated ones and permuting into order, skipping each step when its rule is absent. Then apply the ordered trees, inserting nullary constants where specified. This gives the required monoidal factorization, including the empty list. Identify admissible tuples exactly when their functions on $J^k$ agree. In particular, an absorbing endpoint can erase the effect of an input that occurs syntactically. This does not license removing that leaf from the only occurrence of the input without weakening. Individual output functions of a tuple need not themselves be arrows with the same domain.

With weakening, dimension zero is terminal. Without it the empty tuple requires zero inputs. Always $y_m(0)$ is the set of $2^m$ Boolean vertices, by endpoint closure and all constant tuples on zero inputs. The vertex tests below have their own proofs. We also consider arbitrary cartesian equational theories separately, including free De Morgan terms.

For $I=y_n$ with $n>0$ the good dimensions $m$ of A are exactly the following.

| Structural rules | Further operations | Good $m$ |
| --- | --- | --- |
| Weakening, exchange and contraction | any | all |
| Weakening without contraction, with or without exchange | any | zero only |
| No weakening and no contraction, with or without exchange | any | none |
| Contraction and exchange without weakening | both connections, with or without reversal | positive only |
| Contraction and exchange without weakening | at most one connection | none |

**Proof.** With all structural rules, splitting or concatenating tuples is a natural bijection between maps to $m+n$ and pairs of maps to $m,n$. The same proof applies to any Lawvere theory on one generator, including the cartesian endpoint, semilattice, bounded distributive lattice and De Morgan theories. These products give $X^{y_n}(m)\cong X(m+n)$ with substitution adjoining unchanged coordinates. For the bounded distributive case with only monotone operations these are precisely the full Boolean cubes with monotone maps. Indeed a monotone Boolean function is a join over true vertices of meets of the variables true there, using empty join and meet. Equality on all Boolean inputs implies equality on real inputs by applying every threshold cut at a number strictly above zero and at most one. Equivalently in the free bounded distributive theory distribution gives such join-of-meets forms and absorption removes redundant supersets, leaving just the minimal true vertices. The one-connection join theory gives only constants and joins of subsets, as follows by associativity, idempotence, commutativity and the constant laws. Thus dimension extension alone supplies no missing connection. For example the meet truth table is not a join of variables or a constant. With no connection the endpoint theory gives just projections and constants. By Yoneda operations $y_1^2\to y_1$ in these cartesian cases are exactly the corresponding two-variable terms.

We prove the remaining rows together with the tests for an arbitrary presheaf $I$. By A, success at $m$ means there are natural maps

$$
y_m\times I \longrightarrow y_k \longrightarrow y_m\times I,\qquad r\circ s=\mathrm{id}
$$

where $s$ is the first map and $r$ the second. By Yoneda $\pi_1 r=y f$ for an admissible $f:k\to m$, and $\pi_2 r$ is given by some $b\in I(k)$. At stage $j$, $r_j(h)=(f\circ h,I(h)b)$. In particular $I(0)$ is inhabited by restricting $b$ to any vertex, $s_0$ is injective, and $f$ is surjective on vertices. Thus $k\ge m$ and for every vertex $v$ of $y_m$ the map $z\mapsto s_0(v,z)$ injects $I(0)$ into the vertex fiber of $f$ at $v$. No projection of a site tuple onto an individual output is required here.

**A single connection without weakening.** Let $m>0$. Write $e$ for the unit of the operation and $d$ for the opposite endpoint. For join $(e,d)=(0,1)$, for meet $(e,d)=(1,0)$. A scalar expression is the fold of its variable and constant leaves. Indeed each leaf is its own fold and a binary node combines the two lists by associativity. On a Boolean input any leaf evaluating to $d$ forces the value $d$. Otherwise all leaves evaluate to $e$ and the result is $e$. This is an evaluation of the given trees, requiring neither permutation nor deletion of variables. In particular a nonconstant scalar arrow $k\to 1$ has exactly one vertex over $e$, since all variables occur and no constant $d$ occurs. For a coordinate of a tuple this reasoning constrains only the inputs occurring in that coordinate.

Apply it simultaneously to all outputs of $f$. A preimage of the constant vertex $e^m=(e,\dots,e)$ exists. Hence no output contains a constant $d$, and every input of that preimage must equal $e$ since it occurs somewhere. Thus the fiber consists of $e^k$ alone. The injection above gives $I(0)$ singleton. This works for ordered and symmetric tuples and also with contraction. It rules out $I=y_n$ for every $n>0$. The unary maps here are identity and the constant $d$ (combine the input with $d$). There is no constant edge at $e$.

For comparison, dimension one is indeed a retract of every $m>0$ in this case. Insert a variable followed by $m-1$ copies of $e$ and fold all $m$ inputs in order. The composite is the identity by the unit law. If $i:1\to m$ and $p:m\to 1$ are these arrows, the maps $s\circ(y i\times I)$ and $(y p\times I)\circ r$ split $y_1\times I$ through $y_k$. One may therefore use the scalar argument alone. The tuple proof also records exactly which fiber is forced at the original test.

**Without contraction, with weakening or both connections.** Again $m>0$. Every edge of $y_k$ changes at most one coordinate since its sole input occurs at most once. Each edge with distinct endpoints therefore changes bit parity. Three distinct pairwise adjacent vertices are impossible, even if orientations are ignored. A section would carry any such triangle of $y_m\times I$ to one in $y_k$.

Suppose $I(0)$ contains two different vertices. Lift them paired with a fixed $y_m$ vertex along $s_0$. Any two vertices of $y_k$ can be joined by a sequence of single bit changes, each realized in one orientation by inserting a variable among constants. On projecting this sequence by $\pi_2 r$, some edge in $I$ must have distinct endpoints $x,z$ in that order. Both constant unary endomaps are available, by weakening or by meeting the input with zero and joining it with one, respectively. Precompose the edge with the first constant to obtain a loop at $x$. In $y_m$ take a variable edge from $v$ to $w$ and precompose with the second constant for a loop at $w$. Pairing the edges and loops gives edges from $(v,x)$ to $(w,x)$, from $(w,x)$ to $(w,z)$ and from $(v,x)$ to $(w,z)$. The contradiction proves $I(0)$ singleton and excludes every $y_n$ with $n>0$.

**Other rows.** At $m=0$ with weakening the product is $I$. Without weakening $f:k\to 0$ forces $k=0$, so $I(0)$ is singleton. At $m>0$ without weakening or connections, even with reversal or contraction, each output contains at most one variable occurrence. Hence $k\le m$ and $k=m$, again forcing $I(0)$ singleton. Finally, with contraction and exchange but no weakening and with both connections, a tuple of positive length can take up every unused input $x$ by replacing its first output $t$ by the join of $t$ with the meet of $x$ and zero. This preserves the function. Thus maps into positive dimensions are exactly the functions admitted with weakening added. For $m,n>0$, split a tuple into the two blocks and restore unused inputs in each block by this construction. Conversely concatenate the two tuples using exchange and contraction. The operations are inverse and natural by equality of functions. This proves the table.

**Arbitrary probes.** Here are the exact conditions on $I$ at each single test $m$. Intersect the conditions for all tested dimensions.

* With weakening, at zero require a retract of a representable. With all structural rules require the same at every dimension, by A.
* Without weakening, at zero require precisely that $I(0)$ be singleton. The product is supported only at zero. At a positive test with neither weakening nor connections require $I(j)$ singleton for $0\le j\le m$, with no further test. We proved $k=m$. At every $j\le m$ the finite nonempty set $y_m(j)$, containing the insertion with extra constants, must surject onto $y_m(j)\times I(j)$, forcing the claim. For $j>m$ it is empty. These conditions make the first projection invertible.
* Without weakening but with contraction and both connections, at a positive test require a retract of a positive representable. Each positive representable has a point by the constant tuples just constructed. A splitting through $y_k$ has $k\ge m$ by vertex counts, and $I$ is a retract of the product by that point. Conversely use the positive products from the table.
* In the remaining positive tests require exactly $I\cong 1$. These are precisely the two cases proved by the unit fiber and triangle arguments above. Both give $I(0)$ singleton and $k\ge m>0$.

To finish the last case, we prove that arrows $j\to k$ there are detected by their vertices. For a single connection without reversal, each threshold $t$ with $0<t\le 1$ sends a real input $x$ to the bit for $x\ge t$. This preserves both endpoints and each connection, and the cuts separate real numbers. Without contraction, push all reversals to leaves by the real De Morgan identities and cancel double reversals. Each output uses each variable at most once, with a fixed sign. Cutting the signed leaves gives a Boolean evaluation of this output. For a negative leaf take the original Boolean variable to be the complement of the cut of that leaf. This assignment is consistent because the variable occurs once. Thus changing one real input can change only its own bit in this test. If that bit is inessential on Boolean inputs, all cuts of the output are unchanged, proving real inessentiality. For an essential bit a witnessing Boolean pair determines its sign by monotonicity in the signed leaf. Two outputs with the same Boolean table therefore agree on signs of essential bits. Set inessential inputs to zero in both expressions. The common essential signs now give identical Boolean evaluations at every threshold, proving equality on real inputs. This reasoning is coordinatewise and makes no assertion for general Kleene or free De Morgan terms.

For any $j$, $y_m(j)$ and $y_k(j)$ are inhabited. With a connection one can fold all inputs in order in the first output and fill with constants, or use constants for $j=0$. With weakening take constants. Thus $I(j)$ is inhabited by applying $\pi_2 r_j$ to a map $j\to k$. For $a,b\in I(j)$ fix $h:j\to m$. At each vertex $v:0\to j$ naturality gives

$$
s_j(h,a)\circ v=s_0(h\circ v,I(v)a)=s_0(h\circ v,I(v)b)=s_j(h,b)\circ v
$$

since $I(0)$ is singleton. Vertex detection for arrows into $k$ and injectivity of $s_j$ give $a=b$. Thus $I\cong 1$. Conversely the product with $1$ is $y_m$, proving sufficiency.

**A correction retaining all dimensions.** For an affine or ordered cube theory the functor $M(m)=m+1$ acting by juxtaposition with the identity still exists, by the tuple rules. Precomposition $M^*$ has right adjoint $B\mapsto(c\mapsto\mathrm{Hom}(M^*y_c,B))$ by the colimit proof of A. Its left adjoint sends $X$ to the colimit of $y_{M m}$ over elements $(m,x)$ of $X$, since maps from that colimit are compatible elements of $B(Mm)$ and hence maps $X\to M^*B$. On representables this is fresh dimension extension. Where the table fails it cannot agree with cartesian multiplication by $y_1$ on all representables. This gives a positive alternative to the restricted cartesian mode, with a different binder.

## F. Product sites

Denote the external product by $A\otimes B$, with values $A(a)\times B(b)$. Such a product is a retract of a representable on the product site exactly when both factors are retracts of representables. Indeed one implication multiplies splittings. For the other, the idempotent on a representing pair is a pair of idempotents by Yoneda. Its image is the external product of their images. More directly, to see each given factor is a retract, evaluate the splitting at the representing object of the other factor and fix the element of that factor supplied by the retraction on the identity pair. The resulting section has a second coordinate in a constant set. To justify dropping that coordinate, observe that the factors are connected in the following elementary sense. Any map from a factor to a constant set gives one from the product. The latter is constant by surjectivity from a representable and Yoneda, so the former is constant by fixing a point at the representing stage of the other factor. Thus the discarded coordinate can be restored by that fixed value before retracting and projecting. This proves the claim without requiring terminal objects.

Suppose now the second site $Q$ has terminal object and all representables pointed, as for cubes with weakening. For nonempty tests in $\Delta\times Q$ every admissible $I$ must be a retract of a representable by A. Splitting the pair of idempotents as above gives precisely candidates $y_k\otimes J$ with $J$ a retract of a $Q$-representable. At each test $([m],q)$ the exact further conditions are

$$
(m=0\quad\mathrm{or}\quad k=0)\qquad\mathrm{and}\qquad y q\times J\in\mathrm{Kar}(Q).
$$

Here $\mathrm{Kar}(Q)$ is the full subcategory of retracts of representables. Indeed the test product separates into the two factors of D and E. Thus in full mixed presheaves the only tiny objects are $1\otimes J$ with $J$ tiny. For sites lacking points the external-product test above still applies to every separated probe, and A to arbitrary probes. The empty test is always vacuous.

For a cartesian cube site put $S=y_1\otimes 1$ and $L=1\otimes y_1$. The full root exists for $L$ and reads $X^L(m,q)=X(m,q+1)$ up to the displayed identifications. For $S$, restriction to the zero simplicial row gives $F X(q)=X(1,q)$ and

$$
(R B)(m,q)\cong B(q)^{\Delta([1],[m])}.
$$

Indeed the restricted representable is a coproduct of copies of $y q$ indexed by the indicated maps. For $S\times L$ on that row the same formula uses $(R_L^{Q}B)(q)$ in place of $B(q)$, by composing with the cube power at $Q$. No row with positive simplicial dimension can be added. The zero row does not detect all isomorphisms, as the inclusion of the two endpoints in $S$ shows.

### F1. Arbitrary parameter categories, including semicubes

In fact the full classification $1\otimes J$ holds without any point hypothesis on $Q$. The following single-test rule also handles arbitrary mixed probes with no separated presentation. Write $I_b=I(-,b)$ and let $P_I(b)$ be its set of components, using the equivalence relation on vertices generated by edges. Each simplex lies in a unique component because every pair of its vertices is joined by an edge in one direction. Restrictions therefore make $P_I$ a presheaf.

For a test $([m],q)$ the exact conditions are as follows.

1. $y q\times P_I$ is a retract of a representable of $Q$.
2. Among all $b$ admitting an arrow into $q$, all components of $I_b$ are simplices of one common dimension $k$, necessarily zero if $m>0$. For every arrow $b'\to b$ with $b\to q$, the restriction on each component must be an isomorphism onto its image component, meaning the entire component containing that image.

**Proof.** The test product, if small-projective, is $y_l\otimes H$ by splitting the pair of idempotents, with $H$ a retract of a representable. Evaluated at $b$ the same product is a disjoint union over maps $b\to q$ of $y_m\times I_b$. Each component of a copy is $y_m$ times one component of $I_b$, since one can traverse edges in one factor while holding a vertex fixed in the other by degeneracy. Taking components identifies $H$ naturally with $y q\times P_I$. Each product component is isomorphic to $y_l$. If $m=0$ this gives the required single dimension. Restrictions in the separated presentation act by the identity on $y_l$, proving the component condition. If $m>0$ the component of $I_b$ is a retract of the product component by fixing the initial vertex of $y_m$. Thus it is a simplex, necessarily a point by D. The restriction condition is then automatic.

Conversely each component is uniquely isomorphic to $y_k$ since a finite chain has no nonidentity order automorphism. Thus these identifications commute with every indicated restriction. With $l=k$ for $m=0$ and $l=m$ otherwise, the product is $y_l\otimes(y q\times P_I)$, including empty values at stages with no arrow to $q$. This proves sufficiency. Testing every $([1],q)$ forces all components at all stages to be points, giving $I\cong 1\otimes P_I$. Condition 1 for every $q$ says precisely that $P_I$ is tiny. Conversely those conditions work at every dimension. This also recovers the pointed case above.
