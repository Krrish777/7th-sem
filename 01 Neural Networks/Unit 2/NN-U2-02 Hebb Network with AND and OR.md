---
type: "topic"
subject: "Neural Networks"
unit: 2
syllabus_topics:
  - "Hebb Model: Architecture, training and testing"
  - "Hebb network for AND, OR function"
priority: "P1 — asked in both GU papers"
past_paper_count: 3
prof_notes: "Unit II pp. 7–12"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 2 · Topic 2: Hebb Network with AND and OR

> [!danger] ⭐ P1. Asked in all three papers
> **T-11771 (2025) Q4(b) [7]:** why XOR fails with MCP + Hebb model (architecture, training, testing) + Hebb net for AND and OR. **T-11680 Q1(b) [2]:** Hebb network for AND. **Pre-University Q5(a) [7]:** Hebb architecture, training, testing; bipolar AND step by step.
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U2 - Quick Revision]]

**Builds on:** [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]] (a neuron = one straight line). **Same idea as a rule:** [[NN-U3-02 Hebbian Learning Rule]] (Unit III). **Leads to:** [[NN-U2-03 Perceptron Network]], which adds an error check.

---

## Part 1 · Understand it first

### The problem
In the M–P neuron *you* had to work out every weight. We want the network to **find the weights itself from examples**. Hebb's net is the simplest way to do that.

### Hebb's idea (1949)
Donald Hebb guessed how real brains learn: if neuron A keeps taking part in firing neuron B, the connection A → B gets stronger. The usual slogan is **"cells that fire together, wire together"** (coined later, not Hebb's own words; in the exam quote Hebb's statement from §2). In maths: make the weight change equal to **input × output**:

**Δwᵢ = xᵢ · y,  Δb = y**

During training the output is simply **set to the target** (y = t). So the rule says: for each example, push each weight in the direction "this input agreed with the answer" (both +1 or both −1, so the product is +1) or "this input disagreed" (product −1).

### The insight that makes it click: the weights are just a sum
Start at zero and add Δw for every example. After one pass:

**wᵢ = Σ (over all patterns) xᵢ · t,  b = Σ t**

So each weight just counts **how often input i agrees with the target, minus how often it disagrees**. Do it for bipolar AND in your head:

| Pattern (x₁, x₂) | t | x₁·t | x₂·t | t (bias) |
|---|---|---|---|---|
| (1, 1) | 1 | 1 | 1 | 1 |
| (1, −1) | −1 | −1 | 1 | −1 |
| (−1, 1) | −1 | 1 | −1 | −1 |
| (−1, −1) | −1 | 1 | 1 | −1 |
| **Sum = final weights** | | **2** | **2** | **−2** |

Same answer as the professor's step-by-step table (2, 2, −2), without the bookkeeping. It also shows that **the order of the patterns does not matter**.

> [!tip] In terms you already know
> This is a dot product between each feature column and the label column: an un-normalised correlation (Xᵀt). There is **no loss and no error signal**. The net never checks whether it is already right; it adds up agreement and stops after one pass.

### Why the professor insists on bipolar (+1/−1) data
With binary 0/1 data, the product xᵢ·t is 0 whenever the input **or** the target is 0. So every example whose answer is 0 teaches nothing, and the net only learns from rows where everything is 1. Binary AND learns only from (1, 1), ends at w₁ = w₂ = b = 1, and then fires for **every** input (y_in = 1, 2, 2, 3). With −1 in place of 0, "input on, target off" gives −1 and "both off" gives +1: every row now counts.

### Why Hebb fails on XOR, in one line
For XOR, input x₁ agrees with the target exactly as often as it disagrees, and so does x₂ (and the targets are balanced), so every sum is **0**: w₁ = w₂ = b = 0. Neither input on its own tells you anything about XOR, and a correlation rule can only use what each input says on its own. (Deeper reason: XOR is not linearly separable, see [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]].)

### Watch the line move
Each update moves the decision line w₁x₁ + w₂x₂ + b = 0. For AND it starts by cutting off only (−1, −1), swings to the x₁-axis, and ends at x₂ = −x₁ + 1, where only (1, 1) is on the + side.

![[u2-02-hebb-lines.svg|640]]

---

## Part 2 · The 14-mark answer

> [!question] Typical 14-mark form (PU Q5(a) / T-11771 Q4(b) Hebb part, expanded)
> Describe the Hebb learning model: architecture, training and testing algorithms. Illustrate the Hebb network for AND and OR functions.

*Page plan (about 6 pages, 5 diagrams):* p1 §1–4 · p2 §5–6 · p3 §7–8 · p4 §9 · p5 §10–11 · p6 §12–14.

### 1. Introduction
The Hebb network is the simplest neural network that **learns** its weights. It is based on the learning principle stated by **Donald Hebb (1949)**: in the brain, learning happens by a **change in the synaptic gap**. Unlike the M–P neuron, whose weights are designed by analysis, the Hebb net obtains its weights from training pairs in a single pass. It is used for pattern association, pattern categorisation and pattern classification.

### 2. Hebb's statement and definition
*"When an axon of cell A is near enough to excite cell B, and repeatedly or permanently takes place in firing it, some growth process or metabolic change takes place in one or both the cells such that A's efficiency, as one of the cells firing B, is increased."*

> [!note] Definition
> A **Hebb network** is a single-layer network trained by the **Hebb rule**: the weight change equals the **product of the input and the learning signal (the output)**. If two interconnected neurons are "on" together, the weight between them increases. During training the output is set to the target (y = t).

### 3. Hebb learning rule
**wᵢ(new) = wᵢ(old) + xᵢ y,  b(new) = b(old) + y**   (vector form: w(new) = w(old) + x y, i.e. Δw = x y)

There is no learning rate, the weights start at zero, and one pass over the data is enough. Summed over one pass, wᵢ = Σ xᵢt and b = Σ t.

### 4. Why bipolar data is used
The update xᵢy cannot tell apart (1) input "on", target "off" and (2) input and target both "off" when the data is binary: the product is 0 in both cases, so nothing is learned from patterns with target 0. **Training with bipolar data is advantageous.**

| Case | Binary x, y | Δw = xy | Bipolar x, y | Δw = xy |
|---|---|---|---|---|
| Input on, target off | 1, 0 | 0 | 1, −1 | −1 |
| Both off | 0, 0 | 0 | −1, −1 | +1 |

(Binary AND trained by Hebb ends at w₁ = w₂ = b = 1 and fires for every input; bipolar AND is correct.)

### 5. Architecture ✏️ Diagram 1

![[u2-02-hebb-net.svg|520]]

- **Input units X₁ … Xₙ** with identity activation (xᵢ = sᵢ).
- **Bias unit** with constant input 1 and weight b.
- **One output unit Y**, whose activation is clamped to the target during training (y = t).
- One layer of adjustable weights w₁ … wₙ: a single-layer feed-forward net.

### 6. Flowchart of training (Fig. 2-21) ✏️ Diagram 2

```mermaid
flowchart TD
    A(["Start"]) --> B["Initialize weights: wᵢ = 0, b = 0"]
    B --> C{"For each training pair s : t"}
    C -- "Yes" --> D["Activate input units: xᵢ = sᵢ"]
    D --> E["Activate output unit: y = t"]
    E --> F["Weight update: wᵢ(new) = wᵢ(old) + xᵢ y"]
    F --> G["Bias update: b(new) = b(old) + y"]
    G --> C
    C -- "No (all pairs done)" --> H(["Stop"])
```

One pass over the pairs; there is no error check and no loop over epochs. (The textbook figure draws no return arrow; the "G → For each" arrow here only means "take the next pair". You may draw it that way.)

### 7. Training algorithm
- **Step 0:** Initialise the weights to zero: wᵢ = 0 for i = 1 to n; b = 0.
- **Step 1:** Perform Steps 2–4 for each training input vector and target pair **s : t**.
- **Step 2:** Set the input activations (identity function): **xᵢ = sᵢ**.
- **Step 3:** Set the output activation: **y = t**.
- **Step 4:** Adjust weights and bias: **wᵢ(new) = wᵢ(old) + xᵢy**; **b(new) = b(old) + y**.

### 8. Testing algorithm
- **Step 0:** Use the final weights and bias from training.
- **Step 1:** For each input vector x, do Steps 2–4.
- **Step 2:** Set the input activations xᵢ.
- **Step 3:** Net input **y_in = b + Σ xᵢwᵢ**.
- **Step 4:** Output **y = 1 if y_in ≥ 0, else −1**; compare with the target.

(The testing steps are asked in the papers but are not written in the professor's notes. This is the standard form.)

### 9. Hebb net for AND (bipolar inputs and targets) ✏️ Diagram 3
Data (Table 9): [x₁ x₂ b] → t: [1 1 1] → 1; [1 −1 1] → −1; [−1 1 1] → −1; [−1 −1 1] → −1. Start w₁ = w₂ = b = 0.

| x₁ | x₂ | b | y = t | Δw₁ = x₁y | Δw₂ = x₂y | Δb = y | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 1 | −1 | 1 | −1 | −1 | 1 | −1 | 0 | 2 | 0 |
| −1 | 1 | 1 | −1 | 1 | −1 | −1 | 1 | 1 | −1 |
| −1 | −1 | 1 | −1 | 1 | 1 | −1 | **2** | **2** | **−2** |

**Working for the first two rows:** pattern 1: Δw₁ = 1 × 1 = 1, Δw₂ = 1 × 1 = 1, Δb = 1 → (1, 1, 1). Pattern 2: Δw₁ = 1 × (−1) = −1, Δw₂ = (−1) × (−1) = 1, Δb = −1 → (0, 2, 0).

**Separating line after each pattern:** x₂ = (−w₁/w₂)x₁ − b/w₂
- After pattern 1: x₂ = −x₁ − 1 (cuts off only (−1, −1)).
- After pattern 2: x₂ = 0 (top two points on the + side).
- After patterns 3 and 4: **x₂ = −x₁ + 1** (only (1, 1) on the + side).

Draw the figure in Part 1 (the first three panels), or at least the final panel. **Final weights: w₁ = 2, w₂ = 2, b = −2.**

**Testing:** y_in = −2 + 2x₁ + 2x₂ = 2, −2, −2, −6 → y = 1, −1, −1, −1 = targets ✔. Final net: draw Diagram 1 with b = −2, w₁ = 2, w₂ = 2.

### 10. Hebb net for OR (bipolar) ✏️ Diagram 4
Data (Table 11): [1 1 1] → 1; [1 −1 1] → 1; [−1 1 1] → 1; [−1 −1 1] → −1. Start at zero.

| x₁ | x₂ | b | y = t | Δw₁ | Δw₂ | Δb | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 1 | −1 | 1 | 1 | 1 | −1 | 1 | 2 | 0 | 2 |
| −1 | 1 | 1 | 1 | −1 | 1 | 1 | 1 | 1 | 3 |
| −1 | −1 | 1 | −1 | 1 | 1 | −1 | **2** | **2** | **2** |

Separating line: x₂ = (−2/2)x₁ − 2/2 = **−x₁ − 1**; only (−1, −1) lies on the − side (last panel of the figure). **Final weights: w₁ = 2, w₂ = 2, b = 2.** Testing: y_in = 6, 2, 2, −2 → 1, 1, 1, −1 ✔.

### 11. Limitation shown on XOR
Data (Table 13): [1 1 1] → −1; [1 −1 1] → 1; [−1 1 1] → 1; [−1 −1 1] → −1. The weight changes are (−1, −1, −1), (1, −1, 1), (−1, 1, 1) and (1, 1, −1), which sum to **w₁ = w₂ = b = 0**. Every y_in = 0, so the net cannot classify XOR: XOR is not linearly separable, and no single-layer net can represent it.

### 12. Features, advantages and limitations
1. Single layer of weights, one output unit, bias from a unit fixed at 1.
2. No error is computed: weights change for every pattern, right or wrong.
3. One pass; no learning rate; weights start at zero; pattern order does not matter.
4. Local: each weight uses only its own input and the output.

| Advantages | Limitations |
|---|---|
| Very simple; one pass over the data | No error correction, no convergence guarantee |
| Biologically motivated (synaptic change) | Fails with binary data |
| No learning rate to tune | Cannot learn XOR (weights cancel to 0) |
| Basis of associative memory (Unit IV) | Weights can grow without limit with more data |

### 13. Comparison

| Basis | M–P neuron | Hebb network | Perceptron |
|---|---|---|---|
| Weights | Fixed by analysis | Learned | Learned |
| Rule | None | Δwᵢ = xᵢt | Δwᵢ = αtxᵢ, only if y ≠ t |
| Uses an error? | No | No | Yes |
| Data | Binary | Bipolar | Binary or bipolar |
| Passes | None | One | Until no weight changes |

### 14. Conclusion
The Hebb network turns Hebb's principle into the rule wᵢ(new) = wᵢ(old) + xᵢy with y = t, learning in one pass from zero weights. With bipolar data it learns AND (2, 2, −2; line x₂ = −x₁ + 1) and OR (2, 2, 2; line x₂ = −x₁ − 1) correctly. Binary data wastes patterns with target 0, and XOR's weights cancel to zero, so the Hebb net is limited to simple linearly separable problems and has no error correction. The perceptron adds that correction.

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · T-11771 Q4(b): why XOR fails with MCP + the Hebb model with AND and OR
- **XOR part (½ page):** §10 of [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]] (the four inequalities + the XOR square).
- **Hebb part:** §2 definition, §3 rule, §5 diagram, §7 training, §8 testing, §9 AND table + final line, §10 OR result (final weights and line only), §14 conclusion.

### 7 marks · PU Q5(a): Hebb architecture, training, testing; bipolar AND step by step
§1, §2, §4 (one line), §5, §7, §8, then **§9 in full** (the working for every row, the table, the three lines and the test), §14.

### 2 marks · T-11680 Q1(b): Explain the Hebb network for AND
A Hebb net learns by wᵢ(new) = wᵢ(old) + xᵢy and b(new) = b(old) + y with y = t, starting from zero. For AND with bipolar data, the weights after the four patterns are (1, 1, 1) → (0, 2, 0) → (1, 1, −1) → **(2, 2, −2)**. The separating line is x₂ = −x₁ + 1. Test: y_in = 2, −2, −2, −6 gives 1, −1, −1, −1, which is AND. *Draw the net with b = −2, w₁ = w₂ = 2, and the AND table.*

### 2 marks · Likely: Why bipolar and not binary data in a Hebb net?
The update Δw = xy is zero whenever x or y is 0, so with binary data the net cannot tell "input on, target off" from "both off", and patterns with target 0 teach nothing. Binary AND ends at w = (1, 1), b = 1 and fires for every input. Bipolar values (±1) give non-zero, different updates (−1 and +1) for the two cases, so every pattern teaches the net. *Use the two-row table in §4.*

> [!tip] Remember
> - Hebb 1949: change in synaptic gap; "on together → weight up".
> - wᵢ += xᵢy, b += y; y = t; start at 0; no α; one pass. Final w = Σ x·t.
> - Bipolar, not binary: binary makes xy = 0 for every target-0 pattern.
> - AND (2, 2, −2), line x₂ = −x₁ + 1 · OR (2, 2, 2), line x₂ = −x₁ − 1 · XOR → (0, 0, 0) fails.
> - Test: y_in = b + Σ xᵢwᵢ; y = 1 if y_in ≥ 0 else −1.

---
Previous: [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]] · Next: [[NN-U2-03 Perceptron Network]] · [[NN-U2 - Quick Revision]]
