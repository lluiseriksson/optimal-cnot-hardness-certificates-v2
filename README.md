# Optimal CNOT Synthesis Hardness on Involutive Linear Oracles in Lean 4 (v2)

**Major Revision (`v2`) of [`ARR-2026-01XK18W7DJ8AJAWH`](https://airr.science/papers/ARR-2026-01XK18W7DJ8AJAWH/)**  
**Author:** Lluis Eriksson (Independent Researcher, Östersund, Sweden — `editor@airr.science`)  
**Licenses:** Manuscript `CC-BY-4.0` · Metadata/Data `CC0-1.0` · Lean 4 & Python Code `MIT`

## What This Artifact Mechanizes (Zero Mathlib, Zero `sorry`, Zero `native_decide`)

`lean/CnotHardnessV2.lean` (5,095 lines, standalone Lean 4.36.0 with `-DwarningAsError=true`, **20 audited primary theorems** in `lean/AuditAxioms.lean`: 6 `{propext, Quot.sound}`, 14 `{propext, Classical.choice, Quot.sound}`) provides an **end-to-end formalization** of Pavlogiannis's NP-completeness reduction for optimal CNOT synthesis on involutive linear oracles $B_G \in \mathrm{GL}(n+1+m, 2)$ together with Boyar–Matthews–Peralta's exact XOR gate-elimination lower bound:

1. **Real Finite Simple Graphs & Lemma 2 Reduction (`H ↦ G(H) = H₁ ⊔ H₂ ⊔ K_{2n}`):** Formal `SimpleGraph n`, `IsVertexCover`, `IsMinVertexCover`, universal bound $\tau(H) \le n - 1$, clique-cover dominance proving $\tau(G(H)) = 2\tau(H) + 2n$ (even) for all $n \ge 1$, and explicit alternating Hamiltonian path `hamPathLemma2` with $t = 2|C_H|$.
2. **Real $\mathbb{F}_2^d$ Circuits, $B_G^2 = I$, Zero-Cost Free-SWAP Elimination, and Clean-Ancilla Translation:** Formal `CNOTGate d`, `ExtGate d`, `XORCircuit d`, universal involution $B_G^2 = I_{n+1+m}$, exact 0-cost SWAP elimination via wire-relabeling permutations (`free_swap_zero_cost_elimination`), and constructive free-SWAP + clean-ancilla translation into irreversible XOR circuits (`free_swap_clean_ancilla_to_xor_circuit`, proving $D_{\mathrm{XOR}} \le D_{\mathrm{CNOT}}^{\mathrm{SWAP,anc}}$).
3. **Exact Gate Deletion, Multi-Gate Descending Deletion, and $B_G \to F_G$ Lift:** Proves `deleteGate_sound`, `deleteManyGates`, `substCircuit_sound`, and the universal lift `bg_to_fg_xor_lower_bound` ($D_{\mathrm{XOR}}(B_G) \ge m + D_{\mathrm{XOR}}(F_G)$).
4. **Complete Boyar–Matthews–Peralta / Lemma 3 Gate Elimination ($D_{\mathrm{XOR}}(F_G) = m + \tau(G)$):** Full Case-(a) vertex deletion and Case-(b) vertex merge inductive proof extracting a certified vertex cover $S$ with $|E(G)| + |S| \le |C|$ (`lemma3_boyar_matthews_peralta_lower_bound`), paired with the matching constructive upper bound (`lemma3_fg_xor_upper_bound`).
5. **Executable Lemma 4 Hamiltonian-Path CNOT Synthesis & End-to-End Theorem 5 Equivalence:** Executable `synthBG` proved wire-by-wire equal to $B_G$ on all $2^{n+1+m}$ inputs with exact gate count $2m + k + 1$ (`lemma4_ham_path_cnot_synth`), universal free-SWAP/ancilla lower bound $2m + \tau(G)$ (`lemma4_free_swap_ancilla_lower_bound`), and complete parity-rounding equivalence (`theorem5_end_to_end_cnot_hardness`).

## Quick Reproduction

```bash
lean -DwarningAsError=true -o lean/CnotHardnessV2.olean lean/CnotHardnessV2.lean
LEAN_PATH=lean lean lean/AuditAxioms.lean
python scripts/verify_cnot_v2.py
python tests/test_redteam.py
```
