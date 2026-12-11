# Disproof of Question 5.16 in Pertusi & Stellari (`arXiv:2201.03899v2`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR #4722](https://img.shields.io/badge/unsolved--science-PR%20%234722-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4722)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24990814.svg)](https://doi.org/10.5281/zenodo.24990814)
[![Verify Lean 4](https://github.com/sntntHb/serre-invariant-orbits-counterexample-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/serre-invariant-orbits-counterexample-lean4/actions/workflows/verify.yml)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) formalization disproving **Question 5.16** (`\label{quest:uniqueSi}`, Section 5.2, lines 1757–1759 of `source/main.tex`) from Laura Pertusi and Paolo Stellari, *Categorical Torelli theorems: results and open problems* (`arXiv:2201.03899v2`; *Rend. Circ. Mat. Palermo (2)*, 2023).

> **Question 5.16.** Assume that $\mathcal{D}$ is an admissible subcategory of $D^b(X)$ which carries Serre-invariant stability conditions. If $\mathcal{N}(\mathcal{D})$ has rank $2$, is there a unique orbit of Serre-invariant stability conditions with respect to the $\widetilde{\mathrm{GL}}^+_2(\mathbb{R})$ action?

**Answer: No.** Over any algebraically closed field $\Bbbk$ of arbitrary characteristic, take the smooth projective quadric surface $X = \mathbb{P}^1 \times \mathbb{P}^1$ and the admissible subcategory

$$
\mathcal{D} := \langle \mathcal{O}_X(-1, 0), \mathcal{O}_X(0, -1) \rangle = \langle \mathcal{O}_X, \mathcal{O}_X(1, 1) \rangle^\perp \hookrightarrow D^b(\mathbb{P}^1 \times \mathbb{P}^1).
$$

Then $\mathcal{D} \simeq D^b(\mathrm{pt}) \oplus D^b(\mathrm{pt})$, $\mathcal{N}(\mathcal{D}) \cong \mathbb{Z}^2$ has rank $2$, the Serre functor is $\mathsf{S}_{\mathcal{D}} \cong \mathrm{id}_{\mathcal{D}}$ (so every numerical Bridgeland stability condition on $\mathcal{D}$ is Serre-invariant), and the orbit space is

$$
\mathrm{Stab}_{\mathcal{N}(\mathcal{D})}(\mathcal{D}) / \widetilde{\mathrm{GL}}^+_2(\mathbb{R}) \cong \mathbb{Z} \sqcup (\mathbb{Z} \times \mathbb{R}_{>0}),
$$

containing both countably infinitely many open orbits and continuum-many collinear wall orbits. This shows that an indecomposability hypothesis on $\mathcal{D}$ is strictly necessary for any positive uniqueness theorem of the form envisioned in Question 5.16.

## Repository Contents

- [`SerreInvariantOrbitsCounterexample.lean`](SerreInvariantOrbitsCounterexample.lean) — Standalone pure Lean `4.36.0` formalization (1,225 lines, 16 exported theorems, standard axioms `[propext, Classical.choice, Quot.sound]` only).
- [`REPORT.md`](REPORT.md) — Complete mathematical proof, prior-art audit, and remark on indecomposability.
- [`verify_all.py`](verify_all.py) — Portable stdlib-only verification script (hygiene, Lean 4 compilation and `#print axioms` audit, and independent algebraic/geometric checks).

## Quick Verification

```bash
python verify_all.py
```

Expected result: exit code `0`, zero warnings, all 16 exported theorems verified with standard axioms only.
