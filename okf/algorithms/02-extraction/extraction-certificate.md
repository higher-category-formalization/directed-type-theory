---
type: research-note
title: "From input derivation to a checked comparison"
---

[C1 algorithms](../index.md) · [Search-free evidence-preserving direct extraction (refining X3 on full X1)](index.md) · Next → [extraction-application](extraction-application.md)

# From input derivation to a checked comparison

## 1. Result and verification

**Theorem E.** Under extraction-basis §1 and the size assumptions of extraction-realizers §1, the following program terminates on the full X1 inputs, with the X3 subject for each strict extraction, D proof, all required mark data, comparisons and measured dependencies. It uses the reviewed C1 comparison on certified endpoints and no unbounded search for auxiliary proofs. For based data it gives the iterated lifting of X4 with the strict answer at the simultaneous constant. Proofs are in §§1–4, using Theorem R. This refines the implementation, with the frozen judgments unchanged.

Use one record with shared backward references and the following fields.

| Field | Contents to verify |
| --- | --- |
| Input | signature and arity proofs, frame table, valid scopes and extras, display proofs, sign and grammar parses, source proofs, equation and safety requests, ordered packaging and based positions |
| Answer | actual D subject and exact D typing, result formations, any shape lists, strict equations and required output safety |
| Marks | references for every marked introduction in the retained proofs, including nested evidence, domain, patch order, overlaps, agreements and observer insertion, followed by generator and equality chain or fixed base typing and whole-domain descent equation |
| Comparison | sharpened and weakened endpoint typings and source typing, strict comparison DAG or based term and typing, specialization lists, branch and restriction equations in both languages |
| Accounting | root partitions, support with declaration origins, level records and occurrence counts of §4, plus requested intermediate records |

A safety link ends at a line or a moving evaluation with full section typing, label, tuple and domain test. The record indexes proof nodes, not just occurrences in the answer syntax. A marked display formation alone carries the observer and overlap data. A section variable at that type has no introduction proof obligation. At an image of a fixed section the mark index therefore need not supply a base witness. At each actual fixed introduction record which permitted alternative was used. Keep the original proof as well when its choices matter.

Check each DAG by the local verifiers, recompute frame translation, weakening, record references, raw endpoints and each list's literal action. Check equality and path roots at the stated judgments. For a strict X3 spelling check the two reading certificates and the finite tree walk of extraction-basis §3. Tree checking visits the representatives and verifies their equations, with no call back to the evaluator. Check the indices of the evidence and recompute the accounting fold. No token, semantic proposition, supplied success bit or proof of termination is a derivation node. Proof-checker soundness and finite comparison of end judgments imply that an accepted record proves its claimed outputs independently of the generator. The extra claim that every run succeeds uses Theorem R.

    Strict(input)
        validate or specialize previously checked data
        obtain raw typing and requested safety by R §§4–6
        normalize in D and Spell, retaining both equations
        normalize certified source and check Read against this subject
        compare sharpened weakened final typing with source typing by Convert
        transfer requested safety to the final subject by DEq
        return checked roots

One may reuse the source reading in Convert. For successive coordinates start with the supplied list, and maintain the equality of the source list with the weakened sharpening of the current D list. Pull the next display along the latter D list. By sharpening and C2a Lemma 4.1 the old list comparison converts the source coordinate to this type. Apply Strict and append its comparison. Signs persist because replacement changes indices and keeps the display parse. This proves the invariant by induction. Use chain equality for shape entries. If the requested object is a sum term extract the whole package. Re-pairing projections need not preserve the class.

For strict equations compose the supplied source equation with the two comparisons in the appropriate orientations, converting common types by the previous list comparison. O §2 and D3 now imply D equality and DEq computes it. For a standalone equation use the same last step directly on the given D endpoints, also at display level, proceeding in order for lists. For an output safety request use Safe on the checked source safety proof, transferring first in C1 if the preceding type conversions require it. Theorem R gives a D record at that class and DEq transfers to the extracted output. In particular reflexivity, judgmental equality, a term of an identity display and equality of proofs of an identity display have different certificate types.

## 2. Based data

Use the following proof-generating version of X4. At a pair write $U$ for its preceding scope and $r$ for **all** later D declarations, including later pairs treated here as ordinary binders. Write $j$ for the substitution of $a,\rho_a$ at the pair, $j_r$ for its extension keeping the specialized $r$ and $j_r^+$ for the further extension keeping specialized extras. Build these lists by successively appending variables at the substituted declarations. Products, transposes and applications below are finite iterations, empty ones identities.

    Lift(problem)
        if no pairs:
            b,P,e = Strict(problem) with its other evidence
            q = refl(b sharpened) converted in the second endpoint by e
            return b,P,q with e and reflexive restriction data
        specialize the first remaining pair by j_r and j_r^+ using cut
        b0,P0,q0 = Lift(specialized problem)
        H = product over r of B
        b = apply to r the D lifting into H with branch transpose over r of b0
        F = product over r then extras of the path from sharpened b to h at sharpened B
        q = apply to r then extras the C1 lifting into F
            with branch transpose over specialized r then extras of q0
        return b,q with typings and the computation proofs below

The two-variable motives retain both $y$ and $p$. In the first lift the branch has type $H[j]$ by the D typing of $b_0$. Lifting computation followed by the successive application computations gives $b[j_r]\equiv b_0$. In the second the motive is

$$
F(y,p)=\Pi_r\Pi_{z:\Psi(y,p,r)} I_{B^s(y,p,r)}(b^s(y,p,r),h(y,p,r,z)).
$$

The first computation, sharpened and weakened, converts the branch's first endpoint. Its second endpoint is the cut source term itself. This justifies transposing $q_0$ into $F[j]$ including at higher levels. The same two computations give $q[j_r^+]\equiv q_0$. Cut each equation by the remaining constant list, then compose with the recursive equations. Raw associativity gives $i$ and $i^+$, including when later points depend on earlier pairs. Thus the output satisfies

$$
q:I_{B^s}(b^s,h),\qquad q[i^+]\equiv\mathrm{refl}(b^s[i^+]).
$$

The last common type conversion uses the retained bottom strict equation and the first computations. The recursion decreases the pair count. At the bottom the required signs hold, and the extra parses specialize. No sign requirement was imposed on either temporary motive. All evidence inside the branch survives by cut, including fixed base witnesses in their own scopes. This produces no strict equality of the generic endpoints and no new safety rule along an identity path.

For dependent projections use path action on the first projection, then compare transport of the second along that path with the second endpoint's projection. Construct the latter by lifting in the free second package and path with the first package fixed. At reflexivity the first path and transport compute, so reflexivity types as branch. Iterate on the tail. Likewise on a prescribed face both evaluations equal the prescribed coordinate for every input. By path induction on a free section endpoint and path, the evaluated path is connected to the constant path there, with a reflexive branch. A comparison requested as part of the original result must itself be included in the package. These constructions do not identify arbitrary parallel paths.

For the separate temporary-hypothesis case of X §4, a supplied center permits specialization, and a supplied contraction out of that center permits path action of the abstracted source on the contraction. Concatenate with the specialized comparison by lifting on the second path, with the first as branch. For a dependent target use transport and the path from the transported value to the new value, formed by lifting at a free endpoint with reflexive branch and then inserting the contraction. The D transport is required if a D result at that target is requested. Eliminate last first. An arbitrary contraction need not compute to reflexivity at its center. A source-only free endpoint and path with independent D target instead uses the second lifting above with its specialized comparison. These variants retain their extra premises and their respective weaker conclusions.

## 3. Reindexing, composition and reruns

Cut answer and comparison DAGs by a D list and a C1 list above its sharpening with fixed frame, retaining the comparison of the lists if needed. The latter may assign arbitrary well-typed terms to extras. On a declaration use the preceding list, on a binder lift it, on an observation lift it again for the value, on an overlap use the intersection, on a locked premise take the prefix or its fresh lift. In a moving generator cut the section and tuple before inserting into the observer. Even if the new tuple forces a patch, the evaluation still has its safety proof, and the cut transfer still identifies its target. In fixed descent the square of the domain projection with the base substitution commutes by replacement, so the cut equation ends at the weakening of the **cut base witness**. All agreements and comparisons cut with their endpoint typings. Induction on the proof with these lifted substitutions proves the assertion. A second cut agrees in judgment with the composite by raw associativity at each of these lists. The very proof choices can be retained by repeated cut. Recompute supports and costs on the resulting DAGs.

Strict comparison chains compose by transitivity. Path comparisons compose by the lifting for concatenation after aligning the middle endpoint. At a common constant restriction the reflexive-branch laws preserve converted reflexivity. For arbitrary substitutions one can always cut the full comparison. A restriction computation is available on maps factoring through the indicated constant list, with conversions for a supplied commuting square. In particular setting the endpoint to the base and inserting an arbitrary loop does not authorize the reflexivity equation on that loop.

For strict reruns on eligible problems the two D outputs agree by composing the source comparisons, then O §2 and D3, implemented by DEq. For changes of initial parameters retaining the suffix, specialization commutes by raw replacement. The bottom converted reflexivities compare by congruence at strictly equal endpoints. Induction back up the same order of lifting, using product, transpose, lifting and application congruence, compares both the D terms and the C1 path terms strictly. For general $v:W'\to W$ with a source lift, assume supplied comparison of the pulled problem and the new one and a commuting square $vi'\equiv iv_0$ with the corresponding square for extras. Let $b_1,q_1$ be the cuts and $b_2,q_2$ the rerun at $B',h'$. At $i'$ the strict argument gives equality of the D terms, and the paths are both converted reflexivities. Given a section of *any* display at $i'$, extend it by the first lifting in §2 recursively, using the given section at the bottom. This has strict restriction by the same computation. Apply it to the identity of the two D terms with converted reflexivity branch to obtain $d:I_{B'}(b_1,b_2)$. Use the C1 version including extras to obtain

$$
e:I_{I_{B'^s}(b_2^s,h')}(\mathrm{tr}_{x\mapsto I_{B'^s}(x,h')}(d^s,q_1),q_2).
$$

The branch exists by the computation of $d$ and both path restrictions. This argument also gives further extensions for formed comparison displays with supplied constant sections. It requires no strict rule for moving a dependent later argument through transposition.

## 4. Measured evidence

Implement the X §6 and K §9 inventories on the generated data. Use separate root sets for input, D answer, C1 comparison and optional retained internal runs. Include administrative roots such as the specialization lists and the equality proofs that type a motive. Keep generator proofs and base typings reachable. Record a rule histogram, shape tests and their guards, written and computed levels including formation premises, occurrences of signature symbols and lookups with binder origins. For a DAG count each reachable node once, and separately sum multiplicities by propagating each root's count to its premise edges in reverse dependency order, once per edge. For expanded cuts first execute insertion, then traverse. A retained list counts every entry. For each partition keep separate maxima for expressions and full derivations, with an empty accumulator below zero, and unions for supports. Count transient comparison and proof construction costs separately even when proofs are discarded. Charge all requested readings. These algorithms are exact by induction on the reachable trees, since each occurrence is either a root or reached on one premise edge of an occurrence. No upper bound on tracing time follows from the retained size.

For an open support keep every letter, shape and guard. Seed with free positions and symbols in the requested data and expanded open proofs, including annotations, lookup and result premises and every item of an explicitly retained interface. Ignore mere repetition of ambient validity for this smaller support. Close under the types and open formations of used declarations, entire symbol arities and their proofs, and built-in dependencies. Use prefix identities for positions and retain all bound variables at their binders. Iterate to a fixed point in the finite declaration set. Report separately the full validity inventory and the differences between the term, evidence, comparison and original input supports, aligning frame positions to symbols.

To check sufficiency renumber the retained declarations in order. Induct on each open proof. Lookup survives by closure. At a symbol every arity entry survives. The renaming restricts to prefixes and extends by the same bound variables at each premise. Replacement commutes with this deletion on retained expressions by induction, using the retained component at a variable and the lifted list under each binder. Shape tests are unchanged, and each overlap, agreement, transfer and fixed equation retains both typed ends. Thus each row rebuilds. First apply this reasoning to declaration proofs in order, then to the main proofs. Weakening to the union or original scope recovers the judgments. This accounting is sufficient and actual for these proofs, with no minimality claim. The maximum D level is zero for nonempty D data. Frame declarations already require one. For localization take the index bound at least the largest actual indexed level and the proof bound at least its successor and all interpreted proof levels. Recompute both after adding indices. These choices do not bound metatheoretic universes.

## 5. Search audit and synthesis boundary

| Earlier dependency | Replacement or retained input |
| --- | --- |
| X §2 global Find or paired search | Entirely bypassed by R. G's classical image is never inverted by choosing a representative |
| X §3 D normal representative, equation on a match, and completion of the Read subject | DNorm, DEq and Spell from the generated proof. Tables use finite closure, and Read uses only the certified normal tree |
| X §3 safety, simultaneous alternatives for fixed, invented witness typing including nested marks | Interpret the premise proofs. An introduction flag gives the needed procedure or base, an image flag returns the whole proof. Forced entries preserve semantic equality and permit different evidence |
| X §4 output safety and strict D equalities, X §5 rerun equalities | Safe with DEq transfer, or DEq at certified endpoints. Shape entries use chains. The two liftings and higher comparisons have supplied or constructed branches |
| Arbitrary argument realizations, choices in the frame and O extensions | Semantic quantification only. Finite calls receive programs. Frame and Dummy are generated from arities and parses |
| Source comparison, result and motive conversions | Direct structural equations or reviewed comparison at already checked typings. Supplied equality DAGs are verified as premises before any use |
| Extra hypotheses, base diagrams and semantic interpretations | Keep the given formations, polarity, arities, safety premises, specified comparison data and constant choices. External realizations and universality remain separate |

Proof provenance cannot be recovered from the unadorned tree alone. The same fixed transpose of a constant line with identity observer admits a line proof or a base proof with reflexivity. Both have identical subjects and normal trees. Even a line test on an observation can fail for a valid moving introduction, as in extraction-application. These facts do not prove undecidability of arbitrary witness inference. On the certified domain no new evidence inputs beyond X1 are needed.

For synthesis use a shared store of scoped requests, proof nodes and origin tables. K supplies the certified source judgments, Convert consumes two certified parallel endpoints, and extraction supplies the D verifier roots plus C1 verifier roots in that store. A received equality can be inserted after exact verification, with no conversion call to certify its own endpoints. If comparison is requested afresh, endpoint DAGs precede the comparison. Tokens are transient and excluded from the trusted interface. Formalization still needs the D syntax and verifier, sharpening, simulation and replay, the enriched interpretation and partial interpreter totality, both lifting recursions, finite data sharing and the inventory proofs in addition to the conversion obligations. This paper interface does not assert a Lean implementation.
