---
type: research-note
title: "K. Checking and elaborating directed judgments"
---

[Phase III](../index.md) · [Core checking and elaboration (S II.4)](index.md) · Next → [checking-evidence](checking-evidence.md)

# K. Checking and elaborating directed judgments

## 1. Decision problem

Use C1 on 8c97f8ab716bc372, the premise convention of structural §1 and the exhaustive rows of C2a §1. Use the foundations of Theorem N §1, classical sets with arbitrarily long finite segments of nested infinite Grothendieck universes and collecting room above. The procedure works with finite strings and unbounded natural numbers. There is no input promise of typing or even scope.

**Theorem K.** On finite annotated inputs the procedures of §§2–5 terminate. They accept precisely the declaratively valid annotated requests. They construct C1 derivations on acceptance, including a formed row type for each synthesized term. Every derivable C1 judgment has an accepted decoration with the same subject, scopes and judgment. For terms, any other derivable type agrees with the synthesized one. This includes derivations using conversions at higher intermediate levels. Section 7 proves separate inference and elaboration results. Section 8 works examples.

An input specifies a validity, shape, substitution, formation, typing, safety or equality request of judgments C1. Also allow requests to return the level of a type or the type of a term, to compare lists as in C2a Lemma 4.1 or to validate the maps of structural §7. Use finite constructor trees as in C2a §1 with all formation parameters, including levels, domain and family, motive, problem labels and letters. A label such as a product on an application has the fields of that very constructor. An arbitrary convertible type in place of those fields is outside the grammar. The function *can* have an arbitrary synthesized type. Type annotations and other stored expressions are themselves inputs at every occurrence. A request for a term equation includes its common type. Use positions up to fresh naming. Check constructors, sorts, arities, natural numerals, list lengths, discrete choices and binding syntax. Unfold acyclic sharing in order, rejecting cyclic and missing references. Recheck each use in its own scope. Brackets abbreviate finite simultaneous replacement by structural §2. In the core take the expanded input. If a script asks to certify intermediate environments or declarations as well, include those requests explicitly, even if expansion discards an entry.

**Evidence choices.** A marked abstraction carries a separate instruction to certify its observation on the whole domain. A safety request carries the same safety instruction. Use one of the following.

1. Line with expression $r$.
2. Moving with a fully annotated problem $E$, section $s$ and tuple $r$ in the scope of the observation.
3. For the fixed abstraction only, base with $d$ in its base scope.

All written terms, also inside instructions, carry choices recursively. A safety instruction means to use the indicated generator up to equality. A base instruction means to use that particular witness up to equality of its weakening with the observation. These are restrictions on the **derivation** requested. They are absent from object syntax, replacement, conversion and congruence. A supplied full proof can also be verified directly by N §9's local verifier with literal conclusion check. When certifying a particular proof retain it. The reconstruction problem omits all equality proofs, synthesized results, repetitions of premise proofs and intermediate safety transfers.

Precisely, a declarative solution respecting instructions consists of valid ambient stacks and the C2a rows on the written occurrences, allowing final conversions, using each instruction for the corresponding premise as just explained. Only written fields constrain the subderivations. For example a repeated result formation in an application may use any proof of the required instance. For a substitution this convention applies to its components and both stacks. Additional equations needed for a row or an instruction may have arbitrary C1 derivations. Different occurrences of the same expression may have different instructions. A malformed instruction fails the decorated request. Theorem K does not equate its failure with nonexistence of a different decoration. The last existence assertion about decorated inputs will follow by projection from finite derivations, without any search for unspecified moving generators.

## 2. Certified operations and dispatch

Use $X,Y$ for checked stacks, $T_n$ for formation at level $n$, $I$ for identity type and $L$ for Lift. Values passed between procedures include their actual scopes, syntax, levels and proofs. In particular a formed type carries its formation, a typed term its typing and formed type. Take components of a formed constructor by its formation premises. Use generation to expose these premises also on proofs received from other sources. Output exactly the written subject after erasing evidence choices. No normalization changes this subject.

Use the following finite operations. A failed requirement returns failure to the calling procedure, except in §7 where it discards only that candidate.

* Extend by a formed type with fresh variable, take a prefix, append a fresh permitted lock, adjoin fresh coordinates with a scoped guard, or restrict by a scoped formula. Store validity on each change using structural §§1,3. Weaken along the indicated projection by that proof. Obtain the identity, a projection and lookup with weakened declaration formation from the same construction.
* Write Cut for the structural §4 transformation of a proof along a certified list. In particular Insert appends a checked term at the instance of the next declaration, starting over an identity or a given list. Tuple insertion appends shape expressions to the local shape identity retaining the term variables, after checking the resulting guard. These yield lists to the term extension or domain in question. Restrict similarly to a patch when forced. For a motive append entries successively to the same list. Cut once the list is ready. Internally the transformation takes smaller premises first, lifts the current list at their binders, truncates and takes empty lifts at openings, and rebuilds the same rule, returning the entry proof at lookup. Structural §§2–4 justify the exact result expressions. This is a finite proof operation even if copying produces a much larger conclusion.
* Build a row directly on certified premises, including the constructed result formation, by adding its proof node. This operation makes no recursive call to the checker. A reference below to constructing a new type from checked fields means to use this operation on its formation row.

The following are the only primitive comparison calls in the checker. The argument of each comparison is a pair of proofs with subjects. Require the indicated common scope and, for terms, literally the same type after conversion, up to names. Use N §9 with the indicated judgment.

    EqualTypes(X,A,B)
        require level(A) = level(B)
        return Convert(X,A,B,type at level(A)) with proof or fail

    EqualTerms(X,u,v,A)
        require both supplied typings at A
        return Convert(X,u,v,term at A) with proof or fail

    At(X,t,A)                         # A already formed
        (u,B) = Synth(X,t)
        e = EqualTypes(X,B,A)
        return term conversion of u by e with formation A

Here and below a successful equality call returns an equation in the displayed order. To spell out Convert, on each certified endpoint enumerate strings by length and lexicographic order in a finite alphabet. Keep only complete locally verified equality proofs from this endpoint in this judgment whose right endpoint passes the normal representative test of N §§1,9. Stop at the first for each. Compare the two normal trees. If different fail, otherwise assemble their representative comparison by N Lemma 1.1 and compose with the witnesses. This internal local verifier inspects explicit proof premises, never calling At, Synth or Convert. The normal test reads all live label fields, including ordered formula patterns with maximal tuple-free expression leaves compared at the extension base. It skips a dead slot only in a verified representative. By N Theorem 8.2 and §9 these operations terminate and decide both comparisons under the stated invariant.

Validate each ambient stack by §3 before public dispatch. For formation use Form and compare a requested level exactly. For synthesis use Synth. For typing use Form on the expectation then At. For type equality form both at the requested level then use EqualTypes. For term equality form the common type then use At on both inputs then EqualTerms. For safety first check the subject at $D$, then use §5. For shape, list and map requests use §§3,5. Thus a negative answer to an ill-typed equality request can mean failure to obtain parallel judgments. Only parallel inputs receive a conversion verdict.

## 3. Stack and substitution rules

Use this shape procedure at every indicated scope. In flat mode require the empty list and true guard. In directed mode check local indices and the positive grammar, with equality of expressions abbreviated by both inequalities. Use the following loop also for an empty coordinate list.

    Entails(k,g,h)
        for length from 1 through k+1:
            for each list z of that length of Boolean k-tuples:
                if z is strictly increasing in the product order:
                    if holds(g,z) and not holds(h,z): return no with z
        return yes

Evaluate expressions recursively by coordinate, constant, minimum and maximum at each vertex. In holds evaluate an inequality by testing it at *every* vertex of the given chain, then apply the truth operations of the formula, including disjunction, to the resulting bits. A shape map to guard $h$ requires exactly the target arity of scoped expressions $r$ and Entails on $g,h[r]$. In flat mode only the empty map occurs. At a domain use the identity on old coordinates followed by the supplied tuple. Liveness tests that in each block some enumerated chain satisfies its guard. By structural §2 repetitions can be discarded and each strict increase adds a one. This proves completeness of the loop, including $k=0$. The same lemma proves stability under image chains. In particular a test of disjoined endpoint inequalities on all singletons would give a wrong positive answer on the interval.

    Stack(input)
        start at its specified root mode with empty data
        for each block in order:
            after the first, append the indicated fresh lock
            validate local shape list and guard, install them
            for x:A at declared level n in telescope order:
                require x fresh in this telescope
                a = Form(current,A) at n
                append x using a and store its prefix proof
        return the resulting valid stack and prefixes

    Sub(source,target,entries)
        X = Stack(source)
        Y = Stack(target)
        require identical root mode, letter sequence and exact list dimensions
        start with the empty root map
        for each corresponding block b:
            Z = prefix of X through the end of b
            after the first block, extend previous map by the empty lock map
            install the checked shape map from Z to b's target shapes
            for each declaration x:A of b in Y, in order:
                B = Cut(stored formation of A, current map)
                u = At(Z, entry for x, B)
                append u to current map
        return current map with all prefix proofs

The allowed transitions are $C$ from flat to directed, $H,Q$ from directed to flat and $R$ from directed to directed. Require distinct local shape positions and correct namespaces throughout. Installing the shape map uses all of $Z$, including its telescope, with zero target term entries in the new block. Formally first precompose the empty lift with the local projection, then supply the shape tuple into the target with shapes and no terms. The preceding blocks stay on their own source prefixes. The same description at the root starts from its unique empty target map. At each inner iteration the current map has exactly the target prefix used in the stored formation. The returned type includes every earlier entry and the correct parent list even if $A$ contains openings. A reversal is one literal letter. Neither cancellation of double reversal nor reversal of the order of stored positions is a conversion. The change of horizontal direction in a model supplies no additional syntactic substitution.

For comparison of two lists with the same ends, first check both, then require mutual inequality entailment for the corresponding expression components. Traverse terms in the same prefix order. For $x:A$ take the two certified instances. Convert the right entry to the left instance by EqualTypes and term conversion, then compare at the left instance by EqualTerms. C2a Lemma 4.1 on the already compared prefixes ensures that this type comparison is possible. Conversely each success supplies exactly the next comparison required there. This derived test changes no raw formula or list equality.

## 4. Formation and synthesis

The following cases are ordered programs. Each test of a **written** type means Form with exact comparison of each recorded level, and each test of a written term at a formed type means At. Check the declared tag, mode and field count before destructuring. A missing case fails. The formation call returns the formation row, computed level and all its premises.

    Form(X,A)
        1                 return unit at 0
        D                 require directed, return D at 0
        P(t)              require directed, check t at D, return P(t) at 0
        Pi(A,x.B) or Sigma(A,x.B)
                          form A at n, form B at k in X.A, return at max(n,k)
        I(A,a,b)          form A at n, check a and b at A, return at n
        M(mu,A)           form A at n in fresh X.mu, return at n
        U(n)              return at n+1
        El(n,c)           construct U(n), check c there, return at n
        L(n,A)            form A at n, return at n+1
        E(...)            return Problem(X,E) of section 5

In Synth, a label test first requires the indicated constructor syntax and calls Form on the entire written label in the indicated scope. In particular $F=\Pi(A,x.B)$ and $S=\Sigma(A,x.B)$ supply proofs for $A$ and $B$ before any use of their fields. Return a typing row and the displayed result formation in every case.

    Synth(X,t)
        x                 require active lookup, return weakened declaration
        star              construct and return unit
        w(r)              require directed and r scoped, construct and return D
        lambda(F,x.b)     test F, check b at B in X.A, return F
        app(F,f,a)        test F, check f at F and a at A, return Insert(B,a)
        pair(S,a,v)       test S, check a at A, check v at Insert(B,a), return S
        fst(S,p)          test S, check p at S, return A
        snd(S,p)          test S, check p at S
                          build first projection row q at A using S and p
                          return Insert(B,q)
        refl(A,a)         form A, check a at A, construct and return I(A,a,a)
        J(A,a,y.p.N,d,b,e)
                          form A, check a at A
                          in X.A construct T = I(weaken(A),weaken(a),y)
                          form N in X.A.T at its written level
                          construct I(A,a,a) and refl(A,a) there as a term in X
                          check d at Insert(N,a,refl(A,a))
                          check b at A, construct I(A,a,b), check e there
                          return Insert(N,b,e)
        box(mu,A,u)       form A in fresh X.mu, check u there at A
                          construct and return M(mu,A) in X
        open(mu,A,t)      require last transition mu with parent Y
                          form A in fresh Y.mu, construct M(mu,A) in Y
                          check t in Y at that modal type
                          return A weakened from Y.mu to X
        quote(n,A)        form A at n, construct and return U(n)
        up(n,A,t)         form A at n, check t at A, construct and return L(n,A)
        down(n,A,t)       form A at n, construct L(n,A), check t there, return A
        abs(E,i.v)        use Abstract of section 5
        ev(E,s,r)         use Evaluate of section 5

The word “return” in this table designates the type of the row being built, including when the type is a constant. All levels and annotations on the written operator must match the scheme. In particular $U_n$ is formed at $n+1$ before checking the code. Constructing a quote requires no inverse to decoding. For $J$ the two successive types of the last argument are literally $T[a]$ and $T[b]$ respectively by raw insertion and weakening. The first entry in each list is at $A$, so these are legitimate two-entry lists before any use of the resulting motive instances. The projection $q$ uses the checked sum with exactly the same stored fields as the second projection. Its result type is already among those fields. No recursion into a synthesized projection, computed type, substitution image, reduct or copied guard proof occurs.

## 5. Directed and map procedures

Write $Y=X[i\mid\psi]$, $Y_j=Y\mid\phi_j$ and $Y_{kj}=Y_k\mid\phi_j$. Restriction acts on proofs with their syntax by the corresponding projections. First check directed mode, fresh binders, arities, formula scope on the enlarged shape list, tag and observer presence exactly for a mark.

    Problem(X,E)
        build Y and form B there at n
        for position j in order:
            build Yj, restrict B there, check bj there at that restriction
            for k earlier than j:
                build Ykj
                restrict both checked terms from their patches to Ykj
                EqualTerms there at the restriction of B from Y
        if marked: check o at D in Y.B
        return the extension formation at n with these premises

    Evaluate(X,E,s,r)
        test E by Problem, check s at E in X
        check tuple insertion h from X to Y by the domain test
        build evaluation row at Cut(B,h)
        return that typing, retaining h and the problem premises

    Abstract(X,E,i.v,instruction)
        test E by Problem, check v at B in Y
        for every position j:
            EqualTerms in Yj on restricted v and bj at restricted B
        if marked:
            u = Insert(o,v) in Y
            if instruction is base(d):
                require fixed tag, check d at D in X
                EqualTerms in Y on u and weakened d at D
            else: Safe(Y,u,instruction)
        otherwise require no instruction
        return abstraction row at E

    Safe(Z,u,instruction)                 # u already at D
        line(r):
            check r scoped, construct w(r) at D and its safety
            g = w(r)
        moving(E,s,r):
            require moving tag
            (a,h,data) = Evaluate(Z,E,s,r)
            g = Cut(observer, append a to h)
            construct safety of g by the moving rule
        otherwise fail
        e = EqualTerms(Z,g,u,D)
        return safety transferred along e

In Safe the list to the observer scope exists since $a:B[h]$. The two ways to restrict $B$ to $Y_{kj}$ have identical lists on old entries and on the tuple. Thus both terms have the required type even over an impossible intersection. The same argument applies to agreement. The safety comparison always uses the whole domain. For optional computation output after Evaluate, loop through the positions and test entailment at the tuple. On each success cut the patch typing along the insertion restricted to that patch and build the boundary equation. Two successes agree by cutting the overlap proof. The body of an abstraction agrees there by cutting its agreement. No reduction of a section variable is needed.

**Specified maps.** Form $A,B$ over $X$, check $b$ at the weakening of $B$ in $X.A$ and $a:A$ in $X$. Insert to obtain the typing of $b[a]$. In a dependent continuation lift the list by structural §4 and cut the certified premises. Compare two maps with the same endpoints by EqualTerms in the variable scope after these checks on the bodies.

**Indexed forgetting.** Use a common problem with distinct position indices and a common observer where used. Check its data by Problem using the marked formation if an observer is supplied. One can use just the ordered union of all requested positions. Endpoint restrictions are specified by references to these fields. Require distinct ordered indices from the list and retain the observer exactly for a mark. With separately written converted endpoints, form them too and use EqualTypes to the referenced problems. Use the references for the order test even when the base is inconsistent.

    Leg(source,target)
        require target indices an ordered subsequence of source indices
        require nonincreasing strength m > f > plain
        if both f: require identical index lists
        if same tag and same indices: return identity
        otherwise build target abstraction with body source evaluated at i

For a route check each leg and its incidence, then compose by insertion. Given just endpoints use Leg once. In a strict leg weaken the section to the domain and evaluate at the generic tuple. The guard holds there and the result has the common body type by the projection square. The old boundary equation gives each retained prescription. A strict marked target has moving source, so moving elimination proves exactly the new observation safe. This builds the abstraction proof. For converted endpoints compose with conversions. The tests are transitive since any route between fixed tags consists of fixed identities. Thus every permissible route passes the endpoint test. For two strict legs the middle evaluation computes by beta to the original evaluation. By structural §7 and C2a §3 this compares the composite with the direct abstraction, also in dependent uses. There is no strict cycle by loss of a position or strength. The identity case uses no eta. Nothing implies uniqueness of arbitrary supplied maps.

## 6. Proof of Theorem K

**Lemma 6.1 (order of calls).** Starting on certified ambient data all procedures terminate even on malformed fields, returning proofs on success. Every call to unbounded normalization search has certified inputs.

Induct simultaneously on the size of the finite written occurrence including all its annotations and instructions. Count a request as a node over its data, a stack over its blocks and declarations and a list request over its stacks and entries. Use remaining iterations within finite loops. At equal size permit At to call Synth, with Synth lower in the order. Inline Problem as a Form case, and Abstract and Evaluate as Synth cases. In Safe inline the evaluation on the proper children of the instruction, so only checking those children recurses. Safe itself consumes an instruction strictly inside the parent request or abstraction. Its subject has already been typed. The other checking calls are on proper fields. Computed expectations, ambient extensions and result proofs contribute nothing to the measure. Map requests check written children and assemble the expanded maps by proof operations. Cycle detection by active traversal and finite raw expansion by structural §2 precede this induction.

At every declaration the smaller call receives the valid prefix proved so far. Section 3 gives a certified map to the required prefix before each cut in Sub. All new binder scopes in §§4–5 have domain formation first, including the second variable of the motive and the observer. Fresh locks have empty data, and the parent of an opening has saved validity. Lookup has weakened formation. The constant, family, quotation, decoding and shift rows construct result formations immediately from their indices and preceding proofs. Product and sum instances use the argument or first projection typing before cut. The two motive instances use the certified lists of §4. Boxing uses the fresh formation and opening uses the local projection. Problem has both restricted typings before each test. Evaluation has its insertion before forming the result. Abstraction has the problem formation and a typed body before agreement and observation. In Safe both generator and subject already have type $D$. The map operations use the certified constructions of §5.

Hence all internal term comparisons are parallel. In At the expectation is already formed, and the inductive synthesis gives the other formation before EqualTypes. The same invariant holds at list comparison and public dispatch. At each such call N §9 therefore terminates, and success gives precisely the comparison needed to construct the next proof node. This proves the simultaneous assertion including failure after earlier successful calls. A bad field never enters search through an unchecked parent expression.

**Lemma 6.2 (completeness).** A declarative solution respecting the choices makes the procedures succeed. For synthesis the returned type equals the asserted type by conversion.

Use the same induction. Invert validity and substitution into their successive tests by C2a §1. Earlier successes return precisely the written declarations and entries, so all next instances agree literally by structural §2, independently of the proofs. For formation take the unique row. The component levels force its output. The shape tests are complete by §3. For Problem the solution supplies every restricted typing and intersection, with the common type identified by §5. The smaller calls succeed by induction and N accepts each equation.

For a typing strip terminal conversions by C2a generation. The first row has the written fields, including the motive, parent letter or ordered positions. Its tests are exactly those in §§4–5. Lookup is the weakened declaration. Cuts for application, pairing, projection, the two motive instances, opening and evaluation give the same types as in generation by the insertion and projection squares. No equality permits replacing the subject of a typing without typing that subject. Apply induction to each argument at its indicated type. The result formation is constructed by Lemma 6.1 and the result type is the generated one, connected to the asserted type by the stripped conversions. This proves the assertion for Synth and then for At by completeness of N on the two formed types. Two typings of the same subject thus have equal types even with different valid instructions.

In abstraction the solution includes all agreements and the specified guard choice. The base case supplies the witness typing and whole-domain equation. For safety, induction supplies the generator data. Compose the given transfers to the subject and use completeness of N at $D$. The equation checks therefore succeed. Equality requests have the endpoint judgments by regularity, hence pass their endpoint checks and then N. Section 3 proves completeness of list comparison and §5 proves it for map requests.

**Coverage of proofs.** From any C1 derivation strip conversions and recursively retain the row premises on the written fields. Retain a chosen fixed witness when used. At a safety premise follow transfers back to a line or moving rule by C2a generation. Retain the generator fields and recurse on their premise proofs, stripping conversions of the evaluation typing if necessary. The discarded chain composes to the required equation. Read declarations and lists from the validity and substitution premises. All descents are into proper subproofs after expanding any derived structural inferences. This constructs respecting choices, including for marked terms inside labels and witnesses. Conversely erasing instructions from accepted proofs yields C1 derivations by Lemma 6.1. This proves Theorem K.

**Inconsistency.** C2a Lemma 4.2 derives equality at parallel endpoints when any block is impossible, using boxing and opening, abstractions over shapes and declarations, and quoting for types. The checker retains every premise and the level test. It never reads a product out of a dead class. The annotation supplies that product. This also handles modal and extension labels and a scrutinee typed at a decoding. Constructor injection is unnecessary in §§2–6.

## 7. Elaboration with missing data

**Theorem 7.1 (elimination labels).** In a given annotated stack allow finite trees with fully annotated term leaves, application of two such trees, first and second projection, evaluation on a written tuple, opening from a parent tree and down. Omit the entire operator label at each internal node, including component levels and even the problem and its patches in evaluation. The operator itself and its arity remain visible. An annotated subtree can always be made a leaf. A completion inserts arbitrary C1 labels with their evidence, respecting the annotated leaves. The expected type, if requested, is fully annotated. There is a terminating procedure complete for existence of such a completion. It returns one successful completion per attainable result level, and any two successful completions at a given level have equal result types and judgmentally equal terms after conversion. In a live stack at most one level occurs. None of this identifies two different inserted labels literally.

Run Stack first and form a requested expectation. Compute a finite table of triples consisting of a filled tree, its typing and its formed type. Index by the level of that type. For a leaf take the singleton from Synth, or the empty table on failure. For opening require a last letter and use its parent scope for the operand. Use the current scope for all other children. Enforce directed mode and scope on evaluation tuples. For each tuple of successful child entries let $Z$ be the scope of the principal operand, $X$ the output scope. For application the function is principal. Apply the following procedure. Use checked operands, attaching their existing proofs by the row operations of §§2–5. Equivalently project instructions from the built proofs by §6 and run K on the filled tree.

    Infer(node,X)
        handle leaf or scope failures as above
        recursively collect child tables in their scopes
        answers = empty
        for each combination of entries:
            if Z live:
                normalize the formed principal type in Z
                take the typed normal representative and its formation
                require the indicated head and parameters as below
                try its fields as label
            else:
                generate the finite labels below from child levels
            for each proposed label:
                try the row with conversions on the certified inputs
                on success store one entry at the resulting level
        return answers

A failed requirement inside the loop skips that choice. With an expectation keep only entries convertible to it by EqualTypes, applying the conversion. Without one report the table, including any ambiguity of level.

**Live principal.** Require product for application, sum for either projection, extension of the tuple arity for evaluation, modal type of the last letter for opening and Lift for down. Take the fields from the actual formed normal representative returned by N, including its typed witnesses inside dead slots. Obtain their premises by formation inversion. In particular the term annotation for opening uses the *fresh child* field. For application compare the other operand type to the recovered domain and for evaluation check the instantiated guard of the representative. These tests suffice by the corresponding rows. No inference of the preimage of a decoding is involved.

**Dead principal.** Put $C_0=1$ and $C_{n+1}=U_n$, so $C_n$ is closed in either mode at level $n$. Write $p$ for the level of the principal type. Use the following finite list, always weakening constant families as needed.

| Operator | Labels to try |
| --- | --- |
| application with argument type at level $q$ | $\Pi_{x:C_q} C_k$ for $0\le k\le p$ with $\mathrm{max}(q,k)=p$ |
| first projection | $\Sigma_{x:C_k} C_p$ for $0\le k\le p$ |
| second projection | $\Sigma_{x:C_p} C_k$ for $0\le k\le p$ |
| evaluation | plain extension of the written arity, true domain, constant $C_p$, no patches |
| opening | $C_p$ in the fresh child of the required letter |
| down | $C_k$ for $p=k+1$, no candidate for $p=0$ |

Here $\mathrm{max}(q,k)$ means the larger of the two natural numbers. The letter in opening is forced by the stack. All three columns of data implicit in a synthesized result, namely the expression, its type and its proof, are retained. In particular the table never postulates a term of $C_n$.

**Proof.** Termination is induction on the surface tree followed by finite products, finite ranges of natural numbers and typed normalization or K. An inserted field obtained by normalization has a finite derivation and can be decorated by §6. Even if a filled tree is much larger, processing it uses the already proved core algorithm and never invokes Infer. Every answer is a legal completion by construction.

For completeness prove by induction that each declarative completion is represented by an entry of the same level, with equal type and term after conversion, and that in a live scope the unfiltered table has at most one level. Leaves follow by K and generation. For a node use induction to replace the children by returned entries. If the principal scope is live there is only one principal level. Its synthesized type agrees with the rigid label type of the completion by generation. N Theorem 8.2 forces the required head on its normal representative. Indeed N §§1,8 give a normal form of a rigid type with that head by forming the normal fields and assembling the row, retaining the ordered patterns. A live neutral decoding has a different tree. C2b §7 applied to the representative and the completed label now compares all their fields.

In application this gives equal domains, so the returned argument converts to the new domain. Pull the family comparison back at the old argument, then use functionality at the compared arguments. Application congruence gives term equality at this compared output. For first projection the domain comparison suffices. For second projection first compare the first projections and then apply that same family argument. For down use the compared underlying types and for opening weaken the compared child types to the actual suffix, comparing parent terms in the parent. In evaluation equal domain patterns give both guard inclusions by C2a §5. Thus the written tuple is still admitted. Restrict the body comparison along it. The evaluation comparison of C2b §§5,7 changes the base leaves by constrained fresh coordinates and equal insertions, then compares the converted sections by congruence. This uses ordered patch and observer comparisons, including the typed endpoints on impossible restrictions. Thus the recovered label succeeds and the output compares in each case. All ordinary changes of arguments here use C2a §3. A live output has live principal scope and all other operands live, so only one combination and one output level can occur. Opening may also have live parent and dead output. The child comparison still weakens, with its level unchanged.

If the principal scope is dead, the output scope is dead too, including after an opening. Generation forces the following arithmetic on any completion. For application the domain level equals the argument level and its maximum with the result level is $p$. For projection the selected level is at most $p$. Evaluation and opening preserve $p$, and down requires a predecessor. Cut preserves the indicated levels. Induction retained operands at these very levels. The proposed labels realize every permitted result level, since all their fields form, and parallel types of equal level agree in the principal scope by C2a Lemma 4.2. The argument in application converts there as well. The evaluation domain is true even if the active guard is consistent and an earlier block caused the collapse. The output type and term therefore compare to those of the completion by Lemma 4.2, first on types and then on terms after conversion. This also justifies discarding duplicate entries of a level. Finally, if a completion checked against the expectation, its compared result passes the same comparison by transitivity. This proves the theorem.

**Proposition 7.2 (omitting some guard evidence).** For a certified observation $u:D$ the entire line alternative up to transfer is decidable. For a fixed mark, if the shape projection $p:Y\to X$ of the domain has a section given by a tuple, existence of any base witness is decidable too. Existence of such a tuple is decidable.

For $k$ local coordinates tabulate the Boolean functions on the $2^k$ vertices generated by constants and projections, closing under binary pointwise meet and join. Keep one expression for each new table and stop after a pass adds none. There are at most $2^{2^k}$ tables. Structural induction puts every expression's function in the closure and every recorded tree denotes its function by construction. Equal tables agree on every admissible chain, so their lines compare by congruence. Use EqualTerms on $u$ and each formed line. This finds a line exactly when some line works. In the base take all tuples of the required arity from its closure and test the domain condition. The same argument on image chains proves completeness. A success gives a list $h:X\to Y$ retaining all terms with $p\circ h=1$ literally. If $u\equiv d[p]$, cutting by $h$ yields $u[h]\equiv d$. Hence test the single candidate $u[h]$ by weakening back and comparing on $Y$. Success is itself the required proof and necessity follows by weakening that last equation and transitivity. The cut also constructs all instructions inside the candidate. This argument requires a section only for the completeness of this base-witness inference. The supplied base check needs none.

A surface request can also contain finite alternative lists of explicit instructions or labels. Take their finite product, run the applicable procedures and return all successful branches with their choices distinguished. For annotated subtrees with omitted line or section-supported base evidence, first solve the proper fields, then use Proposition 7.2 at the guard step of §5. The proof of K applies verbatim with those two existential tests by the proposition. Use this extension at annotated leaves before Theorem 7.1. A moving generator other than a line can be supplied or selected from a finite list, without any general claim to infer its data. Similarly failure of a tuple search makes that base inference unavailable. A request for an arbitrary missing motive, filler, or semantic equivalence is outside this elaboration problem. No failure in this procedure establishes nonexistence beyond its stated completion relation.

## 8. Derivations and failure tests

### 8.1. Changing a marked problem twice

Use the collision variant of the moving example (moving-example §§1–2, C2c §§1–2, N Test 10.2). All names below abbreviate full labels. The directed parent contains $g:M_R G,q:M_R K$ where in the fresh child

$$
G=\Pi_{x:D}D,\qquad K=\Pi_{x:D}P(x).
$$

Form $D$ at zero and $P(x)$ at zero by lookup in the extended child. This forms both products at zero and then both parent declarations by the modal row. In the actual $R$ child take free coordinates $u,d$ and $h:G,k:K$. Set $t=u\cup d$, using join. With $u\le i$ put

$$
z_i=h(w(i)),\qquad B_i=\Sigma_{y:P(z_i)}D,\qquad v_i=(k(z_i),w(i)).
$$

Use positions $i=u,i=t$ in this order with values $v_i,v_t$ respectively, tag $m$ and observer $\mathrm{snd}_{B_i}(y')$ over $y':B_i$. The two appearances of $v$ use their own sum labels. Call the resulting extension $E$.

Synth obtains $D$ for $w(i)$ and then $z_i$ using $G$. This forms $P(z_i)$ and the sum. Application with $K$ inserts $z_i$ giving $P(z_i)$. Inserting that first entry in the constant second family gives $D$, so the pair row succeeds. The same checks construct $v_t:B_t$ since $u\le t$. On the second patch the chain test identifies $i,t$. The line equation gives $w(i)\equiv w(t)$, hence the two $h$ applications, their $P$ types and the sum labels compare. At converts $v_t$ to $B_i$. The applications of $k$ compare at the converted first type, and pair congruence compares the two values. Restricting this equation to the double patch gives the successful overlap test. The first agreement is reflexivity and the second is the same pair comparison. The observer types by building the first projection of $y'$ before insertion in the constant family. At the body $v_i$ the observed second projection computes to $w(i)$. The instruction line$(i)$ succeeds on the whole domain, so Abstract returns $V:E$. Append $s:E$ by the same formation. For $s@u$ use moving$(E,s,u)$ to certify its observation, since $u\le u$ and appending this evaluation to the tuple types the observer. A fixed label instead of $E$ in that instruction fails the tag test.

First substitute from a parent retaining $g,q$ and adding $g':M_R G$. Use entries $g',q$ at the two old declarations. The child has unconstrained $a,b,d$. Write $c=a\cap b$, $j=\mathrm{open}_R(G,g')$, $l=\mathrm{open}_R(K,q)$. Use the entries

$$
\sigma=(u\mapsto c,\ d\mapsto d,\ h\mapsto\lambda x:D.j(j(x)),\ k\mapsto\lambda x:D.l(x)).
$$

The shape map passes since the old local guard is true. The opening row shortens to the new parent to check $g',q$ at their boxed types. The annotations form in the empty child and weaken through $a,b,d,x$. Thus the two $G$ applications in the first lambda have type $D$ in succession. The $K$ application in the second has type $P(x)$. Both entries pass against the cut product formations. Extend the source by $s_1:E[\sigma]$ at the raw cut label and send $s$ to $s_1$. Sub checks lookup there using the earlier entries, so even the annotations with unreduced applications match. Under the same substitution $\mathrm{open}_R(G,g)$ becomes $j$ by parent truncation. Replacing the parent argument of an opening by a child-only name fails lookup in that parent even if the child supplies a variable of the desired modal type.

The substituted domain is $c\le i$. Evaluation at $c$ forces the first position. The singleton $a=b=0,d=1$ refutes the second. In the original two-endpoint version $i=u,i=1$ of moving-example §1 one can instead evaluate after substitution at $a$. Then $c\le a$, but $(a,b)=(1,0)$ refutes the first force and $(0,0)$ refutes the second. On restriction to $a\le b$ the first forces. In both versions evaluating at $0$ without a restriction fails the domain test at $a=b=1$.

For the second substitution $\tau$ use identity on the enlarged parent, retain $a,b$, send $d$ to $0$ and take $s_2:E[\sigma][\tau]$ as image of $s_1$. Again the shape test is true and lookup has the twice cut formation. Structural §2 identifies that label literally with the composite instance. At $c$ both tests now hold on every chain, since $c\cup0$ and $c$ agree pointwise. The forced loop returns two proofs. For the first answer reduce the inserted $h$ application at $w(c)$ in the pair label and first component, then the inserted $k$ application. This gives

$$
W_c=(l(j(j(w(c)))),w(c)):\Sigma_{y:P(j(j(w(c))))}D .
$$

For the second use the identical calculation at $c\cup0$. The line comparison and the dependent comparisons above convert both to the common output type. Hence the request $s_2@c\equiv W_c$ succeeds at the displayed sum, and the boundary loop records both positions. The observations compare to the marked line. All guards at this collision have witnesses on the all-zero singleton, so dead equality is irrelevant. Elaboration may omit the evaluation label on $s_2$ and the enclosing projection label. The live extension representative retains two positions, its instantiated body has the displayed sum form, and the second projection checks at $D$.

Delete position one and then forget the mark, or forget the mark and then delete position one. Leg accepts both paths, the first using moving elimination on the strict marked step. Their composites compare by §5 and still compute the second prescription at $c$. Asking to delete one position between two fixed tags fails even here. The subsequence test also rejects replacing the two-position order by its reversal.

### 8.2. Other decisions

* In a directed block form a plain interval extension with constant body $D$ and patches $i=0,i=1$ with respective lines $w(0),w(1)$. Both fields type. The intersection has no chain and EqualTerms succeeds there. The body $w(i)$ passes both agreements. Changing the second formula to $i=0$ makes the overlap fail since the two lines have different vectors on the singleton $i=0$. With a third, false patch, a field $\ast$ there actually **passes** at $D$, since unit and $D$ agree at level zero there. Replace it by $\mathrm{quote}_0(1)$. Its synthesized type $U_0$ has level one, so At rejects before conversion. A missing variable there also fails. This rejects the whole formation even if the enclosing domain is itself false.
* In a live directed base with $z:D$ take the full interval with constant $D$, fixed tag, no patches, identity observer and weakened body $z$. The base instruction $z$ passes by reflexivity. The section $i=0$ recovers it by Proposition 7.2. The same base instruction on body $w(i)$ fails since the variable and the line have distinct live normal forms. For the latter body line$(i)$ passes. Thus a wrong choice can reject a typable erasure. A moving tag rejects the base instruction outright.
* With $a=\mathrm{quote}_0(1)$ take $A=U_0$, $N(y,p)=\mathrm{El}_0(y)$, $b=a$ and $e=\mathrm{refl}_{U_0}(a)$. The second declaration over $y$ is $I(U_0,a,y)$ at level one. The motive forms at zero by lookup and decoding. Inserting $a$ and its reflexivity gives $\mathrm{El}_0(a)$, so star passes as branch by decoding. The checked endpoint and proof give the same formed result. The equation of this $J$ with star at unit follows by computation and conversion. Changing the branch to $a$ fails the level test. For a live variable $c:U_0$ the down row applied to $\mathrm{up}_{\mathrm{El}_0(c)}(x)$ with $x:\mathrm{El}_0(c)$ returns that decoding by cancellation and checks at the decoding. Checking the result at unit fails by N Theorem 8.2. Equality of decodings never licenses an equation of codes.
* In a false directed block first elaborate the application of $\mathrm{quote}_0(1)$ to star. Here $p=1$ and $q=0$, so only $k=1$ works. With argument $\mathrm{quote}_0(1)$ instead, both $k=0,1$ work. Their constant product labels have domains $U_0$ and codomains $1,U_0$ respectively. Both products have level one, so conversion of the function succeeds. Only the first answer checks against $D$. This shows why committing to a single level before inspecting a dependent use would lose completions.
* Starting flat, the word $C,R,H,C,Q$ passes. Replacing $H$ by $C$ fails at the directed source. With the valid word, replacing $H$ by $Q$ in only the target of a substitution gives two legal stacks of the same modes but fails literal letter comparison.

### 8.3. Opening across the boundary of a live stack

In a live directed parent take $f:\mathrm{El}_0(\mathrm{quote}_0(M_R G))$ with $G$ as in §8.1. The modal formation has level zero. The quotation has type $U_0$, so decoding forms the declaration. Try to elaborate an opening of $f$ followed by application to $w(0)$, omitting both labels.

In the fresh child the principal for opening is the parent variable. Normalization of its type returns a modal representative by decoding, and inversion gives a fresh child type equal to $G$. Hence opening succeeds. With true local guard the child is live and the next principal type normalizes to a product with both fields equal to $D$ in their respective scopes. The argument passes and the result checks at $D$. With false local guard the parent computation is unchanged. Application now uses $p=q=0$ in the dead table. It may use the constant product of unit with itself and still checks at $D$ by conversion in the child. In neither case could one open a parent variable of type unit instead. The principal scope for that decision is live and the normal unit type has no modal head.

Conversely take a false directed parent with a variable $x:1$ and an $H$ child, whose flat guard is true. Opening $x$ succeeds with label $1$ since $M_H 1$ is formed at zero in the parent. In the child this opening can be applied to star using the constant unit product by C2a Lemma 4.2. Down on this opening fails because the principal level zero has no predecessor. Looking only at the true child guard would miss the application.

## 9. Certificate interface

Store the valid prefixes, filled terms with row types, formation proofs, list entries including shape components and their scopes, origin indices for coercions, witnesses for marks, overlap and agreement equations, and the actual proofs returned by conversion. If computation at a tuple is requested, retain its list of forced indices and proofs. The equality searches may use higher levels than the input. To record the footprint traverse the final proof, including all annotation and conversion subproofs and any requested intermediate map or computation records, in premise order. At each node record the rule, its actual parameters, local declarations used by lookup with their prefix identifiers, signature symbols in the judgment and level indices including calculated result levels. Take the union with the child records, preserving the occurrence tree separately. Induction on that tree proves this records exactly those occurrences in the returned data. Use the maximum with successor room for the needed hierarchy, and the further size conditions of the selected interpretation. The footprint is neither minimal nor guaranteed to belong to a smaller target language. Keep original proof inputs separately whenever their specific higher witnesses matter.

These outputs give the actual comparisons to transport under insertion. They do not identify choices of homotopies in a semantic restriction fiber. Theorem K supplies no rule converting an opaque classifier witness to a term, no proof elimination for a categorical target and no equivalence on model maps.
