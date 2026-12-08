# GasForge

**Decentralized EVM Gas Optimization & Verification Subnet on Bittensor**

> Built for the **2026 Bittensor Global Hackathon** — Track 1: *Build a Subnet*

[![Hackathon](https://img.shields.io/badge/HackQuest-2026%20Bittensor%20Global%20Hackathon-blue)](https://www.hackquest.io/hackathons/2026-Bittensor-Global-Hackathon)
[![Track](https://img.shields.io/badge/Track%201-Build%20a%20Subnet-brightgreen)](./PROPOSAL.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

---

## Overview

**GasForge** turns Solidity/EVM gas optimization into a verifiable digital commodity on Bittensor:

- **Miners** compete using LLM agents, Solidity AST passes, Yul rewrites, or evolutionary search to produce lower-gas smart contracts.
- **Validators** score candidates **100% deterministically on CPU** inside isolated Foundry Docker sandboxes using a **Three-Layer Verification Gate** (ABI & safety lock → public + private hidden tests → differential fuzzing against the baseline contract).
- **Anti-Gaming & Incentive Design:** Combines semantics-preserving AST challenge mutation (anti-caching), normalized runtime bytecode deduplication with first-commit priority (anti-copycat/Sybil), composite runtime + deployment gas scoring (`80/20`, convex Pareto curve $p=2$), and Bittensor **Commit-Reveal Weights (CR3)** (anti-weight-copying).
- **Subtensor EVM & Ecosystem Fit:** Complementary to Bitsec (SN60) security auditing, optimizing smart contracts for Ethereum, L2 rollups, and **Subtensor EVM** alike.

---

## Documentation

- **[Project Proposal (Checkpoint #1)](./PROPOSAL.md)** — Full technical architecture, `GasOptSynapse` protocol, mathematical scoring function, anti-gaming analysis, dTAO sustainability model, and roadmap.
- **[Workspace Tracker](./TRACKER.md)** — Hackathon milestones, deadlines, and progress checklist.
- **[Contest Reference](./CONTEST.md)** — Tracks, prize pool, judging rubrics, and Bittensor developer links.

---

## Architecture (High-Level)

```text
DeFi / Subtensor EVM Challenges (+ AST Mutator)
                    │
                    ▼
          GasForge Validator
     ┌──────────────┴──────────────┐
     │  GasOptSynapse (Dendrite)   │
     ▼                             ▼
 Competing Miners             Sandboxed Foundry Verifier
 (LLM / AST / Yul)            (ABI Lock + Hidden Tests + Diff Fuzz)
                                   │
                                   ▼
                     Pareto + Anti-Copy Scorer
                                   │
                                   ▼
                 Subtensor Testnet (CR3 + Yuma Consensus)
                                   │
                                   ▼
                      Live Telemetry Web Dashboard
```

---

## Repository Structure

```text
.
├── PROPOSAL.md                 # Checkpoint #1 Project Proposal (Architecture, Incentive Math, Roadmap)
├── README.md                   # Project overview (this file)
├── TRACKER.md                  # Internal milestone & deadline tracker
├── CONTEST.md                  # Hackathon rules, tracks, and rubrics
├── notes/                      # Track analysis & design notes
├── submissions/                # Checkpoint #1, #2, and Final Submission templates
└── src/                        # Subnet implementation (Validator, Miners, Foundry Sandbox, Dashboard)
```

---

## Roadmap

- [x] **Checkpoint #1 (Dec 9, 2026):** Project Proposal, mathematical incentive specification, and anti-gaming design ([`PROPOSAL.md`](./PROPOSAL.md)).
- [ ] **Checkpoint #2 (Dec 22, 2026):** Working Prototype — `GasOptSynapse`, Foundry Docker verification sandbox, AST challenge mutator, Pareto anti-copy scorer, reference miners, and initial Testnet deployment.
- [ ] **Final Submission (Jan 12, 2027):** Live **Bittensor Testnet NetUID**, adversarial red-team verification suite, Live Telemetry Web Dashboard, GitHub PR Bot demo, and full demo video & pitch.

---

## License

MIT — see [LICENSE](./LICENSE).
