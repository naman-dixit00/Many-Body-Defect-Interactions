<div align="center">

# Coarse-Grained Open Non-Equilibrium Closure & Onsager–Machlup Path-Integral Dynamics in Many-Body Defect Systems

**Independent Research Proposal (10 Weeks / 2.5 Months)**

[![Author](https://img.shields.io/badge/Author-Naman%20Dixit-blue?style=flat-square)](mailto:sci.dixit@gmail.com)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0002--3358--3938-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0002-3358-3938)
[![arXiv Reference](https://img.shields.io/badge/Ref-arXiv%3A2612.10808v1-B31B1B?style=flat-square&logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.10808)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red?style=flat-square)](LICENSE.txt)
[![DOI](https://zenodo.org/badge/github/1468979766.svg)](https://doi.org/10.5281/zenodo.24472916)

*Naman Dixit*  
Undergraduate Student Researcher, University of Rajasthan, Jaipur, India  
📧 [sci.dixit@gmail.com](mailto:sci.dixit@gmail.com)

[Overview](#overview) • [Problem Statement](#problem-statement--proposed-extensions) • [Formulation](#minimal-environmental-closure--om-formulation) • [Roadmap](#10-week-implementation-roadmap) • [Citation](#citation) • [License](#copyright--license)

</div>

---

## Overview

This repository hosts the formal **10-week research proposal** extending the coarse-grained topological-defect framework of Khiangte, Mondal, and Sarkar (2026) ([arXiv:2612.10808v1](https://arxiv.org/abs/2612.10808)) for 2D contractile polar active fluids.

Rather than reconstructing the full continuum fields, this work formulates defect coarsening as an **open non-equilibrium closure problem**, integrating:

- Directional halo gradients
- Learnable species mobility
- Short-range core repulsion

These components are embedded into an $`O(2)`-equivariant **MACE-2D** architecture trained via a trajectory-level **Onsager–Machlup (OM)** path-integral action.

---

## Problem Statement & Proposed Extensions

Reducing continuous contractile polar-fluid equations to discrete topological-defect coordinates leaves behind unresolved slow concentration halos and orientational walls that mediate non-reciprocal interactions. In the reference study, a two-body pairwise GNN exhibits three key limitations:

| # | Limitation | Reference GNN Behavior | Physical Consequence |
|:---:|:---|:---|:---|
| **1** | **Late-Time Density Overestimation** | Exceeds PDE defect density at $`t = 10^4`$ by **74%** | Incorrect coarsening kinetics and scaling |
| **2** | **Missing Crowd-Induced Slowdown** | Out-aster speed near saddles: **0.98** (GNN) vs. **0.43** (PDE) | Fails to capture crowded neighborhood drag |
| **3** | **Topological Charge Violation** | Unphysical mergers of same-charge in-asters ($`r \le 1`$) | Violates charge neutrality in the data-desert regime |

---

## Minimal Environmental Closure & OM Formulation

To address these limitations without re-solving the continuum PDE, this proposal introduces four physics-informed components evaluated under a trajectory-level Onsager–Machlup action ($`\mathcal{L}_{\text{OM}}`$):

- **Projected Local Halo Gradients** ($`\nabla c_j \cdot \hat{\mathbf{r}}_{ij}`$)

  Augments edge radial networks with directional halo projections to capture anisotropic wall-induced saddle repulsion.

- **Mobility–Force Decoupling** ($`\mu_{\phi}`$)

  Replaces the prescribed power-law mobility $`\mu_s(t)`$ with a positive-definite (Softplus) species mobility module $`\mu_{\phi}(s_i, \rho_{\text{local}}, \zeta)`$, separated via the OM divergence term:

  ```math
  \frac{1}{2}\nabla_{\mathbf{x}_i} \cdot \left(\mu_{s_i}\mathbf{F}_i^{\text{MACE}}\right)
  ```

- **Short-Range Core Repulsion** ($`r \le 1`$)

  Enforces smooth same-charge core repulsion in the poorly sampled close-approach regime to preserve topological charge neutrality.

- **Non-Equilibrium Entropy Production** ($`\Delta S`$)

  Evaluates forward vs. time-reversed trajectory action asymmetry as a thermodynamic diagnostic of non-reciprocal interactions:

  ```math
  \Delta S = A_{\text{OM}}[X_{\text{rev}}] - A_{\text{OM}}[X_{\text{fwd}}]
  ```

---

## 10-Week Implementation Roadmap

| Timeline | Phase | Key Deliverables & Milestones |
|:---|:---|:---|
| **Weeks 1–2** | **Baseline & Audit** | Reproduction of the contractile polar-fluid PDE, $`O(2)`-equivariant MACE-2D re-simulations ($`t \in [2000, 10^4]`$), and open-system closure audit. |
| **Weeks 3–4** | **Halo Projections** | Extraction of local concentration gradients ($`\nabla c`$) and ablation testing of directional halo projections ($`\nabla c_j \cdot \hat{\mathbf{r}}_{ij}`$). |
| **Weeks 5–6** | **OM Training** | Softplus species mobility module $`\mu_{\phi}(s_i, \rho_{\text{local}}, \zeta)`$ integration and multi-frame rollout training using discretized $`\mathcal{L}_{\text{OM}}`$ with Hutchinson trace estimation. |
| **Weeks 7–8** | **Core Repulsion** | Smooth short-range same-charge core repulsion in the $`r \le 1`$ data-desert regime and topological charge-conservation diagnostics. |
| **Weeks 9–10** | **Validation** | Multi-seed validation across $`\zeta \in [10, 50]`$ (including held-out $`\zeta = 17`$) on $`E_{\rho}`$, coarsening slope, species fraction $`\phi`$, and pair correlations $`g(r)`$. |

---

## Citation

If you reference this proposal or its formulation, please cite:

```bibtex
@misc{dixit2026closure,
  author       = {Dixit, Naman},
  title        = {Coarse-Grained Open Non-Equilibrium Closure and Onsager--Machlup Path-Integral Dynamics in Many-Body Defect Systems},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.zenodo.24472916},
  url          = {https://doi.org/10.5281/zenodo.24472916}
}
```

## Reference Works

1. S. Z. Khiangte, S. Mondal, and S. Sarkar, *"Learning Emergent Many-Body Defect Interactions through Equivariant Graph Neural Networks,"* arXiv preprint [arXiv:2612.10808v1](https://arxiv.org/abs/2612.10808) `[cond-mat.soft]`, Dec. 7, 2026.

2. L. Onsager and S. Machlup, *"Fluctuations and Irreversible Processes,"* Physical Review, vol. 91, no. 6, pp. 1505–1512, 1953. DOI: [10.1103/PhysRev.91.1505](https://doi.org/10.1103/PhysRev.91.1505).

## Copyright & License

> **Copyright © 2026 Naman Dixit. All Rights Reserved.**

The *Coarse-Grained Open Non-Equilibrium Closure* research proposal, original formulation as presented in the proposal, project-specific model architectures and algorithms, repository documentation, and author-written source code are the intellectual property of **Naman Dixit**, subject to the terms stated in [`LICENSE.txt`](LICENSE.txt). No permission to use, reproduce, modify, implement, distribute, or create derivative works is granted without the prior explicit written permission specified in that license.
