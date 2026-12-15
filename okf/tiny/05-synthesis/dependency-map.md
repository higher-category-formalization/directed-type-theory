---
type: research-note
title: "Dependency and assumption map"
---

[Tiny intervals](../index.md) · [Unified synthesis and dependency guide](index.md) · Next → [synthesis-evidence](synthesis-evidence.md)

# Dependency and assumption map

## Integrated paper submitted for review

The approved chapters A–AN are unchanged. The current result is in [14-synthesis.md](synthesis.md), with the edition checks in [synthesis-evidence.md](synthesis-evidence.md). Section 1 fixes tags on every claim and Section 8 gives the full assumption matrix and interface concordance. Older submission descriptions below are historical. Their mathematical dependency tables still apply.

| Synthesis section | Inputs | Output and downstream use |
| --- | --- | --- |
| 1 and 2 | A–G, I, L, Q, presheaf density | General set and space test, dependent change by $Fg$, full cubes and two finite-poset site examples. The positive criterion feeds Section 4 and the cube interpretation in 7 |
| 3 | H, L–O, full finite poset tests with bottom containing every cube | Comparison by principal upper sets on all finite subposets, least-vertex test and indexed equivalence. Feeds 4–6 independently of the criterion |
| 4 | I–K as contrast in scope, P–S, AH–AI, Sections 2–3 and descent | Root and direct classification with decoding, proof bound and ordinary univalence. Feeds 5–7 |
| 5 | Sections 3–4, T–V, AL–AM, categorical spine facts | Coherent diagram comparison, transport, glues, horn and specified Rezk map. Feeds 6–7 |
| 6 | Sections 3–5, AE–AH, AK, AN | Relative boundary comparison, extensionality and cube-only audit, used by the moving calculation and split witness comparison |
| 7 | X–AD, AJ, AN and Sections 2–6 on full cubes. W, AM, CRS and J1–J2 only for the particular comparisons | Strict operations and limits, actual parameter for the open term, simultaneous split choices, moving boundaries, identification of two direct presentations |
| 8 | All above | Fixed reading by reference, dependency and assumption table, status of each conclusion |

**Four tags on this table.** External choice absent for sets and syntax, classical background for spaces, generic choices for split presentations. Vertex detection only where proved, including maps of covariant families retaining all parameters. Strict pullbacks never assumed. Universe hierarchy / resizing uses small sites, nested universes without resizing, finite segments in normalization, spaced inaccessibles and generic display bounds for the split realization and a common admitted bound for each presentation comparison. Reflection, extensionality, path coherence and syntactic strength are distinguished row by row in Section 8.

The unmodified shared files contain topic statements. The integration uses the approved definitions by reference. The finite poset theorem has no upstream consumers. It restricts to L–W on the original site, with X–AD and AE–AN still confined to the approved interpretation. No affected approval or change of rules was found. A future change to judgments.md touches obstructions, models, calculus, HCFP and synthesis. A change to models.md touches models, calculus, HCFP, synthesis and, for site or mode changes, obstructions. A change to comparison.md touches HCFP and synthesis and requires checking the fixed statements of K and S–W.

## HCFP audit submission

The approved inputs A through K, L through W and X through AD keep their previous meanings. The audit is one paper in three chapters, with primary and fork locators in [hcfp-evidence.md](../04-hcfp/hcfp-evidence.md). The source concordance there records written dependencies. This table records proof dependencies. All new nodes feed synthesis.

| Node and draft | Inputs | Result and immediate consumers |
| --- | --- | --- |
| AE in [11-triangulated-audit.md](../04-hcfp/triangulated-audit.md) | G, H, L, M, X | Scope theorem completed in AN, interval sorts and limits of totality, used throughout |
| AF in 11 | L, N, P, Q, V | Modal action and paths, separation, corrected canonical discreteness and counterexample, used by AI, AK and AL |
| AG in 11 | Full cube site, equational set presentations | Internal finite-presentation duality and independent local monotonicity. Only the latter is needed in AK |
| AH in [12-predicate-audit.md](../04-hcfp/predicate-audit.md) | N, P, AB | Boundary extensionality, varying endpoint cancellation, small ordinary line predicate, used by AI through AN |
| AI in 12 | AF, AH, L, P through S | Two boxed maps and pulled back proposition display, levels, classification, used by AJ through AN |
| AJ in 12 | X, Y, AA through AD, AH and AI | Formal open derivation and split value for one line comparison, used by AN |
| AK in [13-glue-audit.md](../04-hcfp/glue-audit.md) | N, V, AF, AG, AH, AI | Product by contraction, closure, detection retaining the parameter, used by AL and AN |
| AL in 13 | AH, AI, AK | Both conditional glues, both readouts and inverse homotopies, horn and path comparison. Locality separately uses M, O and S. Used by AM and AN |
| AM in 13 | L, N, O, S through W, AL, CRS and J1–J2 at W's bounds | Initial-segment and tail translations, comparison of inverse data |
| AN in 13 | M, O, S, X through AD, AH through AM | Transfer of plain boundary problems, simultaneous split witnesses, moving example and limits |

**Four tags on every row.** External choice in L for derived semantics, AA for generic split choices, W for the particular presentation comparisons. Formal derivations alone use none. Vertex detection is proved for the classes explicitly given in AF, AG and AK. Strict pullbacks are never assumed, and strict substitutions are those actually constructed in Y and AA through AD. Universe hierarchy / resizing uses natural syntax levels and the nested bounds of L with AI's ledger, spaced as in AA for split presentations and meeting W's common thresholds for the two direct comparisons. No resizing.

### Premises and strength

Here a local input varies on an arbitrary cube base including its term and shape parameters. Crisp means a space parameter as in Q. Derived comparisons are coherent under all indicated substitutions. A schema over small types has quantifier over their successor universe, with room above for its code. The levels below describe the objects of an instance. Use the maximum for mixed inputs as in AI.

| Obligation | Context and size | Change of base and strength |
| --- | --- | --- |
| GWB 1, 2, 7 and the endpoint case | local lattice and reversed lattice at zero, flat points over crisp parameters | literal poset identities in the model, equivalences of realized shapes, split only on crisp points |
| Mode relations and GWB 5 | all modal families and sections at each level | induced base maps, AF's coherent equivalences on paths, no word reductions |
| GWB 3 and fork rar | all crisp inputs and boxed maps at each level, including successor for code objects | space parameters, two inverse paths. On general $X$ the input to the dependent operation changes by $Fg$ over $g$ |
| GWB 4 and the three extensionality assumptions | all types, sections, admissible domains and coherent boundaries, at each needed level | slice paths and equivalences for every substitution, no judgmental reflection |
| GWB 6, 8, 9 | all crisp types, maps and natural indices, including bundles at $i+1$ | canonical tests replicated over space parameters. Fork's arbitrary-equivalence converse fails and is unused. AK accounts for the separation argument |
| GWB 10 and fork one-face postulate | all local finitely presented algebras under the interval, respectively local intervals and lines, at admitted levels | pullback of presentations, equivalence for evaluation and path for one-face monotonicity |
| Ordinary and amazing covariance | interval family at $i$ with parameters fixed, then $p_i$ on $F U_i$ at $i+1$, small proof field | all internal reparametrizations, then test every line of the entire base. AI gives equivalence of section spaces |
| Classifier and flat alias | local subtype at $i+1$, boxed code of the closed definition in flat $U_{i+1}$ | extract the generic result before local instantiation, classification up to paths with decoding |
| Extension by a reversed face and both glues | input tuples at $i+1$, decoded families at $i$, arbitrary ambient base | AK–AL give equivalences and paths on full data. No transport conversion |
| Segal and Rezk II | arbitrary local endpoints and arrows in $S_i$, total assertions at $i+1$ | horn restriction fibers and actual path-to-iso equivalence, no assumption of simplicial reflection |
| Reflection and exchange | all local contexts and all levels in the ambient mode | slice unit and universal property by M, positive unit square by O. Additional to the three later fork postulates |
| Transfer | relative locals and unmarked shape problems, both modes, same bounds | AN gives natural equivalence. X controls marked cases and entailed patch computations inside each block |

The three files under 00-specification remain open and unchanged. No approval is reopened. The downstream comparison corrects a source obligation, without amending any shared rule. Future changes to judgments.md affect obstructions, models, calculus, audit and synthesis. For models.md recheck models, calculus, audit and synthesis, and any changed site assumption against obstructions. For comparison.md recheck audit and synthesis. The shared freeze requires a separate decision.

## Calculus submission

The two earlier goals are approved in their separate scopes. The local presentation X is a downstream extension, leaving all shared specification files and archived work untouched. The new paper uses these dependencies.

| Node and draft | Inputs | Output and consumers |
| --- | --- | --- |
| X in [08-powered-lock.md](../03-calculus/powered-lock.md) | C1 including its open premise convention, B, C, L, M, Q and R for interpretation | Finite cube test, typed lines and dependent running, crisp derivations, comparison by generic tests. Used by Y through AD and the audit. |
| Y in [08-powered-lock.md](../03-calculus/powered-lock.md) | X, structural and C2a proof methods | Strict cut, functionality, reduction and the merging example. Used by Z through AD. |
| Z in [09-powered-conversion.md](../03-calculus/powered-conversion.md) | X and Y | Derivation retraction at old words, independently of normalization. Used by audit and synthesis. |
| Z1 and Z2 in [09-powered-conversion.md](../03-calculus/powered-conversion.md) | X, Y and the parameterized constructions of N sections 1–8 | Reflection with a sieve of parent realizers, conversion and tightness. Used by Z3 and Z4. |
| Z3 and Z4 in [09-powered-conversion.md](../03-calculus/powered-conversion.md) | Z1 and Z2, N section 9 and K sections 1–6 | Live separation, limits of inverse laws, annotated checking, decision of X's external comparisons. Used by audit and synthesis. |
| AA and AB in [10-split-realization.md](../03-calculus/split-realization.md) | X, Y, Shulman universe theorem, proof methods of the split model T | Generic code action and moving systems indexed by horizontal subobjects. Used by AC and AD. |
| AC and AD in [10-split-realization.md](../03-calculus/split-realization.md) | AA and AB, L, M, P through R, W diagram comparison, T section 4, S' sections 1 and 6 | Strict interpretation, comparison with derived transposition and universes, conditional predicate application. Used by audit and synthesis. |

For each X and Y assertion there is no external choice, vertex detection or strict pullback assumption, and natural levels do not resize. Z through Z4 use the same tags with classical sets and finite nested universe segments for normalization. AA through AD use external choice and sufficiently spaced inaccessibles beyond the model thresholds, without vertex detection, assumed strict pullbacks or resizing. See [calculus-evidence.md](../03-calculus/calculus-evidence.md). Synthesis consumes every node. Future edits to judgments.md would affect obstructions, models, calculus, audit and synthesis. The consumers of models.md are models, calculus, audit and synthesis. Those of comparison.md are audit and synthesis. No such change is used for this submission.

## Models submission

The approved set-valued work A through K is the starting point. Its historical map follows below. L through W are a separate derived construction. Reuse of notation, in particular the reflection, does not change any set-valued assertion. The shared specification remains open and unchanged.

| Node | Inputs | Output and consumers |
| --- | --- | --- |
| L, M | Site of H, presheaf density, small limits | Cube power and root, chain reflection and slice comparison, limits on internal and chain transposition. Used by N through W, calculus and audit. |
| N | Poset shapes, graph retract, prepend argument | Contractible lifts and initial tests. Used by O, P, R, T, U and V. |
| O | L through N | Cartesian unit for every covariant map and indexed equivalence of full categories. Used by S through W and audit. |
| P | L, N and slice descent | Ordinary univalent tower and direct subclass. Used by Q through W. |
| Q | L, P and descent over spaces | Uniform crisp counit and dependent rar. Used by R, V, calculus and audit. |
| R, S | N through Q | Root predicate, comparison on cores, decoding, arbitrary changes of base and map objects. Used by T through W and audit. |
| T | N, O, P, S, first-vertex idea of J2 | Diagram theorem for finite posets with arbitrary parameters. Used by U and V. |
| U, V | L through T, categorical spine and core facts | Conditional fiber glue, transport equivalence, Segal, Rezk and restricted detection. Used by W and audit. |
| W | Main results, CRS universe existence and presentation facts, archived J1 and J2 for their specific comparison | Agreement with the two direct routes at common sizes. Used by audit and synthesis. |

Synthesis consumes the whole chain. Each node uses classical external choice in the background with no selected system of section inverses. W allows presentation choices. No vertex detection axiom or strict pullbacks are assumed. All nodes use the nested inaccessible hierarchy of L without resizing. The two specific comparisons in W require the corresponding admissible thresholds and presentation assumptions. See [models-evidence.md](../02-models/models-evidence.md) for sources. All three shared files have downstream consumers. A future change of site or size in models.md would affect these proofs, the lock interpretation, audit and synthesis. A change to judgments.md would affect calculus, audit and synthesis, with semantic compatibility to recheck. A new comparison.md would have to respect S through W, the audit and synthesis. No such rule change is proposed.

## Historical obstruction submission

This is the revised obstruction package. A through K are sections of one paper. Their labels are local to the paper. In particular C1 in the first file labels a family construction, separate from the archived calculus. Every item is proposed for review, with no prior approval presumed.

| Node | Inputs | Output | Direct consumers |
| --- | --- | --- | --- |
| A | small categories, presheaf colimits and Yoneda | necessary and sufficient site test, explicit adjunction | B, C, D, E, F, G, H, I |
| B | A | global and set-indexed transposition, internal obstruction | models, calculus, HCFP |
| C1 | A | split family substitution along the image context | I, models, calculus |
| C2 and C3 | A and categories of elements | dependent and slice adjoints, exact base-change condition | models, calculus, HCFP |
| D | A and chain nerves | collapse and maximal row | F, H, I |
| E | A and stated cube conventions | complete dimension table, arbitrary probes, fresh extension | F, G, H, calculus |
| F and F1 | A, D and products, with E for cube examples | all mixed probes, arbitrary parameter category | G, H, I, models |
| G | A, D, E, F | totality obstruction, internal and restricted tests | H, models, HCFP |
| H | A, D, E, F, G | reflection, comparison elimination, failure of root closure | K, models, HCFP |
| I | A, C1, D, F and split codes | tested covariance classifier | J, models, HCFP |
| J | I for definitions and codes, direct prism proof | full chain classifier without a root | K, models |
| K | H, I, J | equivalence of categories of decoded small covariant families over local bases, possible nonlocality of split codes | models, HCFP |
| Synthesis | all nodes and future reviews | final compatibility and assumption table | final paper |

## Assumptions for each node

* **External choice** is absent throughout. Existence at a single test suffices for the colimit proof. Formula A defines the root without selecting representatives. Component identifications in F1 are unique. Transport and simplex lifts in J are unique.
* **Vertex detection** is never an ambient axiom. E proves the needed faithfulness for the indicated term maps. D and H use nerves of posets. J and K prove unique determination of a lift after the base and its initial value have been given. None provides a detection principle for general higher families.
* **Strict pullbacks** are never assumed. C1 and I specify literal family reindexing by evaluation. Other comparisons are isomorphisms. The restricted substitutions for C2 are precisely C3. Further strictification for a type-theoretic model or a syntax remains separate.
* **Universe hierarchy / resizing** uses nested Grothendieck universes with the sites and probes in the bottom level. Every use of the category of elements is at a level containing its base. A through H preserve the indicated level for small data, with categories discussed one level up. In I through K a level $i$ classifier of split families has its codes at $i+1$. Adjoints on codes are taken at that larger level. No resizing, self-containing universe, choice of skeleton of all sets, or univalence assumption occurs.

## Local proof dependencies in the revision

E uses Definitions 1 and 2 and Proposition 1 of the canonical cube paper. It requires no general Boolean completeness claim. Yoneda gives the vertex fiber injection for any split test. Without weakening and with one connection, the unit fiber is a singleton with or without contraction. Without contraction in the presence of weakening or both connections the parity obstruction uses both constant unary maps. These branches feed the same proved detection and inhabitedness argument. The dimension table, fresh extension functor and downstream hypotheses are unchanged.

K uses the unit comparison over a local base, the counit and the fiber presentations already in H through K. The two singleton diagrams use only I and the locality definition in H. They explain why the equivalence of decoded families gives no isomorphism of split code objects. No new input to the models interface or change to a shared rule is needed.

## Files and impact

A–C are in [01-site-adjunctions.md](../01-obstructions/site-adjunctions.md), D–F1 in [02-probes.md](../01-obstructions/probes.md), G–H in [03-triangulation.md](../01-obstructions/triangulation.md) and I–K in [04-model-interface.md](../01-obstructions/model-interface.md). The edition checks are in [evidence.md](../01-obstructions/evidence.md). No shared specification bytes or archived artifacts were changed. The site and family conventions proposed here can inform models.md. Judgment design would consume B and C in judgments.md. The later comparison in comparison.md needs G through K in addition to a separate comparison with homotopical classifiers. All three interfaces are open and have downstream consumers in models, calculus, HCFP and synthesis. No approval depends on a changed interface in this submission.
