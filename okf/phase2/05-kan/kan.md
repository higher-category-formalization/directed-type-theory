---
type: research-note
title: "Relative right extensions from individual limits"
---

[Phase II](../index.md) · [Relative Kan extensions and base change (A5)](index.md) · Next → [kan-squares](kan-squares.md)

# Relative right extensions from individual limits

## 1. The base and the assertion

Phase I concrete assumptions throughout the construction, square theorem and directed-base calculations are **external choice absent, vertex detection absent, strict pullbacks absent**. All pullbacks, fibers, and spaces of solutions are derived. The final comparison with the split presentation is tagged separately. The proof is on paper. It uses ordinary background universe mathematics, without choice of witnesses from a family of inhabited types.

Take a Grothendieck $\infty$-topos $\mathcal E$ as in S6 §1, and fix $S\in\mathcal E$. Work in $\mathcal E_{/S}$ and its further slices. Categories are complete Segal objects, diagrams internal functors, cells internal natural transformations. A parameter change $T\to S$ restricts everything, including the target and the cone problem. Arrows of a category over this base are vertical, with their comparison over the base retained. Section problems use the category of sections of the pulled display. Fix small, large and bookkeeping universes $U\in V\in W$ at inaccessible heights, a small site and the associated enlargements. Take $S,A,B$ small, $u:A\to B$, and $C$ large and locally small, allowing small $C$. Write $\Omega$ for the large category of small groupoids in context. Contexts for tests are small, with all their further changes. For presheaves on large $C$ one may use the full presheaf construction one level up and restrict values to $\Omega$. Equivalently work throughout that calculation with $V$-groupoids and $V$-small $C$, enlarging bookkeeping again as needed. The weights and the displayed cone groupoids remain $U$-small by the formulas below. There is no downward resizing.

Put $D=[A,C]$, $L=[B,C]$ and $r=u^*:L\to D$. Write $J_b=b\downarrow u$ with projection $p_b$ to $A$. This is the pullback of the outgoing slice of $B$ in the slice of the topos at the context of $b$. For a diagram $G:A\to C$ require for every generalized $b$ that $Gp_b$ have a limit there. This means that locally there is a cone from $z$ for which composition

$$
\mathrm{Map}_C(c,z)\longrightarrow\mathrm{Map}_{[J_b,C]}(\Delta c,Gp_b)
$$

is an equivalence for variable $c$, including all further contexts. Local means after an effective epimorphic cover. No coherent family is supplied. A single ordinary external limit of the diagram of global objects does not give this hypothesis.

**Theorem.** This condition defines a full internal subcategory $i:M\to D$. There is a functor $R:M\to L$ and a counit $\epsilon:rR\to i$ such that the cone at $(G,b)$ with leg at $\alpha:b\to ua$ given by $\epsilon_{G,a}\circ RG(\alpha)$ is limiting. For every $H:B\to C$ the map

$$
\mathrm{Map}_L(H,RG)\longrightarrow\mathrm{Map}_D(rH,G),\qquad h\longmapsto\epsilon_G\circ rh
$$

is an equivalence, jointly in $H,G$. It remains universal on diagrams of any allowed common shape and after parameter change. A proposed cell has this pointwise property exactly when its comparison in §3 is invertible. On that domain, the space of solutions with counit is contractible. If all diagrams qualify, $r\dashv R$. A bare universal cell is pointwise if the diagram qualifies, by uniqueness. The theorem does not infer eligibility from the bare property.

## 2. A calculation with groupoids

We use Martini's internal Yoneda and straightening theorems and the dual of Martini–Wolf 6.3.5 **only on the complete groupoid target** here. Indeed the class of all small shapes contains all the required comma indices and $\Omega$ admits small limits by their 4.4.4. Thus $u^*:[B,\Omega]\to[A,\Omega]$ has a right adjoint $Q$. The entire adjunction restricts to each slice by restriction of the unit, counit and hom equivalence, since the internal diagram and mapping objects commute with this restriction. Write $W_b(a)=\mathrm{Map}_B(b,ua)$ and $Y_b=\mathrm{Map}_B(b,-)$. For $N:A\to\Omega$ calculate

$$
QN(b)\simeq\mathrm{Map}(Y_b,QN)\simeq\mathrm{Map}(W_b,N)\simeq\lim_{J_b}Np_b .
$$

The first map takes a value to its action on arrows from $b$. The second restricts and applies the counit. For the last, a map of left fibrations out of $J_b$ is a section of the pullback of the target to $J_b$. Sections compute the limit, as in S6 §1. Thus evaluation at $\alpha$ applies the arrow action and then the counit. In particular evaluation at $1_{ua}$ gives the counit itself. This derives the formula for the designated map independently of any pointwise formula for the adjoint.

Postcomposition with $Q$ on any functor category is right adjoint to postcomposition with $u^*$ there. Whisker the unit and counit and their triangles, or use the inverse maps given by the two transpositions. This works also after currying the variables. It is important here that the adjunction used at this step is total. We have not required $C$ to admit any class of limits.

## 3. Descent to the actual target

Let $y:C\to P(C)$ denote Yoneda. Apply §2 with parameter $c$ contravariant to $N_c(a)=\mathrm{Map}_C(c,Ga)$. Currying yields $K_G:B\to P(C)$ with

$$
K_G(b)(c)=\mathrm{Map}_{[A,\Omega]}(W_b,N_c)\simeq\mathrm{Map}_{[J_b,C]}(\Delta c,Gp_b).
$$

For the last identification, the left fibration of arrows from $c$ pulled to $J_b$ has sections precisely those transformations, by the defining arrow pullback. All equivalences are natural. For $H:B\to C$ there is a natural equivalence

$$
\mathrm{Map}_{[B,P(C)]}(yH,K_G)\simeq\mathrm{Map}_{[A,P(C)]}(yHu,yG)\simeq\mathrm{Map}_D(Hu,G).
$$

The second uses full faithfulness on powers. The inverse sends $e:Hu\to G$ to $\Phi_e$. At $b,c$ it acts by the cone of $e$ composed with the test arrow $c\to Hb$. Indeed for the transpose on the left, evaluate on $\alpha$ using §2. Naturality moves the component at $b$ along $\alpha$ and the transpose equation identifies the resulting composite at $ua$ with $y(e_a)$. This is an identity of maps with the entire arrow variable present, so also of sections, including on all simplices. Consequently $\Phi_e$ is an equivalence precisely when the proposed cones are limiting, by generalized evaluation. A representation $yz\simeq K_G(b)$ itself gives a cone by evaluation on $1_z$ and its action on all $c$ is composition with that cone.

Here are details of the full restriction used for descent. In a complete Segal object a fully faithful functor is monic on objects in the topos sense. Paths of objects are equivalences by completeness and full faithfulness identifies those equivalences, including inverse data. Thus the diagonal on objects is invertible. In each degree the source is recovered by restricting all vertices to this subobject, by the arrow pullback and Segal. This also holds on forming diagram objects. Factorization through such a restriction is therefore a property with contractible witnesses when true. Descent for the object mono gives factorization from local factorization. For diagrams one tests the generic object of the domain with its context, then uses the degreewise description.

Apply this to $[B,y]$ and pull it back along $G\mapsto K_G$. The object condition just proved is precisely §1. More explicitly it is the dependent product along the projection from $D_0\times B_0$ of the pullback of the object mono along evaluation. If a larger universe was used, testing at small contexts still detects this subobject by the small site generators, which generate the enlarged sheaf category under enlarged colimits. Subobjects of a $V$-small object stay $V$-small, as is seen by the small subobject classifier on the site. Thus $M$ is full and at most large. If $C$ is small so are $D,L,M$. Mapping objects used in the cone computation are small by smallness of $J_b,A$ and local smallness, including for $C=\Omega$. Commas use finite limits per degree and a countable simplicial index. Enlarged groupoid calculations agree on these small values by the section formula or Martini–Wolf 4.4.7.

The pullback provides $R$ and an equivalence $yR\simeq K_i$ with contractible choice including that comparison. Transpose it in the diagram category with parameter $M$ to get $\epsilon$ with its identifying path. For any $h$ of §1 its image under the asserted map corresponds to $\Phi_\epsilon\circ yh$ by naturality. This proves universality, and the same computation after taking powers proves it for varying diagrams. Contractibility follows by the same pullback and transposition, or by taking the homotopy preimage of one counit under the other comparison. Comparing both ways gives inverse maps by the same equivalence on composites. Only the data with their specified comparisons have this uniqueness.

## 4. Substitution and specifications

Restriction to a slice preserves internal powers, mapping objects, arrow pullbacks, full restrictions and the universal comparison. For powers in the topos slice this follows by testing the exponential against objects over the new base and using the pullback adjunction. For internal categories use the same calculation on simplicial tests and the full inclusion of complete Segal objects. For the object condition use base change for the dependent product, obtained by testing against a variable object and composing the two pullback adjunctions. Equivalently use the unchanged quantifier over all further contexts in §1. Thus restriction gives the entire new eligible domain and solution up to canonical equivalence. In particular this statement includes new local diagrams.

Coherence here and below can be computed without repeatedly choosing inverses to component maps. For a variable problem, keep the full groupoid of pairs of solution and identifying comparison over each input. Pullback and composition act on the equations defining the comparisons. The resulting diagram of groupoids of lifts is objectwise equivalent to the terminal diagram by §3, so its limit is contractible. For transformations use the natural equivalence of mapping objects before taking fibers. This gives lifts of coherent diagrams of specified images, including their paths, since limits preserve equivalences. This reasoning compares choices compatible with the given images. It asserts no contractibility for unrestricted endomorphisms or independently prescribed higher boundaries. In particular there is no conversion rule equating fresh choices.

The remaining papers give a test for varying $u$, the moving cone assertion, two interpretations over directed bases, and the comparison with Phase I.
