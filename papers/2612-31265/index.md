# Decentralized Agent Swarms: How Do Agents Communicate and Coordinate?

- Paper: [2612.31265](https://arxiv.org/abs/2612.31265v1)
- Authors: Haizhou Shi, Srijan Bansal, Zeyu Liu, Shrey Pandit, Yiran Zhao, Yang Li, Jiayu Wang, Shafiq Joty, Semih Yavuz
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #32 · Score: 0.2811
- Topics: Structure Prediction

## Abstract

Agent swarms promise to scale inference-time compute through parallel exploration, mutual verification, and cumulative collaboration. Yet it remains unclear when swarms outperform individual agents, and which design choices enable effective collaboration. We systematically disentangle communication, workspace, and integration mechanisms across swarms of up to eight coding agents, two frontier and two open-weight models, five benchmarks, and two harnesses. We find that increased parallel activity does not necessarily translate into cumulative progress. Agents concurrently verify peers' work in fewer than 9% of tasks and produce competing file versions in up to 77%, yet build on the winning version in at most 21% of cases. Swarm gains depend on task headroom beyond a single worker: eight workers improve Qwen3.8-27B by 32% on NL2RepoBench, compared with 19% for GLM-5.3-Flash, suggesting stronger workers leave less for peers. Transferring communication guidance from stronger models improves a weaker swarm's reward by about 27 pp, but offers limited and inconsistent benefits for stronger swarms. Surprisingly, swarm organization often matters more than communication richness: restricting frontier swarms to pull-request communication reduces average scores by less than 3%, whereas sharing a workspace can improve scores by up to 2x. Moreover, explicit ownership and stopping rules reduce token consumption by >33% while preserving performance. Together, these findings suggest that effective swarm scaling requires not merely more agents or richer communication, but organizational mechanisms that turn parallel effort into lasting, cumulative contributions.

## Summary (pipeline, original wording)

- **Problem:** Agent swarms promise to scale inference-time compute through parallel exploration, mutual verification, and cumulative collaboration.
- **Method:** Yet it remains unclear when swarms outperform individual agents, and which design choices enable effective collaboration.
- **Key result:** Yet it remains unclear when swarms outperform individual agents, and which design choices enable effective collaboration.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Yet it remains unclear when swarms outperform individual agents, and which design choices enable effective collaboration.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31265v1
- **Key numbers:**
  - 9 reported value (%) — Agents concurrently verify peers' work in fewer than 9% of tasks and produce competing file versions in up to 77%, yet build on the winning version in at most 21% of cases. (source: https://arxiv.org/abs/2612.31265v1)
  - 77 reported value (%) — Agents concurrently verify peers' work in fewer than 9% of tasks and produce competing file versions in up to 77%, yet build on the winning version in at most 21% of cases. (source: https://arxiv.org/abs/2612.31265v1)
  - 21 reported value (%) — Agents concurrently verify peers' work in fewer than 9% of tasks and produce competing file versions in up to 77%, yet build on the winning version in at most 21% of cases. (source: https://arxiv.org/abs/2612.31265v1)
  - 27 reported value (B) — Swarm gains depend on task headroom beyond a single worker: eight workers improve Qwen3.8-27B by 32% on NL2RepoBench, compared with 19% for GLM-5.3-Flash, suggesting stronger workers leave less for pe (source: https://arxiv.org/abs/2612.31265v1)
  - 32 reported value (%) — Swarm gains depend on task headroom beyond a single worker: eight workers improve Qwen3.8-27B by 32% on NL2RepoBench, compared with 19% for GLM-5.3-Flash, suggesting stronger workers leave less for pe (source: https://arxiv.org/abs/2612.31265v1)
  - 19 reported value (%) — Swarm gains depend on task headroom beyond a single worker: eight workers improve Qwen3.8-27B by 32% on NL2RepoBench, compared with 19% for GLM-5.3-Flash, suggesting stronger workers leave less for pe (source: https://arxiv.org/abs/2612.31265v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: design, benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: We systematically disentangle communication, workspace, and integration mechanisms across swarms of up to eight coding agents, two frontier and two open-weight models, five benchmarks, and two harnesses.; We find that increased parallel activity does not necessarily translate into cumulative progress.; Swarm gains depend on task headroom beyond a single worker: eight workers improve Qwen3.8-27B by 32% on NL2RepoBench, compared with 19% for GLM-5.3-Flash, suggesting stronger workers leave less for peers.; Transferring communication guidance from stronger models improves a weaker swarm's reward by about 27 pp, but offers limited and inconsistent benefits for stronger swarms.; Surprisingly, swarm organization often matters more than communication richness: restricting frontier swarms to pull-request communication reduces average scores by less than 3%, whereas sharing a workspace can improve s; Moreover, explicit ownership and stopping rules reduce token consumption by >33% while preserving performance.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
