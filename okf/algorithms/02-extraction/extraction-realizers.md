---
type: research-note
title: "Computing witnesses in the relative interpretation"
---

[C1 algorithms](../index.md) · [Search-free evidence-preserving direct extraction (refining X3 on full X1)](index.md) · Next → [extraction-certificate](extraction-certificate.md)

# Computing witnesses in the relative interpretation

## 1. Statement and design

**Theorem R.** For every strict certified input of extraction-basis §1 there is a terminating program producing a typed D coordinate in the class of the source. Given source safety at $D$ it also produces D safety for the answer. All auxiliary comparisons use only typed endpoints. No auxiliary derivation enumeration occurs. The program returns the subject of X3 after the final spelling pass.

Use G §§2–5 and O §§2–4 for the mathematical interpretation, rebuilt here with one extra predicate. We use classical sets, full syntax quotients, nested infinite Grothendieck universes through the finite levels needed and collecting room above as in G and N. The computation ranges over finite strings. In particular it never evaluates an arbitrary structure at a universe.

Here is the issue with recording proofs as extra components of the semantic **elements**. Agreement of two prescriptions specifies an equality of coordinates, with no equality of their derivations. The same issue occurs in identifying the two inputs of a motive at reflexivity. Instead allow a set of finite tokens at each element. Equal semantic elements permit all the same tokens. A token must implement certain partial recursive operations on certified inputs. These operations may return different proof trees for equal indices. This distinction also allows change of evidence upon restriction.

## 2. Finite data and semantic indices

Fix the strict problem, using O's slice even when the extras are empty. A live root world is an actual D context $Y$ of this signature with a list to $X$. Use the source context with frame and with the extras pulled back last. Maps are D substitutions in commuting triangles modulo list equality. Keep actual objects, including the structure list, and quantify over every concrete proof presentation of each arrow. After a nonempty word append only live shape blocks, with blockwise shape maps. Prefix, fresh lift and projection from a local block to the fresh one are available. Equality of arrow representatives changes no actions on classes. In particular the extras are retained by lookup with successive type conversions from the triangle. The projection square for opening holds by composition of the prefix and the unique empty local list. See O §2. Proof inputs for a concrete map contain its lists and validity data. Commutation can be a mathematical condition on calls, or checked with DEq. Projections in all generated worlds carry the composite structure list.

At the root write $L(t)$ for existence of a D map whose weakened sharpening has typed class $t$, allowing its proved display to vary within the required sharpened type class. Write $S(t)$ for existence of such a safe coordinate at $D$. In later words both tests are true. Define the following **token tests** for the proof, with actual D proofs checked by extraction-basis §1.

* An image record for $t$ is a D typing with its display formation as in $L(t)$. At the specific atomic type $D$ require a typing at $D$ itself. A safe record for $t$ includes a D safety proof at its recorded coordinate at $D$. In later words use a dummy record in both cases.
* The match with the source class in these tests is a mathematical relation. There is no need to pass a source spelling to the program. To use an image record at another specified D display, compare the two D formations by DEq and convert. They compare by O §2 and D3. At a specified coordinate transfer a safe record using DEq on both typings for the same reason. For a generic image field of a composite display the display is allowed to vary as above.

Use finite tagged records and closures, implemented for example by indices of partial recursive functions with finite captured arguments. Fix their evaluation relation (existence of a finite deterministic execution) before defining any predicate. An arrow input supplies its source world. Write $1$ for a concrete identity. For a structure $A$ at a world $W$, add a set

$$
R_A(v,t,x)\subseteq\mathbb N
$$

for every $v:V\to W$, term class $t$ at that index and semantic element $x$ there. Codes in this set are local tokens. Restriction of structures precomposes $v$. A family program $P$ for $x$ at the present world must, on every concrete $k$ into it, terminate with a token in the corresponding set for $t[k],x[k]$. Thus $P|k$ is implemented by $l\mapsto P(kl)$. No restriction function on arbitrary single tokens is assumed. A local condition below is always at the current world, using the structure already restricted there. It may quantify over arrows into that world, never over the spelling of the arrow used to reach it.

## 3. Interpretation with token sets

Rebuild G's structures and elements, ranging over these enriched structures throughout. Keep G's membership conditions and operations on elements. Add the following local sets to each type constructor. In this description a call required to give a token includes termination. At positive numerical levels a head flag with no test can have a common dummy value. Numerical level is independent of polarity.

1. At unit, $D$, $P$ and the frame's atomic decoding require an image record. At paths and at universes use a trivial token. In particular a semantic code element is still an entire enriched structure on its decoding. Quote stores the structure and decode projects it. At Lift use the underlying set at down. At a modal type require a family program for the element on the opening in the fresh child, accepting all maps to that child.
2. At a product require a procedure $f(k,P)$ for every concrete $k$ and every class $a$, semantic argument $\alpha$ there and family program $P$ for it. The output must be a local token for the corresponding application entry. The procedure receives just $k,P$. At a sum require two local tokens for the projections in order, using the first semantic projection in the second structure. At level zero also require, for either constructor, a flag carrying an image record for the whole term or asserting that the class has a C1 introduction representative of the corresponding kind. The latter test is a proposition about the class. The flag is a finite tag.
3. At a relative section require a procedure $s(k,r)$ producing a local token at the array entry for every admitted concrete tuple at $k$, **including forced tuples**. For a moving tag at every level also require a procedure $m(k,r)$ producing a safe record for the observation on that evaluation. At level zero require the image or introduction flag as above. For a fixed tag with the introduction flag there, require one of the following tagged data.
   * A procedure as for moving, on the entire domain.
   * An image record at $D$ at the present base for a class $d$ whose pull to every $k,r$ is the observed class. In later words allow a dummy carrying the same existential condition on $d$.

There is no safety test for a fixed image token. For a fixed high-level section no additional test is used. The procedures and flags are independent of the particular witnesses of G's disjunctions. An introduction flag at a fixed low section must satisfy the extra condition even if the section is also in the image.

**Justification of the enriched interpretation.** A general structure is allowed arbitrary such subsets indexed on its elements. No computability test is imposed on semantic restriction maps. Tokens, certified maps and programs are bottom-small. Subsets and assignments at the prescribed small indices fit the structure size bound of G §2, and the collection of level $n$ structures fits at the next level. Constructor clauses use only sets on already supplied structures, even the universal test on argument programs of a product. No predicate is defined by running a program recursively on a semantic type.

For precision, the old semantic elements at atoms are singletons on the image condition, at paths singletons exactly for equal endpoints with equal endpoint elements and the reflexive proof class. Products are compatible arrays on all restrictions and realized arguments, sums are successive elements, locks use the fresh opening, sections are compatible arrays on tuples with prescribed entries on forced patches. Keep the level-zero image or introduction conditions at every restriction, the moving safety condition and G's two fixed introduction alternatives. The new sets are structure fields only. The clauses precompose exactly. For products the domain after any composite has the same sets at all further tests, hence the same family programs. For a sum the first semantic element is unchanged before computing the second predicate. For a section changed label representatives have identical tuple and patch tests by chain substitution, equal observer classes by functionality, and identical entry structures. The fixed alternative tests the observed classes along all later maps from the current base. For a lock the child over a restricted parent uses the fresh lift and its further restriction to a test is along the map with that prefix and empty local target. This identifies the entire required family test. At a universe precomposition acts on the whole structure, including its sets. Thus equivalent constructor inputs give identical structures, with no equality of programs required.

Here are details of the use of G4. In the recursion over stored syntax, at a binder supply all semantic arguments, at a tuple all admitted instances and on a patch only those forcing it. At a lock lift the old list and at an opening take its prefix for the input. Inserting a realized list gives identical data to precomposing these calls. Indeed extending by an actual argument after composition has the same earlier entries and last argument as composing with the lifted list, twice for a motive. Tuple substitution preserves each test on image chains, and adding a body value to that substitution gives the observer instance. At a lock the two lifts compose and at an opening the projection square gives the same child index. Induction on stored fields therefore gives identical families, including the new sets by the preceding calculation. This proves the action assertion without attempting an execution of any token.

Induct on open proofs at realized environments. Arbitrary binders use the smaller judgments at the enlarged lists just described. Product and section introductions use the body arrays, imposing the introduction alternative. Agreements and overlaps identify whole semantic entries by the equality premises, safety gives $S$ and a fixed base premise gives its $L$ and the equation at every further tuple. Pairing uses the two successive entries. Application, projections, evaluation, opening and decoding read entries, so beta and decoding preserve all the data. Boundary computation uses the prescribed whole entry, also for a variable. A realized path identifies the two lists into its motive, so the branch gives the lifting element. Both shifts keep the element. Safety at a line follows from its D proof, at a moving elimination from the array condition, and transfers preserve the class. Constructor congruence uses the preceding action calculation on the common premises. Conversions use identical structures, and false local equations have no live tests. Identity, symmetry and composition preserve the assertions. This proves G4 for the enriched construction independently of any program totality assertion.

The same check is necessary at O's extra declarations. Apply O §3 to this enlarged notion of structure. In extending a code on a sieve, at a covered index take the prescribed fibers, restrictions and token sets there. At an uncovered index the fiber is empty so there is no token set entry to provide, and restrictions out of it are unique. Compatibility on a sieve gives precisely the entire given structure after restriction to a covered arrow. This construction precomposes. For products prescribe the restricted applications on the pulled sieve and extend in the body, for sums extend the first then use that element for the second. For locks use arrows whose prefix is covered and pull along local projection, recovering the given entry on a fresh lift. For plain sections adjoin all arrows forcing a patch to the pulled sieve and prescribe that patch's semantic entry there. Two prescriptions agree by the interpreted overlap, and an old entry agrees by the array law. This union pulls back exactly even when forcing first occurs later. The body extension therefore produces compatible entries. These are all admissible constructors and none has a low-level introduction test. This gives the required semantic extensions. Programs for them will require no sieve input.

## 4. Executing the source proof

Use a realized environment and keep computationally only its concrete world, blockwise shape maps from the world into the source syntax and a family program for each term entry at its prefix. A program need not be accompanied by a raw C1 argument. The semantic class and element are universally quantified in the correctness proof. Restrict the environment by composing the shapes and precomposing each program with the corresponding prefix. Append an ordinary argument by its family program. For a domain or face insert an admitted tuple into the shape list. Denote these operations by restrict, add and tuple. A concrete shape expression evaluated through the current list is written shape. Fresh adjoins empty data in a fresh child. A later local projection to that child has the current parent as prefix.

The following interpreter consumes a checked typing or safety derivation. A call to T returns a local token. A field stored as a function below is delayed. Only the tested data are needed. In particular dummy flags can be used above zero. A base alternative at a later word uses a dummy. The introduction flag itself can be set uniformly even at higher levels when ignored.

    Fam(p,E) = closure k => T(p,restrict(E,k))
    T(conversion(p,e),E) = T(p,E)
    T(lookup x,E) = E[x](1)
    T(star or line,E) = D typing of star or w(shape(r)), dummy later
    T(quote or reflexivity,E) = trivial
    T(up(p) or down(p),E) = T(p,E)
    T(lambda(b),E) = (intro, closure (k,P) => T(b,add(restrict(E,k),P)))
    T(app(f,a),E) = T(f,E).apply(1,Fam(a,E))
    T(pair(a,b),E) = (intro,T(a,E),T(b,E))
    T(projection(j,p),E) = T(p,E).component(j)
    T(J(A,a,N,d,b,e),E) = T(d,E)
    T(box(b),E) = Fam(b,fresh(E))
    T(open(t),E) = T(t,parent(E))(localProjection)
    T(abs(b,mark),E) =
        value = closure (k,r) => T(b,tuple(restrict(E,k),r))
        if moving or low fixed using safety:
            evidence = closure (k,r) => Safe(mark.proof,tuple(restrict(E,k),r))
        if low fixed using descent:
            evidence = base(T(mark.baseTyping,E))
        return intro with value and applicable tagged evidence
    T(ev(s,r),E) = T(s,E).value(1,shape(r))
    Safe(line(r),E) = D line safety at shape(r), dummy later
    Safe(transfer(p,e),E) = Safe(p,E)
    Safe(moving(s,r),E) = T(s,E).safety(1,shape(r))

Safety and fixed inputs here refer to the actual premise derivations at the observer composite and at the base. Use the declared level of the whole label. The inherited earlier and later blocks in parent and fresh are exactly the premise convention of structural §1. Every applied closure receives a finite argument. For example an erased product argument need only be passed by a closure capturing a proof and environment. A later request by a negative function can actually read it as a D coordinate. Terms in a code or motive, erased endpoint data and equality proofs have already been checked. They can influence the semantic type and the final source equation even when this pass makes no call on them.

**Execution lemma.** T terminates with an allowed token at the interpreted element, Fam is a family program, and Safe terminates with a safe record at the interpreted class. Prove these assertions simultaneously by induction on the given proof, universally over the environments above. Restrictions preserve the hypotheses by program precomposition and the semantic action. The local conclusion at every restricted environment proves the Fam assertion. This uses no recursive call on the current proof to establish its local conclusion.

Lookup is the family hypothesis. Star, line, reflexivity and quotation satisfy the atomic or trivial tests. Shift and conversion preserve the required set. For lambda, every allowed call extends the restricted environment by a family program. The body induction hypothesis gives an execution there. Semantic beta places the result in exactly the required set. The lambda itself witnesses the flag. Application uses the function predicate on the argument family supplied by the smaller argument proof. The pair predicates and projections use the two smaller results and semantic first projection computation in the dependent type. For lifting, the proof input has the path interpretation by the semantic theorem alone. Consequently the endpoint elements coincide, the proof is the reflexive class with its unique element, and even the enriched motive structures at the two lists are identical. The branch execution suffices. This works for code-valued motives. For a box use body induction after every map to the fresh child, restricting parent programs by prefixes. Opening calls this program on the local projection and reads exactly the required entry.

At an abstraction every admitted call uses a smaller body proof at a realized tuple. Beta identifies the answer with the evaluation entry. At a forced tuple the agreement premise identifies that element with the prescribed one. For moving or fixed safety the smaller safety premise supplies the procedure on **all** such calls. For low fixed descent the smaller base typing is at $D$, so the token is an image record there. The checked equation identifies the observation with its pull at all tests. At a later word G4 supplies that existential fact. Evaluation reads the value procedure even on a forced face. No demand is made for equality of its token with the token obtained by executing a prescription. The moving rule reads the separate safety procedure even there. A safety transfer changes no required class. This proves the lemma. In particular the interpreter never replaces a safety proof by a test on the normal observation.

## 5. Supplying and reading programs at D displays

Realize the frame as in G §5. An applied frame symbol gives the atomic structure with image tokens. At each incomplete application the result product is at level one, so the procedure can ignore its input and return the program for one fewer remaining argument, ending with the trivial universe token. This works on arbitrary realized arguments. For an admissible extra, obtain its semantic element as in §3 on the empty sieve. Generate tokens by the following recursion on its parse, valid for **every** element there.

    Dummy(U) = trivial
    Dummy(Pi A B) = high flag with apply(k,P) returning Dummy(B)
    Dummy(Sigma A B) = high flag with components Dummy(A), Dummy(B)
    Dummy(M A) = closure k => Dummy(A)
    Dummy(plain E) = high flag with value(k,r) returning Dummy(body)

The shape of a parse is unchanged under insertion. Induction on it proves all local and further calls valid. In particular no test on a decoded class follows from the trivial token for its code. The actual structure selected at that code remains in the semantics. This separates extending an opaque code variable from postulating an element of its decoding.

For D displays over the frame the semantic fibers remain subsingletons at arbitrary realized lists. Atoms and paths have this property by construction. Arrays are functions with subsingleton outputs, and in a sum equality of the first elements identifies the second fiber. The new sets are fields of structures. They introduce no choice of witness into the elements.

The next two operations are simultaneous on a sign parse, **at a D substitution whose sharpening has any realization with these frame data**. Work at the pulled display, retaining its formation and the parse of the original display. Down takes a local allowed token for a realized term at a positive display and returns a D typing with that class. Up takes an arbitrary D typing at a negative display, realizes its class and produces a local token. The computational output of Up is just the token. Make a family from Up by cutting the display and typing along each requested arrow and invoking Up there. Realizations for these cuts coincide with restrictions by the subsingleton property. Here is the program, writing At for the typed image conversion of §2.

    Down(B,t)
        if atomic or t has the image flag on a product, sum or section:
            return At(B,image data)
        if path I_A(a,b):
            e = DEq(a,b)
            return constant path at a converted along e
        if product Pi A C:
            extend world by A, with projection k and variable x
            P = family from Up(A[k],x)
            d = Down(C,t.apply(k,P))
            return transpose(d)
        if sum Sigma A C:
            a = Down(A,t.first)
            b = Down(C[a],t.second)
            return pair(a,b)
        if section:
            take generic domain projection k and tuple r
            if domain dead: use converted star, false agreements and line transfer if marked
            else:
                b = Down(body,t.value(k,r))
                compare its restrictions to every prescription by DEq
                if moving or fixed safety: transfer t.safety(k,r) to observation(b) by DEq
                if fixed descent: compare observation(b) to pull of t.base by DEq
            return the indicated transpose
    Up(B,d)
        if atomic: return d as image record
        if product Pi A C: return image(d) with procedure
            (k,P) => a = Down(A[k],P(1))
                     return Up(C[k,a],apply(d[k],a))
        if sum Sigma A C: return image(d) with
            Up(A,fst(d)), Up(C[fst(d)],snd(d))
        if section: return image(d) with
            value(k,r) => Up(body[k,r],ev(d[k],r))
            if moving: safety(k,r) => D moving rule on d[k],r

All expressions in proof positions mean actual proof operations. For example the typing of an inserted observation uses cut on its supplied typing with the just-built body. The path endpoints are already supplied by the display formation. A fixed descent token at this root is a D typing at $D$ obtained at the base before extending by the tuple.

**Proof.** At atoms the assertions follow by the definitions, and at paths by the semantic path test and equality reflection on the given endpoints. Any whole image record works by typed conversion. For negative products first construct the semantic array on *all* realized arguments. By the semantic positive assertion for the smaller domain there is a D representative of each argument even when no family program is supplied. Extend the realized D list using that representative and the given semantic element. Negative reflection in the smaller body realizes the D application. Its element is unique, hence the array is compatible and requires no choice. For arguments with programs the displayed procedure computes this result with an allowed token by the two smaller operational assertions. For a negative sum use the two projections successively. For a negative section every D evaluation reflects in the smaller body. Compatibility and agreement with the specified whole elements follow by the subsingleton property and the D boundary law. The two displayed procedures give its tokens and moving safety. No fixed evaluation rule was used.

For precision the purely semantic positive assertion just invoked is G §5 rebuilt at the same time, without requiring tokens. Here and in the operational assertion, outside the whole image case use an introduction representative. For a positive product the generic variable reflects by the smaller negative assertion. Apply the semantic array to it, or call the procedure with the constructed family, then read in the smaller body. For the sum read at the two projections in order, extending by the actual first element. For a section use the generic tuple if live. The semantic array condition and O §2 with D3 give agreement of the D answer with each prescription. At a dead patch use typed false equality. For moving use $S$ there and transfer to the inserted observation, for fixed use the safe or base alternative. In the semantic proof these are existence assertions from G when outside the image. In the operational proof the flag selects an introduction with its actual required evidence even if a whole image would also exist. In either case the observed class agrees because observer insertion respects the body comparison. This proves success of each displayed DEq from independently constructed endpoint typings. At a dead domain all field equations hold by falsity and the observation agrees with the safe line at zero.

To see the class comparison for these introductions, align the representative's label to the required label by rigid injectivity in C2b §7, or by N §8 on their assembled normalized fields. Change binder declarations by identity lists. For a product the generic application computes to the transported body. Exchange the last fresh variable with the pulled extras by the inverse projection lists of O §2, possible because each block depends only on the old D coordinates and its own predecessors. Thus transposition congruence gives the representative itself. For a pair use both projection computations and functionality at the first entry. For a section transport the representative's agreements along the patch equations and its mark along the inserted observer equation, keeping any base witness. C2a §§4,5 permit the label change including its pattern leaves. Generic evaluation computes to the transported body, also comparable by falsity on a dead domain. Congruence therefore gives the original class. No eta equation is used. These arguments prove the two semantic assertions and the two operational assertions by simultaneous induction on smaller sign parses. In particular the semantic existence used for unprogrammed arguments never becomes an instruction to choose a D proof.

## 6. Closing the run

At a live identity world construct the realized environment in order. Use the frame procedures, then each negative declaration's variable by the Up family, then the extra variables by the semantic extension and Dummy families. Run T on the supplied proof and Down on the positive display. By §§4–5 this gives the first typed D answer. For a dead root use the converted star directly. Apply extraction-basis §3 to obtain the X3 subject and D proof. For requested safety use Safe on the supplied proof and transfer to this answer by DEq, or use line transfer at a dead root. Sharpen and weaken the answer and use reviewed Convert against the original typing at the same source type. The class theorem proves success. Only this last comparison and the tree walk require source normalization. No call to K is needed inside the reconstruction.

For well-foundedness the interpreter, including the program combinators Up and Down, can be defined first as deterministic partial executions with a finite stack. The enriched semantic construction uses their finite execution relation only. Proof induction establishes termination for T and Safe in every adequate environment, even when a function supplied by such an environment is called. The sign induction proves the calls for reflection and readback, including that each argument family they pass meets the quantified termination test. Forming a closure is finite and does not execute all its possible calls. Thus the composite has a finite execution, proved independently of any bound. The least height of a successful call tree decreases strictly at every executed child by determinism. A clocked implementation can increase a depth bound on the same computation, with no alternative proofs tried. Structural proof transport and D comparison terminate by extraction-basis. This proves Theorem R.
