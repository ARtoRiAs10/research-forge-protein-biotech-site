# When the Population Prior Is the Ceiling: On the Recoverability of Individual Affective Differences in EEG-fNIRS Continuous Emotion Regression under Small-Cohort Data

- Paper: [2612.35404](https://arxiv.org/abs/2612.35404v1)
- Authors: Jiaxi Yuan, Mingyu Li, Wenjin Qin, Licong Liu
- Published: 2026-12-21 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

We study continuous valence-arousal regression from synchronized EEG and fNIRS, under an evaluation protocol that pairs a fixed set of stimulus videos with new subjects. This shared-stimulus setting makes a population stimulus prior - the per-video, per-second average reaction of the training cohort - an admissible and, we find, near-optimal predictor. We adopt a simple decomposition of the per-second label into a stimulus-shared component, a subject-specific component, and within-subject noise, and validate it empirically: a variance decomposition attributes 71%/46% of valence/arousal label variance to the shared stimulus (inter-subject correlation 0.84/0.67), while the systematic individual part is only 7-9%. We then ask whether the neural signal can recover that individual part. Framed as a ladder of increasingly expressive hypotheses - per-second residual, per-subject offset, per-subject affine calibration, and a deep multimodal graph-temporal model - none recovers it under leave-one-subject-out (LOSO) evaluation, and for arousal neural prediction is anti-predictive; against an oracle upper bound the recovered fraction is essentially zero. A learning curve over cohort size (N = 8 to 23) shows the failure does not diminish as subjects are added. Under this protocol and cohort size we observe evidence consistent with an apparent information limit - the calibration does not appear in the cross-subject-generalizable features we extract - rather than a mere shortage of data or model capacity, and we discuss the implications for evaluation and model design.

## Summary (pipeline, original wording)

_No summary generated._
