# Selection Regret: Validating Automatic Evaluators for Robot Policies

- Paper: [2612.47170](https://arxiv.org/abs/2612.47170v1)
- Authors: Dongda Li, Senem Velipasalar
- Published: 2026-12-29 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #31 · Score: 0.3844
- Topics: Protein Language Models

## Abstract

Automatic evaluators choose which robot policy to deploy, yet they are validated by rank correlation with real-robot success over three to eight policies. A rank correlation does not say whether the evaluator's top pick is the best policy or what a wrong pick costs. We introduce a decision-level audit. It reports the pick, its selection regret (how much worse the pick is than the best policy under a human reference), and the uncertainty of both the regret and the reference. We apply it to eight open-weight evaluator configurations on two real-robot benchmarks. On ArmnetBench, two evaluators whose rank-correlation intervals overlap (+0.52 and +0.43) pick the winner and a policy 12.5 success points worse. Neither correlation is significant under an exact permutation test, and counting suboptimal rollouts as successes swaps them and keeps both picks. A scorer that prefers shorter clips detects success better than every evaluator, yet its pick costs 18.2 points. On RoboArena, we use double-blind human comparisons over 5,106 episodes of seven policies. Every evaluator with a positive rank correlation picks the reference winner or a near-tied runner-up when it sees the exterior camera, so these picks cost little. Of 36 published evaluator-reality correlations over four or more policies, 25 cannot rule out zero. Each finding rests on one benchmark, and the RoboArena cost analyses are exploratory. We release the code, the human reference, and a report-card script at https://github.com/dongdongbh/selection-regret.

## Summary (pipeline, original wording)

- **Problem:** Automatic evaluators choose which robot policy to deploy, yet they are validated by rank correlation with real-robot success over three to eight policies.
- **Method:** We introduce a decision-level audit.
- **Key result:** On ArmnetBench, two evaluators whose rank-correlation intervals overlap (+0.52 and +0.43) pick the winner and a policy 12.5 success points worse.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.47170v1
- **Key numbers:**
  - 0.52 reported value — On ArmnetBench, two evaluators whose rank-correlation intervals overlap (+0.52 and +0.43) pick the winner and a policy 12.5 success points worse. (source: https://arxiv.org/abs/2612.47170v1)
  - 0.43 reported value — On ArmnetBench, two evaluators whose rank-correlation intervals overlap (+0.52 and +0.43) pick the winner and a policy 12.5 success points worse. (source: https://arxiv.org/abs/2612.47170v1)
  - 12.5 reported value — On ArmnetBench, two evaluators whose rank-correlation intervals overlap (+0.52 and +0.43) pick the winner and a policy 12.5 success points worse. (source: https://arxiv.org/abs/2612.47170v1)
  - 18.2 reported value — A scorer that prefers shorter clips detects success better than every evaluator, yet its pick costs 18.2 points. (source: https://arxiv.org/abs/2612.47170v1)
  - 106 reported value — On RoboArena, we use double-blind human comparisons over 5,106 episodes of seven policies. (source: https://arxiv.org/abs/2612.47170v1)
  - 36 reported value — Of 36 published evaluator-reality correlations over four or more policies, 25 cannot rule out zero. (source: https://arxiv.org/abs/2612.47170v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 2/5 — baseline: method requires re-implementation from the abstract; -1: code link found in metadata
- Application potential: 4/5 — baseline: potential for adaptation is plausible but unverified; +1: existing code lowers adoption cost; +1: practical cues: benchmark, deploy
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: Automatic evaluators choose which robot policy to deploy, yet they are validated by rank correlation with real-robot success over three to eight policies.; We introduce a decision-level audit.; We apply it to eight open-weight evaluator configurations on two real-robot benchmarks.; On RoboArena, we use double-blind human comparisons over 5,106 episodes of seven policies.; We release the code, the human reference, and a report-card script at https://github.com/dongdongbh/selection-regret.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
