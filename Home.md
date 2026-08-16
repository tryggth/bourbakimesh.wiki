# BourbakiMesh Architectural Wiki

Welcome to the **BourbakiMesh** Technical Knowledge Base and Architectural Specification.

BourbakiMesh is an automated proof search and verification ecosystem that combines **game-semantic dialogue categories (Hyland-Ong / Lorenzen arenas)**, **Calculus of Inductive Constructions (CIC) proof-term extraction**, **Latent Monte Carlo Tree Search (MCTS) self-play dynamics**, and a **distributed peer-to-peer proof ledger**.

```mermaid
flowchart TD
    subgraph PythonML ["Python ML & Dynamics Subsystem (bourbakimesh)"]
        MCTS["Latent MCTS Self-Play Engine"]
        MuZero["BourbakiMuZero (h_θ, g_θ, f_θ)"]
        Tableau["Semantic Tableau Seed Generator"]
        AsyncClient["AsyncMeshClient (TCP/UDS)"]
        Tableau --> MCTS
        MuZero --> MCTS
        MCTS --> AsyncClient
    end

    subgraph RustCore ["Rust Core Subsystem (crates/)"]
        IPC["crates/bourbaki-mesh<br/>MeshIpcServer & Coordinator"]
        IR["crates/bourbaki-ir<br/>Arena Data Structures & P-Views"]
        Kernel["crates/bourbaki-kernel<br/>CIC Translation & Strategy Extractor"]
        Ledger["ProofLedger & Content-Addressed DAG"]
        
        IPC --> IR
        IR --> Kernel
        Kernel --> Ledger
    end

    subgraph LeanTarget ["Lean 4 Verification Target (lean_target/)"]
        Lake["Lake Harness Bridge (lake env lean)"]
        KernelCheck["CIC Kernel Validation Gate"]
        MetaTheory["LeanTarget.MetaTheory (Soundness Proof)"]
        Lake --> KernelCheck
    end

    AsyncClient -- "Framed JSON-RPC" --> IPC
    Kernel -- "Extracted Lean 4 Terms" --> LeanTarget
```

---

## 📚 Core Documentation Index

| Topic | Description | Link |
| :--- | :--- | :--- |
| **Game-Semantic IR** | Dialogue arenas, moves, polarities ($P$ vs $O$), justification pointers, and P-views | [[Game-Semantic-IR]] |
| **CIC Soundness & Extraction** | Translation from innocent winning strategies to sound CIC proof terms and Lean 4 validation | [[CIC-Soundness-and-Extraction]] |
| **Soundness Verification Architecture** | 3-Tiered soundness model: Runtime Gate, Mechanized Meta-Theory, and Adversarial Fuzzing | [[Soundness-Verification-Architecture]] |
| **Latent MCTS & Self-Play** | Dual policy/value neural search, polarity alternation, and trajectory generation | [[Latent-MCTS-and-Self-Play]] |
| **Cold-Start & Imitation Bootstrapping** | Analytic semantic tableau solver, branch closure isomorphism, and replay buffer pretraining | [[Cold-Start-and-Imitation-Bootstrapping]] |
| **Distributed Mesh Protocol** | P2P proof ledger, Merkle DAG block attestations, and worker RPC specifications | [[BourbakiMesh-Distributed-Protocol]] |
| **IPC & Worker Bridge** | Tokio async UDS/TCP server, framed JSON-RPC wire format, and `AsyncMeshClient` | [[IPC-and-Worker-Bridge]] |
| **Performance & CSE Benchmarking** | Rust Criterion micro-benchmarks, neural latency profiling, and Compute Simulation Equivalent (CSE) | [[Performance-and-CSE-Benchmarking]] |

---

## 🏛️ System Layers & Invariants

1. **Dialogue Game Proving**: Proving is structured as a two-player dialogue game where the Proponent ($P$) defends a mathematical assertion while the Opponent ($O$) plays adversarial attacks to expose fallacies or counterexamples.
2. **Deterministic Constructive Extraction**: A completed winning strategy for Proponent is deterministically compiled into a pure lambda-calculus proof term inhabiting a CIC type.
3. **Zero-Trust Verification**: Extracted proof terms are submitted to the reference Lean 4 kernel target without allowing `sorry` or unverified axiom extensions.
4. **Decentralized Scale**: Edge workers participate in a distributed mesh ledger, submitting cryptographic attestations for verified proofs.
