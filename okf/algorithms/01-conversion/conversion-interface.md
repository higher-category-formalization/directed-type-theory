---
type: research-note
title: "Evidence interface and implementation checks"
---

[C1 algorithms](../index.md) · [Proof-producing directed NbE and conversion decision (replacing K §2 enumeration)](index.md) · Next → [conversion-evidence](conversion-evidence.md)

# Evidence interface and implementation checks

## 1. Proposed Lean boundary

The following signatures specify data and obligations for a Lean implementation. They do not assert a formalization.

    checkProof : Request -> ProofDAG -> CheckResult
    checkTree  : Certified -> NormalTree -> Bool
    normalize  : Budget -> Certified -> Outcome Reading
    compare    : Budget -> Parallel -> Outcome Verdict
    checkEqual : Parallel -> ProofDAG -> CheckResult
    checkApart : Parallel -> Reading -> Reading -> Position -> CheckResult

A Request contains the literal stack, mode word, judgment and indices. ProofDAG contains finite backward references for rows and their explicit premises, including prefix validity, result formations, conversion steps and the witness proofs for marks. CheckResult distinguishes checked evidence, rejected evidence, unsupported format and exhaustion. Certified pairs the request and DAG with successful proof checking for that exact request. Parallel contains two such records after a literal comparison of stacks and levels or of stacks and common type, up to naming. Externally check these records or construct them through checked proof operations. No public constructor trusts a claimed success bit.

Reading contains a normal tree, a certified representative and a proof DAG from the exact input to that representative in the input judgment. Verdict is an equality DAG or two readings and the first differing position. Position includes a mismatch of a node's arity or recorded pattern data, with a root difference permitted. Outcome separates a completed value, invalid input, unsupported request, exhaustion and an internal invariant failure. An unbounded mathematical implementation on certified core data has only completed outcomes by the two proofs.

* Reject missing or forward proof references, bad scope, malformed data in a known schema, failed local checks and nonparallel endpoints as invalid. Failure of a particular submitted certificate does not decide existence of another.
* Return unsupported for a foreign schema, an unimplemented signature extension or a request to infer omitted data on this interface. No frozen C1 row needs this outcome. If the supported request is an **annotated checking** problem, K first constructs endpoint proofs or rejects that decorated request.
* Charge traversal, natural number work, chain loops, allocation, expansion, proof building and verification against declared limits. An interrupted check remains inconclusive. Never infer inequality from cutoff, missing support, or an impossible internal head. An internal failure on valid data signals an implementation defect.

The independent checker locally verifies finite explicit C1 derivations as in C2a §1 and N §9. Check every reference in the required judgment including binder scope, raw inserted result and literal parameters. Recompute scoping, replacement, entailments and computation side conditions. Check each constructor with its premises, including both typed endpoints of an equation, the literal repeated labels of each matching root and the designated position of a boundary root. Expand structural macros into primitive rows before handing off. Induction in topological order gives derivability from successful verification. Conversely a finite C1 derivation in premise order passes by induction on its rows. No trace constructor or normalization theorem is admitted as a proof node.

For checkEqual use this verifier at the requested endpoints. For checkApart verify both formation or typing records and both reading equations, then recompute both trees by the finite normal grammar on the representatives and confirm the indicated first difference. Grammar checking descends only through stored fields in their actual scopes, tests neutral principals and the up exception, and rejects any forced neutral evaluation. It stops at dead occurrences only after proof checking. By N §8, an input equality composed with the reading proofs would make these normal trees identical. Thus negative checking additionally needs that metatheorem. It does not encode an internal negation. Neither checker invokes the evaluator.

K §§2–6 first constructs the two formation or typing proofs at every comparison call by smaller written checks and direct proof operations. In particular At compares the synthesized type with a formed expectation before it changes the term's type. Overlap compares two already restricted typings and safety compares a typed generator with a typed observation. Replace just EqualTypes and EqualTerms by compare with the same orientation. Every positive answer supplies the same judgment needed in the next row. The proof of correctness of these two calls uses no K synthesis or search for safety. Thus K's induction on the written request is unchanged, including failure on an ill-typed input. A later evidence consumer must likewise pass the endpoint derivations and any supplied equality as a proof, with the latter checked directly when it is used. Being able to normalize does not produce the missing typing of a witness.

## 2. Sharing and measurement

A simple implementation expands raw substitutions and uses a tree stack for the program in conversion-machine §3. A second implementation uses immutable captured lists, a stack of pending field and return frames, and memo tables. For example use the following procedure.

    compute(suspension)
        k = exact source stack and expanded raw subject, with sort
        if completed trace at k: return it
        run one program clause, requesting each child via compute
        store the completed trace at k
        return it
    replay(trace,p)
        cache by trace, exact input judgment and proof identity
        perform read using p, sharing only completed records

It is also sound to key a suspension by its original tree, target and source and the entire raw environment up to names, since equality of those data implies equality of the expanded key. Include prefixes and all guard and letter information. Exact keys can be implemented by hash-consing with full collision checks. De Bruijn positions are local to a block. The proof cache preserves distinct evidence choices even at identical subjects. Never share mutable patch decisions across a change of list. Do not key by a term's normal tree or by a shape truth vector in place of literal raw labels. A tree marker alone has lost its typed field.

Unfolding a completed entry yields a trace for the literal call by induction on insertion order. An exact hit thus substitutes a finite trace with the same deterministic transitions. In replay the cached evidence has the same judgment and provenance. On verified input an active repetition of a full computational key on one call path is impossible by the decreasing least heights of conversion-totality §5. Unfolding a proof DAG likewise gives a finite derivation. These facts permit sharing even when two positions with equal prescriptions remain distinct loop entries.

For a run retain counters for distinct materialized call keys, hits, individual evaluated chain tests and their lengths, replacement nodes traversed and allocated, and proof nodes and edges generated and retained. Separately count expanded occurrences by assigning each node one plus the sum of its children's counts with multiplicity in topological order. For $k$ coordinates a direct chain generator before filtering considers at most

$$
\sum_{m=1}^{k+1}2^{km}
$$

lists at one test. Each surviving list needs at most its length times the expression and formula tree work plus the coordinate comparisons. Include the scope of a test in any cache key. The display bounds a local loop only. The raw argument of an application can be duplicated and re-entered, and explicit Cut can duplicate whole proofs. There is no polynomial or elementary total bound claimed.

For K §9 traverse all retained proof and request roots including given proof inputs, origin positions, instructions retained as evidence, and requested intermediate records. Record rule occurrences, actual declaration lookups with prefix identities, signature symbols, written and calculated levels, and maxima. For union data combine shared children's records once, retaining references to recover occurrence counts. For a negative answer count both representative proofs. Intermediate proof construction can use a higher level for quotation in a list comparison, so measuring input levels alone would understate the cost. Distinguish actual retained support from transient allocation and from a minimal derivation.

## 3. Worked replay across a lock and a fixed guard

At a directed parent take independent coordinates $r,d$ and a declaration $z:D$. Use the letter $R$. In its fresh child set $c=\mathrm{quote}_0(D)$ and $c'=\mathrm{quote}_0(\mathrm{El}_0(c))$. Both have type $U_0$ and $c'\equiv c$ by decoding and quotation congruence. At the parent let $B=M_R U_0$, and let $b,b'$ be boxes with child bodies $c,c'$ at that label. Thus $b'\equiv b:B$. All child data here are closed relative to the child.

Let $E$ be the fixed interval problem with family $B$, one patch $i=d$ prescribed by $b$, and observer the weakened $z$ under $y:B$. The variable $s:E$ can be evaluated at $r$. In an actual reversal child with additional coordinate $q$ form

$$
T=\mathrm{El}_0(\mathrm{open}_R(U_0,\mathrm{ev}_E(s,r))).
$$

At the parent $r=1,d=0$ refutes forcing, so evaluation, opening and decoding are all stuck. Restricting only the child by $q=0$ leaves this parent call unchanged. Restricting the parent by $r=d$ and lifting to the child now forces the patch. The selected record exposes the box $b$, opening enters $c$ along the local projection, and decoding returns $D$. The certificate is the cut boundary equation under opening congruence and decoding congruence followed by the two matched roots. It never uses a child coordinate in a parent expression. The variable's fixed tag supplies no safety conclusion.

For a separate calculation in the parent before restriction, let $E'$ replace $d$ in the formula by $d\cap1$ and the prescription by $b'$. Abstract the constant body $b'$ at $E'$. Agreement is reflexive. Use the fixed alternative with base witness $z$ and reflexivity over the domain. This section can be evaluated with label $E$ by the constrained change and the box equation. The formation readings agree since $d$ and $d\cap1$ have the same vectors at the base and $c'$ reads to $c$. Evaluation at $r$ forces no position, so it enters the raw body $b'$ by alignment. Concretely, in the evaluation label introduce $u=d$ in the base and use $i=u$ with prescription $b$. The section converts there to this label by the type change of C2a §5 and the weakened box equation. Inserting $d$ and $d\cap1$ compares the two evaluation terms by C2a Lemma 4.1. Change the prescription by the box equation using literal congruence. The elimination now matches $E'$ and returns $b'$ by beta. Reading the child inside the box decodes $c$ and returns $b$ as normal representative. On the restriction $r=d$ the direct boundary computation at $E$ instead returns $b$. The comparison is witnessed by the same box equation. Throughout, rebuilding the abstraction retains its base witness and composes the observer equation on the entire domain. This computation uses no derived safety rule for a fixed section.

## 4. Formalization obligations

Implement indexed syntax and the premise checker, substitution on open derivations, conversions of telescopes, and expansion of constrained label changes. Prove the chain procedure, the exact grammar and its comparison assembly, the clocked trace semantics and replay lemma. For totality formalize the decorated structure construction, including size bounds and semantic equality, or supply a separate proof of accessibility for this same evaluator. For the negative checker formalize normal uniqueness. Finally prove DAG unfolding, memoization and budget refinement and the caller invariant for K. The independently checked positive output can be used with just the explicit verifier and its soundness proof. No Lean execution or machine proof is claimed here.
