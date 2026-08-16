# BourbakiMesh Architectural Wiki

Welcome to the **BourbakiMesh** Technical Knowledge Base and Architectural Specification.

BourbakiMesh is an automated proof search and verification ecosystem that combines **game-semantic dialogue categories (Hyland-Ong / Lorenzen arenas)**, **Calculus of Inductive Constructions (CIC) proof-term extraction**, **Latent Monte Carlo Tree Search (MCTS) self-play dynamics**, and a **distributed peer-to-peer proof ledger**.

```mermaid
flowchart TD
    subgraph PythonML ["Python ML & Dynamics Subsystem (bourbakimesh)"]
        MCTS["Latent MCTS Self-Play Engine"]
        PolValNet["Polarity-Aware Policy/Value Network"]
        Dynamics["Dialogue Game Dynamics (Arena Graph)"]
        FastAPI["Worker Coordination REST / gRPC API"]
        MCTS --> Dynamics
        PolValNet --> MCTS
        FastAPI --> MCTS
    end

    subgraph RustCore ["Rust Core Subsystem (crates/)"]
        IR["crates/bourbaki-ir<br/>Arena Data Structures & Interaction Nets"]
        Kernel["crates/bourbaki-kernel<br/>CIC Translation & Term Extractor"]
        Mesh["crates/bourbaki-mesh<br/>P2P Worker Mesh & Distributed Ledger Client"]
        IR --> Kernel
        Kernel --> Mesh
    end

    subgraph LeanTarget ["Lean 4 Verification Target (lean_target/)"]
        Lake["Lake Harness & Mathlib Interface"]
        KernelCheck["CIC Kernel Validation"]
        Lake --> KernelCheck
    end

    PythonML -- "Dialogue Move Sequences" --> IR
    Kernel -- "Extracted CIC Proof Terms" --> LeanTarget
    Mesh -- "Consensus / Verified Blocks" --> DistributedLedger[("Bourbaki Proof Ledger")]
```

---

## 📚 Core Documentation Index

| Topic | Description | Link |
| :--- | :--- | :--- |
| **Game-Semantic IR** | Dialogue arenas, moves, polarities ($P$ vs $O$), justification pointers, and P-views | [[Game-Semantic-IR]] |
| **CIC Soundness & Extraction** | Translation from innocent winning strategies to sound CIC proof terms and Lean 4 validation | [[CIC-Soundness-and-Extraction]] |
| **Soundness Verification Architecture** | 3-Tiered soundness model: Runtime Gate, Mechanized Meta-Theory, and Adversarial Fuzzing | [[Soundness-Verification-Architecture]] |
| **Latent MCTS & Self-Play** | Dual policy/value neural search, polarity alternation, and trajectory generation | [[Latent-MCTS-and-Self-Play]] |
| **Distributed Mesh Protocol** | P2P proof ledger, Merkle DAG block attestations, and worker RPC specifications | [[BourbakiMesh-Distributed-Protocol]] |

---

## 🏛️ System Layers & Invariants

1. **Dialogue Game Proving**: Proving is structured as a two-player dialogue game where the Proponent ($P$) defends a mathematical assertion while the Opponent ($O$) plays adversarial attacks to expose fallacies or counterexamples.
2. **Deterministic Constructive Extraction**: A completed winning strategy for Proponent is deterministically compiled into a pure lambda-calculus proof term inhabiting a CIC type.
3. **Zero-Trust Verification**: Extracted proof terms are submitted to the reference Lean 4 kernel target without allowing `sorry` or unverified axiom extensions.
4. **Decentralized Scale**: Edge workers participate in a distributed mesh ledger, submitting cryptographic attestations for verified proofs.
