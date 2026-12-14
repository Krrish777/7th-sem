---
type: "topic"
subject: "Neural Networks"
unit: 2
syllabus_topics:
  - "Hebb Model: Architecture, training and testing"
  - "Hebb network for AND, OR function"
priority: "P1 — very high"
past_paper_count: 2
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit II · Topic 2: Hebb Network — Architecture, Training, Testing, and AND/OR (exam-answer format)

*[outside prof's notes]: Sivanandam & Deepa ch. 2, Fausett ch. 2, Haykin ch. 2, Zurada ch. 2* · [[NN-U2 - Quick Revision]] · [[NN - Home]]

> [!danger] ⭐ PRIORITY 1: asked in the real GU university paper as a long answer, or in both papers. Study this first and write it at full length.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q1(b) Explain Hebb network for AND [2]
> - PU Q5(a) Hebb network architecture, training, testing; bipolar AND [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A is the idea in 2 minutes. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3–3½ pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**.

---

## Part A — Understand it
**Builds on:** [[NN-U1-02 Biological Neurons and Memory]] · [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]]

**The problem.** The MP neuron can compute AND or OR, but only after someone works out its weights by hand. We want a network that finds its own weights from examples — the first step from "designed" to "learned".

**The core idea.** Use **Hebb's postulate**: a connection gets stronger when the two units it joins are active together. As a rule, **Δwᵢ = xᵢ·y**. In the **Hebb network** we use it in a supervised way by clamping the output to the target t, so each training pair simply adds **xᵢt** to each weight and **t** to the bias.

**How it works inside.** The architecture is one layer of weights: n input units plus a bias unit (input always 1), all connected to one output unit with a bipolar step activation. Training starts with every weight at 0 and visits each training pair **once** (one epoch), adding x·t each time; after all P pairs the weights are simply **w = Σ x·t** and **b = Σ t**. For bipolar AND the running weights go (1,1,1) → (0,2,0) → (1,1,−1) → **(2,2,−2)**; for OR they end at **(2,2,2)**. Testing computes y_in = b + Σ xᵢwᵢ and outputs +1 if y_in ≥ 0, else −1.

**Why it works.** Each weight ends up measuring how much its input **agrees with the target** across the training set. For AND, x₁ agrees with t in 3 of 4 rows, so w₁ becomes positive; most targets are −1, so the bias becomes negative and only (1, 1) clears the threshold. The data must be **bipolar** (−1/+1): with binary 0s, Δw = x·0 = 0, so every "no" example and every 0 input teaches nothing.

**Where it breaks.** The rule never checks whether the output is right, so it cannot correct its own mistakes and has no convergence guarantee. Weights grow with every pattern and nothing stops them. For problems that are not linearly separable it fails outright: on bipolar XOR the four updates cancel and all weights end at 0. Error-driven learning — the perceptron — is the next step.

---

## Part B — 14-mark answer (about 7–8 pages)

> [!tip] Exam focus
> **(a) Real questions on this topic:** GU Q1(b) "Explain Hebb network for AND" [2] · PU Q5(a) "Explain the architecture, training, and testing algorithm of a Hebbian Neural Network. Train a Hebb network to implement a bipolar logical AND function with inputs X1, X2 ∈ {+1, −1} and target Y ∈ {+1, −1}. Show the step-by-step weight updates across all four input patterns." [7].
> **(b) How it can be asked as a 14-marker, and (c) what to write in which order:**
> 1. **"Explain the architecture, training and testing algorithm of the Hebb network; train it for bipolar AND"** (the PU question at 14 marks). Introduction → Definition → Diagram 1 → training algorithm → Diagram 2 (flowchart) → testing → AND numerical with row working → Diagram 3 (weight boxes) → vector-form check → testing table → Diagram 4 (decision line) → why bipolar → characteristics → advantages/limitations → comparison → conclusion.
> 2. **"Design Hebb nets for AND and OR with bipolar data and draw the decision boundaries."** Short theory (definition, Diagram 1, algorithm), then both numericals in full: AND (table, Diagram 3, Diagram 4) and OR (table, testing, Diagram 5), the b = Σt check and the "same weights, different bias" point.
> 3. **"Why are bipolar inputs and targets preferred? What are the limitations of the Hebb net?"** Definition and rule → why bipolar (binary failure tables) → XOR limitation with Diagram 6 → advantages/limitations → comparison with MP and perceptron.
> 4. **Joined with Unit III:** "Explain Hebbian learning and the Hebb network" — take the postulate, local rule and unsupervised form from [[NN-U3-02 Hebbian Learning Rule]] Part B, then this note's architecture, algorithm and AND table.


**Likely questions [predicted]:** "Explain the architecture, training and testing algorithm of the Hebb network." · "Design a Hebb net to implement AND (or OR) with bipolar inputs and targets; draw the decision boundary." · "Why are bipolar inputs and targets preferred in a Hebb network?" · **Asked:** "Explain the architecture, training, and testing algorithm of a Hebbian Neural Network. Train a Hebb network to implement a bipolar logical AND function with inputs X1, X2 ∈ {+1, −1} and target Y ∈ {+1, −1}. Show the step-by-step weight updates across all four input patterns." [Pre-University 21-11-2026, Q5(a), 7 marks]

**Page plan**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Hebb rule · Diagram 1 (architecture) |
| 2 | Training algorithm · Diagram 2 (flowchart) · testing algorithm |
| 3 | AND numerical: training table with working · Diagram 3 (weight boxes) |
| 4 | Vector-form check · testing table · Diagram 4 (AND decision line) |
| 5 | OR numerical: training table · testing · Diagram 5 (OR decision line) |
| 6 | Why bipolar: binary and mixed failure tables |
| 7 | Characteristics · XOR limitation with Diagram 6 · advantages/limitations |
| 7½–8 | Comparison table · Conclusion |

### 1. Introduction
The MP neuron (Topic 1) has fixed weights that a designer must work out. The **Hebb network** is the first network that **learns** its weights from examples.

It is based on **Donald Hebb's postulate (1949)**: when neuron A repeatedly takes part in firing neuron B, the A→B connection becomes stronger. The rule is **local** — it uses only the activity of the two connected units — and very simple, since no error is calculated. It is used for simple pattern classification such as AND and OR, and it is the basis of the associative memories in Unit IV.

### 2. Definition (draw a box around it)
> [!note] Definition
> A **Hebb network** is a single-layer network trained by the **Hebb rule**: the weight between two units increases in proportion to the product of their activations, **Δwᵢ = xᵢ · y**. For supervised training, y is set to the target t, so **wᵢ(new) = wᵢ(old) + xᵢt** and **b(new) = b(old) + t**.

**Hebb's postulate (quote if you remember it):** *"When an axon of cell A is near enough to excite a cell B and repeatedly or persistently takes part in firing it, some growth process or metabolic change takes place in one or both cells such that A's efficiency, as one of the cells firing B, is increased."*

### 3. Diagram 1 — Architecture
> [!example] ✏️ Draw this (Diagram 1: architecture)
~~~
                 BIAS UNIT
      x₀ = 1 ────(b)──────┐
                          │
      X₁ ──x₁───(w₁)──────┼──►  ┌──────────────────────┐     ┌───────────────┐
                          │     │ y_in = b + Σ xᵢwᵢ    │ ──► │ bipolar step  │ ──► y
      X₂ ──x₂───(w₂)──────┤     └──────────────────────┘     │ 1 if ≥ 0      │
       ⋮                  │                                  │ −1 if < 0     │
      Xₙ ──xₙ───(wₙ)──────┘                                  └───────────────┘
   INPUT UNITS        WEIGHTS              OUTPUT UNIT Y
~~~
Explain under it (3 lines): n input units and a bias unit (always 1) connect to one output unit; there is one layer of adjustable weights; the output uses a bipolar step.

### 4. Training algorithm (write all steps)
**Step 0:** Initialise all weights and the bias to zero: wᵢ = 0, b = 0.
**Step 1:** For each training pair **s : t**, do Steps 2–4.
**Step 2:** Set the input activations: **xᵢ = sᵢ**.
**Step 3:** Set the output activation to the target: **y = t**.
**Step 4:** Update: **wᵢ(new) = wᵢ(old) + xᵢy**; **b(new) = b(old) + y**.
**Step 5:** Stop after all pairs have been presented once (**one epoch**).

Vector form: after all P patterns, **w = Σₚ xₚ tₚ** and **b = Σₚ tₚ**.

### 5. Diagram 2 — Flowchart of Hebb training
> [!example] ✏️ Draw this (Diagram 2: flowchart of Hebb training)
~~~
              ┌───────────┐
              │   START   │
              └─────┬─────┘
                    ▼
        ┌─────────────────────────┐
        │ Initialise wᵢ = 0, b = 0│
        └───────────┬─────────────┘
                    ▼
        ┌────────────────────────┐   no
        │ Any training pair s:t  │──────────────┐
        │ left?                  │              │
        └───────────┬────────────┘              ▼
                    │ yes                  ┌─────────┐
                    ▼                      │  STOP   │
        ┌────────────────────────┐         └─────────┘
        │ Set xᵢ = sᵢ ; y = t    │
        └───────────┬────────────┘
                    ▼
        ┌────────────────────────┐
        │ wᵢ(new) = wᵢ(old)+xᵢy  │
        │ b(new)  = b(old) + y   │
        └───────────┬────────────┘
                    │
                    └──────────► back to "Any training pair left?"
~~~

### 6. Testing algorithm
**Step 0:** Use the final weights from training.
**Step 1:** For each test vector x: compute **y_in = b + Σ xᵢwᵢ**.
**Step 2:** Output **y = 1 if y_in ≥ 0, else −1**; compare with the target if known.

**Decision boundary:** **b + w₁x₁ + w₂x₂ = 0** — a straight line for two inputs; one side gives +1, the other −1.

**Why testing is a separate step.** During training the output is clamped to the target (y = t), so the network never "answers" anything; it only accumulates x·t into the weights. Testing is the first time the network uses those weights on its own: it computes y_in, applies the bipolar step and its answer is compared with the target. A Hebb net can therefore finish training and still be wrong on some inputs (as with binary data or XOR), which is why every numerical must end with a testing table.

### 7. Worked numerical 1 — Hebb net for AND (bipolar inputs and targets)
Bipolar AND: (1, 1) → 1; (1, −1) → −1; (−1, 1) → −1; (−1, −1) → −1. Start w₁ = w₂ = b = 0.

| Input (x₁, x₂, 1) | Target t | Δw₁ = x₁t | Δw₂ = x₂t | Δb = t | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|
| start | | | | | 0 | 0 | 0 |
| (1, 1, 1) | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| (1, −1, 1) | −1 | −1 | 1 | −1 | 0 | 2 | 0 |
| (−1, 1, 1) | −1 | 1 | −1 | −1 | 1 | 1 | −1 |
| (−1, −1, 1) | −1 | 1 | 1 | −1 | **2** | **2** | **−2** |

**Working for each row** (this is what earns the marks):
- Row 1: (0, 0, 0) + (1, 1, 1) = **(1, 1, 1)**.
- Row 2: Δ = (1·(−1), (−1)·(−1), −1) = (−1, 1, −1) → **(0, 2, 0)**.
- Row 3: Δ = ((−1)·(−1), 1·(−1), −1) = (1, −1, −1) → **(1, 1, −1)**.
- Row 4: Δ = ((−1)·(−1), (−1)·(−1), −1) = (1, 1, −1) → **(2, 2, −2)**.

> [!example] ✏️ Draw this (Diagram 3: the weights after each AND pattern, as boxes)
~~~
 pattern : target →
 start           (1,1):+1        (1,−1):−1       (−1,1):−1       (−1,−1):−1
┌───────────┐   ┌───────────┐   ┌───────────┐   ┌───────────┐   ┌───────────┐
│ w₁ = 0    │   │ w₁ = 1    │   │ w₁ = 0    │   │ w₁ = 1    │   │ w₁ = 2    │
│ w₂ = 0    │──►│ w₂ = 1    │──►│ w₂ = 2    │──►│ w₂ = 1    │──►│ w₂ = 2    │
│ b  = 0    │   │ b  = 1    │   │ b  = 0    │   │ b  = −1   │   │ b  = −2   │
└───────────┘   └───────────┘   └───────────┘   └───────────┘   └───────────┘
~~~
Label each arrow with its pattern and target; each box is (w₁, w₂, b) after that update.

**Check in vector form (w = Σ x·t, b = Σ t).** Multiply each augmented input (x₁, x₂, 1) by its target and add:
(1, 1, 1)(+1) + (1, −1, 1)(−1) + (−1, 1, 1)(−1) + (−1, −1, 1)(−1)
= (1, 1, 1) + (−1, 1, −1) + (1, −1, −1) + (1, 1, −1) = **(2, 2, −2)** ✔.
This shows that the order of the patterns does not matter: the Hebb weights are just the sum of input × target over the training set. **What the numbers mean:** each pattern pulls the weight vector towards x if t = +1 and away from x if t = −1. Only (1, 1) is "positive", so the weights end up pointing towards (1, 1), and three "negative" targets make the bias strongly negative, so the neuron fires only when both inputs are +1.

> [!success] Answer (AND)
> **w₁ = 2, w₂ = 2, b = −2.**

**Testing:**

| x₁ | x₂ | y_in = −2 + 2x₁ + 2x₂ | y | t |
|---|---|---|---|---|
| 1 | 1 | 2 | 1 | 1 ✔ |
| 1 | −1 | −2 | −1 | −1 ✔ |
| −1 | 1 | −2 | −1 | −1 ✔ |
| −1 | −1 | −6 | −1 | −1 ✔ |

**Decision line:** −2 + 2x₁ + 2x₂ = 0 → **x₂ = −x₁ + 1** (through (1, 0) and (0, 1)).
> [!example] ✏️ Draw this (Diagram 4: AND decision line)
~~~
            x₂
             │ ╲
   (−1,1) ○  1 ╲    ● (1,1)        ● = +1 (target 1)
             │   ╲                 ○ = −1 (target −1)
   ──────────┼─────╲──────── x₁
            0│     1╲
   (−1,−1) ○ │  ○ (1,−1)
             │        ╲  line x₂ = −x₁ + 1
~~~

### 8. Worked numerical 2 — Hebb net for OR (bipolar)
Bipolar OR: (1, 1) → 1; (1, −1) → 1; (−1, 1) → 1; (−1, −1) → −1.

| Input (x₁, x₂, 1) | t | Δw₁ | Δw₂ | Δb | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|
| start | | | | | 0 | 0 | 0 |
| (1, 1, 1) | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| (1, −1, 1) | 1 | 1 | −1 | 1 | 2 | 0 | 2 |
| (−1, 1, 1) | 1 | −1 | 1 | 1 | 1 | 1 | 3 |
| (−1, −1, 1) | −1 | 1 | 1 | −1 | **2** | **2** | **2** |

> [!success] Answer (OR)
> **w₁ = 2, w₂ = 2, b = 2.**

**Testing:** (1, 1): 2 + 2 + 2 = 6 → 1 ✔ · (1, −1): 2 → 1 ✔ · (−1, 1): 2 → 1 ✔ · (−1, −1): −2 → −1 ✔.
**Decision line:** 2 + 2x₁ + 2x₂ = 0 → **x₂ = −x₁ − 1** (through (−1, 0) and (0, −1)); only (−1, −1) lies on the negative side. The line is the AND line moved down-left.

> [!example] ✏️ Draw this (Diagram 5: OR decision line)
~~~
                 x₂
   ● (−1,1)      │       ● (1,1)        ● = +1 (target 1)
                 │                      ○ = −1 (target −1)
   ──────×───────┼──────────────► x₁    × = points on the line
     (−1,0)╲     │
            ╲    │
   ○ (−1,−1) ╲   │       ● (1,−1)
              ╲  ×(0,−1)
               ╲    line x₂ = −x₁ − 1
~~~
Label the line, its two crossing points and which side is +1; compare with Diagram 4: same slope (same weights), different position (different bias).

**Vector-form check (OR):** (1, 1, 1)(+1) + (1, −1, 1)(+1) + (−1, 1, 1)(+1) + (−1, −1, 1)(−1) = (1, 1, 1) + (1, −1, 1) + (−1, 1, 1) + (1, 1, −1) = **(2, 2, 2)** ✔. Here three targets are +1, so the bias is pulled up to +2 and the neuron fires unless both inputs are −1.

**Quick check for both:** b = Σ t. AND: 1 − 1 − 1 − 1 = −2 ✔. OR: 1 + 1 + 1 − 1 = 2 ✔. Same weights, different bias — the bias slides the line.

### 9. Why bipolar data and not binary? (write with the failure table)
1. **Zero targets teach nothing:** t = 0 gives Δw = x·0 = 0, so the net learns only from "yes" examples.
2. **Zero inputs teach nothing:** xᵢ = 0 gives Δwᵢ = 0 even when t ≠ 0.
3. **Bipolar lets weights decrease:** a −1 target pushes the weights the other way, so the net also learns what is **not** the class.

**Binary AND (inputs 0/1, targets 0/1):**

| x₁ | x₂ | t | Δw₁ | Δw₂ | Δb | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|---|
| start | | | | | | 0 | 0 | 0 |
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 | 1 | **1** | **1** | **1** |

With the usual threshold 0 (y = 1 if y_in > 0), y_in = 1, 2, 2, 3 for the four inputs — all positive, so the net outputs 1 for every input and three rows are **wrong**. Binary inputs with bipolar targets also fail:

| x₁ | x₂ | t | Δw₁ | Δw₂ | Δb | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|---|
| start | | | | | | 0 | 0 | 0 |
| 0 | 0 | −1 | 0 | 0 | −1 | 0 | 0 | −1 |
| 0 | 1 | −1 | 0 | −1 | −1 | 0 | −1 | −2 |
| 1 | 0 | −1 | −1 | 0 | −1 | −1 | −1 | −3 |
| 1 | 1 | 1 | 1 | 1 | 1 | **0** | **0** | **−2** |

The weights end at (0, 0, −2), so y_in = −2 for every input and (1, 1) is wrong. The zero inputs blocked the weight changes in three of the four rows.

### 10. Characteristics of the Hebb network
1. **Single layer** of weights; one output unit (can be extended to several).
2. **Supervised use of an unsupervised rule:** y is clamped to t.
3. **No error is computed** — weights change for every pattern, right or wrong.
4. **One epoch**; no learning rate; weights start at zero.
5. **Correlation learning:** w = Σ x·t; the order of patterns does not matter.
6. **Local:** each weight uses only its own input and the output.

### 11. Limitation shown on XOR

| (x₁, x₂, 1) | t | w after update |
|---|---|---|
| (1, 1, 1) | −1 | (−1, −1, −1) |
| (1, −1, 1) | 1 | (0, −2, 0) |
| (−1, 1, 1) | 1 | (−1, −1, 1) |
| (−1, −1, 1) | −1 | **(0, 0, 0)** |

All updates cancel → y_in = 0 for every input → the net cannot learn XOR (not linearly separable).

> [!example] ✏️ Draw this (Diagram 6: XOR — the Hebb updates cancel to zero)
~~~
 pattern : target →
 start           (1,1):−1        (1,−1):+1       (−1,1):+1       (−1,−1):−1
┌───────────┐   ┌───────────┐   ┌───────────┐   ┌───────────┐   ┌───────────┐
│ w₁ = 0    │   │ w₁ = −1   │   │ w₁ = 0    │   │ w₁ = −1   │   │ w₁ = 0    │
│ w₂ = 0    │──►│ w₂ = −1   │──►│ w₂ = −2   │──►│ w₂ = −1   │──►│ w₂ = 0    │
│ b  = 0    │   │ b  = −1   │   │ b  = 0    │   │ b  = 1    │   │ b  = 0    │
└───────────┘   └───────────┘   └───────────┘   └───────────┘   └───────────┘
~~~
Label the last box "all zero: y_in = 0 for every input"; the pairs of patterns with opposite targets undo each other.

**Why they cancel.** In vector form, w = (1, 1, 1)(−1) + (1, −1, 1)(+1) + (−1, 1, 1)(+1) + (−1, −1, 1)(−1) = (0, 0, 0). Every input that "votes" for a weight is matched by another with the opposite target, because XOR's 1s and 0s sit on opposite diagonals. No straight line separates them, so no single set of weights can be right for all four.

### 12. Advantages, limitations and applications

| Advantages | Limitations |
|---|---|
| Very simple; one pass over the data | No error correction |
| Biologically motivated | Fails with binary data |
| No learning rate to tune | No convergence guarantee |
| Local, fast computation | Weights can grow without bound |
| Basis of associative memory | Linearly separable problems only (XOR → all zeros) |

**Applications:** logic functions with bipolar data · simple pattern classification (e.g., a 3 × 3 bipolar "I" vs "O") · associative memories (auto, hetero, BAM) whose weight matrices are Hebb sums (Unit IV) · Hebbian learning in unsupervised nets (Unit III).

### 13. Comparison: MP vs Hebb vs perceptron (always include)

| Basis | MP neuron | Hebb network | Perceptron |
|---|---|---|---|
| Weights | Fixed by design | Learned | Learned |
| Rule | None | Δw = x·t | Δw = α·t·x (only if wrong) |
| Uses error? | — | No | Yes |
| Data | Binary | Bipolar | Binary / bipolar |
| Epochs | — | One | Until no change |
| Convergence guarantee | — | None | Yes, if linearly separable |

### 14. Conclusion
- The Hebb network learns by the Hebb rule Δwᵢ = xᵢt, Δb = t, from zero weights in one epoch, with a single layer of weights and a bipolar output.
- With bipolar data it learns **AND → (2, 2, −2)** and **OR → (2, 2, 2)**, both verified on all four inputs.
- Binary data fails because zeros give no weight change.
- It does not use the error, so it cannot correct mistakes and fails on XOR — the perceptron fixes the first of these.

---

## Part C — The 7-mark answer (about 3.5-4 pages)

**Likely 7-mark question:** "Explain the architecture, training, and testing algorithm of a Hebbian Neural Network. Train a Hebb network to implement a bipolar logical AND function with inputs X1, X2 ∈ {+1, −1} and target Y ∈ {+1, −1}. Show the step-by-step weight updates across all four input patterns." [Pre-University 21-11-2026, Q5(a)]

*Page plan: Page 1: introduction, definition with the Hebb rule, Diagram 1 (architecture) · Page 2: training algorithm, Diagram 2 (flowchart), testing algorithm · Page 3: AND numerical (given data, formulas, row-by-row working, table, boxed answer) · Page 3½–4: testing table, Diagram 3 (decision line), why bipolar, advantages/limitations, conclusion.*

### 1. Introduction
The McCulloch-Pitts neuron has fixed weights that a designer must work out. The **Hebb network** is the first network that **learns** its weights from examples. It is based on Hebb's postulate (1949): when neuron A repeatedly takes part in firing neuron B, the A→B connection becomes stronger. The rule is local and computes no error, so training takes a single pass over the data.

### 2. Definition
> [!note] Definition
> A **Hebb network** is a single-layer network trained by the **Hebb rule**: the weight between two units increases in proportion to the product of their activations, **Δwᵢ = xᵢ·y**. In supervised training y is set to the target t, so **wᵢ(new) = wᵢ(old) + xᵢt** and **b(new) = b(old) + t**.

### 3. Architecture
> [!example] ✏️ Draw this (Diagram 1)
~~~
      x₀ = 1 ────(b)──────┐   BIAS UNIT
      X₁ ──x₁───(w₁)──────┼──► [ y_in = b + Σ xᵢwᵢ ] ──► [ bipolar step ] ──► y
      X₂ ──x₂───(w₂)──────┤                              1 if y_in ≥ 0
       ⋮                  │                             −1 if y_in < 0
      Xₙ ──xₙ───(wₙ)──────┘
   INPUT UNITS       WEIGHTS                   OUTPUT UNIT Y
~~~
n input units and a bias unit (always 1) connect to one output unit through one layer of adjustable weights. Inputs and targets are **bipolar** (+1/−1).

### 4. Training algorithm
- **Step 0:** initialise all weights and the bias to zero: wᵢ = 0, b = 0.
- **Step 1:** for each training pair s : t, do Steps 2–4.
- **Step 2:** set input activations xᵢ = sᵢ.
- **Step 3:** set the output activation to the target, y = t.
- **Step 4:** update wᵢ(new) = wᵢ(old) + xᵢy and b(new) = b(old) + y.
- **Step 5:** stop after one epoch (all pairs presented once). In vector form, w = Σₚ xₚtₚ and b = Σₚ tₚ.

> [!example] ✏️ Draw this (Diagram 2: flowchart)
~~~
 START → wᵢ = 0, b = 0 → ┌─► pair s:t left? ── no ──► STOP
                         │        │ yes
                         │        ▼
                         │   xᵢ = sᵢ ; y = t
                         │        ▼
                         └── wᵢ += xᵢy ; b += y
~~~

### 5. Testing algorithm
For each test vector x: compute y_in = b + Σ xᵢwᵢ and output y = 1 if y_in ≥ 0, else −1. The decision boundary is the line b + w₁x₁ + w₂x₂ = 0. Testing matters because training clamps y = t and never checks the output; only the testing table shows whether the learned weights are actually right for every input.

### 6. Numerical: Hebb net for bipolar AND
**Given:** (1, 1) → 1; (1, −1) → −1; (−1, 1) → −1; (−1, −1) → −1. Initial w₁ = w₂ = b = 0.
**Formulas:** Δw₁ = x₁t, Δw₂ = x₂t, Δb = t; new = old + Δ.

**Step-by-step updates:**
- **Pattern 1** (1, 1), t = 1: Δ = (1·1, 1·1, 1) = (1, 1, 1); w = (0, 0, 0) + (1, 1, 1) = **(1, 1, 1)**.
- **Pattern 2** (1, −1), t = −1: Δ = (1·(−1), (−1)·(−1), −1) = (−1, 1, −1); w = **(0, 2, 0)**.
- **Pattern 3** (−1, 1), t = −1: Δ = ((−1)·(−1), 1·(−1), −1) = (1, −1, −1); w = **(1, 1, −1)**.
- **Pattern 4** (−1, −1), t = −1: Δ = ((−1)·(−1), (−1)·(−1), −1) = (1, 1, −1); w = **(2, 2, −2)**.

| Input (x₁, x₂, 1) | t | Δw₁ = x₁t | Δw₂ = x₂t | Δb = t | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|
| start | | | | | 0 | 0 | 0 |
| (1, 1, 1) | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| (1, −1, 1) | −1 | −1 | 1 | −1 | 0 | 2 | 0 |
| (−1, 1, 1) | −1 | 1 | −1 | −1 | 1 | 1 | −1 |
| (−1, −1, 1) | −1 | 1 | 1 | −1 | **2** | **2** | **−2** |

> [!success] Answer
> Final weights **w₁ = 2, w₂ = 2, b = −2**. Check: b = Σt = 1 − 1 − 1 − 1 = −2 ✓.

### 7. Testing the trained net

| x₁ | x₂ | y_in = −2 + 2x₁ + 2x₂ | y | Target |
|---|---|---|---|---|
| 1 | 1 | 2 | 1 | 1 ✓ |
| 1 | −1 | −2 | −1 | −1 ✓ |
| −1 | 1 | −2 | −1 | −1 ✓ |
| −1 | −1 | −6 | −1 | −1 ✓ |

**Decision line:** −2 + 2x₁ + 2x₂ = 0, i.e. **x₂ = −x₁ + 1**, passing through (1, 0) and (0, 1); only (1, 1) lies on the positive side.
> [!example] ✏️ Draw this (Diagram 3: decision line)
~~~
            x₂
   (−1,1) ○  │ ╲      ● (1,1)     ● = +1
             │   ╲                ○ = −1
   ──────────┼─────╲──── x₁
   (−1,−1) ○ │   ○ (1,−1)  ╲  x₂ = −x₁ + 1
~~~

**Why bipolar data is used.** With binary data a target of 0 gives Δw = x·0 = 0 and an input of 0 gives Δwᵢ = 0, so the net learns only from "yes" examples; trained on binary AND it ends at (1, 1, 1) and outputs 1 for every input. A −1 target pushes the weights the other way, so the net also learns what is **not** the class.

### 8. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Very simple; one pass over the data | No error correction: weights change even when the output is right |
| Biologically motivated, local rule | Fails with binary data (zeros give Δw = 0) |
| No learning rate to tune | Only linearly separable problems (XOR updates cancel to 0) |
| Basis of associative memory (Unit IV) | Weights can grow without bound |

### 9. Conclusion
The Hebb network learns from zero weights in one epoch using Δwᵢ = xᵢt and Δb = t. With bipolar data it learns AND as (w₁, w₂, b) = (2, 2, −2), verified on all four inputs; the same answer comes directly from the vector form w = Σ x·t, so the order of the patterns does not matter. It uses no error, so it cannot correct mistakes; the perceptron adds that.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker: **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) State the Hebb rule.
**Statement.** The **Hebb rule** says that the weight of a connection increases in proportion to the product of the activations of the two units it joins: **Δwᵢ = xᵢ·y**. In the supervised Hebb network the output is set to the target, so **wᵢ(new) = wᵢ(old) + xᵢt** and **b(new) = b(old) + t**.

**Explanation.** It comes from Hebb's postulate (1949): "cells that fire together, wire together". If an input and the output are both active with the same sign, their product is positive and the weight grows; if they have opposite signs, the product is negative and the weight shrinks (with bipolar data). The rule uses only the two connected units, so it is **local**, and it computes no error, so training is one pass over the data starting from zero weights.

~~~
   xᵢ ──(wᵢ)──► Y        Δwᵢ = xᵢ · t
   same sign   → wᵢ grows
   opposite    → wᵢ shrinks
~~~

**Key points.**
- Weights start at 0; there is no learning rate.
- After all patterns, w = Σ x·t and b = Σ t (order does not matter).
- It is a correlation rule; it does not check whether the output is right.
- Bipolar data is needed so that weights can also decrease.

**Example.** For pattern (1, −1) with t = −1: Δw₁ = 1 × (−1) = −1, Δw₂ = (−1) × (−1) = +1, Δb = −1.

**Conclusion.** The Hebb rule strengthens connections between units that are active together.

### (b) Why does a Hebb net use bipolar data?
**Answer in one line.** Because with binary (0/1) data, every zero input or zero target gives **Δw = x·t = 0**, so the net learns nothing from those patterns and fails; bipolar (+1/−1) data lets every pattern change the weights in both directions.

**Explanation.** In binary AND, three of the four targets are 0, so those rows give no update at all and the net learns only from the single "yes" example. It ends with w = (1, 1), b = 1, so y_in = 1, 2, 2, 3 for the four inputs: all positive, so it answers 1 everywhere and three rows are wrong. With bipolar data, a −1 target pushes the weights the other way, so the net also learns what is **not** in the class.

| Data | Final (w₁, w₂, b) for AND | Result |
|---|---|---|
| Binary inputs, binary targets | (1, 1, 1) | 3 of 4 rows wrong |
| Binary inputs, bipolar targets | (0, 0, −2) | (1, 1) wrong |
| Bipolar inputs and targets | (2, 2, −2) | All 4 correct |

**Key points.**
- Zero targets teach nothing; zero inputs teach nothing.
- Bipolar values let weights decrease as well as increase.
- Bipolar data makes the Hebb sum a true correlation.

**Example.** Pattern (1, −1), t = −1 in bipolar AND changes the weights by (−1, +1, −1); in binary AND the matching pattern (1, 0), t = 0 changes nothing.

**Conclusion.** The Hebb net needs bipolar data because zeros switch learning off.

### (c) Train a Hebb net for bipolar OR (final weights and decision line).
**Given.** Bipolar OR: (1, 1) → 1; (1, −1) → 1; (−1, 1) → 1; (−1, −1) → −1. Start w₁ = w₂ = b = 0. Rule: Δwᵢ = xᵢt, Δb = t.

| Input (x₁, x₂, 1) | t | Δw₁ | Δw₂ | Δb | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|
| (1, 1, 1) | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| (1, −1, 1) | 1 | 1 | −1 | 1 | 2 | 0 | 2 |
| (−1, 1, 1) | 1 | −1 | 1 | 1 | 1 | 1 | 3 |
| (−1, −1, 1) | −1 | 1 | 1 | −1 | **2** | **2** | **2** |

**Working (row 4).** Δ = ((−1)(−1), (−1)(−1), −1) = (1, 1, −1); (1, 1, 3) + (1, 1, −1) = (2, 2, 2).

**Answer.** **w₁ = 2, w₂ = 2, b = 2.** Check: b = Σt = 1 + 1 + 1 − 1 = 2 ✓.

**Testing.** y_in = 2 + 2x₁ + 2x₂: (1, 1) → 6 → 1 ✓; (1, −1) → 2 → 1 ✓; (−1, 1) → 2 → 1 ✓; (−1, −1) → −2 → −1 ✓.

**Decision line.** 2 + 2x₁ + 2x₂ = 0, i.e. **x₂ = −x₁ − 1**, through (−1, 0) and (0, −1). Only (−1, −1) lies on the negative side.

~~~
          x₂
   ●(−1,1) │      ●(1,1)
   ────────┼──────────── x₁
  ╲        │
 ○(−1,−1)╲ │      ●(1,−1)      line x₂ = −x₁ − 1
~~~

**Key points.** AND and OR have the same weights (2, 2); only the bias differs (−2 vs +2), and the bias slides the line.

**Conclusion.** The Hebb net learns OR as (2, 2, 2) in one epoch.

### (d) Give two limitations of the Hebb network.
**Context.** The Hebb network learns by Δwᵢ = xᵢt in one pass from zero weights. Because the rule only correlates inputs with targets and never measures the error, it has clear limits.

**Limitation 1: no error correction.** The weights change for every pattern, whether the output is already right or wrong. There is no feedback that says "you made a mistake here", so the net cannot keep improving and has no convergence guarantee. The perceptron fixes this by updating only when the output is wrong.

**Limitation 2: only linearly separable problems, and only with bipolar data.** One output neuron draws one line, so XOR is impossible. In fact, for bipolar XOR all the Hebb updates cancel out and the weights end at (0, 0, 0), giving y_in = 0 for every input. With binary data the net fails even on AND, because zero inputs and targets give no update.

| (x₁, x₂, 1) | t (XOR) | w after update |
|---|---|---|
| (1, 1, 1) | −1 | (−1, −1, −1) |
| (1, −1, 1) | 1 | (0, −2, 0) |
| (−1, 1, 1) | 1 | (−1, −1, 1) |
| (−1, −1, 1) | −1 | **(0, 0, 0)** |

**Other limitations (if asked for more).**
- Weights can grow without bound with repeated patterns.
- Only one epoch; no learning rate to control the step size.

**Example.** Training on XOR leaves all weights at zero, so the net outputs +1 for every input (y_in = 0 ≥ 0).

**Conclusion.** The Hebb net cannot correct errors and cannot solve non-separable problems.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). In a numerical, the marks are in the **working**: write each row's Δw and new w, then the testing table and the decision-line graph.

## Check your understanding
1. AND and OR end with the same w₁ and w₂ and differ only in bias. Why should the bias carry the difference between the two functions? *Hint:* b = Σ t — count how many targets are +1 in each.
2. If the four AND patterns were presented in reverse order, would the final weights change? What does that tell you about what the Hebb rule computes? *Hint:* the final weights are a sum.
3. Suppose you train the AND net for a second epoch with the same rule. What happens to the weights, and does the decision line move? *Hint:* every weight and the bias get the same additions again.

> [!tip] Remember (last-minute)
> - Hebb rule: **Δwᵢ = xᵢt, Δb = t**; start 0; **one epoch**; no error, no α.
> - Architecture: n inputs + bias → one output, bipolar step; test y = 1 if y_in ≥ 0 else −1.
> - **AND → (2, 2, −2)**, line x₂ = −x₁ + 1; running weights (1,1,1) → (0,2,0) → (1,1,−1) → (2,2,−2).
> - **OR → (2, 2, 2)**, line x₂ = −x₁ − 1; running weights (1,1,1) → (2,0,2) → (1,1,3) → (2,2,2).
> - Bipolar because zeros teach nothing; XOR → (0, 0, 0).

---
Previous: [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]] · Next: [[NN-U2-03 Perceptron Network]] · [[NN-U2 - Quick Revision]]
