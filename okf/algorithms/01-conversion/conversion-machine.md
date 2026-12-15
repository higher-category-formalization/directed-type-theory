---
type: research-note
title: "Conversion by evaluating closures and reading back a typed trace"
---

[C1 algorithms](../index.md) · [Proof-producing directed NbE and conversion decision (replacing K §2 enumeration)](index.md) · Next → [conversion-totality](conversion-totality.md)

# Conversion by evaluating closures and reading back a typed trace

## 1. Contract

Use the full frozen C1 rows. At a valid stack supply either a formation with its level or a typing with its formed type. For comparison supply two such judgments parallel at exactly that level or type. Include explicit finite proofs of all of this. The following algorithm returns a normal tree in the sense of N §1, a typed representative at the input judgment and an equation **from** the input to that representative. It decides parallel equality and constructs the equation on success. Conversion-totality proves existence of the finite runs used here. The source and assumption map is in conversion-evidence.

The algorithm evaluates into a small language of heads with closures. It collects evidence for readback in the same traversal by retaining a trace. Readback needs no evaluation of a newly assembled normal term. In particular a closure entered computationally uses its original body. Replacing that body by its generic reading would require a different termination proof.

## 2. Suspension and forcing

A suspension is a scoped raw tree $u$ over $Y$ and an environment $s:X\to Y$. Store a block list of shape expressions and term suspensions in their own source prefixes, with acyclic expansion, or simply the expanded simultaneous list. For proof replay retain Cut data. The denotation as syntax is $u[s]$. A lookup returns the stored image without acting on it again with $s$. Fresh variables are bare positions. An implementation can materialize every suspension before evaluating its head. Use the following specification, where all syntax equalities ignore binder names.

    delay(u,s)             = (u,s)
    restrict((u,s),k)      = (u,compose(s,k))
    force((u,s))           = run(source(s),replace(u,s))
    patch(E,j,s,r)         = delay(E.patch[j].term,extendTuple(s,r,j))

Here extendTuple targets the original domain restricted to position j and requires both entailments at the source. Composition acts on each term image by the appropriate prefix. Lifting a list under a variable weakens old images and appends the variable. Lifting onto a domain keeps the fresh coordinates in addition to the weakened old entries, tightening the guard, and on a patch also conjoins that patch. A lock appends an empty block. Opening takes the parent prefix for the argument and that prefix with an empty child for the annotation. These operations implement structural §§2–4. A value available for later restriction includes its originating suspension. Restrict that suspension even if the current result is a neutral or a selected branch. A selected branch alone does not implement the priority convention after further restriction.

For a directed tuple $r$ at $s$ satisfying the domain write $F(s,r)$ for the list of all indices with the instantiated patch entailed by the source guard, in order. Use the chain loop of K §3. Enumerate nonempty strict chains of Boolean tuples of length at most one more than the dimension. Conjoin each atomic inequality over all entries *before* combining its bits by the formula tree. Repetitions do not affect any atomic test and a strict increase gains a one. Flat blocks use the unique empty tuple with true guard. A stack is live just when each block has an admitted chain. In particular no live source maps to a dead target.

**Restriction invariant.** In every live call a delayed patch may be entered precisely with its insertion list certified. For any further substitutions $k,l$ the delayed syntax at successive restriction is that at the composite. In particular, writing $h_j$ for the insertion to patch $j$,

$$
h_j(s,r)k=h_j(sk,r[k]),\qquad F(s,r)\subseteq F(sk,r[k]).
$$

The inclusion concerns positions, retaining order. At the new source a forced evaluation has a typed equation to each indicated instance. Any two such equations yield equal answers by the supplied overlap, also equal to an available abstraction computation by agreement at matching labels. A newly forced patch takes precedence over a previously stuck spine. Re-enter the enclosing computation as well. At a dead call keep the actual input witness and stop with a marker.

Indeed on an image chain the value of a substituted expression is its value on the image, by induction on meet and join. Monotonicity gives a weak chain, and induction on the formula gives preservation of each truth test. Equality of the lists in the display follows on old entries by composition and on the added coordinates by substitution. This works also with a parent prefix or a lifted list. For two successes the one list extends to their intersection, and cutting the overlap along it gives the equation at the common inserted body. For an abstraction cut its agreement along the same insertion. A general section has the boundary rule regardless of its head. With different but convertible labels first use the alignment proved in §5. Associativity gives the claim with $kl$ and inductively for any finite number of restrictions. If a new earlier index displaces the selected one, both are now forced. No equality of raw branch terms is asserted. A dead stack stays dead under substitution by the image argument. This part of the invariant uses only the rules and supplied proofs. Section 6 proves stability of the trees.

## 3. Values and evaluation

Separate a value's computational data from the trace. At a live world use these finite data.

* A type evaluation returns a type token. The type's fields and any decoding action are in the trace.
* A term gives a neutral token, a star or line token, a lambda closure with raw body, a pair of values, a reflexivity token, a box with fresh-child raw body, a quote token, an up value with its input value, or a section closure with raw body. The closures have captured the current list by replacement except for the bound data. A neutral trace stores a position or a stuck elimination frame with its principal neutral trace, the label and all other evaluated fields. Its normal spelling is constructed during readback.
* Dead gives a separate token used only for the reading of that occurrence. Any stored raw body remains available separately. Never apply a dead token. The tokens for quote and reflexivity suffice because the computation on codes needs only the already recorded type reading, and the reflexive computation uses the eliminator's own branch.

Here is the full recursion. In the program a return records the input, rule, all calls on stored fields, local tests, selected component or closure and any additional call. Returning another value propagates its computational data. A token without its trace is useful for proving termination. All branches are decided before proof replay.

    run(X,u)
        if some block is dead: return dead
        for c in storedFields(u) in premise order:
            z[c] = run(scope(X,u,c),rawField(u,c))
        case u of
          unit, D, P, Pi, Sigma, Id, M, U, Lift, E:
              return typeToken
          El(c):
              if z[c] is quote: record decode
              else: require neutral z[c], record stuck decoding
              return typeToken
          variable: return neutral(position)
          star, w: return corresponding token
          lambda(F,x.b): return lam(x.b)
          pair(S,a,b): return pair(z[a],z[b])
          refl: return refl
          box(mu,A,b): return box(mu,b)
          quote: return quote
          up(A,a): return up(z[a])
          abs(E,i.b): return section(i.b)
          app(F,f,a):
              if z[f] is lam(x.b): return run(X,insert(b,x,a))
              else: return stuck(z[f])
          fst(S,p), snd(S,p):
              if z[p] is pair(v,w): return requested component
              else: return stuck(z[p])
          J(A,a,N,d,b,e):
              if z[e] is refl: return z[d]
              else: return stuck(z[e])
          open(mu,A,t):
              if z[t] is box(mu,b): return run(X,weakenFromFreshChild(b,X))
              else: return stuck(z[t])
          down(A,t):
              if z[t] is up(v): return v
              else: return stuck(z[t])
          ev(E,t,r):
              require domain at r
              js = all forced positions at r
              if js nonempty: return force(patch(E,first(js),id(X),r))
              if z[t] is section(i.b): return run(X,insertTuple(b,i,r))
              else: return stuck(z[t])

Here stuck requires a neutral token and makes a neutral frame. An unmatched head is an internal error on verified input. Application inserts the raw argument $a$, even though the field pass has already evaluated it. The computation of up retains its input even if readback will cancel a down. In particular the evaluator has only one computational down-after-up branch.

Stored fields are exactly the type and term children of C2a §1 including every written annotation. Use an entire formation call for a compound label. In a product or sum the second field is in the raw domain extension. In a lambda the body is in that same extension. A motive uses $y:A$ then $p:\mathrm{Id}_A(a,y)$ with weakening understood. A modal type and both box fields use the fresh child. In an opening the annotation uses the parent's fresh child and the argument uses the parent. For an extension the family and abstraction body use the domain, each prescription uses its own restricted domain and the observer uses the domain extended by the raw family. All other children use the current scope. Do not visit a result type, a lookup declaration, or proof premises as computational children. All shape syntax is acted on by the current list before testing. Thus the eager call on a generic patch field and the delayed call at a forced tuple have different inputs. The latter is never obtained by substituting in the former's tree.

This defines a partial computation by finite traces, independently of typing and independently of any normality theorem. For the computational pass the stack needs only the word, scope sizes and block guard truth sets. Variable positions, raw fields and binder arities determine all transitions. In particular extending a telescope by a differently spelled convertible declaration has no effect. Equivalent incoming guards give the same tests after adding coordinates and conjoining written formulas, by projection of chains. Thus for fixed raw syntax the same finite trace of calls and tokens works over either description. Determinism follows by induction on a successful trace, comparing forced lists, child results and the resulting next calls. This observation is used in conversion-totality.

## 4. Proof operations for readback

Read a trace against a proof of its actual input. Generate the row by stripping terminal conversions and saving their composite. Work first at the row result, then change back. The following are finite proof programs.

**Replace and assemble.** For each stored child in premise order take its equation at the indicated slot and replace that slot by its normal representative. Apply C2a §3, retaining the row comparison and result comparison. The child calls themselves use the original scopes. Move the proofs with unchanged syntax via identity lists on converted scopes and convert to the current slot types. In a family instance first cut the family equation at the old arguments, then use functionality at the compared arguments. For second projection construct first projection congruence before using the family. For a motive use identity congruence for the second declaration and insert the two entries in order. For an extension keep the formulas, transport each overlap by the two restricted equations, and transport agreement using the body equation and the patch equation. Compose the observer comparison after insertion with functionality on the changed body. This transfers safety or, for the fixed alternative, composes with the old equation to the same weakened base witness over the entire domain. Use the fresh and parent lists at modal slots. This is a loop over the finite premises of replacement, with no check for existence of a new witness. Record the resulting normal row only when its head is allowed by the grammar.

**Compare normal witnesses.** For equal encoded trees at parallel judgments implement N Lemma 1.1 by descent on the two trees. Encode names by positions, expression classes by their value lists on admitted chains, and formulas by C2a §5 patterns. In a formula keep every formula node and each expression node containing a bound coordinate. Encode a maximal expression subtree free of the new tuple at the extension **base**, even if the domain is dead. Keep the entire ordered pattern list at a live base. A dead occurrence is a marker with the sort and level required there. At that occurrence use C2a Lemma 4.2 with both supplied endpoint proofs. To expand it at an earlier false block, propagate parallel term equality by boxing then opening at a fresh child, abstracting then evaluating over local shapes and abstracting then applying at local declarations. Obtain type equality by quoting and decoding. Never infer a typing from the marker.

In the live comparison process the fields in the same order as assembly. Carry both the equality of the slots and that of their synthesized results when needed, converting the right inputs to the left scopes and required types before comparing. Lookup is at the same position. The level and expression tests are local. The preceding instance and binder calculations supply the other conversions. For evaluation at equal tuples use C2a Lemma 4.1 for the two body instances. All recursive comparisons are of proper fields. For equal patterns but different literal formulas perform the following change **before** literal congruence.

Collect corresponding differing base leaves $r,r'$ with repetitions. Add coordinates $z$ to the base constrained by $z=r$. Put $z$ for these occurrences in the left formulas, weakening every other field without changing its syntax. The new domain and patches imply the old ones there, so all typing and agreement proofs pull back, including marks. In an evaluation the old weakened section converts to the modified problem by C2a Lemma 5.1 on this constraint. The old tuple is admitted. In an abstraction use the same body on the tightened scope. Insert $r$ and $r'$ into this one type or term. The lists compare by the base tests. C2a Lemma 4.1 on the constructed family supplies exactly the formula change. Its proof recurses on the target stack, comparing quotations before terms at each stage by lambda, patchless extension or box and their computations. For the auxiliary type comparison in evaluation, Lemma 5.1 needs only that type version and ordinary field reflexivities. There is no recursive invocation of term normalization. Transport the remaining comparisons by the identity lists between equivalent guards and use literal congruence. This gives a finite procedure also for **changing** a label of an elimination while keeping the other inputs, provided the field comparisons are available.

**Alignment.** Suppose an exposed introduction is typed at an eliminator's required rigid type. Generation gives an equation of the introduction result to that type. All fields in both rigid heads have already been read, including the fields of any stored labels. Assemble the two rigid normal types and compose their equations through that result comparison. By N §8 tightness and uniqueness the encoded trees coincide. This use of N is a theorem that a finite test succeeds. Run the field comparison just described, retaining comparisons of corresponding fields and the pattern test. Compose with each field's reading equation in its original scope, transporting back along the preceding comparisons. This yields field equations for the **original** labels. In particular one can rebuild the elimination with the introduction label by replacement and the constrained change, with an equation to the old elimination and comparison of the results. No projection out of an arbitrary equality proof is implemented by a search. For modal types compare the fresh child fields, for lift the underlying types, and for identity compare the carrier and both points. The latter rigid types are assembled from already read $A,a,b$ and the exposed reflexivity fields, repeating its point. No run on an inferred type occurs.

## 5. Typed readback lemma

For every successful trace on a certified input the following simultaneous outputs exist by a finite traversal.

    read(trace,proof)
        dead: return marker, input, reflexivity
        generate input row
        read every stored child against its generated premise
        use the trace branch below to build the output and its equation
        return at the original judgment by the saved conversion

In addition to the normal witness and comparison, a live term returns an exposure proof. For a neutral token the exposure is the normal neutral itself. For every other token it is the original introduction that produced this token, with its raw fields, their readings and its original row proof. Include its typing and equality to the input at the asserted type. Retain the component records of a pair and up, and the type record of a quote. The introduction can have been reached by several eliminations. Passing a result on composes **both** equations, transporting typings along the saved comparisons. This extra record permits application of a raw closure even when readback has changed its label.

Prove the lemma by induction on the trace including all additional calls. A dead marker keeps the input. At a live position, atomic row, rigid formation or introduction use assembly, exposing an introduction by reflexivity. At a stuck frame the principal reading is neutral by induction, so assembly gives a neutral row, including the no-forced-position test for evaluation. A stuck decoding gives a normal type by the same argument.

For up, first expose the raw up regardless of its reading. If the argument's **normal representative** is not headed by down, assemble as usual. Otherwise it is $\mathrm{down}_B(p)$ with $p$ normal neutral. Generation of its typing at the expected $A$ gives $B\equiv A$. Replace the up argument by that reading and its label by $B$, compute the matched inverse and change back. The result is the neutral $p$. This preserves the exposure record of the up token. In the other direction a computational down seeing up uses its raw exposure and lift alignment, then returns the stored input record. Thus an up with neutral reading can still feed down without a false assumption about its reading's head.

For a computation replace the principal by its exposure using its comparison. Use §4 alignment when needed. Each following matched root uses C2a §2, with endpoint typing obtained from the premises and Cut. Compose the replacement, root and recursive equations.

* At application use the lambda's product label on the elimination. The unchanged argument converts by the domain comparison. The root gives exactly the raw body with that argument inserted. Use its typing for the extra trace. At projections change the sum label and use the stored component. For the second component the equation of the first projection to the first entry converts the dependent result by functionality.
* At $J$ let the exposure be reflexivity at $c:C$. The two identity labels give $C\equiv A$ and $c\equiv a$, $c\equiv b$ after conversion. Change $b$ to $a$ by the composite. Reflexivity congruence converts the exposed proof to reflexivity at $a:A$. Rebuild the dependent slots in this order, comparing the motive instances at the old and new two entries as in §4. The branch and motive stay as written. Now the root matches literally and the branch record gives the answer.
* At opening replace the parent input there and align the annotation to the box's fresh-child type. The root gives exactly the raw child body weakened by the local projection. Use this typing for the extra trace in the actual child. The parent argument is never weakened by local child entries. At decoding a quote use its exposure, the level from the universe and the stored formation record after the decoding root. There is no inverse quote rule.
* At a forced evaluation work directly with its written label. Cut the chosen prescription typing along the certified insertion and use the arbitrary-section equation. This is exactly the input of the additional call. At an unforced evaluation of a section closure replace the section with the exposure and change the evaluation label to its problem. Equal patterns imply the same domain and forcing tests. The original tuple therefore inserts into the exposed body. The matched root supplies precisely the required typing for that call. Both cases transport the returned record to the original body instance.

These cases cover every return in §3. In particular no extra trace is required for reading a branch that was computed in the field traversal. All proofs above are trees built by row constructors, the indicated finite structural transformations and composition. At no point is an inferred conversion sent back to the evaluator.

## 6. Decision, stability and a forcing computation

    normalize(p)
        verify certificate and exact requested judgment
        tr = force(delay(subject(p),identity))
        return read(tr,p)
    convert(p,q)
        verify both certificates and literal parallelism
        a = normalize(p)
        b = normalize(q)
        if a.tree differs from b.tree: return different(a,b,firstDifference)
        e = compareNormal(a,b)
        return equal(compose(a.equation,e,inverse(b.equation)))

Totality on this domain is proved in conversion-totality. Equal trees give an equation by §4 and transitivity. If the endpoints are equal their two witnesses are equal by §5 and transitivity. N §8 forces identical trees. The negative certificate consists of both normal representatives, their equations and the mismatch. Its mathematical justification uses uniqueness, with no new C1 disequality rule. This construction also gives idempotence on readings. It preserves the distinction of a variable from its expansion, including a universe variable from the quote of its decoding.

For any typed substitutions $s,k$ write $Q$ for the resulting tree and $m$ for any returned typed representative. Then

$$
Q(m(u[s])[k])=Q(u[sk])=Q(u[s][k]).
$$

Cut the returned equality along $k$, use the raw composition law and apply the proved criterion. This also covers equal lists by C2a Lemma 4.1, normalization of entries in prefix order by functionality, and the mixed order of term and shape replacement with the entries pulled back by structural §5. Iteration works through all lock words. The equality is of recomputed trees. A plain syntactic action on previously neutral trees would miss the following example.

In a directed block use free $r,d$, $a=\mathrm{quote}_0(1)$, and a section variable $s$ on the full interval with constant family $\mathrm{Id}_{U_0}(a,a)$. Take the ordered patches $i=d$, $i=0$ and false, each prescribed by reflexivity at $a$. All overlaps use reflexivity on the restricted terms. Use $s@r$ as the proof in $J$ at these endpoints with constant motive $U_0$ and branch $a$. Decode the result. Initially neither live patch is forced, as shown by $r=1,d=0$. The trace ends in a neutral evaluation, a stuck $J$ and a decoding. The third formula remains in the label with a dead term field. At $r=0$ with free $d$ only position two is forced. Its reflexivity releases the branch and decoding gives unit. Further setting $d=0$ makes both first positions forced. Replay selects position one and still gives unit by the overlap. The direct composite has exactly this forced list. In contrast the ordered problem still has three positions wherever its label is read at a live base. At a dead base the entire comparison stops only after checking its input certificates.
