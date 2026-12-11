---
layout: page
title: High Precision PINNs for Burgers Profiles
description: Reproducing the Burgers blowup profile and testing how network design and sampling affect accuracy.
img: assets/img/projects/burgers-pinns-cover.png
importance: 3
category: research
published: true
github: https://github.com/Khey17/high_precision_pinns
---

This project reproduces four experiments from Wang et al. on the one dimensional Burgers equation. As the velocity gradient steepens, a change of coordinates gives the physics informed neural network one profile to learn. The exact Burgers profile lets us check both the prediction and the equation residual.

![Three exact Burgers velocity curves pass through zero and become steeper as time approaches one]({{ '/assets/img/projects/burgers-pinns-cover.png' | relative_url }})

We compared a plain MLP, a Fourier feature MLP, and a spline KAN, and tested Chebyshev sampling. On the same 4,096 test points, Fourier features with uniform sampling gave an RMS equation residual about five times smaller than the plain MLP with uniform sampling. The overall profile error was about the same. We also evaluated the authors’ released checkpoints for the 2D Boussinesq equation.

[View the code and results](https://github.com/Khey17/high_precision_pinns) · [Read the original paper](https://arxiv.org/abs/2506.19243v1)

[Move the time slider](https://khey17.github.io/high_precision_pinns/visualizations/burgers-front.html) · [Switch between physical and rescaled axes](https://khey17.github.io/high_precision_pinns/visualizations/burgers-profile-collapse.html)
