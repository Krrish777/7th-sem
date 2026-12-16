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
priority: "P1 — very high"
past_paper_count: 16
prof_notes: "Unit II pp. 1–23"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# NN Unit II — Quick Revision: MCP, Hebb, Perceptron, Adaline

> [!info] Source and use
> Built from the professor's Unit II notes (pp. 1–23), in his order and notation (learning rate **α**, threshold **θ**, net input **y_in**). One sheet for the night before; the topic notes have the full answers. Asked: T-11771 (2025) Q1(c), Q1(d), Q4(a), Q4(b), Q5(a), Q5(b) · T-11680 Q1(b), Q1(e), Q4, Q5 · Pre-University Q1(c), Q1(d), Q4(a), Q4(b), Q5(a), Q5(b). See [[NN - Exam Analysis and Priorities]].

Back to [[NN - Home]] · Topics: [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]] · [[NN-U2-02 Hebb Network with AND and OR]] · [[NN-U2-03 Perceptron Network]] · [[NN-U2-04 Adaline]]

**Syllabus (word for word):** *"McCulloch and Pits Neural Network (MCP Model): Architecture, Solution of AND, OR, XOR function using MCP model, Hebb Model: Architecture, training and testing, Hebb network for AND, OR function. Supervised Learning Network: Architecture of Perceptron Network, training and Testing algorithm for single output and multi-output model. Adaptive Linear Neuron (Adaline): Architecture, training and Testing algorithm."*

## Unit II as one story (read this first)

All four models have the **same body**: weighted sum y_in = b + Σ xᵢwᵢ, then a threshold. Each one changes only **how the weights get set**:

```mermaid
flowchart LR
    A["M–P neuron (1943)<br/>weights designed by hand"] -->|"let the net learn"| B["Hebb net (1949)<br/>Δw = x·t, one pass, no error"]
    B -->|"correct mistakes"| C["Perceptron (Rosenblatt)<br/>Δw = α t x only if y ≠ t"]
    C -->|"use HOW wrong"| D["Adaline (1960)<br/>Δw = α (t − y_in) x, every pattern"]
    D -->|"push the error through hidden layers"| E["Backpropagation (Unit III)"]
```

| Model | What it learns from | Can it do XOR? | Applied-AI equivalent |
|---|---|---|---|
| M–P | Nothing (you choose w, θ) | Only with a hidden layer you design | A hand-written threshold rule |
| Hebb | Agreement of input and target | No (weights sum to 0) | Weights = Xᵀt, a raw correlation |
| Perceptron | Mistakes (right / wrong) | No: one line only | Mistake-driven online linear classifier |
| Adaline | Size of the error before the step | No: still one line | Linear regression + SGD on MSE, thresholded at 0 |

**The one fact behind every XOR question:** a single neuron's boundary w₁x₁ + w₂x₂ + b = 0 is **one straight line**, and XOR needs two. See the figures in [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]] Part 1.

## Which note answers which question
Every topic note has three parts: **Part 1 Understand it** (plain words + figures), **Part 2 the 14-mark answer** (one complete exam answer), **Part 3 shorter answers** (which sections to write for 7 marks, plus 2-mark answers). Nothing is written twice.

| Paper question | Write from |
|---|---|
| T-11680 Q4 MCP, AND, OR, XOR [14] | U2-01 Part 2, all of it |
| T-11680 Q5 supervised learning + perceptron [14] | [[NN-U3-01 Learning and Types of Learning]] §2 + U2-03 Part 3 list |
| T-11771 Q4(a) MCP architecture, AND and OR [7] | U2-01 Part 3 |
| T-11771 Q4(b) why XOR fails with MCP + Hebb, AND and OR [7] | U2-01 §10 + U2-02 Part 3 |
| T-11771 Q5(a) perceptron, single- and multi-output, testing [7] | U2-03 Part 3 |
| T-11771 Q5(b) Adaline + difference from perceptron rule [7] | U2-04 Part 3 |
| PU Q4(a) M–P design · Q4(b) Adaline epoch · Q5(a) Hebb AND · Q5(b) perceptron | U2-01 · U2-04 · U2-02 · U2-03 (each Part 3) |

## 1. McCulloch–Pitts neuron (prof p1–6)
- 1943; binary (fire 1 / not 0); directed weighted paths; excitatory **w** (all equal), inhibitory **−p** (p > 0; prof's typed "p < 0" is a slip); **fixed θ**; **no training**, weights by analysis.
- Fire if **y_in ≥ θ**. Absolute inhibition **θ > nw − p**. k inputs: **kw ≥ θ > (k − 1)w**.

| Gate | Weights | θ | Net inputs (11, 10, 01, 00) |
|---|---|---|---|
| AND | 1, 1 | 2 | 2, 1, 1, 0 |
| OR | 1, 1 | 1 | 2, 1, 1, 0 |
| ANDNOT (x₁x̄₂) | 1, −1 | 1 | 0, 1, −1, 0 |

- **XOR** = z₁ OR z₂, z₁ = x₁x̄₂ (w₁₁ = 1, w₂₁ = −1), z₂ = x̄₁x₂ (w₁₂ = −1, w₂₂ = 1), y: v₁ = v₂ = 1; **θ = 1** for Z₁, Z₂, Y. Needs an intermediate layer.
![[u2-01-xor-network.svg|520]]
- **Why one neuron can't:** θ > 0, w₁ ≥ θ, w₂ ≥ θ ⇒ w₁ + w₂ > θ, but (1,1) needs w₁ + w₂ < θ. Not linearly separable.

## 2. Hebb network (prof p7–12)
- Hebb 1949: learning = change in synaptic gap; neurons on together → weight up.
- **wᵢ(new) = wᵢ(old) + xᵢy, b(new) = b(old) + y**, y = t, start at 0, no α, one pass. Δw = xy.
- **Bipolar, not binary:** binary can't tell "input on, target off" from "both off" (xy = 0 in both).
- Algorithm: Step 0 w = 0 · Step 1 each s : t · Step 2 xᵢ = sᵢ · Step 3 y = t · Step 4 update w and b.
- Test (papers ask): y_in = b + Σ xᵢwᵢ; y = 1 if y_in ≥ 0 else −1.

| Function | Weights after patterns 1, 2, 3, 4 | Final (w₁, w₂, b) | Line |
|---|---|---|---|
| AND | (1,1,1), (0,2,0), (1,1,−1), (2,2,−2) | **(2, 2, −2)** | x₂ = −x₁ + 1 |
| OR | (1,1,1), (2,0,2), (1,1,3), (2,2,2) | **(2, 2, 2)** | x₂ = −x₁ − 1 |
| XOR | (−1,−1,−1), (0,−2,0), (−1,−1,1), (0,0,0) | (0, 0, 0): fails | none |

Separating line: **x₂ = (−w₁/w₂)x₁ − b/w₂**.

## 3. Perceptron (prof p13–20)
- Single-layer feed-forward; Rosenblatt (1962), Minsky–Papert (1969, 1988), Block (1962).
- Units: **sensory** (input) → **associator** (hidden; fixed random weights 1, 0, −1; binary) → **response** (output; 1, 0, −1).
- **f(y_in) = 1 if y_in > θ; 0 if −θ ≤ y_in ≤ θ; −1 if y_in < −θ.**
- **If y ≠ t: wᵢ(new) = wᵢ(old) + αtxᵢ, b(new) = b(old) + αt; else no change.** (Prof's typed key point 9 drops t; write it.)
- Single output: Step 0 w, b = 0, 0 < α ≤ 1 (α = 1) · 1 loop · 2 each s : t · 3 xᵢ = sᵢ · 4 y_in = b + Σ xᵢwᵢ, y = f(y_in) · 5 update if y ≠ t · 6 stop when no weight changes.
- Multi-output: y_inj = bⱼ + Σ xᵢwᵢⱼ; if tⱼ ≠ yⱼ: wᵢⱼ += αtⱼxᵢ, bⱼ += αtⱼ.
- Test: weights from training; y_in = b + Σ xᵢwᵢ; apply f.
- **Convergence theorem:** if a solution W exists (linearly separable), the rule reaches it from any start in a finite number of steps.
- 2-D regions: w₁x₁ + w₂x₂ + b > θ → +1; < −θ → −1; between → 0 (θ non-negative).

## 4. Adaline (prof p21–23)
- Single **linear** unit (Widrow–Hoff 1960); bipolar inputs and target; one output; bias from a unit at 1; trained by **delta / LMS / Widrow–Hoff** rule, minimising mean squared error.
- **Δwᵢ = α(t − y_in)xᵢ, Δb = α(t − y_in)**; several outputs Δwᵢⱼ = α(tⱼ − y_inj)xᵢ.
- Algorithm: Step 0 random non-zero w, b; set α (0.1–1.0) · 1 loop · 2 each bipolar s : t · 3 xᵢ = sᵢ · 4 y_in = b + Σ xᵢwᵢ · 5 update · 6 stop when the largest weight change < tolerance.
- Test: y = 1 if y_in ≥ 0, else −1.
- PU Q4(b), bipolar OR, w = b = 0.1, α = 0.2, epoch 1 → **(0.4285, 0.4893, 0.3555)**, E = 3.0971 (all four correct on test).

| Basis | Perceptron rule | Delta (Adaline) rule |
|---|---|---|
| Origin | Hebbian assumption | Gradient descent |
| Error | t − y | t − y_in |
| Updates | Only when y ≠ t | Every pattern |
| Convergence | Finite steps if separable | Asymptotic (minimum MSE) |

## Unit II in one table

| | M–P | Hebb | Perceptron | Adaline |
|---|---|---|---|---|
| Learning | None (analysis) | Δwᵢ = xᵢy | Δwᵢ = αtxᵢ if y ≠ t | Δwᵢ = α(t − y_in)xᵢ |
| Data | Binary | Bipolar | Binary/bipolar, t = ±1 | Bipolar |
| Activation | Step at θ | Step (test) | 1 / 0 / −1 with θ band | Linear in training, step in test |
| Start weights | Chosen | Zero | Zero (any) | Random, not zero |
| Stop | — | One pass | No weight change | Δw below tolerance |

---
Previous unit: [[NN-U1 - Quick Revision]] · Next unit: [[NN-U3 - Quick Revision]] · Home: [[NN - Home]]
