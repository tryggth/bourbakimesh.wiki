# Cold-Start & Imitation Learning Bootstrapping

Neural self-play algorithms (like MuZero and AlphaZero) suffer from severe exploration plateaus when initialized tabula rasa on discrete formal logic arenas. BourbakiMesh resolves this cold-start bottleneck through an automated **First-Order Semantic Tableau Solver** that synthesizes ground-truth dialogue strategies for imitation learning pretraining.

---

## 1. Analytic Semantic Tableau Framework

The tableau solver operates by attempting to refute the negated goal $\mathcal{F}(\text{goal})$ using Smullyan-style signed tableau expansion rules:

### Expansion Rules

| Rule Type | Signed Formula | Expansions | Branching Factor |
| :--- | :---: | :---: | :---: |
| **$\alpha$ (Deterministic)** | $\mathcal{T}(A \land B)$ | $\mathcal{T}(A), \mathcal{T}(B)$ | 1 (Linear) |
| **$\alpha$ (Deterministic)** | $\mathcal{F}(A \lor B)$ | $\mathcal{F}(A), \mathcal{F}(B)$ | 1 (Linear) |
| **$\alpha$ (Deterministic)** | $\mathcal{F}(A \to B)$ | $\mathcal{T}(A), \mathcal{F}(B)$ | 1 (Linear) |
| **$\alpha$ (Deterministic)** | $\mathcal{T}(\neg A)$ | $\mathcal{F}(A)$ | 1 (Linear) |
| **$\beta$ (Branching)** | $\mathcal{T}(A \to B)$ | $\mathcal{F}(A) \mid \mathcal{T}(B)$ | 2 (Binary Split) |
| **$\beta$ (Branching)** | $\mathcal{T}(A \lor B)$ | $\mathcal{T}(A) \mid \mathcal{T}(B)$ | 2 (Binary Split) |
| **$\beta$ (Branching)** | $\mathcal{F}(A \land B)$ | $\mathcal{F}(A) \mid \mathcal{F}(B)$ | 2 (Binary Split) |

### Branch Contradiction Closure

A tableau branch is **closed** when it contains both $\mathcal{T}(P)$ and $\mathcal{F}(P)$ for some atomic proposition $P$. When every branch is closed, the formula is certified intuitionistically/classically valid.

---

## 2. Tableau-to-Dialogue Strategy Isomorphism

Closed semantic tableau branches map directly to winning Proponent strategies in Lorenzen dialogue games:

$$\text{Tableau Branch Closure } \mathcal{T}(P) \land \mathcal{F}(P) \iff \text{Axiom Discharge Move } (\text{Proponent Answer})$$

```mermaid
graph TD
    A["Root Goal: A → (B → A)"] --> B["Opponent Question: Attack h_1 : A"]
    B --> C["Opponent Question: Attack h_2 : B"]
    C --> D["Proponent Answer: Discharge h_1"]
    
    style D fill:#2ecc71,stroke:#27ae60,stroke-width:2px,color:#fff
```

The `TableauToDialogueTranspiler` translates the analytic tree into:
1. `StrategyTree`: Branched representation capturing all potential opponent challenges.
2. `PlayTrace`: Normalized linear dialogue sequence with strict Hyland-Ong view tracking and justification pointers.

---

## 3. Synthetic Seed Corpus & Replay Ingestion

The `SeedCorpusGenerator` synthesizes parameterized theorem families:
- **Identity:** $A \to A$
- **Weakening ($K$-combinator):** $A \to B \to A$
- **Modus Ponens:** $A \to (A \to B) \to B$
- **Conjunction Introduction:** $A \to B \to (A \land B)$
- **Syllogism / Transitivity:** $(A \to B) \to (B \to C) \to (A \to C)$
- **Distribution ($S$-combinator):** $(A \to B \to C) \to (A \to B) \to (A \to C)$

Generated trajectories are directly converted into training tuples $(s_t, \pi_t, v_t)$ and loaded into the `ReplayBuffer`, allowing neural policy/value networks to initialize with strong prior knowledge before self-play search begins.
