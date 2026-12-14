---
type: research-note
title: "When first-row restriction computes dependent sections"
---

[Research](../index.md) · [Models and constructions](index.md) · Next → [cartesian](cartesian.md)

# When first-row restriction computes dependent sections

This note gives a sufficient condition and a construction on arbitrary small quasicategories. It also gives a one-way transfer for adjunctions. The following arguments are reconstructions using the two model structures specified below. They do not use a general assertion that right adjoints preserve dependent products.

## 1. Contraction relative to parameters

Use the notation and size bounds of the split displays. Let $d:U\to T$ have a section $e$ and a map $h:U\times I\to U$ over $T$, constant on $e$, from $ed$ at zero to the identity at one. Let $q:F\to U$ be a display. We require **relative covariance**. For every mono $M\to N$ over $T$, every directed homotopy $N\times I\to U$ over $T$ with a lift on the initial end and a compatible lift on $M\times I$ extends to a lift on all of $N\times I$. This is exactly triviality of the initial-vertex comparison for powers over $T$. Absolute covariance implies this test, and pullback over $T$ preserves it. In the dual statement exchange the ends of the homotopy and of the lifting test.

Let $S$ be the object of sections along $d$, so maps from $Z$ over $T$ to $S$ are lifts to $F$ of $Z\times_T U\to U$. This is the section table of the product construction. The product exists even for arbitrary $d$, although general display closure there required a fibration. Let $S_0$ be the analogous simplicial object of sections of $R q$ along $R d$ over $R T$. Restricting the evaluation map gives a canonical map $c:R S\to S_0$.

**Theorem.** The following are trivial fibrations, the first in vertical Reedy structure and the last two in the ordinary Kan model structure on simplicial sets.

$$
S\longrightarrow e^*F,\qquad R S\longrightarrow S_0,\qquad S_0\longrightarrow (R e)^*R F .
$$

The composite of the last two is the first-row restriction of the first. All three comparisons commute with base substitution, using the canonical identification of section objects or the table convention. In particular $S$ is a display over $T$ since the first target is one.

**Proof.** For the first map take a mono $L\to K$ over $T$. Put $N=K\times_T U$. The lifting data are a section on $L\times_T U$ and values on the center $K$, agreeing over $L$. On their union $M$ inside $N$ they give a map to $F$ over $U$. The homotopy on $N$ induced by $h$ preserves both pieces. Lift it at the start using the prescribed center values, and on $M\times I$ by following the homotopy in $M$ and then the given map. These agree because the start is the center. Relative covariance supplies the extension. Its final end is the required section. This proof only uses products, unions and lifting.

For the second map take a simplicial mono $L\to K$ over $R T$. By $D\dashv R$ put $N=D K\times_T U$. A section on the first row over $K$ is exactly a map $D R N\to F$ over $U$ by adjunction. The canonical inclusion $D R N\to N$ is monic, since every total vertical degeneracy is split by a vertex. Combine this map with the given higher section on $D L\times_T U$ using

$$
M=(D L\times_T U)\cup D R N\subseteq N.
$$

The intersection is $D R(D L\times_T U)$, by taking inverse images of vertical degeneracies over the vertically constant $D K$. Explicitly a degenerate pair belongs to the first piece precisely when its $K$-coordinate lies in $L$. Thus the prescribed maps agree. The center over $D K$ factors through $D R N$ by adjunction. Both pieces are invariant under the homotopy, since $I$ is vertically constant and the homotopy is over $T$. The preceding lift now extends **the whole row** and the section over $L$ together. This is right lifting against every simplicial mono.

Finally $R q$ satisfies the relative simplicial endpoint test by applying $D$ to a lifting problem and using adjunction, since $D$ preserves products, unions and monos. Apply the first proof in simplicial sets. Evaluation gives the composite identity on every test simplex. Base change pulls back $e,h$ and identifies sections by the same universal property, with composition compatibility because these identifications preserve evaluation. No natural choice of fillers is needed. This proves the theorem.

## 2. Realizing the hypotheses and limits of restriction

For a family $A\to T$ take $U$ to be its horizontal arrows with source a section $a:T\to A$, endpoints and arrows taken over $T$. The display $U\to T$ is given by fixed initial restriction. Its center is $1_a$. For an arrow $g$ use

$$
h(g,t)(s)=g(\mathrm{min}(s,t)).
$$

The minimum on the ordered two-point set induces a simplicial map. This formula has the prescribed source, is constant on identities, and gives exactly the required ends. Thus evaluation works for any relatively covariant family on the total underobject, even without composition on $A$. The dual uses maximum on arrows into a fixed target. The extension of this result to relative parameters is significant when $a$ itself is a variable.

If $A$ has trivial relative inner two-horn comparison, $U\to A$ by target is relatively covariant. Here are details of the only extra filler argument. A lifted arrow in this family is a square with bottom $g:a\to x$, right $k:x\to y$, and left $1_a$. Split along the diagonal. The first triangle with given bottom and right admits extension with arbitrary parameter boundaries by the inner test. In the second triangle the first edge is degenerate and the long edge is the new diagonal. Let $C$ be the parameter object of triangles with first edge degenerate, with all vertices allowed in a common fiber. Projection to the second edge is a trivial fibration by pulling back the inner test with first edge an identity. Its section duplicating the first vertex is a weak equivalence. Projection to the long edge has the same section, so is a weak equivalence by two out of three. It is a fibration by restriction to the union of first and long edges with the first prescribed as an identity at the source of the long edge. This uses the fixed boundary calculation of displays. Thus it too is trivial. Pull back to fix $a$ and fill the second triangle, including prescribed parameter boundaries. They glue to the square. This proves the claim and its dual by reversal.

Consequently for a covariant display $C$ over $A$ the dependent product of maps from $\mathrm{hom}_A(a,x)$ into $C(x)$ evaluates by a trivial fibration to $C(a)$. Indeed that product classifies the very same sections as the pullback of $C$ to $U$, by splitting a pair of variables. For any $C$ covariant on $U$ directly the theorem gives dependent evaluation. Both results compute the corresponding simplicial evaluation after first-row restriction up to the specified trivial fibration $c$. This is a statement about the maps, stronger than abstract weak equivalence of their sources.

**Why a comparison proof is needed.** Let $K$ be the nerve of the groupoid on two objects with exactly one morphism between any ordered pair. Put $X_{m,n}=\mathrm{Hom}(\Delta^m\times\Delta^n,K)$. This equals the set of arbitrary labelings of the grid of vertices by the two objects. For a target use $Y=D K$. Both are Reedy fibrant. Indeed $X$ is the coskeleton of a set of labels at bidegree zero so maps into it extend along every mono by labeling the remaining vertices, and $Y$ is vertically discrete. The first row of $X$ is $K$. The identity $R X\to R Y$ cannot be the restriction of any $X\to Y$, since a vertical edge in $X$ joins the two vertices while every vertical edge in $Y$ is constant. Thus the comparison for maps into a constant **family** on this domain can even fail surjectivity at vertices. The theorem supplies additional hypotheses for the products it treats.

## 3. Analytic instances, including arbitrary left fibrations

Here are the precise external inputs. L Proposition 2.1.2.6, pp. 63–64 (81–82), identifies lifting for left fibrations with lifting against the initial vertex of the interval combined by pushout product with every simplicial mono. The proof filters a prism by its maximal simplices to obtain the horn extensions and retracts a horn problem from a prism by lowering the vertex immediately after the missing index at time zero. Hence absolute covariance implies a left fibration on the first row, without any completeness hypothesis.

Write $J$ for the largest Kan subcomplex of a quasicategory. For a small quasicategory $X$ put

$$
W(X)_{m,*}=J(X^{\Delta^m}).
$$

Joyal and Tierney, *Quasi-categories vs Segal spaces*, Contemporary Mathematics 431 (2007), 1.9, 1.13, 1.16, 4.9–11 and 5.11, pp. 282–283, 301–302 and 307 (6–7, 25–26 and 31), give the cartesian Joyal model structure, the walking-isomorphism criterion for categorical fibrations between fibrant objects, the core adjunction and preservation of fibrations and equivalences by the core, the power calculation, completeness of $W(X)$ and preservation of fibrations by $W$. In particular $R W(X)=X$. First-row restriction on complete Segal spaces participates in a Quillen equivalence. We spell out stronger properties on the specific diagrams needed here.

A left fibration $p:E\to X$ over a quasicategory is an inner fibration so $E$ is a quasicategory. It lifts against the inclusion of zero in the nerve of the walking isomorphism. Indeed the natural transformation from the constant-zero functor to the identity contracts that nerve in our direction, fixing zero. Given a lift at zero apply L's prism test with that point as prescribed side and the constant lift at the start. At the end one obtains the required lift. Thus $p$ is a categorical fibration by 1.13.

The functor $W$ preserves pullbacks along categorical fibrations. Powers preserve them, the resulting pullbacks are quasicategories by the fibration condition, and $J$ preserves them by adjunction, since the pulled core fibration is Kan. Also

$$
W(X)^{D K}\cong W(X^K)
$$

for any small simplicial $K$. Indeed the horizontal weighted limit at $K$ is $J(X^K)$ by 4.9, and evaluation at horizontal degree $m$ replaces $K$ by $\Delta^m\times K$. Finally $W$ sends trivial categorical fibrations to Reedy trivial fibrations. By 5.11 they are Reedy fibrations, and each power by a simplex preserves trivial fibrations by the cartesian model structure, so 1.16 gives column equivalences. These facts prove that $W(p)$ is a covariant display. Its comparison at the initial vertex is $W$ of the corresponding simplicial comparison by preservation of the power and of the pullback along $p$. The latter simplicial comparison lifts against all monos by L, so is a trivial categorical fibration. This proves the claim for actual analytic inputs.

In particular let $a$ be a vertex of any small quasicategory $X$. Use the arrow model $U_X$ of its undercategory, the fiber at $a$ of source on $X^{\Delta^1}$. This map is a categorical fibration by 1.9. Hence $U_X$ is a quasicategory and the underobject of $W(X)$ at $a$ identifies with $W(U_X)$, with the same identity center. Take **any** small left fibration $F\to U_X$. Its image under $W$ satisfies section 1. It follows that restriction of the internal section object to the first row maps by a trivial Kan fibration to the simplicial object of sections over $U_X$, which evaluates by a trivial Kan fibration to the actual fiber over $1_a$. A left fibration over $X$ gives the ordinary case by pulling back along target. The section simplicial set in this case has $n$-simplices maps $\Delta^n\times U_X\to F$ over $X$, with $F$ here denoting the original total space over $X$. Consequently the comparison sees all higher simplices of the specified map. Opposites give the right fibration formulation. No equivalence with every groupoidal cartesian fibration in an arbitrary cosmos is used. Closure under pullback of these analytic instances follows from the lifting condition, and the comparison with $W$ is natural on the indicated pullbacks between quasicategories.

## 4. From uniform transposition to analytic adjunction

Let $A,B$ be small closed Reedy fibrant Segal spaces, $f:A\to B$ and $u:B\to A$ maps. Suppose given maps in both directions over $A\times B$ between the families of horizontal arrows $k:fa\to b$ and $l:a\to ub$, called $\Phi$ and $\Psi$ respectively in order of source. Assume vertical homotopies over $A\times B$ from each composite to the corresponding identity. All objects of arrows here are obtained by fixed endpoint extension. These are concrete data of the quasi-transposing kind. We prove that $R f$ is left adjoint to $R u$ in the homotopy 2-category of quasicategories. In particular Q Proposition 4.4.2 then supplies the fibered comma equivalence of the survey. We give the argument to avoid inferring naturality of triangle equations from checks on vertices.

First $R A$ and $R B$ are quasicategories. For a Segal space every horizontal inner horn restriction of weighted limits is a trivial Kan fibration by S Definition A.20, pp. 219–220 (73–74), so surjective on vertices. Alternatively take complete Segal spaces and use Joyal and Tierney 4.11. Choose a section of each inner two-horn comparison by triviality. Its long edge defines a single composition map on all composable pairs, with its triangle. Composing with an identity on either side has a vertical homotopy relative endpoints to the input arrow, by comparing the selected triangle with the degenerate one through the trivial comparison. Define

$$
\eta_a=\Phi(1_{fa}),\qquad \epsilon_b=\Psi(1_{ub}).
$$

They are families in $a$ and $b$, hence horizontal arrows in the corresponding function objects.

We claim there are vertical homotopies over the two endpoints from $\Phi(k)$ to $u(k)\circ\eta_a$ and from $\Psi(l)$ to $\epsilon_b\circ f(l)$. For the first use $T=A$ and take the underobject at $fa$ in the constant family $B$ over $A$. The output family over it is pulled back from the representable at the variable $a$ in the constant family $A$ over $A$, along $(a,b,k)\mapsto(a,ub)$. Section 2 gives relative covariance. Both formulas define sections. Their restrictions to the center have a vertical path by the identity computation just proved. Lift this path with its two prescribed ends through the trivial evaluation of section 1, against $T\times\partial P\to T\times P$. Here $\partial P$ denotes the two vertical vertices. This gives the first homotopy. For the second, use $T=B$, the overobject at $ub$ in $A$, and the contravariant representable into the variable $b$ in $B$, pulled back along $f$ in the source. The dual contraction and final vertex test give the second homotopy.

Now at $l=1_{ub}$ the first homotopy compares $\Phi(\epsilon_b)$ with $u(\epsilon_b)\circ\eta_{ub}$ and an assumed inverse homotopy compares the former with $1_{ub}$. At $k=1_{fa}$ the second compares $\Psi(\eta_a)$ with $\epsilon_{fa}\circ f(\eta_a)$ and the other assumed homotopy compares the former with $1_{fa}$. These comparisons hold in the entire parameter contexts $B$ and $A$.

For precision, a vertical path between parallel horizontal arrows of a Reedy fibrant $Z$, constant on their endpoints, makes the arrows equal in the homotopy category of $R Z$ when this row is a quasicategory. Prescribe a horizontal triangle boundary with first edge an identity, second the original arrow, and long edge following the path. At the original end take the degenerate triangle. Restriction from triangles to their boundaries is a Reedy fibration, so lifts against the vertical initial vertex, a trivial cofibration. The resulting final triangle in the row gives the equality. Apply this argument in $Z=A^B$ and $B^A$ respectively. They are Reedy fibrant by the cartesian model structure. Their rows are quasicategories since exponentiating the trivial inner two-horn comparison by a fixed object preserves triviality, so S A.21 applies again. There is a simplicial restriction map

$$
R(A^B)\longrightarrow (R A)^{R B}
$$

obtained by restricting evaluation. We use only that it sends triangles and degeneracies to triangles and degeneracies. The same holds with letters exchanged. Thus the two equalities descend to triangle identities in the actual functor quasicategories, and the chosen composites there represent composition by their triangles. This proves the adjunction. Powering by a small simplicial set preserves it by Q 4.3.3. The target is an adjunction of classes with its actual unit and counit represented. We have not identified the entire type of adjunction structures with the space of their images.

## 5. Bounds on the construction

The section theorem requires an actual contraction in the indicated direction relative to parameters and a relative endpoint lifting property. It is not an assertion for arbitrary colimit shapes or arbitrary cartesian families. The adjunction theorem consumes uniform maps with inverse homotopies. The converse from a fibered comma equivalence would require a lifting theorem for those data or a direct reconstruction with the same comparisons. Even the splitting of the dependent fragment alone does not express internal quantification over a Rezk universe of small spaces. The first-row theorem does not identify a mode for closed parameters that detects all internal equivalences. None of the arguments assumes such detection.
