---
type: research-note
title: "C2c. A moving overlap with two distinct normal reducts"
---

[Phase III](../index.md) · [Core metatheory and normalization (S II.1–3)](index.md) · Next → [moving-example](moving-example.md)

# C2c. A moving overlap with two distinct normal reducts

## 1. Two moving positions

Use the parent and child of moving-example §§1–2 with its $G,K,z_i,B_i,v_i$, the reversal lock, the moving observer given by second projection and the same marked line. Add an independent child shape coordinate $d$. Keep the domain $u\le i$. Put $t=u\cup d$ where the operation on expressions is join. In place of the two original positions prescribe

$$
(i=u,v_i),\qquad (i=t,v_t).
$$

This notation uses the actual substituted pair annotation $B_t$ in $v_t$. On the second patch $i$ and $t$ are equal expressions. Congruence for $w$, then application of $h$, then $P$ and sum congruence give $B_i\equiv B_t$ there. Application of $k$ at the compared arguments and pair congruence give $v_i\equiv v_t:B_i$. Restrict this comparison to the intersection for compatibility. Alternatively use conversion Lemma 4.1 on the two tuple insertions. Thus the original section body still abstracts. Its observation reduces to $w(i)$ on the full domain. Neither formation nor its moving safety proof assumes $d=0$. At $u=0,d=1$ the two original endpoints are recovered. Write $E_d$ for the new problem and $s:E_d$ for a variable.

## 2. Two computations after change of base

Use the simultaneous substitution in moving-example §2, first keeping $d$ free and sending $s$ to a new variable at the exactly substituted type. Thus $u$ becomes $c=a\cap b$, with $h$ replaced by $\lambda x.j(j(x))$ and $k$ by $\lambda x.l(x)$, where $j,l$ open the parent **variables** $g',q$. At $i=c$ only the first position is forced in general. The vertex $a=b=0,d=1$ refutes the second. Now substitute $0$ for $d$ keeping the section variable by the lifted substitution. Write $s'$ for the resulting variable. Both positions are forced at $c$, since on every chain $c=c\cup 0$. Their inclusions into the domain coincide although the written formulas differ. Neither $a$ nor $b$ has been fixed.

Write $W_r$ for the pair with sum annotation $\Sigma_{y:P(j(j(w(r))))}D$ and entries $l(j(j(w(r))))$ and $w(r)$. In the reduction of conversion §2 the two boundary steps at the evaluation of $s'$ at $c$ respectively return the raw substituted $v_i$ at $c$ and the raw substituted $v_t$ at $c\cup 0$. In each answer reduce the occurrences of the substituted $h$ application inside the sum annotation and inside the argument of the substituted $k$. The latter application then returns the indicated opening $l$ applied to the twice iterated $j$ result. Labels of $G,K$ have no such redex. This gives two finite reductions

$$
s'@c\ \longrightarrow\ \cdots\ \longrightarrow W_c,\qquad s'@c\ \longrightarrow\ \cdots\ \longrightarrow W_{c\cup 0}.
$$

All intermediate terms have the original output type by C2a, even when the two copies of the first-coordinate type have been changed at different times. Both results are normal for that relation. The openings are on variables, the applications have those openings as heads, and the residual annotations contain no redex. The expression arguments of $w$ are distinct trees with no expression reduction. Hence there is no common reduct for this peak. This proves failure of confluence for the stated raw relation, even on typed terms. Equality follows both by the pulled overlap and directly by $w$ congruence and the dependent comparisons of §1. In particular this peak supplies no evidence against a conversion test using canonical expression representatives.

For an explicit reduction inside a problem annotation reduce just the occurrence of the substituted $h$ in the **body type** under $i$ in the evaluation label. The domain is unchanged. Convert the two old patches at their restrictions, retaining their pair trees, by the pulled sum equation. Its observer over the resulting sum still has its old projection label, since the variable converts to the old sum. Its value on the same section body is unchanged by context conversion and the supplied projection computation. Thus the overlap still types, $s'$ converts to the changed extension, and both boundary steps remain available there. For the abstraction change its label in the same fashion and convert the old body. The actual moving test is preserved. For a fixed target the same test suffices. In a dependent continuation, e.g. applying $P$ to the second projection of the evaluated sum, the first and second projection labels transport by conversion §3 and the two substituted types compare by functionality. The moving elimination also proves safety of the observation of the evaluation on either route.

Delete the first position then weaken to plain, or weaken to plain then delete the first position. These are strict routes between the same indexed problems. Reabstracting twice reduces under the final binder by evaluation beta to the one-step body. At $c$ the retained second position still computes the $c\cup 0$ pair. Evaluating via the initial variable can also use the first position, giving precisely the equality above. No equality of the route to identity follows from coincidence of the two subobjects. In fact their one-position and two-position extension types have distinct records at this live context.

## 3. Split check

By S §§3–6 a table at a parameter cell uses all further restrictions of the domain $c\le i$. At the two indicated patches with $d=0$ the test sets of tuples are identical at every restriction. The body display depends on the value of $h(w(i))$. T §§2,4 read $j,l$ by the parent transpose, then their product entries at identity. The meet and its join with zero give identical chains. Thus the two displayed pairs have identical entries, with literally the same fiber for their first component. Neither their array restrictions nor the mark test uses a patch index as part of a value. Moving safety follows on the graph of the tuple by S §4. The two forgetting maps send the same array to itself in the target, hence so do their pullbacks along the dependent continuation. The same comparison on the prescribed fiber is S' §§3–5 with coincident restrictions and identical entries. C2b's record distinction concerns syntax and does not impose unequal semantic tables. The remaining C2a equations hold by T §§2–7, including the generic eliminator on reflexivity and both shifts, and by S §7 on the enlarged indices.

Finally at $a=0$ the full interval remains, even though the two prescriptions now agree at its initial point. In the discrete nerve model of moving-example §3 with $j$ identity and $l$ choosing zero the fiber $P(j(j(w(i))))$ still grows from one to two entries. With $h$ specialized instead to constant two before the substitution, the fiber has three entries. The observer of the displayed solution traverses the marked edge from zero to one. There is no reverse simplex and the object column supplies no path between those endpoints. This uses the given nerve in T, independent of the displayed realizers in C2b.
