# Affirmative Resolution of Question 3 from V. Bardakov (`arXiv:1409.2823`, Section 8.3)

## 1. Problem Statement

**Source**: R. Fenn, D. P. Ilyutko, L. H. Kauffman, and V. O. Manturov, *Unsolved problems in virtual knot theory and combinatorial knot theory*, `arXiv:1409.2823`, Section 8.3 ("Questions from V. Bardakov"), **Question 3**:

> Let $\rho_A : VB_n \to \mathrm{Aut}(F_{n+1})$ be Bardakov's extension of the Artin representation to the virtual braid group $VB_n$, acting on $F_{n+1} = \langle x_1, \dots, x_n, y \rangle$ by:
> - $\rho_A(\sigma_i) : x_i \mapsto x_i x_{i+1} x_i^{-1},\; x_{i+1} \mapsto x_i$,
> - $\rho_A(\rho_i) : x_i \mapsto y x_{i+1} y^{-1},\; x_{i+1} \mapsto y^{-1} x_i y$,
>
> fixing all other generators, and identifying $\mathrm{im}(\rho_A) \le WB_{n+1} \hookrightarrow \mathrm{Aut}(F_{n+1})$ with welded braids in $WB_{n+1}$.
>
> **Question 3.** Are there some non-equivalent virtual links $L_v$ and $L_v'$ that are the closures of the virtual braids $L_v = \widehat{\beta_v}$ and $L_v' = \widehat{\beta_v'}$ for some $\beta_v \in VB_n$, $\beta_v' \in VB_m$ such that the welded links $\widehat{\rho_A(\beta_v)}$ and $\widehat{\rho_A(\beta_v')}$ are equivalent as welded links?

## 2. Resolution Summary

**Answer**: **Yes.**

There exist explicit 4-strand virtual braids $\beta_v, \beta_v' \in VB_4$ (each of word length 17, with 8 classical crossings, writhe 0, and 1-component virtual knot closures) such that:

1. **Identical Artin–Bardakov image in $\mathrm{Aut}(F_5)$**:
   $$\rho_A(\beta_v) = \rho_A(\beta_v') \in \mathrm{Aut}(F_5).$$
2. **Direct equivalence in the presented welded braid group $WB_5$**:
   $$\rho_{WB}(\beta_v) = \rho_{WB}(\beta_v') \in WB_5,$$
   where $\rho_{WB} : VB_4 \to WB_5$ is the explicit homomorphism lifting $\rho_A = \iota \circ \rho_{WB}$ through the Artin–welded representation $\iota : WB_5 \to \mathrm{Aut}(F_5)$. In particular, the welded closures $\widehat{\rho_A(\beta_v)}$ and $\widehat{\rho_A(\beta_v')}$ are equivalent as welded links (in fact, they are closures of the exact same element of $WB_5$).
3. **Non-equivalent virtual link closures**:
   The virtual knot closures $L_v = \widehat{\beta_v}$ and $L_v' = \widehat{\beta_v'}$ are **not** equivalent as virtual links, distinguished unconditionally by the normalized Kauffman bracket (Jones polynomial):
   $$V(\widehat{\beta_v}) = 1, \qquad V(\widehat{\beta_v'}) = -A^{-6} - A^{-4} + A^{-2} + 3 + A^2 - A^4 - A^6.$$
   Evaluating modulo $13$ at $A = 2$ (where $A^{-1} \equiv 7$, $d = -A^2 - A^{-2} \equiv 12 \equiv -1$, $-A^3 \equiv 5 \pmod{13}$) gives:
   $$V(\widehat{\beta_v}) \equiv 1 \pmod{13} \;\neq\; 7 \equiv V(\widehat{\beta_v'}) \pmod{13}.$$

## 3. Explicit Witness Braids

In $VB_4 = \langle \sigma_1, \sigma_2, \sigma_3, \rho_1, \rho_2, \rho_3 \rangle$, define:
$$V_1 = \sigma_2^{-1} \sigma_1^{-1} \rho_2 \sigma_1 \sigma_2 \rho_1, \qquad V_2 = \rho_3 V_1 \rho_3, \qquad \gamma = \rho_3 \rho_2 \rho_1,$$
and set:
$$\beta_v = V_1 V_2 \gamma, \qquad \beta_v' = V_2 V_1 \gamma.$$

### Algebraic mechanism in $WB_5$

Under the lift $\rho_{WB} : VB_4 \to WB_5$ sending $\sigma_i \mapsto \sigma_i$ and $\rho_i \mapsto \rho_i c_{i,5}^{-1} c_{i+1,5}$ (where $c_{4,5} = \sigma_4 \rho_4$ and $c_{i,5}$ is obtained by $S_5$-conjugation with $\rho_j$), the image of $V_1$ reduces directly via the defining relations of $WB_5$ to a pure welded word
$$W_3 = c_{3,2}^{-1} c_{3,1}^{-1} c_{3,5} c_{3,2} c_{3,5}^{-2} c_{3,1} c_{3,5}$$
whose action on $F_5$ fixes $x_1, x_2, x_4, y$ and conjugates only $x_3$. Similarly, $\rho_{WB}(V_2)$ reduces in $WB_5$ to $c_{4,5}^{-1} W_4 c_{4,5}$, a product of generators in $\{c_{4,1}^{\pm 1}, c_{4,2}^{\pm 1}, c_{4,5}^{\pm 1}\}$ fixing $x_1, x_2, x_3, y$ and conjugating only $x_4$. Every generator of $W_3$ commutes with every generator of $c_{4,5}^{-1} W_4 c_{4,5}$ directly from the defining relations of $WB_5$ (the welded over-crossing relations $\rho_i \sigma_{i+1} \sigma_i = \sigma_{i+1} \sigma_i \rho_{i+1}$ together with braid and virtual relations). Hence $\rho_{WB}(V_1)\rho_{WB}(V_2) = \rho_{WB}(V_2)\rho_{WB}(V_1)$ in $WB_5$, so $\rho_{WB}(\beta_v) = \rho_{WB}(\beta_v')$ in $WB_5$ without needing any external faithfulness theorem.

## 4. Formal Verification in Pure Lean 4

The entire proof is formalized from first principles in a single standalone pure Lean 4 (`v4.36.0`) file `BardakovQ3.lean` (`Init`-only, zero external imports, zero custom axioms, zero warnings):

- **File**: `BardakovQ3.lean` (5,332 lines)
- **Sections**:
  1. Free group $F_5$ (reduced words, cancellation, inversion) and $\mathrm{Aut}(F_5)$ (composition, associativity, identity).
  2. Virtual braid group $VB_4$ (`VB4Eq`), Bardakov's representation $\rho_A : VB_4 \to \mathrm{Aut}(F_5)$ (`rhoVB_respects_VB4Eq`), welded braid group $WB_5$ (`WB5Eq`), Artin–welded representation $\iota : WB_5 \to \mathrm{Aut}(F_5)$ (`iotaWB_respects_WB5Eq`), the lift `toWB5` (`evalWB_toWB5`), the proof `rho_beta_v_eq_rho_beta_v'`, and the direct presentation-level proof `toWB5_beta_v_eq_toWB5_beta_v' : WB5Eq (toWB5 beta_v) (toWB5 beta_v')`.
  3. Virtual link diagrams (`VDiagram`), equivalence relation `VDiagramEquiv` (generated by crossing permutation, port relabeling, left/right Reidemeister I, Reidemeister II, and Reidemeister III moves), and the normalized Kauffman bracket mod 13 at $A = 2$ (`kauffman13`), with full invariance proof `kauffman13_invariant` (including R3 via Kauffman's 1987 reduction to R2 and local isomorphism).
  4. Explicit virtual braid closure diagrams `diag_beta_v` and `diag_beta_v'`, exact kernel evaluations `kauffman13_beta_v : kauffman13 diag_beta_v = 1` and `kauffman13_beta_v' : kauffman13 diag_beta_v' = 7`, non-equivalence `virtual_links_not_equivalent`, and the main theorem:
     ```lean
     theorem bardakov_question_3 :
         evalVB beta_v = evalVB beta_v' ∧
         WB5Eq (toWB5 beta_v) (toWB5 beta_v') ∧
         ¬ VDiagramEquiv diag_beta_v diag_beta_v'
     ```
- **Compilation command**: `elan run leanprover/lean4:v4.36.0 lean BardakovQ3.lean`
- **Result**: Exit code `0`, zero warnings, compile time `163.4s`.
- **Axioms** (`#print axioms BardakovQ3.bardakov_question_3`):
  ```text
  'BardakovQ3.bardakov_question_3' depends on axioms: [propext, Classical.choice, Quot.sound]
  ```

## 5. Independent Python Verification

The portable stdlib-only script `verify_all.py` independently verifies:
- All defining relations of $VB_4$ under $\rho_A$, failure of the forbidden welded relation under $\rho_A$, all defining relations of $WB_5$ under $\iota$, and $\rho_A = \iota \circ \rho_{WB}$ on every generator.
- Exact equality $\rho_A(\beta_v) = \rho_A(\beta_v')$ in $\mathrm{Aut}(F_5)$ and the pure-welded commutation factorization in $WB_5$.
- Exact Laurent polynomial normalized Kauffman bracket $V(\widehat{\beta_v}) = 1$ vs $V(\widehat{\beta_v'}) = -A^{-6} - A^{-4} + A^{-2} + 3 + A^2 - A^4 - A^6$ and mod-13 evaluation ($1 \neq 7$), plus sanity checks on the trefoil and virtual trefoil.
- **Result**: `python verify_all.py` exits with code `0`.
