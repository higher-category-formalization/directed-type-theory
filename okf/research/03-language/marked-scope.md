---
type: research-note
title: "Scope of the marked lifting rule"
---

[Research](../index.md) · [Language and judgments](index.md)

# Scope of the marked lifting rule

The statement here is the marked clause of joint soundness, in the notation of Language §2 rule 3 and Soundness §3. It also specifies the hypotheses for citing that clause in isolation. The rest of Soundness and Choices is unchanged.

Let $T$ be any bisimplicial context. Let $A\subseteq X$ be a mono over $T$ with both projections to $T$ vertical Reedy fibrations. Fix a section of $q:Y\to X$ on $A$. Marks in $X,Y$ contain horizontal identities and are unions of components in the vertical simplicial sets of horizontal edges. Use induced marks on the boundary and inverse images under substitution. Let $S_j$ be the display of sections with that boundary passing test $j$ on all restrictions, where $f$ tests pairs with the identity of a parameter vertex and $m$ pairs with any compatible parameter edge.

**Assume $q$ is a trivial vertical Reedy fibration.** For each $j$ separately, $S_j\to T$ is trivial if and only if

$$
\forall e\in M_X\cap D_j\quad\forall d\in Y_{1,0}\quad q(d)=e \Rightarrow d\in M_Y .
$$

Here $D_f$ consists of horizontal edges over degenerate horizontal edges of $T$ and $D_m=X_{1,0}$. This includes tested boundary edges and lifts unrelated to the prescribed section.

Indeed a section over $T$ exists by triviality of the marked projection, lifting from the empty object. Evaluating at the relevant vertex or edge of $T$ gives one marked lift of each tested $e$. Tensor the horizontal one-simplex with any vertical mono to see that $q_{1,*}$ is a trivial Kan fibration. In particular any two lifts are connected by a vertical edge over $e$, so invariance gives necessity. Conversely the condition makes every unmarked extension pass on every representable. For any parameter mono the prescribed parts in the domain form a union included by a mono. Lift their common map through $q$. This proves sufficiency. Under substitution each newly tested edge projects to a tested edge, and its lifts project to lifts. No such necessity is asserted for general value fibrations. The separate proof of cartesian evaluation uses a marked target lift and cancellation, independently of this criterion.
