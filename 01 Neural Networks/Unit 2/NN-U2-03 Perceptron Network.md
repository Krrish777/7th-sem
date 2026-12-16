---
type: "topic"
subject: "Neural Networks"
unit: 2
syllabus_topics:
  - "Supervised Learning Network: Architecture of Perceptron Network"
  - "Training and Testing algorithm for single output and multi-output model"
priority: "P1 — asked in both GU papers"
past_paper_count: 3
prof_notes: "Unit II pp. 13–20"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 2 · Topic 3: Perceptron Network

> [!danger] ⭐ P1. Asked in all three papers
> **T-11680 Q5 [14]:** concept of supervised learning network + architecture of perceptron network in detail. **T-11771 (2025) Q5(a) [7]:** perceptron architecture; training and testing for single- and multi-output models. **Pre-University Q5(b) [7]:** architecture, convergence theorem, weight-update algorithm, decision boundaries in 2-D.
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U2 - Quick Revision]]

**Builds on:** [[NN-U2-02 Hebb Network with AND and OR]] (learned weights, no error check) and [[NN-U3-01 Learning and Types of Learning]] (what "supervised" means). **The rule on its own:** [[NN-U3-03 Perceptron Learning Rule]]. **Leads to:** [[NN-U2-04 Adaline]], which uses *how wrong* instead of just *wrong or right*.

---

## Part 1 · Understand it first

### The problem
The Hebb net adds up agreement once and never checks whether it is right. The perceptron adds a **teacher**: after each example it compares its answer with the target and **changes the weights only when it got it wrong**. This is **supervised learning** in its simplest form.

### The rule, and why it always nudges the right way
If y ≠ t: **w ← w + α t x,  b ← b + α t.** If y = t: do nothing.

Why this works: after the update, the net input for the same example changes by α·t·(x₁² + … + xₙ² + 1). That bracket is always positive, so the change has the **sign of t**. If the target was +1 the net input goes up; if it was −1 it goes down. Each mistake pushes that example towards the correct side.

> Example (bipolar AND, α = 1): the net says +1 for (1, −1) but t = −1. y_in was 1. Update: w = (1, 1) + (−1)(1, −1) = (0, 2), b = 1 − 1 = 0. New y_in = 0·1 + 2·(−1) + 0 = −2, a change of −3 = −1 × (1 + 1 + 1). Now correct.

### Picture it: the line moves only on mistakes
Each update rotates or shifts the decision line w₁x₁ + w₂x₂ + b = 0. For AND the net makes three mistakes in epoch 1, and after the third the line x₁ + x₂ = 1 has only (1, 1) on its + side. Epoch 2 has no mistakes, so training stops.

![[u2-03-perceptron-learning.svg|760]]

### The guarantee (convergence theorem)
If **some** straight line separates the two classes, this rule **will find one in a finite number of updates**, from any starting weights. If no such line exists (XOR), the weights keep changing forever. That is the whole story of the perceptron's strength and its limit.

### The "1, 0, −1" output with θ
The professor's perceptron has a **dead band**: y = +1 if y_in > θ, −1 if y_in < −θ, and **0 ("don't know")** in between. The 0 output never equals a ±1 target, so points in the band also cause updates. Training continues until every point is clearly on its side.

> [!tip] In terms you already know
> - Rosenblatt's original machine = **random, frozen feature layer (associator units) + one trainable linear layer** on top. That is a "linear probe on frozen features"; only the last weights learn.
> - The update is online (per-example) learning driven only by mistakes, close to SGD on a hinge-style loss with no margin.
> - **Multi-output** = m independent perceptrons sharing the same inputs (one-vs-rest). Each output unit checks its own error.
> - What it lacks: the update size doesn't depend on *how wrong* the net was. Adaline fixes that.

> [!info] Unit III writes this rule differently. It's the same rule.
> [[NN-U3-03 Perceptron Learning Rule]] writes δw = α xᵢ (t − y) with binary output. When the output is right, t − y = 0, so there is no change. When it is wrong with bipolar values, t − y = 2t, giving the same direction as α t xᵢ. Use α t xᵢ in Unit II answers (the professor's Unit II notation).

---

## Part 2 · The 14-mark answer

> [!question] T-11771 Q5(a) in 14-mark form (also the perceptron half of T-11680 Q5)
> Explain the architecture of the perceptron network. Describe the training and testing algorithms for single-output and multi-output models.

*Page plan (about 6–7 pages, 6 diagrams):* p1 §1–3 · p2 §4 · p3 §5–6 · p4 §7–8 · p5 §9–10 · p6 §11–12 · p7 §13–14.

### 1. Introduction
Perceptron networks are **single-layer feed-forward networks**, also called **simple perceptrons**. Various types were designed by **Rosenblatt (1958, 1962)** and **Minsky–Papert (1969, 1988)**; a simple perceptron network was discussed by **Block (1962)**. The perceptron is the classic **supervised learning network**: for each training input it computes a response, compares it with the target and changes the weights only when there is an error.

### 2. Definition
> [!note] Definition
> A **perceptron network** is a single-layer feed-forward network of sensory, associator and response units, in which the weights between the associator and response units are adjusted by the **perceptron learning rule**, **wᵢ(new) = wᵢ(old) + α t xᵢ**, **b(new) = b(old) + α t**, whenever the calculated output differs from the target.

### 3. Key points of the perceptron (professor's nine points)
1. Three units: **sensory** (input), **associator** (hidden), **response** (output).
2. Sensory → associator connections have **fixed weights 1, 0 or −1**, assigned at random.
3. Sensory and associator units use a **binary activation**.
4. The response unit has activation **1, 0 or −1**; the associator unit has a fixed threshold θ; the associator → response signals are binary.
5. Output y = f(y_in): 1 if y_in > θ; 0 if −θ ≤ y_in ≤ θ; −1 if y_in < −θ.
6. The perceptron learning rule updates the weights **between the associator and response units**.
7. The **error** is found by comparing the target with the calculated output.
8. Only weights from units that send **non-zero signals** are adjusted.
9. Weights change **only if an error occurred**: wᵢ(new) = wᵢ(old) + αtxᵢ, b(new) = b(old) + αt. (The professor's typed point 9 drops the t; his algorithm pages include it. Write it with t.)

### 4. Original architecture (Fig. 3-1) ✏️ Diagram 1

![[u2-03-perceptron-sar.svg|760]]

- **Sensory unit:** a grid of sensors (a "retina") that receives the input pattern, e.g. the letter T, as binary values.
- **Associator unit:** feature detectors connected to the sensors by **fixed random weights (1, 0, −1)**; binary output with a fixed threshold.
- **Response unit:** connected to the associators by **adjustable weights wᵢⱼ**; output 1, 0 or −1.
- **Comparators:** each output yⱼ is compared with the desired output tⱼ to give the error eⱼ = tⱼ − yⱼ, which triggers the weight update.
- Only the associator → response weights learn, which is why it counts as a **single-layer** network.

### 5. Single-output perceptron (Fig. 3-2) and its activation ✏️ Diagram 2

![[u2-03-perceptron-single.svg|700]]

Inputs X₁ … Xₙ with weights w₁ … wₙ and a bias unit (input 1, weight b) feed one output Y:
- Net input **y_in = b + Σ xᵢwᵢ**.
- Output **y = f(y_in) = 1 if y_in > θ;  0 if −θ ≤ y_in ≤ θ;  −1 if y_in < −θ.**
- If y ≠ t the weights are corrected (the red feedback loop).

### 6. Perceptron learning rule and convergence theorem
- The **learning signal is the difference between the desired and the actual response**.
- **If y ≠ t:** w(new) = w(old) + α t x. **Else:** w(new) = w(old). Weights can start at any value.

> [!note] Perceptron convergence theorem
> "If there is a weight vector W such that f(x(n)W) = t(n) for all n, then for any starting vector w₁, the perceptron learning rule will converge to a weight vector that gives the correct response for all training patterns, and this learning takes place within a **finite number of steps**, provided that the solution exists."

In words: if the classes are **linearly separable**, training is guaranteed to stop with every pattern correct. For XOR no such W exists, and the weights never settle.

### 7. Flowchart for training (Fig. 3-3) ✏️ Diagram 3

```mermaid
flowchart TD
    A(["Start"]) --> B["Initialize weights and bias"]
    B --> C["Set learning rate α (0 < α ≤ 1)"]
    C --> D{"For each training pair s : t"}
    D -- "Yes" --> E["Activate input units: xᵢ = sᵢ"]
    E --> F["Net input: y_in = b + Σ xᵢwᵢ"]
    F --> G["Apply activation: y = f(y_in)"]
    G --> H{"y ≠ t ?"}
    H -- "Yes" --> I["wᵢ(new) = wᵢ(old) + α t xᵢ<br/>b(new) = b(old) + α t"]
    H -- "No" --> J["wᵢ(new) = wᵢ(old)<br/>b(new) = b(old)"]
    I --> K{"If weight changes"}
    J --> K
    K -- "Yes" --> D
    K -- "No" --> L(["Stop"])
    D -- "No" --> L
```

This is the textbook's layout. Read the "If weight changes" test as **"did any weight change during the whole epoch?"**: training stops only after a full pass with no update.

### 8. Training algorithm: single output
- **Step 0:** Initialise weights and bias (zero for easy calculation) and the learning rate α (0 < α ≤ 1; α = 1 for simplicity).
- **Step 1:** Perform Steps 2–6 until the stopping condition is true.
- **Step 2:** Perform Steps 3–5 for each training pair s : t.
- **Step 3:** Input layer with identity activation: **xᵢ = sᵢ**.
- **Step 4:** **y_in = b + Σᵢ xᵢwᵢ**; **y = f(y_in)** (1, 0, −1 with the θ band).
- **Step 5:** **If y ≠ t:** wᵢ(new) = wᵢ(old) + αtxᵢ, b(new) = b(old) + αt. **Else:** no change.
- **Step 6:** If no weight changed in the epoch, stop; otherwise go back to Step 2.

The algorithm is not sensitive to the initial weights or to the value of α.

### 9. Training algorithm: multiple outputs (Fig. 3-4) ✏️ Diagram 4

![[u2-03-perceptron-multi.svg|600]]

- **Step 0:** Initialise weights, biases and learning rate.
- **Step 1:** While the stopping condition is false, perform Steps 2–6.
- **Step 2:** For each bipolar or binary pair s : t, perform Steps 3–5.
- **Step 3:** xᵢ = sᵢ for i = 1 to n.
- **Step 4:** For each output j = 1 to m: **y_inj = bⱼ + Σᵢ xᵢwᵢⱼ**; **yⱼ = f(y_inj)**.
- **Step 5:** For each j and i: **if tⱼ ≠ yⱼ:** wᵢⱼ(new) = wᵢⱼ(old) + αtⱼxᵢ, bⱼ(new) = bⱼ(old) + αtⱼ; else no change.
- **Step 6:** Stop when no weight changes; otherwise repeat from Step 2.

The response is calculated m times for each pattern, once per output unit; each output unit is trained independently.

### 10. Testing algorithm
- **Step 0:** Take the final weights from training.
- **Step 1:** For each input vector x to be classified, do Steps 2–3.
- **Step 2:** Set the input activations.
- **Step 3:** **y_in = b + Σ xᵢwᵢ** (y_inj for each output j); apply f to get 1, 0 or −1. No weights change.

(The professor's testing page writes y_in = Σ xᵢwᵢ without the bias; use the trained bias.) For better performance, the network should be trained on more data.

### 11. Worked example: bipolar AND (α = 1, θ = 0, start w = b = 0) ✏️ Diagram 5

| Epoch | (x₁, x₂) | t | y_in | y | Update? | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|---|
| 1 | (1, 1) | 1 | 0 | 0 | yes: +(1, 1), +1 | 1 | 1 | 1 |
| 1 | (1, −1) | −1 | 1 | 1 | yes: −(1, −1), −1 | 0 | 2 | 0 |
| 1 | (−1, 1) | −1 | 2 | 1 | yes: −(−1, 1), −1 | 1 | 1 | −1 |
| 1 | (−1, −1) | −1 | −3 | −1 | no | 1 | 1 | −1 |
| 2 | all four | | 1, −1, −1, −3 | all correct | no | 1 | 1 | −1 |

**Result:** w₁ = 1, w₂ = 1, b = −1 after 2 epochs; the decision line is **x₁ + x₂ = 1**. Draw the three-panel figure from Part 1 (the line after each mistake).

**Multi-output version (Y₁ = AND, Y₂ = OR, same settings):** each output trains on its own. Y₁ repeats the run above → (1, 1, −1). Y₂ makes one mistake on (1, 1) and then classifies all four correctly → **(1, 1, 1)**.

### 12. Decision boundary in 2-D ✏️ Diagram 6
The perceptron is used for the **linear separability** concept; θ must be non-negative. For two inputs:
- **Positive region (y = 1):** w₁x₁ + w₂x₂ + b > θ
- **Negative region (y = −1):** w₁x₁ + w₂x₂ + b < −θ
- **Dead band (y = 0):** −θ ≤ w₁x₁ + w₂x₂ + b ≤ θ

![[u2-03-perceptron-regions.svg|420]]

So the boundary is **two parallel lines** with a band between them (one line, w₁x₁ + w₂x₂ + b = 0, when θ = 0). The weight vector (w₁, w₂) is perpendicular to the lines and points to the + side. Each update moves the lines towards the wrongly classified point.

### 13. Comparison, advantages and limitations

| Basis | Single output | Multiple output |
|---|---|---|
| Output units | One (Y) | m (Y₁ … Yₘ) |
| Weights | wᵢ, bias b | wᵢⱼ, bias bⱼ per output |
| Net input | y_in = b + Σ xᵢwᵢ | y_inj = bⱼ + Σ xᵢwᵢⱼ |
| Update | If y ≠ t | For each j with tⱼ ≠ yⱼ |
| Classes | Two | Several |

| Advantages | Limitations |
|---|---|
| Learns from errors; converges if a solution exists | Only linearly separable problems (no XOR) |
| Simple, fast, per-example updates | Never stops on non-separable data |
| Works with binary or bipolar data | Uses only right/wrong, not the size of the error |
| Extends to many outputs | Final line depends on pattern order and start weights |

### 14. Conclusion
The perceptron is a single-layer supervised network of sensory, associator and response units, in which only the associator → response weights are trained, by wᵢ(new) = wᵢ(old) + αtxᵢ when the output is wrong. Single- and multi-output versions use the same steps, with one error check per output unit; testing uses the final weights with the same activation. By the convergence theorem it learns any linearly separable problem in finite steps (bipolar AND in 2 epochs: w = (1, 1), b = −1), but it cannot learn XOR, which led to Adaline's error-based rule and to multilayer networks.

---

## Part 3 · Shorter answers (built from Part 2)

### 14 marks · T-11680 Q5: concept of a supervised learning network + perceptron architecture in detail
First half (2½ pages): supervised learning from [[NN-U3-01 Learning and Types of Learning]] §2 (definition, the teacher, error signal, block diagram Fig 2-12) and the supervised column of its comparison table. Second half (3½ pages): this note's §1, §2, §3, §4, §5, §6, §8, §14.

### 7 marks · T-11771 Q5(a): architecture; training and testing for single- and multi-output
§1, §2, §4 (diagram + bullets), §5, §8, §9 (diagram + Steps 4–5), §10, the single vs multiple table from §13, §14.

### 7 marks · PU Q5(b): architecture, convergence theorem, update algorithm, 2-D decision boundaries
§2, §5 (diagram + activation), §6 (theorem in words), §8, §11 (AND table), §12 (regions + figure), §14.

### 2 marks · Likely: State the perceptron learning rule
The learning signal is the difference between the desired and the actual output. The net computes y = f(b + Σ xᵢwᵢ), and the weights change only when it is wrong: if y ≠ t, wᵢ(new) = wᵢ(old) + αtxᵢ and b(new) = b(old) + αt; if y = t, nothing changes. α is the learning rate (0 < α ≤ 1) and t is ±1. Training stops when a whole epoch produces no weight change. *Draw: x → Σ → f → y → compare with t → update if y ≠ t.*

### 2 marks · Likely: State the perceptron convergence theorem
If a weight vector exists that classifies every training pattern correctly (the classes are linearly separable), then from any starting weights the perceptron learning rule reaches such a weight vector in a finite number of steps. If the classes are not separable (e.g. XOR), no such vector exists and the weights never settle.

> [!tip] Remember
> - S → A (fixed random 1/0/−1) → R (adjustable). Only A → R weights learn.
> - f: 1 if y_in > θ; 0 in the band; −1 if y_in < −θ.
> - If y ≠ t: wᵢ += αtxᵢ, b += αt. Stop when an epoch has no change.
> - Multi-output: y_inj = bⱼ + Σ xᵢwᵢⱼ; update each j separately.
> - Converges in finite steps iff a separating line exists. AND (α = 1, θ = 0) → (1, 1, −1) in 2 epochs.

---
Previous: [[NN-U2-02 Hebb Network with AND and OR]] · Next: [[NN-U2-04 Adaline]] · [[NN-U2 - Quick Revision]]
