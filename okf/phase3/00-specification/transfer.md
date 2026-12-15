---
type: research-note
title: "Categorical signature, translation, fragment, extra instances and extraction"
---

[Phase III](../index.md) · [Common specification (8c97f8ab716bc372)](index.md) · Next → [models](models.md)

# Categorical signature, translation, fragment, extra instances and extraction

Interface summary for frozen specification `8c97f8ab716bc372`. This file records the established proof-transfer interface (3c) between C1 and the polarized diagram calculus without adding or altering any rule in `judgments.md`, `equality-policy.md` or `assumptions.md`.

## Target diagram calculus and sharpening

- **Diagram calculus $D$** (`[05-extraction/diagrams.md](../05-extraction/diagrams.md)` D §§1–4): finite split display calculus over a fixed finite ordered level-0 signature (plus the directed signature constants $D, P, w$ and safety), equipped with unit, $\Sigma$, $\Pi$, based path lifting $I_A(a, b)$ with constant path $\rho_a$, directed relative sections with ordered patches and optional marks, and ordered pattern congruence (no $\eta$). D §4 gives an independent interpretation in locally cartesian closed categories with probe intervals.
- **Sharpening and equality reflection** (`[05-extraction/diagrams.md](../05-extraction/diagrams.md)` D §3, Lemma D3): embeds $D$ into a single C1 block by placing a level-1 frame of code variables $c_F \to U_0$ before the parameter telescope and decoding each symbol pull as $\mathrm{El}_0(c_F\, a_1 \cdots a_k)$. Full C1 conversion reflects display and parallel coordinate equality in $D$.

## Polarized conservativity and obstructions

- **Conservativity with admissible extra hypotheses** (`[05-extraction/relative-interpretation.md](../05-extraction/relative-interpretation.md)` G §§1–7, Theorems G1, G4, G7; `[05-extraction/opaque-codes.md](../05-extraction/opaque-codes.md)` O §§1–4, Theorem O1):
  - For a negative diagram telescope $X$, a positive diagram display $B$, and any finite admissible extra C1 telescope $\Psi$ (generated at levels $\ge 1$ by universes $U_n$, $\Pi$ with arbitrary domain and admissible body, $\Sigma$, $M_\mu$ and plain extensions, with no free comparison path or new safety axiom), sharpening induces a natural bijection on strict conversion classes:

$$
\mathrm{Sect}_D(X, B) \simeq \mathrm{Tm}_{C1}(X^s.\Psi, B^s).
$$

  - Arbitrary finite C1 derivations—including intermediate universes, modalities, admissible extra hypotheses in $\Psi$ and internal C1 reasoning—are eliminated on this fragment (subject to the obstructions below: fixed code paths and local univalence data are not unconditionally erasable).
  - When free based path endpoints ($W$) are interleaved, G7 returns a diagram section $b$ over $W$ together with a C1 comparison path $q : \mathrm{Id}_{B^s}(b^s, t)$ computing to $\mathrm{refl}$ on the constant restriction $i^+$.
- **Sharp obstructions** (`[05-extraction/relative-interpretation.md](../05-extraction/relative-interpretation.md)` G §§8–9; `[05-extraction/opaque-codes.md](../05-extraction/opaque-codes.md)` O §5): (1) free-endpoint paths cannot generally be erased to strict equality; (2) arbitrary fixed code paths and local univalence data cannot be erased; (3) forward/opaque computations cannot be erased unconditionally.

## Effective extraction and dependency accounting

- **Terminating extraction** (`[05-extraction/effective.md](../05-extraction/effective.md)` X §§1–8, Theorems X1–X6):
  - `Find` (X §2) and direct normal-tree reconstruction `X3` (X §3) compute a terminating effective inverse on certified finite C1 derivations in the polarized fragment, using K Proposition 7.2 for evidence tables.
  - `X4`–`X5` implement the two based liftings for free endpoints and rerun compatibility on constant restriction.
  - `X6` tracks used target and source signatures, support closure, written levels and proof levels separately (accounting for the $h \ge n + 1$ certificate reserve of L Lemma 1.2) before semantic comparison (`[08-synthesis/synthesis.md](../08-synthesis/synthesis.md)` VI §§2–4).
