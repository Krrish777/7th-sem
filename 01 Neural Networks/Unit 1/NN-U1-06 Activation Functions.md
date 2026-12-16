---
type: "topic"
subject: "Neural Networks"
unit: 1
syllabus_topics:
  - "Models of Artificial Neuron & activation functions"
priority: "P2 — asked in one GU paper"
past_paper_count: 2
prof_notes: "Unit I pp. 14–16"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 1 · Topic 6: Activation Functions

> [!warning] P2. Asked in two papers
> **T-11771 (2025) Q3(a) [7]:** various activation functions and their significance (+ neuron model). **Pre-University:** Q2(b) identity, binary step, bipolar step, sigmoidal, tanh and ReLU; continuity and differentiability [7] · Q1(b) binary vs bipolar sigmoid [2].
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U1 - Quick Revision]]

**Builds on:** [[NN-U1-05 Models of Artificial Neuron]] (y = f(y_in)). **Used in:** step functions in [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]] and [[NN-U2-03 Perceptron Network]]; sigmoids in [[NN-U3-07 Backpropagation Network Architecture and Algorithm]].

---

## Part 1 · Understand it first

### The problem
The net input y_in = Σ xᵢwᵢ is just a number that can be anything from −∞ to +∞. A neuron has to turn it into a useful **output**: a decision (fire / don't fire), or a bounded score. The rule that does this is the activation function: **y = f(y_in)**.

### Two families, and why the difference matters
- **Hard functions (binary step, bipolar step):** output jumps from one value to another at θ. Good for **decisions** in single-layer nets (M–P, Hebb, perceptron). But a step is **flat everywhere except the jump**, so its slope is 0 (or undefined). Gradient training needs a slope to know which way to move, so steps **cannot** be trained by back-propagation.
- **Smooth functions (sigmoids, tanh):** an S-curve that bends gradually. It is **continuous and differentiable**, so every point has a slope, and back-propagation can use it.

![[u1-06-activations.svg|820]]

### λ is a dial between "smooth" and "step"
In f(x) = 1/(1 + e^(−λx)), λ is the **steepness**. Small λ gives a gentle slope; as λ grows the S-curve gets sharper; as λ → ∞ the binary sigmoid **becomes** the binary step. So the step is just an infinitely steep sigmoid.

### Why the professor stresses the sigmoid's derivative
For the binary sigmoid, **f′(x) = λ f(x) [1 − f(x)]**. During training you have already computed f(x) on the forward pass, so the slope costs one multiplication. That is what "reduces the computational burden during training" means.

![[u1-06-sigmoid-slope.svg|520]]

The slope is largest at x = 0 and almost 0 at both flat ends (**saturation**). A neuron stuck far out on a flat end learns very slowly, which is the root of the vanishing-gradient problem ([[NN-U3-09 Vanishing Gradient and ReLU]], Extras).

### Why "convert binary data to bipolar" (professor's advice)
Weight updates are proportional to the input (Δw ∝ x). A 0 input therefore never changes its weight, so half the information is wasted. With ±1 inputs every input contributes, and the bipolar sigmoid / tanh output (−1 to +1) matches that data. It is the same reason the Hebb net uses bipolar data ([[NN-U2-02 Hebb Network with AND and OR]]).

> [!tip] In terms you already know
> Binary sigmoid = the logistic function in logistic regression. Bipolar sigmoid = tanh(λx/2). ReLU, max(0, x), is today's default in hidden layers, but the professor's notes don't cover it; write it only when asked.

---

## Part 2 · The 14-mark answer

> [!question] Typical 14-mark form (T-11771 Q3(a) activation half + PU Q2(b), expanded)
> Describe the various activation functions used in neural networks (identity, binary step, bipolar step, sigmoidal, tanh, ramp, ReLU) with their mathematical properties, and explain their significance, continuity and differentiability for gradient-based training.

*Page plan (about 6 pages, 5 diagrams):* p1 §1–4 · p2 §5 (identity, steps) · p3 §5 (sigmoids, tanh, ramp, ReLU) · p4 §6 graphs + §7 · p5 §8 table · p6 §9–10.

### 1. Introduction
A neuron first computes its net input y_in = Σ xᵢwᵢ. The net input alone is a linear sum; the activation function decides what the neuron actually outputs. The choice of activation function decides what a network can learn and how it is trained.

### 2. Definition
> [!note] Definition
> The **activation function** is the function applied over the **net input** of a neuron to calculate its **output**: y = f(y_in).

**Professor's analogy:** to make work efficient and get the exact output, some force or activation is given; in the same way the activation function is applied over the net input to obtain the output of an ANN.

### 3. Integration function vs activation function ✏️ Diagram 1
A processing element has two parts: an **integration function** at the input, which combines the activation, information or evidence from outside or from other elements into the **net input**; and the **activation function** at the output, which turns the net input into the response.

Draw: x₁, x₂, … xₙ with weights → [integration: y_in = Σ xᵢwᵢ] → [activation f] → y = f(y_in).

### 4. Significance (why activation functions are needed)
- **Produce the output** from the net input (fire / not fire, or a graded value).
- **Bound the response:** non-linear functions dampen very large or very small stimuli, so the output stays controllable.
- **Give multilayer networks their power:** with linear activations a multilayer net equals a single-layer net, so non-linear functions are used.
- **Allow gradient training:** the sigmoids have simple derivatives, which reduces the computation in back-propagation.

### 5. Types of activation functions (professor's order; λ = steepness, θ = threshold)
1. **Identity:** f(x) = x for all x. Output = input; used in the **input layer**.
2. **Binary step:** f(x) = 1 if x ≥ θ; 0 if x < θ. Most widely used in **single-layer nets** to convert the net input to a binary output.
3. **Bipolar step:** f(x) = 1 if x ≥ θ; −1 if x < θ. Single-layer nets with bipolar output.
4. **Sigmoidal functions:** widely used in **back-propagation nets** because the value of the derivative at a point comes from the value of the function there, which reduces the computational burden in training.
   - **Binary sigmoid (logistic, unipolar):** f(x) = 1/(1 + e^(−λx)); range 0 to 1; **f′(x) = λ f(x)[1 − f(x)]**.
   - **Bipolar sigmoid:** f(x) = 2/(1 + e^(−λx)) − 1 = (1 − e^(−λx))/(1 + e^(−λx)); range −1 to +1; **f′(x) = (λ/2)[1 + f(x)][1 − f(x)]**.
5. **Hyperbolic tangent:** h(x) = (eˣ − e⁻ˣ)/(eˣ + e⁻ˣ) = (1 − e^(−2x))/(1 + e^(−2x)); range −1 to +1; **h′(x) = [1 + h(x)][1 − h(x)]**. The bipolar sigmoid equals tanh(λx/2).
6. **Ramp:** f(x) = 1 if x > 1; x if 0 ≤ x ≤ 1; 0 if x < 0.
7. **ReLU** (asked in PU Q2(b), not in the professor's notes): f(x) = max(0, x); range 0 to ∞; derivative 1 for x > 0 and 0 for x < 0; cheap and does not saturate for positive x, so it is used in hidden layers of deep networks.

> [!important] Professor's underlined advice
> If the network uses **binary data**, it is better to **convert it to bipolar form** and use the **bipolar sigmoid** or **hyperbolic tangent**.

### 6. Graphs (Fig 2-15) ✏️ Diagrams 2–3
Draw panels (A)–(F) of the figure in Part 1: identity line, binary step jumping 0 → 1 at θ, bipolar step −1 → +1, binary sigmoid S-curve from 0 to 1 through 0.5 (several λ), bipolar sigmoid from −1 to +1 through 0, ramp. Write "larger λ → steeper" beside the sigmoids. (The professor draws (D) for λ = 0.5, 1, 2, 5, 10 and (E) for λ = 1, 1.5, 3, 5, 7.)

### 7. Properties needed for gradient-based training ✏️ Diagram 4
Back-propagation changes weights using f′(y_in), so f must be **continuous and differentiable**.
- **Sigmoids and tanh** are smooth; their derivative is computed from the function value itself (λf(1 − f)), which saves computation. At x = 0, the binary sigmoid has f = 0.5 and f′ = λ/4; the bipolar sigmoid has f = 0 and f′ = λ/2.
- **Steps** jump at θ and have zero derivative elsewhere, so they suit only single-layer nets trained without gradients (Hebb, perceptron).
- **Saturation:** at both flat ends of a sigmoid the slope is almost 0, so learning there is slow. Draw the sigmoid and its bell-shaped slope (figure in Part 1).
- **ReLU** is continuous and differentiable everywhere except at 0.

### 8. Summary table

| Function | Formula | Range | Continuous? | Differentiable? | Used in |
|---|---|---|---|---|---|
| Identity | f(x) = x | −∞ to +∞ | Yes | Yes (f′ = 1) | Input layer |
| Binary step | 1 if x ≥ θ, else 0 | {0, 1} | No (jump at θ) | No at θ; f′ = 0 elsewhere | Single-layer nets (M–P, Hebb) |
| Bipolar step | 1 if x ≥ θ, else −1 | {−1, +1} | No | No at θ | Single-layer nets |
| Binary sigmoid | 1/(1 + e^(−λx)) | 0 to 1 | Yes | Yes: λf(1 − f) | Back-propagation nets |
| Bipolar sigmoid | 2/(1 + e^(−λx)) − 1 | −1 to +1 | Yes | Yes: (λ/2)(1 + f)(1 − f) | BP nets with bipolar data |
| tanh | (eˣ − e⁻ˣ)/(eˣ + e⁻ˣ) | −1 to +1 | Yes | Yes: (1 + h)(1 − h) | Bipolar data |
| Ramp | 0, x, 1 | 0 to 1 | Yes | Not at x = 0 and x = 1 | Bounded linear response |
| ReLU (if asked) | max(0, x) | 0 to ∞ | Yes | Not at 0 | Hidden layers of deep nets |

(The continuity and differentiability columns are asked in PU Q2(b); they are not in the professor's notes.)

### 9. Advantages and limitations

| Function family | Advantages | Limitations |
|---|---|---|
| Step | Clear binary/bipolar decision; simple | Not differentiable; no gradient training |
| Sigmoid / tanh | Smooth, bounded, cheap derivative | Saturate at the ends (slow learning) |
| Identity | No distortion of the input | Adds no power across layers |
| ReLU | Cheap; no saturation for x > 0 | Zero output and slope for x < 0 |

### 10. Conclusion
The activation function turns the net input into the neuron's output. Step functions give hard binary or bipolar decisions for single-layer nets; sigmoid and tanh give smooth, bounded, differentiable outputs needed for multilayer back-propagation networks, and their derivatives come cheaply from their own values. For binary data the professor advises converting to bipolar and using the bipolar sigmoid or tanh.

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · T-11771 Q3(a), activation half (after the neuron half from [[NN-U1-05 Models of Artificial Neuron]])
§2, §4, §5 (formulas + range, one line each), §6 graphs, §10. About 1½–2 pages.

### 7 marks · PU Q2(b): identity, steps, sigmoids, tanh, ReLU; continuity and differentiability
§1, §2, §5 (all seven), §6 graphs, §7, §8 table, §10.

### 2 marks · PU Q1(b): Binary vs bipolar sigmoid (expressions and ranges)

| Basis | Binary sigmoid | Bipolar sigmoid |
|---|---|---|
| Expression | f(x) = 1/(1 + e^(−λx)) | f(x) = 2/(1 + e^(−λx)) − 1 |
| Range | 0 to 1 | −1 to +1 |
| Value at x = 0 | 0.5 | 0 |
| Derivative | λ f(1 − f) | (λ/2)(1 + f)(1 − f) |
| Suited to | Binary data | Bipolar data |

λ is the steepness parameter in both. Both are smooth and differentiable, so both are used in back-propagation. *Sketch both S-curves.*

### 2 marks · Likely: Why is a non-linear activation function needed?
Without a non-linear f, each layer is a linear map, and stacked linear layers collapse into one: W₂(W₁x) = (W₂W₁)x. Adding layers would gain nothing, and only straight-line boundaries would be possible (no XOR). Non-linear functions also keep the response **bounded**, and the sigmoids are differentiable, so back-propagation can train them. *Draw: x → W₁ → W₂ → y equals x → (W₂W₁) → y.*

> [!tip] Remember
> - y = f(y_in); integration function → net input; activation function → output.
> - Identity (input layer) · binary step 1/0 · bipolar step 1/−1 (θ) · ramp 0/x/1.
> - Binary sigmoid 0–1, f′ = λf(1 − f) · bipolar sigmoid −1–1, f′ = (λ/2)(1 + f)(1 − f) · tanh h′ = (1 + h)(1 − h).
> - Steps: no gradient → single-layer nets. Sigmoids: smooth → back-prop. λ → ∞ turns a sigmoid into a step.
> - Professor: convert binary to bipolar, use bipolar sigmoid / tanh. ReLU = max(0, x), only if asked.

---
Previous: [[NN-U1-05 Models of Artificial Neuron]] · Next: [[NN-U1-07 Evolution of Neural Networks]] · [[NN-U1 - Quick Revision]]
