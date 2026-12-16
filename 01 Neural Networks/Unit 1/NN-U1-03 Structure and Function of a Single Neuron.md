---
type: "topic"
subject: "Neural Networks"
unit: 1
syllabus_topics:
  - "Structure & Function of a single Neuron"
priority: "P1 — asked in both GU papers"
past_paper_count: 2
prof_notes: "Unit I pp. 5–6"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 1 · Topic 3: Structure and Function of a Single Neuron

> [!danger] ⭐ P1 — asked in both GU papers
> **T-11680 Q3 [14]:** … also explain function of a single neuron (+ what is ANN, need). **T-11771 (2025) Q2(b) [7]:** structure and function of a single neuron with a neat diagram (+ biological neuron, + equivalence). **Pre-University:** not asked directly (its Q3(b) general model is in [[NN-U1-05 Models of Artificial Neuron]]).
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U1 - Quick Revision]]

The professor teaches this topic under the heading **"Architecture of Artificial Neural Network"** (pp. 5–6). **Builds on:** [[NN-U1-02 Biological Neurons and Memory]]. **Leads to:** [[NN-U1-05 Models of Artificial Neuron]] and [[NN-U1-06 Activation Functions]].

---

## Part 1 · Understand it first

### The whole topic in two equations
One artificial neuron does only two things:

**y_in = x₁w₁ + x₂w₂ + … + xₙwₙ = Σ xᵢwᵢ**  (add up the inputs, each scaled by its weight)
**y = f(y_in)**  (pass the total through an activation function)

> [!tip] In terms you already know
> y_in is a **dot product** w · x, and f is the non-linearity. One neuron is one row of a linear layer followed by an activation. A whole layer is many of these rows computed at once, which is the matrix multiply your GPU does.

### What the weight means: it is a slope
The professor's Fig. 2-2 has one input and one weight m, so the neuron computes y = mx: the equation of a straight line whose **slope is m**. A big weight means a small change in the input moves the output a lot; a small weight, a little; a negative weight pushes the output the other way.

![[u1-03-weight-slope.svg|720]]

So "training changes the weights" literally means **adjusting how strongly each input is allowed to influence the output**. That is the intuition behind "feature importance".

### Walk one example through
Inputs x = (1, 0.5), weights w = (0.4, 0.6). Net input y_in = 1 × 0.4 + 0.5 × 0.6 = **0.7**. With a binary step at θ = 0.5, y = 1: the neuron fires. Change w₂ to −0.6 and y_in = 0.1, below θ, so it stays silent. The inputs didn't change; only a weight did.

### Why the activation f matters
Without f, a stack of neurons is still just one big linear function (a weighted sum of weighted sums is a weighted sum). The activation adds the "decide" step, the counterpart of the biological threshold, and makes non-linear behaviour possible. The types of f are in [[NN-U1-06 Activation Functions]].

### Two small facts the professor stresses
- Each neuron has an **internal state** called its **activation** (activity level), which depends on its inputs.
- A neuron sends **only one signal at a time**, but that signal can go to **several** other neurons (fan-out).

---

## Part 2 · The 14-mark answer

> [!question] Typical 14-mark form (T-11771 Q2(b) single-neuron part, expanded; the second half of T-11680 Q3)
> Explain the structure and function of a single artificial neuron with neat diagrams.

*Page plan (about 6 pages, 5 diagrams):* p1 §1–3 · p2 §4–5 · p3 §6 · p4 §7 · p5 §8–9 · p6 §10–11.

### 1. Introduction
An artificial neural network is built from many simple processing elements called neurons. Like a biological neuron, which receives signals on its dendrites, adds them in the soma and fires along its axon, an artificial neuron receives inputs through weighted links, adds them and produces one output. Understanding one neuron explains how the whole network works.

### 2. Definition (architecture of ANN, prof p5)
> [!note] Definition
> An **ANN** is an efficient information processing system that resembles a biological neural network. It has a **large number of highly interconnected processing elements** called **nodes, units or neurons**, which usually operate in parallel. Each neuron is connected to others by a **connection link**, and each link has a **weight** that contains information about the input signal; the neuron uses this information to solve the problem. An **artificial neuron** is one such processing element: it receives input signals through weighted links, computes a **net input**, and applies an **activation function** to produce a single output.

The collective behaviour of the neurons gives the ability to **learn, recall and generalise**, like the human brain; hence the processing elements are called (artificial) neurons.

### 3. Structure of a single neuron (Fig. 2-1) ✏️ Diagram 1

![[u1-03-fig2-1.svg|400]]

- **X₁ and X₂** are **input neurons**; they transmit the signals x₁, x₂.
- **Y** is the **output neuron**; it receives the signals.
- **w₁ and w₂** are the **weights** of the interconnections.
- Each neuron has an **internal state** called its **activation (activity level)**, which depends on the input signals it receives.
- A neuron sends **only one signal at a time**, which can be transmitted to **several other neurons**.

### 4. Mathematical model of an artificial neuron (Fig. 2-5) ✏️ Diagram 2

![[u1-03-fig2-5.svg|620]]

Inputs X₁ … Xₙ arrive through weights w₁ … wₙ at the **processing element Y**. Its upper half (Σ) forms the net input y_in; its lower half shows y_in and the output y. The output branches, like an axon, to other neurons.

### 5. Function: net input and output (prof p5–6)
> [!note] The two equations of a neuron
> **Net input:** y_in = x₁w₁ + x₂w₂;  for n inputs **y_in = Σᵢ₌₁ⁿ xᵢwᵢ**
> **Output:** **y = f(y_in)**, where f is the **activation function** applied over the net input.

- The calculation of the net input is like evaluating a **pure linear function**.
- The activation function turns the net input into the output. For example, a binary step gives y = 1 if y_in ≥ θ, else 0; a sigmoid gives a graded output between 0 and 1.

### 6. Working of a single neuron, step by step ✏️ Diagram 3

```mermaid
flowchart LR
    A["Receive inputs<br/>x₁ … xₙ"] --> B["Weigh each<br/>xᵢ · wᵢ"]
    B --> C["Sum<br/>y_in = Σ xᵢwᵢ"]
    C --> D["Activate<br/>y = f(y_in)"]
    D --> E["Transmit y<br/>to other neurons"]
```

1. **Receive** the input signals x₁ … xₙ from input neurons (or other neurons).
2. **Weigh** each signal by its connection weight wᵢ (the information on the link).
3. **Sum** them into the net input y_in = Σ xᵢwᵢ.
4. **Activate:** apply f to get y = f(y_in), the neuron's activation level.
5. **Transmit** the single output signal to one or more other neurons.

### 7. Weight is equivalent to slope (Figs. 2-2 and 2-3) ✏️ Diagram 4
Fig. 2-2 is the neural net of a **pure linear equation**: input x → neuron X → weight m → neuron Y → output **mx**. So y = mx: the **slope m is multiplied directly with the input**. When the slope and the input vary linearly, the output also varies linearly (Fig. 2-3, the graph of y = mx). Hence **the weight in an ANN is equivalent to the slope of a straight line**: it decides how strongly an input affects the output. A larger weight means a stronger effect; a negative weight reverses the effect. Learning means changing these slopes. *(Draw both panels of the slope figure in Part 1.)*

### 8. Worked examples
**(a) Two inputs, step activation (own numbers):** x = (1, 0.5), w = (0.4, 0.6): y_in = 1 × 0.4 + 0.5 × 0.6 = **0.7**. With a binary step at θ = 0.5, y = 1 (fires).

**(b) Three inputs with a bias and an inhibitory weight** *(the general model with bias is in [[NN-U1-05 Models of Artificial Neuron]])*: x = (0.8, 0.6, 0.4), w = (0.1, 0.3, −0.2), b = 0.35.

| Step | Calculation | Value |
|---|---|---|
| x₁w₁ | 0.8 × 0.1 | 0.08 |
| x₂w₂ | 0.6 × 0.3 | 0.18 |
| x₃w₃ (inhibitory) | 0.4 × (−0.2) | −0.08 |
| y_in = b + Σ xᵢwᵢ | 0.35 + 0.08 + 0.18 − 0.08 | **0.53** |
| Binary step (fire if y_in ≥ 0) | 0.53 ≥ 0 | **y = 1** |
| Binary sigmoid | 1 / (1 + e^(−0.53)) | **y = 0.6295** |

The negative weight reduced the sum by 0.08, just as an inhibitory synapse would.

### 9. Structure and function in one table

| Part | Symbol | Function |
|---|---|---|
| Input neuron | Xᵢ, signal xᵢ | Receives and passes the input |
| Weight | wᵢ | Strength of the link; stores knowledge; acts as a slope |
| Summation | Σ → y_in | Adds the weighted inputs (linear) |
| Activation function | f | Converts the net input into the output |
| Output | y = f(y_in) | One signal, sent to several neurons |

### 10. Link to the biological neuron
Each part copies a part of the real neuron: inputs and weights ↔ dendrites and synapses, Σ ↔ soma, f with threshold ↔ firing, output ↔ axon. The full mapping (Table 2-1 and figure) is in [[NN-U1-04 Biological Neuron Equivalencies]] §4. Write one line of it here.

### 11. Conclusion
A single artificial neuron receives inputs, weighs them, sums them into the net input y_in = Σ xᵢwᵢ and passes the sum through an activation function to give y = f(y_in), which it sends to several other neurons. Its weights act like the slopes of straight lines and hold the network's knowledge; many such neurons working in parallel form an ANN that can learn, recall and generalise.

---

## Part 3 · Shorter answers (built from Part 2)

### 14 marks · T-11680 Q3 (function of a single neuron part)
Write **§3, §4, §5, §6 and §8(a)** here, after the "what is ANN + need" sections listed in [[NN-U1-01 Need of ANN]] Part 3.

### 7 marks · T-11771 Q2(b): structure and function of a single neuron (+ biological neuron, + equivalence)
The plan for the whole question is in [[NN-U1-02 Biological Neurons and Memory]] Part 3. This note's share (≈1 page): §3 (Fig. 2-1 + bullets) and §5 (the two equations), plus §8(a) if space allows.

### 2 marks · Likely: What is the net input of a neuron? How is the output obtained?
The **net input** is the weighted sum of all inputs arriving at a neuron. For input neurons X₁, X₂ sending signals to Y through weights w₁, w₂: **y_in = x₁w₁ + x₂w₂**, and for n inputs **y_in = Σᵢ₌₁ⁿ xᵢwᵢ**. The **output** is obtained by applying an **activation function** over the net input: **y = f(y_in)**. The net input is a pure linear function of the inputs; the activation function decides the final response (for a step, fire if y_in ≥ θ). Example: x = (1, 0.5), w = (0.4, 0.6) gives y_in = 0.7. *Draw Fig. 2-1.*

### 2 marks · Likely: Why is a weight in an ANN said to be equivalent to a slope?
For the net of a pure linear equation (Fig. 2-2), input x passes through a link of weight m to give **y = mx**, a straight line through the origin whose **slope is m** (Fig. 2-3). The input is multiplied directly by m, so when the input and the slope vary linearly, the output varies linearly. Hence the weight decides how steeply the output changes with the input: a large weight means a strong effect, a small weight a weak one, and a negative weight reverses it. Learning means changing these slopes. *Draw x → (X) → [m] → (Y) → mx and the y = mx graph.*

> [!tip] Remember
> - Prof's heading: "Architecture of Artificial Neural Network" (pp. 5–6).
> - Fig. 2-1: X₁, X₂ (input neurons) → w₁, w₂ → Y (output neuron).
> - y_in = x₁w₁ + x₂w₂ (Σ xᵢwᵢ for n) · y = f(y_in).
> - Activation = internal state; one signal at a time, sent to many neurons.
> - Weight = slope m of y = mx (Figs. 2-2, 2-3).
> - Draw: Fig. 2-1, Fig. 2-5, the 5-step pipeline, the slope figure.

---
Previous: [[NN-U1-02 Biological Neurons and Memory]] · Next: [[NN-U1-04 Biological Neuron Equivalencies]] · [[NN-U1 - Quick Revision]]
