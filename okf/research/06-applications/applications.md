---
type: research-note
title: "From dependent evaluation to adjunction and transport"
---

[Research](../index.md) · [Applications and comparisons](index.md) · Next → [cones](cones.md)

# From dependent evaluation to adjunction and transport

These are paper deductions in the language of Soundness. References by letter and the coverage table are in Applications evidence. The applications share one model. We prove the structured comparison first since it determines what the output of a representability argument must supply.

Use the universes, choice and outer metatheory of Soundness §1. Let $I$ be the horizontal interval and $P$ the vertical path interval. Write $[X,Y]$ for the function type, $M_X(x,y)$ for the type of horizontal arrows in $X$ with specified endpoints, and $m_X(x,y)$ for the vertical simplicial set in horizontal degree zero at fixed vertices. Write $\simeq$ for equivalence witnessed by contractible vertical path fibers, and use $=$ inside a type for a vertical path. A display is a vertical Reedy fibration in split tables. Trivial means right lifting against every mono. We use the proof-display test of Soundness §4 in both directions. Each assertion about an inhabited type in context means a section there. A mere vertex hypothesis will be explicitly labeled.

## 1. The two dependencies in Yoneda

Work over an ordinary context $T$ with a Segal type $A$, meaning a display with trivial inner two-horn comparison for horizontal diagrams over the parameter. Fix a term $a:A$. Put

$$
U_a=\sum_{x:A}M_A(a,x),\qquad e=(a,1_a).
$$

Arrow types are extensions with the two endpoints prescribed. A covariant family means an initial-vertex comparison with contractible lifts, including the varying target. The arrow in this comparison keeps $T$ fixed and all its data may vary under substitutions to $T$. Thus it is precisely the relative trivial comparison of Sections §1. For any covariant $F$ on **the total** $U_a$, the judgment of S 9.5 is

$$
\mathrm{isEquiv}(\mathrm{ev}_e:\prod_{z:U_a}F(z)\to F(e)).
$$

Here and below powers and binders for families use the slice. To see the lifting assertion, contract from $e$ to $(x,h)$ by the arrow $s\mapsto h(\mathrm{min}(s,t))$ at time $t$, with its changing endpoint. In a section extension problem along a parameter mono retain the given section on the smaller parameter and the given center on the larger one. Their union is preserved by the contraction and the two lifts agree on the intersection. Starting at the center, lift along the contraction relative to this union and read the final value. This proves triviality of evaluation, hence the judgment. Taking $F(x,h)=C(x)$ for a covariant $C$ recovers S 9.1. Its inverse up to path sends $u$ to transport along $h$ from $u$. Indeed this operation at identity is homotopic to $u$ by comparing a lift with the constant lift. A section applied to the contraction gives a lift with the same start as the one defining transport, hence the other homotopy on the whole domain. Evaluation after postcomposition computes by substitution. Commutation of transport with a family map uses comparison of lifts.

Here are two consequences with their parameter contents.

1. For a left display $E$ over $X$ relative to $T$, two sections $s,t$ give a left family of paths $s(x)=t(x)$ over $X$. In a relative initial lifting problem with side $L\subseteq K$, use the side

$$
(L\times P)\cup(K\times\partial P)\subseteq K\times P
$$

for the original lift. Prescribe the two sections on the ends of $P$ and the supplied paths over $L$. The initial section over $K\times P$ is the input path. Transposition of the lift proves the claim, also for right displays with the other end. Pullback gives the version with two arbitrary elements of a common fiber as variables. This realizes the use of S 8.26. No covariance of an ordinary universe is assumed.
2. For $C$ as above, $(a,u)$ is initial in its total exactly when the transport map $M_A(a,x)\to C(x)$ from $u$ is an equivalence in context $x:A$. Over $x,v:C(x)$ its path fiber is equivalent to

$$
M_{\sum_{x:A}C(x)}((a,u),(x,v)).
$$

Indeed over a variable $h:a\to x$ the display $L_h$ of lifts with prescribed start and free endpoint is trivial. Reading the end maps it fibrantly to $C(x)$ by boundary extension. Its strict fiber at $v$ is the dependent arrow with both ends fixed. It computes the path fiber since the end map is fibrant. Write $t:L_h\to C(x)$ for the end map. Consider paths in $L_h$ whose final point maps to $v$. Sending a path to its first point $w$ and its image path $tw=v$ is a trivial projection by the acyclic initial vertex test for $t$. Sending it to its final point in the strict fiber is trivial by final evaluation on $L_h$. Moreover projection of the path fiber to $L_h$ is a display. Pulling it back to the chosen center is an equivalence by right properness, since that center is an equivalence by contraction. This last pullback is the path from the transported value to $v$. Sum over $h$ and use pairing of arrow coordinates. This proves the formula in the entire varying context. Initiality means contraction of these homs. Any representing equivalence produces $u$ by identity evaluation and agrees up to path with transport from $u$ by the preceding inverse calculation. This proves S 9.10 in both directions without fixing the projected arrow of a total hom.

The reversed evaluation uses maximum and the final comparison. Relative covariance of $M_A(a,-)$ and the reversed assertion for $M_A(-,a)$ follow by the two triangles of Sections §2. In particular all these arguments apply with extra directed variables held fixed during a lift.

## 2. An equivalence of structured adjunction types

Let $A,B$ be Segal types over $T$, with $f:A\to B$ and $u:B\to A$. No completeness is used. In variables $a:A,b:B$ set $K=M_B(fa,b)$ and $L=M_A(a,ub)$. Form the types

$$
F=\prod_{a,b}(K\to L),\qquad G=\prod_{a,b}(L\to K).
$$

Define $Q$ by the dependent sum over $\phi:F,\psi:G$ of the product of

$$
\prod_{a,b,l:L}(\phi(\psi(l))=l),\qquad \prod_{a,b,k:K}(\psi(\phi(k))=k).
$$

Define $D$ by the sum over $\eta:1_A\to uf,\epsilon:fu\to 1_B$ in the function types of the product of the two horizontal triangle types. Ordered edges $01,12,02$ are $(\eta u,u\epsilon,1_u)$ in $[B,A]$ and $(f\eta,\epsilon f,1_f)$ in $[A,B]$. Each triangle type is restriction along the whole boundary, with all three edges fixed.

**Theorem.** There is an equivalence $D\simeq Q$, stable under substitution of the supplied data and witnesses. It gives S 11.8 with compositions ordered by domain. With two counits the corresponding bi-diagrammatic type is equivalent to the type of transposing adjunctions of S 11.1 and 11.13.

**Proof.** Uncurry the two arrows in function types. This gives exactly the products of the component arrows, since the endpoint conditions are imposed on every restriction. Choose composition with its triangle over the generic composable pair using the inner test. Use it pointwise also for function types. Map the first two fields to

$$
\phi_\eta(k)=u(k)\circ\eta_a,\qquad \psi_\epsilon(l)=\epsilon_b\circ f(l).
$$

Evaluation at $1_{fa}$ is a trivial projection on the first map type by §1, with $a$ fixed as parameter and family $M_A(a,u-)$ over $B$. The displayed formula is an inverse since its evaluation is the unit composite, compared with the degenerate triangle by the trivial inner test. Products over $a$ preserve trivial projections. For the second formula hold $b$ fixed, use $M_B(f-,b)$ and the reversed evaluation at $1_{ub}$, and take products over $b$. Hence the base map on the first two fields is an equivalence.

Work over the whole context of these fields. For the first inverse homotopy hold $b$ fixed. On the total of arrows $l:a\to ub$, the two sides are sections of the pullback of $M_A(-,ub)$. The path family is right by §1. Its product evaluates equivalently at $1_{ub}$, giving

$$
u(\epsilon_b\circ f(1_{ub}))\circ\eta_{ub}=1_{ub}.
$$

Action on identity computes, and the unit comparison for $\epsilon_b$ gives an equivalence of this path type with $u(\epsilon_b)\circ\eta_{ub}=1_{ub}$ by transport. For the second homotopy use the left family on arrows $k:fa\to b$, holding $a$ fixed. Evaluation gives

$$
\epsilon_{fa}\circ f(u(1_{fa})\circ\eta_a)=1_{fa}.
$$

The other unit comparison reduces the left endpoint by a path to $\epsilon_{fa}\circ f(\eta_a)$. These are equivalences of path types, including their higher paths. They need no equations between independently selected composites. Take the remaining products. Vertical paths transpose through products with the endpoints kept fixed, so the results are paths of arrows in the indicated function types.

For each composable pair the display of diagonals with triangles is trivial. Projection to the diagonal is fibrant by the boundary rule. As for $L_h$ in §1, its fiber over an identity is equivalent to the path from the chosen composite to that identity. This identifies the two remaining fields with the specified triangle fillers. Invert the resulting fiber comparisons to use the displayed base map from $D$ to $Q$.

For clarity, all uses of products of equivalences can be obtained by taking the inverses and the two homotopies in context and abstracting, with path transposition. Such inverses exist by path fiber contraction, and a two-sided homotopy inverse implies column equivalence. For dependent sums, first apply the fiber equivalence over the same base, which is a column equivalence also after forgetting the base. Then the map from the pulled total to the original total is a pullback of the base equivalence along a display, hence a column equivalence by right properness. This proves the asserted equivalence by Soundness §4.

For the second assertion take $\epsilon,\epsilon'$ independently, using the former in the triangle for $u$ and the latter in that for $f$. The same calculations give two inverse maps for $\phi$, each with only its corresponding homotopy. Interchanging products and pairs by tabulation puts this data over each $a,b$. For fixed $\phi:K\to L$ in any context the two one-sided data form the product of the path fibers at identities of postcomposition and precomposition by $\phi$ on the appropriate function types. If $\phi$ is an equivalence those compositions are equivalences by composing with its inverse and homotopies, so the product is contractible. Conversely given the two one-sided inverses, insert the right inverse into the left inverse equation and use the right inverse equation to compare them by a path. Thus $\phi$ has a two-sided inverse, yielding an equivalence proof. More explicitly over the context extended by either proof type both types now have contractions, so the two maps between proof types are inverse up to homotopy there. This gives the equivalence with $\mathrm{isEquiv}(\phi)$ and proves the second assertion. Taking the same counit and inverse twice gives the implication S 11.12. We never contract the type with a shared inverse and **both** homotopies.

All choices in this proof are sections in the indicated contexts. For a family of inputs one may start with $f,u$ as variables and abstract the equivalence over them. Substitution restricts these very sections, including the unit comparison paths. No rule identifies solutions chosen afresh. For closed Segal spaces Sections §4 sends $Q$ to an adjunction of the rows. Its two triangles come from the homotopies in the entire $B$ and $A$ contexts, hence hold in the functor quasicategories. Q 4.3.3 and 4.4.2 give powers and the fibered comma equivalence. The row step only retains equations of classes.
