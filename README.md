# Constructive Lorentzian Quantum Gravity as a Flowed Effective Field Theory
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24885686.svg)](https://doi.org/10.5281/zenodo.24885686)

**Author:** Deepak Kumar (`Deepak5011`)  
**Subject Classification:** `hep-th` (Primary), `math-ph`, `gr-qc`

## Overview
This repository contains the standalone LaTeX manuscript and numerical verification suite for **Constructive Lorentzian Quantum Gravity as a Flowed Effective Field Theory: Unimodular Polynomialization, Picard–Lefschetz Localization, and Continuum Obstructions**.

The work constructs a mathematically rigorous, unitary Lorentzian Quantum Gravity Effective Field Theory (EFT) valid up to a fixed ultraviolet gradient-flow scale $t \ge M_5^{-2}$ ($M_5 = 8.9718 \times 10^{17}\text{ GeV}$), while proving sharp functional-analytic obstructions to taking the $t \to 0^+$ continuum limit within 4D local quantum field theory.

## Repository Contents
- `constructive_lorentzian_qg_eft.tex` — Complete, self-contained LaTeX manuscript.
- `verify_lorentzian_qg_eft.py` — Standalone Python verification suite (`numpy`, `scipy`) validating all derivations, bounds, and scaling laws.
- `CITATION.bib` — BibTeX citation metadata for Zenodo / journal reference.

## Quick Verification
```bash
pip install numpy scipy
python verify_lorentzian_qg_eft.py
```

All 6 verification modules pass with zero errors:
1. **Section 1:** First-principles 5D warped EFT parameter spine ($M_{\text{Pl}} = 2.43532 \times 10^{18}\text{ GeV} \implies k = 1.2177 \times 10^{17}\text{ GeV}$, $k\pi r_c = 32.0277$, $M_5 = 8.9718 \times 10^{17}\text{ GeV}$).
2. **Section 2:** Källén–Lehmann vs. Jaffe No-Go Theorem (unbounded spectral support $Z_{\text{IR}} > 0$, Farkas dual certificate $b^T y = -0.909046 < 0$, strong duality gap $= 0.0$, branch-cut jump $= 1.1938 \ne 0$).
3. **Section 3 (Theorem 1):** Herglotz–Nevanlinna ghost-freedom and background-field Wilson gradient flow trace-class bound $\operatorname{Tr}(C_t) \le (32\pi^2 t)^{-1}$.
4. **Section 4 (Theorem 2):** First-order UECSK degree-4 polynomialization, exact trace-free vacuum decoupling, $w_S = +1$ Cartan bounce, and fixed-$t$ Nelson $L^p$ moment integrability.
5. **Section 5 (Theorem 3):** Minisuperspace Gudermannian Picard–Lefschetz contour, exact $48\pi^2/32\pi^2 = 3/2$ Hirzebruch/Gauss–Bonnet instanton ratio ($S_0 = 872.64$, $\Delta S_\chi = 581.76$ at $\alpha_{\text{eff}} = 0.542883$), and unitary replica Page curve.
6. **Section 6:** Continuum limit ($t \to 0^+$) obstructions — unitary $1/k^2$ $\operatorname{Var}_{4D}(t)$ log-log slope $= -2.000000$, off-shell $1/k^4$ Fakeon pole residue $= -1.0$, and RS1 UV brane decoupling ($G_N \to 0$).
