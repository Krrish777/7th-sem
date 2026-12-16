---
type: "topic"
subject: "Neural Networks"
unit: 2
syllabus_topics:
  - "Adaptive Linear Neuron (Adaline): Architecture, training and Testing algorithm"
priority: "P1 — asked in both GU papers"
past_paper_count: 3
prof_notes: "Unit II pp. 21–23"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 2 · Topic 4: Adaline

> [!danger] ⭐ P1. Asked in all three papers
> **T-11771 (2025) Q5(b) [7]:** Adaline model, architecture, training and testing; how it differs from the perceptron rule. **T-11680 Q1(e) [2]:** describe Adaline. **Pre-University:** Q4(b) train Adaline for bipolar OR, first epoch [7] · Q1(d) perceptron rule vs delta rule [2].
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U2 - Quick Revision]]

**Builds on:** [[NN-U2-03 Perceptron Network]] (error-driven updates). **The rule on its own:** [[NN-U3-05 Delta Learning Rule]] (Unit III). **Leads to:** [[NN-U3-07 Backpropagation Network Architecture and Algorithm]]: backpropagation is this same rule pushed through hidden layers.

---

## Part 1 · Understand it first

### The problem with the perceptron
The perceptron only knows "right" or "wrong". If the net input is 0.01 when it should be +1, that counts as *right* and nothing is learned, even though the answer is fragile. If it is wrong, the correction has the same size whether it was badly wrong or barely wrong. It also stops at the *first* line that works, not the best one.

### Adaline's idea (Widrow and Hoff, 1960)
**Measure the error before the step, as a number.** During training, treat the neuron as purely linear: compare the raw net input y_in with the target t (±1) and reduce the **squared error (t − y_in)²**. Use the step function only at test time, to turn y_in into ±1.

> [!tip] In terms you already know
> During training Adaline **is linear regression on ±1 labels, trained by SGD with batch size 1**, using mean squared error. Testing just thresholds the regression output at 0. The "delta rule" is exactly the gradient an autograd library would compute for a single linear layer with MSE loss.

### Where Δwᵢ = α(t − y_in)xᵢ comes from (no skipped steps)
1. **Error for one pattern:** E = ½ (t − y_in)², with y_in = b + Σ xᵢwᵢ. (The ½ only makes the maths tidy.)
2. **How does E change if wᵢ changes a little?** Changing wᵢ by a small amount changes y_in by xᵢ times that amount. E depends on y_in through (t − y_in)², whose slope with respect to y_in is −(t − y_in). Multiply the two effects (chain rule): **∂E/∂wᵢ = −(t − y_in) · xᵢ**.
3. **Go downhill:** to reduce E, move wᵢ against the slope by a small step α: Δwᵢ = −α · ∂E/∂wᵢ = **α (t − y_in) xᵢ**. For the bias, xᵢ = 1, so Δb = α (t − y_in).

That is the **delta rule** (also called **LMS** or the **Widrow–Hoff rule**). "Delta" = the error t − y_in.

> [!info] Unit III writes it as δw = α xᵢ (t − y) y′. It's the same rule.
> [[NN-U3-05 Delta Learning Rule]] allows any smooth activation f, so its error carries the slope y′ = f′(y_in). Adaline's training activation is linear (y = y_in), whose slope is 1, so (t − y)·y′ becomes t − y_in. Same rule, special case.

### Picture it: rolling down a bowl
Plotted against the weights, total squared error is a **bowl** (a parabola in 1-D). Each update steps downhill. The step size is proportional to the error, so steps are big when far from the bottom and shrink near it. That is why Adaline **converges gradually (asymptotically)** and stops on a tolerance, never on "zero mistakes".

![[u2-04-mse-bowl.svg|480]]

**Why the error must be taken before the step:** if you measured the error after the step (t − y, with y = ±1), the error plotted against the weights would be a **staircase**: flat almost everywhere, then a sudden jump. A flat surface has no slope, so gradient descent has nothing to follow. Measured on y_in, the error is a smooth bowl, so every point has a downhill direction.

Too large an α overshoots the bottom and can bounce out of the bowl; that is why α is kept small (the professor gives 0.1 to 1.0).

### The one-picture difference from the perceptron
Both have the same body: weighted sum, then step. The only difference is **where the error is measured**.

![[u2-04-error-tap.svg|620]]

### Walk through the first row of the PU numerical
Bipolar OR, w₁ = w₂ = b = 0.1, α = 0.2. Pattern (1, 1), t = 1: y_in = 0.1 + 0.1 + 0.1 = 0.3. The answer would already be "correct" after the step (0.3 ≥ 0), so **a perceptron would not update**. Adaline sees the error 1 − 0.3 = 0.7 and moves every weight by 0.2 × 0.7 × 1 = 0.14, giving 0.24 each. It keeps pulling y_in towards the target, not just across the line.

### Why it matters
This "error × input" update is the seed of **backpropagation** (Unit III): with hidden layers, the chain rule carries the δ backwards layer by layer. It is also why Adaline still gives a sensible best-fit line when the classes **can't** be perfectly separated, where the perceptron would never stop.

---

## Part 2 · The 14-mark answer

> [!question] Typical 14-mark form (T-11771 Q5(b) expanded; PU Q4(b) numerical included)
> Explain the ADALINE model: its architecture, training and testing algorithm, and how it differs from the perceptron learning rule.

*Page plan (about 6 pages, 5 diagrams):* p1 §1–3 · p2 §4–5 · p3 §6–7 · p4 §8 + bowl · p5 §9 · p6 §10–12.

### 1. Introduction
Adaline (**Ada**ptive **Lin**ear N**e**uron) was developed by **Bernard Widrow and Marcian Hoff in 1960**. Units with a linear activation are called linear units, and a network with a single linear unit is called an Adaline. It is trained by the **delta rule** (LMS / Widrow–Hoff), which minimises the mean squared error between the net input and the target. Its rule is the basis of the generalised delta rule used in back-propagation.

### 2. Definition
> [!note] Definition
> **Adaline** is a network with a **single linear unit**: it uses **bipolar** inputs and target, **adjustable weights**, a **bias** that acts as a weight from a unit whose activation is always 1, and **only one output unit**. It is trained by the **delta rule Δwᵢ = α(t − y_in)xᵢ**, which **minimises the mean squared error** between the net input and the target.

### 3. Key features (professor's points)
1. Its input–output relationship is **linear** during training.
2. **Bipolar** activation for the inputs and the target.
3. The weights between input and output are **adjustable**; the bias is an adjustable weight on a constant input of 1.
4. **Only one output unit.**
5. Trained by the **delta / LMS / Widrow–Hoff rule**, which minimises the mean squared error.
6. The delta rule is like the perceptron rule but has a different origin: the perceptron rule comes from the **Hebbian assumption**, the delta rule from **gradient descent**, and it can be generalised to more layers.

### 4. Delta rule (single output unit)
The delta rule updates the weights to **minimise the difference between the net input to the output unit and the target**, reducing the error for each pattern, one at a time.

**Δwᵢ = α (t − y_in) xᵢ,  Δb = α (t − y_in),  with y_in = b + Σ xᵢwᵢ**

For several output units (weight from input i to output j): **Δwᵢⱼ = α (tⱼ − y_inj) xᵢ**.

**Origin:** for one pattern E = (t − y_in)², so ∂E/∂wᵢ = −2(t − y_in)xᵢ. Stepping against the gradient gives Δwᵢ = α(t − y_in)xᵢ (the 2 is absorbed in α). The perceptron rule stops after a finite number of steps; gradient descent **converges asymptotically**.

### 5. Architecture (Fig. 3-5) ✏️ Diagram 1

![[u2-04-adaline-model.svg|720]]

- A **single neuron** receives inputs X₁ … Xₙ and a **bias** unit (input 1).
- Inputs are **+1 or −1**; weights are trainable, can be positive or negative, and start as **small random values**.
- **Summing unit:** y_in = b + Σ xᵢwᵢ.
- **Quantizer** (activation) turns y_in into the output **+1 or −1**.
- **Learning supervisor:** the **output error generator** compares the target t with **y_in** (before the quantizer), giving e = t − y_in, and the **adaptive algorithm** adjusts the weights by the delta rule.

### 6. Training flowchart (Fig. 3-6) ✏️ Diagram 2

```mermaid
flowchart TD
    A(["Start"]) --> B["Set initial weights, bias and learning rate: w, b, α"]
    B --> C["Input the specified tolerance error Eₛ"]
    C --> D{"For each training pair s : t"}
    D -- "Yes" --> E["Activate input units: xᵢ = sᵢ"]
    E --> F["Net input: y_in = b + Σ xᵢwᵢ"]
    F --> G["wᵢ(new) = wᵢ(old) + α(t − y_in)xᵢ<br/>b(new) = b(old) + α(t − y_in)"]
    G --> H["Error: E = Σ (t − y_in)²"]
    H --> D
    D -- "No (epoch over)" --> I{"E ≤ Eₛ ?"}
    I -- "No" --> D
    I -- "Yes" --> J(["Stop"])
```

The weights change for **every** pattern. Training stops when the error reaches the tolerance. (The professor's figure writes "Eᵢ = Eₛ"; in practice stop when Eᵢ ≤ Eₛ.)

### 7. Training algorithm
- **Step 0:** Set weights and bias to **small random values (not zero)**; set the learning rate α (0.1 ≤ α ≤ 1.0).
- **Step 1:** While the stopping condition is false, perform Steps 2–6.
- **Step 2:** For each **bipolar** training pair s : t, perform Steps 3–5.
- **Step 3:** Set the input activations: **xᵢ = sᵢ**.
- **Step 4:** Net input: **y_in = b + Σᵢ xᵢwᵢ**.
- **Step 5:** Update: **wᵢ(new) = wᵢ(old) + α(t − y_in)xᵢ**; **b(new) = b(old) + α(t − y_in)**.
- **Step 6:** If the **largest weight change** in the epoch is smaller than a specified tolerance (or E ≤ Eₛ), stop; else continue.

### 8. Testing algorithm
After training, Adaline classifies patterns with a **step function**.
- **Step 0:** Initialise the weights with the trained values.
- **Step 1:** For each bipolar input vector x, perform Steps 2–4.
- **Step 2:** Set the input activations to x.
- **Step 3:** y_in = b + Σ xᵢwᵢ.
- **Step 4:** **y = 1 if y_in ≥ 0; y = −1 if y_in < 0.**

### 9. Worked example: bipolar OR, first epoch (PU Q4(b)) ✏️ Diagram 3 (bowl)
Given w₁ = w₂ = b = 0.1, α = 0.2 (the paper writes η). For each row: y_in = b + x₁w₁ + x₂w₂; e = t − y_in; Δw₁ = αex₁, Δw₂ = αex₂, Δb = αe.

**Row 1 in full:** y_in = 0.1 + 0.1(1) + 0.1(1) = 0.3; e = 1 − 0.3 = 0.7; Δw₁ = Δw₂ = Δb = 0.2 × 0.7 = 0.14 → w₁ = w₂ = b = 0.24.

| x₁ | x₂ | t | y_in | e = t − y_in | Δw₁ | Δw₂ | Δb | w₁ | w₂ | b | e² |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 0.3000 | 0.7000 | 0.1400 | 0.1400 | 0.1400 | 0.2400 | 0.2400 | 0.2400 | 0.4900 |
| 1 | −1 | 1 | 0.2400 | 0.7600 | 0.1520 | −0.1520 | 0.1520 | 0.3920 | 0.0880 | 0.3920 | 0.5776 |
| −1 | 1 | 1 | 0.0880 | 0.9120 | −0.1824 | 0.1824 | 0.1824 | 0.2096 | 0.2704 | 0.5744 | 0.8317 |
| −1 | −1 | −1 | 0.0944 | −1.0944 | 0.2189 | 0.2189 | −0.2189 | 0.4285 | 0.4893 | 0.3555 | 1.1977 |

**After epoch 1: w₁ = 0.4285, w₂ = 0.4893, b = 0.3555; E = Σe² = 3.0971.** Test with y = 1 if y_in ≥ 0: y_in = 1.2733, 0.2947, 0.4163, −0.5622 → 1, 1, 1, −1, all equal to the targets. Further epochs keep reducing E towards its minimum (draw the bowl from Part 1 to show this).

### 10. How Adaline (delta rule) differs from the perceptron rule ✏️ Diagram 4 (where the error is taken)

| Basis | Perceptron learning rule | Adaline / delta (LMS) rule |
|---|---|---|
| Origin | Hebbian assumption | Gradient descent |
| Error used | t − y (after the step) | **t − y_in** (net input, before the quantizer) |
| When weights change | Only if y ≠ t | Every pattern (whenever t ≠ y_in) |
| Update | wᵢ += α t xᵢ | wᵢ += α (t − y_in) xᵢ |
| Activation in training | Step with θ band (1, 0, −1) | Linear (identity); step only when testing |
| Minimises | Number of misclassifications | Mean squared error |
| Convergence | Finite steps, if linearly separable | Asymptotic; best least-squares fit even if not separable |
| Initial weights | Any (usually zero) | Small random, not zero |
| Stopping | No weight change in an epoch | Largest Δw (or E) below tolerance |
| More layers | No | Generalises (leads to back-propagation) |

Draw the two-row "where the error is taken" figure from Part 1 beside this table.

### 11. Advantages, limitations, applications

| Advantages | Limitations |
|---|---|
| Uses the size of the error: smooth, stable learning | Still one linear unit: cannot solve XOR |
| Works (best fit) even when classes overlap | Converges only asymptotically; needs a tolerance |
| Basis of the delta rule and back-propagation | Choice of α matters (too large overshoots) |
| Simple per-pattern updates | Needs bipolar data and random initial weights |

**Applications:** adaptive filtering and noise / echo cancellation (Widrow's own use), simple pattern classification, and as the building block of **Madaline** (many Adalines).

### 12. Conclusion
Adaline is a single linear unit with bipolar inputs, adjustable weights and bias, a quantizer for the output, and a learning supervisor that computes e = t − y_in. It is trained by the delta rule, wᵢ(new) = wᵢ(old) + α(t − y_in)xᵢ, which performs gradient descent on the mean squared error and updates on every pattern. Testing applies a step at 0. Unlike the perceptron, which uses the thresholded output, updates only on mistakes and stops in finite steps, Adaline uses the error before the threshold, converges gradually to the least-error weights, and leads directly to back-propagation.

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · T-11771 Q5(b): Adaline model, architecture, training and testing, difference from the perceptron rule
§1, §2, §5 (diagram + bullets), §7, §8, a six-row version of the §10 table (origin, error used, when weights change, update, minimises, convergence), §12.

### 7 marks · PU Q4(b): train Adaline for bipolar OR, first epoch
§2, §5 diagram, §4 formula, §7 steps, then **§9 in full** (row 1 written out, the table, the epoch-1 result, the test), plus two lines of §12.

### 2 marks · T-11680 Q1(e): Describe the Adaptive Linear Neuron
Adaline (Widrow and Hoff, 1960) is a network with a single linear unit: bipolar inputs and target, adjustable weights, a bias (weight from a unit always at 1), and one output unit. It is trained by the delta / LMS / Widrow–Hoff rule, wᵢ(new) = wᵢ(old) + α(t − y_in)xᵢ, which minimises the mean squared error between the net input and the target. Training starts from small random weights and stops when the largest weight change is below a tolerance. Testing: y = 1 if y_in ≥ 0, else −1. *Draw: inputs → Σ → quantizer → y, with e = t − y_in fed back.*

### 2 marks · PU Q1(d): Difference between the perceptron learning rule and the delta learning rule
This one is answered once, in Unit III: [[NN-U3-05 Delta Learning Rule]] ("Pre-University Q1(d)"). If you want the Unit II angle, add one line: the perceptron takes its error after the step (t − y, only when wrong), the delta rule before it (t − y_in, every pattern). See the "where the error is taken" figure in Part 1.

> [!tip] Remember
> - Adaline = one linear unit, bipolar, one output, bias from a unit at 1 (Widrow–Hoff 1960).
> - Δwᵢ = α(t − y_in)xᵢ, Δb = α(t − y_in); multi-output Δwᵢⱼ = α(tⱼ − y_inj)xᵢ.
> - Error taken **before** the quantizer · update every pattern · random non-zero start · α 0.1–1.0 · stop on tolerance.
> - Test: y = 1 if y_in ≥ 0 else −1.
> - PU epoch 1 (w = b = 0.1, α = 0.2): (0.4285, 0.4893, 0.3555), E = 3.0971.

---
Previous: [[NN-U2-03 Perceptron Network]] · Next: [[NN-U3-01 Learning and Types of Learning]] · [[NN-U2 - Quick Revision]]
