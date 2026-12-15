---
type: research-note
title: "A moving lift under reversal"
---

[Phase III](../index.md) · [Core metatheory and normalization (S II.1–3)](index.md) · Next → [normalization](normalization.md)

# A moving lift under reversal

## 1. Data and derivation

Use the directed mode at the root and again after $R$. Write $G=\Pi_{x:D}D$ and $K=\Pi_{x:D}P(x)$ in the fresh child. Use the parent declarations $g:M_R G$ and $q:M_R K$. In the child start with one shape parameter $u$ and local terms $h:G,k:K$. All occurrences of $G,K$ in the child are weakened from its fresh start. We write applications without their inferred display labels in this example only. The dependent product labels are the displayed domains and bodies. Each directed constructor below carries the entire indicated problem.

Bind $i$ with $u\le i$. Put

$$
z_i=h(w(i)),\qquad B_i=\Sigma_{y:P(z_i)}D,\qquad v_i=(k(z_i),w(i)).
$$

Take patches $i=u$ and $i=1$, with the restrictions of $v_i$ in that order. Take tag $m$ and observer $\mathrm{snd}$ on $B_i$. Denote the extension by $E(u,h,k)$. Application to $w(i)$ has type $D$ and application of $k$ to that result has type $P(z_i)$, so $v_i:B_i$. These exact derivations restrict to both patches. On the intersection both boundary terms weaken to the same pair in the same type by projection, so reflexivity proves compatibility even over $u=1$. The body satisfies both equations by reflexivity. The observer returns $w(i)$ by projection computation, so equality transfer from $\mathrm{Safe}(w(i))$ proves the moving test. This gives an abstraction $V:E(u,h,k)$. Alternatively use a fresh $s:E(u,h,k)$ in the local telescope. The two evaluations $s@u$ and $s@1$ compute at their respective types, without a reduction of $s$.

## 2. Simultaneous change

In a new parent retain $g,q$ and add $g':M_R G$. Use child shapes $a,b$ without constraint and no initial local terms. Send old $g$ to $g'$ and old $q$ to $q$. In this source write $j=\mathrm{open}_R(G,g')$ and $l=\mathrm{open}_R(K,q)$. Take the child substitution

$$
u\mapsto a\cap b,\qquad h\mapsto\lambda x:D. j(j(x)),\qquad k\mapsto\lambda x:D. l(x).
$$

Here $\cap$ denotes meet. The openings use the parent and fresh child, ignoring $a,b,x$. Thus the first body has type $D$ and the second has type $P(x)$. The old local $h,k$ types contain no free occurrences of $g$, so these are legal entries. To also see the truncation directly, the old local term $\mathrm{open}_R(G,g)$ goes to $j$. Lift to a source variable $s'$ at the **raw substituted** extension and send $s$ to $s'$.

Write $c=a\cap b$. The new domain is $c\le i$, with patches $i=c,i=1$. First reduce the argument $(\lambda x:D. j(j(x)))(w(i))$ to $j(j(w(i)))$, then apply the substituted $k$ by beta. The first pair entry is now $l(j(j(w(i))))$ in $P(j(j(w(i))))$ by conversion, with the pair annotation changed by congruence. Before these reductions the two orders of structural substitution give literally the same annotations, by structural §5. The boundary rule and then beta give

$$
s'@c\equiv (l(j(j(w(c)))),w(c)):\Sigma_{y:P(j(j(w(c))))}D .
$$

Under $a=b=1$ the two boundary computations agree since both tuples are equal there and the original intersection equation restricts to this face. Taking instead $a=0$ leaves the full interval. At the intermediate tuple $i=a$ the domain guard always holds. Neither patch is forced globally, as at $(a,b)=(1,0)$ the first fails and at $(0,0)$ the second fails. On $a\le b$ the first is forced, so evaluation there is prescribed. The same calculation for $V$ uses its body beta rule as well.

Coercion gives another check. Delete the first patch, then forget the mark, or first forget the mark and then delete that patch. The two resulting plain sections agree by structural §7, and at $1$ both still read the prescribed pair. This does not use a general proof-irrelevance principle for paths on boundaries.

## 3. Realization that detects the dependency

In T take the vertically discrete nerve of the chain $0<1<2$ for $D$, marking identities and $0\to1$. Use that edge for $w$. The family $P$ is the nerve over this chain of the category with objects $(d,n)$ for $0\le n\le d$, and an arrow to $(d',n')$ exactly when $d\le d'$ and $n=n'$. Take fiber tables by retaining the number along a base chain, chosen at most its first value. Restriction leaves the number unchanged, which is legal also on deleting initial vertices. This is a display. For any map of vertically discrete diagrams the relative matching maps are maps of discrete simplicial sets, hence Kan fibrations. The marks are invariant.

Specialize parent data so $j$ is identity and $l$ chooses zero, by boxing those sections at terminal since reversal fixes terminal. Use either interpreted parent by reindexing these choices. At the parameter $u=0$ or $a=0$, the first summand variable in the dependent pair has one possible value at $i=0$ and two at $i=1$. Changing $h$ to the constant at $2$ gives three at both. Hence the type genuinely depends on coordinate and term. The full guarded domain has a nonidentity edge from zero to one, while at $u=1$ the domain is a point. On the full interval the alternative pair $(k(z_i),d(i))$ with $d$ the composite edge $0\to2$ would fail the moving mark even without patches. Thus passage of the displayed section is a real constraint.

At each restricted parameter simplex T stores precisely the $i$ satisfying the pulled inequality. It reads the same pair entries at $i=c$ before and after substitution, because the modal entries of $j,l$ assemble by restriction along the reversed parent map, the product entries read at identity, and the lift to the tuple preserves $i$. If $a,b$ both restrict to one there is only one prescribed entry. No new choice is made on the smaller domain. This tests the part of the split claim that cannot be obtained just by varying the family over a fixed interval inclusion.

There is no edge backwards from one to zero in this interpretation. A closed directed section with those prescribed ends would induce a simplex of the nerve with those ends, an order violation. There is also no vertical identification of zero and one since the column of objects is discrete. Thus a closed term reversing all such arrows in the same type, or turning each into a path, is excluded by T. Reversal of a context has a different target.
