---
type: research-note
title: "Relative envelopes, operadic extensions and Day convolution"
---

[Infinity-operads & HA](../index.md) · [Infinity-operads and HA Ch. 2–4 specification (e6a937e507cedaf8)](index.md) · Next → [algebras](algebras.md)

# Relative envelopes, operadic extensions and Day convolution

This interface assumes OP1–OP4 unchanged. Proofs are K7 and papers 02–04, E1–E10. It adds no judgment to C1.

**Assumption tags on every clause. External choice** permits classical small presentations and replacements, with no internal choice of lifts. **Vertex detection** uses G1, K1–K4 and V1–V4 on chains or relatively local reconstructions, with the HA cylinder and norm results identified in E5 and E8–E9. **Strict pullbacks** are absent. Keep all comparison paths. Use categorical fibration presentations for model pullbacks, including slice fibrations. **Universe hierarchy / resizing** uses bottom-small sites, $B=\mathrm{Fin}_*$, nested inaccessible bounds and $\kappa$ the small bound at $i$. Keep indexing totals small at $i$ for the $\kappa$-small conclusions. Allow a common level $l\ge i$ for targets, increasing the bound for larger parameters or totals. Charge operations and all degrees. Codes at $l+1$, contexts at least there with collection room, classifier codes at $l+2$. No resizing. **Inert/active** includes zero arity, equivalences and OP1–OP4. **Presentability** is unused. Existence and preservation of colimits are separate premises.

## EN1. Relative envelope

For $f:A\to P$ an operad map form $W_P(A)=A\times_{P,\mathrm{ev}_0}\mathrm{Act}(P)$, with all squares between active arrows, projected by target. This is $P$-monoidal. Universal squares have inert $A$-leg. Inert squares additionally have inert target leg. Identity insertion $j$ is fully faithful, detects and preserves inert edges and has replete image the equivalence labels. For any fully cocartesian $D\to P$ mark its universal edges over inert edges. Restriction gives

$$
\mathrm{Fun}^{c}_P(W_P(A),D)\simeq\mathrm{Fun}^{M}_P(A,D).
$$

Here $c$ preserves all transport and $M$ carries inert edges to marked edges. Use full transformation categories. The inverse sends $F$ to $(x,a)\mapsto a_!Fx$. For $P$-monoidal $D$ the right side is $\mathrm{Alg}_{A/P}(D)$. This is the free $P$-monoidal construction on operads over $P$. Between envelopes require the identity images respected as well to recover maps of inputs.

## EN2. Change of base

Operad squares induce strong maps into the corresponding pullbacks. For $u:Q\to P$ the canonical comparison

$$
W_Q(A\times_P Q)\longrightarrow W_P(A)\times_P Q
$$

acts at each color $Y$ by pulling $S_Q(Y)\to S_P(uY)$ back along $A\to P$ via source, where $S_P(Z)=(P_{\mathrm{act}})_{/Z}$ uses the wide active subcategory. It is an equivalence exactly when these pulled-back functors are equivalences, testing existence of labels up to identification and the triangle fibers of E3. Uniformly in $A$ this holds exactly for equivalences of these slices before pullback, equivalently for a derived right fibration on active subcategories. Comparisons compose and commute with EN1 extension after precomposition. Arbitrary invertibility is excluded.

## EN3. Operadic left Kan extensions

Take $A\to P\to O$ with maps $f,b$, a fibration of operads $t:D\to O$ and $F$ an $A$-algebra over $O$. Put $I_Y=W_P(A)_Y$. A $P$-algebra $G$ and unit $F\to Gf$ give an operadic left Kan extension when the induced cones $Fx\to Gfx\to GY$ for $(x,a:fx\to Y)\in I_Y$ are operadic $t$-colimits. This is the active relative cocone test against colors after appending every extra tuple as in E5. Existence is equivalent to existence of such colimits over the prescribed base cones at all colors. Composition with the unit identifies maps $G\to H$ with maps $F\to Hf$ in the respective algebra categories. Solutions are functorial on the full admitting subcategory.

For fully cocartesian $t$ the exact test at a color is a colimit in $D_{bY}$ of $(x,a)\mapsto(ba)_!Fx$ preserved after adjoining any fixed tuple and applying any subsequent one-output operation. Then $GY$ is that colimit. EN2 computes the new diagrams under change of base in $P$. Final index comparisons suffice for restriction of such solutions. Small $A,P$ and $\kappa$-small colimits in color fibers preserved separately by operations suffice for existence for every $F$. Neither an abstract left adjoint nor ordinary fiber colimits alone imply the test.

## EN4. Day convolution

For $C$ monoidal over $P$ and $D\to P$ a fibration of operads take the inert-arrow norm of $C\times_P D$ along $C\to P$ as constructed in E8. Its evaluation represents

$$
\mathrm{Alg}_{T/P}(N)\simeq\mathrm{Alg}_{(T\times_P C)/P}(D)
$$

for all operads $T\to P$. It commutes with operadic base change. Color fibers are $\mathrm{Fun}(C_X,D_X)$, tuple fibers are products. For $D$ also monoidal and $\alpha:(X_i)\to Y$, write $c_\alpha,d_\alpha$ for the transports. Operations over $\alpha$ from $(F_i)$ to $G$ are transformations $d_\alpha\circ\prod_i F_i\to Gc_\alpha$. Full transport in $N$ is equivalent to functor-category representation with the substitution test of E9. Pointwise colimits over $c_\alpha x\to y$ preserved by subsequent one-output operations with arbitrary fixed extra values suffice. In particular take small $C,P$ and $\kappa$-small colimits preserved separately in $D$. This gives Day convolution including nullary products. Algebras for $T=P$ are lax maps, with no automatic strength. For partial source $A$ one may use $C=W_P(A)$ and, for monoidal $D$, impose strength on the evaluated map to recover EN1. This last construction uses the envelope fibers.
