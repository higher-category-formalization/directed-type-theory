---
type: research-note
title: "Directed types, categorical probes and the comparison of universal cells"
---

[Phase II](../index.md) · [Unified paper and dependency guide](index.md) · Next → [synthesis-part1a-topos-boundaries](synthesis-part1a-topos-boundaries.md)

**Proof chapters**  [dependency-map](dependency-map.md) · [topos](../01-topos/topos.md) · [boundaries](../02-boundaries/boundaries.md) · [locks](../03-locks/locks.md) · [cofinality](../04-cofinality/cofinality.md) · [kan](../05-kan/kan.md) · [adjunction](../06-adjunction/adjunction.md) · [cosmos](../07-cosmos/cosmos.md) · [bridge](../08-bridge/bridge.md)

# Directed types, categorical probes and the comparison of universal cells

## 0. Main theorem and conventions

A cone is useful to a dependent proof through the map it induces on competing cones. Recovering an object is only one part of the problem. A change of parameter moves the competitors, and a second proof can prescribe a homotopy on the map. We give a semantics and an extraction theorem that keep both kinds of data. Our principal example is assembly of a right Kan extension from local limits. The proof also handles evaluation, cartesian transport, adjunctions and finality. Theorems I–V below delimit what can pass from this internal language to an arbitrary infinity-cosmos.

### 0.1. Simultaneous theorem

Let $\mathcal B$ be a Grothendieck infinity-topos with the size convention of 0.2. Work over any flat parameter $S$. Use the coherent rules of Part I and, for extraction, precisely the proof constructors of 3c II.1–2. The following assertions hold together.

* **Interpretation.** In simplicial objects of the slice, the rules for dependent types, indexed sections, moving extensions, marked lifts, structured coercions, modal telescopes and the indicated universes are sound under simultaneous substitution. Compute by specified identifications. Complete directed types give internal categories. For an arbitrary simplicial parameter, joint signed classification and a full restriction along Yoneda turn local representation on generalized objects into a representative with its comparison. Locality here includes all further changes of flat context.
* **Categorical inference.** The tests and deductions of Part III hold in every infinity-cosmos of the stated size. They distinguish a criterion on a given cell, construction of a cell, and transfer of that cell. The last two can require additional structure. In particular the all-probe comparison for a given right extension requires no classifier. Recognition by just a collection of individual limiting cones in a general cosmos requires a separate argument.
* **Realization and reflection (I–II).** There is an infinity-cosmos $\mathcal K_{\mathcal B}$ presenting the internal categories. Its hom quasicategories present the indexed diagram calculations of Part I in the sense of 3c I.1–3. For categorical totals over a category, internal equivalence, equivalence in the presented slice, equivalence on relative homs and the small generating or local tests of 3c I.4 agree.
* **Extraction, transfer and agreement (III–V).** A directed deduction in the fragment gives a categorical deduction with its used hypotheses and structural instances. It holds in every supporting cosmos. The resulting operations agree with direct interpretation in $\mathcal K_{\mathcal B}$, naturally on their parameters, including the diagrams of spaces of higher witnesses. With a cosmological functor use the preservation tests of 3a and 3c II.4. In particular applying such a functor to the data of a universal cell always produces data. Universality is tested in the target.
* **Joint consequence.** For small internal $u:A\to B$, $F:A\to C$ and every generalized $b$, suppose locally there is a limit cone on $F$ over $b\downarrow u$ universal after every further change with every apex. Then on the full domain of such diagrams there is a right extension $R$ with its designated $\epsilon:Ru\to F$. With $b:X\to B$, $h:X\to C$, $q:J_b\to X$, $p:J_b\to A$ and $\alpha:bq\to up$ the universal arrow of $J_b=b\downarrow u$, both readings give the map

$$
\mathrm{Nat}_X(h,Rb)\longrightarrow\mathrm{Nat}_{J_b}(hq,Fp),\qquad z\longmapsto(\epsilon p)(R\alpha)(zq).
$$

  It is an equivalence. It includes the diagram parameter and works for arbitrary ordinary $X$ internally, for categorical $X$ in the cosmos. For a square with a specified comparison, the mate is computed by restriction of these cones. Uniform validity for internal diagrams is equivalent to initiality of the induced comma functors in every context. Finality for colimits has the opposite variance. Part V proves the simultaneous assertion and the precise scope of this consequence by following the comparisons through all four parts.

The first assertion applies to more judgments than the last three. A modality can construct input data internally. To export their construction one needs a derivation using the operations admitted by extraction. An already constructed categorical input can instead be named, in which case it remains an explicit hypothesis. There is no inference that every cosmos supports the modal or universe rules.

### 0.2. Levels, notation and variance

Fix as many successive inaccessible heights as are used by a given argument, in ordinary external universe mathematics. The basic order is $U\in V\in W$. The presentation, localization generators and ranks fit below $U$ as in 3b I.1. Use $U$ for small diagrams and values, $V$ for their universes, larger locally small targets and ordinarily the hom and limit bound of a cosmos, $W$ for the collection of these data. Shift the entire convention up before using a universe as a small category, forming its unrestricted presheaves or making a larger family into an object. Use another outer bound if needed. In particular $W'$ in S6 is the bookkeeping level. A bound on individual tests imposes no smallness assertion on the class of all proofs. The internal construction without codes needs only the working size. Section 3b I.1 proves the compatibility of the levels used here, including the passage from a single small presentation. Apply it also at each finite iteration of a simplicial direction. Throughout, a small site in a size argument can be replaced by that presentation.

Write $D_S=\mathcal B_{/S}$ and $E_S=\mathrm{Fun}(\Delta^{\mathrm{op}},D_S)$. The flat topos also appears as $\mathcal E$ or $B$ when serving as an arbitrary coefficient topos. A flat object is used by constancy $c$ in the active direction. Horizontal shapes are simplicial sets used by discrete degrees. The interval $I=\Delta[1]$ has directed edges. Vertical paths are identifications. $[X,Y]$ is a functor object or ambient exponential, $K(X,Y)$ an enriched hom, $\mathrm{Nat}_X$ its mapping space with endpoints given. $\mathrm{Map}$ in an internal context is the corresponding mapping groupoid, tested on every further parameter. A space of sections takes the core of the section category. The object of sections in a type judgment can have its own directed arrows. Sections, prescribed lifts and equations always include the triangles, comparisons and their homotopies unless literal equations are specified.

The first coordinate of a module from $A$ to $B$ is covariant and the second contravariant. $f_*$ for $f:A\to B$ has entries $b\to fa$, while $f^*$ as a module goes the other way with entries $fa\to b$. In a formula acting on displays the superscript star denotes pullback. A positive display lifts from the initial endpoint and a negative one from the final endpoint. A presheaf on $C$ is positive on $C^{\mathrm{op}}$. A module over $B\times C$ and a positive family on $B\times C^{\mathrm{op}}$ have different total objects in general. For $u:A\to B$ the outgoing comma uses arrows $b\to ua$. It computes a right extension and tests finality for colimits. To restrict a limit use initiality, with arrows into the tested object. $F$ and $G$ denote input diagrams, except that $F$ can denote a change of cosmos when the input is called $G$. Local names for spaces of units and counits in A2 do not denote universes or categories. Numbered references within a chapter are local. Roman numerals within 3b, 3a and 3c designate their own chapters. Phase I references use the archived edition d36f28c and its named arguments.

### 0.3. Structure of the proof

| Part | Chapters | Mathematical use |
| --- | --- | --- |
| I. Interpretation | 3b I, S4 Moving, Strict and Coercions, S1 Locks, Reversal and Codes, 3b II–III | Derive the operations of the language and construct the internal universal cell |
| II. Change of diagrams and witnesses | S6 Comparison, Recovery and Applications, A5 Kan, Squares, Indexed and Applications, A2 Adjunction, Lifts and Comparison | Determine which tests, changes of base and witness prescriptions the construction supports |
| III. Categorical transfer | 3a I–IV | Give independent categorical proofs and determine their extra hypotheses |
| IV. Realization and proof extraction | 3c I–IV | Construct the cosmos, state the calculus and prove its expansions and comparison |
| V. Simultaneous proof | §§V.1–V.6 | Prove compatibility across the changes just described and specify what survives forgetting structure |
| Appendices | R and E | Dependency order, replacement by claim, edition and theorem map |

For a proof order without forward references use R. Internal interpretation uses **external choice absent, vertex detection absent, strict pullbacks absent** in the sense of the concrete assumptions of Phase I. Classical external foundations for presentations and coherent simplicial machinery, strict pullbacks along verified fibrations, and reductions special to quasicategories have their own scope in R. No such reduction is used to choose a family of internal witnesses.

## Split reading edition (GitHub math-safe chapters)

Because the complete single-file manuscript contains over 4,100 mathematical expressions—exceeding GitHub Markdown’s per-page math rendering budget—the OKF reading edition splits Parts I–V and Appendices R–E into ten self-contained chapter pages (each under 650 expressions) so every formula renders cleanly:

| Chapter | Math expressions |
| --- | ---: |
| [Part Ia. Internal topos foundations and moving boundaries (3b I, S4)](synthesis-part1a-topos-boundaries.md) | 468 |
| [Part Ib. Dependent modal locks, reversal and codes (S1)](synthesis-part1b-locks.md) | 452 |
| [Part Ic. Directed interpretation and internal comma products (3b II–III)](synthesis-part1c-directed-comma.md) | 356 |
| [Part IIa. Cofinality, reflection and analytic comparison (S6)](synthesis-part2a-cofinality.md) | 437 |
| [Part IIb. Relative Kan extensions and base change (A5)](synthesis-part2b-kan.md) | 591 |
| [Part IIc. Higher adjunction coherence and witness fibers (A2)](synthesis-part2c-adjunction.md) | 435 |
| [Part III. Categorical transfer in an infinity-cosmos (3a I–IV)](synthesis-part3-cosmos.md) | 538 |
| [Part IV. Realization and categorical proof extraction (3c I–IV)](synthesis-part4-bridge.md) | 613 |
| [Part V. Proof of the simultaneous theorem (V.1–V.6)](synthesis-part5-simultaneous.md) | 190 |
| [Appendices R & E. Dependencies, replacements and source map](synthesis-appendices.md) | 31 |
