# Inter-Process Communication (IPC) & Edge Worker Bridge

The **BourbakiMesh IPC Bridge** establishes a high-throughput, non-blocking asynchronous communication channel between the Rust core coordinator (`crates/bourbaki-mesh`) and the Python PyTorch Latent MCTS neural search workers (`src/bourbakimesh`).

---

## 1. Dual Transport Architecture

The Rust IPC server (`MeshIpcServer`) supports both Unix Domain Sockets (UDS) for low-latency local execution and TCP loopback for containerized distributed worker nodes:

- **Local Transport (UDS):** `/tmp/bourbaki-mesh.sock` (Zero-copy IPC, sub-millisecond dispatch)
- **Network Transport (TCP):** `127.0.0.1:50051` (Configurable endpoint for multi-process worker clusters)

```mermaid
sequenceDiagram
    participant Worker as Python AsyncMeshClient
    participant Server as Rust MeshIpcServer
    participant Coord as MeshCoordinator (Mutex)
    participant Kernel as Lean 4 Kernel Gate

    Worker->>Server: Heartbeat { worker_id: "worker-1" }
    Server->>Worker: Acknowledged

    Worker->>Server: ClaimTask { task_id, goal_statement: "A -> A" }
    Server->>Coord: Claim / Dispatch Goal
    Coord-->>Server: TaskAssigned
    Server->>Worker: TaskAssigned { task_id, goal_statement }

    Note over Worker: Latent MCTS Search Loop<br/>(MuZero h_θ, g_θ, f_θ Rollouts)

    Worker->>Server: SubmitProof { task_id, strategy: StrategyTree }
    Server->>Coord: Process Candidate Strategy
    Coord->>Kernel: StrategyExtractor -> CICTerm -> lake env lean
    Kernel-->>Coord: 0 Errors (Certified)
    Coord->>Coord: ProofLedger.insert_block(ProofBlock)
    Coord-->>Server: ProofAccepted { task_id, block_id }
    Server->>Worker: ProofAccepted { task_id, block_id }
```

---

## 2. Framed JSON-RPC Wire Protocol

Messages are exchanged as newline-delimited (`\n`) JSON strings conforming to the Rust `WorkerCommand` and `WorkerResponse` algebraic data types.

### Commands (`WorkerCommand`)

1. **`Heartbeat`**:
   ```json
   { "Heartbeat": { "worker_id": "worker-gpu-0" } }
   ```
2. **`ClaimTask`**:
   ```json
   { "ClaimTask": { "task_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d", "goal_statement": "A -> (B -> A)", "max_simulations": 500 } }
   ```
3. **`SubmitProof`**:
   ```json
   { "SubmitProof": { "task_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d", "strategy": { "root": { ... } } } }
   ```
4. **`SubmitRefutation`**:
   ```json
   { "SubmitRefutation": { "task_id": "9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d", "counter_trace": { "moves": [ ... ] } } }
   ```

### Responses (`WorkerResponse`)

1. **`Acknowledged`**: Liveness confirmation.
2. **`TaskAssigned`**: Returns assigned `task_id` and `goal_statement`.
3. **`ProofAccepted`**: Emits SHA-256 content-addressed `block_id` committed to the DAG ledger.
4. **`ProofRejected`**: Returns rejection diagnostic from Lean 4 kernel or invariant verifier.

---

## 3. Python Async Client API (`AsyncMeshClient`)

```python
import asyncio
from bourbakimesh.ipc_client import AsyncMeshClient

async def run_worker():
    client = AsyncMeshClient()
    await client.connect_tcp("127.0.0.1", 50051)

    # 1. Heartbeat
    await client.heartbeat("python-worker-1")

    # 2. Claim open subgame
    task = await client.claim_task(task_id="...", goal_statement="A -> A")

    # 3. Submit extracted strategy
    response = await client.submit_proof(task_id="...", strategy={...})
    print(f"Proof status: {response}")

    await client.close()

asyncio.run(run_worker())
```
