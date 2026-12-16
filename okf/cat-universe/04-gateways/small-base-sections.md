---
type: research-note
title: "Small bases and the presentability hypotheses"
---

[Cat_infty universe](../index.md) · [HTT Ch. 5–6 presentability and HA Ch. 2 Fin_* envelope gateways (G1–H6, O1–V4, S1–S4)](index.md) · Next → [gateway-evidence](gateway-evidence.md)

# Small bases and the presentability hypotheses

This supplements H5. It gives sufficient conditions for the accessibility and topos applications, including when the base is a raw simplicial space. It uses no new rule of the specification.

**Assumption tags on S1 through S4 and their corollaries. External choice** uses classical spaces, small representatives and the model comparisons of V1 through V3. No simultaneous choice of lifts or limits is required. **Vertex detection** uses R2 through R5, H2, V2 and the section calculations below. **Strict pullbacks** are absent. Point-set fibers enter only via V2 and V3. **Universe hierarchy / resizing** fixes small to mean level $i$ throughout the accessibility and topos tests. The base in S1 and S2 is $i$-small. Fibers may be at $i+1$ and then require $\mathrm{Cat}'_{i+1}$ at $i+2$. Allow a working height at least $i+2$ and further room for collections. Use nested strongly inaccessible bounds and bottom-small shapes for finite tests. The level of a fiber is an upper bound on a presentation. Accessibility, small colimits and local smallness use the indicated smaller standard. No resizing.

## S1. Accessible sections on raw bases

Let $p:A\to X$ be a cocartesian family on simplicial spaces with $X$ small. Suppose that every vertex fiber is accessible and that every transport is accessible. For any component mark $M$ containing the identities, the category of marked sections $\Gamma_X^M(A)$ is accessible. For accessible $C$ a functor from $C$ into this category is accessible exactly when all its evaluations at vertices are. This includes unrestricted sections by using only components of identities.

Here accessibility of a category means a presentation by the $\kappa$-Ind completion of a small category for some small infinite regular $\kappa$. An accessible functor out of an accessible category preserves small $\lambda$-filtered colimits for some small regular $\lambda$. These statements allow different ranks at different vertices and edges. They make no assertion at a preassigned rank.

First restrict along every $\sigma:J_m\to X$, with the inverse image mark. Its complete total over the ordinal is presented by a categorical fibration by V3. The fibers and functors correspond by V2 and V3, hence satisfy the accessibility assumptions at the same small standard. The projection is cocartesian by V2, in particular locally cocartesian. Apply HTT Proposition 5.4.7.11 with Remark 5.4.7.13 to accessible categories and accessible functors. The base is finite, and take for its edge set all edges in the inverse image mark, including nonconsecutive edges. The criterion there uses cocartesianness in the pullback to an edge. This agrees with our test by V3. Thus each category of marked sections on a simplex is accessible, with accessibility of functors into it detected at the vertices. In particular evaluation is accessible by testing the identity functor. Every restriction along a simplex operator is accessible because all its evaluations are evaluations from the original simplex, up to the fiber identifications.

Resolve $X$ by its category of simplices, including paths in the label spaces. We get an equivalence

$$
\Gamma_X^M(A)\simeq\lim_{\sigma:J_m\to X}^{\mathrm{op}}\Gamma_{J_m}^{\sigma^*M}(\sigma^* A).
$$

Here the diagram is on the opposite of the category of elements. In degree $r$ plain sections are maps from $X\times J_r$ to $A$ over $X$. The colimit resolution times $J_r$ computes their space as the limit of the corresponding spaces on the simplices. On both sides impose the mark at each of the $r+1$ vertices. Every marked edge occurs on its own simplex and pulls back with exactly the same universal test by Z1. This proves the equivalence in all degrees. Limits of complete Segal spaces are computed degreewise by the limit tests of R1 and R2.

The index has a small presentation since its objects and strings are built from the countable ordinal category and the small label spaces. The diagram lies in accessible categories with accessible maps. Indeed paths of labels act by equivalences, and the condition on functors is invariant under equivalence and closed under composition. This defines the subcategory by retaining all simplices with these edges. HTT Proposition 5.4.7.3 computes this small limit in the ambient category of large categories, using V1 to pass between presentations. Hence the limit is accessible and the projections are accessible. A functor from $C$ whose evaluations are accessible induces an accessible cone, since each leg is accessible by the simplex case and all higher comparisons are retained in the subcategory. The limit property gives an accessible functor equivalent to the original one. The converse follows by composition. Pullback along a marked map of small bases is therefore accessible, as its evaluations are evaluations, and the same proof applies to a preserving map of families with accessible fiber maps.

## S2. Colimits, ranks and generation

For a chosen small infinite regular $\kappa$, the following conclusion uses no accessibility theorem. If the fibers admit all small $\kappa$-filtered colimits and all transports preserve them, H2 and V3 give these colimits in marked sections, computed by evaluation. For a preserving map between two such families the induced functor on sections preserves these colimits if its fiber maps do, by H3.

Now take $C=\Gamma_X^M(A)$. It meets the filtered-colimit hypothesis of H5. Hence for any simplicial set $K$ with fewer than $\kappa$ nondegenerate simplices, any $K$-diagram of $\kappa$-compact sections whose colimit exists in $C$ has a $\kappa$-compact colimit there. This is HTT Corollary 5.3.4.15, with the mapping-space proof in H5. Fullness gives the same colimit in the subcategory of $\kappa$-compact sections. The argument applies separately with $C$ a fiber. It requires no preservation by transport of this particular $K$-colimit for closure, and gives no pointwise detection of $\kappa$-compactness. To construct that colimit by evaluation one can impose H1's existence and preservation conditions on this $K$-diagram.

If each fiber is presentable and all transports preserve small colimits, the marked section category is presentable. Presentability gives accessibility, and preservation gives accessibility of the transports by HTT Definition 5.4.2.5. S1 gives accessibility of the result. H2 gives every small colimit, using V3 for arbitrary simplicial indexing sets. This is HTT Definition 5.5.0.1. More generally under S1, given existence of small $\kappa$-filtered colimits and $\kappa$-small colimits and preservation of both throughout the family, the two corresponding shapes are available in sections. To use Theorem 5.5.1.1(3) at that particular $\kappa$, one still needs $\kappa$-accessibility of sections. Then the closure just proved supplies its other premise. Merely knowing accessibility for some rank does not identify that rank.

H4 computes colimits of diagrams of small categories. Its argument in the constant larger family requires raising the classifier, whereas S1 uses accessibility of the actual fibers. In particular the proof just given does not infer accessibility of a category from existence of its colimits. For a base beyond the small bound, the category of elements may exceed the limit theorem used in S1. Already the discrete base of cardinality the height of level $i$ with constant fiber the category of spaces small at $i$ illustrates a problem. Between the constant point and constant two-point sections the mapping space is the product of that many two-point sets, since the base is discrete. It has too many components to be small at $i$. Raising the standard changes the generation and colimit questions as well.

## S3. Limits needed for the topos test

For any base in the working universe suppose each vertex diagram of a given coherent diagram of sections admits a limit in its fiber. There is a pointwise limit in unrestricted sections. For a diagram of marked sections it suffices additionally that transport on the marked edges preserve the source limits. No preservation is needed on unmarked edges.

Use H1's vertical diagram family $D$ with section $a$. Replace H2's arrows by cones $\lambda:dc\to a$, using the same pullback construction with the two endpoints interchanged. Over a base edge $u:x\to y$, fix a source cone $\mu$ at $x$ with apex $b$, and a limiting target cone $\lambda$ at $y$ with apex $c$. Arrows of cones over $u$ are the fiber at $a(u)\circ\mu$ of

$$
\mathrm{Map}_{A,u}(b,c)\longrightarrow\mathrm{Map}_{D,u}(db,a_y),\qquad t\longmapsto\lambda\circ d(t).
$$

By precomposition with the transport from $b$ and its diagonal, this is the limit comparison in the target fiber with competitor $u_! b$. Thus the fiber is contractible even if $\mu$ does not exhibit a limit. Restrict fully to limiting cones. Object fibers are contractible by uniqueness of terminal cones with their laws, and the preceding calculation gives contractible arrow fibers with the ends fixed. Relative spines therefore identify the restriction with $X$. Its inverse is a limit cone of sections. Indeed maps to it from any section of cones form a contractible space on each simplex by R2, using the displayed comparison on both ends and the diagonal of each naturality square. Taking the limit gives terminality as in H2. On a marked edge, $a(u)$ identifies the transported diagram with the next one. With the additional preservation premise the comparison of the two apices is between limiting cones and therefore invertible. The apex section passes, so fullness gives the claimed limit there as well. Other limit cones are equivalent to the one constructed. This proves detection and stability by marked substitution under the same hypotheses.

## S4. A conditional topos conclusion

In S2's presentable case suppose the fibers are infinity-topoi and marked transports also preserve finite limits. Then marked sections form an infinity-topos. In particular for unrestricted sections the new transport hypothesis is automatic. This uses the following separate tests.

* S3 and H2 give finite limits and small colimits detected at vertices. In a slice over a section $s$, colimits are created by the projection. In detail a diagram over $s$ supplies a cone to $s$, hence a map from the underlying colimit to $s$ with the comparison. For a competitor $t\to s$, take the fiber of the colimit mapping equivalence into $t$ over that into $s$ at the prescribed structural map. This gives precisely the cone comparison in the slice, including its paths. Thus evaluation detects slice colimits. Pullback along a map of sections preserves them, since by S3 its evaluations are pullbacks in the fibers, which preserve slice colimits there.
* The square of two coproduct injections with initial intersection is a pullback after every evaluation, by disjointness in the fibers. S3 detects this pullback.
* A groupoid object remains one in every fiber. The pullback tests of HTT Proposition 6.1.2.6 for two subsets covering an ordinal and meeting in one vertex are preserved by evaluation. Augment by the geometric realization computed by H2. Each evaluated augmentation is a colimit augmentation of a groupoid object, hence is a Čech nerve by effectiveness in that fiber and uniqueness of colimit cones. Thus the square from degree one to the two degree-zero terms over the augmentation is a pullback by S3. HTT Proposition 6.1.2.11 now makes the original augmentation a Čech nerve. This proves effectiveness.

Apply HTT Theorem 6.1.0.6(3) with presentability already established. These are external theorems about categories of sections in the stated models. They require evidence for the fiber assertions and the functors on the indicated edges. They supply neither an internal accessibility structure in a varying topos nor such evidence for arbitrary decoded families. In ambient mode use H3 and G2 with the smallness requirement on $TX$ where S1 is invoked. The categorical equivalence of sections carries the specified cone comparisons and the three tests above.
