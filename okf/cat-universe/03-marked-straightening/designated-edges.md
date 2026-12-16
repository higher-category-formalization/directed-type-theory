---
type: research-note
title: "Marked straightening on a designated class of edges"
---

[Cat_infty universe](../index.md) · [Marked cocartesian transfer and frozen C1 integration (Z1–Z5, Y1–Y5, Q1–Q6, A1–A6)](index.md) · Next → [marked-evidence](marked-evidence.md)

# Marked straightening on a designated class of edges

This supplements Z1 through Z5, Y1 through Y5 and Q1 through Q6 on specification d0a4379b7c9c3d7f. It proves the comparison needed at the entrance to the gateways independently of their constructions.

**Assumption tags for each of A1 through A5, including examples and corollaries. External choice** uses classical spaces and small presentations, with external generic choices only in A5. **Vertex detection** uses the relative tests R2 through R4, Y1, and D4 on fully cocartesian restrictions. The edge tests below use all ordinary edges, including diagonals. **Strict pullbacks** are absent. Take homotopy fibers including their identifications. A5 computes only in its given tables. **Universe hierarchy / resizing** uses the bottom-small sites of 08, nested strongly inaccessible bounds, degreewise relative size $i$, classifier and generic total at $i+1$, working bases at $j\ge i+1$ and larger collection room. Use Y1's common $k$ and successors for additional representation problems and Q1 through Q5 for split applications. No resizing.

Work on simplicial spaces or on space presheaves on a bottom-small full site of finite posets with least elements containing the Boolean cubes with all monotone maps. Write $I=J_1$ or $D_1$ respectively. Require relative locality for the ambient families. Neither a tiny root nor locality of the base is used.

## A1. Restriction to marked lines

Let $M\subseteq B_1$ be a union of components containing the identities. For an iso-inner $p:A\to B$ assume Y1 eligibility at all ordinary starts over $M$. Thus some lift there induces equivalences by precomposition for every outgoing triangle in $B$, even when the continuation and composite are unmarked. Write $L_p$ for the universal edges over $M$. Write $S_M(p)$ for the full restriction of $B^I\times_B A$ to starts over $M$. Its parameter edges can have unmarked sides. Y1 gives

$$
C_p\times_{B^I\times_B A} S_M(p)\simeq S_M(p).
$$

Indeed the parameterized outer test is detected on vertex lifts by the first part of R3. In the square argument of Y1 the target leg and diagonal comparison are recovered by the original precomposition equivalence. The target row need only be eligible to be included in the full restriction. No continuation was discarded. The projection is mono by R1, so the resulting simplexwise existence proves the equivalence, without selecting a cleavage. With the ambient base line prescribed, L1 transposes the lift and the source fiber. Every outer test transposes in the forward construction from chains. In the other direction the common ordinary triangles test every vertex, hence R3 applies. This proves preservation and reflection of the lift spaces and their evaluations even for a nonlocal parameter. It makes no identification of the power of an arbitrary base with a reconstructed power.

For $b:D\to B$ and $N\subseteq b_1^*M$ containing identities, restrict to the new starts over $N$. Every old lift there passes all new tests since each new triangle maps to an old one. Every new universal lift agrees with the pulled lift by R1 in the pullback. Consequently, with $\pi:b^*A\to A$,

$$
L_{b^*p}=\pi_1^*L_p\cap (b^*p)_1^*N .
$$

The same argument on prescribed parameters uses the equivalence above. Comparisons on strings of substitutions are coherent because the lifts, including the projection and source identifications, form contractible spaces. On ordinary edges restriction to chains uses exactly the same space with its mark. On maps the degree $r$ comparison is L1 on $A\times F_r$ over $B$, with $F_r=J_r$ or $D_r$. Cutting out preservation on all vertex functors commutes with this comparison by the common edge test. As in R5 this is a full restriction of complete mapping categories, and permits noninvertible transformations. R1 and the vertex test identify ordinary preservation with preservation on generalized lines above the designated starts.

## A2. A formula using the full classifier

Let $j:B[M]\to B$ be the largest subpresheaf on which every edge belongs to $M$. On each representable retain precisely those components passing after restriction along every edge of the representable. This defines a subobject and has the asserted property by density. Its vertices are all vertices and its edges exactly $M$, since the interval has only the identity and constant endomaps. On chains it retains each simplex whose edges all pass. The same construction commutes with $T$ by testing $D_n$ against its ordinal edges. For $z:Z\to B$ one has $Z[z_1^*M]\simeq Z\times_B B[M]$ by the universal property. No closure under composition is required.

Let $p,q$ satisfy A1 over the same marked base. The restrictions $j^*p,j^*q$ are fully cocartesian by A1 and have codes $c,d$ in $V=\mathrm{Cat}'_i$ or $E\mathrm{Cat}'_i$. Write $H$ for the plain object of maps over the varying base from $p$ to $q$, and $H^M$ for the Transfer M moving test with domain mark $L_p$ and output mark $L_q$. Put

$$
P=B[M]\times_{V\times V}V^I .
$$

Use the two codes and endpoint evaluation. Z2 embeds $P$ in $j^*H$ by transport. With $\Pi_j$ the right adjoint of pullback, the marked object satisfies

$$
H^M\simeq H\times_{\Pi_j j^*H}\Pi_j P .
$$

To prove this, fix $z:Z\to B$ and a plain map over $Z$. The domain test is $Z_1\times_{B_1}L_p$. By A1 this is exactly the universal mark on the restriction to $Z[z_1^*M]$, viewed inside the source over $Z$. The target test agrees there for the same reason. Hence passage is precisely factorization of the restricted map through $P$. The space of such factorizations including its path is empty or contractible. Adjunction gives the formula on every $Z$. This proof compares the evaluation as well as the objects. Under a smaller marking apply the test anew to the smaller domain. A passing map remains passing by A1, while reflection need only hold on the retained edges.

For transformations, replace the plain test by maps out of the source times $F_r$ over the same base. On $B[M]$ replace $d$ by the code of the vertical $F_r$ power of $j^*q$. By D4 this imposes passage on exactly the vertex functors. Restriction of the plain problem is the corresponding plain power problem by currying. The same pullback therefore computes every degree, naturally under ordinal operators. The map back to the global plain problem remembers the action on unmarked arrows. All these formulas agree under change of mode by testing $Z$ and $TZ$ as in A1, since the marked restrictions correspond and L1 compares both plain evaluations. No general commutation of restriction with dependent products is needed. Relative size $i$ suffices for the formula, since on a representable the restricted parameter is a subobject of a small test and sections of the pulled bodies have the small product bound.

The use of $H$ is essential. Over $J_1$ with only identities marked take one object at each endpoint and allow either no cross arrow or a single cross arrow. These poset nerves are iso-inner with the required lifts. They agree on the restricted code. From the family with a cross arrow to the one without, the restricted map exists but the global map does not. The latter family also has no lift of the generating edge. Conversely the existence of a code on the restriction alone does not certify A1. In Y2's four-object poset take only identities and $01$ marked. The restriction has all required lifts, yet the lift of $01$ fails against the continuation $12$ targeting $c$. For direct classification of the original family use Y1 everywhere, equivalently Y2 with its global composition test. Direct classification of a map requires preservation on that full domain.

## A3. Fixed and moving lifts

On $S_M(p)$ take the interval lift problem with its start prescribed, full interval test and output mark $L_p$. Fixed passage is the equivalence of A1 since at each parameter vertex the two constant interval maps test identities and the identity map tests the lift. For $s:K\to S_M(p)$ write $a:K\to A$ for its source. Moving passage is equivalent to the following two conditions.

1. Every edge of $K$ maps by $a$ into $L_p$.
2. In each projected parameter square all sides and the diagonal lie in $M$.

Necessity follows by pairing a parameter edge with the three interval endomaps and using degeneracies of parameter vertices for the time edges. Conversely pull back over each projected square. Its chain total is complete Segal by R2. The first path around the square, consisting of the initial parameter side followed by time, consists of universal lifts. Their diagonal is universal by composing precomposition equivalences against every continuation in the square. The other path starts with a universal time lift. Its final parameter side is universal by cancellation of that precomposition equivalence from the diagonal comparison. This argument uses the specified two triangles for the comparison of composites. All edges of the base square are marked, so A1 reflects the result into the original family. This covers all moving tests, including in ambient mode by the common probes. The space of answers when inhabited is still contractible since moving passage cuts out a subobject of the fixed answers.

At the root $B$ the fixed test for maps in A2 sees only vertical equivalences by R1. At a point root with the base map held fixed, fixed testing instead gives the preserving mapping category by A1 and density as in Z3. Moving there further requires the independent parameter arrows to act by equivalences. Pairing with identities forces vertical equivalences at all objects. Conversely the mixed edge is the composite with such an equivalence over a repeated-start triangle. Precomposition by it is invertible by the vertical inverse laws, so the composite is universal over the same marked edge. R2 on simplex pullbacks detects equivalences of the transformations pointwise. These three tests have different domains.

## A4. When the source test alone suffices

Uniformly for all A1 families, condition 1 in A3 suffices exactly when every square in $B$ with both time edges and initial parameter side marked has marked diagonal and final side. Sufficiency is A3. For necessity use the identity family and that very square as an interval of starts. All edges of the identity family are universal, so the asserted implication forces those two marks.

On a complete Segal base this property is equivalent to closure under composition and the implication

$$
u\in M,\quad vu\in M\quad\Rightarrow\quad v\in M .
$$

Indeed composition follows by taking the first time edge to be identity and the other path to be the two given marked arrows. For cancellation use first time edge $u$, final side $v$, initial side $vu$ and second time edge identity. These squares use a composition triangle and a degeneracy. Conversely compose on the path beginning with the initial side, then cancel the first time edge on the other path. The comparison path on the diagonal preserves the mark. On the nerve of $[2]$ with only identities, $01$ and $02$ marked the cancellation square fails despite composition closure.

In the complete nerve of finite pointed sets the inert mark satisfies both conditions. For inert $u$ every nonbase element of its target has one preimage. For each nonbase target element of $v$, the preimage under $vu$ is the disjoint union of these singletons indexed by its preimage under $v$, since $v$ preserves the basepoint. Thus $vu$ is inert exactly when $v$ is. Permutations preserve the computation. In particular A3's projected-square requirement for inert lines follows from its source test. This discharges that requirement in this instance and retains it for general marks.

The restricted code therefore gives coherent projection transports, and A2 computes preservation provided the underlying maps over the full base are supplied. Nothing here proves tuple realization, the decomposition of mapping spaces by postcomposition with target projections, or active representability. Even the restricted code need not recover the operations. Take the inert wide subcategory and the full finite pointed set category, both projected by inclusion into the full category. On complete nerves the maps are iso-inner by the Segal comparisons and complete fibers. In the first total there is a single lift at fixed source over each inert arrow up to equivalence, and precomposition on mapping fibers is an equivalence because a continuation is inert exactly when its composite with the inert arrow is. In the second total this holds by identity projection. The restricted families agree, but only the second has a lift over the active fold with two inputs. Claims about operadic tests, envelopes or their universal properties require separate proofs.

## A5. Split use of a designated family

Assume Q1's presentations and bounds. Give an actual display presenting $p$ over a fibrant $B$, with the specified component marks. Form the power and start pullback as in Q3. Retain cells all of whose vertex starts lie over $M$, including all restrictions of each cell. This presents $S_M(p)$ since on every horizontal representable it selects exactly the vertical components passing all vertex tests. Indeed the start object computes the derived one by fibrancy and the display, and imposing these conditions retains entire components. Use the Q3 arrays over this parameter with its given line, initial face and full interval test. Their fixed projection is a display by Q3 and an equivalence by A1 and A3. Hence it is a trivial fibration. An external section chosen against the empty inclusion gives a simultaneous solution strictly stable by precomposition of these data. It factors through moving arrays on precisely the A3 locus, which is tested on every parameter edge of a cell. The time evaluation is the A1 transport with its comparison by contractibility. A2's restriction to marked base simplices alone would miss parameters with unmarked transverse arrows, so the fixed construction uses the entire start parameter.

Section entries cost $i$ relatively for this interval display by Q1. Charge the given base and independent observer at their own levels. This constructs a section for the given presentation without requiring a partial classifier or producing a split calculus for operads. For a frozen C1 use retain Q4's bottom presentation of every frame family on its arity, actual signature and matching observer, all prescriptions and joint semantic assignments. The coordinate can be supplied semantically. Introduction and safety still require their own derivations. Q5 applies to the entire interpreted proof, including comparisons after substitution.

## A6. Uniform costs and the remaining certificate

**Assumption tags. External choice** uses Q1's model and recoding choices, Q3 and A5's generic sections, and the metatheory of Phase III VI. **Vertex detection** uses A1 and A3 for the marked data, with no vertex criterion for an arbitrary joint assignment. **Strict pullbacks** are absent, retaining only the chosen table equations. **Universe hierarchy / resizing** uses Q1 through Q5 and the Y1 ledger for promotion. No resizing.

Here is a check of sharpness at the discrete levels of the hierarchy. For a cell the table of a section uses a product indexed by restrictions and domain entries at level $a$, with values at level $b$. Regularity bounds the union of all indexing sets and all participating value sets below the height at $m=\mathrm{max}(a,b)$. The strong limit property bounds the graphs of functions by the power set of the product of those two unions. Naturality, actual boundary entries and invariant mark tests select subsets. Thus $m$ suffices for the entries, even when determining those subsets is a separate semantic problem. Every lower level can fail uniformly. If $m=b>0$, a singleton domain and discrete body of size $\kappa_{b-1}$ already require $b$. If $m=a>b$, use a discrete domain of size $\kappa_{a-1}$ and two constant choices. All functions occur, exceeding the preceding height. Take constant discrete diagrams over a point with empty boundary and all edges passing. They are displays by the component test of Q6 and the counts are counts of components, so replacement by equivalent diagrams cannot lower them. At zero there is no preceding level. Guarded C1 tuples cost zero, so only the body bound remains.

The collection of input tables costs the next level by labeling entries in the lower universe as in Q1, with the additional spacing for the particular generic bases and totals. Already at a point the classifier for level $i$ contains distinct components for all discrete cardinalities below $\kappa_i$. These cardinals are cofinal and regularity forces at least $\kappa_i$ components. Hence the successor is unavoidable uniformly, and a code for this classifier as a type is in the universe at $i+2$. This reasoning does not charge the entire classifier to a single fiber. For the universal interval lift the relative section entries cost $i$ even over the large start parameter. The semantic predicate defining a subtable and its presentation as independent evidence are different inputs. The latter retains its actual bound. No minimal value of a model existence threshold is asserted.

For precision, a use of the new comparison in Q4 factors into the following operations.

1. Compute the actual observer and domain predicates on the total after each earlier assignment. A2 tests only $L_p$. A3 and A5 use the full interval domain. To use a partial output in a C1 slot give a bottom display with the prescribed comparison on the entire arity, a signature observer whose pulled mark is the indicated predicate there and the safe line. Keep every label, overlap and prescribed path. Neither restricting the plain problem to $B[M]$ nor knowing passage on $L_p$ provides full-domain safety.
2. Apply D3, G1, O1 and X1 through X4 of Phase III on Q4's polarized input. For a strict problem the sharpened answer equals the source after weakening to the extras. For the based problem the answers agree after specializing the free based pairs and retaining specialized extras. Abstract the later variables over each pair and lift the specialized answer back by based induction. Doing this again to the comparison, including extras, produces a path computing to reflexivity there. X5 compares reruns with the two compatible specialization squares. Without those squares one still pulls the original certificate along its actual cut.
3. Over the preceding parameter $R$ the next assignment is the pullback $L\times_K A$ of the proposed solution and the required display over their common observation diagram. A point includes the comparison to that observation. Passing to the next coordinate transports its type and value together along this comparison. Thus induction gives a realization of the whole telescope exactly on a section of the iterated total. Use the graph of an actual compared evaluation or Y4 descent, retaining any additional laws. The mono in A1 suffices for the canonical lift, and Y5 shows why adding endpoint data can change this conclusion. Erasure by O1 leaves the assignment issue of Transfer F6 and F8. Without such an assignment the source comparison lives over the extended source. Universal properties after a change of competitors require testing the specified mate on those competitors.
4. Apply X6 and Transfer F2 to the source, extracted deduction and comparison separately, closing under declarations, arities and complete proof dependencies and adding semantic hypotheses at every use. Recompute after composition. For indexed level $n$ include labels, lists, comparisons, frames at one and upper universe and lift levels. For $p$ include the levels of all proof premises, with conversions, safety, branches and intersections. The joint bound is

$$
h\ge\mathrm{max}(n+1,p).
$$

Phase III L 1.2 compares types at level $n$ via quotation into $U_n$ and decoding, using term functionality only once the result type comparison is available. This spends one level. Intermediate proof expressions are interpreted in their original scopes through $h$. L 1.1's distinct literal guards after entailed-equal shape substitutions exclude a uniform same-level rule even though particular comparisons may cost less. L 1.3 gives the action on the bounded index and L 5.4 permits enlargement preserving the old presentation. In Q6 the explicit beta comparison, forced patch equality and the $U_0$ frame use at most level one, so the uniform choice is two. The supplied fixed coordinate computes the noninvertible arrow by evaluation. The same assignment fails the moving test already at the initial side. No new safety or computation rule follows.
