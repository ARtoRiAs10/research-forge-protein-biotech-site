# Instance Reweighting for Adversarial Training Helps Only Against the Training Attack

- Paper: [2612.35310](https://arxiv.org/abs/2612.35310v1)
- Authors: Giovanni Scodeller, Dario Lazzaro, Emanuele Ledda, Antonio Emanuele Cinà, Battista Biggio, Giorgio Fumera, Davide Anguita, Fabio Roli, Luca Oneto
- Published: 2026-12-21 · Venue: Lecture Notes in Computer Science
- Citations: 0 (0 influential)
- Rank: #50 · Score: 0.3516
- Topics: Lab Automation

## Abstract

Adversarial training is one of the most effective defenses against adversarial examples, but it is computationally expensive due to the repeated generation of adversarial samples. In practice, efficient yet suboptimal attacks (i.e., PGD) are used during training, motivating approaches that aim to improve AT without increasing its cost. Among these, instance reweighting has gained significant attention. Through a series of experiments across multiple architectures, datasets, and reweighting strategies, we show that: (i) existing instance reweighting methods are often compared under unfair or statistically unsound evaluation protocols, and (ii) their apparent robustness gains typically hold only against the specific attack used during training, failing to generalize to stronger evaluations (i.e., APGD and AutoAttack). These findings indicate that instance reweighting may provide a misleading sense of robustness.

## Summary (pipeline, original wording)

- **Problem:** Adversarial training is one of the most effective defenses against adversarial examples, but it is computationally expensive due to the repeated generation of adversarial samples.
- **Method:** Through a series of experiments across multiple architectures, datasets, and reweighting strategies, we show that: (i) existing instance reweighting methods are often compared under unfair or statistically unsound evaluation protocols, and (ii) their apparent robustness gains typically hold only against the specific attack used during training, failing to generalize to stronger evaluations (i.e., APGD and AutoAttack).
- **Key result:** In practice, efficient yet suboptimal attacks (i.e., PGD) are used during training, motivating approaches that aim to improve AT without increasing its cost.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.708
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Through a series of experiments across multiple architectures, datasets, and reweighting strategies, we show that: (i) existing instance reweighting methods are often compared under unfair or statistically unsound evaluation protocols, and (ii) their apparent robustness gains typically hold only against the specific attack used during training, failing to generalize to stronger evaluations (i.e., APGD and AutoAttack).
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.35310v1

## Buildability

- Method family: None
- Reproducibility difficulty: 5/5 — baseline: method requires re-implementation from the abstract; +1: no code link found; +1: no reported numeric results in the abstract
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: efficient
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Through a series of experiments across multiple architectures, datasets, and reweighting strategies, we show that: (i) existing instance reweighting methods are often compared under unfair or statistically unsound evalua
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
