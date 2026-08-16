# CIC Soundness and Strategy Extraction

The **Calculus of Inductive Constructions (CIC)** serves as the rigorous, foundational typed target language for BourbakiMesh. The module `crates/bourbaki-kernel` compiles innocent winning dialogue strategies into well-typed proof terms that are independently verified by the reference Lean 4 kernel in `lean_target/`.

---

## 1. Mathematical Foundations & Core Soundness Theorem

### Formal CIC Syntax
Terms in the Calculus of Inductive Constructions are inductively defined over universe hierarchies $\mathcal{S} \in \{\text{Prop}, \text{Type}_u\}$, de Bruijn / named variables, constants, dependent products ($\Pi$), function abstractions ($\lambda$), applications ($\text{App}$), local bindings ($\text{Let}$), and inductive datatype constructors/eliminators:

$$\begin{aligned}
t, u & ::= \text{Sort}(s) \mid \text{Var}(i) \mid \text{Const}(c) \mid \lambda (x : T) . t \mid \Pi (x : T) . U \mid (t \; u) \mid \text{let } x : T := v \text{ in } t \mid \text{match } t \text{ with } \vec{C_i}
\end{aligned}$$

### Core Soundness Theorem
Let $\mathcal{A}(A)$ be the dialogue arena corresponding to proposition $A$ under logical context $\Gamma$, and let $\mathcal{W}_P(\mathcal{A}(A))$ denote the set of innocent, well-bracketed winning strategies for the Proponent ($P$).

$$\sigma \in \mathcal{W}_P(\mathcal{A}(A)) \implies \exists t \in \text{Term}_{\text{CIC}} \text{ such that } \Gamma \vdash t : A$$

**Theorem Statement**: For any constructive dialogue arena $\mathcal{A}(A)$, if Proponent possesses an innocent, well-bracketed winning strategy $\sigma$, then the recursive extraction compiler $\mathcal{E}(\sigma)$ deterministically generates a closed proof term $t = \mathcal{E}(\sigma)$ that is type-correct in CIC under environment $\Gamma$, establishing that $A$ is true.

---

## 2. The Four Fundamental Soundness Invariants

To guarantee that game-semantic strategies map faithfully to constructive intuitionistic proof terms without logical inconsistencies or side effects, every strategy $\sigma$ must satisfy four invariants:

```mermaid
flowchart TD
    subgraph Invariants ["The 4 Soundness Invariants"]
        I1["1. Innocence<br/>P-view determinism: functional purity"]
        I2["2. Well-Bracketing<br/>Stack discipline: no control operators"]
        I3["3. Guarded Elimination<br/>Well-founded structural recursion"]
        I4["4. Equivalence Commutation<br/>E(σ ⊙ τ) ≡ E(σ) E(τ)"]
    end

    Invariants --> Compiler["Deterministic Extraction Compiler E(σ)"]
    Compiler --> ProofTerm["Sound CIC Proof Term (t : A)"]
```

### Invariant 1: Innocence (P-View Determinism)
$$\ulcorner s_1 \urcorner_P = \ulcorner s_2 \urcorner_P \implies \sigma(s_1) = \sigma(s_2)$$
A strategy $\sigma$ is *innocent* if Proponent's moves depend strictly on the current Proponent view (P-view) $\ulcorner s \urcorner_P$ rather than the full historical dialogue play trace. This enforces functional purity and lexical scoping, ensuring that extracted terms contain no hidden state or uncaptured dynamic variables.

### Invariant 2: Well-Bracketing (Stack-Disciplined Control)
An answer move $a \in M_A$ must always resolve the *most recently posed unanswered question* in the dialogue trace. Well-bracketing forbids non-local jumps, coroutines, and control operators (such as Scheme's `call/cc` or Peirce's law $(((P \to Q) \to P) \to P)$), ensuring the extraction target remains purely intuitionistic and constructive.

### Invariant 3: Guarded Inductive Elimination
All recursive branches over inductive datatypes must be structurally descending and guarded by well-founded inductive measures on the recursor $\text{rec}_I$. This eliminates potential infinite descent, non-terminating loops ($\bot$), and unsound circular arguments.

### Invariant 4: Definitional Equivalence Commutation
$$\mathcal{E}(\sigma \odot \tau) \equiv_{\beta\iota} \mathcal{E}(\sigma)\,\mathcal{E}(\tau)$$
Game-semantic interaction net composition and dialogue cut-elimination $\sigma \odot \tau$ commutes with standard syntactic CIC reductions ($\beta$-reduction for function application and $\iota$-reduction for inductive pattern matching).

---

## 3. The 5-Part Strategy Extraction Algorithm $\mathcal{E}(\sigma)$

The compilation compiler $\mathcal{E}$ recursively traverses the tree of Proponent responses against all possible Opponent attacks, applying five structural rules:

```mermaid
flowchart TD
    Start["Strategy Tree Node σ"] --> Match{"Dialogue Node Type"}
    
    Match -->|P answers with hypothesis x| R1["Rule 1: Leaf / Hypothesis<br/>E = x"]
    Match -->|P awaits parameter x:A| R2["Rule 2: Π-Introduction<br/>E = λ (x : A) => E(σ_B)"]
    Match -->|P attacks lemma f with σ_A| R3["Rule 3: Modus Ponens / App<br/>E = let y := f E(σ_A) in E(σ_cont)"]
    Match -->|P provides witness w & σ_prop| R4["Rule 4: Σ-Introduction<br/>E = ⟨w, E(σ_prop)⟩"]
    Match -->|P branches on inductive v| R5["Rule 5: Inductive Elimination<br/>E = match v with (C_i x => E(σ_i))"]

    R1 --> Output["Constructed CIC AST Node"]
    R2 --> Output
    R3 --> Output
    R4 --> Output
    R5 --> Output
```

### Rule 1: Leaf / Hypothesis Assumption
$$\mathcal{E}(\text{P-Answer to O-Question } x) = x$$
When Proponent discharges a proof goal by referencing a previously introduced hypothesis, axiom, or bound variable $x$, the compiler emits the variable leaf $x$.

### Rule 2: Implication & $\Pi$-Introduction
$$\mathcal{E}(\text{P awaits } x : A \text{ then } \sigma_B) = \lambda (x : A) \Rightarrow \mathcal{E}(\sigma_B)$$
When proving a dependent product $\Pi (x : A), B(x)$ or implication $A \to B$, Opponent initiates the round by introducing hypothesis $x : A$. Proponent responds with sub-strategy $\sigma_B$. The compiler wraps the extracted body in a $\lambda$-binder.

### Rule 3: Application & Modus Ponens (Cut)
$$\mathcal{E}(\text{P attacks } f \text{ with } \sigma_A \text{ yielding } \sigma_{\text{cont}}) = \text{let } y := f\,\mathcal{E}(\sigma_A) \text{ in } \mathcal{E}(\sigma_{\text{cont}}[y])$$
When Proponent exploits a known implication or function $f : A \to B$ by attacking $f$ with argument proof $\sigma_A$, the result $y : B$ is bound via a local let-binding into the continuation strategy $\sigma_{\text{cont}}$.

### Rule 4: $\Sigma$-Introduction & Existential Witnesses
$$\mathcal{E}(\text{P provides witness } w \text{ and } \sigma_{\text{prop}}) = \langle w, \mathcal{E}(\sigma_{\text{prop}}) \rangle$$
When proving an existential quantifier $\exists (x : A), P(x)$ or dependent pair $\Sigma (x : A), P(x)$, Proponent supplies a constructive witness term $w : A$ followed by sub-strategy $\sigma_{\text{prop}}$ proving $P(w)$. The extractor emits a dependent constructor pair $\langle w, \mathcal{E}(\sigma_{\text{prop}}) \rangle$.

### Rule 5: Inductive Elimination & Pattern Matching
$$\mathcal{E}(\text{P matches on } v) = \text{match } v \text{ with } \left( C_i\,\vec{x} \Rightarrow \mathcal{E}(\sigma_i) \right)_{i=1}^k$$
When Opponent provides an element $v$ of an inductive family $I$, Proponent defends against every constructor case $C_i(\vec{x})$ with sub-strategy $\sigma_i$. The extractor generates a structural pattern-match / eliminator over all inductive branches.

---

## 4. Zero-Trust Verification Boundary

BourbakiMesh establishes a strict architectural separation between untrusted heuristic exploration and the trusted verification kernel:

```mermaid
flowchart LR
    subgraph UntrustedDomain ["Untrusted Domain (Heuristic Search)"]
        MCTS["Latent MCTS (Python/PyTorch)"]
        NeuralNet["Policy / Value Networks"]
        MCTS <--> NeuralNet
    end

    subgraph CompilerDomain ["Compilation & IR Layer (Rust)"]
        Arena["Arena Dialogue Play Trace"]
        Extractor["Strategy Extractor E(σ)"]
        Arena --> Extractor
    end

    subgraph TrustedKernel ["Zero-Trust Reference Kernel (Lean 4)"]
        Lake["Lake Harness (lean_target/)"]
        LeanKernel["Lean 4 CIC Type Checker"]
        Lake --> LeanKernel
    end

    MCTS -- "Emits Play Trace" --> Arena
    Extractor -- "Emits Formatted Lean 4 Code" --> Lake
```

### Verification Pipeline Invariants
1. **No External Axiom Injections**: Extracted Lean modules are prohibited from importing unverified axioms or utilizing `sorry` escapes.
2. **Deterministic Reproducibility**: Given the same strategy $\sigma$, $\mathcal{E}(\sigma)$ produces byte-for-byte identical CIC terms.
3. **Automated Lake Compilation**: CI executes `cd lean_target && lake build` to invoke the official Lean 4 kernel, certifying proof validity independently of the ML training loop.
