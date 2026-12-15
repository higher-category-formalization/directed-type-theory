---
type: research-note
title: "Theorem S continued. Producing and transporting the answer"
---

[C1 algorithms](../index.md) · [Integrated Theorem S, execution order and worked example](index.md) · Next → [synthesis-example](synthesis-example.md)

# Theorem S continued. Producing and transporting the answer

Continue the notation and section numbering of synthesis-calculus. The algorithmic proofs R and E are extraction-realizers and extraction-certificate respectively. DEq and Convert are the two specializations of compare in §3.

## 4. Joining the operations

Execute a finite acyclic request graph in dependency order. Validate each instance when its arguments become available. A reference can use a completed successful root of the specified kind. Treat a chain of dependent requests as stopped at the first failure of a required premise. One can keep other completed roots without claiming completion of the chain.

    extract(I)
        check signature, arities, D presentations and lists by local verification
        build frame and sharpen the proved D declarations and displays
        check extras, source data via supply, and all requested side proofs
        apply given presentation changes and validate X1 at the indicated lists
        dispatch standalone reflection, strict family or based package
        collect mark references and inventory, verify the returned manifest

    strict(B,p,optional safety proof t)
        require p at the weakened sharpening of B
        a = reading(C1,p)
        if root live:
            E = frame programs followed by Up families on negative variables
                followed by Dummy families on the extra parses
            v = Down(B,T(p,E))
            if t present: w = Safe(t,E)
        else:
            v = star converted at B by falsity
            if t present: w = safety of the line at zero
        n = reading(D,v)
        b,P,f = Spell(n,B)
        require subject(P) = Read(a.tree,frame,extras)
        if t present:
            w1 = transfer w by DEq(typing(w),P)
        r = weaken(sharpen(P))
        e = Convert(r,p) using a for the right reading
        return b,P,e, optional w1, with a,n,f and evidence links

Here $p$ is the **original** certified typing at the indicated presentation, including any conversions. $v$ is a D typing, $P$ the typing of $b$, and $f$ includes the equation from the normal representative in $n$ to $b$. Compose with the equation in $n$ when comparing $v$ to $b$. The safety option requires $B=D$ with converted inputs. In the dead case the line has the empty-scope-independent expression zero in the directed block. For an admissible displayed change first use the given conversions to reach the actual requested presentation. Source readings need not be evaluated before T, but keeping this order makes it explicit that the interpreter can still access $p$.

**Strict join lemma.** Every internal comparison above succeeds at certified parallel inputs. The interpreter of R §§4–6 applies at the live identity since the frame precedes the negative variables and the extras are last. Its input at conversion is the underlying typing premise. The equality premise has already been verified and identifies the interpreted structures including their token sets. In particular the procedure for an erased application argument is the family from its proof under future environments. Calling it does not attempt to invert its normal form. At a moving evaluation the value procedure gives the interpreted element and a separate procedure gives a generator record with typing. At a fixed introduction using descent there is a base record before tuple extension. For a generic positive section the generated body gives an inserted observer typing. Comparing the generator to that observation, or the observation to the pulled base, therefore has both endpoints. The interpreted conditions imply equality of their weakened sharpenings. Reflection by O §2 and D3 gives D equality, so DEq succeeds. The same argument applies to each agreement, to a positive path's two endpoints and to display conversions for image tokens. A whole image can pass through with its proof. A dead domain uses the typed point by falsity, with line transfer when needed. R thus gives $v$ at $B$ with source class that of $p$, independently of any final source tree match. At a dead root these assertions follow from falsity at the given endpoints.

Replaying and spelling in D preserve the class. To see what happens to marks, write $o,o'$ for the two inserted observations after transport to common scopes. Given $g\equiv o$ from the generator chain and $o\equiv o'$ by observer congruence and functionality, compose to $g\equiv o'$. Given $o\equiv d[\pi]$, compose instead with the inverse observer comparison to obtain $o'\equiv d[\pi]$. The domain projection is $\pi$. This retains the base typing outside the domain. Patch intersections and agreements transport by composing the restricted field equations on each side. At the end the separately requested safety record has the same class as $b$ by R and spelling, giving the indicated DEq by reflection. These arguments retain the choices of the relevant proof transformations without promising to reproduce every source witness in the diagram language.

By D3 a normal diagram sharpens, after normalization of inserted labels, to a tree with the corresponding neutral frame spines. Weakening by extras preserves these positions injectively and preserves forcing. Since $v$ and $p$ agree after sharpening and weakening, N Theorem 8.2 identifies this tree with $a$. Read drops just the frame and extra positions as specified by X3, processing local binders and full frame spines. In both Read and Spell take projections, zero and one in order, then rounds of ordered pairs under meet then join, retaining the first new Boolean table, and choose the first admitted representative of each expression class. There are at most $2^{2^k}$ tables in dimension $k$. Pattern leaves use the extension base. Dead slots use unit or the point. Hence the spelling test holds literally by induction on the retained tree, including under both motive binders. The final comparison has $r,p$ at the same formed type. Sharpening and weakening the two D equations and using the class assertion for $v$ proves that Convert must give Same. The executable evidence comes from §3. There is no search for a proof at the output of Read.

For **successive coordinates** maintain the comparison of the weakened sharpened accumulated D list to the given source list. The supplied initial comparison starts the induction. Cut the next D formation by the first list. Its encoding is the corresponding cut of the encoding. Apply C2a Lemma 4.1 to the prefix comparison to convert the next source coordinate and any accompanying proof. The parse survives insertion because only indices change. Run strict, then append its comparison. Shape components use equality on chains. For a strict equation $h_1\equiv h_2$ compose $e_1$, this given equation and the inverse of $e_2$ at the common converted type. D3 and weakening reflection imply equality of the two certified D endpoints and DEq gives its proof. Standalone reflection starts with the equation on the two encoded D endpoints, using this same last step for displays, terms and successive list entries. This works without constructing an environment of negative variables for those endpoints. Extract a supplied sum as a whole. Projection followed by pairing would require an extra equality to that sum.

For a **based package** implement the following. Let $r$ denote the entire D suffix after the first remaining pair, including both entries of later pairs. Write $j$ for insertion of $a,\rho_a$ there, $j_r$ for its extension keeping the specialized suffix, and $j_r^+$ for its lift keeping specialized extras.

    lift(I)
        if no pair:
            b,P,e = strict(B,p)
            q = refl of the weakened sharpening of b, converted by e
            return b,P,q with e and the identity restriction proofs
        form j, j_r, j_r^+ by successive typed insertions
        b0,P0,q0 = lift(cut problem by j_r,j_r^+)
        H = product over r of B
        b = apply to r the D lifting in H of the transpose over r of b0
        F = product over r then extras of the identity from hat(b) to h at hat(B)
        q = apply to r then extras the source lifting in F
            of the transpose over specialized r then extras of q0
        append both branch computations and their composites at the constant
        return b,P,q with those proofs and the recursive records

All products and applications include their computed labels. The D branch is at $H[j]$ by transposition. Lifting computation followed by application computation at each suffix entry gives $b[j_r]\equiv b_0$. Sharpen and weaken that equation. It converts the first endpoint for $q_0$, whose second endpoint is literally the specialized $h$. Thus the second branch has type $F[j]$ even with dependent extras. The same sequence of computations gives $q[j_r^+]\equiv q_0$. Compose after cutting at the remaining constant. Associativity identifies the composite lists with $i,i^+$ since each later retained variable had its successively substituted type. Induction down to the strict case gives both claimed equations, with the converted reflexivity in §1. No temporary product motive is subjected to the strict sign test. No equality of $b$ and $h$ in the generic based scope was used. The separate center and contraction variants of X §4 retain E §2's extra hypotheses and weaker restriction conclusions.

## 5. Restriction and comparison of results

Distinguish three operations on a successful certificate.

**Cut proofs.** Given checked D and source lists over the same frame change, fixing frame variables, require that the source list lies over the sharpened D list, with an explicit prefix comparison if needed. Source extra entries can be arbitrary well-typed instances. Cut the proof roots, including comparisons, and convert by that prefix comparison. For a single-language root just its own list suffices. Traverse each open derivation with the current list, returning a component proof at lookup. Lift under declarations, twice for a motive, retain new coordinates under the domain guard, tighten on each patch and intersection, extend by the value under an observer, and use the correct prefix and fresh lift for an opening. Use the indicated arity on symbol pulls. The replacement theorem gives the new scope and types by induction on these rows. In the moving case cut the section and tuple before inserting in the observer. For fixed descent with base map $k$ and domain lift $k'$ the new equation has right side

$$
(d[\pi])[k'] = d[\pi k'] = d[k\pi'] = (d[k])[\pi'] .
$$

Indeed both middle lists keep precisely the old base entries acted on by $k$. This proves that descent is still from the base even without a tuple selecting a point. The same induction with two lists proves agreement in judgment with the composite cut. Retain the original inputs as provenance and rebuild the evidence index on the new proofs.

**Refresh readings.** For a reading with equality $u\equiv n$, cut both typings and that equality. Run reading again, either on $u[k]$ or on $n[k]$ with the cut equation prefixed. These are normal representatives in the same class and have identical trees by uniqueness, in either language. For the operational priority of a fresh evaluation use the original raw suspension with composite list. If $J(s,r)$ lists the forced positions for a tuple after substitution $s$, then

$$
J(s,r)\subseteq J(sk,r[k]),\qquad h_j(s,r)k=h_j(sk,r[k])
$$

for each old forced insertion $h_j$. A chain maps to a weak chain, deleting repetitions preserves the atomic tests, and substitution evaluates expressions on that image. The insertion equality holds on the old entries by composition and on the added tuple by replacement. A newly forced position can displace a later one. Cutting the supplied overlap then compares both values. With no previous force the whole surrounding elimination must be reconsidered, including an opening or decoding above it. A dead stack stays dead. A live base keeps even the pattern of a dead field. A restricted generator can now have a boundary value as its normal observation and still has its cut moving proof. Thus refresh can change the tree without losing the generator or the fixed witness. Never transport an Apart verdict as inequality along an arbitrary list. Even two variables can acquire the same image. A new comparison uses the two refreshed readings.

**Rerun extraction.** Cut conclusions need no sign parse. A fresh run does, including eligibility at the new constant. On strict eligible pulls with supplied source identifications compose the cut and new comparisons at the new source term and reflect by O §2 and D3. DEq witnesses the result. This proves the compatibility of the two strict spellings up to equality without literal stability of table choices. For changes of initial parameters retaining the suffix, specialization commutes by replacement. At the bottom use this equality and reflexivity congruence. Induct back by product, transpose, lifting and application congruence in the same order to compare both the D terms and the source path terms strictly.

More generally let $v,v^+$ relate eligible requests with identified displays and sources and a given square $vi'\equiv iv_0$ and its version with extras. Write $b_1,q_1$ for the pulled outputs and $b_2,q_2$ for the rerun, after the corresponding conversions. The square gives strict agreement of the D terms at $i'$ by the bottom strict argument. Both paths there compute to converted reflexivities. The first lifting of §4 alone extends a given section at the constant for any formed display, by the same recursion and computation, including extras in the source version. Extend converted reflexivity to $d:I_{B'}(b_1,b_2)$ in D, then use the source version at

$$
I_{I_{\hat B'}(\hat b_2,h')}(\mathrm{tr}_{x\mapsto I_{\hat B'}(x,h')}(\hat d,q_1),q_2).
$$

The constant section exists since transport along the computed reflexivity reduces and the two paths have the stated restrictions. This constructs the comparison with explicit computations as in E §3. For arbitrary maps only the cut path is automatic. The restriction law pulls back on factorizations through the constant, with the given list equations. A loop based at $a$ need not be reflexivity.

## 6. Termination, coverage, errors and accounting

The order in §3 precedes the following stages. This is a dependency order of proofs of termination, allowing calls to earlier total operations at any later stage.

1. Validate finite presentations and supplied proof roots. For Written use K after §3. Presentation checks use finite tree operations, proof insertion, sharpening and comparison on certified inputs. At dependent positions use the already validated prefix.
2. Define the partial interpreter of R before the semantic predicates on its calls. Its primitive proof computations use the earlier D operations. R §§3–5 prove by proof induction in adequate environments that T and Safe terminate on the indicated inputs. For example a lambda supplies a delayed computation adequate on every further arrow and argument family by the body induction hypothesis. Application passes a family adequate by the argument induction hypothesis. This justifies invoking a closure even when its code is larger than the current field. The sign induction constructs the initial families and reads the answer. For a negative product the semantic array exists on all realized arguments by the smaller semantic positive claim and uniqueness. Its executing procedure only consumes arguments with programs. No program is chosen for an arbitrary semantic argument. For a plain extra the semantic extension includes every newly forced face, whereas Dummy recurses just on its parse. Hence the composite invocation in strict has a finite deterministic execution. Least successful execution height decreases along executed children. There is no proposed recursion on the size of dynamically substituted terms.
3. Spelling and tree walks terminate by finite table closure and field descent. All forced successes follow from §4. Strict list iteration decreases remaining length. Each based call consumes one pair, with finite products over the remaining suffix on return. Rerun comparisons use two earlier runs and finite extension recursions. Cut, verification and inventory have structural or finite graph orders. Finally induction on remaining requests proves termination of the whole composite. A stack machine can interpret the two partial computations directly or retry increasing clocks on the same deterministic input.

Soundness for generated proofs follows from the endpoint and join lemmas, the lifting and cut calculations and the verification lemma. For coverage, every explicit proof can be ordered by premises and imported. K §6 projects respecting instructions from a derivation, following transfers to their actual generators. It also proves acceptance for every respecting decoration by §3. Thus K covers the stated annotated problem even on malformed inputs and supplies every needed kind of source proof, with Given available to preserve a particular derivation. For any X1 instance use its supplied evidence. Sign and extra parses survive the substitutions in §4. The join lemma covers every strict bottom and coordinate and the standalone reflection argument requires no signs. Pair induction covers every based instance. Local checks accept the resulting rows and spelling records by the same calculations. This proves Theorem S including compatibility with X1's other algorithm on map classes by strict reflection at the bottom and congruence back up the fixed lifting order.

Invalid includes malformed known data, cycles, missing premises, wrong instructions, nonparallel endpoints and a failed required parse on a purported X1 instance. K rejection concerns just the request and its choices. A valid comparison with different trees completes with Apart. Unsupported includes foreign rules and requests for arbitrary missing evidence from an undecorated term. Exhausted indicates an interrupted computation, including allocation, expansion, chain testing, arithmetic or verification. Fault indicates an impossible internal branch after premise checks, such as a negative mandatory final comparison. None of those last three outcomes proves inequivalence or failure of a different presentation. An interruption during verification gives no certification of the interrupted result.

Use exact scope, language, signature, sort and raw subject as the computational trace key, or the full suspension including its list. For proof replay add the judgment and proof identity. For K retain the written choices and origins. For cuts include the lists and their proofs. Never merge two interpreter environments on the basis of the tree of an argument. One implementation uses no interpreter cache. Only completed records are shared, with collision checks. Induction on insertion order replaces every hit by the same finite computation or certified proof at its literal input. Evidence sharing thus preserves the occurrence correspondence.

For each root set mark reachable nodes. Count each once, then propagate root multiplicities toward premises in reverse order, adding once per reference including repetitions. The recurrence counts each expanded occurrence by its unique incoming edge or root occurrence. Keep levels of expressions and full proofs separately, including intermediate result formations and every imported equation. Record rules, letters, guarded shape tests, lookup origins, symbols, mark choices and actual levels. Execute substitutions before measuring their expanded results and charge every explicitly retained list. For open support omit mere repetition of ambient validity, retain every shape and letter, and close free uses under declaration types and open formations, symbol arities and built-ins. Include every explicitly requested interface position. The finite closure suffices by the deletion induction of E §4. On a shared node each occurrence has the same scope and origins, so union and maximum over reachable nodes equal the unfolded values. For a combined support first align symbols with the frame and rename through the recorded prefix maps. Keep full validity, retained intermediate proofs and transient work separately. There is no minimality or small complexity claim.

## 7. Changes relative to K and X, and Lean obligations

| Baseline | Composite |
| --- | --- |
| K §§1–6,9 and N §9 | Keep K syntax, instructions, return judgments, exact levels, list and leg tests and accounting. Replace both comparison calls and normalization by §3. Keep N's grammar and local verifier. K §7's finite elaboration procedures can use the same calls on their stated domains |
| X §§1–2 | Keep validation, signs, extra grammar and presentations. Bypass both whole-proof searches, using R on actual derivations |
| X §3 | Retain Read and its choice convention. Use D traces, replay, spelling and interpreted proof data in place of normal-proof enumeration, positive equation search and completion at an unproved subject |
| X §§4–6 | Keep dependent assembly, two liftings, reindexing and costs. Generate safety and comparisons by the checked proof operations and DEq. Keep witness and equality inputs, frame and constant squares explicitly |

Outstanding Lean work includes the following.

* Define indexed scopes, finite syntax and backward references for both languages. Prove row verifier soundness and completeness, chain correctness, open substitution and functionality, with sharpening, coverage of origins and the instruction check.
* Define trace and interpreter transition relations and their clocks. Formalize the decorated normalization argument and normal uniqueness, the D simulation, exposure, alignment, assembly and both verdicts. Supply universe and quotient constructions for the semantic proofs or independent accessibility proofs adequate for the same claims.
* Formalize the relative token predicates, code extension, proof and sign inductions, spelling agreement and typed calls to DEq. Prove K's occurrence induction, strict list induction, pair recursion, restriction laws and comparison of reruns.
* Implement the indexed manifest verifier, including matching a request to a result, separate positive and difference soundness, the acyclic composition lemma, accounting and memoization refinement, and the relation of bounded runs to the unbounded algorithms. Test on the joint instance of synthesis-example. These are open formalization tasks.
