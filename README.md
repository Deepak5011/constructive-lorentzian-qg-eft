# Constructive Lorentzian Quantum Gravity as a Flowed Effective Field Theory

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24885686.svg)](https://doi.org/10.5281/zenodo.24885686)

**Author:** Deepak Kumar (`Deepak5011`) | ORCID: [0009-0003-0272-1151](https://orcid.org/0009-0003-0272-1151)  
**Affiliation:** Independent Researcher, Ranchi, India  
**Subject Classification:** `hep-th` (Primary), `math-ph`, `gr-qc`  
**Status:** Submitted to *Classical and Quantum Gravity* (IOP Publishing), December 2026

## Overview
This repository contains the standalone LaTeX manuscript and numerical verification suite for **Constructive Lorentzian Quantum Gravity as a Flowed Effective Field Theory: Unimodular Polynomialization, Picard–Lefschetz Localization, and Continuum Obstructions**.

The work constructs a mathematically rigorous, unitary Lorentzian Quantum Gravity Effective Field Theory (EFT) valid up to a fixed ultraviolet gradient-flow scale $t \ge M_5^{-2}$ ($M_5 = 8.9718 \times 10^{17}\text{ GeV}$), while proving sharp functional-analytic obstructions to taking the $t \to 0^+$ continuum limit within standard 4D local quantum field theory.

## Repository Contents
- `constructive_lorentzian_qg_eft.tex` — Complete, self-contained LaTeX manuscript.
- `constructive_lorentzian_qg_eft.pdf` — Compiled manuscript PDF.
- `verify_lorentzian_qg_eft.py` — Standalone Python verification suite (`numpy`, `scipy`) validating all derivations, bounds, and scaling laws.
- `CITATION.bib` — BibTeX citation metadata for Zenodo / journal reference.

## Quick Verification
```bash
pip install numpy scipy
python verify_lorentzian_qg_eft.py
```

All 6 verification modules pass with zero errors:
1. **Section 1 (5D Warped EFT Parameter Spine):** CODATA/PDG lock ($M_{\text{Pl}} = 2.43532 \times 10^{18}\text{ GeV}$, $\tilde{c} = k/M_{\text{Pl}} = 0.05$, $T_{\text{IR}} = 1.50\text{ TeV}$) uniquely determines $k = 1.2177 \times 10^{17}\text{ GeV}$, $k\pi r_c = 32.0277$, $M_5 = 8.9718 \times 10^{17}\text{ GeV}$, and $t_{\min} = M_5^{-2} \approx 1.2423 \times 10^{-36}\text{ GeV}^{-2}$.
2. **Section 2 (No-Go Theorem — Unitarity vs. Jaffe Regulators):** Unbounded spectral support ($Z_{\text{IR}} = 1$, $\alpha = 0.2036 < 1/2$) gives $k^2 G_{\text{KL}}(100) \ge 0.909091$ vs. $k^2 C_{\text{Jaffe}}(100) \le 0.077780$, Farkas dual certificate $b^T y = -0.831311 < 0$ (strong duality gap $= 0.0$), and non-vanishing branch-cut jump $2\sin(\pi\alpha) = 1.1938 \ne 0$.
3. **Section 3 (Theorem 1 — Flowed Nuclear Measure):** Herglotz–Nevanlinna ghost-freedom ($\operatorname{Im}G(z)/\operatorname{Im}(z) > 0$) in the 5D warped bulk and background-field Wilson gradient flow pointwise covariance (trace per unit 4-volume) bound $C_t(0) = \operatorname{Tr}_\Lambda(C_t)/\operatorname{Vol}(\Lambda) \le (32\pi^2 t)^{-1} < \infty$ on $\mathcal{S}'(\mathbb{R}^4)$.
4. **Section 4 (Theorem 2 — UECSK Polynomialization):** First-order degree-4 UECSK action, exact trace-free vacuum decoupling, $w_S = +1$ Cartan spin-torsion bounce, and fixed-$t$ Nelson $L^p$ moment integrability (noting why indefinite quartic interactions preclude Euclidean $\exp(-V_t) \in L^1$ convergence).
5. **Section 5 (Theorem 3 — Minisuperspace Thimble Localization):** Gudermannian lapse contour ($|\theta(x)| < \pi/2$), exact coupling-independent Hirzebruch/Gauss–Bonnet instanton ratio $S_0/\Delta S_\chi = 48\pi^2/32\pi^2 = 3/2$ ($S_0 = 872.64$, $\Delta S_\chi = 581.76$ at the illustrative benchmark $\alpha_{\text{eff}} = 0.542883$), and toy replica-wormhole Page curve consistency check ($S_{\text{rad}}(0) = S_{\text{rad}}(1) = 0$).
6. **Section 6 (Continuum Limit Obstructions as $t \to 0^+$):** Unitary $1/k^2$ $\operatorname{Var}_{4D}(t)$ log-log slope $= -2.000000$; consistent two-derivative off-shell $1/k^4$ softening yielding finite $\mathcal{O}(1)$ variance $(M_*^2/32\pi^2)^2$ at the cost of a Stelle/Fakeon negative-residue pole ($-1.0$); and holographic CFT walls (RS1 UV-brane decoupling $G_N \to 0$, de Sitter $\Lambda > 0$ AdS/CFT unitarity breaking, and open non-SUSY large-gap 4D CFT construction).

## Data and Code Availability
This repository is permanently archived on Zenodo: [https://doi.org/10.5281/zenodo.24885686](https://doi.org/10.5281/zenodo.24885686).

## Citation
```bibtex
@misc{Kumar2026ConstructiveLorentzianQG,
  author       = {Kumar, Deepak},
  title        = {{Constructive Lorentzian Quantum Gravity as a Flowed Effective Field Theory: Unimodular Polynomialization, Picard--Lefschetz Localization, and Continuum Obstructions}},
  month        = dec,
  year         = 2026,
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24885686},
  url          = {[https://doi.org/10.5281/zenodo.24885686](https://doi.org/10.5281/zenodo.24885686)},
  note         = {Submitted to Classical and Quantum Gravity; standalone manuscript and Python verification suite}
}
```
