---
type: research-note
title: "A right extension with an operand visible only in evidence"
---

[C1 algorithms](../index.md) · [Search-free evidence-preserving direct extraction (refining X3 on full X1)](index.md) · Next → [extraction-evidence](extraction-evidence.md)

# A right extension with an operand visible only in evidence

## 1. Instance

This is a variation of G §8, X §7 and A §7. Here the output observation is a bare variable, the safety rule consumes an erased argument and the output includes a separate fixed descent. Use a directed root with no free shapes and three nullary symbols $A,B,C$. Give the following ordinary parameters in order, before one based pair.

$$
u:A\to B,\quad l:B\to A,\quad F:A\to C,\quad H:\Pi_{x:A}\mathrm{Hom}_A(l(u(x)),x),\quad a:A,\quad z:D,\quad r:C,\quad \tau:C\to M(z),\quad t:D .
$$

Here Hom is the plain interval display with two ordered endpoint patches. $M(z)$ is the moving interval display in $D$ with identity observer and only patch $j=0$ prescribed by $z$. Use the whole interval in every display. Add $y:A,p:I_A(a,y)$, and in the source only $c:U_0$. Let $K$ be a fixed patchless interval display in $D$ with identity observer. Use the moving display $E(y)$ with body $C\times D$, observer second projection and ordered patches

$$
i=0\mapsto (F(l(u(a))),z),\qquad i=1\mapsto(F(y),z).
$$

Let $B_*(y)=E(y)\times K$. Products written with a cross are nondependent sums. Each endpoint equation in a guard uses both inequalities. Both two-patch formations use the empty intersection equation on the well-typed restrictions. All ordinary parameters have negative sign, and $B_*(a)$ has positive sign. The extra is O-admissible.

The branch $s=(s_1,s_2)$ at $a$ is specified by the following D introductions.

$$
s_1=\mathrm{abs}_{E(a)}(i.(F(H(a)@i),z)),\qquad s_2=\mathrm{abs}_{K}(j.t).
$$

For the first agreement, restrict to $i=0$, use the arbitrary-section computation for $H(a)$ and apply $F$ and pairing congruence. At $i=1$ the same computation gives $a$ instead of $l(u(a))$. At the entire generic domain weaken $\tau,r$ and apply the moving rule to $\tau(r)$ at $0$. The observer is identity and the patch is forced. Hence

$$
\mathrm{Safe}(\tau(r)@0),\qquad \tau(r)@0\equiv z\equiv\mathrm{snd}(F(H(a)@i),z).
$$

Use transfer. In the second introduction use the base typing $t:D$ and equality by reflexivity to its weakening, throughout the domain. These are the needed proof rows including the alternatives. No line can compare to $z$ in this live scope, by the distinct heads in N §8.

## 2. Source and execution

Suppress frame sharpenings in C1 expressions. In the **source evidence** for $s_1$ replace $r$ by $r'=(\lambda b:U_0.r)(c)$. This is typed at $C$ and the same forced computation works for $\tau(r')$. The target display, body and all agreements stay unchanged. Put $V=\mathrm{El}_0(c)$, $N=V\to V$, $L(y)=\Pi_{g:N} B_*(y)$ and $d(y)=\mathrm{quote}_0(L(y))$. The type of $c$ is independent of the pair, so use it before the pair when forming branches, then instantiate by the original list. Both lists type by projection and have identity composites.

Use the action $v$ of $d$ on $p$, defined by lifting from $a$ in the family $I_{U_0}(d(a),d(y))$ with reflexive branch. The source term is

$$
h=J(U_0,d(a),(b,e).\mathrm{El}_0(b),\lambda g:N.s,d(y),v)(\lambda x:V.x).
$$

The branch types by decoding $d(a)$, the function result by decoding $d(y)$ and the argument by lookup and abstraction. Here $s$ in the branch is weakened under $g$. At the constant pair the action becomes reflexivity, the outer lifting becomes its branch and application gives $s$. These are three matched computations, with the two decoding conversions just specified. Generically $p$ is neutral. The normal function head uses a lifting over $U_0$, which cannot occur at the corresponding live D head by D3. The comparison at the pair needs the based construction.

On the specialized proof T on lifting takes the branch. Application calls the lambda procedure, which returns the pair of introduction tokens. Down uses the first token at the generic $i$. Reflection of $H$ reads $a$ as an argument, and reflection of its plain section returns the D evaluation at $i$. Reflection of $F$ consequently returns the D application at this evaluation. The other component is the image of $z$. The two DEq checks use the two endpoint computations above.

The source safety procedure executes the moving elimination on the procedure for $\tau(r')$. Up for $\tau$ requests a positive readback of its argument. T on the redex returns the image of $r$, giving exactly the D generator $\tau(r)@0$ even though neither $\tau$ nor $r$ occurs in the normal body. The generator's record is retained through DEq with the observed second projection. On the second section the base procedure gives $t$ and DEq verifies descent. Thus with the first representatives for constants and projections the strict D answer is $s$ above. Normal replay and Spell transport its proofs. The branch source comparison can be checked directly by the three computations or obtained by the two certified readings. The differing evidence for $s_1$ does not enter term equality.

With no ordinary suffix after the pair, Lift returns

$$
b=J_D(A,a,(y,p).B_*(y),s,y,p).
$$

Its constant restriction is $s$ by the lifting rule. For the C1 comparison return the lifting into

$$
\Pi_{c:U_0} I_{B_*(y)^s}(b^s,h)
$$

with branch $\lambda c:U_0.\mathrm{refl}(s^s)$ converted by both constant computations. Apply at $c$. The restriction proof is lifting beta and application beta, then endpoint conversion. This path compares the entire package, including the edge in its prescribed display.

## 3. Support and levels for this run

Take just the preceding roots with their typing, agreement, mark, comparison and restriction proofs. Use literal identity or structural §6 for coincident shape lists, reflexivity for identical fields and direct local falsity on the two dead intersections. This fixes the implementation choices relevant to maxima.

| Partition | Actual free root positions after closing under declarations | Levels of displayed data and full proofs |
| --- | --- | --- |
| D branch before lifting | $u,l,F,H,a,z,r,\tau,t$ and three generator symbols | zero and zero |
| D answer and restriction | the same nine positions plus $y,p$, the same three symbols | zero and zero |
| Source input including evidence | the eleven D positions, three frame positions and $c$ | maximum one and one |
| Full C1 comparison | those same fifteen positions | maximum one and one |

In the D answer the visible term with labels and result uses nine of the eleven ordinary positions, omitting precisely $r,\tau$. These two enter through the moving evidence, including the application typing. The three nullary symbols are needed by $H,u,F$ and the body. The D proof uses unit-free live data, product application, sums with projections, lifting and path data, plain, moving and fixed sections, boundary and projection computation, and transfer. At the displayed branch there are two section introductions, two agreement positions for the moving one, one moving generator use at a forced patch and one base alternative. Distinct display templates have patch counts $2,1,2,0$ for Hom, $M$, $E$, $K$. There is one pair of overlap positions in each two-patch template. These are counts on the indicated rows and templates. Expanded proof references, including repeated formation proofs, are charged separately by the fold in extraction-certificate §4. No free shape, $P$, line, shift or lock is needed. In particular an implementation that tests a line first would have a different transient inventory.

The source adds level-zero quotation and decoding, $U_0$ at level one, a path and a lifting over that universe, abstraction over $U_0$ in the hidden operand and the product over $c$ in the path construction. All tuple comparisons here keep literal shapes, including $0$ at the forced evaluation. Domain and endpoint formulas have unchanged base leaves. The empty intersections use local falsity. Thus no constrained formula change, quotation of a level-one display or nonliteral shape-list functionality is needed in replay or sharpening. All new result formations take maxima of zero and one, apart from $U_0$ itself. This verifies the full maxima, including intermediate comparisons for this implementation. If indexing all source data, take index bound one and proof bound two for L, with its separate external size hypotheses.

## 4. External calculation

The first component at the constant restriction is a leg from $F l u$ to $F$. To obtain an actual right Kan extension one needs the comparison on competitors induced by **this leg**. Here is a concrete interpretation proving it. Use nerves of the orders $A=[2]$, $B=[1]$, $C=[3]$ and monotone maps

$$
u=(0,1,1),\qquad l=(0,1),\qquad F=(0,1,3).
$$

Use the arrow $l(u(x))\le x$ for $H(x)$. Interpret shapes by the interval nerve and the D proof by the simplicial-set instance of D §4 with diagonal paths. For the auxiliary marked data take the interval nerve itself with the whole safe subobject, the identity line, $z=0$, $t=1$, $r=0$ and $\tau$ the constant family of constant edges at zero. These satisfy every marked obligation. This D interpretation alone is sufficient to read the extracted leg. Reading the source comparison homotopically additionally needs a common C1 realization of all its data.

At $a=2$ the output leg is the proper arrow $1\to3$. For each $b$ the outgoing comma has objects $x$ with $b\le u(x)$, equivalently $l(b)\le x$, and initial object $l(b)$. The cone from $R(b)=F(l(b))$ uses those inequalities under $F$. A monotone competitor $k:B\to C$ with $k\le R$ gives $ku\le F$ by the extracted leg. Conversely $ku\le F$ evaluated at $l(b)$ gives $k(b)\le F(l(b))$ since $ul$ is identity. These constructions are inverse on transformations because the target is thin. They apply to every further parameter simplex with $k$ varying. Indeed pointwise inequalities extend uniquely to a monotone map on the product with the interval, since a mixed comparison follows by monotonicity and then the upper inequality. The formulas commute with precomposition of simplices, giving the comparison on parameter diagrams. This proves the claimed universal property here. For general input one must instead establish the stable limiting cones over the outgoing commas and the representation and assembly comparisons of A §5, or prove the corresponding equivalences on all competitors directly. The mark witness and disappearance of $c$ prove none of those conditions.
