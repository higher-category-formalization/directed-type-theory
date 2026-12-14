---
type: research-note
title: "Dependent locks in simplicial directions"
---

[Phase II](../index.md) · [Dependent modal locks and reversal (S1)](index.md) · Next → [locks-reversal](locks-reversal.md)

# Dependent locks in simplicial directions

## 1. Statement and conventions

**S1.** There is a coherent dependent calculus with arbitrary strings of the four locks below, annotated comprehension, keys for using a variable behind later locks, dependent modal induction under any outer word, and polarized codes. It supports reversal at a *specified* variable with arbitrary earlier parameters. In the separated syntax every subsequent display and substitution reverses, including noncartesian maps of diagrams in the sense of maps with non-pullback naturality squares. For a reading with unchanged later directions use the fiber test in Reversal §2. For ordinary indexed categories with specified transport there is also a single-direction interpretation with a change from covariant to contravariant indexing, proved in Reversal §§3–4. In general neither a same-variance code nor all ordinary sections with fixed later directions survive. Codes §§1–3 and Reversal §§2–4 give exact tests and obstructions. The induction proving soundness and substitution is in §4 below. This is a redesign of the open modal syntax. It does not assert a judgmental model of every source axiom.

Throughout these S1 proofs **external choice absent, vertex detection absent, strict pullbacks absent** refer to Phase I dependencies. We work in ordinary universe mathematics. The split comparison in the dependency map is tagged separately. Take a Grothendieck $\infty$-topos $B$ at an inaccessible level $U$, with a $U$-small presentation and larger levels $V,W$ as in S6. Use its slices and finite iterations of small diagram topoi, in particular

$$
sD=\mathrm{Fun}(\Delta^{\mathrm{op}},D).
$$

One may also take $D=\mathrm{Fun}(P,B)$ for a small indexing category $P$ in the infinity sense. These are topoi by applying the accessible left exact presentation objectwise, and by the slice theorem. Use any small contexts and raise the level before introducing a large context. Index shapes, weights and the diagrams for the operations below are small. Products in slices and small limits and colimits stay at the working level. Codes use the next level, as detailed in Codes. No closure of a fixed smaller class under arbitrary large products is asserted.

In a mode $C$ a context is an object, substitution a map, a type an arrow to its context, extension its domain, a term a section in the slice. Write $\Gamma.A$ for extension. We keep the triangles, including in spaces of sections. Use the usual finite telescopes and their dependent sums and products, unit, paths, moving extensions with specified boundary comparison (S4 Moving §§1–2), and the code rules of Codes. Paths are relative diagonals. The total of all paths with the end free is equivalent to the original total via reflexivity, so induction is inverse restriction of sections along this equivalence, with the comparison at reflexivity retained. No induction on directed arrows is implicit. Allow constants in ordered signatures interpreted by such data, and external conditions with proofs invariant under the specified changes. Equalities below are canonical coherent identifications, with transport included, unless specified literal. This syntax keeps a derivation of a comparison. It has no rule equating arbitrary parallel proofs.

## 2. Locks and keys

Let a mode arrow $\mu$ from $D$ to $C$ denote an adjunction $L_\mu\dashv R_\mu$ with $L_\mu:C\to D$. A context $\Gamma$ in $C$ can be followed by a lock, giving $L_\mu\Gamma$ in $D$. The lock on a substitution is $L_\mu\sigma$. For outer $\nu$ and inner $\mu$ write $\nu\mu$ for the word with left action $L_\mu L_\nu$. A key $\alpha:\mu\to\nu$ uses $R_\mu\to R_\nu$, equivalently a map $k_\alpha:L_\nu\to L_\mu$. Indeed mapping $L_\mu Z$ into arbitrary $Y$, postcomposing the transpose with $\alpha_Y$ and transposing back gives precomposition with $k_{\alpha,Z}$ by Yoneda. This construction and its inverse by the other Yoneda lemma exhibit an equivalence of transformation spaces, with reversed composition on left actions. Whiskering follows by iterating the same mapping calculation. Thus diagrams of keys include the specified homotopies of their composites.

Here are actual adjunctions on $sD$. Write $c$ for constancy, $H$ for degree zero, $|-|$ for colimit, $K$ for the right Kan extension from degree zero. We have $|-|\dashv c\dashv H\dashv K$ since $[0]$ is initial in the indexing opposite, and $(KA)_n=A^{n+1}$. Take the following right actions and locks.

| name | $R$ | $L$ |
|---|---|---|
| flat | $cH$ | $c\lvert-\rvert$ |
| sharp | $KH$ | $cH$ |
| opposite | $r^*$ | $r^*$ |
| twisted arrows | $j^*$ | left Kan extension along $j^{\mathrm{op}}$ |

Here $r$ conjugates an ordinal map by order reversal on source and target. The ordinal sum $j[n]=[n]^{\mathrm{op}}\ast[n]$ acts on maps by reversed and ordinary blocks. Left Kan extension exists by the small comma colimit formula, whose cocones into a diagram are exactly transformations into its restriction. In particular on $\Delta[n]\otimes T$ it yields $\Delta[2n+1]\otimes T$ by evaluation, with $\otimes$ denoting copowers degree by degree. Opposite squares literally to identity on indices. It exchanges endpoints and min with max under the order identification of the reversed interval. The two-sort passage from $D$ to $sD$ by $c$ as right action also has the lock $|-|$, and $H$ as right action has lock $c$.

For clarity these actions realize the elementary mode relations in the source comparison. Flat after flat, sharp or opposite is flat, sharp after sharp, flat or opposite is sharp, and twist after flat is flat, by $Hc=HK=H r^* c=1$, $Hr^*=H$ and constancy. The keys flat to identity and identity to sharp are degeneracy and the list of all vertices. Their equations after whiskering follow by evaluation in degree zero, or by degeneracies on constants and the vertex list on $KA$. In particular the two whiskerings of each idempotence cell reduce to identity and flat of the vertex list and sharp of the degeneracy reduce to identity. The two block inclusions give twist to opposite and twist to identity. Reversing the joined ordinal interchanges its blocks and restores the same doubled map, giving twist after opposite identified with twist and exchanging the projections. Both projections on the degenerate simplex give the degenerate simplex. These verifications on indexing maps prove the projection and counit diagrams, with product identifications by their projections. Taking mates supplies the corresponding lock diagrams. No equation concerning preservation of arbitrary pullbacks by left Kan extension has been used.

## 3. The dependent calculation

For $q:E\to L_\mu\Gamma$ define the modal type $M_\mu q$ by

$$
\Gamma.M_\mu q=\Gamma\times_{R_\mu L_\mu\Gamma}R_\mu E
$$

using the unit. For every $z:Z\to\Gamma$ its maps over $\Gamma$ are naturally the maps $L_\mu Z\to E$ over $L_\mu\Gamma$ with base $L_\mu z$. This follows by taking the fiber of the mapping adjunction at the unit composite. In particular a term $a:q$ behind the lock gives $\mathrm{mod}_\mu(a)$, and a modal term gives back such an $a$, mutually inversely with their comparison paths. The universal such map is denoted $e_q:L_\mu(\Gamma.M_\mu q)\to E$.

Define $\Gamma,x:_{\mu}q$ to be this same representing context. Substitution into it consists exactly of $z$ and a term of $q[L_\mu z]$. This is the annotated pairing rule. In particular

$$
(M_\mu q)[\sigma]\simeq M_\mu(q[L_\mu\sigma]).
$$

Indeed a test over the source of $\sigma$ gives in both cases the map above with base $L_\mu(\sigma z)$. The lifted substitution on comprehensions is the one whose evaluation under the lock is the old evaluation followed by the map of pulled displays. This proves the evaluation square by transposition. The comparison $L_\mu(\Gamma.M_\mu q)\to E$ itself need not be invertible. For instance for flat at terminal base it is $cHE\to E$, which for the interval misses the nondegenerate arrow.

For a suffix after this declaration let $D'$ be the resulting context and $\lambda$ the composite of just its locks. Obtain $d:D'\to L_\lambda(\Gamma,x:_{\mu}q)$ by starting with identity, precomposing with projections at declarations and applying each new lock to the map so far. The variable with key $\alpha:\mu\to\lambda$ is

$$
e_q\circ k_{\alpha,(\Gamma,x:_{\mu}q)}\circ d:D'\to E .
$$

Its type is $q$ pulled back along the composite to $L_\mu\Gamma$. In particular there is no arbitrary projection through a lock. If a pairing substitutes $a$ for the variable over $z$, the variable becomes $a$ evaluated after the key on the source and the suffix projection, since $k_\alpha$ is natural on that pairing and $e_q$ evaluates its transpose. This also gives updates of earlier free variables in a dependent type by ordinary reindexing. A map across a different lock may use a supplied key as a substitution and then continue by lifting. No arbitrary exchange of locks is admitted.

Take $q$ over $L_\mu L_\nu\Gamma$. There is a canonical equivalence over $\Gamma$

$$
h:\Gamma,y:_{\nu\mu}q\longrightarrow\Gamma,x:_{\nu}M_\mu q .
$$

For every test, pairing on the left gives a map under the two locks. Pairing on the right gives the very same map by transposing the inner one. This proves the equivalence and identifies $h$ with pairing by inner introduction on the generic variable. Thus form **any** motive $B'$ over the right context, and require a term $b$ of $h^*B'$ over the left. Restriction along $h$ is an equivalence of section spaces, by transport along the equivalence of slices. Take its inverse at $b$ with the specified path and evaluate at the annotated pairing by $a:M_\mu q$ in $L_\nu\Gamma$. This is $\mathrm{let}$ with type $B'[a/x]$. If $a=\mathrm{mod}_\mu(t)$ the pairing is $h$ after pairing by $t$, so the retained path gives computation $b[t/y]$. With a suffix after the motive context, pull it back successively, applying the locks to the comparison whenever encountered. Each new map remains an equivalence by pullback or functoriality. The identical restriction proof works on this extended context. This includes motives whose values are codes and motives depending on decoded variables. Modal products binding $x:_{\mu}q$ are ordinary products over $M_\mu q$ with application to the transpose of the argument. Their computation follows from evaluation.

## 4. Simultaneous substitution theorem

For a derivation in this grammar, reindex all its inputs along a substitution of its free context. Under each binder lift the current map by comprehension, under a lock apply its left action, and under a change of direction apply the corresponding functor as specified in Reversal. The resulting judgment is valid and its interpretation is the reindexed interpretation. For terms this includes the comparison of their types. The comparisons preserve identity, composition, every displayed computation and higher diagrams of substitutions.

Here is the induction, including its coherence convention.

1. A declared context, type or term is interpreted by its data with the indicated prior arguments. Substitution precomposes these arguments. The empty list uses terminality. For an ordinary declaration, form the pullback of the interpreted type at the map supplied by induction. This also gives the lifted map to the old extension. A section is paired with the incoming map by the defining pullback, and the projection and variable equations follow from the two projections. The identity and composite lifts have the same projections with the same pasted triangle. Composition of explicit substitutions and weakening use these results on each entry. An explicit reindexing uses pullback pasting. Sums use composition of the two display arrows and the same pasting. Unit uses the identity projection.
2. For a product or moving extension apply the induction to the domain, values on the lift, boundary and boundary term. S4 Moving §§1–2 identifies the section problems at every further test by these projections. Thus abstraction, evaluation, restriction, path comparison on the boundary and pasting all commute by their transposes. The diagonal and reflexivity are preserved by pullback. For identity induction pullback carries the chosen section and comparison to a solution of the new restriction problem, hence to the designated solution by the contractible fiber of restriction. These arguments cover the respective computation and uniqueness paths with their data fixed.
3. For lock formation and maps use functoriality. For keys use naturality and the mate composition calculation in §2. For a type behind a lock apply induction at $L_\mu\sigma$, then the test in §3 gives exactly the substituted modal type. Its naturality on sections gives introduction and its inverse. For annotated extension use the same test on all incoming maps, so the generic variable commutes by the evaluation square. For a later variable occurrence induct on the intervening suffix. A declaration precomposes $d$ by its projection and the lifting square commutes. A lock applies a functor to the square. Then apply naturality of the key followed by the evaluation square, or the pairing computation for a replaced variable. This proves the cut under a mixed dependent suffix, including the type of the occurrence.
4. For elimination, induction first substitutes $q$, then the motive along the annotated lift. The two successive transpositions commute with substitution on tests, so the lift of $h$ agrees with the new $h$ over the substituted base. The branch therefore has exactly the required pulled motive by induction. Pullback carries its extension with path to an extension with path, hence to the designated one as in step 2. Evaluating at the substituted argument and retaining this path proves substitution of the computation itself. The product case with annotated argument now follows from steps 2–3.
5. For a new direction and its reversal apply Reversal §§1–2 to the already interpreted premise and its substitution. For a code apply Codes §§1–3 to its display or its classifying map. In the polarized case check the indicated endpoint after the change. Decode by pullback. A term produced by elimination uses step 4 in the classifier itself, so the decoded computation is the pulled universal family comparison. For an action on a directed arrow use the endpoint square of Codes §2, including its reversal. No closure premise about an arbitrary modality acting on left families is inserted here.
6. Congruence and transport apply the indicated functor to the comparison in the premises. Specified equations of the syntax are only the structural, comparison and computation laws proved above, their consequences by composition, and those of interpreted signatures. A proof of an external condition must itself transport, as for the invariant endpoint tests. This closes the induction on judgments, comparisons and their reindexings.

All mapping calculations were natural on entire test categories. More explicitly one may perform pullback extension on the category of diagrams with all prescribed legs, as in S4. The functor forgetting limiting cones to their diagrams is an equivalence on the diagrams for which the limits exist. Transposition is an equivalence of mapping functors, and Yoneda is fully faithful. Thus specified maps of represented problems, strings of such maps and higher simplices lift with contractible fibers **over the given data**. For inverse restriction in steps 2 and 4 the natural transformation of section problems is an objectwise equivalence, hence an equivalence in the functor category. Its inverse with equivalence data works on the entire diagram. This proves compatibility of successive eliminations along a composite of the $h$'s as well, since on tests each parenthesization transposes the same ordered list. It proves coherence in all dimensions for these constructions, without declaring the space of changes of key, arbitrary chosen paths, or bare automorphisms contractible. Only index identities and the use of the very same representative by definition are literal here.
