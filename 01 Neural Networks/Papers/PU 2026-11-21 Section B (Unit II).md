---
type: "paper-solution"
subject: "Neural Networks"
paper_date: 2026-11-21
section: "Section B (Unit II)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
  - "past-paper"
---

# PU 2026-11-21 · Section B (Unit II): Q4 or Q5

[[NN Pre-University 2026-11-21 Solutions]] · [[NN - Home]]

**How to use this file.** Attempt **either Q4 or Q5** (each = (a) 7 marks + (b) 7 marks). **Recommended: Q4** (two clean numericals, full marks possible). Every answer below now points to the **one** place it is written, in the Unit II topic notes, so nothing is duplicated. In numericals, write the given data, the formulas, one full substitution per row type, the full table, the boxed answer and the check, exactly as in the topic note.

---

## Q4(a) M-P model for Y = (X1 AND X2) OR (NOT X3) (7 marks)

> [!question] Q4(a) · 7 marks · CO2, CO5 (exact wording from the paper)
> Design a McCulloch-Pitts (M-P) neural model to realize the logic function Y = (X1 AND X2) OR (NOT X3) using binary inputs. Determine the suitable weights, threshold (θ), and verify the truth table.

> [!success] Write it from
> [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]]: Part 2 **§1, §2, §3 (diagram), §4, §6 (design method)**, then Part 3 **"PU Q4(a)"** (gate-by-gate design + single-neuron design + the 8-row table), and §14.
>
> **Answer:** Z₁ = X1 AND X2 (1, 1; θ = 2), Z₂ = NOT X3 (−1; θ = 0), Y = Z₁ OR Z₂ (1, 1; θ = 1). A single neuron also works: w = (1, 1, −2), θ = 0. All 8 rows checked.

---

## Q4(b) Adaline for bipolar OR, first epoch (w₁ = w₂ = b = 0.1, η = 0.2) (7 marks)

> [!question] Q4(b) · 7 marks · CO2 (exact wording from the paper)
> Design and train an Adaptive Linear Neuron (Adaline) network using the Delta rule (Least Mean Squares - LMS algorithm) to realize the bipolar OR function. Perform training for the first epoch starting with initial weights w1 = 0.1, w2 = 0.1, bias b = 0.1, and learning rate η = 0.2.

> [!success] Write it from
> [[NN-U2-04 Adaline]]: Part 2 **§2, §4 (rule + origin), §5 (diagram), §7, then §9 in full** (row 1 written out, epoch table, result, test), then §12.
>
> **Answer:** after epoch 1, w₁ = 0.4285, w₂ = 0.4893, b = 0.3555; total E = 3.0971; all four patterns already classified correctly.

---

## Q5(a) Hebb network: architecture, algorithm, bipolar AND (7 marks)

> [!question] Q5(a) · 7 marks · CO2, CO3 (exact wording from the paper)
> Explain the architecture, training, and testing algorithm of a Hebbian Neural Network. Train a Hebb network to implement a bipolar logical AND function with inputs X1, X2 ∈ {+1, −1} and target Y ∈ {+1, −1}. Show the step-by-step weight updates across all four input patterns.

> [!success] Write it from
> [[NN-U2-02 Hebb Network with AND and OR]]: Part 2 **§1, §2, §3, §4 (one line), §5 (diagram), §7, §8, §9 in full** (working for every row, table, three lines, test), §14.
>
> **Answer:** (1, 1, 1) → (0, 2, 0) → (1, 1, −1) → **(2, 2, −2)**; line x₂ = −x₁ + 1; test y_in = 2, −2, −2, −6 gives 1, −1, −1, −1.

---

## Q5(b) Single-layer perceptron: architecture, convergence theorem, algorithm, decision boundary (7 marks)

> [!question] Q5(b) · 7 marks · CO2, CO3 (exact wording from the paper)
> Detail the architecture and convergence theorem of the Single-Layer Perceptron. Formulate the Perceptron weight update algorithm for linearly separable patterns and show how decision boundaries are formed in 2D space.

> [!success] Write it from
> [[NN-U2-03 Perceptron Network]]: Part 2 **§2, §5 (diagram + activation), §6 (theorem), §8, §11 (AND table + line-moving figure), §12 (regions figure), §14.**
>
> **Answer:** bipolar AND, α = 1, θ = 0 → w = (1, 1), b = −1 after 2 epochs; boundary x₁ + x₂ − 1 = 0, with the weight vector (1, 1) perpendicular to it, pointing to the + side.

---
Previous: [[PU 2026-11-21 Section A (Unit I)]] · Next: [[PU 2026-11-21 Section C (Unit III)]] · [[NN - Home]]
