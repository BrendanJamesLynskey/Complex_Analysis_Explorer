# Complex Analysis Explorer

Interactive explorations of complex numbers and functions of a complex variable — Argand arithmetic, roots of unity, Euler's formula, Cauchy–Riemann, singularities, the residue theorem and the Riemann sphere.

### [Launch App](https://brendanjameslynskey.github.io/Complex_Analysis_Explorer/)

---

## What is this?

A single-page interactive tour of complex analysis. Pick a topic from the pill bar, move sliders, swap functions, drag contours, and watch the mathematics respond in real time.

## Topics

| # | Topic | What you can do |
|---|-------|-----------------|
| 1 | **Complex arithmetic** | Place `z₁` and `z₂` on the Argand plane and see `z₁ + z₂`, `z₁·z₂`, `conj z₁`, `1/z₁` as vectors — Cartesian and polar readouts update live. |
| 2 | **Polar form, De Moivre, roots of unity** | Slider for `n ∈ 2..12`; pick any base `z₀` and watch the `n`-th roots sit on the circle of radius `|z₀|^(1/n)` and join up into a regular polygon. |
| 3 | **Euler's formula** | Slider for `θ`. See `e^(iθ)` trace the unit circle while its real and imaginary projections draw out `cos θ` and `sin θ`. |
| 4 | **Analytic functions & Cauchy–Riemann** | Gallery of `z²`, `e^z`, `1/z`, `z̄`, `|z|²`. 3D surfaces of `u` and `v`, with the CR equations sampled at several points to flag analytic vs non-analytic functions. |
| 5 | **Singularities & Laurent series** | Removable, pole of order `m` (slider), essential. Heatmap of `log(1+|f|)` near `z₀` reveals each type's signature. |
| 6 | **Residue theorem** | Pick a rational function, move a circle or square contour, see which poles are enclosed, their residues, and the value of `∮ f dz = 2πi · Σ Res`. |
| 7 | **Riemann sphere** | 3D sphere alongside the complex plane, dotted stereographic rays, the equator as `|z|=1`, south pole as `0`, and the north pole as the point at infinity. |

## Features

- **7 linked topics** covering the core of an undergraduate complex analysis module
- **Plotly.js** scatter, heatmap, surface and scatter3d plots
- **KaTeX** for typeset mathematics
- **Dark theme** UI, fully responsive
- Vanilla HTML/CSS/JS — no build step, no dependencies to install

## Built with

- [Plotly.js](https://plotly.com/javascript/) 2.35.0 for interactive plotting
- [KaTeX](https://katex.org/) 0.16.9 for maths typesetting
