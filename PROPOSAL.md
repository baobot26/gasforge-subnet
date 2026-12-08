# GasForge — Decentralized EVM Gas Optimization & Verification Subnet

> **2026 Bittensor Global Hackathon — Checkpoint #1: Project Proposal**  
> **Selected Track:** Track 1 — Build a Subnet  
> **Date:** December 8, 2026

---

## 1. Executive Summary

- **Project Name:** **GasForge**
- **Selected Track:** `Build a Subnet`
- **One-Line Summary:** A Bittensor subnet that turns Solidity/EVM gas optimization into a verifiable digital commodity—miners compete with LLM agents, compiler heuristics, and Yul rewrites while validators score submissions deterministically via sandboxed Foundry differential fuzzing and gas metering.

---

## 2. Problem & Proposed Solution

### The Problem
Smart contract gas efficiency directly governs user transaction costs, protocol competitiveness, and L1/L2 blockspace utilization across Ethereum, L2 rollups, and **Subtensor EVM** itself. Yet gas optimization today remains broken:
1. **Static compilers (`solc --via-ir`, `--optimize`) hit a hard ceiling:** They cannot perform high-level algorithmic refactors—such as storage slot packing, bitmap conversions, custom error packing, transient storage (`TSTORE`/`TLOAD`), branchless arithmetic, or surgical inline Yul—without human expertise.
2. **Manual gas-golfing audits are slow and expensive:** Elite Solidity optimizers charge $10k–$50k+ per codebase, and optimizations frequently regress on every pull request.
3. **Raw LLM rewrites are untrustworthy:** Standalone LLMs hallucinate subtly broken invariants, silently alter revert semantics, or overfit to toy unit tests.

### Proposed Solution
**GasForge** creates an open, permissionless marketplace on Bittensor where independent miners continuously compete to produce **provably behavior-equivalent, lower-gas Solidity/EVM contracts**, and validators enforce strict, zero-trust, **100% deterministic CPU verification**.

Every optimization round produces two verifiable outputs:
1. **Optimized Source & Bytecode:** Strictly ABI-compatible Solidity/Yul code.
2. **Deterministic Verification Proof:** Passing result across public tests, validator-private hidden invariants, differential fuzzing against the baseline contract, and exact EVM gas delta reports (`runtime_gas` + `deploy_gas`).

### Differentiation in the Bittensor Ecosystem
- **Complementary to Bitsec (SN60):** Bitsec focuses on *vulnerability discovery* (broad security auditing). GasForge focuses on *provably equivalent execution efficiency* with objective, numeric EVM gas metering—no subjective LLM-as-a-judge needed.
- **Native Value to Subtensor EVM:** Because Subtensor includes an EVM compatibility layer, GasForge optimizes smart contracts not only for Ethereum/Base/Arbitrum protocols, but also for builders deploying directly on Bittensor's own EVM.

---

## 3. Technical Architecture

GasForge separates untrusted optimization search (Miners) from deterministic, isolated execution (Validators) and exposes live network telemetry through a web dashboard.

```mermaid
flowchart LR
    subgraph Demand["Organic & Synthetic Demand"]
        Client["DeFi Protocols / GitHub PR Bot / API"]
        Gen["Parametric Challenge Mutator"]
    end

    subgraph Validator["GasForge Validator Node (CPU)"]
        Sched["Task Scheduler & AST Obfuscator"]
        Sandbox["Sandboxed Foundry Verifier (Docker)"]
        Scorer["Pareto Scorer + Anti-Copy Engine"]
        CR["Commit-Reveal Weights (CR3)"]
    end

    subgraph Miners["Competing Bittensor Miners"]
        M1["Miner A: LLM + Foundry Loop"]
        M2["Miner B: Yul / AST Heuristics"]
        M3["Miner C: Hybrid RL / Solver"]
    end

    subgraph Chain["Bittensor Testnet / Subtensor"]
        Sub["Subtensor (Testnet NetUID + Yuma Consensus)"]
        Dash["Live Telemetry Web Dashboard"]
    end

    Client --> Sched
    Gen --> Sched
    Sched -->|"GasOptSynapse (Contract + Public Tests)"| M1 & M2 & M3
    M1 & M2 & M3 -->|"Candidate Solidity + Metadata"| Sandbox
    Sandbox -->|"Pass/Fail + Runtime & Deploy Gas"| Scorer
    Scorer --> CR
    CR -->|"Timelocked Weights"| Sub
    Sub --> Dash
    Scorer --> Dash
```

### Core Components

1. **Parametric Challenge Generator & AST Mutator (Validator):**
   - Draws from a curated corpus of real-world DeFi primitives (ERC-20/4626 vaults, AMM math, Merkle distributors, staking/vesting, orderbooks, Subtensor EVM vaults) plus organic API submissions.
   - Applies semantics-preserving AST mutations (identifier alpha-renaming, constant randomization, dead-pattern injection, structural permutations) before dispatching challenges so miners cannot memorize or look up cached benchmarks.

2. **Isolated Foundry Verification Sandbox (Validator):**
   - Executes each candidate inside an ephemeral, network-disabled Docker container running pinned `solc` + Foundry (`forge test --gas-report`).
   - Enforces a **Three-Layer Verification Gate**:
     - **Gate 1 — ABI & Safety Lock:** Exact external ABI hash match against baseline + static AST/bytecode check blocking unauthorized `selfdestruct`, hidden `delegatecall`, or Foundry cheatcode smuggling.
     - **Gate 2 — Public + Private Hidden Test Suite:** Candidate must pass 100% of public unit tests AND validator-private hidden edge-case/invariant tests (never sent to miners).
     - **Gate 3 — Differential Fuzzing:** Validator executes randomized call sequences against both `Baseline` and `Candidate` in parallel, asserting identical return values, emitted events, revert selectors, and observable state transitions.

3. **Miner Reference Stack (Pluggable Strategy):**
   - Ships with an open-source baseline miner combining deterministic Solidity AST rules (storage packing, `unchecked` loop counters, `calldata` vs `memory`, custom errors, immutable caching) and an optional LLM-in-the-loop iterative Foundry optimizer.
   - Any external miner can plug in proprietary fine-tuned models, evolutionary search, or custom Yul passes without protocol changes.

4. **Live Telemetry & Verification Dashboard (Web UI):**
   - Next.js / TypeScript dashboard reading live Subtensor Testnet state (`metagraph`, weights, incentive, emissions) alongside validator epoch logs to display per-epoch gas reduction curves, miner leaderboards, side-by-side diffs, and verifiable Foundry gas reports.

---

## 4. Bittensor Integration Plan & Incentive Mechanism Design

### Protocol Layer (`GasOptSynapse`)
Built on the official `bittensor` Python SDK (`bt.Synapse`, `Axon`, `Dendrite`, `Subtensor`):
- **Validator → Miner payload:** `challenge_id`, `solc_version`, `baseline_source`, `public_test_suite`, `abi_hash`, `timeout_sec`, `runtime_weight` (default `0.8`), `deploy_weight` (default `0.2`).
- **Miner → Validator payload:** `optimized_source`, `compiler_settings`, `optimization_summary`, `self_reported_gas`.
- **On-chain Sync:** Validators fetch active peers from `metagraph`, query via `Dendrite`, compute normalized weights via moving average + softmax, and submit weights using Bittensor **Commit-Reveal (CR3)** timelock encryption.

### Mathematical Scoring Function
Let $G^{\text{rt}}_0, G^{\text{dep}}_0$ be the baseline runtime and deployment gas measured by the validator in the pinned Foundry sandbox, and $G^{\text{rt}}_i, G^{\text{dep}}_i$ be miner $i$'s verified gas.

1. **Binary Correctness Gate:** If miner $i$ fails compilation, ABI lock, safety check, hidden tests, or differential fuzzing, $R_i = 0$.
2. **Composite Gas Reduction Ratio:**
   $$\Delta_i = \max\!\left(0,\; w_{\text{rt}} \cdot \frac{G^{\text{rt}}_0 - G^{\text{rt}}_i}{G^{\text{rt}}_0} + w_{\text{dep}} \cdot \frac{G^{\text{dep}}_0 - G^{\text{dep}}_i}{G^{\text{dep}}_0}\right)$$
   *(Default $w_{\text{rt}} = 0.80,\; w_{\text{dep}} = 0.20$ prevents miners from gaming runtime gas by bloating deployment bytecode toward the 24 KB EIP-170 limit.)*
3. **Convex Pareto Reward Curve:**
   $$S_i = (\Delta_i)^p \quad (p = 2.0)$$
   Steep convexity ensures meaningful architectural optimizations (e.g., `-25%` gas) dominate trivial compiler-flag tweaks (`-1%` gas) by `625x`, raising the economic barrier against low-effort Sybil spam.
4. **Epoch Weight Normalization:** Raw scores are aggregated over a rolling window (EMA) across challenges and mapped to final weights via temperature-scaled softmax before submitting to Subtensor Yuma Consensus.

### Adversarial & Anti-Gaming Defenses

| Threat Vector | GasForge Defense |
|---|---|
| **Test-suite overfitting / cheating** | Validator-private hidden invariants + differential fuzzing comparing baseline vs. candidate across randomized call sequences. Any behavioral divergence scores `0`. |
| **Dataset caching / memorization** | Semantics-preserving AST mutation (alpha-renaming, parametric constants, dead-code injection) + organic client jobs ensure every challenge is unique. |
| **Miner copycat & Sybil farming** | Normalized runtime bytecode hashing (`keccak256(strip_metadata(bytecode))`) + AST similarity clustering: when multiple miners submit identical/near-identical bytecode, **only the earliest valid submission** receives credit; duplicates receive `0`. |
| **Bytecode bloat gaming** | Composite objective penalizes deployment gas (`20%` weight) and enforces strict EIP-170 (`≤ 24,576 bytes`) compliance. |
| **Validator weight-copying** | Subtensor **Commit-Reveal Weights (CR3)** enabled on subnet hyperparameters; deterministic reproducible verification bundles allow auditing validator honesty. |
| **Sandbox escape / DoS** | Ephemeral `--network=none` Docker containers with strict CPU/RAM/timeout caps and Foundry gas-limit ceilings. |

### Suitability for Bittensor, Sustainability & Go-To-Market (dTAO Ready)
- **Why Bittensor:** Finding globally optimal EVM transformations is an unbounded search problem where diverse, competing miner strategies (open-weight LLMs, reinforcement learning, symbolic Yul optimizers, SMT solvers) continually push the Pareto frontier beyond any centralized static tool.
- **Commercial Sustainability Beyond Emissions:**
  - **GitHub PR Bot & CI API:** Web3 teams connect their repo and pay per-PR or via subscription (USDC / Alpha burn-and-buyback) to automatically receive verified gas-optimization PRs backed by Foundry differential proofs.
  - **Protocol Optimization Bounties:** High-TVL DeFi protocols submit hot-path contracts as organic challenges routed to the live subnet.
  - Under **Dynamic TAO (dTAO)**, organic revenue buys back / stakes subnet Alpha, creating sustainable non-emission demand for miners and validators.

### Bittensor Testnet Deployment Plan
1. Provision owner, validator, and multiple distinct miner wallets (`btcli wallet create --network test`).
2. Fund owner & participant wallets with Testnet TAO (requested early via Federation/Bittensor community channels), verify dynamic `btcli subnet burn-cost --network test`, register subnet via `btcli subnet create --network test`, activate with `btcli subnet start --network test`, and publish the live **Testnet NetUID**.
3. Run 1 Validator + 3 heterogeneous Miners (Baseline AST Miner, Aggressive Yul/LLM Miner, and Adversarial/Control Miner) live on Testnet to demonstrate convergence, anti-copycat filtering, and on-chain weight updates.

---

## 5. Initial Roadmap (Dec 8, 2026 – Jan 12, 2027)

| Phase | Dates (UTC+7) | Key Milestones & Deliverables |
|---|---|---|
| **Checkpoint #1** | `Dec 8 – Dec 9` | Finalize architecture, incentive math, and proposal submission; request Testnet TAO and prepare local dev environment. |
| **Sprint 1 — Core Engine & Localnet** | `Dec 10 – Dec 16` | Implement `GasOptSynapse`, Foundry Docker verification sandbox (3-layer gate + differential fuzzing), AST challenge mutator, and Pareto anti-copy scorer. Verify end-to-end on `subtensor-localnet`. |
| **Checkpoint #2 — Working Prototype** | `Dec 17 – Dec 22` | Implement 2–3 distinct miner strategies (AST optimizer + LLM/Foundry loop + adversarial test miner), deploy initial subnet to **Bittensor Testnet**, publish open-source GitHub repo + First Draft Demo Video (`due Dec 22 22:59 UTC+7`). |
| **Holiday Buffer** | `Dec 23 – Jan 3` | Optional soak testing on Testnet, expand DeFi challenge benchmark suite (10+ real contract patterns). |
| **Sprint 2 — Hardening & Dashboard** | `Jan 4 – Jan 9` | Run adversarial stress tests (Sybil, copycat, test-cheating, bytecode bloat) with reproducible benchmark report; build Live Telemetry Web Dashboard reading Testnet metagraph & epoch gas-savings history; wire GitHub PR Bot / API demo. |
| **Final Submission** | `Jan 10 – Jan 12` | Finalize README, setup scripts, GTM pitch deck, record polished end-to-end Demo & Pitch Video, verify live **Testnet NetUID**, and submit on HackQuest (`due Jan 12 22:59 UTC+7`). |

### Post-Hackathon / Bitstarter Mainnet Path
- Expand verification layer with formal equivalence checking (`halmos` / SMT symbolic execution) alongside Foundry fuzzing.
- Onboard pilot DeFi protocols via the automated GitHub Gas-Optimization PR App to generate organic fee flow before Mainnet dTAO launch.
