---
type: research-note
title: "Which marked sections survive change of mode?"
---

[Transfer & promotion](../index.md) · [Marked mode transfer and classified lifts (M1–M7, C1–C7)](index.md) · Next → [classified-lifts](classified-lifts.md)

# Which marked sections survive change of mode?

This paper and its companion on classified lifts use the notation of the shared marked specification. The argument starts with the two actual evaluation tests. In particular, safety is imposed before any restriction to the boundary. A crucial simplification is that the horizontal vertex and the horizontal edge are common probes. A general predicate on a whole diagram need not have this property.

**Tags for each definition, lemma, assertion and example M1–M7, including proofs.** External choice — classical background for spaces, no choice of solutions. Vertex detection — none assumed. The proved component tests below concern maps to subobjects of spaces. Strict pullbacks — none, all limits derived. Universe hierarchy / resizing — nested strongly inaccessible bounds, sites and finite shapes bottom-small, fibers indexed by $i$, a working level $j\ge i+1$ containing all data and diagrams, further room for categories. No resizing. Products over large contexts are charged to the working level unless the small estimate below applies.

## M1. Reflection and its probes

Let $\mathcal C$ be presheaves of spaces on a bottom-small full category of finite posets containing the Boolean cubes, with all monotone maps. Write $\mathcal P$ for presheaves of spaces on nonempty ordinals. For the classifier argument assume also least elements in the site posets. Denote by $D(B)$ the discrete presheaf of monotone maps into $B$, by $NB$ its chain nerve, and put $D_n=D([n])$, $L=D_1$, $J=y[1]$ in the chain mode. The construction uses

$$
(TV)_n=\mathrm{Map}(D_n,V),\qquad (EA)(B)=\mathrm{Map}(NB,A).
$$

Here is a verification of the adjunction used throughout. The initial-block inclusion of $[n]$ into the $n$-cube is split by counting ones. Thus $D_n$ is a retract of a representable and mapping out preserves colimits by retract, as well as limits. Transformations between poset diagrams are exactly monotone maps by testing points and edges and then evaluating at all points of each poset. So $TyB=NB$ and $TD_n=y[n]$. The adjunction follows first on representables, then on their colimits by density. Its counit is evaluation on $TD_n$, hence invertible. This reconstructs the reflection of Tiny L–M, using HTT 5.1.3.1, 5.1.5.3 and 5.1.5.6. For $r=0,1$, put $V_r=\mathrm{Map}(D_r,V)$ in $\mathcal C$ and use ordinary evaluation in $\mathcal P$. These spaces agree under $T$ with face maps and degeneracy $s$. In particular this is true of any parameter, any observer and any of their maps, regardless of locality.

On slices use $E_X A=X\times_{ETX} EA$ for $A$ over $TX$. Taking fibers of the adjunction gives $T\dashv E_X$ on these slices with invertible counit. Both commute with reindexing by pullback pasting and left exactness. Call $Y\to D$ relatively local if its relative unit $Y\to E_DTY$ is invertible. The essential image is closed under limits in the slice and under pullback. It is closed under composition by successive cancellation of the two unit pullbacks.

## M2. Boundary and the plain mate

Over $X$ take $p:D\to X$, $i:K\to D$ a boundary mono, $q:Y\to D$, $a:K\to Y$ over $D$. For a finite union of patches the section $a$ includes compatibility on the full diagram of overlaps. Objectwise a union of two subobjects of spaces is a pushout over the intersection, as is seen on components. Mapping out gives both restrictions and their path on the intersection. Iteration on the union and on its intersection with the next patch retains higher data. This also handles empty and repeated patches. Apply $T$ to the entire diagram. It preserves those limits and colimits. Endpoint graphs, tuple operations, and the two weak inequalities on bits restrict to the chain ones by M1. Pullback therefore translates moving guards too.

Write $D_Z=Z\times_X D$ and likewise for $K$. Form

$$
H=\Pi_pY\times_{\Pi_{pi}i^*Y}1_X,\qquad c:H\longrightarrow E_X H'.
$$

The legs are restriction and $a$, and primes mean reconstruction on the translated inputs. By transposition a test $u:Z\to H$ over $X$ consists of a section $v:D_Z\to Y$ over $D$ and a path $v|_{K_Z}\simeq a_Z$ there. The map $c$ acts by applying $T$ to this pair and using the comparison of the domain pullbacks. This is defined without a locality assumption. If $q$ is relatively local, maps over $D$ out of $D_Z$ into $Y$ are the maps over $TD$ from $(TD)_{TZ}$ into $TY$. The same holds on $K_Z$ and these equivalences intertwine both legs by naturality. Taking the fiber proves $c$ invertible, recovering Tiny AN. This proof keeps paths between extensions with their prescribed boundary homotopies. It does not equate a path in this fiber with an arbitrary homotopy of the interior.

## M3. Actual observations

Allow a domain mark $A\subseteq D_1$ containing identities. Take $o:Y\to O$ and $M\subseteq O_1$ containing identities. All these subobjects are unions of components of spaces. The actual C1 case uses $A=D_1$, the signature type as $O$, its given mark, and a line $w$ with marked edge. Direct value markings use $O=Y$ and $o$ identity. For moving and fixed respectively set

$$
B_1=A,\qquad B_0=X_0\times_{X_1}A,\qquad U_r(Z)=Z_r\times_{X_r}B_r.
$$

Here $X_0\to X_1$ is $s$. For $r=1$ keep the edge of $Z$. For $r=0$ use $s$ on the given vertex of $Z$. These maps, with the original edge of $D$ and the indicated comparison in $X_1$, define

$$
U_r(Z)\longrightarrow (D_Z)_1\longrightarrow Y_1\longrightarrow O_1 .
$$

Denote the composite by $e_r(u)$. The witness at $u$ is the space of sections over $U_r(Z)$ of $e_r(u)^*M$. It is empty or contractible by monicity. This description includes both an edge of $D$ above a degenerate base and the comparison to that degeneracy. It never substitutes the test that an arbitrary edge of $Z$ becomes degenerate in $X$. Restricting the moving test along $s$ gives the fixed one.

For representation one may more generally take a space $W\to O_1$ of evidence with arbitrary fibers. Put $b:U_r(H)\to H_r$ for the projection, and let $C_r$ be right adjoint to degree $r$. At site object $B$ its value on $V$ is the power of $V$ indexed by maps $[r]\to B$, by evaluation on representables and density. Use the ordinal version on chains. Form

$$
P_r=\Pi_b(e_r(1_H)^*W),\qquad H_r[W]=H\times_{C_r(H_r)} C_r(P_r).
$$

The subscript in brackets notation specifies the test, so $H_r[W]$ is an object over $H$, unlike the space $H_r$. The unit and the two adjunctions identify the mapping fiber over $u$ with exactly the stated section space, including its paths. Write $H^m,H^f$ for $W=M$ and $r=1,0$. For this case the projections to $H$ are monic. A proof-relevant $W$ is extra semantic structure. For instance weakening to fixed restricts evidence, but fixed introduction from a base value would need evidence on identities.

When the domain and body are relatively $i$-small, sections at a representable over $X$ use only small pullbacks of the domain and its subobject, and small fibers of the body. The space of sections is small by limits over the small diagram of elements. The boundary fiber remains small. A mono adds no size, even if $O$ is large. For $W$ with small fibers the same estimate applies to $U_r(yB)$, using its inclusion into $(D_{yB})_1$ for moving and the pullback along degeneracy for fixed. Thus there is no lowering of a universe by treating a large witness space as a proposition.

## M4. Transfer theorem for the two tests

Use the translated observer $To$ and the same $A,M$ or $W$ under M1. Then, even without relative locality, there is a canonical equivalence over $H$

$$
H_r[W]\simeq H\times_{E_X H'}E_X(H'_r[W]).
$$

Indeed $U_r(Z)$ is identified with $U'_r(TZ)$ by applying M1 to every leg, including $s$. Under this identification $e_r(u)$ is $e'_r(cu)$, where $cu$ here denotes the transposed test. This follows by taking degree one of $Tv$ with its domain projection and composing with $To$. Thus the two section spaces over that same test are equivalent by pulling back the same evidence. The calculation works on all diagrams of $Z,u$, so comparison over $H$ follows by Yoneda. It is also the mate of the map obtained by applying $T$ to the universal solution with its evidence. Applying $T$ to the formula and using the counit gives the analogous pullback over $TH$ along $TH\to H'$.

In particular if $q$ is relatively local then

$$
H^r\simeq E_X((H')^r),\qquad TH^r\simeq (H')^r
$$

for either convention, with $H^r$ denoting the corresponding marked object. No locality of $X,D,K,O$ or of a code for $M$ is needed. Absolute safety of a given term on a context $V$ is factorization of its degree-one map on all $V_1$. It is preserved and reflected directly, even for a nonlocal body. Equality transports the factorization. An observed base term on $X$ evaluates on a fixed test via an identity, so suffices there. On an arbitrary evaluation graph all parameter edges go into the moving test for the full domain mark. This proves safety after moving evaluation. For a restricted domain mark one needs that graph to land in it. A line with marked generic edge is safe since its other tested edges are identities. These are semantic statements and give no completeness of a syntax of safety proofs.

If $q$ is arbitrary the exact remaining obstruction for the matched tests is the pullback of $c$ to the chain solutions with evidence. Equivalence holds precisely when every such solution on $TZ$ for every $Z\to X$ has contractible space of plain refinements on $Z$ including the identification after translation. This follows by taking the fibers of the displayed pullback on maps from $Z$. For instance in Tiny AN let $W_0\subset L^2$ be the union of the two comparison subobjects. With $D=L^2$, $K=W_0$, constant value $W_0$, prescription identity and all edges marked, $T$ makes $K\to D$ invertible since any two cuts of an ordinal are comparable. A section before translation would retract the square onto $K$. Its composite with the inclusion fixes every vertex, hence is identity by M1, although the identity square has incomparable projections. This fails already for discrete objects.

The restricted refinement criterion can succeed strictly beyond the plain comparison. Over a point take terminal domain, no boundary, body $W_0$, identity observer and only identities marked. The plain comparison is $W_0\to L^2$ up to equivalence by M1 and $TW_0\simeq J^2$. For the moving test on each site representable the two sides both give the four constant maps. Indeed each point of the test is joined to its least element by an edge, so a passing map to the square is constant on vertices and hence constant. Each constant factors through $W_0$. The same argument on ordinals gives the constant four-point presheaf after marking, whose image under $E$ is also constant by connectedness of the nerves. Thus equivalence of the marked objects does not require equivalence of the plain ones. Here the site has least elements as in the specification.

## M5. Changing marks, observers or evidence

Suppose the plain comparison is an equivalence and a different target test is prescribed. This includes a value equivalence to a newly decoded family and a specified identification of its prescriptions. Work over the common plain object, transporting along that equivalence first. For subobjects the exact forward criterion is that the target test pass on the image of the **universal** passing section (test with $Z=H^r$). Necessity follows from evaluation of a comparison over the plain mate. Sufficiency follows by pulling this factorization back along every map to $H^r$. Uniqueness, including coherence, follows by monicity. The reverse criterion tests the universal target solution, brought back along the plain equivalence in the slice over $X$ using $E_X$. Both give equivalence. This is implication on individual solutions, stronger than implication between statements of existence.

Here are tests on the input diagrams which avoid computing those universal sections. On $D_1$ require $A'\subseteq A$ for forward transport and on $Y_1$ over $A'$ require

$$
o_1^*M\subseteq (o'_1)^*M'.
$$

Use the degree identifications or pull both observers back to the same presentation. Indeed the new $U_r$ maps to the old one. Restrict the old factorization there and compose with this inclusion. For reflection reverse roles. It suffices in either case to check inclusion on edges actually reached by the corresponding tests, for example on edges over $s(X_0)$ for the fixed case. With arbitrary evidence use a map of the corresponding pullbacks of evidence on that common range. Equivalence of tests and of the evidence there gives equivalence by the same two operations. More generally a square comparing two witness diagrams over each plain solution induces an equivalence of witness spaces exactly if its section comparison is invertible there. Indeed take the fibers of maps of total spaces over the plain equivalence in one direction and reassemble by dependent sum in the other. For evidence on $V\to H$, an ambient family $F\to V$ with section prescribed on $N\to V$ can itself be used as a witness problem. Relative locality of $F$ and identification of its translation with the requested family and boundary suffice by M2 over $H$. Iterate on the total of the previous fields. This handles dependent equations and compatibility of chosen witnesses on overlaps. If the witness restriction to $N$ is an equivalence onto the required data after every parameter change, its fibers are contractible and it adds no condition. No such assertion follows from bare nonemptiness at each edge.

For a precise failure with changed observations use $D=L$ over a point, terminal body, observer identity on $L$, and compare the full mark with identities alone. The universal section fails the latter even for fixed tests, by the unique nonidentity edge. This gives preservation in just one direction, and swapping marks reverses it. Use a constant line at zero if a marked signature line is required. For unchanged marks take $X=L$, $D=X$ with identity projection, terminal body and observer the parameter with identities marked. Fixed holds universally and moving fails over $1_X$ despite all constant vertices passing. Hence no moving safety elimination from fixed evaluation, and no detection of a varying proposition by horizontal vertices alone.

A separate failure concerns evidence beyond C1. Allow an extra witness requiring the identity section of $L^2$ to factor through $W_0$ of M4. Attach it to the terminal plain solution over a point. It fails by the uncovered square and holds after $T$. This is a monic witness but lacks relative locality and is not a common-probe observation. Thus even proof irrelevance alone does not extend M4 to arbitrary predicates.

## M6. Reindexing and dependent use

For $g:X_*\to X$ pull back every display and prescription, and take inverse images of the given marks. For moving, $B_{1,*}=X_{*,1}\times_{X_1}B_1$. For fixed, substitute into this expression and pull along $s$ to obtain $B_{0,*}=X_{*,0}\times_{X_0}B_0$ by naturality. Therefore a test from $Z\to X_*$ uses the very same $U_r(Z)$ and observed map as its composite to $X$. The section adjunction on $D_Z$ and its boundary gives the corresponding plain reindexing. It follows that the objects with evidence reindex coherently, even when an edge collapses under $g$. Reindex the parameter itself, retaining its own moving edges.

For a string of substitutions, these comparisons are obtained from the projections on the entire pullback diagram, then transposition with evaluation, then limits of diagrams of restriction maps. They have the same construction on every subinterval and on diagrams of tests of any simplex dimension. Functoriality of limits, naturality of the adjunctions and full faithfulness of Yoneda therefore supply the composites and higher identifications. This also proves compatibility with deletion of patches by restricting the boundary path, forgetting evidence, and moving-to-fixed weakening by $s$. A dependent continuation pulls back along the pair consisting of the base map and the observed evaluation with its triangle. This is the same cone comparison, iterated. For evaluating at tuples use the graph of the tuple in that cone. A new unrelated coercion would need its own square as in M5.

## M7. Where promotion enters

A mark is a proposition **over** an extension. If $H$ is subterminal over $X$ so is $H^r$. If $H$ is terminal there, $H^r$ is terminal exactly when the plain universal evaluation passes. Both assertions follow by taking fibers on all tests and using the diagonal criterion for monomorphisms. In general solutions can be a two-point space already with terminal domain, empty boundary, constant discrete pair and full marks. Even a marked subobject of a noncontractible solution space can become terminal, so for a given problem it is the retained projection that must be tested.

For later use let $P\to X$ be subterminal in either presheaf mode. If its pullback along an effective epimorphism $U\to X$ has a section, the space of sections over $X$ is contractible. Pull back to every term of the Čech nerve, where the section spaces are now contractible by monicity and a projection to $U$. Their limit computes sections over the realization $X$ by mapping out of a colimit in the slice. This proves the claim, stably since effective epimorphisms here are component surjections stagewise by the image formula (HTT 6.2.3.4–5), preserved by pullback. Equivalently it suffices for each representable element to have a lift up to path, with no selection, by the same stagewise image criterion plus monicity. Mere existence in the slice means terminal image and suffices directly. If $P=E_X P'$ one can instead make this test on $P'$ over $TX$ by adjunction. A cover of the chain base need not have been a cover of the ambient base.

The companion question is to construct a subterminal family for each universal problem including its cone or comparison maps, and justify why the proposed flat tests cover its base or detect its image. M5 disproves automatic detection on vertices. Separate stable descent of the chosen family from uniqueness of witnesses for a fixed candidate.
