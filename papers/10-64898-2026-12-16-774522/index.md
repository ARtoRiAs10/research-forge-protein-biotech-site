# EthoPACER estimates the 3D scene state of interacting mice under physical constraints

- Paper: [10-64898-2026-12-16-774522](https://www.biorxiv.org/content/10.64898/2026.12.16.774522v2)
- Authors: Chen, K., Sun, K., Zou, J., Dai, F., Yao, Z., Li, Z., Huang, K.
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #0 · Score: 0.0000
- Topics: none

## Abstract

Quantifying social behavior helps characterize neural circuit function, psychiatric disease models and pharmacological responses. However, fine-grained measurements in freely moving groups require reconstructing each animal's 3D posture and maintaining its identity across frequent close contact and mutual occlusion. When animals huddle, cross or climb over one another, occlusion can cause markerless tracking systems to swap identities or misidentify body parts. Here we present EthoPACER, an online framework that estimates the 3D scene state from five synchronized camera views to track each animal's 3D pose and identity in a calibrated arena. Predicted 3D skeletons constrain cross-view keypoint association, and in five-mouse groups projected predictions also constrain view-level matching before final triangulation. Candidate 3D poses are scored by confidence-weighted reprojection error, motion continuity and agreement with individual body dimensions, while an interaction-aware filter downweights uncertain observations during close contact. Weak markers worn on each mouse provide intermittent, time-invariant identity cues. Across ten five-mouse clips, 2D tracking IDF1 reached 90.24%. Across six 3D test clips, mean 3D joint errors were 3.27 mm for two mice and 7.23 mm for five mice. On consumer-grade hardware, EthoPACER processed more than 30 synchronized five-view frames per second in both group sizes while continuously outputting individual 3D poses and identities, enabling quantitative phenotyping of naturalistic social behaviors and potentially supporting closed-loop neurobehavioral experiments.

## Summary (pipeline, original wording)

_No summary generated._
