---
type: research-note
title: "From individual limits to one universal arrow"
---

[Research](../index.md) · [Applications and comparisons](index.md) · Next → [comparison](comparison.md)

# From individual limits to one universal arrow

This is a derivation in [calculus](../03-language/calculus.md), with the paper interpretation in [model](../04-semantics/model.md). Letters (E) and (C) refer to the elements and constant-source tests there. The underlying extension theorem and the strategy of descent through Yoneda are known. Our contribution here is the organization as reusable tests, the explicit comparison through restriction and its normalization on the counit, and the proof of what may be substituted into the construction. No priority claim is made for the lemmas.

## Statement

Fix small u:A→B and a small target C. Put D=[A,C], L=[B,C] and write r:L→D for precomposition with u. For b in B write

    J_b = b↓u,     p_b:J_b→A,     γ_b:Δb ⇒ u p_b.

Call F in D eligible if for every vertex b there exists a limit of F p_b. There is no choice of cone in this predicate and no compatibility among choices. Write i:M→D for the full subcategory of eligible diagrams. This predicate is invariant under equivalence by transport of cones. Then there exist

    R:M→L,             ε:r R ⇒ i

such that for every F in M the cone

    Δ(RF)(b)  --(RF)γ_b-->  (RF)u p_b  --ε_F p_b-->  F p_b       (1)

is limiting. For every small X, P:X→M and G:X→L the map

    Nat_X(G,RP)  →  Nat_X(rG,iP),       a ↦ (εP) (r a)           (2)

is an equivalence of spaces natural in P and G. In particular this holds at X=1 for every test functor B→C. A single extension cell with limiting cones exists exactly for eligible F. For such F, being pointwise is equivalent to satisfying the universal arrow test. These cells are stable under comma pasting. If every F is eligible, r has right adjoint R. We do not require that r land in M in the partial case.

## 1. An ambient calculation from smaller operations

Write Q_I=[I,S], h_b=Map_B(b,−) in Q_B and U:Q_B→Q_A for restriction. Define

    W_b = U h_b,            T(D)(b) = Map_{Q_A}(W_b,D).

Locally in this step D denotes a space diagram. W:B^op→Q_A is a functor before any limit in C is considered. Hom and currying yield T:Q_A→Q_B. The following comparison is natural in H in Q_B and D in Q_A:

    χ_{H,D}: Map_{Q_A}(UH,D) → Map_{Q_B}(H,TD).                 (3)

Indeed form η_H:H→TUH from the natural composite

    H(b) ≃ Map_{Q_B}(h_b,H) → Map_{Q_A}(U h_b,UH)

using the action of U. Set χ(f)=T(f)η_H. Thus its value at b sends x in H(b) to f composed with U of the Yoneda arrow for x. This formula describes maps of spaces by functoriality of Hom. At H=h_b evaluation of (3) on id_b identifies the composite with the identity of Map(W_b,D). Thus χ is an equivalence on representables.

Here is the density step with its indexing direction. For any H take p:E_H→B as in (E). On E_H^op form the diagram h_{p(−)} into Q_B. A cocone to Z is, by dual (C) and Yoneda, a section over E_H of Zp. Choose the cocone to H for the diagonal section s. Composition of this cocone with f:H→Z gives (fp)s by naturality in Z. This identifies the colimit test with (E) and proves that this particular cocone is a colimit, including when E_H is empty. It remains a colimit after applying U by the fixed-shape computation. Consequently, in the naturality square for (3) formed by mapping out of this cocone, the two vertical maps from (3) to the limits of the corresponding mapping spaces over E_H are equivalences. In detail, each vertical map is restriction to the cocone, followed by dual (C), and the map on sections below it is induced by χ on h_{p(e)}. That map is an equivalence of diagrams by the representable calculation, hence an equivalence on sections. This proves (3) for all H.

The unit criterion now yields U ⊣ T with this very η. For any parameter I, postcomposition induces the adjunction on I-diagrams. Its forward comparison is again f ↦ T(f)η with the whiskered unit. In particular evaluation at any vertex of I recovers (3), and restriction of I commutes with that comparison up to the natural composition homotopies. This derivation of the ambient adjunction avoids presupposing extension in spaces.

## 2. Actual cones and the comparison cell

Let y:C→[C^op,S] be Yoneda. Denote by Y_I:[I,C]→[I,[C^op,S]] its postcomposition. It is fully faithful by the full image argument. Set

    N_F(b)(c) = Map_{Q_A}(W_b, Map_C(c,F−)).                     (4)

This is an honest diagram simultaneously in F,b and c with c contravariant. It is obtained by currying Y_A F as a C^op-diagram of Q_A, applying T, then uncurrying back. No representatives are chosen.

For fixed b and any c, (E) identifies (4) with the sections of Map_C(c,Fp_b−) on J_b, since W_b classifies the pullback of b↓B. By (C) these are cones from c. We detail two compatibility assertions because an objectwise equivalence of possible apexes would be insufficient.

**Cone test.** Each cone l:Δz⇒Fp_b gives a map y z→N_F(b) that is an equivalence exactly when l is limiting. Apply y to l and curry to get, with variable c, a map of J_b-diagrams

    Δ Map_C(c,z) → Map_C(c,Fp_b−).

Take sections, precomposing with the map of a space into its constant sections. Use the inverse of (E), natural in the target diagram. This constructs the asserted map of presheaves. At a fixed c its value sends t:c→z to the section of the cone l (Δt), by (C) and composition. Indeed applying Map_C(c,−) to this composite and evaluating at id_c gives exactly the preceding action on t, by the identity law. This argument works on the space Map_C(c,z) itself by evaluation. Thus pointwise detection of equivalences and the definition of Lim prove the assertion. In particular eligibility makes each N_F(b) representable.

**Counit test.** For any K:B→C and e:rK⇒F let α(e):Y_B K→N_F be the adjunct of Y_A e under the C^op-indexed adjunction in step 1, with currying understood. Its component at b,c is

    Map_C(c,Kb) → Map_{Q_A}(W_b,Map_C(c,F−)).
    
By (3), write H=Map_C(c,K−). An input t gives the Yoneda arrow h_b→H, restricted to A and followed by Map_C(c,e−). Under (E) the restricted arrow is the section Hγ_b acting on t by the normalization proved in [model](../04-semantics/model.md). After the final composition the section is precisely the one for the cone

    Δc --Δt--> ΔKb --Kγ_b--> Ku p_b --e p_b--> F p_b.

Again the identity holds up to homotopy as maps from Map_C(c,Kb), since the normalized inverse Yoneda operation was identified on that space. By (C), α(e) is an equivalence iff the cones from this e are limiting at every b. This is a test on a specified cell. No naturality in b was inferred from independent choices at b.

## 3. Representation, descent, and families

Apply the full image argument to y with index M × B. By step 2 the functor (F,b) ↦ N_F(b) factors up to equivalence, giving R:M→L and an equivalence

    a:Y_B R ≃ N_i

in M-diagrams. In this expression and below composition into diagram categories is pointwise. The space of such lifts together with the displayed equivalence is contractible by full faithfulness on diagrams and passage to cores. This proves directed coherence in both variables. In particular one never has to extend the choices of local limit cones across the edges of B.

For any X,P,G as in the theorem the composite

    Nat_X(rG,iP)  ≃  Nat_X(Y_A rG,Y_A iP)
                   ≃  Nat_X(Y_B G,N_{iP})                       (5)

is a natural equivalence. The first step is full faithfulness. For the second use the adjunction of step 1 with parameter X × C^op. Currying identifies restriction on the B-coordinate with postcomposition by U, including on cells. Denote (5) by β. Take X=M, P=id and G=R. Lift a through (5) to obtain ε together with a homotopy β(ε)≃a. Such lifts have contractible space, being a homotopy fiber of an equivalence. On vertices of M this is the comparison α of step 2, so (1) holds.

For arbitrary X precompose the generic data with P. In (5) the unit is whiskered, and Yoneda and restriction commute with precomposition. Thus β(εP)≃aP. By naturality in G, the composite of (2) and (5) sends d to

    G --d--> RP    mapped by Y_B, followed by aP.

This is an equivalence of mapping spaces by full faithfulness and invertibility of aP. Since (5) is an equivalence, so is (2). The homotopy of maps here is the naturality square of the whiskered unit followed by associativity. It holds over the entire space of d. Nat in (2) denotes the full mapping space in the power, so naturality includes the X-direction. For X=1 this proves the universal arrow property and for M=D it proves the adjunction by the counit criterion.

For a fixed eligible F, any pointwise pair (K,e) has α(e) invertible by step 2, so the same factorization through (5) gives its universal property. Conversely fix F and let the presheaf on L be G ↦ Map_D(rG,F). A pair is universal exactly when its Yoneda map from y_L K to this presheaf is an equivalence, because Yoneda evaluates that map to e and acts by restriction and composition. The space of universal pairs, retaining the arrow and allowing equivalences with compatible homotopies, is therefore the space of representatives with their comparisons. It is contractible when inhabited by the full image argument. For eligible F it contains the constructed pointwise pair, so every universal pair is pointwise by transport. Existence of any pointwise pair implies eligibility by its displayed cones. We made no converse assertion from a universal pair alone without eligibility.

## 4. Precisely what varies

A diagram X→D is eligible vertexwise exactly when it factors through M. With that factorization, obtain the diagram R P and the cell εP. For σ:X'→X restriction gives (RP)σ=R(Pσ) and (εP)σ=ε(Pσ) for the same generic choice. Identities and nested substitutions follow by composition, also on cells and higher parameter simplices by the substitution theorem. Formula (5) for X' proves universality against **all** X'-tests, even those that do not extend to X. Independently obtained generic solutions, with cell, lie in a contractible space by the same presheaf argument using (2) at X=M, P=id in the power categories. These comparisons preserve the universal cell. Independently selected witnesses can differ as terms.

There is also a variance statement if u changes while A,B,C stay fixed. Take the full subcategory Z of [A,B]^op × D on eligible pairs. The presheaf

    (u,F) ↦ (G ↦ Map_D(G u,F))

is a functor Z→[L^op,S] by composition and Hom. Step 3 proves that its values are representable. Full image gives a functor Z→L with a coherent representing equivalence. At fixed u it agrees with R with its universal structure by Yoneda. In particular an arrow u→u' gives comparison from the solution at u' to that at u for fixed F, when both exist, via precomposition with G u→G u'. There is no ordinary evaluation of u covariantly on Z, so this assertion uses the representing bifunctor. It does not assert a covariantly varying counit on Z.

## 5. Pasting with commas

Take any v:X→B, form E=v↓u with q:E→X, p:E→A and λ:vq⇒up. Given a pointwise (K,e), the pasted cell

    Kvq --Kλ--> Kup --e p--> Fp

exhibits Kv as a pointwise right extension along q. We give the extra proof since neither substitution above changes A.

Fix x in X and put J=x↓q, I=vx↓u. Write π:J→E. There is i:I→J setting the first arrow to id_x, and m:J→I composing the arrows

    vx --v t--> vy --s--> ua,       t:x→y,   s:vy→ua.

These functors are over A. Here are details ensuring the coherent contraction used below. On J the two displayed arrows are composable transformations of diagrams. Choose their composite d with its triangle in [J,B]. This defines m with arrow d. On I the first arrow is an identity, so the triangle gives mi≃id over A by the unit law. There is a transformation i m⇒id_J with A-coordinate the identity. In the x↓X coordinate take the arrow from the constant id_x to t. It is induced by the square from the constant source arrow to t, obtained by precomposing the universal arrow with min on [1] × [1]. In the B-arrow coordinate take the square from d to s with source edge v t and target edge the identity. Explicitly, map the square to the chosen triangle with the top row (0,2) and bottom row (1,2), where rows are indexed by the transformation direction. These squares agree on the common coordinates and so define the transformation in the pullback description J=(x↓X) ×_X E. The unit comparison for mi can likewise be taken over A: the restricted triangle has first edge the identity, and gives a homotopy between d i and the original arrow in the mapping space with fixed endpoints. A right or left homotopy of parallel arrows here gives a path in the arrow fiber by the standard triangle-to-square degeneracy.

For any c the restriction of cones from c over J on Fpπ to cones over I on Fpπi is an equivalence. Pullback by m is its inverse up to homotopy. One composite uses mi≃id. For the other, whisker a cone with i m⇒id_J. Both the constant source and the target Fpπ send the transformation to identities, so the naturality square identifies the two cones by a homotopy. This is a homotopy of the maps of cone spaces by evaluation on the whole space of cones, equivalently by precomposition of the universal cone with the displayed transformation.

The cone of the pasted cell at x restricts along i to (1) at vx up to the identity law. Its comparison on every c is therefore an equivalence by the preceding restriction calculation. This proves pointwiseness. Step 3 gives the global mapping-space property for that very pasted cell. Taking components gives the ordinary right extension and all its comma tests in the quasicategorical homotopy 2-category, the criterion of Riehl and Verity 5.2.4(ii) in the ledger.

For a general square with w:A'→A, u':A'→X and λ:vu'⇒uw the same reasoning suffices if the induced functor x↓u'→vx↓u preserves the relevant limit test by restriction, for example if it is initial for limits. This follows by restricting (1) along that functor and using the composition triangle defining it. An arbitrary pullback does not ensure this. Take B=[1], A the endpoint 1, X the endpoint 0, C=[1] and F at 0. The solution is constant 0 since both comma categories are points. The pullback has empty source, so its required value at 0 is terminal 1. This only excludes unrestricted base change.

Finally a functor C→C' preserving the particular cones (1) carries the pair to a pointwise solution by definition, giving the usual equivalence to a solution in C' with the same composite cell. No global completeness or preservation of all limits is necessary for this fixed input.
