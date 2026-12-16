---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Perceptron Learning Rule"
priority: "P2 — asked in one GU paper"
past_paper_count: 2
prof_notes: "Unit III pp. 4–6"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 3 · Topic 3: Perceptron Learning Rule

> [!warning] P2. Asked in two papers
> **T-11771 (2025) Q6(b) [7]:** perceptron and delta rules in detail; compare on error correction, convergence and applications. **Pre-University:** Q1(d) [2] perceptron vs delta · Q7(a) [7] rule comparison. (T-11680 Q5 [14] asks the perceptron *network*: [[NN-U2-03 Perceptron Network]].)
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U3 - Quick Revision]]

**Builds on:** [[NN-U3-01 Learning and Types of Learning]]. **The network that uses this rule:** [[NN-U2-03 Perceptron Network]]. **Compared with:** [[NN-U3-05 Delta Learning Rule]].

---

## Part 1 · Understand it first

### The idea: learn only from mistakes
The neuron answers with a hard step: y = 1 if the net input ≥ θ, else 0. A teacher gives the target t. The rule computes the error **e = t − y** and changes the weights by **δw = α xᵢ (t − y)**. Because y and t are both 0 or 1, the error can only be **0, +1 or −1**:
- **Right answer (e = 0):** nothing changes.
- **Said 0, should be 1 (e = +1):** add αxᵢ to the weights, which raises the net input next time.
- **Said 1, should be 0 (e = −1):** subtract αxᵢ, which lowers it.

Why adding the input raises the net input: the net input for this pattern changes by Σ δwᵢ xᵢ = α e (x₁² + … + xₙ²), and the bracket is always positive. So the change always has the sign of the error.

![[u3-03-perceptron-rule.svg|640]]

> [!tip] Same rule as Unit II, different notation
> Unit II writes the perceptron rule as **wᵢ += α t xᵢ, only if y ≠ t** (bipolar targets, [[NN-U2-03 Perceptron Network]]). Unit III writes **δw = α xᵢ (t − y)** (binary output). They are the same rule: when the output is right, t − y = 0 and nothing changes. When it is wrong with bipolar values, t − y = 2t, so the update is 2αtxᵢ, the same direction (the 2 just folds into α). Use the Unit III form in Unit III answers. For why the update always pushes the right way, and the picture of the line moving, read Part 1 of [[NN-U2-03 Perceptron Network]].

### What it can and can't do
If one straight line can separate the classes, the rule is **guaranteed** to find one in a finite number of updates (the perceptron convergence theorem). If no line exists (XOR), it keeps making mistakes forever, so training needs a maximum number of epochs. The size of the update never depends on *how* wrong the net input was; the delta rule fixes that.

> [!tip] In terms you already know
> A mistake-driven online linear classifier: no loss value, no gradient, just "if wrong, nudge the weights towards (or away from) this example".

---

## Part 2 · The 14-mark answer

> [!question] T-11771 Q6(b), perceptron half, in long form (also "explain the perceptron learning rule in detail")
> Explain the Perceptron learning rule and the Delta learning rule in detail. Compare them with respect to error correction, convergence and applications.
> This Part 2 is ≈ 3 pages; the delta half and the comparison table are in [[NN-U3-05 Delta Learning Rule]] Part 2.

*Page plan (about 3 pages, 2 diagrams):* p1 §1–4 · p2 §5–7 · p3 §8–10.

### 1. Introduction
The perceptron learning rule is the classic **error-correcting** rule. It trains single-layer feed-forward networks (perceptrons) by comparing the actual output with the desired output and correcting the weights only when they differ.

### 2. Principle and definition
> [!note] Definition (professor)
> *Principle:* the rule **adjusts weights to minimise classification errors.** The perceptron learning rule is an **error-correcting** algorithm for **single-layer feed-forward networks**. It is **supervised**: it adjusts the weights from the error between the **desired** and the **actual** output, and **weights are adjusted only when an error is present.**

### 3. Definitions used
- (x₁, x₂, …, xₙ): input vectors · (w₁, w₂, …, wₙ): weights
- y: actual output · tᵢ: desired (target) output
- w₀: initial weight · w_new: new weight · δw: change in weight · α: learning rate

### 4. Computation (professor's steps)
> [!important] Perceptron rule
> 1. Net input: **y_in = Σ wᵢxᵢ**
> 2. Output: **y = 1 if y_in ≥ θ; y = 0 if y_in < θ**
> 3. Learning signal (error): **eⱼ = tᵢ − y**
> 4. Change in weight: **δw = α xᵢ eⱼ = α xᵢ (tᵢ − y)**
> 5. New weight: **w_new = w₀ + δw**

(The professor's typed notes write the output as y = wᵢxᵢ without the summation sign. The net input is the **sum** over all inputs, and the output is the threshold applied to it. Write the sum.)

### 5. Block diagram (professor p6) ✏️ Diagram 1
Draw the figure in Part 1: inputs x₁, x₂, x₃ with weights w₁, w₂, w₃ → hard-limiter box → y (output); y drops into a summing circle with the target tᵢ, giving tᵢ − y; a multiplier × takes tᵢ − y, xᵢ and α and sends δw back to the weights.

### 6. Cases of the update

| t | y | e = t − y | δw = α xᵢ e | Effect |
|---|---|---|---|---|
| 1 | 1 | 0 | 0 | correct: no change |
| 0 | 0 | 0 | 0 | correct: no change |
| 1 | 0 | +1 | +α xᵢ | weights move towards x; net input rises |
| 0 | 1 | −1 | −α xᵢ | weights move away from x; net input falls |

### 7. Worked examples
**(a) Professor's notation (binary output, θ = 0, α = 0.1).** w₀ = [0.2, −0.1, 0.1], x = [1, −1, 1], target t = 0.
- net = 0.2 + 0.1 + 0.1 = 0.4 ≥ 0 → y = 1 ≠ t → e = −1 → δw = −0.1 × [1, −1, 1] = [−0.1, 0.1, −0.1] → w = **[0.1, 0, 0]**.
- Present x again: net = 0.1 → y = 1, still wrong → w = **[0, 0.1, −0.1]**.
- Again: net = −0.2 → y = 0 = t → no change. Two mistakes, then correct.

**(b) One cycle on Zurada's data** *(asked in paper PU Q7(a), not in prof notes; bipolar sgn output, α = 0.1)*. w¹ = [1, −1, 0, 0.5]; targets −1, −1, 1.

| Step | Input | net | y | t | δw = 0.1 (t − y) x | New w |
|---|---|---|---|---|---|---|
| 1 | x₁ = [1, −2, 1.5, 0] | 3 | 1 | −1 | −0.2 x₁ | [0.8, −0.6, −0.3, 0.5] |
| 2 | x₂ = [1, −0.5, −2, −1.5] | 0.95 | 1 | −1 | −0.2 x₂ | [0.6, −0.5, 0.1, 0.8] |
| 3 | x₃ = [0, 1, −1, 1.5] | 0.6 | 1 | 1 | 0 | [0.6, −0.5, 0.1, 0.8] |

Second pass: nets 1.75, −0.55, 0.6 → x₂ and x₃ now correct; x₁ still needs another cycle, as expected of an error-driven rule.

### 8. Convergence *(asked in paper T-11771 Q6(b), not in prof notes)* ✏️ Diagram 2
**Perceptron convergence theorem:** if the training patterns are **linearly separable**, the perceptron rule finds weights that classify all of them correctly in a **finite number of steps**. If they are **not** separable (XOR), the weights never settle, so a maximum number of epochs is used as the stopping condition. Draw the AND and XOR squares: one line separates AND; no line separates XOR (figure in [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]]).

### 9. Features, advantages and limitations
- **Supervised** and **error-correcting**: needs a target; learns only from mistakes.
- **Hard-limiting (threshold) activation**, so the error is only 0 or ±1.
- For **single-layer feed-forward** networks only.
- Provides the **foundation for learning in perceptrons**, letting them improve iteratively (professor).

| Advantages | Limitations |
|---|---|
| Simple; changes weights only when needed | Works only for linearly separable classes (no XOR) |
| Guaranteed convergence when a solution exists | Never settles on non-separable data |
| No derivative needed | Ignores how large the error is (0/±1 only) |

**Applications:** classification of linearly separable patterns: logic functions AND, OR; simple two-class pattern recognition; the training rule of the perceptron network.

### 10. Conclusion
The perceptron learning rule computes y from the thresholded net input, forms the error tᵢ − y and changes the weights by δw = α xᵢ (tᵢ − y) only when the output is wrong, moving them towards the input when the output is too low and away when it is too high. It converges in finitely many steps for linearly separable data but cannot learn non-separable functions such as XOR; the delta rule extends it by using the size of the error.

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · T-11771 Q6(b): perceptron and delta rules; compare on error correction, convergence, applications
Perceptron half (≈ 1½ pages): §1, §2, §4, §5 diagram, §6 table, one line of §8, applications from §9. Then the delta half and the comparison table from [[NN-U3-05 Delta Learning Rule]] Part 3.

### 14 marks · "Explain the perceptron learning rule and the perceptron network"
This Part 2 §2–§8, then from [[NN-U2-03 Perceptron Network]] Part 2: §4 (architecture), §8 (training), §10 (testing).

### 7 marks · PU Q7(a), perceptron row
The perceptron row of the comparison table and the same-data table in [[NN-U3-01 Learning and Types of Learning]] §8, plus §7(b) here if one worked cycle is wanted.

### 2 marks · Pre-University Q1(d): State the difference between Perceptron Learning Rule and Delta Learning Rule.
Answered once, in [[NN-U3-05 Delta Learning Rule]] (its "Pre-University Q1(d)" answer and comparison table).

### 2 marks · Likely: What is the perceptron learning rule?
A **supervised, error-correcting** rule for single-layer feed-forward networks that adjusts weights to minimise classification errors. Output y = 1 if Σ wᵢxᵢ ≥ θ, else 0; error eⱼ = tᵢ − y; **δw = α xᵢ (tᵢ − y)**, w_new = w₀ + δw. Weights change **only when there is an error**: too low → towards the input; too high → away from it. For linearly separable data it converges in a finite number of steps. *Draw: x → Σ wᵢxᵢ → step(θ) → y → (t − y) → δw = α x (t − y).*

> [!tip] Remember
> - Principle: adjust weights to minimise **classification errors**; supervised, error-correcting, single layer.
> - y = 1 if net ≥ θ else 0 · **e = tᵢ − y** · **δw = α xᵢ (tᵢ − y)** · **w_new = w₀ + δw**.
> - No error → no change; too low → w moves towards x; too high → away.
> - Converges in finite steps only if linearly separable (not XOR).
> - Unit II form wᵢ += αtxᵢ (if y ≠ t) is the same rule with bipolar values.

---
Previous: [[NN-U3-02 Hebbian Learning Rule]] · Next: [[NN-U3-04 Correlation Learning Rule]] · [[NN-U3 - Quick Revision]] · [[NN - Home]]
