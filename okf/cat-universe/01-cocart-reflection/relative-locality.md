---
type: research-note
title: "Relative inner maps and finite poset tests"
---

[Cat_infty universe](../index.md) · [Cocartesian reflection and lattice criterion (L1–L4, R1–R7, N1–N4)](index.md) · Next → [cocartesian-reflection](cocartesian-reflection.md)

# Relative inner maps and finite poset tests

**Tags for L1–L4, including every intermediate assertion. External choice** uses classical spaces and small presentations, with no choice of fillers. **Vertex detection** is never assumed. **Strict pullbacks** are absent, all limits and mapping spaces are derived. **Universe hierarchy / resizing** uses bottom-small sites and shapes, nested strongly inaccessible bounds, relatively $i$-small families, codes at $i+1$, contexts at $j\ge i+1$ and room above for categories, without resizing.

Take the full small site $\mathcal A$ of the specification, containing the Boolean cubes, all morphisms monotone. Write $\mathcal C,\mathcal P$ for space presheaves on it and on $\Delta$. Write $D(B)$ for the discrete presheaf of maps into a finite poset $B$, $NB$ for the corresponding nerve, $D_n=D([n])$, $J_n=N[n]$, $L=D_1$, $J=J_1$. These poset embeddings are fully faithful even for posets off site. Values on points determine any map, intervals test monotonicity, and all values are sets. They preserve products.

## L1. The indexed adjunction

We recall the argument of Tiny §3 to fix the maps used below. The initial-block inclusion of $[n]$ in the $n$-cube splits by counting ones. Thus evaluation against $D_n$ preserves colimits by retraction and limits by representability as a mapping functor. Put

$$
(TX)_n=\mathrm{Map}(D_n,X),\qquad (EA)(B)=\mathrm{Map}(NB,A).
$$

On representables $TyB=NB$, so density gives $T\dashv E$. Testing the adjunction on $D_n$ gives $TE\simeq\mathrm{id}$ since $TD_n=J_n$. Write $\eta$ for the unit and $H=ET$. The shape identities used here are $E NB=D(B)$ by full faithfulness of nerves and $T D(B)=NB$. Taking fibers of adjunction at the named structure maps gives

$$
\mathrm{Map}_X(Y,R_X Q)\simeq\mathrm{Map}_{TX}(TY,Q),\qquad R_X Q=X\times_{HX}EQ.
$$

Indeed a map on the left gives a map to $EQ$ together with its comparison over $HX$ to $\eta_X p$. Its transpose includes the corresponding comparison to $Tp$. The unit $u_p$ is induced by $(p,\eta_Y)$, and the counit is invertible by pullback preservation. Thus the essential image consists exactly of **relatively local** maps, those with $u_p$ invertible. For local $X$ this means that $Y$ is local. For general $X$ absolute locality of $Y$ is unnecessary, as the identity over $X$ shows.

For $g:Z\to X$, pasting gives $g^*R_X Q\simeq R_Z(Tg)^*Q$. This acts on arbitrary strings including their higher comparisons. On each simplex of substitutions take the pointwise pullback of the diagram of units and the diagram obtained by applying $E$ to the pulled families. Projections to the factors exhibit the pasting comparison uniquely as a map of limit cones. This construction restricts along all simplex operators, as do the slice unit and counit, which are induced by the same projections and adjunction. This proves indexed coherence.

Relative size means that each stage fiber is $i$-small up to equivalence. This is equivalent to small total over each small test by summation over its stage values, with converse on representables. The fiber of a comparison obtained by mapping out of a bottom-small test is a section space over that test. It is a limit over its small category of elements of the given stage fibers. This proves preservation by $T$ and $E$ and hence $R_X$ without bounding $X$ at $i$. It also bounds sections and finite shape comparisons below. The associated categories of families over a large base need the working and collection levels.

## L2. A criterion on sections

Let $W\subset L^2$ be the union of the two comparisons of the coordinates. A map $p$ is relatively local exactly when it is right orthogonal to every pullback of $W\to L^2$. Orthogonality here means that the restriction from lifts of each given base diagram to lifts on the indicated subobject is an equivalence. For necessity apply L1 since $TW=J^2$, by comparability on chains and preservation of unions. For sufficiency test $u_p$ on $D(B)$ over any base diagram. The assertion is automatic for chains by the counit, and for the empty poset by initiality. For incomparable $x,y$ use the two characteristic functions of their principal upper sets. The two comparisons and their intersection are $D$ of full subposets of smaller size. For example one comparison excludes $x$ and the other excludes $y$. Their union is the indicated pullback and their pushout over the intersection, since these are discrete subobjects. Both sides extend across the union by hypothesis and necessity respectively. Induction by pullback of mapping spaces proves the comparison for every finite poset and in particular every representable.

Consequently the internal requirement that a fiber be simplicial, in the sense that its constant map to the power by the proposition of comparability is invertible for every pair of bits, is exactly L2. Evaluate the internal map on a context $Z$, an element $Z\to X$ and two bits on $Z$. The resulting map on sections is restriction to $Z\times_{L^2}W$. This explains why a statement only about ordinary vertex fibers would lose a hypothesis.

## L3. A consequence of innerness on lattice sites

Call $p$ inner if it is right orthogonal to the inclusion of the two consecutive edges in $D_2$, multiplied by every context. This implies the analogous condition for every spine. To pass from $n$ to $n+1$ first attach $D_n$ then use the inclusion of $D_n$ union the last edge into $D_{n+1}$. This inclusion is an arrow retract of $D_{n-1}$ times the two-edge inclusion. Send $i$ to $(\mathrm{min}(i,n-1),t)$ with $t=0,1,2$ according as $i<n,i=n,i=n+1$. Return $(j,t)$ to $j,n,n+1$ respectively. These maps preserve the indicated unions and split the identity. Products, pushouts of left maps and retractions give the assertion. The same proof works for $J_n$.

**Theorem.** If every site object is a finite lattice then every inner map is relatively local. In fact on any of the sites the unit of any inner map is an equivalence at every finite lattice test over every base diagram.

First, $R_X Q$ is inner whenever $Q$ is inner, by L1 applied to all shape tests. Independently of innerness of $Tp$, the target $R_X TY$ extends across every map inverted by $T$. We show directly that $p$ extends across enough such maps to compute its unit on cubes.

Fix $n$ and a monotone bit $b:[n]\to[1]$. In $[n]\times[1]$ with coordinates $(a,z)$ take the band $P$ defined by $l(a)\le z\le h(a)$ for two monotone bits $l\le b\le h$. Let $P_-,P_+$ be the two narrower bands obtained by imposing $z\le b(a)$ or $z\ge b(a)$. Write $U=D(P_-)\cup D(P_+)$. Then

$$
U\longrightarrow D(P)
$$

is left orthogonal to any inner map, also after multiplying by any context. To see this, use $A=D(P)$ and the spine $S\subset D_2$. The inclusion

$$
(A\times S)\cup(U\times D_2)\longrightarrow A\times D_2
$$

has that property. For a fixed base on the right, restriction on lifts to $A\times S$ is invertible, and adjoining $U\times D_2$ changes that space by pullback of another equivalence. The displayed inclusion retracts onto the desired one. The section is the graph of $2z$ and the retraction keeps $a$ and returns the following second coordinate at $t=0,1,2$ respectively,

$$
\mathrm{min}(z,b(a)),\qquad b(a),\qquad \mathrm{max}(z,b(a)).
$$

These formulas are jointly monotone, stay in the band and give identity on the graph. Each adjacent pair belongs to its corresponding narrower band. Over either narrower band all three entries stay in it. This proves the arrow retraction, including its action on subobjects. Also $TU=NP$ since $z$ and $b(a)$ on a chain are comparable as cuts.

Now compare sections of $Y$ and $R_X TY$ over $D(B_q)\times D_n$ for every $q,n$ and every prescribed base. For $q=0$ this follows from L1. Reduce the next cube factor by starting with the full band $[n]\times[1]$ and successively splitting between its bounding cuts. The cuts are totally ordered. At each nontrivial split use the preceding extension on both sides with the remaining cube as multiplier. Sections on the union are a pullback of sections on the pieces over their intersection, the graph of the cut. For adjacent bounds the band is a chain, since at most one position admits both values. Equal bounds and all intersections are chains as well. Induction first on cube factors and within one factor on the distance between cuts proves the comparison. Finally any finite lattice embeds into a cube by principal lower sets, split by taking the join of the indicated elements, including the empty join. Pull a prescribed base along the retraction and restrict back. This proves the theorem by retraction and Yoneda.

## L4. A converse for the site

For the weaker notion of internal cocartesian family in 02, even requiring ordinary vertex fibers to be local complete Segal spaces after embedding, the assertion that every such family is relatively local holds precisely on the lattice sites. Sufficiency is L3. The two constructions in 03 prove necessity over local categorical bases. Neither direction requires any right adjoint to interval power.
