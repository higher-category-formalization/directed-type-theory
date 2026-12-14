---
type: research-note
title: "How local limits give a coherent right Kan extension"
---

[Research](../index.md) · [Applications and comparisons](index.md) · Next → [map](map.md)

# How local limits give a coherent right Kan extension

For a fixed diagram, existence of a limit for each comma restriction suffices. The proof constructs the action on arrows, including arrows between eligible diagrams. It assembles **spaces of cones** before looking for objects that represent them.

## Which theorem is being transported?

Gratzer, Weinberger and Buchholtz, *The Yoneda embedding in simplicial type theory*, version 4, pp. 24–25 and 29–30, define extension by adjunction. Theorem 5.4 assumes a complete target and dualizes the left construction. The indexing categories are small. The functor and target carry flat annotations, and the left formula is tested at flat diagrams and objects. Passing from pointwise adjoints to adjoints uses representability and cartesian families.

The Rzk proof examined for #1391 takes a family of limits in ordinary diagram and object variables. Projecting the apex already gives an operation in both variables. With function extensionality and Segal conditions on B and C, the proof identifies the counit as the identity transpose and proves the equivalence by composition.

Cisinski, Cnossen and Walde, *Synthetic Category Theory I*, draft of 10 December 2026, Theorem 13.1.8, isolate the individual diagram hypothesis. Opposing both indexing categories gives the orientation below. Riehl and Verity, *Elements*, author copy of 5 June 2025, Theorem 12.3.9, assume all limits of the relevant shapes. Their 2017 journal article on modules, Proposition 5.2.4, motivates the additional comma pasting test in the homotopy 2-category.

## Result

Use three nested Grothendieck universes for small data, the category of small spaces and larger bookkeeping. Fix small quasicategories A, B, C and any functor u from A to B. Write r for restriction along u. Let M be the full subcategory of Fun(A,C) on diagrams F whose restriction along the projection from b ↓ u admits a limit for each b in B. No cones are supplied.

There is a functor R from M to Fun(B,C) with a natural cell ε from rR to the inclusion i of M. The arrows RF(b) → RF(ua) → F(a) induced by the comma arrows and ε form a limiting cone. For every small quasicategory X, every P from X to M and every G from X to Fun(B,C), restriction followed by εP induces a natural equivalence of mapping spaces

    Nat_X(G, RP)  ≃  Nat_X(rG, iP).

Pointwise solutions exist exactly for eligible inputs. For these inputs universality implies pointwiseness by uniqueness with the cell retained. If every diagram qualifies, R is right adjoint to r.

## How the proof works

The external language uses diagrams as terms, transformations as cells and precomposition as substitution. Its quasicategorical interpretation realizes enriched Yoneda, straightening for spaces and evaluation of fixed-shape colimits of space diagrams together, independently of the extension theorem.

1. Set W(b)(a) = Map_B(b,ua). On space diagrams D, the formula T(D)(b) = Nat_A(W(b),D) gives a right adjoint to restriction. The comparison composes maps with restricted Yoneda arrows. Evaluation at the identity proves it on representables. Density and preservation of these colimits by restriction extend it to all space diagrams.
2. Apply T to a ↦ Map_C(c,F(a)). Sections over the elements of W(b) identify the result with cones from c. Eligibility makes each presheaf in c representable. The diagram on M × B already exists, so fullness places it entirely in the essential image of Yoneda. Inverting Yoneda there gives R. The lift with its comparison has contractible space of choices.
3. Transpose the comparison and use full faithfulness to obtain ε. Identity evaluation identifies the comparison on the entire space of maps from c to RF(b) with composition into the displayed cone. Using the spaces adjunction with parameters X and the opposite of C proves the family equivalence.

Changing X precomposes the same terms strictly. Universality covers even new tests that do not extend to X. Reconstructed solutions agree by equivalence with their cells. For any small v into B, pasting with the square for v ↓ u again gives a pointwise extension. Composing arrows and inserting an identity in the iterated comma give homotopy inverse maps on cone spaces. For other squares it suffices that the induced comma restrictions preserve the relevant limit tests. Pullbacks alone do not suffice.

Lurie’s *Kerodon*, 25 June 2026, Definition 7.3.1.2 and Proposition 7.3.5.1, supply the cone specification and existence criterion. A separate relative join and cylinder argument compares the same cell with the dual of *Higher Topos Theory*, 9 April 2017, Definition 4.3.3.2.

The paper reconstructs a known Yoneda strategy. Its contribution is an explicit derivation and joint interpretation of the reusable density, representation, counit and substitution arguments. Translation of the existing calculus, concrete Reedy soundness and machine certification remain open.
