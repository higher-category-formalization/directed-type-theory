---
type: research-note
title: "From the two boxed maps to a family on the whole context"
---

[Tiny intervals](../index.md) · [Triangulated axioms and stratified directed-univalence audit (AE–AN)](index.md) · Next → [glue-audit](glue-audit.md)

# From the two boxed maps to a family on the whole context

**Tags on all statements and derivations AH through AJ.** External choice as in L for the derived semantics, and as in AA for generic split codes. No choice in the formal derivation. Vertex detection only by N or the indicated proof. Strict pullbacks not assumed, split substitution only where constructed. Universe hierarchy / resizing uses the nested bounds of L with AA's thresholds on the split side, natural levels in X, and no resizing. Take a finite segment with room for every displayed successor and any code for the schemas themselves.

## AH. Paths, extension and the input proposition

Let $D\to X$ be a shape domain, $K\subset D$ the union of the boundary positions, $Y\to D$ a family, and $a$ the prescribed section over $K$. Denote the relative section objects on domain and boundary by $P,Q$. The extension object is $P\times_Q X$ over $X$ along $a$. A coherent system on a union gives one section there by descent, since unions of these subobjects are pushouts along intersections. In split syntax one has the stronger compatibility by judgmental equality at the overlaps. For two extensions the path type is the space of paths in $P$ whose restriction in $Q$ agrees with the constant path of $a$ after using the two boundary identifications. This follows by taking the diagonal of the pullback, or taking the fiber of the path comparison between the two given triples. Paths of sections are sections of paths, by preservation of limits by the section functor. Thus the canonical extensionality map into the extension of pointwise paths with reflexivity boundary is invertible. The description identifies the map by path induction. It does not discard the agreement with reflexivity. It gives ExtExt, including for changing $D,K,a$ by pullback. FunExt is the boundary-free product calculation, and WeakFunExt follows because a product takes a family equivalent to the terminal family to a terminal family. These quantify over any admitted domains and families with products at their maximum level. A witness quantified over $U_i$ lives at least at $i+1$.

In AB the plain relative section table implements that fiber. Indeed restriction of sections of a display over the domain to the boundary is a fibration on enriched section spaces by the pushout product of the boundary mono with vertical horns. After any test the strict fiber therefore computes the homotopy fiber. For comparison with derived sections, all tests are cofibrant, displays fibrant in the slice, and the domains and boundaries over parameters are objectwise Kan fibrations by the discrete horizontal guard construction of AB. Their pullbacks compute derived pullbacks. Thus enriched adjunction on tables computes the stated map. This argument concerns the plain extension. A safety condition is additional data on admissible sections.

**From lines to propositions.** For a family $p:Y\to X$, the II hom with endpoints is the fiber of restriction of $X^L$ to the two ends. The dependent hom over such a line with lifts $u,v$ at its endpoints is the section space along that line with both values fixed. Summing over $v$ cancels the terminal boundary condition. Indeed for each section the possible $v$ together with identification with its last value form a contractible space. The result is the fiber over $u$ of evaluation at zero. Summing over endpoints of the original line likewise recovers $X^L$. Hence the product of the contractibility tests for every line and start is the assertion that

$$
q_p:Y^L\longrightarrow X^L\times_X Y
$$

is an equivalence. These are calculations in the whole base of the tests, so any parameter can remain. For a family in a context with some variables held fixed, replace the powers by relative line sections in that slice. This distinction explains why the test on a single type does not suffice to classify families.

In detail, for $z:L\to U_i$ let $P_z$ denote the type of sections of its decoding, and define

$$
m(z)=\prod_{a:\mathrm{El}(z(0))}\mathrm{isContr}(\sum_{u:P_z}u(0)=a),\qquad p_i(z)=\prod_{r:L\to L} m(z\circ r).
$$

All powers and quantifiers here are internal, so reparametrizations can vary. Both expressions are level $i$, using $\mathrm{isContr}(B)=\sum_{b:B}\prod_{x:B}(b=x)$. This is a proposition because if it has a center then $B$ and all its path fibers are contractible, so the entire sum is contractible. Products of propositions are propositions by the path formula. The second expression is exactly ordinary II covariance over the realized interval with the parameters held fixed, by the preceding calculation. It supplies the proposition used in the fork, with its proof, as a **closed** map $F U_i\to\mathrm{Prop}_i$ in $C$. Here $\mathrm{Prop}_i$ is the full subtype of $U_i$ on propositions, and the map can be used crisply. This builds the input independently of any classifier for covariant families. For any $h:X\to U_i$ the comparison $Fh$ satisfies $p_i$ on every line precisely if it satisfies $m$ there. One direction uses identity and the other composes the line in $X$ with the given $r$. This is an equivalence between the two universal tests by propositionality. No identification at a single $z$ is required.

## AI. Comparison with the fork's fiber construction

The fork takes rar on **boxed codes**, has a boxed counit, defines its transpose by the counit and postulates an inverse with two paths. At level $j$ use the map $bU_j\to bU_j$ obtained from the action $A\mapsto RA$ on the core of small global types. The representation of all small types and the adjunction on a space of parameters in Q give this action, including transport around loops of types. For $A,B$ crisp the map on boxed functions is the constant-space image of

$$
\mathrm{Map}(B,RA)\longrightarrow\mathrm{Map}(FB,A),\qquad k\longmapsto \epsilon_A\circ Fk .
$$

The family of counits is a global section over the crisp parameter of types, hence can itself be boxed. The inverse is $l\mapsto Rl\circ\eta_B$ with $\eta$ here the unit of $F\dashv R$. Naturality and the two triangles give the two paths, over the full space of inputs. In particular untransposing $f\circ\epsilon_A$ gives $Rf$ for a crisp $f:A\to A'$. Precomposition by $g$ corresponds to precomposition by $Fg$. This identifies the derived functorial maps in the written construction. The equivalences are natural even when $K$ changes in Q. One may use different input levels by metatheoretic inclusion into a common larger bound and restriction back by the smallness test in L. No equality of lifts of codes is involved. This proves Axiom 3. It is not an ordinary internal adjunction on unboxed functions, which M excludes.

Let $u:\tilde P\to P$ be the projection from pointed propositions to $P=\mathrm{Prop}_i$. The total is contractible. A pointed proposition is equivalent to unit by its chosen point and the paths in the proposition. By P this gives its path to the pointed unit with contractible choices of point identification. Thus the projection corresponds to truth, is monic and has small fibers. Both total and base are at $i+1$. For any crisp $p:F U_i\to P$ let $M\to F U_i$ be its pullback of $u$ and $\bar p=R p\circ\eta_{U_i}$. The fork's amazing predicate at $a$ is the fiber of $R u$ at $\bar p(a)$. On the whole universe this gives

$$
U_i\times_{R P}R\tilde P\simeq U_i\times_{R F U_i}R M .
$$

Indeed $R$ preserves the defining pullback of $M$, and pasting gives the formula. It preserves the mono by the diagonal test. For a generalized point of $RP$ on $yB_q$, the fiber of $R u$ is the section space of the original family over $F yB_q$ by adjunction. This diagram is bottom-small and the family relatively $i$-small. The small limit proof of L gives level $i$ **before** taking a code for the fiber. This is the dependent bound also needed for $R$ of the unrestricted generic projection. It avoids a syntactic downcast of an identity type in $RP$ at level $i+1$. Recode by P, or use the small family operation in AJ.

For any $h:X\to U_i$ a section of that fiber family over $X$ is a map to $R\tilde P$ with path over $\bar p h$. Under the displayed boxed comparison on global maps, including its path action, this is precisely a lift of $p Fh$ to $\tilde P$. Indeed $\epsilon_P F(\bar p h)=p Fh$ by naturality and the triangle. The inverse transposes the map consisting of the predicate code paired with its witness, and uses naturality at $u$ for its required path. Equivalently the forward operation takes the equality with constant truth through transposition, since $R$ preserves the terminal total. These describe the two written predicate transpositions. Both results have propositional witness spaces, hence these maps agree with any constructions of the indicated types and their two composites are identities up to path. For crisp $X,h$ apply $c$ to these section spaces, pointwise over a space parameter. The result is precisely the boxed transposition of the fork. For arbitrary $X$ this is a comparison of spaces of sections, natural by pasting, without converting arbitrary local variables to crisp ones.

Use $p=p_i$ from AH. The factorizations of $h$ now say $q$ is invertible for its decoded family, by AH and base change of the line comparison. The subtype $S_i$ at $i+1$ therefore represents the core of **all** relatively $i$-small covariant families by R. Its projection to $U_i$ is monic and its decoding is univalent. One can first transpose at the closed $X=S_i$ with $h$ its projection and proof its second projection. Extraction yields the test on every line in $S_i$. Composing with any $X'\to S_i$ gives ordinary covariance there, using the identity reparametrization. This is the passage from crisp data to the fully variable assertion in the fork. A local term of the subtype enforces motion of the whole context. The family supported on the initial endpoint alone has space-valued fibers at both endpoints but fails this test on the identity line.

**Level ledger.** Schema parameters that use all codes are taken above their entries. In particular the closure proofs using a bundled space of data must be instantiated at a larger base level than the small output.

| Data in a fixed instance | Level | Use |
| --- | --- | --- |
| $L$, all finite cube and simplex shapes, comparison and endpoint topes | zero | shape realization and tests |
| $a:U_i$, its decoding | $i+1$ for the type of codes, $i$ for decoding | ordinary univalence at $i$ |
| $F U_i$, $P$, $\tilde P$, $R P$, $R\tilde P$ and the maps between the indicated objects | $i+1$ | rar at least at $i+1$ |
| $m,p_i$ as decoded propositions, fibers of $Ru$, proof field of $S_i$ | $i$ | AH and the small-test argument |
| $S_i$, its boxed points, arrows, triangles and total tuples of composable maps | $i+1$ | use $U_{i+1}$, including for the boxed code of $S_i$ |
| $U_i$ as a boxed code, the code of $P$ and the pointed projection's total, the code of $S_i$ | elements of $bU_{i+1}$ whose type is at $i+2$ | no $U_i:U_i$ |
| Cube separation on bundles of $S_i$-data and on totals | at $i+1$ for the objects tested, schema over their codes at $i+2$ | endpoint proof |
| General base $X$ at $j$, sections of a proof or decoded family on $X$ | maximum of $j,i$ | mixed-level transposition using a common bound |

Flat, reversal and root preserve the indicated relative bounds. A proof expressed by paths of codes can be larger than its small equivalent. For example the path comparison in the Rezk assertion starts at level $i+1$ and the decoded equivalences have level $i$. Use a lift where an equal level is required. All tower comparisons are by the induced inclusions on actual small families, which commute with AH and the pullback calculation up to the classification equivalence. Neither the level nor the presentation of a particular witness is silently changed.

## AJ. An open derivation using only a map of line presentations

Here is a more economical input to the existing X rules than a supplied predicate. It separates access to a line of codes from the covariance test. Use a flat prefix $K$, its cube block $X=K.c$, then $X^+=X.F$. Let $W_i$ here denote the **plain extension** of $U_i$ along one fresh cube coordinate, true guard, no boundary. Use this symbol only in AJ, independently of the split universe total in AA. Declare in the flat prefix a variable

$$
k:M_c M_F(\prod_{z:\mathrm{Tr}(U_i)}W_i).
$$

Form its type before the declaration, then weaken through the extended prefix and open twice. This is legitimate since the parent universe is formed over the cube block, and both the trace and $W_i$ in the fresh child there have level $i+1$. Denote the resulting function by $k'$. In the child with $z:\mathrm{Tr}(U_i)$ put $l=k'(z)$. Form the following **types**, with brackets here recording the single patch of a plain extension.

$$
B(l)=\prod_{a:\mathrm{El}_i(l@0)}\mathrm{isContr}(\mathrm{Ext}_{t} \mathrm{El}_i(l@t)[t=0\mapsto a]).
$$

The guard is true and $t=0$ abbreviates $t\le 0$. On the patch $l@t$ converts to $l@0$ by entailed shape equality, so the boundary term is legal. The contraction expression uses only sums, products and identity. This gives a type at $i$. At $X.x:U_i$ use the X list $d_{U_i}$ to obtain

$$
A_k(x)=M_F(B(k'(z))[d_{U_i}]),\qquad S_k=\sum_{x:U_i}A_k(x).
$$

Here $A_k$ is at $i$ and $S_k$ at $i+1$. Quoting $B$ before substitution gives the input code of X. A body $v$ of type $B(k'(z))$ in the fresh child extended just by $z$ gives $x\mapsto\mathrm{box}_F(v[d_{U_i}])$. Given a body of $A_k(x)$ run it with that motive at $z$. At a trace the round trip is the cut of $v$ by X. For example once the contraction at a start is available its first projection evaluated at one gives a transported point, and evaluation at zero returns the start by the arbitrary-section boundary equation. The entire formation commutes strictly with prefix substitutions by Y, including the patch. This is an open derivation. There is no entailment in X allowing application of an arbitrary trace variable as a plain extension.

**Realization of the input.** Choose $k$ once over the terminal flat prefix. The AC comparison for the parent universe identifies the decoded trace there with $F V_i$. The AB plain extension table for $U_i$ is also isomorphic to $F V_i$ by uncurry and the AA coding isomorphism. Compose the first isomorphism with the inverse of the second and curry. Box the resulting section by the two adjunctions. This is an actual semantic value of the declared parameter and pulls back literally to every prefix. It involves no test of covariance. For any child parameter the extension inside $B$ represents the homotopy fiber in $m$ by AH. Thus $B$ realizes $m$, whose root agrees with that of $p_i$ by AH and AI on all bases. The semantic $S_k$ with its projection and decoding realizes $S_i$ by AC and AD. This proof never requires that the two line **codes** convert. An arbitrary assignment to $k$ would not suffice for the classifier theorem. A constant line reader returning unit, for instance, makes every test pass.

This factors the needed input into an ordinary comparison of two presentations of lines and a formal construction from it. It adds no constant, equation or inverse rule to X. In particular no closed term for that comparison, universal line lifting on ordinary extensions in the parent block, univalence, ExtExt or the subsequent equivalence proofs is inferred from normalization. The calculus has no general substitution dropping $F$ to perform the last step. The interpretation supplies these mathematical maps at their stated scope.
