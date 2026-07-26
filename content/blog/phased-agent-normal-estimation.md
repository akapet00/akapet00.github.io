---
title: "322 Experiments Later: Improving PCA Normal Estimation with a Phased Agent Workflow"
date: 2026-07-26
draft: true
categories: ["Agentic AI", "Point-Cloud Processing"]
tags: ["Coding Agents", "Scientific Computing", "Point Cloud", "Normal Estimation", "PCA", "PCPNet", "Reproducible Research"]
description: "A phased agent workflow ran 322 bounded normal-estimation experiments and reduced controlled PCA RMSE by 11.7% on the full official PCPNet test benchmark."
image: "/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-3.png"
math: true
---

*Medium version: [link to be added after publication](MEDIUM_ARTICLE_URL_PLACEHOLDER)*

My previous point-cloud experiments studied [smoothing splines for normal estimation](https://medium.com/@akapet00/why-you-should-consider-b-splines-for-surface-normal-estimation-898c65ef0351) and [adaptive neighborhoods selected by eigenentropy](https://medium.com/@akapet00/beyond-one-size-fits-all-enhancing-accuracy-of-point-cloud-features-with-adaptive-neighborhood-f5fd7ff8cca4). Both led to the same practical question: once a plausible geometric idea exists, how should we search for a better estimator without turning the code into an opaque collection of heuristics?

I used the [phased agentic development workflow](https://github.com/infobip/agentic-development-workflow) to structure that search. The workflow separates research, planning, task definition, and implementation. I adapted its implementation phase into a scientific loop where each fresh coding-agent process proposed one bounded experiment, a protected evaluator measured it, and durable records carried evidence into the next iteration.

The run completed 322 agent experiments. Eleven agent changes advanced the validated frontier, yielding 12 retained records including the baseline. The frozen estimator reached **14.36° average RMSE** on the complete official PCPNet test protocol, compared with **16.26°** for the original fixed-neighborhood PCA implementation under the same harness: an **11.7% reduction**.

This report documents disciplined experimentation with coding agents. The study did not measure the workflow's causal effect, and the final method remains behind learned state of the art.

## From a Development Workflow to a Research Protocol

The original workflow is:

$$
\text{Research} \rightarrow \text{Planning} \rightarrow \text{Task Definition}
\leftrightarrow \text{Implementation}.
$$

For this study, each phase produced an executable research artifact.

| Phase | Normal-estimation study | Durable artifact |
| --- | --- | --- |
| Research | PCPNet protocol, prior methods, leakage risks, geometric constraints | experiment README and references |
| Planning | development/validation/test tiers, acceptance thresholds, simplicity rules | batch strategy and controller policy |
| Task definition | one geometric hypothesis and one independently removable change | iteration prompt and proposal schema |
| Implementation | fresh process, isolated edit, automatic formatting, evaluation, rollback | canonical record and Git tag |

![Phased workflow adapted to normal-estimation research](/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-1.svg)

The workflow also gave the loop a context-management policy:

- write findings to records and Git rather than relying on conversation history;
- select only the files needed for one experiment;
- compress history into notes and per-condition memory;
- isolate every implementation attempt in a fresh process and workspace.

Human work stayed concentrated upstream: define the question, protect the protocol, review the frontier, and freeze the finalist. The agent received more freedom only after those decisions had become machine-checkable.

## One Hypothesis per Fresh Context

Each iteration started a stateless coding agent. It could read the current estimator, quantitative history, per-condition memory, and batch strategy. It could edit only `estimator.py` and a small proposal file.

The estimator never received reference normals, shape names, perturbation labels, previous scores, or network access. A trusted controller owned formatting, sandboxed prediction, scoring, validation, Git operations, rollback, and immutable records.

![Trusted bounded experiment loop](/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-2.svg)

A proposal had to identify a geometric problem, explain its mechanism, state the expected condition-level trade-off, and define an ablation. The controller then applied the following policy:

1. run deterministic development evaluation;
2. discard candidates without a sufficient aggregate gain;
3. promote material changes to validation;
4. keep only validation improvements of at least 0.05°;
5. restore the previous frontier after a rejection or failure;
6. record metrics and diagnostics in every case.

This matters because an autonomous loop is only useful when failure is cheap and visible. The run contained 282 discarded attempts and 18 crashes. None could rewrite prior records or silently replace the validated estimator.

## What the Loop Optimized

For an estimated normal $\hat{\mathbf n}_i$ and reference normal $\mathbf n_i$, I used sign-invariant angular error:

$$
e_i = \frac{180}{\pi}\arccos\left(
\left|\frac{\hat{\mathbf n}_i^\top \mathbf n_i}
{\lVert\hat{\mathbf n}_i\rVert\lVert\mathbf n_i\rVert}\right|
\right).
$$

For each shape $s$, the score is

$$
\operatorname{RMSE}_s = \sqrt{\frac{1}{N_s}\sum_{i=1}^{N_s}e_i^2}.
$$

PCPNet groups shapes into clean, low-, medium-, and high-noise conditions plus stripe and gradient density variations. I averaged per-shape RMSE within each condition, then gave all six conditions equal weight.

The evaluation tiers were deliberately asymmetric:

- development used 1,000 deterministic queries per training point cloud;
- validation used all official queries from three validation geometries;
- test used all 540,000 official queries from 108 test-list entries, once the finalist was frozen.

The official PCPNet test list includes the validation geometries, so it is not a strictly disjoint third split. This follows the standard benchmark protocol, but it should be stated when interpreting the result.

## The Search Trajectory

The run produced 323 canonical records: the baseline and 322 agent experiments. Of 304 measured agent candidates, 24 reached validation. Including the baseline, the study contains 305 measured records, 25 validation evaluations, and 12 retained records.

![Development RMSE across the completed search](/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-3.png)

The first retained change replaced uniform covariance with Gaussian distance weighting. Later milestones introduced residual reweighting, a broad initialization patch, weighted robust statistics, Tukey's biweight, smaller cores for location and scale estimation, and a gated third refinement. The finalist appeared at iteration 279. The remaining 43 experiments did not improve validation enough to replace it.

The blue line in the figure is the best development score observed, including candidates that failed validation or the simplicity threshold. The green line is the retained frontier. Their separation is useful: optimizing the fast development proxy alone would have selected a different estimator.

## The Final Estimator

The final method remains local, deterministic, training-free, and derived from PCA.

![Final explainable normal estimator](/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-4.svg)

It has four stages:

1. initialize the tangent with Gaussian-weighted PCA over 224 neighbors, using the 112th-neighbor distance as bandwidth;
2. refine on 112 neighbors with Tukey-biweight residual weights and weighted median/MAD statistics from a 64-neighbor core;
3. refine on 128 neighbors using a 32-neighbor core;
4. accept a third fit only when a robust point-to-plane residual-spread proxy is small, then extrapolate the accepted normal correction by 80%.

The spatial weight for neighbor $i$ is

$$
g_i = \exp\left[-2\left(\frac{d_i}{d_{112}}\right)^2\right].
$$

For signed plane residual $r_i$, weighted location $m$, robust scale $\hat\sigma$, and cutoff $c$, the Tukey factor is

$$
t_i =
\begin{cases}
\left(1-u_i^2\right)^2, & |u_i|<1,\\
0, & |u_i|\geq 1,
\end{cases}
\qquad
u_i = \frac{r_i-m}{c\hat\sigma}.
$$

The covariance uses normalized weights proportional to $g_i t_i$. The third refinement is accepted only when

$$
\hat\sigma \leq 0.1\,d_{112}.
$$

The threshold is intended to identify thin local sheets, but it measures residual spread and therefore also responds to curvature, noise, and contamination.

## Final Test Result

I evaluated the frozen finalist once on the complete official test list. Afterward, I evaluated the original fixed-$k=112$ NumPy estimator with the same cache, runner, evaluator, and aggregation. The latter provides a controlled baseline; it did not influence model selection.

| Method | None | Low | Medium | High | Stripe | Gradient | Average |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **Final explainable estimator** | **9.13** | **10.43** | **18.20** | **27.18** | **11.33** | **9.89** | **14.36** |
| Controlled fixed-$k$ PCA | 12.28 | 12.86 | 18.40 | 27.61 | 13.63 | 12.79 | 16.26 |
| Published PCA reference | 12.29 | 12.87 | 18.38 | 27.52 | 13.66 | 12.81 | 16.25 |
| MSECNet | 3.84 | 8.74 | 16.10 | 21.05 | 4.34 | 4.51 | 9.76 |
| PFF-Net | 3.32 | 8.34 | 15.63 | 20.94 | 4.10 | 3.92 | 9.38 |

![Final estimator compared with PCPNet references](/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-5.png)

The controlled average drops by **1.90°**, from 16.26° to 14.36°. A paired nonparametric bootstrap over shape entries, stratified by condition, gives an average difference of **-1.90°** with a 95% interval of **[-2.23°, -1.59°]**.

![Paired bootstrap differences between finalist and controlled PCA](/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-6.png)

The largest gains occur on clean data and nonuniform density:

| Condition | RMSE change | Relative reduction | 95% interval for change |
| --- | ---: | ---: | ---: |
| None | -3.15° | 25.6% | [-4.39°, -2.07°] |
| Low noise | -2.43° | 18.9% | [-3.44°, -1.54°] |
| Medium noise | -0.20° | 1.1% | [-0.63°, 0.14°] |
| High noise | -0.42° | 1.5% | [-1.00°, 0.04°] |
| Stripe density | -2.30° | 16.9% | [-2.99°, -1.64°] |
| Gradient density | -2.90° | 22.7% | [-3.64°, -2.19°] |

The intervals for medium and high noise include zero. Observed gains were largest on clean, stripe-density, and gradient-density conditions; medium- and high-noise gains were small.

The `star_sharp100k` example shows the same pattern. Errors fall substantially for clean and gradient-density sampling, while the high-noise result changes little.

![Angular-error maps for a sharp-feature example](/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-7.png)

The added accuracy costs compute. In the single recorded Apple M4 Max runs, prediction time increased from 2.55 s for fixed PCA to 12.99 s for the finalist, excluding precomputed neighbor search. The method remains CPU-only and training-free, but this implementation was about 5.1 times slower.

## Interpretation and Limits

Fresh contexts still need structured memory. Stateless resampling without negative knowledge would repeat failed ideas. Here, canonical records, per-condition summaries, a batch strategy, and Git state changed what the next agent saw.

Within this constrained explainable-method search, performance plateaued at 14.36°, which is 4.98° behind PFF-Net. Stripe density, gradient density, clean geometry, and high noise account for most of that gap.

Several limitations matter:

- there was no randomized unphased control run, so the study does not identify the causal effect of the workflow;
- development and validation were consulted repeatedly during 322 experiments;
- the bootstrap describes variation across PCPNet shape entries, not uncertainty from model selection;
- API token counts and monetary cost were not persisted;
- the benchmark test list overlaps the validation geometries.

These constraints are part of the result. The useful claim is narrower than "agents automate research": a protected protocol and durable evidence preserved enough information to audit and reproduce the agent-assisted search.

## Reproducing the Analysis

The [frozen study release](https://github.com/akapet00/point-cloud-central/tree/normal-estimation-study-v1) contains the estimator, controller, final notebook, and a tracked [publication snapshot](https://github.com/akapet00/point-cloud-central/tree/normal-estimation-study-v1/experiments/normal-estimation/publication/run-01). The snapshot includes all 323 canonical records, aggregate and per-condition histories, controlled baseline and finalist test results, bootstrap intervals, checksums, environment metadata, and protocol notes.

The editable diagram sources can be downloaded directly: [phased workflow](/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-1.drawio), [trusted experiment loop](/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-2.drawio), and [final estimator](/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-4.drawio). Their SVG and PNG exports are stored beside them. The phased-workflow figure adapts the [Infobip agentic development workflow](https://github.com/infobip/agentic-development-workflow), released under Apache 2.0.

## References

1. H. Hoppe, T. DeRose, T. Duchamp, J. McDonald, and W. Stuetzle, ["Surface Reconstruction from Unorganized Points"](https://hhoppe.com/proj/recon), *SIGGRAPH*, 1992.
2. P. Guerrero, Y. Kleiman, M. Ovsjanikov, and N. J. Mitra, ["PCPNet: Learning Local Shape Properties from Raw Point Clouds"](https://doi.org/10.1111/cgf.13343), *Computer Graphics Forum*, 37(2), 2018.
3. H. Xiu, X. Liu, W. Wang, K.-S. Kim, and M. Matsuoka, ["MSECNet: Accurate and Robust Normal Estimation for 3D Point Clouds by Multi-Scale Edge Conditioning"](https://doi.org/10.1145/3581783.3613762), *ACM Multimedia*, 2023.
4. Q. Li, H. Feng, K. Shi, Y. Gao, Y. Fang, Y.-S. Liu, and Z. Han, ["PFF-Net: Patch Feature Fitting for Point Cloud Normal Estimation"](https://arxiv.org/abs/2511.21365), accepted by *IEEE TVCG*.
5. Infobip, ["Agentic Development Workflow"](https://github.com/infobip/agentic-development-workflow), companion repository for the CIKM 2026 Industry Day paper, 2026.
