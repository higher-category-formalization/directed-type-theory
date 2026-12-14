---
type: research-note
title: "Which restricted tests recover finality?"
---

[Phase II](../index.md) · [Cofinality and Quillen A (S6)](index.md) · Next → [cofinality-applications](cofinality-applications.md)

# Which restricted tests recover finality?

Use §§1–5 of the comparison paper and its three absent Phase I tags. Unless specified, allow all changes of context in the base. All classes of tests below are fixed independently of the answers to the tests. The assertions have initial versions obtained by the substitutions in §5.

## 1. Discrete targets and reflection

There are three separate operations.

1. The groupoid reflection of a directed category $D$ is $|D|$. A groupoid means a space, internally an object of the topos. In the complete Segal model these are exactly the interval-null categories. Indeed if constant arrows give an equivalence $D\to D^{[1]}$, degree zero says that $D_0\to D_1$ is an equivalence. The Segal maps then give equivalences from $D_0$ in every degree. Conversely maps to a constant groupoid from $K\times[1]$ are maps from $|K|$ since projection has an inverse up to directed homotopy, which becomes a homotopy after realization. Applying this with arbitrary contexts proves nullity. Realization sends a transformation to a homotopy by the simplicial homotopy it defines (equivalently test into each groupoid). Thus synthetic discreteness here imposes no truncation on the vertical paths. In particular the directed category $\Omega$ of discrete values need not itself be discrete.
2. For any small groupoid $K$, mapping $D$ into $K$ detects only $|D|$. The constant-map tests

$$
K\longrightarrow \mathrm{Map}(|D|,K)
$$

for all such $K$ are equivalent to $|D|\simeq 1$. It suffices even to lift the identity up to homotopy at $K=|D|$, by the two inverse equations against the terminal map. Thus it is legitimate to replace the comma condition by these tests **separately on every comma**. One may also test the comparison of constant limits on each comma. The two operations agree by the section calculation. Constant colimits on each comma need only the point. For a prescribed class of $K$ the exact uniform requirement is that their constant-map tests detect terminality of small groupoids. Necessity follows by taking $D=X$ an arbitrary groupoid and $u:X\to 1$. Sufficiency follows by substitution. No full faithfulness on directed categories is required of the reflection.
3. A second reflection $L$ on groupoids may lose information. Take a full reflective subcategory $\mathcal D$ of $\Omega$, internally with unit, stable and compatible with base restriction, containing $1$. For example use $n$-truncation. The comma tests with $K$ in $\mathcal D$ detect exactly $L|D|\simeq 1$, by adjunction and the same identity test in $\mathcal D$. Under that test the original condition is recovered exactly when the unit at $|D|$ is invertible. Uniformly over all $u$ the necessary and sufficient condition is that $L$ reflect terminality. The proof only tests maps to the terminal object.

## 2. Restricted sections and diagrams

For any collection $\mathcal H$ of presheaves on $B$, exactly the following test on $W$ is made by the corresponding right fibrations,

$$
\mathrm{Map}(1_B,H)\longrightarrow\mathrm{Map}(W,H)\qquad(H\in\mathcal H).
$$

This gives a criterion on the test collection independent of $u$. It recovers finality for all small sources over $B$ if and only if these tests detect terminality among **all small-valued presheaves**. To prove necessity, let $q:E\to B$ be the right fibration classified by an arbitrary such $Q$. It is small. Then

$$
\mathrm{Map}(W_q,H)\simeq\Gamma_E q^*R_H\simeq\mathrm{Map}_{/B}(E,R_H)\simeq\mathrm{Map}(Q,H).
$$

The middle space is the groupoid of maps over $B$, computed by the pullback defining $q^*$. These identifications are natural by classification, so $W_q\simeq Q$ compatibly with the terminal maps. Sufficiency follows directly. In particular no proper restriction on the class of possible weights is available merely from being a Kan extension of a terminal functor. For restricted cocone tests take precisely $H=\mathrm{Map}_C(F-,c)$ with the permitted $F,c$. For comparisons of existing colimits this reduction applies when both colimits for each diagram under test exist, and one must test all apices to use representability. For tests depending on which colimits happen to exist, the reduction is per diagram and does not by itself give a fixed detecting family.

For the reflective $\mathcal D$ above, the following are equivalent.

* Restriction is an equivalence for every right fibration classified by a $\mathcal D$-valued presheaf.
* Each $LW(b)$ is terminal.
* The colimit comparison in $\mathcal D$ is invertible for $L\mathrm{Map}_B(b,-)$ for every generalized $b$, or equivalently for all $\mathcal D$-valued diagrams.

Indeed postcomposition with $L$ is a reflection on presheaves. The unit and counit act by postcomposition, with triangle identities inherited from the original adjunction, also in each context. The section comparison therefore tests $LW\to 1$ against every local presheaf, and the identity test at $LW$ suffices. Colimits in $\mathcal D$ are reflections of colimits in $\Omega$, since maps from that reflection into a local apex are exactly the same cocones by adjunction. In particular the comparison for the reflected corepresentable is $L(e_b)$, since a left adjoint preserves colimits by this same mapping calculation. Conversely homs in $\mathcal D$ are local groupoids. For local $Y$ and arbitrary $X$, the exponential $Y^X$ is local since in the slice at $X$ the object $Y\times X$ is local. For any $Z$, transposing shows maps from $LZ$ and $Z$ to $Y^X$ agree via the unit, using that $(LZ)\times X$ over $X$ is the slice reflection. Taking $Z=Y^X$ gives a retraction of the unit, and applying the universal property to the local codomain gives the other inverse. Hence the cone proof works for $\mathcal D$ and indeed for every target with local homs. This proves all claims. The argument uses no assumption that $L$ preserves general pullbacks.

For finite $n\ge -1$ take $L=\tau_{\le n}$. Existence in each slice is HTT 5.5.6.18. Pullback preserves truncated objects, tested by mapping into them in the slice using the left adjoint to pullback. Its right adjoint also preserves them by the same mapping test. Thus pullback of the reflection unit has the universal property against truncated objects by adjunction. The units are functorial with all restrictions by this universal property and so define the indicated internal reflection on the category of groupoids (on generalized sections it is the slice adjunction). For $n=-1$ only local inhabitance of each realization is detected. For $n=0$ one detects a single component. For every fixed $n\ge 0$ the projection $S^{n+1}\to 1$ in spaces passes all the corresponding tests and fails finality. Indeed the sphere has trivial $n$-truncation by cellular approximation and nonzero top reduced homology by its two-cell decomposition. For $n=-1$ use two points. A map of groupoids to the point is itself the only comma here. In particular a test by sets in place of spaces fails already on a circle.

All finite truncation tests together recover finality in spaces by the weak homotopy equivalence criterion. Internally they say exactly that each comma realization is infinitely connective in its slice by HTT 6.5.1.12, 6.5.1.16. They suffice when such objects are hypercomplete, since a hypercomplete object is local for infinitely connective maps and one may test its terminal map against itself. Uniform recovery in all parameter contexts is equivalent to hypercompleteness of the base. Indeed the condition in every slice forces every infinitely connective map $X\to T$ to be invertible by applying it in the slice to the groupoid $X$ mapping to $1_T$. Conversely infinite connectivity of an object there means infinite connectivity of its projection in the base, since effective epimorphisms and relative homotopy objects of this projection are computed by the same Čech nerve and relative constructions in both slices. Thus hypercompleteness of the base suffices. There is no use of convergence of Postnikov towers.

## 3. Constant tests on the whole index

Restricting only constant presheaves tests precisely $|u|:|A|\to |B|$ for equivalence. Indeed the maps are precomposition into every $K$ by §1 of the comparison paper, using reversal, and the two representable inverse equations follow by testing $K=|A|,|B|$. Constant space-valued colimits have the same strength since the comparison is $|u|\times K$, by mapping to arbitrary apices, and one can take $K=1$. With values truncated to level $n$ the constant section tests instead detect $\tau_{\le n}|u|$ by reflection. This differs from truncating each comma individually.

Even allowing all locally constant systems gives exactly the untruncated $|u|$ test. Such a presheaf factors through $|B^{\mathrm{op}}|$ because it sends arrows to equivalences and hence factors through the core of the target. For precision, transformations between two such diagrams factor through the groupoidification of the source as maps to the core of the arrow category of the target. A square with both vertical maps invertible is invertible in the arrow category, as is seen by taking the two inverses and transporting the commutativity path. The same argument for families of transformations, or the mapping fiber at both ends of the arrow object, proves full faithfulness of restriction from the groupoidification. This applies internally after every change of context. In particular transformations from the terminal diagram are computed on the groupoidification. This proves sufficiency, with necessity from constants. The same reasoning applies to locally constant diagrams and cocones in any target, including diagrams into a groupoid. Equivalence on **diagram groupoids** for all groupoid targets detects exactly $|u|$, by testing maps into all groupoids.

If one tests only cocones in groupoid targets, the following precise variant avoids an implicit existence assumption. For $K$ a groupoid let $d_J:K\to K^{|J|}$ be the constant map operation. For $F:|B|\to K$ the total cocone groupoid is the fiber of $d_B$ at $F$, by the definition of a path of diagrams. Thus testing all cocone comparisons for $K$ says exactly that the square of $d_B,d_A$ with identity on $K$ and restriction on powers is cartesian. A colimit exists just when this fiber is contractible, since an initial object in a groupoid contracts it and conversely. Preservation of existing colimits asks that a contractible fiber remain contractible at the restricted point. Testing just diagrams with both colimits already present in groupoid targets always succeeds, since every comparison arrow there is invertible. These are distinct formulations from testing diagrams in $\Omega$.

Suppose $|u|$ is an equivalence. Then $u$ is final if and only if $W$ is locally constant. Indeed if $W$ is locally constant the preceding section argument applies to $H=W$ and gives finality by §4 of the comparison paper. If final, $W$ is terminal. In particular for groupoid $B$ equivalence of $|u|$ suffices for both finality and initiality. In general $\{0\}\to[1]$ induces an equivalence on groupoidifications by contraction, while the outgoing comma at $1$ is empty. It therefore passes even all locally constant cocone tests. The inclusion of $1$ gives the dual failure. Also the latter inclusion is final but pulling it back along $0$ gives the nonfinal empty map to the point.

## 4. Sharp boundary for a fixed indexing target

For a small $\infty$-category $B$ in spaces, constant tests recover finality for **every** $u$ into $B$ precisely when $B$ is a groupoid. The same holds with all locally constant systems. Sufficiency was proved in §3. Suppose $B$ has a noninvertible arrow. In its homotopy category there is an arrow $f:x\to y$ without a right inverse. Otherwise every arrow $f$ would have $g$ with $fg=1$ and $g$ would have $h$ with $gh=1$, giving $f=h$ and $gf=1$. Form the presheaf pushout

$$
Q=1_B\cup_{y_B(x)} y_B(y)
$$

using $y_B(f)$. Evaluation at $y$ and then components gives the pushout of sets. The class of $1_y$ is outside the image of postcomposition by $f$, so it remains distinct from the point coming from $1_B$. Thus $Q$ is nonterminal. But taking the colimit over $B^{\mathrm{op}}$ sends both representables to points by §3 of the comparison paper applied to the identity of $B^{\mathrm{op}}$. Colimits preserve this pushout by adjunction. Hence $\mathrm{colim} Q\to\mathrm{colim} 1_B$ is invertible, the inverse induced by the pushout leg. For the right fibration $q$ of $Q$ this is $|q|$ by the total space formula and reversal, whereas $W_q\simeq Q$ by §2. This proves necessity. The component argument is specific to spaces.

**Internal sharpening.** In any of our topoi the same characterization holds for a fixed $B$ with recovery required also over every small context for its pullbacks. Sufficiency is unchanged. For necessity take an arbitrary generalized arrow $f:x\to y$ in its slice. Form exactly the displayed pushout. All steps identifying $|q|$ as invertible use just small colimits and classification, so by the assumed recovery $Q$ is terminal. Hence in this slice the pushout

$$
1\cup_{\mathrm{Map}_B(y,x)}\mathrm{Map}_B(y,y)
$$

is terminal. Let $I$ be the image subobject of postcomposition by $f$ in $\mathrm{Map}_B(y,y)$. Its characteristic map to the subobject classifier agrees on $\mathrm{Map}_B(y,x)$ with truth. Together with truth on the point it defines a map on the pushout. The point leg is an equivalence by terminality, so this map is truth everywhere. Thus $I$ is the entire codomain. Pulling the resulting effective epimorphism back to $1_y$ gives a cover on which there is $g$ with $fg\simeq 1_y$. Applying the same argument to $g$ in that context gives a further cover and $h$ with $gh\simeq 1_x$. On that cover $h\simeq fgh\simeq f$, whence $gf\simeq 1_x$. Invertibility descends since the subobject of equivalences is tested locally. In detail, the object of two inverse triangles with independent inverse arrows is subterminal over the given arrow: if inhabited, either inverse makes composition by the arrow an equivalence, making each triangle problem contractible. Its projection is an equivalence after the composite cover, hence also before it by Čech descent. Taking the generic arrow now shows that $B$ is groupoidal by completeness. This proof requires neither complements of subobjects nor a global choice of a noninvertible arrow.

Finally, representable **section** tests alone need not suffice. For $B$ the discrete three-object category and $A$ its full two-object subcategory, sections of each representable presheaf on either index are empty, since some factor is empty on each. Restriction passes but the missing object has empty comma. The same example defeats recovery of initiality by limits of only covariant representables in spaces. The valid representable test for finality uses colimits, or equivalently the full weight test.
