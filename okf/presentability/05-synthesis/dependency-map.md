---
type: research-note
title: "Dependency and assumption ledger"
---

[Presentability & HTT](../index.md) · [Unified synthesis, compact comparison and dependency guide](index.md) · Next → [evidence](evidence.md)

# Dependency and assumption ledger

The reviewed smallness proof at 57d147dac9ad4d05 and presentability proof at 8dbf32d4cd109c2a remain inputs. The P7 proof correction changes no specification. The topoi interface now records T0 through T9. Only its former placeholder changed in the shared specification.

## Fixed inputs

* Phase III C1, 8c97f8ab716bc372, supplies the level policy and the boundary of finite certified realization.
* Transfer, 416eeb2270439cfe, supplies the interpretation of closed categorical shapes and the conditions for use of a certified polarized deduction.
* Category universe, d0a4379b7c9c3d7f, supplies the direct classifier, relative locality, marked tests, H1 through H6, V1 through V3 and S1 through S4. The present proofs use S1 through S3. S4 is reserved for the topos task.

These are read-only dependencies. The paper arguments in 01-filtered-ind and 02-marked-ranks use the primary editions in the evidence register.

## Proof dependencies

| Result | Inputs | Output and status of argument |
| --- | --- | --- |
| K0 and K1 | Fixed inputs, cardinal arithmetic, HTT comma and cone comparisons, Kerodon cell convention | Mathematical contracts and level accounts. Reconstructed with the degeneracy and cone tests made explicit. |
| K2 | K1 and external commutation in spaces | Compactness under retracts and existing small-shape colimits. Diagrammatic argument. |
| K3 | K0 through K2, right fibrations, Yoneda and pointwise colimits | Density and filtered closure. An alternative proof by factorization from test presheaves. |
| K4 | K3 and the full-inclusion Kan extension theorem | Universal property on functor categories and right adjoint test. Mapping-presheaf proof. |
| K5 | K2 through K4, K0 size criterion | Compact retract count and both directions of accessibility recognition. |
| K5 continuation | K2, K3, K4 mapping formula and K5 recognition | Right adjoint from the filtered elements test into a locally small target. Compact generator images detect continuity of that adjoint. No general adjoint theorem used. |
| K6 | K5, K3, HTT rank raising and bounded directed-poset reduction | Presheaf accessibility, simultaneous strong preservation at an explicit later rank. |
| M1 | H1 through H3, V1 through V3, S1 resolution for local size | Pointwise construction from fiber existence and preservation by every transport. Uniform converse on edge restrictions. |
| M2 | M1 including pointwise computation, V2, relative spines, K2 | Values and transported values suffice under the cell bound. M6's marked cospan shows where the comparison can fail. |
| M3 | M1, K2, K5, Kerodon oriented products, products, pullbacks and small limits | Fixed rank theorem for partially marked sections. The marked simplex pullback and compact size argument are supplied here. |
| M4 | M1, K2, K3, K5, K6 shape count, evaluation adjoints as hypotheses | Another generation argument. Only the final example uses S1 through S3 and the external adjoint theorem. |
| M5 | K6, M1, M3, K4 and K5 continuation | At a common rank use M1 for continuity of restriction and M3 for preservation of compacts. With cocomplete fibers and cocontinuous transports, H2 and K2 give the filtered elements test for the right adjoint. Independent of M4. |
| M6 | K1, K5, M1 and elementary poset and set calculations | Obstructions to dropping rank, base or transport bounds. Explicit examples worked out here. |

## Tags inherited by every row

**External choice** covers classical cardinal arithmetic, presentations, replacements and simultaneous bounds. Internal cone selection is excluded. **Vertex detection** is confined to the presheaf operations, archived relative comparisons and proved section tests. In particular M2 alone gives one implication. **Strict pullbacks** are absent. **Universe hierarchy / resizing** uses K0's relative small standard $i$, larger actual presentation bounds and no resizing. **Cardinal / accessibility rank** uses small infinite regular $\kappa$, M3's explicit shorter chain and index conditions, and K6's two rank changes for M5. The semantic tower is parametric. Lean lift contracts and the finite split height inequality are necessary conditions for later use.

## Consumers of the new smallness rules

1. The active smallness goal uses the complete K and M papers.
2. Presentability uses K3 through K6 for presheaf presentations, rank control and adjunctions, plus M1 through M5 for sections. Avoid a circular appeal to the application of M4 that already invokes the external adjoint theorem.
3. Topoi and classifiers use K0 through K2, K5 and K6 for sizes and ranks, and M1 and M5 before applying S3 and S4. Relative compactness of arrows and classifiability remain separate.
4. The C1 bridge consumes K0 and K1, the actual mapping comparisons of K2 through K5 and the substitution comparison of M5. No new split rule is supplied.
5. Synthesis consumes all results and the three specifications once settled.

The smallness goal passed at its recorded specification. The other four goals are downstream. No earlier mathematical rule changes here. M3 uses the edge mapping formula in M2, with M1 already guaranteed by M3's hypotheses. M4 and M5 use M1 directly. The change leaves K5 recognition and the archived results intact.

## Reviewed presentability construction

Every row inherits the five tags in 03-presentations and 04-adjoints. Explicit primary locators and the internal comparison are in the P register in evidence. Numbers in this table are local to presentability.

| Result | Inputs | Output |
| --- | --- | --- |
| P0 | K0, K2, K5, K6 first rank change | Common compactness and accessibility rank for small lists of objects. |
| P1 | P0, K5, adjunction and fullness | Accessible reflection tests, creation of filtered colimits, compact units as tests. No reflection existence assumed beyond the given adjunction. |
| P2 | P0 and P1, K2, mapping-space diagonal criterion, external small ordinal recursion | Existence at a small list, strong saturation and cocontinuous universal property. |
| P3 | K2 through K6, P1 and P2 | Six recognition tests and compact colimit relations at one rank. |
| P4 | P3, K3 through K5, full-inclusion extension | The actual restricted nerve and reflector, completeness and presentation of cocontinuous functors. The explicit construction for a cocomplete accessible input uses no small-object algorithm. |
| P5 | Contravariant case P4. Covariant case K3 through K5 and its one solution limit | Extension from compact elements by a retract and representation by the limit. No dependence of the covariant argument on recognition or adjoint existence. |
| P6 | K5 continuation, P0, P4, P5, K2 for colimits by corepresentation | Both adjoint criteria. Accessible completeness implies cocompleteness. |
| P7 sections | S1, H2, H3, S3, P6 | Marked sections in both variances, adjoints of evaluations, restriction and induced section maps. M4 application only downstream. |
| P7a | G5 for both maps, unit naturality, fiber adjunctions, H3 for comparison of conventions | The mate exists without an inverse. The G5 factor of a preserving left adjoint is inverse to this mate. |
| P7b | P7a formula, invertibility on every edge, R2 through R5, G5 pasting and simplex descent | Coherent preserving adjunction stable under substitution. The mixed diagonal uses precomposition by the mate. Output transport uses its inverse. |
| P8 | P4, P6, P7 sections, classifier on ordinals and dual chain test | Coherent reversal of adjoints, small limits and colimits, presentability of the left adjoint category. |
| P9 | K0, P3, P4 and P8, frozen height policy | Size of classifier subobjects, equivalent presentations, hom categories, hom spaces and witnesses ruling out a general reduction to the small standard. |

The entry point from S2 is its compact closure and cone computation, without invoking its reference to HTT recognition. S1 imports accessibility for sections independently. S3 supplies the cone proof only. S4 and the final example of M4 do not enter the recognition or adjoint proofs. The P7 application of M4 uses only the generator proof in M4.

## Consumers of the presentability rules

* Presentability uses P0 through P9. P7a and P7b prove the family criterion independently of the derivation of section adjoints. P8 uses pointwise cones and accessibility for sections, including constant families. Its reversal uses adjoint transports within one family over an ordinal. P9 inherits these results without a family assembly premise. The candidate uses only P5, P6, P7 sections and P8.
* Topoi and classifiers use P1 through P4 for accessible presheaf reflections, P5 and P6 for adjoints and limit existence, and P7 through P9 for section categories and levels. Left exactness, descent, relative compactness and object classification require additional proofs.
* The C1 bridge needs the actual cone comparisons and mate hypotheses and the distinct size accounts in P9. To substitute a family left adjoint retain the unit law and the equivalence $m_u:L_tV\to UL_s$ with inverse $g_u$ on every edge. The map on a factor $a:Vd\to d'$ uses $L_t(a)\circ g_{u,d}$. Neither semantic presentability nor a classifier code gives a split operation.
* Synthesis needs the complete ledger and P8 for the later question of functors preserving colimits in each variable. No tensor or operad theorem is assumed.

The already reviewed smallness theorem does not depend on this specification. Its isolated M4 example used the external adjoint theorem and is now also a consequence of P7 sections. M1 and M5 use the archived H3 colimit comparison and the Ind restriction theorem applies to the given substitution. Neither requires assembling a new family adjoint. No reviewed upstream dependency is reopened.

## Topoi and object classifiers

Use all five assumption tags of the corresponding T paper in each row. T0 through T4 are in 05-giraud, T5 through T7 in 06-classifiers, T8 and T9 in 07-indexed-topoi. The evidence register distinguishes primary comparisons from proof inputs.

| Result | Inputs | Output |
| --- | --- | --- |
| T0 | Codomain family, sections computing limits, mapping fibers | Gluing adjunction and both directions of the cartesian cone test. |
| T1 | T0, space straightening, pointwise presheaves, P1 and P3, groupoid and shift tests | Presentation implies descent implies Giraud, including the full intersection rule. |
| T2 | P0, P3, P4, P7 constant family, K2, K5, K6, M2 | A small finite-limit-closed dense compact part and actual accessible reflection before left exactness. |
| T3 | T1 for presheaves, K3, Giraud operations in the target, T2 for application | Cover by a sum of representables, Čech resolution, groupoid effectiveness in the target, exact extension and reverse implication. |
| T4 | P1, P2 for interpretation, pullback pasting | Inverted class test. |
| T5 | K2, K5, K6 union, P3, P4, T2, universality | Compact refinements, detection on arbitrary small colimits and monotonicity, independent of descent. Only the all-later-ranks proof adds T1 through T3 and M2, M3 for cospans. |
| T6 | T0, T5, P0, P5 contravariant, Yoneda | Small full restricted slices, complete Segal representation, universal families, inclusions and subobject classifier. The cofinal converse uses T2 and monotonicity before invoking descent. |
| T7 | T0, K2, K5, K6, T5, T6 | Arbitrary slice base, class preservation by inverse images, coherent codes and the exact equivalence condition. |
| T8 | S1 through S4, P7, T1 through T3, M3, M5, T5 through T7 | Actual Giraud operations before T2, eventual vertex criterion for relative compactness, comparison under marked restriction, examples and large-base criterion. Internal results are comparisons. |
| T9 | K2, K6, T5 through T8, P9, archival heights | Space and site tests, elementary mixed-level example, strict model comparison and transfer costs. |

**Consumers.** Topoi and classifiers use the whole new interface. The C1 bridge needs the T0 cone maps, T3 cover, T6 universal pullback with its paths, the T7 and T8 comparison directions and the T9 separate size tests. Synthesis uses all rows and must retain the distinction between preserving classified arrows and preserving classifiers. The smallness and presentability proofs have no dependency on this interface. In particular their uses of S1 through S3 do not appeal to T8, and S4 is used here for pointwise operations alone. No upstream rule changed. No transfer, formal implementation or strict universe formation follows from these semantic results.

## C1 bridge on the completed three interfaces

This part consumes the three unchanged specifications at f9b4df4861705588. It does not change their rules. The topoi approval now joins the earlier two approvals as input. The only downstream goal is synthesis.

| Result | Dependencies | What is supplied |
| --- | --- | --- |
| B1 | K0, K1, external cardinal order and explicit level copies | Comparison-level independence, shape recoding with the original identification and its composition law. |
| B2 | B1, K1, V1 and V3, Stage 3 direct classifier and Transfer marked comparison | Cone and comma diagrams with actual endpoint and competitor maps. |
| B3 | B1, K0, K6, M5, P0, P2, P9, T5, T8, T9, Q1 | Separate costs for fixed diagrams, families, collections and common ranks. No change of colimit standard. |
| B4 | Phase III judgments and equality policy, D 1 to 3, B2 and B3 | Direct D proofs, sharpening and signs for operations on the represented inputs. |
| B5 | B4, VI including Applications 1, Transfer F1 to F8, promotion and Q2 | General extraction in its original scope and assignment by successive pullbacks with the comparison path. |
| B6 | B5, S and S', J1 to J3, L 1 and 5.4, X5 and X6, Q1 to Q5 | Strict list action, coherent reading and comparison on competitors, shifted bottom and separate proof reserve. |
| B7 | B3, B4, B6 table calculations, frozen T Sections 5 and 7 and S Sections 5 and 7, vertical model tests | Tagged frame and restricted split reading. B7a through B7d provide the based operation. The full conditional clause uses B5 and B6. |
| B7a | actual B4 premises, vertical path arrays, generating tests with representable codomain | Restriction-closed image of quadruples, two generic displays, one generic section, boundary and all cut equations. |
| B7b | B7a, trivial cofibration pushout, C1 equality policy and B6 rebuilding square | Extension relative to all old pairs. Soundness of the finite derivations including conversion and patch agreement. Only comparison after a change by equivalence. |
| B7c | B7a and B7b, fourth B4 deduction | Two beta-converted cuts, coincident faces and nonidentity action on a two-sheeted family. |
| B7d | B3 copies and quotient data, B7a and B7b, fixed decoder entries | Record bound and representative injection, height reserve and stability along display additions. Prior solutions kept together require agreement on intersections. |
| B8 | B2, B4 to B7, K2 to K5 | Ind extension comparison, filtered commutation and the retract test on the compared maps. |
| B9 | B8, K5 continuation, P0 to P7 | Unit and counit action, solution limit and mate direction. |
| B10 | B8 for the cone action, P4, T0 to T3 | Actual slice adjunction, with both comparisons and the necessary change of base before reflection. |
| B11 | B9 representation, B10, T5 to T7 | Universal pullback with identification, base and rank substitutions. |
| B12 | B11, H2, S3, M3, M5, P7, T5 through T8, Q3 | At the common rank, evaluation detects relative compactness and puts the image universal family in the target class. Pointwise finite limits preserve its pullback squares. Invertibility requires the representing property. |

**Tags for every row. External choice** includes external representatives, the initial generic lift and lifts relative to old pairs in B7 and the P2 recursion only for the corresponding applications. **Vertex detection** uses the cited reductions at their actual bounds or tests on all probes. **Strict pullbacks** are absent as assumptions on derived data. Only selected tables compute. **Universe hierarchy / resizing** uses B3, B6 and B7 without resizing. **Cardinal / accessibility rank** uses the external regular representative and the listed rank witnesses. In B7 use the whole generating cell for display tests. At context bound $l\ge d$ records cost $\mathrm{max}(l,d+1)$ and the specific quotient can use $l$ with B3. B12 uses both opposite simplex resolution bounds, rank preservation of compact objects by transports and T5 closure in fibers and section topoi, via M5 or the stated fixed conditions with $\delta=\omega$. The levels $i$, $b$, $n$, $p$, $h$ are respectively small standard, origin of the split tower, expression maximum, proof maximum and certificate height. They are not accessibility ranks.

**Consumers and open implementation work.** Synthesis should use B5 with B6 for arbitrary certified uses, B7 for the explicit finite fragment, B8 through B12 for examples, and retain the comparison on the original maps. Future operadic applications would also require comparisons in all variables and on the relevant active operations. No such theorem is proved here. A formal port still needs a versioned correspondence for the four cardinal contracts, witnesses for lifts and recoding, concrete model and small-replacement instances, encoded D and C1 proof trees with the support calculation, and verification of the actual assignments, marks and coherence in those instances. A fully split object universe in a new topos would need additional generic data and closure as in T9. No previous result or shared rule is replaced.

## Final synthesis on f9b4df4861705588

This section supersedes the prospective workflow statements above. The earlier rows remain the detailed proof ledger. Numbers 11, 12 and 13 identify the three parts of the integrated paper. The following checks are logical dependency checks against the current clauses and recorded approvals. No claim of a separate historical byte comparison is needed.

### Compatibility of the interfaces

| Approved input and later consumers | Checks on the extension |
| --- | --- |
| K0 to K6, M1 to M6 at 57d147dac9ad4d05. Consumed by P, T, B, 11 to 13 | P retains raw cell counting, the empty cone test, comma direction, small standard, M1 pointwise hypothesis for M2 and K5 generation. P3 uses cocompleteness to propagate ranks. P7 obtains M4's evaluation adjoints only after P6. T adds pullback closure before any relative test. B retains the same diagram and competitors. No converse from compact values without M1 and suitable bounds. |
| P0 to P9 at 8dbf32d4cd109c2a. Consumed by T, B, 11 to 13 | T assumes the exactness test in addition to P4's reflection or proves it by T2 and T3. Its finite limits use S3 on marks, without using P7's all-limits adjoint conclusion. P7's preserving factor runs opposite to the transposed mate and requires its inverse. P8 reverses adjoints by a single two-sided family over ordinals. B9 and 11 use the same directions. |
| T0 to T9 at f9b4df4861705588. Consumed by B, 11 to 13 | B12 retains both opposite simplex bounds, the chain hypothesis, pullback closure and the distinction between membership and representing the target class. I1 uses the same relative class on all arrows and T6's specified core. I3 reduces to fixed posets by equivalences of categories with all transformations. No assumption of pointwise classifiers. |
| B1 to B12 at f9b4df4861705588. Consumed by 11 and 13 | The joint frame contains the actual diagrams, new tags preserve old assignments and based choices, and height two applies only to the elementary B4 proofs. No unrestricted replacement of equivalent observations by conversion. I1 to I3 are semantic, E1 and E2 use the finite comparison on actual maps. |
| Frozen Phase III 8c97f8ab716bc372, Transfer 416eeb2270439cfe and Stage 3 d0a4379b7c9c3d7f | C1 signs, equations, level reserve and supported models are unchanged. Retain the chain or relatively local reconstructed comparison, full cocartesian lifts for H2, the movement test on the full domain and genuine assignment data. No change to any incoming theorem or rule. |

The three specifications remain unchanged. The transition to the P interface adds recognition and adjunctions downstream of K and M. The transition to T adds descent and classification downstream of P. B adds a conditional interpretation and a restricted construction outside those interfaces. The only uses of the resulting additions here are downstream. No reopening is indicated.

### Proof ledger for 11 to 13

All rows inherit the five tags of 11 Section 1, with the following data. Classical background includes the small model replacements and bounded presentations already in K0 and V. Derived pullbacks include their paths. Additional choice for a concrete lift belongs only to the indicated construction.

| Result | Inputs and attribution | External choice and detection | Pullbacks, levels and ranks |
| --- | --- | --- | --- |
| 11 Sections 2 and 3 | K1 to K6, P0 to P6. Reconstructions of the HTT results, with space commutation, bounded cofinality, sharp increases, straightening and Kan assembly external | Small presentations, component choices, ordinal recursion only for P2. Density, generator testing and solution limit | Derived. Small indices at $i$, categories at $i+1$. Use endpoint rank for P2, local rank per object in P5, both enlargements for simultaneous compact preservation |
| 11 Section 4 | H1 through H3, S1 through S3, M1 through M5, P7 through P9. Analytic compact generation in Kerodon | Bound actual simplex indices, vertex tests after pointwise hypotheses, all lift competitors in P7 | Derived. Small bases, raised fiber codes, chain $\rho$ or $\omega$ below final rank. Use all marked edges |
| 11 Sections 5 and 6 | S4 operations, T0 to T8, P4 to P6 and M3. Giraud and relative-class reconstructions | Representatives of cover components, no section of the cover. Test glued units, generated arrows and vertex pullbacks | Derived. T2 first bounds cospan limit and terminal presentations. T5 tail, then M5 above thresholds. Optional intersection with a local class only for classification, with class preservation separately required under change |
| I1 and I2 | K3 to K5, P4, T5 to T7. New compact diagram calculation | Small full replacements for compacts. Test compact probes, including all paths. I2 uses the represented probe | Derived. $I_A$, each test and every fixed string index small. Only a fixed common accessibility rank, compact preservation and pullback closure needed, with left exactness and cocontinuity |
| I3 and E1 to E2 | I1 to I2, M3, H2, S3, T8, T9, B2 through B8, B11 and B12. New order criterion and joined application | Full diagrams including noninvertible arrows. Point and empty supports, upper-set probes. For split use graph and generic lifts | Derived until the chosen tables. In E1 and E2 countable resolutions and countable chains at $\omega_1$, small power set and shape closure. Data $i+1$, bottom at least that high, $n=1$, $p\le1$, $h=2$ |
| 11 Section 7 | B1 through B7d, frozen VI and transfer. Conditional full theorem, restricted finite construction | Display replacements, lift on record image and extension. All cells for based operation and all edges for moving safety | Strict substitution only on actual tables. Independent $b,n,p,h$ and model thresholds below |
| 11 Section 8 | P4, P8, mapping property of colimits | Test transformations on compact generators, no choice of tensor | Derived. Common rank by Section 3, fixed functor categories at $i+1$. No assertion about global operadic structure |

### Level and interpretation ledger

1. **Analytic.** A cardinal represented by a type at $u$ uses a quotient carrier at $u+1$. For the nondegenerate sum at $u$ and rank representative at $v$ compare copies at $w\ge\mathrm{max}(u,v)$, charging their cardinal at $w+1$. Conjugating injections by up and down proves preservation and reflection of the inequality. Regularity and uses of bounded families are at the specified small standard. Recode shapes on small ordinals retaining the identification on diagrams, competitors, restrictions and composition. A larger test universe cannot change the colimit standard. The finite stack supplies B3 closures, small representatives, operations, recodings, rank bounds and replacements for each use, or the fixed diagrams and their comparisons. The external tower instead supplies strong limit and regularity at the finitely many required heights. Neither reading derives inaccessible cardinals inside a level.
2. **Categorical.** Fixed small shapes, individual compact presentations, elements, relation indices and probe spaces have level $i$ up to the specified small identifications. Presheaves, Ind, small-base sections with the stated fiber bound, actual fixed functor categories and chosen presentable presentations fit at $i+1$. T6 objects are in the ambient topos with small probe values. Individual transformations between left adjoints have small mapping spaces by P4 on the compact site and dually for right adjoints. The corresponding cores as mapping spaces of presentables use $i+1$, sharp already for endofunctors of spaces preserving colimits. All ranks together may use $i+1$. Category codes for these presentations and actual presentable subcategories of $\mathrm{Cat}'_{i+1}$ cost $i+2$. Type codes for those carriers use $i+3$. P9's equivalent small presentation at $i+1$ counts compact presentations and retains the comparison. A diagram with larger input bound $d$ pays its actual maximum, $\mathcal S_d$ costs $d+1$ and its category code $d+2$. Promotion additionally pays the full common input maximum $k$, then $k+1,k+2$.
3. **Split.** Use fresh bottom $b$ for all realized displays and the signature. Actual levels of codes count separately from their decoded data. Full B5 to B6 require S and S prime, J1 through J3, L, model thresholds above the indices and generators, successor room for earlier generic data, working and collection room and N and G metatheoretic segments for extraction. For simultaneous cubes use full monotone sites and the additional spaced thresholds of Q1 and AA to AD. Require negative D inputs, positive result, formation proofs and O1 parsed extras with the based specialization convention. Keep the lock word, ordered overlaps and safety. The assignment lives on the successive total of data, displayed entries and observation paths unless a section is given. Changes of ground need the prescribed strong comparisons or comparisons on every used operation.
4. **Restricted split.** B7 instead uses fixed realized frame, tagged arities, actual bottom displays and path arrays, small cell and restriction closure, slice replacements, vertical injective model comparisons, properness and simplicial lifting. Use a common record operation relative to prior support. No fresh universe quantification, quotation, locks or arbitrary proof conversion in this fragment. The proof reserve $h\ge\mathrm{max}(n+1,p)$ always charges intermediate trees, arities, annotations, motives, safety and cuts. In a consecutive shifted tower this reaches $b+h$ before further room. General level $j$ quotations require $j+1$. The reserve is justified by B6's functionality argument. These figures are independent of cardinal rank.

### Obstructions and proved corrections

| Witness and proof | Positive result with its conditions |
| --- | --- |
| M6 top detector loses a filtered supremum. The marked cospan deleting an ordinal has a section colimit without pointwise computation | M1 gives pointwise colimits and its uniform edge converse. M2 uses pointwise computation, compact values and transported values on a shape below the rank |
| M6 parallel marked transports preserve compacts and continuity but leave only the bottom compact in the equalizer. The undercategory of a large set loses both implications of a vertex test | M3 adds preservation of shorter chains and the full index bound. M4 uses left adjoints of evaluations for generation without that index bound. M5 supplies an eventual common rank on a small base |
| M6 discrete supports of size at least the rank and T9's leaf site defeat fixed-rank vertex tests. A discrete base of size at least the cut can lose accessibility even with small homs, or local smallness for space fibers | H2 and S3 still compute pointwise operations with the preservation assumptions. With the Giraud operations accessibility is the exact remaining test, including reduction to a small equivalent section problem. T7 works over any object in one topos |
| P7 noninvertible mates obstruct preserving assembly. T7 constant arrows and B12 evaluation show two ways classifiers can fail to compare invertibly | P7a and P7b give necessity and sufficiency for the mate. T7 gives the class test and the representing condition. I1 and I3 give exact compact and order tests respectively |
| T8 diagonal into arrows fails the indexed etale requirement by an uncomplemented subterminal. T9 mixed levels of spaces admit elementary families but no common size for local smallness and all small sums | Retain the internal hypotheses for the attributed Martini and Wolf results, or use the external section theorem. Elementary representability gives pullback with comparisons. With presentability and universality cofinal relative classifiers characterize descent |
| T6 discrete cardinalities rule out one small classifier for all small spaces. T9 countable products of discrete pairs exceed the first uncountable compact bound. B12 moving safety fails on unrestricted parameters | Stratify the classes, supply separate type-former closure and structured model data for strict universes, and test moving safety on the actual domain. E2 uses the core and keeps the fixed alternative distinct |

### Outstanding obligations

The mathematical contracts for Cardinal, IsKappaSmall, IsKappaFiltered and IsKappaRightExact require a versioned implementation comparison, formal recodings, rank proofs and small replacements. A formal split instance requires actual encoded proof trees, safety, support and assignments with their paths. General grounds require the replacement, generic operations and universe closure data of the appropriate model theorem. A change to internal indexed doctrines or to operadic structure requires additional compatibility proofs as in 11 Section 8. No construction here claims machine verification, unrestricted strict semantics or a review outcome for the synthesis.
