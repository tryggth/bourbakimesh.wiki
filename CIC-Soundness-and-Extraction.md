# CIC Soundness and Strategy Extraction

The **Calculus of Inductive Constructions (CIC)** serves as the rigorous typed target language for BourbakiMesh. The module `crates/bourbaki-kernel` is responsible for compiling innocent winning dialogue strategies into well-typed proof terms verifiable by Lean 4.

---

## 1. Minimal CIC Syntax & Representation

The kernel defines terms across inductive universes, function abstractions, applications, and inductive families:

$$\begin{aligned}
t, u & ::= \text{Sort}(s) \mid \text{Var}(i) \mid \text{Const}(c) \mid \lambda (x : T) . t \mid \Pi (x : T) . U \mid (t \; u) \mid \text{let } x : T := v \text{ in } t
\end{aligned}$$

```rust
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
pub enum Term {
    Sort(Sort),
    Var { index: usize, name: Option<String> },
    Const { name: String },
    Lambda {
        binder_name: String,
        binder_type: Box<Term>,
        body: Box<Term>,
    },
    Pi {
        binder_name: String,
        binder_type: Box<Term>,
        body: Box<Term>,
    },
    App {
        fun: Box<Term>,
        arg: Box<Term>,
    },
    Let {
        binder_name: String,
        binder_type: Box<Term>,
        value: Box<Term>,
        body: Box<Term>,
    },
}
```

---

## 2. Compilation Algorithm $\mathcal{E}(\sigma)$

The compilation function $\mathcal{E}$ maps an innocent winning strategy tree $\sigma$ to a CIC term:

```mermaid
flowchart TD
    Strategy["Innocent Winning Strategy σ"] --> CheckRoot{"Is Root Move P-Answer?"}
    CheckRoot -- Yes --> ConstOrWitness["Return Witness / Constant Term"]
    CheckRoot -- No --> FoldOpponent["Extract Opponent Attacks"]
    FoldOpponent --> LambdaBind["Bind Hypotheses as λ (h : Prop), body"]
    LambdaBind --> Recurse["Recursively Compile Sub-trees"]
    Recurse --> VerifiedTerm["Well-typed CIC Proof Term"]
```

### Extraction Rules
1. **Hypothesis Introductions (Implication / Pi types)**:
   When Opponent poses a challenge move $m_O = \text{Question}(h : A)$, this corresponds to introducing a local assumption $h : A$. The compiler wraps the continuation term in a lambda abstraction:
   $$\mathcal{E}(m_O \cdot \sigma') = \lambda (h : A) . \mathcal{E}(\sigma')$$
2. **Modus Ponens / Application**:
   When Proponent cites an available lemma $f : A \to B$ and satisfies the antecedent with witness $a : A$, the extracted term is:
   $$\mathcal{E}(m_P) = \text{App}(f, a)$$
3. **Inductive Elimination**:
   Branching $O$-moves over inductive constructors generate structural pattern-matching recursors (`rec_on`).

---

## 3. Lean 4 Kernel Harness (`lean_target/`)

Extracted proof terms are rendered into concrete Lean 4 syntax and checked against the native Lean kernel in `lean_target/`.

```lean
-- Verified proof terms emitted by BourbakiKernel
theorem extracted_identity (A : Prop) (h : A) : A :=
  h
```

### Zero-Trust Invariants
- **No Axioms**: The extraction pass prohibits admitting unverified axioms or `sorry` placeholders.
- **Constructive Validity**: Non-constructive moves (e.g. Law of Excluded Middle) require explicit double-negation translation or designated classical annotations.
