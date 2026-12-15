---
type: research-note
title: "Intrinsic directed structures, model morphisms, weak equivalences and change of base"
---

[Phase III](../index.md) · [Common specification (8c97f8ab716bc372)](index.md)

# Intrinsic directed structures, model morphisms, weak equivalences and change of base

Interface summary for frozen specification `8c97f8ab716bc372`. This file records the established directed internal language interface (3d) for fixed, varying and bounded elementary grounds without adding or altering any rule in `judgments.md`, `equality-policy.md` or `assumptions.md`.

## Intrinsic geometric models and fixed-ground equivalence

- **Intrinsic frames and recognition** (`[06-internal-language/recognition.md](../06-internal-language/recognition.md)` R §§1–4, Theorems R1–R2):
  - Over a ground $\mathcal{B}$ of space-valued presheaves on a small elegant Reedy index $I$ (with $I \times \Delta$ also elegant Reedy), a geometric C1 frame consists of a flat category $\mathcal{F}$ with a conservative pullback-preserving Frobenius adjunction $p_! \dashv p^*$ to $\mathcal{B}$, a directed category $\mathcal{E}$ with $C : \mathcal{F} \to \mathcal{E}$ and cosimplicial generators $L_n X = CX \times d[n]$ satisfying the simplex coproduct relation, full comprehension for bounded small-map classes, and a signature tuple $(D, P, M, w)$.
  - Theorem R1 reconstructs $\mathcal{F} \simeq \mathcal{B}_{/S}$ ($S = p_! 1$) and $\mathcal{E} \simeq \mathrm{Fun}(\Delta^{\mathrm{op}}, \mathcal{F})$; Theorem R2 builds all universal C1 operations on the resulting family categories.
- **Presentations, model maps and localization** (`[06-internal-language/presentations.md](../06-internal-language/presentations.md)` R §§1–7, Lemma R3a, Theorems R3–R4; `[06-internal-language/instance.md](../06-internal-language/instance.md)` R5):
  - Distinguishes **strong model maps** (preserving ambient operations and acting by signature equivalence, which transport all dependent terms) from arbitrary forward signature transformations (which form a separate category and do not transport arbitrary dependent terms).
  - Establishes the fixed-ground $\infty$-categorical equivalence $\mathcal{P}[W_{\mathcal{P}}^{-1}] \simeq \mathcal{R}$ between split named presentations inverted at index isomorphisms plus objectwise parameter weak equivalences and intrinsic geometric C1 models (with unpointed form as the slice over the signature classifier $K$ in R3a).

## Varying grounds, total localization and elementary bases

- **Change of ground and total localization** (`[06-internal-language/grounds.md](../06-internal-language/grounds.md)` B1–B2; `[06-internal-language/total.md](../06-internal-language/total.md)` B3; `[06-internal-language/varying.md](../06-internal-language/varying.md)` B5):
  - Characterizes admissible ground changes among inverse-image functors preserving ambient dependent products and the positive classifier (restricting along discrete fibrations $u : J \to I$, slice pullbacks and signature equivalences).
  - Theorem B3 proves total localization on mapping spaces across varying grounds, including nonfibrant parameters for strict names.
- **Exhaustive elementary unions and obstruction** (`[06-internal-language/elementary.md](../06-internal-language/elementary.md)` B4 §§1–4):
  - For a countable increasing sequence of inaccessible heights $\kappa_n$, the nonpresentable exhaustive union $\mathcal{B} = \bigcup_{n \ge 0} \mathcal{P}_{\kappa_n}(I)$ models all finite C1 derivations and satisfies total localization provided directed objects have a common stage bound across all degrees and ground changes preserve stage colimits (Theorem B4).
  - **Obstruction** (`[06-internal-language/elementary.md](../06-internal-language/elementary.md)` §4): unrestricted simplicial realization in this union fails because the wedge of $\kappa_n$ copies of $\Delta[n]/\partial\Delta[n]$ is degreewise bounded yet maps to $S^n$ with at least $2^{\kappa_n}$ components, breaking $Q \dashv C$. General Petrowitsch elementary $\infty$-toposes without probe families and stage-colimit preservation remain outside B4 (`[08-synthesis/synthesis.md](../08-synthesis/synthesis.md)` VI §§2, 5).
