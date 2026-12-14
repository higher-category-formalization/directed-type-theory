# Directed type theory

Can pointwise limits give a right Kan extension without assuming that the limits already vary functorially? This project uses that question to study what a proof must preserve when it moves between a directed type theory and analytic models of higher categories.

**[Read the paper](okf/research/00-program/integrated.md)** · [Browse the collection](okf/research/index.md) · [Trace the proofs](okf/research/00-program/integration-map.md) · [Check the sources](okf/research/00-program/evidence-map.md)

## Status

Phase I is a public research draft generated and reviewed by AI agents. Independent mathematical review and machine verification remain open. The proposed interpretation covers a specified fragment. It does not establish soundness of the existing Rzk language or compiler. The model uses external choice and a finite hierarchy of strongly inaccessible bounds in a larger metatheory.

## How to review a claim

1. Compare the [judgments](okf/research/03-language/language.md) with the [model](okf/research/04-semantics/general-model.md) and [soundness argument](okf/research/05-results/soundness.md). Check which substitutions are allowed and which computations hold strictly.
2. For Kan extensions, compare the [internal construction](okf/research/06-applications/comma.md) with the [analytic construction](okf/research/06-applications/assembly.md). Record the parameter contexts and the exact limit hypothesis in each.
3. Check the [comparison](okf/research/05-results/export.md) on the specified counit. Identify where a path, a class or a coherent choice is required. When proposing a correction, give the section, disputed inference and missing hypothesis.

## Relation to HCFP

The [Knowledge Hub](https://github.com/higher-category-formalization/synthetic-and-analytic-higher-categories) coordinates formalization and integration. This repository holds the mathematical specifications and paper proofs. The [implementation notes](okf/research/07-decisions/implementation.md) and [open questions](okf/research/07-decisions/hub-proposal.md) are proposals. They do not change project priorities or discharge formal obligations in [Rzk Lean Core](https://github.com/higher-category-formalization/rzk-lean-core).

The integrated paper sets the scope of the claims. Earlier comparisons and implementation assessments refer to the versions examined during the study.
