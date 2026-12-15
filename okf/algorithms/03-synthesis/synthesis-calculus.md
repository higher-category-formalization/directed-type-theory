---
type: research-note
title: "Certified checking, conversion and extraction in one finite store"
---

[C1 algorithms](../index.md) · [Integrated Theorem S, execution order and worked example](index.md) · Next → [synthesis-execution](synthesis-execution.md)

**Key chapters**  [synthesis-execution](synthesis-execution.md) · [synthesis-example](synthesis-example.md) · [conversion-machine](../01-conversion/conversion-machine.md) · [conversion-totality](../01-conversion/conversion-totality.md) · [conversion-interface](../01-conversion/conversion-interface.md) · [extraction-basis](../02-extraction/extraction-basis.md) · [extraction-realizers](../02-extraction/extraction-realizers.md) · [extraction-certificate](../02-extraction/extraction-certificate.md) · [extraction-application](../02-extraction/extraction-application.md)

# Certified checking, conversion and extraction in one finite store

## 1. Statement and domains

**Theorem S.** Under the size assumptions in synthesis-evidence §3, on frozen C1 there is a terminating unbounded implementation of the following operations, with a common, separately checkable positive output. One may compose finitely many operations by using earlier results at their proved judgments. A comparison of certified parallel inputs in either language returns equality with its derivation exactly on equal inputs and otherwise returns a checkable difference of readings. The K core accepts exactly the solvable decorated requests. On all the certified inputs of X1 the composite returns the specified diagram deduction and comparison, with the strict subject of X3 at each strict call and the X4 order of lifting. It includes the requested strict equation and safety proofs, evidence for retained marked introductions, the computations at the simultaneous constant and the actual inventories. It enumerates no candidate equality or auxiliary witness proofs. A successful verifier run alone suffices for the claimed positive judgments. Totality, coverage and the meaning of a negative comparison use the component theorems.

Here and below K and X denote the original checking and effective texts. D denotes the diagram language and also, in expressions, the distinguished directed display. Write $\hat b$ for the sharpening $b^s$ weakened past the current extra telescope, and similarly for displays and lists with the relevant projection understood. All scopes and lists have validity data.

* K takes any finite fully annotated C1 request as in §§1–6, including stacks, lists, maps and the recursive choices of line, moving generator or permitted fixed base. It can fail on the written choices. The alternative proof port takes a whole explicit derivation for an exact judgment. No positivity applies to either port. Certified readback takes a formation at a specified level or a typing at a formed type, in any valid scope of the indicated language. Do not compare across languages.
* For X fix a single flat or directed root, a finite ordered D signature with proved arities over earlier symbols at empty shapes, a proved D telescope $W$, a display $B$ with proof and the fixed D §3 frame. Each symbol has a frame variable returning $U_0$ after its sharpened arity. Supply a source proof $h:\hat B$ over $W^s.\Psi$, including any presentation conversions, directly or by successful K. Extras last have O §1 parses, namely universes, products with formed arbitrary domain and admissible body, sums with both fields admissible, a lock with admissible child or plain section with admissible body. Keep arbitrary legal index and patch proofs. A converted presentation comes with its displayed parse and proofs of the changes.
* In the strict case require negative declarations and positive result. Atoms have both signs, paths are positive over any formed carrier, products reverse the sign in the domain, sums and sections keep the sign in their fields or body. Check every index. Allow positive successive coordinates over a given D list with source comparisons for the starting entries, specified shape components, strict equations and safety at $D$ with the corresponding source evidence. For standalone reflection take proved parallel D data with a C1 equation of their weakened sharpenings. Signs are unnecessary there.
* In the based case mark free pairs $y:A,p:I_A(a,y)$ with carrier and point over the preceding prefix, allowing ordinary declarations between and after pairs. Substitute $(a,\rho_a)$ successively, using the earlier substitutions. Test surviving ordinary declarations and result for the same signs at this constant list $i:X_0\to W$. Its lift $i^+$ retains the specialized extras. A dependent package including any comparison to preserve is given as one iterated sum. Its prescribed boundaries remain in the display.

The output $P$ proves $b:B$ in D. For strict requests return $e:\hat b\equiv h:\hat B$. For based requests return the following source term and computation, with the D branch computation and bottom strict comparison as separate roots.

$$
q:I_{\hat B}(\hat b,h),\qquad q[i^+]\equiv\mathrm{refl}(\hat b[i^+]).
$$

The displayed common type on restriction uses the endpoint conversions. A comparison in a path display entails neither a generic strict equation nor safety transport by the strict transfer rule.

## 2. Finite records and independent checking

Here are dependent data signatures in pseudocode. Parameters after a type name index that record. A handle is a position in an immutable, extensible array. A link contains the expected index as well as the position, checked against the referenced conclusion. References from a proof are to earlier proofs. Syntax and scope tables are separately acyclic. Equality of written data means literal equality with local positions for bound names.

    Lang      = C1 | Diagram(signature)
    Scope     = root mode, exact letters, block shapes, guards, telescope prefixes
    J         = validity | shape test | list | formation(level,subject)
              | typing(subject,type) | safety(subject) | equation(kind,left,right)
    Kind      = types(level) | terms(commonType)
    Proof L X J = rule, parameters, links to all explicit premises
    Cert L X J  = valid scope link, checked proof link at L X J
    End L X K u = Cert for u at kind K, with result formation for a term
    Pair L X K  = two End at X,K
    Reading p   = tree, End for representative, equation from subject(p) to it
    Verdict p r = Same(equation at the requested ends)
                | Apart(Reading p, Reading r, first mismatch position)
    Source J    = Given(J,proof) | Written(K request, expected J)
    Request     = Import | CheckK | Normalize | Compare | Extract(X data)
                | Cut(roots,lists) | CompareRuns(inputs,squares)
    Reply       = checked roots of the requested kinds and manifest
    Outcome a   = Done(a) | Invalid(reason) | Unsupported(kind)
                | Exhausted(counter) | Fault(invariant)

List comparison is a sequence of shape and converted coordinate comparisons in prefix order. A map or other derived judgment expands to its constituent requests. Proof links for a comparison include the two endpoint proofs even for a computation or local falsity. A derived instruction, such as substituting equal lists, has an expansion into the permitted rows before checking. In the diagram language one may check D §2's explicit substitution of equals rule itself. The statement of a supplied equation is checked including orientation, scope, literal labels and level or common type. To change it use explicit symmetry, conversions or structural operations. A reference to an equality does not repair a missing endpoint.

The manifest indexes the following data without adding any inference rule.

1. Original input forest, source of each imported proof, expanded occurrences of written requests, table of frame variables and signature arities, presentations, signs, extra parses, pair and suffix order, result packaging, restriction and specialization lists.
2. Roots for reconstructed K judgments and the occurrence correspondence for instructions. Store row results before terminal conversion, coercion origins, forced indices and their equations when requested. Store comparison roots as used, retaining readings for normalization, differences and strict spelling checks.
3. Diagram answers with formations and all extra requested proofs. An evidence index by **proof occurrence** lists ordered patches, both restrictions at every overlap, agreements, inserted observer and, for each marked introduction, the safety chain ending in a typed generator or the fixed base typing and equality over the whole domain. Include inner marks in evidence proofs. A shared proof can be indexed once with references from all its uses. A variable at a fixed label has no such introduction.
4. Comparison forest including both languages' endpoint derivations, sharpenings with the frame fixed, weakenings, strict spelling data, motives, branches and computations. For based generation retain stage records for the two liftings. A cut judgment has its own tag, parents and substituted endpoints. It need not have the spelling of a fresh extraction.
5. Inventories by root set, including original, K, answer, comparison and requested intermediate data separately. The accounting table does not contribute recursively to its own inventory.

A separately executable checker can have this interface.

    verify(request,store,manifest)
        parse and check dependency order, scope tables and origins
        for each proof in order:
            check the rule with exact earlier premises and recomputed side conditions
        match requested judgments, written occurrences and supplied proofs
        check lists, frame translation, X parses and all evidence references
        check reading, verdict, strict and lifting records where claimed
        recompute support and levels on the indicated roots and compare
        return checked roots

More precisely use open trees and separate ambient validity as in structural §1. Prefix validity uses earlier declarations, each with its own formation. For a binder check the formation before the open child judgment in the extended scope. This avoids making ambient validity depend on a row that itself needs that validity. Scope and row checks use C2a §§1–2 and D §2, finite replacement, natural level arithmetic and chain tests. In dimension $k$ take all nonempty strict Boolean chains of length at most $k+1$, evaluating inequalities on the entire chain before combining their truth values. Check each block, including a parent used by an opening. Check actual repeated parameters and the chosen patch index for a computation. Even in dead scopes require the two typed ends.

For Written, follow the stored correspondence down the written fields as in K §1. Strip terminal conversions and check each prescribed row, scope and actual subject, allowing the repeated result proofs K leaves free. At safety follow the transfer chain and check the selected generator with the specified section, tuple and label or line, recursively checking their written fields. For a fixed base check the named witness in its base and the equation to its weakening. For map requests recompute the ordered subsequence and strength tests and the prescribed map constructions. For Given match the supplied derivation including its premise choices up to unfolding and names. Matching proofs can be done by induction on pairs of nodes. Validate every claimed occurrence even if its erasure is shared. This checks satisfaction of the input choices without requiring that every proof of an equal expression use them.

For a reading check the endpoint equation, normal grammar on the typed representative and literal encoding of its tree. At a neutral evaluation test nonforcing. Keep the up exception, and the ordered patterns at a live base even on impossible domains. For Apart compare the two recomputed trees in stored order, checking the first differing constructor, parameter, arity or descendant. For Same an endpoint proof suffices. At a strict extraction check the source reading and the equality of X3 Read of its tree with the claimed D subject. Check the corresponding D normal data and spelling with the same table order, and the final proof and comparison. A provenance record for Spell can include the intermediate D typing, reading and spelling equation. Test these links at their endpoints. For a based result check the actual specialized data, the bottom strict record, the literal two lifting templates of §4 assembled from their branches, and all displayed equations. Recompute cuts of subjects and lists for a cut request, checking their proofs. If a particular proof transformation is claimed, expand that structural transformation and compare its unfolding. None of these tests executes conversion, the relative interpreter or K synthesis.

**Verification lemma.** In array order each successful rule check extends the already derivable judgments by one instance of a frozen rule. The scope order just described supplies validity for open roots. Conversely each finite explicit derivation passes when placed in premise order, by induction on that derivation. Matching an instruction at a marked row proves precisely its required alternative since the chain and its endpoint typings have passed. Descent on written occurrences then gives a respecting solution. Matching requested outputs proves the indicated derivations are for these inputs. The normal grammar check and the two reading equations give the meaning of Apart by N Theorem 8.2 or the D comparison theorem of extraction-basis §2. This is a metatheoretic difference certificate. A positive kernel need not trust either uniqueness proof. Verification certifies judgments, stated spelling and explicit dependencies. It makes no claim that an untrusted producer executed a particular internal trace.

## 3. Operations and the lower part of the dependency order

Use the following subroutines, with the detailed clauses of the approved algorithms. Every operation returning proofs appends the proved rows and returns their handles. In pseudocode a failed required input test propagates to the caller. A forced success justified in the proof below is an internal assertion.

    supply(Given(J,p))
        verify p against J and retain p
    supply(Written(w,J))
        run K on w using compare(C1) below
        match the returned proof at J and keep its occurrence correspondence

    reading(L,p)
        require checked End p
        tr = runL(scope(p), subject(p))
        return replayL(tr,p)
    compare(L,p,r)
        require Pair(p,r)
        a = reading(L,p)
        b = reading(L,r)
        if trees differ: return Apart(a,b,firstDifference(a,b))
        f = assembleL(a.representative,b.representative,a.tree)
        return Same(compose(a.eq,f,inverse(b.eq)))

For C1 use conversion-machine §§2–5. Force raw suspensions at the current list. Enter a lambda with the raw argument and use the fresh child body at opening along the local projection. In evaluation use the first forced prescription before section beta, computing the whole ordered list. Read all label fields at their proper scopes. Keep a separate raw exposure for alignment, even for an up whose reading cancels down. Decode a quotation by its type record, leaving neutral decoding stuck. For D use extraction-basis §2, retaining symbol arguments in order, omitting code, shift and modal calls. Both replays use previously read field comparisons to align labels and construct equations. They use the conversion chain to the asserted type, including supplied equations, by generation. They never ask the checker to find that chain.

**Endpoint lemma.** All comparisons in K after this replacement have their required inputs. Indeed, validate the stack in prefix order. In At the expectation has its formation before synthesis, which returns the row formation prior to type comparison. Apply the resulting type equation before any term comparison. For an application the expected argument is a product field and the result formation is a cut. For the second projection build the first projection before cutting. For a lifting form the two-variable motive, insert the base and reflexivity for the branch and then the actual endpoint and path for the result. For an opening check the argument in the parent and annotation in its fresh child. In a list the certified earlier entries suffice to cut the next formation. On comparing lists convert the right entry to the left instance using the two formations and prefix functionality. For overlaps restrict both already checked prescriptions to the intersection, and for agreement restrict the body. In a marked case insert the checked body in the observer. The moving choice first checks its section and domain and constructs the evaluation, then inserts both tuple and evaluation into the observer. Its safety rule now gives a typed generator. The fixed base is typed before weakening. Consequently each comparison precedes the very row that needs it. All other calls are on written fields with proved expectations or standalone formed endpoints, as in K Lemma 6.1.

For given evidence the verifier already has the two ends and every conversion premise by earlier links. In particular it can verify an equation between terms whose typings themselves use equations. Only proper premise links are followed. Such an equation can supply a presentation change, a safety transfer, an endpoint comparison or a list comparison without recomputing equality. If a separate comparison is requested on its ends the typings suffice. Neither a request for equality nor a future output is accepted as a premise. This also applies when the source proof contains a K-generated equality at an intermediate level.

**Order proof through K.** First fix local verifiers, structural proof operations and sharpening. Structural recursion on open proofs with smaller premises, lifted lists and the stage induction of C2a Lemma 4.1 suffice. Next use the finite trace theorem of conversion-totality §§1–5. On a certified call the least successful deterministic trace height decreases at each demanded child, including a new call after raw insertion. Replay descends that trace, and normal comparison descends the stored fields. N §8 ensures the label tests succeed and establishes necessity of tree equality. D terminates by pruning a trace on a sharpened input, whose proof was obtained structurally. The inserted frame spine is neutral and its labels can be dropped, and since sharpening commutes with insertion each selected extra call has a strictly smaller witness trace. No D equality procedure was needed to get this bound. In both languages matching trees suffice by assembly and the two reading equations. The endpoint lemma now lets K use just the C1 result. Its order is size of expanded written input including instructions, with synthesis below At on the same occurrence and finite local loops. Inlined generator evaluation checks proper fields. No recursive check on a cut expression is added. K Lemma 6.2 therefore applies with identical success conditions and the required equations in the same orientations.
