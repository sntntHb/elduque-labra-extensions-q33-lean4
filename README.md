# Extensions and Splittings in the Elduque–Labra Sequence (Question 33, `arXiv:2610.22248`, Lean 4)

[![Lean 4](https://img.shields.io/badge/Lean-v4.36.0-blue.svg)](https://lean-lang.org/) [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25542641.svg)](https://doi.org/10.5281/zenodo.25542641)
[![Dependencies](https://img.shields.io/badge/Dependencies-Init--only-brightgreen.svg)](Question33.lean)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science PR #4989](https://img.shields.io/badge/unsolved--science-PR%20%234989-purple.svg)](https://github.com/Okidoki9903/unsolved-science/pull/4989)

This repository contains a mathematical resolution and standalone pure Lean 4 (`v4.36.0`, `Init`-only) formalization of **Question 33** (`\label{q:split}`) from I. Kaygorodov, C. Martín González, and A. Viruel, *Evolution algebras: a survey of results and a list of open problems* (`arXiv:2610.22248`, October 2026; catalog ID `FORM-20857`):

> **Question 33 (Extensions in the Elduque–Labra sequence):**
> Characterise the perfect evolution algebras for which
> $`1 \to \mathbf{D}(\mathbb{k}) \to \operatorname{Aut}(A) \to \rho(\operatorname{Aut}(A)) \to 1`$
> splits. Which extensions of a permutation group by a group of the form
> $`\prod \mu_{2^{h_j}-1}(\mathbb{k})`$ occur?

## Summary of Main Results

### Part 1 — Exact Characterisation of Splitting

Let $A$ be a finite-dimensional perfect evolution algebra over an arbitrary field $\mathbb{k}$ with natural basis $`\{e_i : i \in V\}`$ and structure matrix $`\Omega = (\omega_{ij})`$. By uniqueness of natural basis lines (`perfect_aut_monomial`), every algebra automorphism of $A$ is monomial: $`\varphi(e_i) = \lambda_i e_{\sigma(i)}`$.

1. **Exact `1`-Cocycle Criterion (`splitting_iff_cocycle`)**:
   The Elduque–Labra sequence splits over a permutation action $`H \to \operatorname{Perm}(V)`$ if and only if there exists a `1`-cocycle $`\lambda : H \to (\mathbb{k}^\times)^V`$ (satisfying $`\lambda(\tau\sigma, i) = \lambda(\tau, \sigma(i))\,\lambda(\sigma, i)`$) compatible with the structure matrix:
   $$\lambda(\sigma, i)^2 \, \omega_{\sigma(i),\sigma(j)} = \lambda(\sigma, j) \, \omega_{ij} \qquad (\forall \sigma \in H,\; i, j \in V).$$
2. **Free-Action Rescaling Criterion (`splitting_iff_invariant_rescaling_of_free`)**:
   When $H$ acts freely on $V$, splitting holds if and only if some diagonal rescaling $`f_i = c_i e_i`$ ($`c_i \in \mathbb{k}^\times`$) makes the structure matrix strictly $H$-invariant.
3. **Cohomological Criterion on the Universal Family (`univEvoAlg_splits_iff_coboundary`)**:
   For the universal indecomposable family $`A(H, h, \alpha, c)`$, splitting holds if and only if the `2`-cocycle $c$ is a `2`-coboundary in $`Z^2(H, \mu_{2^h - 1}(\mathbb{k}))`$.

### Part 2 — Complete Classification of Occurring Extensions

1. **Frobenius-Action Necessity (`frobenius_action_necessity`)**:
   For any perfect evolution algebra whose digraph is weakly connected with a balance-$h$ grading, conjugation by every automorphism $\varphi \in \operatorname{Aut}(A)$ acts on $`\mathbf{D}(\mathbb{k}) \cong \mu_{2^h - 1}(\mathbb{k})`$ by a power of $2$:
   $$\varphi \circ d_\zeta \circ \varphi^{-1} = d_{\zeta^{2^k}}$$
   for a constant shift $`k \in \mathbb{Z}/h\mathbb{Z}`$. Thus the conjugation action of $H$ on $`\mu_{2^h - 1}(\mathbb{k})`$ must factor through the Frobenius subgroup $`\langle 2 \rangle \le (\mathbb{Z}/(2^h-1)\mathbb{Z})^\times`$.
2. **Concrete Impossibility Corollary (`dihedral_D7_impossible`)**:
   Over any field containing a primitive $7$-th root of unity $\zeta$, we have $`\zeta^{2^k + 1} \neq 1`$ for all $`k \in \{0, 1, 2\}`$ (since $`2^k \bmod 7 \in \{1, 2, 4\} \not\ni -1`$). Hence the dihedral extension $`1 \to \mu_7(\mathbb{k}) \to D_7 \to \mathbb{Z}_2 \to 1`$ (inversion action) **never occurs** for any balance-$3$ indecomposable perfect evolution algebra (or any perfect evolution algebra with $`\mathbf{D}(\mathbb{k}) \cong \mu_7(\mathbb{k})`$).
3. **Wreath-Product Necessity (`direct_sum_wreath_lift`)**:
   For an $m$-fold direct sum $`B^{\oplus m}`$ of isomorphic indecomposable perfect summands, every permutation in $`S_m`$ lifts to an automorphism permuting the summands, forcing the full wreath product $`\operatorname{Aut}(B) \wr S_m`$. Thus general perfect algebras realize direct products of wreath products of indecomposable Frobenius-action extensions.
4. **Universal Realization Theorem (`univEvoAlg_isPerfect`, `univEvoAlg_diag_iso`, `univEvoAlg_graph_rigid`, `univEvoAlg_ext_iso`)**:
   Conversely, for **every** field $\mathbb{k}$ (arbitrary characteristic), **every** $`h \ge 1`$, **every** finite group $H$ with an ordered non-identity generating list $`S = [s_0, \dots, s_{d-1}]`$, **every** homomorphism $`\alpha : H \to \mathbb{Z}/h\mathbb{Z}`$, and **every** normalized `2`-cocycle $`c \in Z^2(H, \mu_{2^h - 1}(\mathbb{k}))`$ for the Frobenius action $`g \cdot \zeta = \zeta^{2^{\alpha(g)}}`$, the explicit evolution $\mathbb{k}$-algebra $`A(H, h, \alpha, c)`$ of dimension $`(d + 2)\,|H|\,h`$ is:
   - **perfect** over every field $\mathbb{k}$ (via an explicit 4-term block-triangular two-sided inverse `univInv`),
   - **indecomposable** with weakly connected balance-$h$ digraph and $`\mathbf{D}(A) \cong \mu_{2^h - 1}(\mathbb{k})`$,
   - **digraph-rigid** with $`\operatorname{Aut}(\Gamma) \cong H`$, and
   - realizes the exact group extension $`1 \to \mu_{2^h - 1}(\mathbb{k}) \to E_c \to H \to 1`$.

## Files

- `Question33.lean`: Standalone pure Lean 4 (`v4.36.0`, `Init`-only, 3,683 lines) formalization of all definitions and 12 main theorems above.
- `lean-toolchain`: Pinned Lean 4 toolchain (`leanprover/lean4:v4.36.0`).
- `verify_all.py`: Portable Python 3 stdlib-only independent verification script.
- `REPORT.md`: Technical verification report (axioms, compile timing, theorem index).
- `LICENSE`: MIT License.

## Reproduction

```bash
lean Question33.lean
python3 verify_all.py
```

## Citation

- **Version DOI (`v1.0.0`):** [10.5281/zenodo.25542641](https://doi.org/10.5281/zenodo.25542641)
- **Concept DOI (all versions):** [10.5281/zenodo.25542640](https://doi.org/10.5281/zenodo.25542640)
- **Zenodo Record:** https://zenodo.org/record/25542641
