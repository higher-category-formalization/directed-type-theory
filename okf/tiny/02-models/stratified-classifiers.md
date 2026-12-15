---
type: research-note
title: "Stratified universes, crisp transposition and decoding"
---

[Tiny intervals](../index.md) · [Stratified space-valued models and directed gluing (L–W)](index.md) · Next → [directed-gluing](directed-gluing.md)

# Stratified universes, crisp transposition and decoding

Continue L through O. **Tags for every assertion in P through S.** External choice — classical foundations with choice as in L, with no uniform choice of representatives or lifts added. Vertex detection — none assumed. Strict pullbacks — none. Universe hierarchy / resizing — $\kappa_i$ for fibers, $\kappa_{i+1}$ for classifiers, larger bounds as in L, no resizing. We use the same notation $P$ for the chain mode when the section letter P is not intended.

## P. Universes and locality of the class

In either mode with site $D$, set

$$
U_i(d)=(\mathrm{Small}_i(y d))^{\simeq}.
$$

Here the category is the full subcategory of the slice on relatively small families, the superscript denotes its core, and substitution is pullback. It can be computed using small space diagrams on the opposite of the ordinary category of arrows to $d$. Indeed split the family at each stage over its discrete labels. Restrictions are exactly the arrows in that category and conversely summing the pieces recovers the family. Disjoint sums and taking fibers are inverse on diagrams including maps and all coherences. This also proves the size bound, since the category of small spaces and maps is presented at the next level and the indexing category is in level zero. We always use the small presentation of this functor up to equivalence. In particular we need no set of representatives for spaces in arbitrary larger universes.

For every base there is a natural equivalence

$$
\mathrm{Map}(X,U_i)\simeq\mathrm{Small}_i(X)^{\simeq}.
$$

To see this, express $X$ as the colimit of representables over its elements, including their paths. Slice categories over a colimit in a presheaf infinity-topos form the limit of the slice categories by descent (Higher Topos Theory, Theorem 6.1.3.9 and Proposition 6.1.3.10). Restricting this limit to small families works because every stage fiber is tested at an element, and all transitions preserve the condition. Cores preserve limits. Yoneda and the colimit then give the formula. All comparisons are restrictions on the canonical diagram of elements, hence natural. The generic $u_i:\tilde U_i\to U_i$ corresponds to the identity. Its pullbacks are the indicated decodings. Level inclusions induce monomorphisms and cartesian squares on generic families by fullness and classification. Every path between codes over any parameter corresponds by decoding to an equivalence of decodings, with its entire space of witnesses, since paths in a core are equivalences. Testing with every parameter is exactly internal univalence. This proves univalence at each level without a self-containing code.

The same construction on the full covariant subcategory gives a direct classifier. In fact if the family is covariant after each restriction to a representable over $X$, check N at a stage $d$ and a point $x$ there. The required comparison of fibers is the one for that pullback at the identity of $d$, hence an equivalence. Conversely apply stability. This also shows that the class defines a union of components at each stage. Write $S'_i\subset U'_i$ for the direct chain classifier and $u'_i$ below for its **restricted** generic family. This route works on cubes as well, without $R$. It is useful when the ambient root is unavailable.

## Q. The meaning of crisp and of rar

In $C$, let $c$ be constant space and $\Gamma X=X(0)$ global sections, so $c\dashv\Gamma$ and $\Gamma c\simeq\mathrm{Id}$. The first assertion uses the terminal representable. Thus the flat comonad is $c\Gamma$. It preserves finite limits, in particular paths. A crisp parameter is a space $K$, used as $cK$. A crisp type varying over it is an arbitrary family over $cK$, including its dependence on paths in $K$. Equivalently it is a $K$-diagram of cubical spaces. Indeed apply the equivalence of spaces over a space with space families indexed by its points and paths at each stage and interchange the two diagram variables. One can see the equivalence by taking fibers and summing by homotopy colimit, since the space of paths ending at any fixed point with variable start is contractible. Descent gives its coherent form by writing $K$ as the colimit of points over $K$.

Since $F cK=cK$ by evaluation, $F$ acts on this slice pointwise, with pointwise right adjoint $R_K$. In terms of the ordinary adjunction this right adjoint sends $Z\to cK$ to $cK\times_{R cK} R Z$ along the unit. The two descriptions agree by taking fibers in the mapping-space adjunction. In particular

$$
\mathrm{Map}_{cK}(A,R_K B)\simeq\mathrm{Map}_{cK}(F A,B).
$$

The subscript denotes maps over $cK$. The map is application of $F$ followed by the counit. Pointwise adjunction supplies naturality for maps of families and all changes of crisp parameter. Applied to the family of all level $i$ types over $c\Gamma U_i$, this gives the representative and counit uniformly. They stay small by L. At a pair of types the induced map on flat function objects is obtained by applying $c$ to the equivalence of global mapping spaces. The same calculation over $K$ uses the fiberwise global sections, since these are evaluation at zero. Thus this realizes the crisp representability content of Axiom 3, including varying global inputs and the equivalence induced by the counit. If representability is packaged as a proposition, the space of representing pairs is contractible. For a fixed small $B$ the test functor $A\mapsto\mathrm{Map}(F A,B)$ on small types is represented by $R B$, itself small. By Yoneda a candidate counit amounts to a map from its proposed representative to $R B$, and the tests say this map is an equivalence. The core of such pairs is contractible, by the identity pair. This argument applies in families by the preceding pointwise construction.

For a **dependent** input $Z\to F X$ over an arbitrary powered context the section operation is

$$
\mathrm{rar}_X(Z)=X\times_{R F X} R Z\longrightarrow X .
$$

For $A\to X$, maps into this family over $X$ correspond to maps $F A\to Z$ over $F X$, by naturality and taking fibers. In particular sections correspond. For $g:X'\to X$ the comparison to $\mathrm{rar}_{X'}((F g)^* Z)$ after substitution along $g$ is invertible by preservation of pullbacks by $R$ and naturality of the unit. All comparisons use pullback on the complete diagrams, so compose coherently. This is a level-preserving family operation by L. On $R U_i$ the family $R u_i$ already has small fibers, hence a code in $U_i$, even though both objects are at $i+1$. Pull it back along the transpose of a code $F X\to U_i$ to obtain exactly this dependent operation by preservation of pullbacks. The two forms of rar specify the semantic content used here. Neither asserts an ordinary internal hom adjunction in a free variable, nor unrestricted substitution for a right adjoint to an unrelated slice product.

## R. The ambient root construction

Suppress the level on $U=U_i$ and $u=u_i$ in $C$. Over $F U$ let $M$ be the proposition that the fiberwise comparison

$$
F\tilde U\longrightarrow F U\times_U\tilde U
$$

is an equivalence. Concretely at a map $z:y d\to F U$ take the union of components on which the comparison pulled back to $y d$ is an equivalence in its slice. This is stable under restriction, hence gives a monomorphism. A map $A\to F U$ factors through it just when the pulled back comparison is an equivalence. One implication tests at all stages and their identities, the other uses base change. The property is level $i$ as a family since it is propositional with stage fibers empty or contractible. Its construction does not resize a large space of structures.

This predicate asks for lifts on the specified line. To use the version asking for covariance on the interval itself, take the family over $A\times L$ classified by the uncurried line and test all reparametrizations $L\to L$ with $A$ held fixed. This gives a subobject $M_{\mathrm{all}}$ of $F U$ by the same restriction test. Explicitly require the map $A\times F L\to F U$ given by precomposing the line to factor through $M$. This is exactly relative covariance since a line in the interval fiber over a generalized parameter is such a reparametrization, and the comparison on that line includes the whole space of starts. It implies $M$ by the identity reparametrization. For $f:X\to U$, $F f$ factors through $M$ if and only if it factors through $M_{\mathrm{all}}$, because precomposing a line in $X$ produces a line in $X$, compatibly with $f$. Thus the two constructions after transposition agree.

Form the ambient code and its family

$$
S_i=U\times_{R F U}R M,\qquad v_i:S_i\times_U\tilde U\to S_i .
$$

This is Q applied to $M$, at a base of level $i+1$. Since $R$ preserves limits it preserves monomorphisms by the diagonal characterization. For any $f:X\to U$ the space of factorizations through $S_i$ is the space of lifts of $F f$ to $M$, by adjunction. The latter is contractible precisely for covariant decoding and empty otherwise by base change of $q$ in N. This proves

$$
\mathrm{Map}(X,S_i)\simeq\mathrm{Cov}_i(X)^{\simeq}.
$$

In particular $v_i$ is covariant. It is univalent by the same core argument as in P. For a crisp family on a crisp base this factorization, after taking flat sections, is equivalent to flat covariance. With a space of crisp parameters take it pointwise as in Q. For an arbitrary context an element of the subtype enforces covariance over the entire context. Merely asking for groupoid fibers would admit the inclusion of the initial vertex in the interval, with terminal and empty endpoint fibers and no lift of the identity from its start.

## S. Comparison as represented functors

For every cubical $X$, combine R, O, P and L to obtain

$$
\mathrm{Map}(X,S_i)\simeq\mathrm{Cov}_i(X)^{\simeq}\simeq\mathrm{Cov}_i(TX)^{\simeq}\simeq\mathrm{Map}(TX,S'_i)\simeq\mathrm{Map}(X,E S'_i).
$$

This chain is natural in the whole infinity-category by O and the generic decoding formulas. Thus Yoneda gives an equivalence $a:S_i\to E S'_i$ equipped with $v_i\simeq a^* E u'_i$ over $S_i$. Indeed the transpose of $a$ classifies $T v_i$, and O identifies the decoded pullback with $v_i$. Conversely the code of $E u'_i$ is inverse by the counit. Pulling back this equivalence with its projections on all diagrams gives coherent substitution, without an equality of selected codes. The same comparison commutes with the tower inclusions since every step uses the same maps on actual families. The base and total space of $v_i$ are local. In particular the universal family factors through the universe of relatively local types by M and O. This is the simplicial exchange calculation here.

There is also a comparison for maps of two classified families. The object over $X$ of maps between $A,B$ has, on $Z\to X$, the space of maps over $Z$ of their pullbacks. By O this is the space of maps over $TZ$ between the pulled back chain families. The slice adjunction in M thus identifies this map object with the relative embedding of its chain counterpart. The proof uses all maps between families. It applies also to the subobject of equivalences by reflection of equivalences in O. It does not identify the full ordinary universes. For instance $W\to L^2$ is a small family whose relative unit fails to be invertible.
