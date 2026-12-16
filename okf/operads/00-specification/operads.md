---
type: research-note
title: "Operads and direct category codes"
---

[Infinity-operads & HA](../index.md) · [Infinity-operads and HA Ch. 2–4 specification (e6a937e507cedaf8)](index.md) · Next → [envelopes](envelopes.md)

# Operads and direct category codes

This interface uses frozen C1, transfer and Stage 3 without changing their rules. Proofs are in 01, K1–K6. K7 is an application for the envelope paper.

**Assumption tags on every clause. External choice** allows classical spaces and external small presentations and replacements. No internal choice of lifts. **Vertex detection** uses Stage 3 R2–R6, Y1, G1 and V1–V4 on chains or relatively local ambient reconstructions. **Strict pullbacks** are absent. Keep every comparison path and require categorical fibration presentations for the strict model computations. **Universe hierarchy / resizing** uses bottom-small sites and pointed base, nested strongly inaccessible bounds, relative smallness at $i$ in all degrees including operations, code objects at $i+1$, working contexts at $j\ge i+1$ and collection room above. Coding the classifier itself uses $i+2$. Increase the common bound for larger totals. No resizing. **Inert/active** has the meaning below. **Presentability** is unused.

## OP1. Operadic partial families

Take $B$ the complete nerve of a skeleton of $\mathrm{Fin}_*$. An inert map has a singleton preimage at every nonbase output. An active map sends no nonbase input to the basepoint. Factor by inert deletion then an active map. Include zero, permutations and all endpoint identifications.

Over $B$ marked by inert maps $M$, take an iso-inner G1 partial family $A$ with universal lifts over $M$ tested against all continuations. In $A$ mark as inert exactly these universal edges over $M$. Active means lying over an active map. Write $C=A_{1_*}$. Require every tuple in $C^n$ realized up to equivalence by the inert projections from some $y$ over $n_*$ and require postcomposition to induce equivalences

$$
\mathrm{Map}_{A,f}(x,y)\longrightarrow\prod_j\mathrm{Map}_{A,\rho_j f}(x,y_j).
$$

It suffices to test active $f$. Projection induces $A_{n_*}\simeq C^n$. For a fully cocartesian family these fiber equivalences suffice. For any operad, extracting the inputs above $j$ identifies the corresponding mapping factor with operations on that block over the active fold. Over a general target operad take the fiber of the operation comparison at the specified tuple of operations, including paths.

## OP2. Maps and fibration convention

Maps of operads are functors over $B$ preserving inert edges. Preservation on the projections suffices. Use full subcategories on such functors with all over-base transformations. For a quasicategory presentation a fibration of operads is a map which is a categorical fibration. Among inner fibrations of operads in the sense of an operad map with underlying inner fibration, this is equivalent to existence of inert lifts at strict starts. Use categorical fibration replacement when needed. In the derived reading every operad map $q:A\to P$ gives a G1 partial family over the inert mark of $P$ with precisely the inert edges of $A$ marked. For $D\to P$ the relative algebra category in $A$ is the full subcategory of $\mathrm{Fun}_P(D,A)$ on inert-preserving functors.

## OP3. Classification

Sections of $P_i(B,M)$ satisfying OP1 classify small operads on cores. Recover maps on decoded totals. Direct diagrams $B\to\mathrm{Cat}'_i$ with the tuple equivalences classify exactly symmetric monoidal categories, namely operads with full cocartesian transport. For $P$ a small operad, a $P$-monoidal category is a fully cocartesian operad map to $P$. For a fully cocartesian family over $P$ the operadic condition is the equivalence from each fiber to the product of the fibers at the projected colors by relative transport.

For a map $q$ of small operads full transport is equivalent to the following. For every list $w$ upstairs and operation $\alpha:qw\to T$ downstairs there exists a lift $h:w\to t$ over $\alpha$ such that for every extra list $d$, color $z$ upstairs and operation $\beta:(T,qd)\to qz$, substitution is invertible

$$
\mathrm{Mul}_{q,\beta}((t,d),z)\longrightarrow\mathrm{Mul}_{q,\beta\circ(\alpha,1)}((w,d),z).
$$

Here $\mathrm{Mul}_{q,\beta}$ is the operation space over the indicated operation. Include both empty lists. Over $B$ it suffices to take all $w$ and lists $d$ of length at most one. Alternatively take only binary and empty $w$ and every $d$. Neither individual universal folds alone nor binary and empty tests with just one additional input suffice.

## OP4. Preserving maps

For $P$-monoidal categories require functors over $P$. Among inert-preserving functors the strong ones preserve all relative universal lifts. Testing the active one-output lifts suffices. For $P=B$ call the inert-preserving functors lax symmetric monoidal and the strong ones symmetric monoidal. Preservation of binary and empty universal folds suffices in this case. Classifier arrows describe the strong maps. To see their full transformation categories use the target vertical ordinal powers. None of these semantic conditions introduces a safety or computation rule in C1.
