# Game-Semantic Intermediate Representation (IR)

The **Bourbaki Intermediate Representation (`crates/bourbaki-ir`)** implements game-semantic dialogue arenas based on the foundational frameworks of **Lorenzen dialogue logic** and **Hyland-Ong / Nickau game semantics**.

---

## 1. Mathematical Foundations

### Arenas and Moves
An arena $\mathcal{A} = (M_A, \lambda_A, \vdash_A)$ consists of:
- A set of moves $M_A$.
- A labeling function $\lambda_A: M_A \to \{O, P\} \times \{Q, A\}$, classifying each move by player polarity (Opponent $O$ vs Proponent $P$) and question/answer kind ($Q$ vs $A$).
- An enabling relation $\vdash_A \subseteq (M_A \cup \{*\}) \times M_A$.

### Polarity and Move Kinds
Player polarity strictly dictates who can initiate or respond to a move:
- **Proponent ($P$)**: The proving agent defending the conjecture.
- **Opponent ($O$)**: The counter-example searcher or skeptic challenging assertions.

Moves are partitioned into:
- **Questions ($Q$)**: Requesting evidence, challenging premises, or demanding instances.
- **Answers ($A$)**: Providing witnesses, asserting deductions, or concluding goals.

```mermaid
stateDiagram-v2
    [*] --> OpponentTurn: Conjecture Stated
    OpponentTurn --> ProponentTurn: O plays Question or Challenge
    ProponentTurn --> OpponentTurn: P plays Answer or Counter-Question
    ProponentTurn --> ProponentWins: Valid Winning Strategy Extracted
    OpponentTurn --> ProponentFails: Counterexample / Refutation Found
```

---

## 2. Justification Pointers and Views

### Justification Pointers
In Hyland-Ong game semantics, every move $m_i$ ($i > 0$) played in a dialogue trace $s = m_0 m_1 \dots m_k$ carries a pointer to a previous move $m_j$ ($j < i$) such that $m_j \vdash_A m_i$.

### P-View and O-View
The **Proponent view (P-view)** $\ulcorner s \urcorner_P$ and **Opponent view (O-view)** $\llcorner s \lrcorner_O$ filter out irrelevant sub-debates:
- $\ulcorner \epsilon \urcorner = \epsilon$
- $\ulcorner s \cdot m \urcorner = \ulcorner s \urcorner \cdot m$ if $\lambda_A(m) = (P, \cdot)$
- $\ulcorner s \cdot m \urcorner = m$ if $m$ is an initial $O$-move
- $\ulcorner s \cdot m \cdot t \cdot n \urcorner = \ulcorner s \urcorner \cdot m \cdot n$ if $\lambda_A(n) = (O, \cdot)$ and $n$ points to $m$.

### Innocence and Well-Bracketing
- **Innocence**: A Proponent strategy $\sigma$ is *innocent* if its moves depend only on the current P-view:
  $$\sigma(s \cdot m) = \sigma(\ulcorner s \urcorner_P \cdot m)$$
- **Well-Bracketing**: An answer must always resolve the *most recent pending question* that has not yet been answered (last-question-first-answered stack discipline).

---

## 3. Rust Data Structures (`crates/bourbaki-ir`)

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub enum Polarity {
    Proponent,
    Opponent,
}

#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub enum MoveKind {
    Question { tag: String },
    Answer { content: String },
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct Move {
    pub id: Uuid,
    pub polarity: Polarity,
    pub kind: MoveKind,
    pub justification_index: Option<usize>,
}

#[derive(Debug, Clone, Default, PartialEq, Eq, Serialize, Deserialize)]
pub struct ArenaDialogue {
    moves: Vec<Move>,
    expected_polarity: Option<Polarity>,
}
```

---

## 4. Interaction Nets and Cut Elimination

Interaction nets provide the low-level asynchronous execution fabric for dialogue reduction. Every agent port connection represents a communicating cut between an Opponent question and a Proponent answer.

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash, Serialize, Deserialize)]
pub struct Port {
    pub agent_id: Uuid,
    pub port_index: usize,
}

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub struct NetAgent {
    pub id: Uuid,
    pub symbol: String,
    pub arity: usize,
}
```
