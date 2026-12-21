# IoTAuth: A Secure and Scalable Framework for Decentralized IoT Authentication

- Paper: [2612.31308](https://arxiv.org/abs/2612.31308v1)
- Authors: Swagatika Sahoo, Hamidreza Fereidouni, Abdelhakim Senhaji Hafid
- Published: 2026-12-18 · Venue: unknown
- Citations: 0 (0 influential)
- Rank: #33 · Score: 0.2806
- Topics: Structure Prediction

## Abstract

The rapid growth of Internet of Things (IoT) devices calls for authentication that is private, scalable and decentralized at the same time. Current frameworks often rely on centralized trust, disclose user data, or incur high computation and communication overhead. This paper proposes IoTAuth, a blockchain-enabled federated authentication framework for IoT systems. IoTAuth integrates four mechanisms. (1) Cheon-Kim-Kim-Song (CKKS) homomorphic encryption evaluates behavioral features on ciphertexts only. The access decision is derived through masked threshold decryption, so no single party holds the decryption key. (2) A two-phase validator election based on a Verifiable Random Function and on merit makes committee selection unpredictable and rotates membership. (3) The committee re-executes batched encrypted evaluation and federated training and certifies each batch with one aggregate Boneh-Lynn-Shacham (BLS) signature. On-chain slashing penalizes provable faults. (4) World Wide Web Consortium (W3C) Decentralized Identifiers and Verifiable Credentials remove the certificate authority (CA) from the runtime authentication path, while enrollment stays anchored in the CA. We analyze security under the Dolev-Yao adversary model, covering Sybil attacks, replay attacks and model poisoning within the stated scope of each defense. On 10 subjects of the CMU Keystroke Dynamics Benchmark Dataset, encrypted federated training matches centralized training (91.94% versus 91.84%) and reaches a verification equal error rate of 11.2%. Hyperledger Caliper measures 36.2 to 42.5 transactions per second per sidechain for request submission. Encrypted evaluation takes 1.97 s per request on two virtual CPUs and is the main throughput limit, while BLS signing, verification and threshold decryption add only milliseconds.

## Summary (pipeline, original wording)

- **Problem:** The rapid growth of Internet of Things (IoT) devices calls for authentication that is private, scalable and decentralized at the same time.
- **Method:** This paper proposes IoTAuth, a blockchain-enabled federated authentication framework for IoT systems.
- **Key result:** (1) Cheon-Kim-Kim-Song (CKKS) homomorphic encryption evaluates behavioral features on ciphertexts only.
- **Claimed novelty:** Novelty is not explicitly claimed in the abstract.
- **Confidence:** 0.908
- **Unsupported claims flagged:** claimed_novelty: little lexical support in abstract
- **Assumptions:** Not explicitly stated in the abstract.
- **Limitations:** Not explicitly stated in the abstract.
- **Datasets:** none
- **Equations (LaTeX):** none
- **Source:** https://arxiv.org/abs/2612.31308v1
- **Key numbers:**
  - 10 reported value — On 10 subjects of the CMU Keystroke Dynamics Benchmark Dataset, encrypted federated training matches centralized training (91.94% versus 91.84%) and reaches a verification equal error rate of 11.2%. (source: https://arxiv.org/abs/2612.31308v1)
  - 91.94 reported value (%) — On 10 subjects of the CMU Keystroke Dynamics Benchmark Dataset, encrypted federated training matches centralized training (91.94% versus 91.84%) and reaches a verification equal error rate of 11.2%. (source: https://arxiv.org/abs/2612.31308v1)
  - 91.84 reported value (%) — On 10 subjects of the CMU Keystroke Dynamics Benchmark Dataset, encrypted federated training matches centralized training (91.94% versus 91.84%) and reaches a verification equal error rate of 11.2%. (source: https://arxiv.org/abs/2612.31308v1)
  - 11.2 reported value (%) — On 10 subjects of the CMU Keystroke Dynamics Benchmark Dataset, encrypted federated training matches centralized training (91.94% versus 91.84%) and reaches a verification equal error rate of 11.2%. (source: https://arxiv.org/abs/2612.31308v1)
  - 36.2 reported value — Hyperledger Caliper measures 36.2 to 42.5 transactions per second per sidechain for request submission. (source: https://arxiv.org/abs/2612.31308v1)
  - 42.5 reported value — Hyperledger Caliper measures 36.2 to 42.5 transactions per second per sidechain for request submission. (source: https://arxiv.org/abs/2612.31308v1)

## Buildability

- Method family: None
- Reproducibility difficulty: 4/5 — baseline: method requires re-implementation from the abstract; +1: no code link found
- Application potential: 3/5 — baseline: potential for adaptation is plausible but unverified; +1: practical cues: benchmark
- Compute: CPU-sufficient prototype; original compute not fully specified in the abstract.
- Algorithm steps: The rapid growth of Internet of Things (IoT) devices calls for authentication that is private, scalable and decentralized at the same time.; This paper proposes IoTAuth, a blockchain-enabled federated authentication framework for IoT systems.; (4) World Wide Web Consortium (W3C) Decentralized Identifiers and Verifiable Credentials remove the certificate authority (CA) from the runtime authentication path, while enrollment stays anchored in the CA.; We analyze security under the Dolev-Yao adversary model, covering Sybil attacks, replay attacks and model poisoning within the stated scope of each defense.
- Inputs: paper abstract and metadata
- Outputs: measured properties / benchmark results; REPRODUCTION_REPORT.md
