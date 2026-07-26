---
title: "How Far Can an Agentic Research Loop Push a Standard Computer Graphics Baseline?"
date: 2026-07-26
draft: true
categories: ["Agentic AI", "Point-Cloud Processing"]
tags: ["Coding Agents", "Scientific Computing", "Point Cloud", "Normal Estimation", "PCA", "PCPNet", "Reproducible Research"]
description: "A phased agentic research loop ran 322 experiments and pushed a standard PCA normal-estimation baseline beyond PCPNet on its official benchmark."
image: "/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-3.png"
math: true
---

Computer graphics papers often carry the same baseline numbers from one comparison table to the next. This is reasonable: reproducing every established method would consume time better spent evaluating the proposed contribution. It also leaves an interesting question unanswered. How much headroom remains in a mature baseline if it receives sustained attention from an agentic research loop?

I explored that question through point-cloud surface normal estimation, continuing my earlier work on [smoothing splines](https://medium.com/@akapet00/why-you-should-consider-b-splines-for-surface-normal-estimation-898c65ef0351) and [adaptive neighborhood selection](https://medium.com/@akapet00/beyond-one-size-fits-all-enhancing-accuracy-of-point-cloud-features-with-adaptive-neighborhood-f5fd7ff8cca4). The PCPNet benchmark is a useful case because PCA has remained a standard reference across years of normal-estimation papers. Its published average angular RMSE is **16.25°**. The learned PCPNet method reports **14.58°**, while the recent PFF-Net reports **9.38°**.

Starting from fixed-neighborhood PCA, I ran **322 agent experiments** through a protected scientific harness. The discovered approach achieved **14.36° average RMSE** on the complete official PCPNet test protocol. It reduced error by **11.7%** relative to a same-harness PCA baseline and slightly outperformed PCPNet, without training data or a learned model.

This does not make a PCA-derived method the new state of the art. PFF-Net remains 4.98° better on average. The useful result is that a familiar baseline contained enough geometric headroom to cross a meaningful published reference once persistent experimentation became cheap enough to attempt.

## A Baseline Can Be Simple Without Being Exhausted

The standard PCA estimator is compact. For each query point, gather its $k$ nearest neighbors, compute their covariance matrix, and return the eigenvector associated with the smallest eigenvalue. The resulting vector is the normal of the least-squares local plane.

Its weaknesses are also well known. A large neighborhood averages positional noise but blurs curvature and sharp features. A small one preserves local detail but produces a noisy covariance estimate. Uneven sampling shifts the effective center of the patch, while points from another surface sheet can exert disproportionate influence.

Those problems admit many geometric responses: distance weighting, robust residual losses, different supports for estimating scale and covariance, repeated plane refinement, and confidence gates between local scales. Choosing and combining them is the difficult part. The final method is therefore more sophisticated than the short phrase "tuned PCA" suggests, even though PCA remains its computational foundation.

My earlier articles reached the same broader theme from two directions. Smoothing splines showed that an analytical surface fit can be competitive when the geometry is modeled explicitly. Adaptive neighborhoods showed that a globally fixed scale wastes information available in the local eigenstructure. In this study, I asked whether an agent could repeatedly formulate, implement, measure, reject, and refine such ideas while the evaluation protocol remained under human control.

## Building the Phased Agentic Research Loop

The [phased agentic development workflow](https://github.com/infobip/agentic-development-workflow) was developed at Infobip as a structured way to operate coding agents across research, planning, task definition, and implementation. Its premise is that decisions made before coding shape everything downstream, so each phase produces a curated artifact for the next one. Across the phases, four context operations keep the agent focused: write evidence outside the conversation, select only relevant context, compress completed work into curated artifacts, and isolate independent tasks in fresh sessions.

For this study, I combined that structure with [Andrej Karpathy's autoresearch](https://github.com/karpathy/autoresearch) approach: keep the evaluator fixed, let an agent edit one method, measure the result, retain improvements, and continue. Karpathy's project applies this idea to autonomous experiments on single-GPU language-model training. Its original setup asks one long-running agent session to keep experimenting. I moved that process into an outer controller. Every experiment ran in a fresh agent process, while canonical records, concise notes, and Git state carried research knowledge forward.

[Figure 1](#figure-1) summarizes the resulting design: the phased workflow fixes the research protocol, while the outer loop repeats bounded experiments in fresh sessions.

<figure id="figure-1" class="article-figure">
  <img class="wide-figure" src="/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-1.svg" alt="The phased workflow and autoresearch principle combine into a fresh-session outer research loop">
  <figcaption><strong>Figure 1.</strong> The phased agentic research loop combines an upfront research protocol with repeated, fresh-context experimentation.</figcaption>
</figure>

The phases were performed once to define the research protocol. The outer loop then repeated the implementation phase, using each result to generate the task context for the next attempt:

| Phase | Decision made before or during the study | Durable artifact |
| --- | --- | --- |
| Research | PCPNet protocol, prior methods, leakage risks, geometric constraints | README and references |
| Planning | development, validation, and test tiers; acceptance thresholds; simplicity rules | controller policy |
| Task definition | one geometric hypothesis and one independently removable change | iteration instructions and proposal schema |
| Implementation | isolated edit, formatting, evaluation, rollback, and recording | estimator commit and canonical record |

This is where the phased workflow and the outer loop complement each other. The workflow prevents the agent from redefining the problem while optimizing it. The loop makes it affordable to examine hundreds of small hypotheses after the protocol is fixed. Write, select, compress, and isolate are implemented concretely through canonical records, path-scoped tools, regenerated summaries, and one disposable workspace per attempt.

The research agent ran in [Pi](https://pi.dev), a minimal, extensible terminal coding harness that can run interactively or as a process embedded in another workflow. Pi supplied the model with controlled file-editing tools and, crucially for this study, allowed the outer controller to start a new non-interactive process for each attempt. I configured it with GPT-5.6-sol at high reasoning. The search ran from July 25 to July 26, 2026, for just under 18 hours, during which the controller launched 322 fresh Pi sessions. API token counts and monetary cost were not persisted, which I discuss among the limitations.

## What the Harness Actually Protected

A research loop needs more than a prompt and a score. If editable code can inspect labels, prior scores, test conditions, or the evaluator itself, an apparent improvement can be leakage rather than a better method.

Each session received a small workspace containing the current estimator, protocol, quantitative history, concise research notes, and per-condition memory. It could change only `estimator.py` and a proposal file. The proposal had to identify a geometric failure mode, explain the mechanism, predict condition-level trade-offs, estimate the complexity cost, and state an independent ablation.

Everything that decided whether an experiment succeeded stayed in a trusted outer controller. [Figure 2](#figure-2) shows that boundary and the three possible outcomes of an attempt.

<figure id="figure-2" class="article-figure">
  <img class="wide-figure" src="/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-2.svg" alt="The protected harness separates the editable agent workspace from prediction, scoring, promotion, rollback, and recording">
  <figcaption><strong>Figure 2.</strong> One bounded experiment. The agent edits the candidate; the trusted controller evaluates it, restores or advances the frontier, and writes the canonical record.</figcaption>
</figure>

The estimator received point coordinates, official query indices, and precomputed nearest-neighbor indices and distances. It did not receive reference normals, shape names, perturbation labels, previous scores, protected source files, or network access. On macOS, prediction ran in a sandbox with resource and write limits. The evaluator never imported agent-editable code.

For every iteration, the controller:

1. created an isolated workspace and launched a fresh agent process;
2. checked that only the estimator and proposal had changed;
3. applied deterministic Ruff fixes, formatting, and linting;
4. committed and tagged the candidate before evaluation;
5. ran sandboxed prediction and protected scoring on development data;
6. promoted material candidates to validation;
7. advanced the frontier, restored the previous estimator, or recorded the exact failure stage;
8. regenerated concise notes and condition memory from immutable records.

Routine development experiments had to improve aggregate RMSE by at least 0.05°. A candidate that reached validation had to improve the validated frontier by another 0.05°, unless it delivered a measured simplification. Rejected or crashed candidates could not silently replace the frontier.

This outer-loop design also addressed context management. Every session started without conversational history, while files and Git retained evidence from prior work. The next agent saw compact knowledge rather than hundreds of earlier transcripts. Eighteen attempts crashed and 282 were discarded, but their diagnostics and negative findings remained available to later sessions.

## Measuring Progress Without Touching the Test Set

For an estimated normal $\hat{\mathbf n}_i$ and reference normal $\mathbf n_i$, I used sign-invariant angular error:

$$
e_i = \frac{180}{\pi}\arccos\left(
\left|\frac{\hat{\mathbf n}_i^\top \mathbf n_i}
{\lVert\hat{\mathbf n}_i\rVert\lVert\mathbf n_i\rVert}\right|
\right).
$$

For shape $s$, the score is

$$
\operatorname{RMSE}_s = \sqrt{\frac{1}{N_s}\sum_{i=1}^{N_s} e_i^2}.
$$

PCPNet groups shapes into clean, low-, medium-, and high-noise conditions, plus stripe and gradient density variations. I averaged per-shape RMSE within each condition and then weighted all six conditions equally.

Evaluation was split into three tiers:

- development sampled 1,000 deterministic queries from each official training point cloud;
- validation used every official query from the three validation geometries;
- test used all 540,000 official queries from 108 test-list entries after the finalist was frozen.

The fast development score was only a proxy. A lower development score did not automatically become the new estimator; validation decided the retained frontier. The complete test set was evaluated once for the frozen finalist. I evaluated the original PCA implementation afterward, only to provide a controlled comparison under the same cache, runner, evaluator, and aggregation.

## What 322 Experiments Found

The study produced 323 canonical records: one baseline and 322 agent attempts. Of 304 measured agent candidates, 24 reached validation. Eleven changes replaced the validated frontier, giving 12 retained records including the baseline. The last retained estimator appeared at iteration 279; the remaining 43 attempts did not justify replacing it. [Figure 3](#figure-3) shows the complete development trajectory.

<figure id="figure-3" class="article-figure">
  <img class="wide-figure" src="/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-3.png" alt="Development RMSE across 322 agent experiments, with measured candidates, best observed score, validation-retained frontier, and finalist">
  <figcaption><strong>Figure 3.</strong> Development RMSE across 322 agent experiments. Gray points are measured candidates, the blue line is the best development score observed, and the teal line is the validation-retained frontier.</figcaption>
</figure>

The blue line is the best development result observed, including candidates that were not retained. The teal line is the validation-backed frontier. Their divergence is important: optimizing the cheap proxy alone would have selected a different method.

The successful path was cumulative but interpretable. It moved through:

- Gaussian distance weighting instead of uniform covariance;
- one and then two robust residual-reweighting steps;
- a broad 224-neighbor initialization followed by local refinement;
- weighted medians and median absolute deviations for residual location and scale;
- Tukey's redescending biweight in place of Cauchy weights;
- smaller cores for estimating robust statistics while keeping broader covariance support;
- a third refinement accepted only for geometrically thin local sheets;
- extrapolation of the last accepted normal correction.

No single prompt invented the final method. The loop accumulated evidence: an idea improved one condition but harmed another, a parameter probe bracketed a useful range, or a rejected candidate revealed that residual thickness could not fully distinguish curvature from noise. Fresh contexts did not remove cumulative reasoning because that reasoning was stored in structured records.

## The Final Estimator

The discovered approach remains local, deterministic, CPU-only, training-free, and PCA-derived. It uses broad support to reduce variance, robust local statistics to reduce geometric bias, and a gate to avoid over-refinement on noisy or strongly curved patches. It proceeds in four stages:

1. Compute a Gaussian-weighted PCA normal over 224 neighbors. The distance to neighbor 112 defines the kernel bandwidth, so the outer half of the patch contributes a decaying tail rather than uniform broad support.
2. Refit a plane on 112 neighbors. Tukey weights are derived from point-to-plane residuals, while a 64-neighbor core estimates their weighted median and median absolute deviation.
3. Refit on 128 neighbors, but estimate residual location and scale from the nearest 32. This separates the support needed for covariance averaging from the more local support used to decide what counts as a residual outlier.
4. Compute a third robust fit and accept it only when the residual spread indicates a thin local sheet. For accepted patches, sign-align the new normal and extrapolate the latest correction by 80%. Otherwise, retain the second fit.

The spatial weight for neighbor $i$ is

$$
g_i = \exp\left[-2\left(\frac{d_i}{d_{112}}\right)^2\right].
$$

For signed plane residual $r_i$, weighted residual median $m$, robust scale $\hat\sigma$, and cutoff $c$, the Tukey factor is

$$
t_i =
\begin{cases}
(1-u_i^2)^2, & |u_i|<1,\\
0, & |u_i|\geq 1,
\end{cases}
\qquad
u_i = \frac{r_i-m}{c\hat\sigma}.
$$

Each covariance uses normalized weights proportional to $g_i t_i$. The third fit is accepted when

$$
\hat\sigma \leq 0.1\,d_{112}.
$$

This gate is best understood as a residual-thickness proxy, not a perfect classifier. A compact residual distribution suggests that another redescending fit can remove geometric contamination without throwing away too much valid support. Large residual spread can come from noise, curvature, or multiple sheets, so those patches keep the more conservative second normal.

## Comparison with Published Results

The concise table below combines representative values from the PFF-Net comparison with both PCA controls and the discovered approach. Lower RMSE is better.

| Method | None | Low | Medium | High | Stripe | Gradient | Average |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Controlled fixed-$k$ PCA | 12.28 | 12.86 | 18.40 | 27.61 | 13.63 | 12.79 | 16.26 |
| Published PCA | 12.29 | 12.87 | 18.38 | 27.52 | 13.66 | 12.81 | 16.25 |
| **Discovered approach** | **9.13** | **10.43** | 18.20 | 27.18 | **11.33** | **9.89** | **14.36** |
| PCPNet | 9.64 | 11.51 | 18.27 | 22.84 | 11.73 | 13.46 | 14.58 |
| Zhou *et al.* | 8.67 | 10.49 | 17.62 | 24.14 | 10.29 | 10.66 | 13.62 |
| DeepFit | 6.51 | 9.21 | 16.73 | 23.12 | 7.92 | 7.31 | 11.80 |
| AdaFit | 5.19 | 9.05 | 16.45 | 21.94 | 6.01 | 5.90 | 10.76 |
| GraphFit | 5.21 | 8.96 | 16.12 | 21.71 | 6.30 | 5.86 | 10.69 |
| MSECNet | 3.84 | 8.74 | 16.10 | 21.05 | 4.34 | 4.51 | 9.76 |
| PFF-Net | 3.32 | 8.34 | 15.63 | 20.94 | 4.10 | 3.92 | 9.38 |

The same-harness PCA result differs from the published value by 0.01°, which is a useful protocol check. Against that control, the discovered approach drops the average by **1.90°**, from 16.26° to 14.36°. It also moves below PCPNet by 0.22°. PCPNet remains much better under high noise, while the discovered approach gains most on clean data and uneven density.

A paired nonparametric bootstrap over shape entries, stratified by condition, gives a discovered-approach-minus-baseline average difference of **-1.90°**, with a 95% interval of **[-2.23°, -1.59°]**. [Figure 4](#figure-4) shows the condition-level intervals.

<figure id="figure-4" class="article-figure">
  <img class="wide-figure" src="/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-6.png" alt="Paired bootstrap differences between the discovered approach and controlled PCA by PCPNet condition">
  <figcaption><strong>Figure 4.</strong> Paired shape-level bootstrap differences between the discovered approach and controlled PCA. Negative values favor the discovered approach; medium- and high-noise intervals cross zero.</figcaption>
</figure>

The condition-level changes are:

| Condition | RMSE change | Relative reduction | 95% interval for change |
| --- | ---: | ---: | ---: |
| None | -3.15° | 25.6% | [-4.39°, -2.07°] |
| Low noise | -2.43° | 18.9% | [-3.44°, -1.54°] |
| Medium noise | -0.20° | 1.1% | [-0.63°, 0.14°] |
| High noise | -0.42° | 1.5% | [-1.00°, 0.04°] |
| Stripe density | -2.30° | 16.9% | [-2.99°, -1.64°] |
| Gradient density | -2.90° | 22.7% | [-3.64°, -2.19°] |

The medium- and high-noise intervals include zero. The measured improvement is concentrated in clean, low-noise, stripe-density, and gradient-density data.

## What the Result Says About Agentic Baseline Research

I do not interpret the published PCA row as a deficient comparison. It is a stable, recognizable reference that makes methods comparable across papers. The experiment instead shows that stable reference values should not be confused with the practical limit of the underlying method family.

The headroom here required a sophisticated combination of simple mechanisms. Manually exploring 322 bounded alternatives, preserving every trade-off, and returning to promising parameter ranges would be tedious. Once a reliable outer loop existed, persistence became inexpensive. The agent could spend attempts on ideas that usually receive little attention: whether robust statistics should use fewer points than the covariance, whether another refinement helps only thin sheets, or whether the last correction is systematically under-relaxed.

This is a useful role for coding agents in computational research. The human work remains concentrated in formulating the question, designing splits, preventing leakage, choosing what complexity is admissible, and interpreting the result. The loop supplies breadth and persistence after those choices become executable.

## Limitations

Several constraints narrow the conclusions:

- There was no randomized run without the phased workflow, so this study does not isolate the workflow's causal effect.
- Development and validation were consulted repeatedly across 322 attempts. The final test was protected, but the selected estimator is still the product of extensive model selection.
- PCPNet's official test list includes the validation geometries. This follows the established benchmark protocol but is not a strictly disjoint third split.
- The bootstrap describes variation across the finite PCPNet shape entries; it does not account for uncertainty introduced by model selection.
- The final NumPy implementation took 12.99 seconds in its recorded Apple M4 Max test run, versus 2.55 seconds for controlled PCA, excluding precomputed neighbor search. It was about **5.1 times slower**. These are single-run implementation measurements, not a hardware-normalized efficiency study.
- Token counts and API cost were not recorded.
- The study covers one synthetic benchmark and unoriented normals. Generalization to real scans, other computer graphics baselines, and downstream tasks remains to be tested.

## Reproducing the Study

The [frozen study release](https://github.com/akapet00/point-cloud-central/tree/normal-estimation-study-v1) contains the estimator, controller, analysis notebook, and a tracked [publication snapshot](https://github.com/akapet00/point-cloud-central/tree/normal-estimation-study-v1/experiments/normal-estimation/publication/run-01). The snapshot includes all 323 canonical records, aggregate and per-condition histories, controlled PCA and finalist test results, bootstrap intervals, checksums, environment metadata, and protocol notes.

The updated notebook regenerates the search, validation, condition, runtime, benchmark, uncertainty, and qualitative figures with readable typography for further analysis. The editable diagram sources used in the article are also available: [workflow lineage](/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-1.drawio) and [research harness](/images/blog/phased-agent-normal-estimation/phased-agent-normal-estimation-2.drawio).

The result does not close the gap to learned state of the art. It does establish a useful case point: when a baseline has clear geometry, a protected evaluator, and enough unexplored design choices, a phased agentic research loop can uncover performance that a static comparison table does not reveal.

## References

1. H. Hoppe, T. DeRose, T. Duchamp, J. McDonald, and W. Stuetzle, ["Surface Reconstruction from Unorganized Points"](https://hhoppe.com/proj/recon), *SIGGRAPH*, 1992.
2. P. Guerrero, Y. Kleiman, M. Ovsjanikov, and N. J. Mitra, ["PCPNet: Learning Local Shape Properties from Raw Point Clouds"](https://doi.org/10.1111/cgf.13343), *Computer Graphics Forum*, 37(2), 2018.
3. Y. Ben-Shabat and S. Gould, ["DeepFit: 3D Surface Fitting via Neural Network Weighted Least Squares"](https://arxiv.org/abs/2003.10826), *ECCV*, 2020.
4. R. Zhu *et al.*, ["AdaFit: Rethinking Learning-Based Normal Estimation on Point Clouds"](https://arxiv.org/abs/2108.08382), *ICCV*, 2021.
5. K. Li *et al.*, ["GraphFit: Learning Multi-Scale Graph-Convolutional Representation for Point Cloud Normal Estimation"](https://arxiv.org/abs/2207.11484), *ECCV*, 2022.
6. H. Xiu, X. Liu, W. Wang, K.-S. Kim, and M. Matsuoka, ["MSECNet: Accurate and Robust Normal Estimation for 3D Point Clouds by Multi-Scale Edge Conditioning"](https://doi.org/10.1145/3581783.3613762), *ACM Multimedia*, 2023.
7. Q. Li, H. Feng, K. Shi, Y. Gao, Y. Fang, Y.-S. Liu, and Z. Han, ["PFF-Net: Patch Feature Fitting for Point Cloud Normal Estimation"](https://arxiv.org/abs/2511.21365), accepted by *IEEE TVCG*.
8. Infobip, ["Agentic Development Workflow"](https://github.com/infobip/agentic-development-workflow), companion repository for the CIKM 2026 Industry Day paper, 2026.
9. A. Karpathy, ["autoresearch"](https://github.com/karpathy/autoresearch), 2026.
