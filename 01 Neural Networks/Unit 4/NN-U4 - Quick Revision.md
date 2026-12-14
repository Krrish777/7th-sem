---
type: "quick-revision"
subject: "Neural Networks"
unit: 4
syllabus_topics:
  - "Associative Memory Networks: Auto associative and Hetero associative memory and their architecture"
  - "Training (insertion) and testing (Retrieval) algorithm using Hebb rule and Outer Product rule"
  - "Storage capacity"
  - "Testing of associative memory for missing and mistaken data"
  - "Bidirectional Associative memory"
priority: "High"
past_paper_count: 0
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# NN Unit IV — Quick Revision: Associative Memory Networks

> [!warning] Sources
> **[outside prof's notes]** — Sivanandam & Deepa (ch. 4, associative memory networks), Kosko (1988, BAM), Fausett (storage capacity). Exam questions **[predicted, not from a paper]**. Numericals re-computed and checked.

Back to [[NN - Home]] · Previous: [[NN-U3 - Quick Revision]]

**Syllabus (word for word):** *"Associative Memory Networks: Auto associative and Hetro associative memory and their architecture, training (insertion) and testing (Retrieval) algorithm using Hebb rule and Outer Product rule. Storage capacity, testing of associative memory for missing and mistaken data, Bidirectional Associative memory."*

## Unit map
~~~
                    UNIT IV: Associative memory (recall by content)
                                      │
        ┌──────────────────┬──────────┴─────────┬────────────────────┐
        ▼                  ▼                    ▼                    ▼
  4.1 CONCEPT +       4.2 TRAINING +       4.3 CAPACITY +        4.4 BAM
  TYPES               TESTING              NOISY TESTING         (two-way recall)
  • content-          • Hebb rule          • orthogonality       • X ⇄ Y layers
    addressable       • outer product      • crosstalk           • W and Wᵀ
  • auto vs hetero    • W = Σ sᵀt          • missing (0) data    • energy
  • architectures     • y = f(xW)          • mistaken (flipped)  • example
~~~
Look at: one formula — **W = Σ sᵀ(p) t(p)** — runs the whole unit; auto, hetero and BAM differ only in what s and t are and which direction you recall.

---

## 4.1 Associative memory: concept, auto vs hetero, architecture

> [!note] Definition
> An **associative memory** is a neural network that stores a set of pattern pairs and, when given an input (possibly incomplete or noisy), **recalls the stored pattern associated with it by content**, not by address. It is a **content-addressable memory**: the weights store all patterns together (distributed), set in one shot by the Hebb / outer-product rule.

**Address-addressed vs content-addressable memory**

| | Computer memory (RAM) | Associative memory |
|---|---|---|
| Access by | Address (location number) | Content (part of the pattern) |
| Partial / wrong key | Fails or returns wrong data | Still recalls the nearest stored pattern |
| Storage | Each item at its own location | All items superimposed in one weight matrix |
| Damage | Lost item | Graceful degradation |
| Analogy | Page number of a book | Hearing two notes and recalling the whole song |

**Types**

| | Auto-associative | Hetero-associative |
|---|---|---|
| Stores | s : s (pattern with itself) | s : t (pattern with a different pattern) |
| Input/output size | same (n → n) | can differ (n → m) |
| Job | Clean up / complete a noisy pattern | Map one pattern to another (e.g. image → code) |
| Weight matrix | n × n, symmetric | n × m |
| Example | Recognise a smudged fingerprint as the stored one | Face → name |

> [!example] Draw this in the exam — architectures
~~~
   AUTO-ASSOCIATIVE (n → n)                HETERO-ASSOCIATIVE (n → m)
   x₁ ──┬──► Y₁                            x₁ ──┬──► Y₁
        ╲╱  (every input to                     ╲╱  (every input to
        ╱╲   every output, wᵢⱼ)                 ╱╲   every output, wᵢⱼ)
   x₂ ──┼──► Y₂                            x₂ ──┼──► Y₂ ... Yₘ
    ⋮   ╲╱                                  ⋮   │
   xₙ ──┴──► Yₙ                            xₙ ──┘
   output has same size as input           output size m can differ from n
~~~
Both are single-layer feedforward nets; activation is usually the bipolar (or binary) step.

> [!tip] Remember
> - Associative memory = **content-addressable**, recall from partial/noisy input.
> - Auto: s ↔ s, n × n, pattern completion. Hetero: s ↔ t, n × m, pattern mapping.
> - All patterns are stored together in one weight matrix.

**Exam questions [predicted, not from a paper]**
- *(2) What is associative memory?* — A network that stores pattern pairs in its weights and recalls the stored pattern associated with an input by content, even if the input is incomplete or noisy.
- *(2) Differentiate auto and hetero associative memory.* — Auto stores each pattern with itself (same size in/out, completes noisy patterns); hetero stores pairs of different patterns (sizes can differ, maps one pattern to another).

---

## 4.2 Training (insertion) and testing (retrieval)

**Notation:** P pattern pairs s(p) : t(p), p = 1…P; s has n components, t has m. Bipolar (±1) works better than binary.

### Hebb rule (incremental) and outer-product rule (matrix form) — same W
- **Hebb rule:** start from W = 0; for each pair, for every i, j: **wᵢⱼ(new) = wᵢⱼ(old) + sᵢ(p) tⱼ(p)**.
- **Outer-product rule:** **W = Σₚ sᵀ(p) t(p)** — each pair contributes the outer product (column × row), and the matrices are added.
- They give the **same W**; the outer product is just the Hebb rule written for all weights at once.
- For auto-associative memory, t = s, so W = Σ sᵀs (symmetric); the diagonal is often set to 0 so a unit doesn't simply feed itself.

### Training (insertion) algorithm
1. Initialise all weights to 0.
2. For each pair s : t, set xᵢ = sᵢ, yⱼ = tⱼ.
3. Update wᵢⱼ += xᵢ yⱼ (equivalently, add sᵀt).
4. After all pairs, W is fixed — **one pass, no iteration, no error**.

### Testing (retrieval) algorithm
1. Use the trained W.
2. For a test vector x, compute **y_inⱼ = Σᵢ xᵢ wᵢⱼ** (i.e. y_in = xW).
3. Apply activation: bipolar: yⱼ = 1 if y_inⱼ > 0, −1 if < 0 (binary target: 1 if > 0 else 0).
4. Compare y with the stored target; equal ⇒ recognised.

~~~
  TRAINING (once)                          TESTING (each query)
  pairs s(p):t(p) ──► W = Σ sᵀ(p)t(p)       x ──► y_in = x·W ──► f(·) ──► y
                         │                                  ▲
                         └──────────── stored W ────────────┘
~~~

### Worked numerical — hetero-associative (binary inputs → binary targets)
s(1) = (1 0 0 0) → t = (1 0) · s(2) = (1 1 0 0) → (1 0) · s(3) = (0 0 0 1) → (0 1) · s(4) = (0 0 1 1) → (0 1)

| Row of W (input i) | from pairs | W |
|---|---|---|
| i = 1 | s(1), s(2) add (1, 0) twice | [2, 0] |
| i = 2 | s(2) adds (1, 0) | [1, 0] |
| i = 3 | s(4) adds (0, 1) | [0, 1] |
| i = 4 | s(3), s(4) add (0, 1) twice | [0, 2] |

| Test x | xW | y (1 if > 0) | Target | |
|---|---|---|---|---|
| (1 0 0 0) | (2, 0) | (1, 0) | (1, 0) | ✔ |
| (1 1 0 0) | (3, 0) | (1, 0) | (1, 0) | ✔ |
| (0 0 0 1) | (0, 2) | (0, 1) | (0, 1) | ✔ |
| (0 0 1 1) | (0, 3) | (0, 1) | (0, 1) | ✔ |
| (0 1 0 0) — new, similar to s(2) | (1, 0) | (1, 0) | — | recalls class (1, 0) |

### Worked numerical — auto-associative (bipolar), s = [1 1 1 −1]
W = sᵀs =
~~~
        [  1   1   1  −1 ]
   W =  [  1   1   1  −1 ]
        [  1   1   1  −1 ]
        [ −1  −1  −1   1 ]
~~~
Test with s itself: xW = [4 4 4 −4] → [1 1 1 −1] ✔ recognised. (Remaining tests in 4.3.)

> [!tip] Remember
> - Hebb: wᵢⱼ += sᵢtⱼ. Outer product: W = Σ sᵀt. **Same W.**
> - Training is one pass; no error, no iteration.
> - Retrieval: y = f(xW).
> - Auto: W = Σ sᵀs, symmetric, diagonal often zeroed.

**Exam questions [predicted, not from a paper]**
- *(14) Explain the training and testing algorithms of associative memory using the Hebb and outer-product rules, with an example.* — Concept → notation → both rules and their equivalence → algorithms → flow diagram → hetero numerical tables → conclusion.

---

## 4.3 Storage capacity; testing with missing and mistaken data

### Why recall works — and when it fails (crosstalk)
Recall stored input s(k):
**s(k)·W = (s(k)·s(k)) t(k) + Σ_{p≠k} (s(k)·s(p)) t(p)**
- First term: the correct target, scaled by s(k)·s(k) = n (for bipolar).
- Second term: **crosstalk** from the other stored patterns.
- If the stored inputs are **mutually orthogonal** (s(k)·s(p) = 0), crosstalk is **zero** ⇒ perfect recall.
- Similar (correlated) patterns or too many patterns ⇒ crosstalk swamps the signal ⇒ wrong recall.

> [!note] Definition — storage capacity
> **Storage capacity** is the maximum number of patterns (or pairs) an associative memory can store and still recall correctly. For a Hebb-rule auto-associative net with n bipolar units and zero diagonal, it can store **up to n − 1 mutually orthogonal** vectors (Fausett). Correlated patterns reduce the capacity sharply.

~~~
   few, orthogonal patterns      many / similar patterns
            │                              │
            ▼                              ▼
     crosstalk ≈ 0                  crosstalk large
            │                              │
            ▼                              ▼
     correct recall                wrong / spurious recall
~~~

### Testing for missing and mistaken data (bipolar)
- **Missing** component → set it to **0** (unknown; contributes nothing).
- **Mistaken** component → its **sign is flipped** (actively wrong; pulls the other way).

Using W = sᵀs for s = [1 1 1 −1]:

| Test vector | Situation | xW | f(xW) | Result |
|---|---|---|---|---|
| [1 1 1 −1] | exact | [4 4 4 −4] | [1 1 1 −1] | ✔ recognised |
| [0 1 1 −1] | 1 missing | [3 3 3 −3] | [1 1 1 −1] | ✔ |
| [−1 1 1 −1] | 1 mistake | [2 2 2 −2] | [1 1 1 −1] | ✔ |
| [0 0 1 −1] | 2 missing | [2 2 2 −2] | [1 1 1 −1] | ✔ |
| [−1 −1 1 −1] | 2 mistakes | [0 0 0 0] | undecided | ✘ not recognised |

> [!success] Key insight
> A **missing** entry costs 1 unit of signal; a **mistake** costs 2 (it removes the correct vote and adds a wrong one). So the memory tolerates more missing data than mistaken data: here 2 missing ✔ but 2 mistakes ✘.

> [!tip] Remember
> - Recall = signal (n·t(k)) + crosstalk; orthogonal inputs ⇒ zero crosstalk.
> - Capacity (auto, Hebb, zero diagonal): up to **n − 1 orthogonal** patterns.
> - Missing → 0; mistaken → sign flipped; a mistake hurts twice as much.
> - Example: 4-unit memory survives 2 missing, fails at 2 mistakes.

**Exam questions [predicted, not from a paper]**
- *(2) What is storage capacity of an associative memory?* — The maximum number of patterns it can store and still recall correctly; for a Hebb auto-associative net of n bipolar units (zero diagonal), up to n − 1 mutually orthogonal patterns.
- *(14) Train an auto-associative net for [1 1 1 −1] and test with missing and mistaken data.* — W = sᵀs → test table (5 cases) → explanation of missing vs mistaken → crosstalk/capacity → conclusion.

---

## 4.4 Bidirectional Associative Memory (BAM)

> [!note] Definition
> A **Bidirectional Associative Memory** (Kosko, 1988) is a two-layer, **recurrent hetero-associative** network that stores pattern pairs (s, t) in one matrix W and recalls in **both directions**: X → Y through W and Y → X through Wᵀ, passing signals back and forth until both layers stop changing (a stable, resonant state).

> [!example] Draw this in the exam
~~~
        X-LAYER (n units)                    Y-LAYER (m units)
        ┌────┐                               ┌────┐
        │ X₁ │ ───────── W (X → Y) ────────► │ Y₁ │
        │ X₂ │                               │ ⋮  │
        │ ⋮  │ ◄──────── Wᵀ (Y → X) ──────── │ Yₘ │
        │ Xₙ │                               └────┘
        └────┘
     signals bounce X → Y → X → Y ... until neither layer changes
~~~

**Training:** W = Σₚ sᵀ(p) t(p) (bipolar) — the same outer-product rule. No separate matrix for the reverse direction: it is **Wᵀ**.

**Testing (recall) algorithm**
1. Present x to the X-layer (or y to the Y-layer).
2. **y_inⱼ = Σᵢ xᵢ wᵢⱼ** → yⱼ = f(y_inⱼ).
3. **x_inᵢ = Σⱼ wᵢⱼ yⱼ** (i.e. y·Wᵀ) → xᵢ = f(x_inᵢ).
4. Repeat 2–3 until x and y stop changing.

**Activation (discrete BAM):** f = +1 if input > 0, −1 if < 0, and **keep the previous value if input = 0**.

**Energy function:** **E = −x W yᵀ**. Each update can only lower or keep E, and E is bounded, so **BAM always reaches a stable state** (Kosko).

### Worked numerical
Store s(1) = [1 1 −1 −1] ↔ t(1) = [1 −1] and s(2) = [1 −1 1 −1] ↔ t(2) = [1 1]. (s(1)·s(2) = 0: orthogonal.)

| | W = s(1)ᵀt(1) + s(2)ᵀt(2) |
|---|---|
| row 1 | [1 −1] + [1 1] = **[2, 0]** |
| row 2 | [1 −1] + [−1 −1] = **[0, −2]** |
| row 3 | [−1 1] + [1 1] = **[0, 2]** |
| row 4 | [−1 1] + [−1 −1] = **[−2, 0]** |

| Recall | Calculation | Result |
|---|---|---|
| X → Y with s(1) | s(1)W = [4, −4] | [1, −1] = t(1) ✔ |
| X → Y with s(2) | s(2)W = [4, 4] | [1, 1] = t(2) ✔ |
| Y → X with t(1) | t(1)Wᵀ = [2, 2, −2, −2] | [1 1 −1 −1] = s(1) ✔ |
| Y → X with t(2) | t(2)Wᵀ = [2, −2, 2, −2] | [1 −1 1 −1] = s(2) ✔ |
| **Noisy:** x = [0 1 −1 −1] (1st missing) | xW = [2, −4] → y = [1, −1]; then yWᵀ = [2, 2, −2, −2] | x = [1 1 −1 −1] — **the full s(1) is restored** ✔ |

> [!success] Answer
> W = [ [2, 0], [0, −2], [0, 2], [−2, 0]]. The noisy input recalls t(1) and, on the way back, **completes itself** to s(1) — the "bidirectional" advantage. Energy at (s(1), t(1)): E = −s(1)W t(1)ᵀ = −8.

| | Hetero-associative (feedforward) | BAM |
|---|---|---|
| Direction | X → Y only | X ⇄ Y |
| Structure | Feedforward | Recurrent (two layers feed each other) |
| Recall | One pass | Iterate until stable |
| Reverse lookup | Needs a second net | Free, via Wᵀ |
| Stability | — | Guaranteed by energy function |
| Capacity | — | Roughly min(n, m) pairs; less in practice |

> [!tip] Remember
> - BAM = two-layer recurrent hetero-associative memory (Kosko 1988).
> - Train once: W = Σ sᵀt. Forward uses W; backward uses **Wᵀ**.
> - Iterate X → Y → X until stable; on net input 0 keep the previous value.
> - Energy E = −xWyᵀ decreases ⇒ always converges.
> - Bidirectional recall can repair a noisy input.

**Exam questions [predicted, not from a paper]**
- *(2) What is BAM?* — Kosko's two-layer recurrent hetero-associative memory that stores pairs in W and recalls in both directions (X→Y via W, Y→X via Wᵀ) until a stable state.
- *(14) Explain BAM architecture, training and testing algorithm with an example; state its energy function.* — Definition → architecture diagram → training (outer product) → recall algorithm + activation rule → energy and stability → numerical table → hetero vs BAM table → conclusion.

---
Home: [[NN - Home]] · Previous: [[NN-U3 - Quick Revision]]

## Added topics (from the pre-university paper)
*[outside syllabus units — asked in the 21-11-2026 pre-university paper (Q9(b))]: Hopfield (1982); Amit, Gutfreund & Sompolinsky (1985); McEliece et al. (1987); Haykin ch. 13. Full note linked below.*

**Hopfield network:** one layer of n bipolar neurons, fully connected and recurrent, **wᵢⱼ = wⱼᵢ, wᵢᵢ = 0**, W = Σ sᵀs − P·I; recall updates one neuron at a time, sᵢ = sgn(Σⱼ wᵢⱼsⱼ); energy **E = −½ ΣΣ wᵢⱼsᵢsⱼ** never increases, so it always settles.

| Memory | Storage capacity | Condition |
|---|---|---|
| Auto-associative (zero diagonal) | n − 1 | Orthogonal patterns |
| Hopfield (Hebb, random patterns) | ≈ 0.138 n (n = 100 → about 13) | Small fraction of bit errors |
| Hopfield, error-free | ≈ n/(2 ln n) (n = 100 → about 10) | Every bit correct |
| BAM | ≈ min(n, m) pairs | Fewer if pairs are correlated |

| Spurious state | Example |
|---|---|
| Reversed (−s) | S = [1, −1, 1, −1] stored → (−S)W = [−4, 4, −4, 4], −S stable |
| Mixture (sgn of an odd number of patterns) | 8 neurons, 3 patterns: mixture stable, E = −12 vs −20 for stored |
| Spin-glass | Random minima, multiply as P/n grows |

> [!tip] Remember (added topic)
> - Safeguards: low load, orthogonal coding, pseudo-inverse rule (up to n patterns), symmetric W with zero diagonal, **asynchronous** updates, **simulated annealing**, unlearning.
> - Full answer to the paper's Q9(b): [[NN-U4-07 Hopfield Network Storage Capacity and Spurious States]] Part C.
