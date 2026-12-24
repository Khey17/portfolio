---
layout: page
title: Hierarchical Poincaré–Steklov (HPS) Solver
description: A PyTorch solver for linear elliptic PDEs, tested on 13 examples in one and two dimensions.
img: assets/img/blog/hps/cover.png
importance: 0
category: research
published: true
github: https://gist.github.com/Khey17/14a137deabc78d2b7c452a341d2a837b
---

We implemented the Hierarchical Poincaré–Steklov method in PyTorch as part of our research with Dr. Ke Chen on operator learning for elliptic PDEs. The solver divides the domain into panels, builds a solution operator on each panel, and merges neighboring panels by matching the solution and flux along their shared edge.

[View the example gallery and driver on GitHub Gist](https://gist.github.com/Khey17/14a137deabc78d2b7c452a341d2a837b) · [Read the HPS derivation]({% post_url 2025-08-20-hierarchical-poincare-steklov-notes %})

For the Helmholtz example below, we prescribed the values of a plane wave on the outer boundary and used HPS to recover the wave inside the rectangle. With 7 × 4 panels and a 21 × 21 Chebyshev grid on each panel, the maximum absolute error at the active grid points was 2.20 × 10⁻¹³.

<figure style="max-width: 760px; margin: 1.5rem auto;">
  <img src="{{ '/assets/img/projects/hps-helmholtz.png' | relative_url }}" alt="Exact and computed Helmholtz plane waves with the pointwise error on the right" style="display: block; width: 100%; height: auto;">
  <figcaption style="margin-top: 0.75rem;"><strong>Figure 1.</strong> The exact solution, HPS solution, and pointwise error for a plane wave with wavenumber 3. The error has its own vertical scale.</figcaption>
</figure>
