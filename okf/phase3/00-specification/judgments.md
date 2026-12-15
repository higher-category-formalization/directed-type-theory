---
type: research-note
title: "Reviewed rules · Common syntax, contexts, judgments, substitutions, locks, formation and inference rules"
---

[Phase III](../index.md) · [Common specification (8c97f8ab716bc372)](index.md) · Next → [equality-policy](equality-policy.md)

# Common syntax, contexts, judgments, substitutions, locks, formation and inference rules

## C1. Annotated calculus

Use finite trees with binders up to fresh names. Scripts may share earlier trees. Brackets are explicit finite environments executed by simultaneous capture-free replacement, never a conversion search. Record every formation parameter on introductions and eliminations, including binder bodies of types, levels, lock, motive, ordered patches and observer where applicable. Certificates for premises are derivation data. The judgments are context validity, shape map and entailment, substitution, $A$ type at $n$, $t:A$, type equality at one level, term equality at a common type and $\mathrm{Safe}(t)$.

A context starts with a block in flat or directed mode. Append blocks by letters $C$ from flat to directed, $H,Q$ from directed to flat and $R$ from directed to directed. A letter denotes the **left** action on contexts. Each block has a finite shape list with one tope, then a telescope of distinct term names with types in successive prefixes. Empty data give the fresh block. Only the active block supplies ordinary variables. Append a term or extend the active shape list by fresh coordinates and conjoin a guard, retaining the telescope by weakening. Write $\Gamma.\mu$ for a fresh locked block.

Flat shape lists are empty with true guard. Directed expressions use local coordinates, $0,1$, meet and join. Topes use inequalities, true, false, conjunction and disjunction. On a nonempty increasing chain of Boolean tuples evaluate expressions pointwise, an inequality on the entire chain, then the logical operations on the resulting truth values. Entailment tests all such chains, ignoring consecutive repetitions. Equality of expressions tests both inequalities. A shape map supplies expressions for target coordinates entailing the target guard after replacement from the source guard.

A substitution $\Delta\to\Gamma$ preserves the mode and letter sequence. In each block give a shape map and for each target declaration $x:A$ a term at the substituted $A$ over the source through the end of that block. Use only earlier target entries for $A$. Under a binder retain its variable, under a restriction retain the entries, under a new lock append an empty block map. On a premise at a shorter stack truncate. Identity, projections, pairing and composition denote these lists. A locked substitution can always be followed by local weakening. No exchange through a lock.

## Local rules

Use the following schemas in a block. Lookup uses the declared type weakened to the block end. Type premises for all annotations and results and typing premises for both sides of equations are explicit. Under a binder first form its domain. Each judgment about a face is made in the corresponding restricted scope. The structural proof gives the precise premise convention.

* Unit has element $\ast$. For $A$ and $B$ over $x:A$, form $\Pi_{x:A}B$ and $\Sigma_{x:A}B$ at the maximum level. Abstract a body $b:B$ or apply $f$ to $a:A$ obtaining $B[a]$. Pair $a$ with $v:B[a]$ or project $p$ to $\mathrm{fst}(p):A$ and $\mathrm{snd}(p):B[\mathrm{fst}(p)]$.
* Form $\mathrm{Id}_A(a,b)$ at the level of $A$, with reflexivity at $a$. For $F$ over $y:A,p:\mathrm{Id}_A(a,y)$, $d:F[a,\mathrm{refl}(a)]$ and $e:\mathrm{Id}_A(a,b)$ take $J(F,d,b,e):F[b,e]$ with $A,a$ recorded.
* From $A$ in $\Gamma.\mu$ form $M_\mu A$ in $\Gamma$ at the same level. Box a term there. For $t:M_\mu A$ in $\Gamma$, take $\mathrm{open}_\mu(A,t):A$ in $\Gamma.\mu$ with any local shape and term suffix, weakening the result. The arguments $A,t$ live in the fresh child and parent respectively. Modal declarations abbreviate variables of modal type.
* $U_n$ has level $n+1$. Form $\mathrm{El}_n(a)$ at $n$ from $a:U_n$ and $\mathrm{quote}_n(A):U_n$ from $A$ at $n$. Form $\mathrm{Lift}_n A$ at $n+1$ with explicit maps up and down. A specified coercion $x:A.b:B$ to a type $B$ in the base context acts on $a$ by $b[a]$. Retain the map. Canonical forgetting is described in the structural proof.
* The directed signature for C1 has a closed marked type $D$ at zero, a family $P(t)$ at zero for $t:D$, and $w(r):D$ for a shape expression $r$. These are parameters, without eliminators. $\mathrm{Safe}(w(r))$ holds. Safety transfers across term equality at $D$.

## Directed rules

Adjoin a tuple $i$ of fresh coordinates with guard $\psi$. In that scope form $B$ and a finite list $(\phi_j,b_j)$ with $b_j:B$ on $\phi_j$ and term equality on every pairwise intersection. A tag is plain or $f,m$ with observer $o:D$ in the domain scope extended by $y:B$. The resulting extension $E$ has the level of $B$. A marked lift is a section of the marked extension, including when $B$ is the fiber of a display along a given diagram. The domain tests all edges, with parameter fixed for $f$ and moving for $m$.

Abstract $v:B$ on the domain if $v\equiv b_j$ on each patch. For either mark require $\mathrm{Safe}(o[v])$ there on the **whole domain**, or for $f$ allow equality there to the weakening of some $d:D$ from the base. For $s:E$ evaluate $s@r:B[r]$ on a tuple satisfying $\psi[r]$. For $m$ conclude $\mathrm{Safe}(o[r,s@r])$. Use the same annotation $E$ on abstraction and evaluation. Safety concerns the entire context of the term. A mark provides no chosen filler. A directed arrow in $A$ uses one coordinate with true guard, constant body type $A$ and the two endpoint patches.
