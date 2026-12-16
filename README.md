# Affirmative Resolution of Bardakov's Question 3 (`arXiv:1409.2823`, Section 8.3) in Pure Lean 4

[![Verify Lean 4](https://github.com/sntntHb/bardakov-question-3-virtual-welded-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/bardakov-question-3-virtual-welded-lean4/actions/workflows/verify.yml) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25264774.svg)](https://doi.org/10.5281/zenodo.25264774)

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0%20%28Init--only%29-blue)](https://lean-lang.org/)
[![Axioms](https://img.shields.io/badge/Custom%20Axioms-0-brightgreen)](#formal-verification)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR%20%234956-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4956)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Problem Statement

From R. Fenn, D. P. Ilyutko, L. H. Kauffman, and V. O. Manturov, *Unsolved problems in virtual knot theory and combinatorial knot theory* (`arXiv:1409.2823`, Section 8.3, "Questions from V. Bardakov", **Question 3**; catalog ID `FORM-21552`):

> Let $\rho_A : VB_n \to \mathrm{Aut}(F_{n+1})$ be Bardakov's extension of the Artin representation to the virtual braid group $VB_n$, acting on $F_{n+1} = \langle x_1, \dots, x_n, y \rangle$ by
> - $\rho_A(\sigma_i) : x_i \mapsto x_i x_{i+1} x_i^{-1},\; x_{i+1} \mapsto x_i$,
> - $\rho_A(\rho_i) : x_i \mapsto y x_{i+1} y^{-1},\; x_{i+1} \mapsto y^{-1} x_i y$,
>
> fixing all other generators, and identifying $\mathrm{im}(\rho_A) \le WB_{n+1} \hookrightarrow \mathrm{Aut}(F_{n+1})$ with welded braids in $WB_{n+1}$.
>
> **Question 3.** Are there some non-equivalent virtual links $L_v$ and $L_v'$ that are the closures of the virtual braids $L_v = \widehat{\beta_v}$ and $L_v' = \widehat{\beta_v'}$ for some $\beta_v \in VB_n$, $\beta_v' \in VB_m$ such that the welded links $\widehat{\rho_A(\beta_v)}$ and $\widehat{\rho_A(\beta_v')}$ are equivalent as welded links?

## Main Result (Affirmative)

**Yes.** There exist explicit 4-strand virtual braids $\beta_v, \beta_v' \in VB_4$ (each of word length 17, 8 classical crossings, writhe 0, and 1-component virtual knot closures):

$$V_1 = \sigma_2^{-1} \sigma_1^{-1} \rho_2 \sigma_1 \sigma_2 \rho_1, \qquad V_2 = \rho_3 V_1 \rho_3, \qquad \gamma = \rho_3 \rho_2 \rho_1,$$

$$\beta_v = V_1 V_2 \gamma, \qquad \beta_v' = V_2 V_1 \gamma,$$

satisfying unconditionally:

1. **Identical Artin–Bardakov automorphism in $\mathrm{Aut}(F_5)$:**
   $$\rho_A(\beta_v) = \rho_A(\beta_v') \in \mathrm{Aut}(F_5).$$
2. **Direct presentation-level equality in the welded braid group $WB_5$:**
   Under the explicit homomorphism $\rho_{WB} : VB_4 \to WB_5$ lifting $\rho_A = \iota \circ \rho_{WB}$ through the Artin–welded representation $\iota : WB_5 \to \mathrm{Aut}(F_5)$, we prove directly from the defining relations of $WB_5$ (without citing any external faithfulness theorem) that
   $$\rho_{WB}(\beta_v) = \rho_{WB}(\beta_v') \in WB_5.$$
   Hence the welded closures $\widehat{\rho_A(\beta_v)}$ and $\widehat{\rho_A(\beta_v')}$ are equivalent as welded links.
3. **Non-equivalent virtual link closures:**
   The normalized Kauffman bracket (Jones polynomial) distinguishes their virtual knot closures:
   $$V(\widehat{\beta_v}) = 1, \qquad V(\widehat{\beta_v'}) = -A^{-6} - A^{-4} + A^{-2} + 3 + A^2 - A^4 - A^6.$$
   Evaluating modulo $13$ at $A = 2$ gives $V(\widehat{\beta_v}) \equiv 1 \pmod{13} \neq 7 \equiv V(\widehat{\beta_v'}) \pmod{13}$, proving $\widehat{\beta_v}$ and $\widehat{\beta_v'}$ are not equivalent as virtual links.

## Formal Verification

All proofs are formalized from first principles in a single standalone pure Lean 4 (`v4.36.0`) file [`BardakovQ3.lean`](BardakovQ3.lean) (`Init`-only, zero external imports, zero custom axioms, 5,332 lines, 273 declarations):

- **Main theorem:**
  ```lean
  theorem BardakovQ3.bardakov_question_3 :
      evalVB beta_v = evalVB beta_v' ∧
      WB5Eq (toWB5 beta_v) (toWB5 beta_v') ∧
      ¬ VDiagramEquiv diag_beta_v diag_beta_v'
  ```
- **Axioms (`#print axioms BardakovQ3.bardakov_question_3`):**
  ```text
  'BardakovQ3.bardakov_question_3' depends on axioms: [propext, Classical.choice, Quot.sound]
  ```

### Reproduce Locally

```bash
# 1. Verify the Lean 4 proof (requires Lean 4 v4.36.0 via elan)
lean BardakovQ3.lean

# 2. Run independent Python stdlib verification (no external packages required)
python3 verify_all.py
```

## Repository Contents

- [`BardakovQ3.lean`](BardakovQ3.lean) — Complete standalone pure Lean 4 (`Init`-only) formalization.
- [`verify_all.py`](verify_all.py) — Portable Python standard-library verifier checking $VB_4$/$WB_5$ relations, $\rho_A = \iota \circ \rho_{WB}$, pure-welded commutation, and exact Laurent Jones polynomials.
- [`REPORT.md`](REPORT.md) — Detailed technical report.
- [`lean-toolchain`](lean-toolchain) — Pinned Lean 4 toolchain (`leanprover/lean4:v4.36.0`).
- [`LICENSE`](LICENSE) — MIT License.
