# Latent MCTS and Self-Play Dynamics

The machine learning layer in `src/bourbakimesh` conducts game-semantic proof exploration using a **Latent Monte Carlo Tree Search (MCTS)** architecture paired with deep neural networks for policy guidance and value estimation.

---

## 1. Zero-Sum Dialogue Formulation

The dialogue arena is formulated as a two-player zero-sum Markov game:
- **State $s \in \mathcal{S}$**: Dialogue arena state (sequence of justified moves and pending questions).
- **Action $a \in \mathcal{A}$**: A legal game move (attacking a hypothesis, answering a question, instantiating a quantifier).
- **Reward $r \in \{-1, +1\}$**: $+1$ if Proponent wins (sound proof term completed), $-1$ if Opponent succeeds (refutation or budget exhaustion).

---

## 2. Latent Neural Architecture

```mermaid
flowchart LR
    State["Arena Dialogue State s"] --> ReprNet["Representation Net: h_θ(s)"]
    ReprNet --> LatentState["Latent State z_0"]
    LatentState --> DynNet["Dynamics Net: g_θ(z_k, a_k)"]
    DynNet --> NextLatent["Next Latent State z_k+1"]
    LatentState --> PredNet["Prediction Net: f_θ(z)"]
    PredNet --> Policy["Policy Prior p(a)"]
    PredNet --> Value["Value Estimate v"]
```

### Components
1. **Representation Network $h_\theta(s) \to z_0$**:
   Encodes the graph of dialogue moves and justification pointers into a compact latent vector $z_0 \in \mathbb{R}^d$.
2. **Dynamics Network $g_\theta(z_k, a_k) \to (r_{k+1}, z_{k+1})$**:
   Predicts the transition in latent space without expensive symbolic step evaluation during tree rollouts.
3. **Prediction Network $f_\theta(z) \to (p, v)$**:
   Outputs the prior move distribution $p(a)$ and estimated game-theoretic value $v \in [-1, 1]$.

---

## 3. Polarity-Aware PUCT Selection

During MCTS tree traversal, child actions are selected using the Polynomial Upper Confidence Trees (PUCT) formula:

$$a^* = \arg\max_a \left[ Q(s, a) + c_{\text{puct}} \cdot P(s, a) \cdot \frac{\sqrt{N(s)}}{1 + N(s, a)} \right]$$

Where:
- $Q(s, a) = \frac{W(s, a)}{N(s, a)}$ is the empirical mean action value.
- $P(s, a)$ is the prior probability emitted by the policy head.
- $N(s)$ is the total visit count of the parent node.
- $N(s, a)$ is the visit count of action $a$.

### Polarity Value Inversion
Because player perspective alternates on each dialogue turn:
$$v_{\text{parent}} = -v_{\text{child}}$$
This guarantees that each player maximizes their own payoff under minimax game-theoretic conditions.

---

## 4. Multi-Generation Self-Play Pipeline

1. **Self-Play Trajectory Generation**:
   Workers play thousands of games across synthetic and benchmark theorems, recording $(s_t, \pi_t, z_t)$.
2. **Loss Optimization**:
   $$\mathcal{L}(\theta) = \sum_t \left( (v_t - z_t)^2 - \pi_t^\top \log p_t + \lambda \|\theta\|^2 \right)$$
3. **Model Promotion**:
   Newly trained neural weights are evaluated against earlier checkpoints via tournament play before deployment across the worker mesh.
