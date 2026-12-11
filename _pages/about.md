---
layout: about
title: about
permalink: /
subtitle: Research Associate · Scientific Machine Learning · University of Delaware

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false
  more_info: >
    <p>Department of Mathematical Sciences</p>
    <p>University of Delaware, Newark, DE</p>

selected_papers: false
social: true

announcements:
  enabled: true
  scrollable: true
  limit: 5

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

I am a **Research Associate** in the Department of Mathematical Sciences at the **University of Delaware**, working with Dr. Ke Chen on scientific machine learning for partial differential equations (PDEs). I found the idea of solving PDEs using neural networks interesting and how we can leverage traditional numerical solvers.

My current research focuses on building a numerical solvers that combine neural networks with classical numerical methods that can solve high frequency nonlinear elliptic PDEs on large domains where PINNs often struggle. I'm also part of Dr. Ke Chen's reading group where we explore new research papers on topics like computational optimal transport, equivariant networks, and whatever else is on the table that week.

For Dr. Yixiang Deng’s doctoral course in Scientific Machine Learning, I worked on a [PINN study of the Burgers blowup profile]({{ '/projects/burgers-pinns/' | relative_url }}) based on [Wang et al. (2025)](https://arxiv.org/abs/2506.19243v1). We reproduced four 1D Burgers experiments and compared Fourier features, spline KANs, and Chebyshev sampling. Fourier features with uniform sampling gave the lowest equation residual in our runs. For 2D Boussinesq, we evaluated two checkpoints released by the authors. [Code and results](https://github.com/Khey17/high_precision_pinns)

**Research interests:** Scientific Machine Learning (Operator Learning, Physics-Informed Neural Networks, and Equivariant Neural Networks); Computational Optimal Transport; Computer Vision
