---
type: "quick-revision"
subject: "Neural Networks"
unit: 2
syllabus_topics:
  - "McCulloch and Pitts Neural Network (MCP Model): Architecture"
  - "Solution of AND, OR, XOR function using MCP model"
  - "Hebb Model: Architecture, training and testing"
  - "Hebb network for AND, OR function"
  - "Supervised Learning Network: Architecture of Perceptron Network"
  - "Training and Testing algorithm for single output and multi-output model"
  - "Adaptive Linear Neuron (Adaline): Architecture, training and Testing algorithm"
priority: "High"
past_paper_count: 0
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# NN Unit II — Quick Revision: MCP, Hebb, Perceptron, Adaline

> [!warning] Sources
> **[outside prof's notes]** — Sivanandam & Deepa *Principles of Soft Computing* (ch. 2–3), Zurada. Exam questions are **[predicted, not from a paper]**. All numericals below were re-computed and checked.

Back to [[NN - Home]] · Previous: [[NN-U1 - Quick Revision]] · Next: [[NN-U3 - Quick Revision]]

**Syllabus (word for word):** *"McCulloch and Pits Neural Network (MCP Model): Architecture, Solution of AND, OR, XOR function using MCP model, Hebb Model: Architecture, training and testing, Hebb network for AND, OR function. Supervised Learning Network: Architecture of Perceptron Network, training and Testing algorithm for single output and multi-output model. Adaptive Linear Neuron (Adaline): Architecture, training and Testing algorithm."*

## Unit map
~~~
                UNIT II: First neuron models (one idea builds on the last)
                                     │
     ┌───────────────────┬───────────┴───────────┬───────────────────┐
     ▼                   ▼                       ▼                   ▼
  2.1 MCP (1943)     2.2 HEBB NET (1949)    2.3 PERCEPTRON (1958)  2.4 ADALINE (1960)
  fixed weights      learns: Δw = x·t       learns from ERRORS     learns from the SIZE
  AND, OR, XOR       AND, OR (bipolar)      Δw = α·t·x if wrong    of error: Δw = α(t−y_in)x
  no learning        no error used          single + multi-output  minimises squared error
~~~
Look at: each model fixes a weakness of the previous one — MCP can't learn → Hebb learns but ignores errors → Perceptron learns from errors but only "right/wrong" → Adaline uses the size of the error.

---

## 2.1 McCulloch–Pitts (MCP) neuron

> [!note] Definition
> The **McCulloch–Pitts neuron** (1943) is the first mathematical model of a neuron. It takes **binary inputs**, connected by **fixed** excitatory (positive) or inhibitory (negative) weights, and outputs 1 if the net input reaches a **threshold θ**, else 0. Its weights and threshold are set by analysis, not learned.

**Architecture**
~~~
   x₁ ──(+w)──┐   excitatory inputs (weight w > 0)
   x₂ ──(+w)──┤
    ⋮         ├──► [ Σ : y_in ] ──► [ y = 1 if y_in ≥ θ else 0 ] ──► y
   xₙ ──(+w)──┤
   xₙ₊₁ ─(−p)─┘   inhibitory inputs (weight −p, p > 0)
~~~
**Rules of the model:**
- Inputs and output are **binary** (0 or 1).
- All excitatory weights into a neuron are equal (w); inhibitory ones are −p.
- **Absolute inhibition:** θ is chosen so any active inhibitory input stops firing: **θ > n·w − p** (n = number of excitatory inputs).
- No learning; one time step for a signal to pass a connection.

### AND, OR, AND-NOT with MCP (w = 1)

| x₁ | x₂ | y_in = x₁ + x₂ | **AND** (θ = 2) | **OR** (θ = 1) | y_in = x₁ − x₂ | **x₁ AND NOT x₂** (θ = 1) |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 | −1 | 0 |
| 1 | 0 | 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 2 | 1 | 1 | 0 | 0 |

How θ is chosen: for AND, only (1,1) gives y_in = 2, so θ = 2 separates it from the rest. For OR, any input gives y_in ≥ 1, so θ = 1.

### XOR: why one neuron can't do it (proof — write this)
Suppose one neuron with weights w₁, w₂ and threshold θ computes XOR:
1. (0,0) → 0 ⇒ 0 < θ, so **θ > 0**.
2. (1,0) → 1 ⇒ **w₁ ≥ θ**.  (0,1) → 1 ⇒ **w₂ ≥ θ**.
3. Adding: w₁ + w₂ ≥ 2θ > θ (since θ > 0).
4. But (1,1) → 0 needs **w₁ + w₂ < θ**. Contradiction ⇒ impossible.

Geometric reason: XOR's 1s are on one diagonal and 0s on the other; **no single straight line separates them** (not linearly separable).
~~~
   x₂                       x₂
   1 ┤ ●(0,1)=1   ○(1,1)=0     AND: one line separates ○○○ from ●  ✔
     │                         OR : one line separates ○ from ●●●  ✔
   0 ┤ ○(0,0)=0   ●(1,0)=1     XOR: ● on one diagonal, ○ on other
     └──┼──────────┼── x₁           → needs TWO lines             ✘
        0          1
~~~

### XOR with a two-layer MCP network
Idea: **XOR = (x₁ AND NOT x₂) OR (x₂ AND NOT x₁)**.

> [!example] Draw this in the exam
~~~
   x₁ ──(+1)──► Z₁ ◄──(−1)── x₂        Z₁ = x₁ AND NOT x₂   (θ = 1)
   x₁ ──(−1)──► Z₂ ◄──(+1)── x₂        Z₂ = x₂ AND NOT x₁   (θ = 1)
                │         │
              (+1)      (+1)
                └──► Y ◄──┘            Y  = Z₁ OR Z₂        (θ = 1)
~~~

| x₁ | x₂ | z₁_in = x₁ − x₂ | z₁ | z₂_in = −x₁ + x₂ | z₂ | y_in = z₁ + z₂ | **y** |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | **0** |
| 0 | 1 | −1 | 0 | 1 | 1 | 1 | **1** |
| 1 | 0 | 1 | 1 | −1 | 0 | 1 | **1** |
| 1 | 1 | 0 | 0 | 0 | 0 | 0 | **0** |

> [!success] Answer
> XOR is solved by hidden units Z₁, Z₂ (each one straight line) and an OR output that combines the two regions. **Hidden layers make non-linearly separable problems solvable.**

> [!tip] Remember
> - MCP: binary in/out, fixed weights, threshold θ, **no learning**.
> - Excitatory weight w > 0, inhibitory −p; absolute inhibition: θ > nw − p.
> - AND: w = 1, θ = 2. OR: w = 1, θ = 1. ANDNOT: (1, −1), θ = 1.
> - XOR is not linearly separable — prove with the 4 inequalities.
> - XOR = (x₁ ANDNOT x₂) OR (x₂ ANDNOT x₁) — a 2-layer network.

**Exam questions [predicted, not from a paper]**
- *(2) What is the McCulloch–Pitts neuron?* — First neuron model (1943): binary inputs, fixed excitatory/inhibitory weights, fires (1) if net input ≥ θ; no learning.
- *(14) Explain the MCP model and realise AND, OR and XOR.* — Architecture diagram + rules → AND/OR tables with θ justification → XOR impossibility proof + graph → 2-layer XOR network diagram + truth table → conclusion (need for hidden layers).

---

## 2.2 Hebb network

> [!note] Definition
> A **Hebb network** is a single-layer network trained by the **Hebb rule**: the weight between two units increases in proportion to the product of their activations, **Δwᵢ = xᵢ · y**. For supervised training, y is set to the target t.

**Architecture:** n input units + a bias unit (input always 1) → one output unit, bipolar step activation.
~~~
    1 ──(b)──┐
   x₁ ──(w₁)─┼──► [ y_in = b + Σ xᵢwᵢ ] ──► [ bipolar step ] ──► y
   x₂ ──(w₂)─┘
~~~

**Training algorithm**
1. Initialise all weights and bias to 0.
2. For each training pair s : t:
3. Set inputs xᵢ = sᵢ; set output y = t.
4. Update: **wᵢ(new) = wᵢ(old) + xᵢ·y**, **b(new) = b(old) + y**.
5. One pass over the data (one epoch) — done.

**Testing algorithm:** with the final weights, compute y_in = b + Σ xᵢwᵢ for each input, y = 1 if y_in ≥ 0 else −1; compare with targets.

**Why bipolar data (−1/+1), not binary (0/1)?** With binary data, any pair whose target is 0 gives Δw = x·0 = 0 — the net learns **nothing** from "no" examples. Binary AND: only (1,1)→1 updates, giving w = (1, 1), b = 1; then (0,0) gives y_in = 1 → wrong. Bipolar targets of −1 make "no" examples push weights the other way.

### Hebb net for AND (bipolar)

| Input (x₁, x₂, 1) | Target t | Δw₁ = x₁t | Δw₂ = x₂t | Δb = t | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|
| start | | | | | 0 | 0 | 0 |
| (1, 1, 1) | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| (1, −1, 1) | −1 | −1 | 1 | −1 | 0 | 2 | 0 |
| (−1, 1, 1) | −1 | 1 | −1 | −1 | 1 | 1 | −1 |
| (−1, −1, 1) | −1 | 1 | 1 | −1 | **2** | **2** | **−2** |

**Testing:** (1,1): 2+2−2 = 2 → 1 ✔ · (1,−1): −2 → −1 ✔ · (−1,1): −2 → −1 ✔ · (−1,−1): −6 → −1 ✔
**Decision line:** 2x₁ + 2x₂ − 2 = 0 → **x₂ = −x₁ + 1**.

### Hebb net for OR (bipolar)

| Input (x₁, x₂, 1) | t | Δw₁ | Δw₂ | Δb | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|
| start | | | | | 0 | 0 | 0 |
| (1, 1, 1) | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| (1, −1, 1) | 1 | 1 | −1 | 1 | 2 | 0 | 2 |
| (−1, 1, 1) | 1 | −1 | 1 | 1 | 1 | 1 | 3 |
| (−1, −1, 1) | −1 | 1 | 1 | −1 | **2** | **2** | **2** |

**Testing:** (1,1): 6 → 1 · (1,−1): 2 → 1 · (−1,1): 2 → 1 · (−1,−1): −2 → −1 — all ✔. **Decision line:** x₂ = −x₁ − 1.

> [!success] Answers
> AND: **w₁ = 2, w₂ = 2, b = −2**. OR: **w₁ = 2, w₂ = 2, b = 2**.

> [!tip] Remember
> - Hebb rule: **Δwᵢ = xᵢ·t, Δb = t**; start from 0; one epoch.
> - Use **bipolar** data — binary targets of 0 cause no learning.
> - No error is computed: Hebb doesn't check whether the output was right.
> - AND → (2, 2, −2); OR → (2, 2, 2).
> - Draw the decision line from b + w₁x₁ + w₂x₂ = 0.

**Exam questions [predicted, not from a paper]**
- *(2) State the Hebb rule.* — The weight between two neurons increases in proportion to the product of their activations: wᵢ(new) = wᵢ(old) + xᵢy.
- *(14) Explain Hebb network architecture, training and testing; design a Hebb net for AND with bipolar inputs and targets.* — Architecture diagram → algorithm steps → why bipolar → step table → final weights in a box → testing → decision line graph.

---

## 2.3 Perceptron network

> [!note] Definition
> A **perceptron** (Rosenblatt, 1958) is a single-layer **supervised** network with adjustable weights that updates its weights **only when its output is wrong**: **wᵢ(new) = wᵢ(old) + α·t·xᵢ**, b(new) = b(old) + α·t. It can learn any **linearly separable** classification.

**Architecture** (original Rosenblatt): sensory units → association units (fixed weights) → response unit (adjustable weights). In exams draw the simplified single layer:
~~~
  SENSORY (S)          ASSOCIATION (A)            RESPONSE (R)
  input layer   ──►    feature units     ──(w, adjustable)──►  output Y
  (retina)             (fixed weights)                         y = f(y_in)
~~~
**Activation with threshold θ** (Sivanandam):
y = 1 if y_in > θ · **0 if −θ ≤ y_in ≤ θ** (undecided band) · −1 if y_in < −θ

### Training algorithm (single output)
~~~
   ┌─────────────────────────────┐
   │ Init w, b (0 or small), α, θ│
   └──────────────┬──────────────┘
                  ▼
   ┌─────────────────────────────┐
   │ Take next pair s : t, x = s │◄──────────────┐
   └──────────────┬──────────────┘               │
                  ▼                              │
   ┌─────────────────────────────┐               │
   │ y_in = b + Σ xᵢwᵢ ; y = f() │               │
   └──────────────┬──────────────┘               │
                  ▼                              │
        ┌───────────────────┐  yes   ┌────────────────────────┐
        │     y ≠ t ?       │───────►│ wᵢ += α t xᵢ ; b += α t │
        └─────────┬─────────┘        └───────────┬────────────┘
                  │ no (no change)               │
                  ▼                              │
        ┌───────────────────┐   no               │
        │  end of epoch?    │────────────────────┤
        └─────────┬─────────┘                    │
                  ▼ yes                          │
        ┌───────────────────┐   yes              │
        │ any weight changed│────────────────────┘
        │ in this epoch?    │
        └─────────┬─────────┘
                  ▼ no
               STOP (trained)
~~~
**Multi-output model:** m output units Y₁…Yₘ, each with its own weights wᵢⱼ and bias bⱼ:
y_inⱼ = bⱼ + Σᵢ xᵢwᵢⱼ;  if yⱼ ≠ tⱼ: **wᵢⱼ += α tⱼ xᵢ**, bⱼ += α tⱼ. Each output is trained independently; stop when no weight in any output changes for a whole epoch.
~~~
   x₁ ──┬──(w₁₁)──► Y₁
        ╲ ╱(w₁₂)
        ╱ ╲(w₂₁)
   x₂ ──┴──(w₂₂)──► Y₂        (plus a bias bⱼ into every Yⱼ)
~~~
**Testing algorithm:** with final weights, compute y_in and y = f(y_in) for each test input; no updates.

**Perceptron convergence theorem:** if the training classes are **linearly separable**, the perceptron rule finds a separating weight vector in a **finite** number of updates. (If not separable — e.g. XOR — it never stops.)

### Worked numerical: perceptron for AND (bipolar), α = 1, θ = 0, w = b = 0

| Epoch | Input (x₁, x₂) | t | y_in | y | Update? | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|---|
| 1 | (1, 1) | 1 | 0 | 0 | yes: +(1, 1), +1 | 1 | 1 | 1 |
| 1 | (1, −1) | −1 | 1 | 1 | yes: +(−1, 1), −1 | 0 | 2 | 0 |
| 1 | (−1, 1) | −1 | 2 | 1 | yes: +(1, −1), −1 | 1 | 1 | −1 |
| 1 | (−1, −1) | −1 | −3 | −1 | no | 1 | 1 | −1 |
| 2 | (1, 1) | 1 | 1 | 1 | no | 1 | 1 | −1 |
| 2 | (1, −1) | −1 | −1 | −1 | no | 1 | 1 | −1 |
| 2 | (−1, 1) | −1 | −1 | −1 | no | 1 | 1 | −1 |
| 2 | (−1, −1) | −1 | −3 | −1 | no | 1 | 1 | −1 |

> [!success] Answer
> No change in epoch 2 ⇒ converged: **w₁ = 1, w₂ = 1, b = −1**. Decision line x₁ + x₂ − 1 = 0.

| | Hebb net | Perceptron |
|---|---|---|
| When weights change | Every pattern | **Only on error** |
| Update | Δw = x·t | Δw = α·t·x |
| Learning rate | none | α |
| Epochs | one | until no change |
| Guarantee | none | converges if linearly separable |

> [!tip] Remember
> - Update only when y ≠ t: wᵢ += α t xᵢ, b += α t.
> - Activation has an undecided band −θ ≤ y_in ≤ θ → output 0.
> - Stop when an entire epoch makes no change.
> - Multi-output = one perceptron per output, trained side by side.
> - Convergence theorem: linearly separable ⇒ finite steps. XOR ⇒ never.
> - AND (bipolar, α = 1, θ = 0) → w = (1, 1), b = −1 after 2 epochs.

**Exam questions [predicted, not from a paper]**
- *(2) State the perceptron convergence theorem.* — If the classes are linearly separable, the perceptron learning rule reaches a weight vector that classifies all training patterns correctly in a finite number of steps.
- *(14) Explain perceptron architecture and its training and testing algorithm for single- and multi-output networks. Train a perceptron for AND with bipolar inputs and targets.* — Architecture → activation with θ → flowchart → multi-output formulas + diagram → testing → epoch table → final weights boxed → convergence theorem + limitation.

---

## 2.4 Adaline (Adaptive Linear Neuron)

> [!note] Definition
> **Adaline** (Widrow & Hoff, 1960) is a single-unit network with bipolar inputs/outputs that, during training, uses the **linear (identity) output y_in** and adjusts weights by the **delta / LMS rule**, **Δwᵢ = α (t − y_in) xᵢ**, which minimises the squared error E = (t − y_in)². After training, a bipolar step on y_in gives the output.

**Architecture**
~~~
    1 ──(b)──┐
   x₁ ──(w₁)─┼──► [ y_in = b + Σ xᵢwᵢ ] ──┬──► [ bipolar step ] ──► y  (used in TESTING)
   x₂ ──(w₂)─┘                            │
                                          ▼
                              error = t − y_in  ──►  adjust w, b   (used in TRAINING)
~~~
Look at: the error is taken **before** the step function — that's the key difference from the perceptron.

### Training algorithm
1. Initialise weights and bias to small random values; choose α (Sivanandam heuristic: 0.1 ≤ n·α ≤ 1, n = number of inputs).
2. For each training pair s : t: set xᵢ = sᵢ; compute **y_in = b + Σ xᵢwᵢ**.
3. Update: **wᵢ += α (t − y_in) xᵢ**, **b += α (t − y_in)**.
4. After each epoch compute **E = Σ (t − y_in)²**.
5. Stop when the largest weight change is below a tolerance or E stops decreasing.

**Testing algorithm:** y_in = b + Σ xᵢwᵢ; **y = 1 if y_in ≥ 0, else −1**.

### Worked numerical: Adaline for OR (bipolar), w₁ = w₂ = b = 0.1, α = 0.1

| Input (x₁, x₂) | t | y_in | t − y_in | Δw₁ | Δw₂ | Δb | w₁ | w₂ | b | (t − y_in)² |
|---|---|---|---|---|---|---|---|---|---|---|
| (1, 1) | 1 | 0.3 | 0.7 | 0.07 | 0.07 | 0.07 | 0.17 | 0.17 | 0.17 | 0.49 |
| (1, −1) | 1 | 0.17 | 0.83 | 0.083 | −0.083 | 0.083 | 0.253 | 0.087 | 0.253 | 0.6889 |
| (−1, 1) | 1 | 0.087 | 0.913 | −0.0913 | 0.0913 | 0.0913 | 0.1617 | 0.1783 | 0.3443 | 0.8336 |
| (−1, −1) | −1 | 0.0043 | −1.0043 | 0.1004 | 0.1004 | −0.1004 | 0.2621 | 0.2787 | 0.2439 | 1.0086 |

**Epoch 1: E = 3.0211.** Epoch 2 (same steps) ends at w₁ = 0.3631, w₂ = 0.3880, b = 0.3362 with **E = 1.9384** — the error falls each epoch. Already after epoch 2 the step output is correct for all four inputs (y_in = 1.087, 0.311, 0.361, −0.415). With more epochs (α = 0.1, pattern-by-pattern) the weights settle near **(0.53, 0.56, 0.50)** and the epoch error near **1.38**; they hover around, but don't exactly reach, the least-squares solution **w₁ = w₂ = b = 0.5** (minimum E = 1). A smaller α (0.01) gets to (0.50, 0.51, 0.50). *(Checked in Python, 2026-12-14.)*

~~~
   E
  3.0 ┤ ●  epoch 1
      │
  1.9 ┤     ●  epoch 2
      │          ●
  1.38┤          ●━━●━━●━━  settles here (α = 0.1)
  1.0 ┤- - - - - - - - - - - true minimum (w = b = 0.5)
      └──┼──┼──┼──┼──┼──► epoch
~~~

| | Perceptron | Adaline |
|---|---|---|
| Error used | t − y (after step) | **t − y_in (before step)** |
| Updates when | only when wrong | every pattern (unless error is exactly 0) |
| Rule | Δw = α t x | Δw = α (t − y_in) x |
| What it minimises | number of errors (no explicit cost) | **squared error** (gradient descent) |
| Non-separable data | never converges | settles at the least-squares best fit |
| Activation in training | step | identity |

> [!tip] Remember
> - Adaline = linear unit + **delta (LMS / Widrow–Hoff) rule**.
> - Error is computed on y_in, before the step.
> - Δwᵢ = α (t − y_in) xᵢ; Δb = α (t − y_in).
> - Minimises E = Σ (t − y_in)² by gradient descent.
> - Test with a bipolar step on y_in.
> - OR example: E 3.02 → 1.94 after 2 epochs; converges towards (0.5, 0.5, 0.5).
> - Madaline = many Adalines in parallel + an output unit (beyond the syllabus line).

**Exam questions [predicted, not from a paper]**
- *(2) Differentiate perceptron and Adaline.* — Perceptron updates only on misclassification using t − y after the step; Adaline updates on every pattern using t − y_in before the step and minimises squared error (delta rule).
- *(14) Explain Adaline architecture, training and testing algorithm. Train Adaline for OR for one epoch (bipolar, w = b = 0.1, α = 0.1).* — Architecture diagram (error before the step) → algorithm → epoch table → E per epoch → testing → perceptron vs Adaline table.

---

## Unit II summary table

| | MCP | Hebb | Perceptron | Adaline |
|---|---|---|---|---|
| Year | 1943 | 1949 | 1958 | 1960 |
| Weights | fixed | learned | learned | learned |
| Data | binary | bipolar | binary/bipolar | bipolar |
| Rule | none | Δw = x t | Δw = α t x (if wrong) | Δw = α (t − y_in) x |
| Uses error? | — | no | yes, right/wrong | yes, its size |
| Activation | threshold | bipolar step | step with band θ | identity (train), step (test) |
| Stops | — | 1 epoch | no change | E small / Δw small |
| XOR? | only with 2 layers | no | no | no |

---
Next unit: [[NN-U3 - Quick Revision]] · Home: [[NN - Home]]
