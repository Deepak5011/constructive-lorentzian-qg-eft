# A Gradient-Flowed Effective Field Theory Approach to Lorentzian Quantum Gravity

[![Preprint DOI](https://img.shields.io/badge/Zenodo%20Preprint-10.5281%2Fzenodo.25012092-blue)](https://doi.org/10.5281/zenodo.25012092)
[![Software DOI](https://img.shields.io/badge/Zenodo%20Software-10.5281%2Fzenodo.24885686-green)](https://doi.org/10.5281/zenodo.24885686)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--0272--1151-A6CE39)](https://orcid.org/0009-0003-0272-1151)

**Author:** Deepak Kumar (Independent Researcher, Ranchi, Jharkhand, India)  
**Full Title:** *A Gradient-Flowed Effective Field Theory Approach to Lorentzian Quantum Gravity: Spectral Obstructions, Unimodular Polynomialization, and Minisuperspace Localization*

---

## Overview

This repository contains the revised manuscript (`v2`) and standalone numerical verification suite analyzing a unitary Lorentzian Effective Field Theory (EFT) of four-dimensional quantum gravity regularized at a finite Wilson gradient-flow scale $t \ge M_5^{-2}$ ($M_5 = 8.9718 \times 10^{17}\,\mathrm{GeV}$), alongside sharp functional-analytic, spectral, and holographic obstructions to taking the $t \to 0^+$ continuum limit within local 4D quantum field theory.

### Key Results Verified
1. **Spectral Positivity vs. Jaffe Regulators (Section 2):** Proves that Källén–Lehmann spectral positivity ($\rho_{\mathrm{grav}} \ge 0$) and Jaffe sub-exponential UV damping ($\alpha < 1/2$) cannot simultaneously hold on the same bare graviton propagator, complete with a Farkas linear-programming infeasibility certificate and branch-cut discontinuity check.
2. **Flowed Nuclear Measure & 5D Warped Spine (Section 3):** Establishes Herglotz–Nevanlinna ghost-freedom in the 5D Randall–Sundrum bulk and proves that Wilson gradient flow yields a trace-class Bochner–Minlos covariance on the physical transverse-traceless spin-2 sector with pointwise bound $C_t(0) \le (32\pi^2 t)^{-1}$ for all $t > 0$.
3. **Unimodular ECSK Polynomialization & Minisuperspace Localization (Sections 4–5):** Formulates gravitational interactions via the degree-4 Unimodular Einstein–Cartan–Sciama--Kibble (UECSK) action—proving trace-free vacuum decoupling, a $w_S = +1$ Cartan spin-torsion bounce, and fixed-$t$ Nelson $L^p$ moment integrability—while regulating the minisuperspace lapse integral via a bounded-phase Gudermannian contour and establishing the exact $S_0 / \Delta S_\chi = 3/2$ instanton action ratio.
4. **Continuum Obstructions as $t \to 0^+$ (Section 6):** Derives the $\operatorname{Var}_{4D}(t) \sim t^{-2}$ variance divergence for unitary $1/k^2$ propagators under running gravitational coupling, the negative-residue Stelle/Fakeon pole trade-off under off-shell $1/k^4$ softening, and holographic CFT boundary-decoupling/unitarity walls.

---

## Repository Contents

* `gradient_flowed_lorentzian_qg_eft.tex` — Revised (`v2`) self-contained LaTeX source manuscript.
* `gradient_flowed_lorentzian_qg_eft.pdf` — Compiled PDF of the revised (`v2`) manuscript.
* `verify_lorentzian_qg_eft.py` — Standalone Python verification suite checking all analytical bounds, linear-programming dual certificates, and scaling exponents.
* `citation.bib` — BibTeX entries for citing the preprint and software archive.

---

## Running the Verification Suite

### Requirements
* Python 3.8+
* `numpy`
* `scipy`

### Execution
```bash
pip install numpy scipy
python verify_lorentzian_qg_eft.py
```

All assertions across Sections 1–6 pass with zero errors.

---

## Citation

If you use this manuscript or verification code in your research, please cite the archived Zenodo records (see `citation.bib`):

* **Preprint:** D. Kumar, *A Gradient-Flowed Effective Field Theory Approach to Lorentzian Quantum Gravity: Spectral Obstructions, Unimodular Polynomialization, and Minisuperspace Localization*, Zenodo (2026), DOI: [`10.5281/zenodo.25012092`](https://doi.org/10.5281/zenodo.25012092).
* **Software:** D. Kumar, `verify_lorentzian_qg_eft.py`: Numerical Verification Suite for Lorentzian Quantum Gravity EFT, Zenodo (2026), DOI: [`10.5281/zenodo.24885686`](https://doi.org/10.5281/zenodo.24885686).