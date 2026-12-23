# ADP: Activation-Driven Neuron Pruning

- Paper: [2612.35343](https://arxiv.org/abs/2612.35343v1)
- Authors: Dario Lazzaro, Antonio Emanuele Cinà, Maura Pintor, Ambra Demontis, Battista Biggio, Fabio Roli, Marcello Pelillo, Luca Oneto
- Published: 2026-12-21 · Venue: Lecture Notes in Computer Science
- Citations: 0 (0 influential)
- Rank: #36 · Score: 0.3621
- Topics: Molecular Dynamics

## Abstract

Pruning enables the deployment of deep neural networks on resource-constrained hardware by substantially reducing model size and inference latency. Among existing approaches, sparsity-based pruning shows promise for removing neurons that contribute minimally, but insufficient control can lead to significant performance degradation. To address this limitation, we introduce ADP, an \texttt{A}ctivation-\texttt{D}riven Neuron \texttt{P}runing approach that controls hidden-layer activation patterns to enable reliable neuron removal while maintaining stable performance. ADP operates directly on neuron activations rather than on weight statistics, shaping inactivity patterns through activation-aware fine-tuning. Building on ideas from energy-aware training and activation-manipulation techniques, ADP leverages a differentiable regularization mechanism that can both suppress unnecessary activations and re-stimulate remaining neurons. As a result, ADP induces structured sparsity that can be effectively exploited for pruning, while preserving the expressive capacity of the pruned network. Empirical evaluations on ResNet18 and VGG16 across three datasets show that ADP achieves competitive pruning performance with strong accuracy-compression trade-offs, often matching or surpassing baseline methods in FLOPs reduction or accuracy retention.

## Summary (pipeline, original wording)

- **Problem:** Pruning enables the deployment of deep neural networks on resource-constrained hardware by substantially reducing model size and inference latency.
- **Method:** To address this limitation, we introduce ADP, an \texttt{A}ctivation-\texttt{D}riven Neuron \texttt{P}runing approach that controls hidden-layer activation patterns to enable reliable neuron removal while maintaining stable performance.
- **Key result:** Empirical evaluations on ResNet18 and VGG16 across three datasets show that ADP achieves competitive pruning performance with strong accuracy-compression trade-offs, often matching or surpassing baseline methods in FLOPs reduction or accuracy retention.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** To address this limitation, we introduce ADP, an \texttt{A}ctivation-\texttt{D}riven Neuron \texttt{P}runing approach that controls hidden-layer activation patterns to enable reliable neuron removal while maintaining stable performance.; Building on ideas from energy-aware training and activation-manipulation techniques, ADP leverages a differentiable regularization mechanism that can both suppress unnecessary activations and re-stimulate remaining neurons.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35343v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: control, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Pruning enables the deployment of deep neural networks on resource-constrained hardware by substantially reducing model size and inference latency.; To address this limitation, we introduce ADP, an \texttt{A}ctivation-\texttt{D}riven Neuron \texttt{P}runing approach that controls hidden-layer activation patterns to enable reliable neuron removal while maintaining sta
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
