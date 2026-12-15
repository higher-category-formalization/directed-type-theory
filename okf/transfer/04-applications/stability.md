---
type: research-note
title: "Coherent finite constructions and stability"
---

[Transfer & promotion](../index.md) · [Source-faithful HCFP benchmark upgrades (A0–A4, Q1–Q5, H1–H4)](index.md) · Next → [applications-evidence](applications-evidence.md)

# Coherent finite constructions and stability

**Assumption tags on H1-H4 and all examples. External choice** A0 for foundations and presentations, no internal choice. **Vertex detection** absent as an assumption. **Strict pullbacks** absent except for the specified computations of A0. **Universe hierarchy / resizing** A0, no resizing. Use a bottom-small complete Segal object $C$ for the worked terms. Its powers by finite simplicial sets, arrow category, square displays and local cone problems are bottom-small. The set of finite shapes up to isomorphism is bounded there too. Use P1 at $k$ for semantic inputs and its two higher stages for the Yoneda proof and bookkeeping. Where categories of sections are larger, enlarge for those arguments. We keep the original small diagrams in the D slots.

## H1. Zero and finite diagrams

A local zero is a single object with contractible spaces of maps from and to every object after every further flat change, supplied locally on each generalized base. By P7 this gives a coherent zero $O$. Indeed the space of terminal solutions has invertible diagonal by complete Yoneda, and initiality cuts it down by a proposition. The two separate empty-shape solutions need not agree, as the two ends of $[1]$ show. The natural arrows $t_X:X\to O$ and $s_X:O\to X$ exist with contractible choice including on powers. For instance arrows from the zero form a left family with terminal fibers, hence terminal over $C$ by initial comparison in each degree. Use the opposite for arrows into zero. In D take $O:C$ and the two products of the indicated hom displays as parameters. The operation on $X,Y$ returning $m_C(t_X,s_Y)$ gives the zero arrow with its composition comparison by A0, using exactly the jointly realized parameters just constructed.

For each finite simplicial set $J$ (finitely many nondegenerate simplices), take the cone problem on each generalized diagram $F:J\to C$. Require locally a cone which represents cones from every competitor after further change. The dual requirement uses cocones. By P6-P7 these conditions give coherent limits and colimits with their cells for that shape on the full eligible domain. They are necessary by evaluation. If the whole domain qualifies, use the full power. The product over shapes of these contractible spaces is contractible. No simultaneous choice of unrelated pointwise witnesses is required.

Here is a smaller sufficient set of premises for all finite shapes. In addition to a zero assume the local universal tests on all cospans and all spans. Use the following induction separately for limits and colimits. Decompose a nonempty finite shape by removing a maximal nondegenerate simplex and retaining its proper faces, obtaining

$$
J=J'\cup_{\partial\Delta^n}\Delta^n .
$$

The attaching map to $J'$ need not be monic. This ordinary pushout is derived because the boundary inclusion is monic, degreewise the addition of a disjoint complement. Order by dimension, then by number of top simplices, with the empty case supplied. The simplex diagram has limit its initial value and colimit its final value. For example the natural map from the constant initial index to identity supplies the cone and the homotopy recovering any cone from its initial leg by naturality, with the other law by the identity there. A cone on $J$ is a pair of cones and their identification on the boundary, since powers take that pushout to a pullback and fixing endpoints is another limit. Use the restriction arrows from the two limiting objects to the boundary limit by transposing their legs with their paths. Their pullback represents the required cone functor by the mapping property of this pullback, with the specified boundary path. Dually use the pushout from the boundary colimit. The induction works after every flat substitution. P7 therefore assembles the answers even if different attachment orders were used locally. This proves the finite assertion including noninjective attachments, in agreement with HTT 4.4.2.4. It does not assert completeness for all finite-object categories with infinite nerve.

**Extracted comparison on diagrams.** For a fixed shape take $V$ the D atom interpreted by $[J,C]$, $L:C\to V$ by the diagonal, $F:V$, $r:C$ and $e:H_V(Lr,F)$. With $m_V$ return $(Z,h)\mapsto m_V(Lh,e)$ for $h:H_C(Z,r)$. For the dual use $e:H_V(F,Lr)$ and $h:H_C(r,Z)$ and return $m_V(e,Lh)$. These are negative parameters, positive products and empty O, hence strict X by A0. The promoted value and cell over the diagram parameter give the dependent $r,e$ and their endpoint comparisons. The spine realization in the power makes the formulas composition with the actual limiting legs or colimiting legs, so they are equivalences on the corresponding mapping groupoids. In particular the empty power yields precisely the two tests used above. This uses a finite deduction separately at each fixed shape, with simultaneous semantic coherence at the indicated bound.

## H2. The square and its specified paths

Write a triangle as a square with top $f:X\to Y$, right $g:Y\to Z$, left $t:X\to O$ and bottom $s:O\to Z$, where $O$ is zero. Its extra datum is a path $\nu:gf\simeq st$ in the mapping groupoid, called the nullhomotopy with these zero legs. To prove this description decompose the square into the two triangles on its common diagonal. The Segal equivalence makes each triangle with given diagonal a comparison of a composite to that diagonal. The diagonal and first comparison contract together, leaving the path of the two composites. This works in every power. In particular it compares diagrams of squares with varying sides, without strictifying a prescribed nullhomotopy.

For the **finite square operation** take $C,O,X,Y,Z,f,g,t,s$ with the types just given, using $H_C$ for arrows, followed by an ordinary section coordinate $q$ in $C$ on the two independent interval coordinates $i,j$. On $j=0,i=1,i=0,j=1$ prescribe respectively $f@i,g@j,t@j,s@i$. The four adjacent intersections compute to $X,Y,O,Z$ at the corresponding corners, and opposite intersections are false. There is no introduction of a generic square from its boundary. The coordinate has both signs. Return the pair of restrictions

$$
j\mapsto q@(0,j),\qquad i\mapsto q@(i,0)
$$

with values in $H_C(X,O)$ and $H_C(X,Y)$, and the square itself with these two sides substituted back into its type. To justify the last typing, use **evaluated** sides throughout the new patches. Their bodies reduce by beta and forced evaluation to $t@j$ and $f@i$, so congruence of the labelled section displays suffices. No eta is used. Return the three entries as a dependent sum. A dual operation reads the right and bottom by $j\mapsto q@(1,j)$ and $i\mapsto q@(i,1)$ with the same computations. These are strict X instances of A0 with O empty. At the semantic assignment the comparison of the third projection is in the restriction fiber on all four faces. The comparison just proved sends it to the original $\nu$ with its endpoint paths.

For $g$ given, assume local universal pullbacks of $Y\to Z\leftarrow O$, including further changes, or use H1. P7 gives a functor of fiber squares on those arrows, varying over the entire eligible arrow category. For $f$ given use pushouts of $Y\leftarrow X\to O$ to obtain cofiber squares. These conclusions also hold with just the indicated special shapes. In each case the zero arrows, remaining legs and square are assigned successively by this same cell. Equivalently assign the total cone first and use its projections and the identification of its boundary with the earlier entries in A0. This realizes $q$ as well as the data of H1. For an independently prescribed square apply the following tests to that very square.

At an apex $U$ the map for the fiber sequence is

$$
\mathrm{Map}_C(U,X)\to\mathrm{Map}_C(U,Y)\times_{\mathrm{Map}_C(U,Z)}\mathrm{Map}_C(U,O),\qquad a\mapsto(fa,ta,\nu a).
$$

For the cofiber sequence it is

$$
\mathrm{Map}_C(Z,U)\to\mathrm{Map}_C(Y,U)\times_{\mathrm{Map}_C(X,U)}\mathrm{Map}_C(O,U),\qquad b\mapsto(bg,bs,b\nu).
$$

Associativity paths here are those in the power on the composable triple. To identify the first map with H1, take $J$ the cospan. Evaluate the cone transformation at the two outer objects and contract the middle leg with its first comparison, leaving its comparison to the second composite. This is exactly the square decomposition above and has inverse by restoring the composite leg with its triangle. Composing with the constant transformation at $a$ restricts to composition on the two legs and whiskering on the middle comparison. The Segal restriction on the common spine identifies the whiskering with $\nu a$ coherently. Thus cutting the H1 operation against the cone given by H2 yields that map, including the path. The span calculation reverses the arrows and gives the second. They are equivalences precisely for the respective universal squares, in the convention of Higher Algebra 1.1.1.4-6. If additional marks are requested, P11 tests the evaluated square and boundary on the whole parameter. A mere assertion about its corners cannot supply this compatibility.

## H3. A test for coincidence using the chosen completions

Suppose a local zero and both special completions exist on all arrows. Denote by $L$ the functor sending $f$ to the right edge of its cofiber square, and by $R$ the functor sending $g$ to the top edge of its fiber square. These are endofunctors of the arrow category. They satisfy $L\dashv R$. For $f:X\to Y,g:U\to V$ both sides of the hom adjunction are equivalent to the space of

$$
(a:Y\to U,\qquad \lambda:gaf\simeq 0_{X,V}).
$$

Indeed a square from $Lf$ to $g$ consists of $a$ and a map out of the pushout to $V$ identified on $Y$ with $ga$. Apply the second map of H2 and contract its $Y$ entry with this comparison. The entry on $O$ with its identification with the chosen zero leg contracts by initiality. The remaining path is $\lambda$. On the other side a square from $f$ to $Rg$ has $a$ and a map from $X$ to the pullback identified over $af$. Use the first map of H2 and terminality to get the same data. Both constructions are natural by the square and power computations, with the same natural zero through $O$. This proves the adjunction by the mapping bifunctor criterion.

In particular the unit on $f$ compares $X$ to the fiber of $Lf$ using the **cofiber square's** nullhomotopy and $1_Y$. The counit on $g$ compares the cofiber of $Rg$ to $V$ using the fiber square and $1_U$. This follows by transposing identities in the preceding calculation. A cofiber square is also a fiber square exactly when its unit is invertible, since the first map of H2 then factors through the chosen pullback by that comparison. Necessity follows by Yoneda, sufficiency by composition. The dual gives the counit test. Every universal square of one variance is equivalent with its boundary to the chosen one at its input by P7. Consequently coincidence on all triangles is equivalent to invertibility of both natural comparisons, or to equivalence of this adjunction. This checks only the constructed squares on input arrows, with precisely the comparisons computed above. The corresponding partial assertion restricts to arrows where the second completion exists and the comparison passes, or directly uses the opposite test of H2 when no second family is given.

Finite pointed sets have zero and all finite limits and colimits in their ordinary nerve. Indeed mapping spaces are discrete, so a cone over a finite simplicial diagram imposes just the finitely many vertex and edge equations. For the map from the point into the two-element pointed set the pullback along zero is the point. Its fiber square has three singleton corners and the fourth is that two-element set. The pushout of the singleton span is a singleton, so the counit test fails. This proves that even both full finite constructions do not yield stability.

## H4. From triangle stability to all finite shapes internally

Assume just the local joint zero, both special universal completions at each arrow on generalized probes and the coincidence test of H3. We prove existence of both full coherent finite families and coincidence on **all** squares. The converse follows by specialization. This includes the case where only existence of the universal data was supplied, with no functorial choices.

For any flat context $U$ let $C(U)$ be the external complete Segal space of sections, degreewise maps from $U$. Its categorical mapping spaces are the spaces of sections of the internal homs with those ends. For a finite simplicial shape the same description applies to its power by testing each simplex and its products with that shape. Hence every internal universal cone in context $U$ gives an external one in $C(U)$ by taking sections of the equivalences. In particular the zero and the special completions of H2 exist there at every input. Any external zero or fiber square is equivalent with its input to the chosen one by external universality with the identifying legs. This follows by transposing the other cone and cancelling both composites on the representing maps. A change of zero is included by its unique equivalence with the chosen zero. The dual holds too. Thus the external categories satisfy Higher Algebra 1.1.1.9. Moreover restriction $C(U)\to C(U')$ along **every** flat change preserves zero and fiber sequences, since it preserves the chosen ones by P7 and all others by these comparisons.

Now use Higher Algebra 1.1.3.4 and 1.1.4.1 on these external infinity-categories in an enlargement. The first gives finite limits, finite colimits and square coincidence there. The second shows that the restriction functors preserve the finite constructions, by the zero and fiber test just proved. This second step is essential. A cone merely universal on global competitors need not satisfy the internal test.

For any diagram in context $U$ take the existence assertion of an external finite limiting cone there. Each such cone already satisfies the internal test. Indeed its restrictions to every $U'$ are limiting, so mapping from every generalized apex into the proposed representing map gives the corresponding equivalence of section spaces there. Testing again on all further contexts proves equivalence of the internal groupoids by Yoneda in the slice. This argument turns existence into existence of a qualifying witness, without selecting a cone for every diagram at once. P7 and H1 give the coherent family. The colimit proof is dual. An internal pullback square is a pullback in every $C(U')$, hence a pushout in each by the external proposition. The same section test returns the internal pushout condition, and conversely. This establishes the asserted internal characterization. It supplies the two H2 comparisons on every triangle in a stable input, while stability itself still requires the additional mathematical condition of H3 or an independent proof of it.
