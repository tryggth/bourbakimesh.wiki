# BourbakiMesh Distributed Protocol

The distributed subsystem in `crates/bourbaki-mesh` coordinates decentralized proof exploration, worker RPC communications, and tamper-evident proof ledger synchronization.

---

## 1. Content-Addressed Proof DAG

Proof discoveries and lemmas are organized into an immutable, content-addressed Directed Acyclic Graph (DAG):

```mermaid
flowchart TD
    subgraph BlockN ["Ledger Block N"]
        Att1["Proof Attestation: Theorem A<br/>Hash: 0xa1b2..."]
        Att2["Proof Attestation: Lemma B<br/>Hash: 0xc3d4..."]
    end

    subgraph BlockNPlus1 ["Ledger Block N+1"]
        Att3["Proof Attestation: Theorem C<br/>Dependencies: [A, B]<br/>Hash: 0xe5f6..."]
    end

    BlockNPlus1 -- "Previous Block Hash" --> BlockN
    Att3 -. "Cites" .-> Att1
    Att3 -. "Cites" .-> Att2
```

### Attestation Data Structure
```rust
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct ProofAttestation {
    pub attestation_id: Uuid,
    pub theorem_name: String,
    pub proof_hash: String,
    pub worker_id: Uuid,
    pub timestamp_ms: u64,
}
```

---

## 2. Worker RPC Protocol

Edge worker nodes communicate over asynchronous JSON-RPC/gRPC channels.

```rust
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub enum WorkerCommand {
    StartSearch {
        task_id: Uuid,
        theorem_statement: String,
        budget_seconds: u64,
    },
    VerifyDialogue {
        task_id: Uuid,
        dialogue: ArenaDialogue,
    },
    Ping,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub enum WorkerResponse {
    SearchCompleted {
        task_id: Uuid,
        success: bool,
        proof_term_json: Option<String>,
    },
    VerificationResult {
        task_id: Uuid,
        valid: bool,
        error_message: Option<String>,
    },
    Pong,
}
```

---

## 3. Decentralized Verification Workflow

1. **Task Dispatch**:
   A master scheduler or client node broadcasts a theorem proof request (`StartSearch`) to available edge workers.
2. **Local Proving & Dialogue Generation**:
   The worker runs latent MCTS self-play in Python/PyTorch, emitting an arena dialogue play trace.
3. **Rust Kernel Verification**:
   The local or peer worker verifies the dialogue using `bourbaki-kernel` and compiles it to a CIC proof term.
4. **Attestation Submission**:
   The worker hashes the verified proof and broadcasts an attestation to the BourbakiMesh ledger pool.
5. **Block Commitment**:
   Validator nodes bundle valid attestations into a ledger block, linking it into the global chain.
