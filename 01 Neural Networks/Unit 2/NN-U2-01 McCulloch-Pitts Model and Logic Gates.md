---
type: "topic"
subject: "Neural Networks"
unit: 2
syllabus_topics:
  - "McCulloch and Pitts Neural Network (MCP Model): Architecture"
  - "Solution of AND, OR, XOR function using MCP model"
priority: "P1 — asked in both GU papers"
past_paper_count: 3
prof_notes: "Unit II pp. 1–6"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 2 · Topic 1: McCulloch–Pitts Model and Logic Gates

> [!danger] ⭐ P1. Asked in all three papers
> **T-11680 Q4 [14]:** MCP model in detail, architecture, AND, OR, XOR. **T-11771 (2025):** Q4(a) MCP + AND, OR [7] · Q4(b) why XOR fails [7, with Hebb] · Q1(c), Q1(d) [2]. **Pre-University:** Q4(a) design Y = (X1 AND X2) OR (NOT X3) [7] · Q1(c) [2].
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U2 - Quick Revision]]

**Builds on:** [[NN-U1-05 Models of Artificial Neuron]] (weighted sum + activation). **Leads to:** [[NN-U2-02 Hebb Network with AND and OR]], where the weights start being *learned* instead of designed.

---

## Part 1 · Understand it first

### The problem it solved (1943)
McCulloch (a neuroscientist) and Pitts (a logician) asked: *can a brain cell compute logic?* A real neuron either fires a spike or doesn't; it gets signals that push it to fire (excitatory) or stop it (inhibitory). They stripped this down to the smallest maths that keeps that behaviour, and showed that networks of these units can compute any true/false (Boolean) function. That made "the brain as a computer" a precise idea.

### The idea in one line
An M–P neuron is a **weighted vote with a cutoff**: add up the inputs that are on (each times its weight), and output 1 if the total reaches the threshold θ, else 0.

> [!tip] In terms you already know
> It is one linear layer followed by a hard step: `y = 1 if w·x ≥ θ else 0`. Nothing is trained. **You** pick w and θ by looking at the truth table, the way you would hand-write an `if` rule. Every later model in this unit keeps this shape and only changes *how the weights get set*.

### Walk through AND by hand
Give both inputs weight 1. The net input y_in = x₁ + x₂ can only be 0, 1 or 2. AND must output 1 only for (1, 1), the only row where y_in = 2, so set **θ = 2**. For OR, any row with at least one input on must fire, so set **θ = 1**. Same weights, different cutoff, different gate.

### The picture that explains everything: a neuron draws one straight line
The neuron fires when w₁x₁ + w₂x₂ ≥ θ. The set of points where w₁x₁ + w₂x₂ = θ is a **straight line** in the (x₁, x₂) plane: the neuron fires on one side of it and stays silent on the other. So a single neuron can only compute functions whose 1-points and 0-points can be split by one straight line (**linearly separable**).

![[u2-01-separability.svg|720]]

AND and OR pass. **XOR fails**: its two 1-points sit on one diagonal and its two 0-points on the other. Any line that puts both green points on one side puts a red point there too. (This is also why logistic regression, whose boundary is a straight line too, can't learn XOR without extra features.)

### How a hidden layer fixes it
Use two neurons, each drawing **one** line. Z₁ fires only at corner (1, 0) and Z₂ only at corner (0, 1). Now look at the data through their eyes, as points (z₁, z₂): (0,0) and (1,1) both become (0, 0), while (1,0) → (1, 0) and (0,1) → (0, 1). In this new space a plain OR neuron separates them with one line.

![[u2-01-xor-two-lines.svg|720]]

> [!tip] Why this matters beyond the exam
> This is the whole reason deep networks exist: **hidden layers re-describe the data until a straight line is enough.** The professor's phrase for it is "an intermediate layer is necessary".

### What it can't do
It cannot learn: every weight is designed by hand. Inputs and outputs are only 0/1. The next topics add learning: Hebb (learn from correlation), the perceptron (learn from mistakes) and Adaline (learn from the size of the error).

---

## Part 2 · The 14-mark answer

> [!question] T-11680 Q4 · 14 marks
> Explain the McCulloch and Pitts (MCP) model of the artificial neuron in detail. Discuss its architecture and solution of AND, OR, XOR function using MCP model.

*Page plan (about 6 pages, 6 diagrams):* p1 §1–3 · p2 §4–6 · p3 §7–8 · p4 §9–10 · p5 §11 · p6 §12–14.

### 1. Introduction
The McCulloch–Pitts (M–P) neuron, proposed by **Warren McCulloch and Walter Pitts in 1943**, is the earliest artificial neuron. It reduces the biological neuron to binary inputs, excitatory and inhibitory connections, a summation and a fixed threshold. They showed that networks of such neurons can perform any logical (Boolean) computation, so M–P neurons are the building blocks of logic functions and the starting point of later networks (Hebb net, perceptron, Adaline).

### 2. Definition
> [!note] Definition
> The **M–P neuron** is a binary threshold unit. M–P neurons are connected by **directed weighted paths**; the activation is **binary** (the neuron fires, 1, or does not fire, 0); weights are **excitatory (positive, all equal to w)** or **inhibitory (negative, −p)**; and the neuron **fires when its net input reaches a fixed threshold θ**. There is **no training algorithm**: weights and threshold are found by **analysis**.

### 3. Architecture (Fig. 2-18) ✏️ Diagram 1

![[u2-01-mp-neuron.svg|620]]

- **Inputs X₁ … Xₙ** are excitatory, each with the same weight **w > 0**.
- **Inputs Xₙ₊₁ … Xₙ₊ₘ** are inhibitory, each with weight **−p (p > 0)**.
- **Output neuron Y** computes the net input **y_in = Σ xᵢwᵢ** and compares it with θ.
- The output is binary and can feed other M–P neurons, so they can be connected in layers.

| Biological part | M–P element |
|---|---|
| Dendrites (incoming signals) | Binary inputs xᵢ |
| Excitatory / inhibitory synapse | Weight +w / −p |
| Soma (adds signals) | Net input y_in = Σ xᵢwᵢ |
| Axon hillock (fire or not) | Threshold θ |
| Axon (all-or-none spike) | Output y ∈ {0, 1} |

### 4. Firing rule (activation function) ✏️ Diagram 2

**y = f(y_in) = 1 if y_in ≥ θ;  0 if y_in < θ**

![[u2-01-mp-step.svg|380]]

This binary step is the all-or-none firing of a real neuron. (The professor's prose says "greater than the threshold", but his formula and every example fire at y_in ≥ θ. Write ≥.)

### 5. Threshold conditions
- **Absolute inhibition:** any one active inhibitory input must stop the neuron, even when all n excitatory inputs are on. The largest net input in that case is nw − p, so **θ > nw − p**.
- **Firing on k inputs:** the neuron fires when k or more excitatory inputs are on (and no inhibitory input) if **kw ≥ θ > (k − 1)w**.
- The threshold plays the major role; it is fixed for each neuron.

### 6. Working and design method
**Working:** (1) receive binary inputs; (2) multiply each by +w or −p; (3) sum to y_in; (4) compare with θ; (5) send y = 1 or 0 to the next neuron.

**Design method for a gate:** write the truth table → choose weights (+1 for inputs that help, −1 for inputs that block) → compute y_in for every row → pick θ so that every 1-row has y_in ≥ θ and every 0-row has y_in < θ → if no θ works, the function is not linearly separable, so use an intermediate layer.

### 7. Solution of AND
Take **w₁ = w₂ = 1**, so y_in = x₁ + x₂.

| x₁ | x₂ | y_in = x₁ + x₂ | Target y | y with θ = 2 |
|---|---|---|---|---|
| 1 | 1 | 2 | 1 | 1 |
| 1 | 0 | 1 | 0 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 0 | 0 | 0 | 0 | 0 |

Only (1, 1) must fire, so **θ = 2**. Check with the inhibition formula: θ ≥ nw − p = 2 × 1 − 0 = 2. **Result: w₁ = w₂ = 1, θ = 2.**

### 8. Solution of OR ✏️ Diagram 3
Same weights, w₁ = w₂ = 1. Every row with at least one input on must fire (k = 1): kw ≥ θ > (k − 1)w gives 1 ≥ θ > 0, so **θ = 1**.

| x₁ | x₂ | y_in | Target y | y with θ = 1 |
|---|---|---|---|---|
| 1 | 1 | 2 | 1 | 1 |
| 1 | 0 | 1 | 1 | 1 |
| 0 | 1 | 1 | 1 | 1 |
| 0 | 0 | 0 | 0 | 0 |

**Result: w₁ = w₂ = 1, θ = 1.** AND and OR use the same net; only θ changes. Draw both nets as one figure: X₁, X₂ → Y with weights 1, 1, and write "AND: θ = 2, OR: θ = 1" beside Y. Then draw the separability figure (Part 1): for AND the line x₁ + x₂ = 2, for OR the line x₁ + x₂ = 1, and for XOR no line.

### 9. ANDNOT, y = x₁ x̄₂ (the professor's step towards XOR)
Weights **w₁ = 1, w₂ = −1**, so y_in = x₁ − x₂: (1,1) → 0, (1,0) → 1, (0,1) → −1, (0,0) → 0. Only (1, 0) must fire, so **θ = 1** (check: θ ≥ nw − p = 2 × 1 − 1 = 1, taking only the magnitude of p). The inhibitory weight lets one input block the other. (NOT of one input: w = −1, θ = 0.)

### 10. XOR: why one M–P neuron cannot do it ✏️ Diagram 4 (the XOR panel)
XOR outputs 1 for (0,1) and (1,0), and 0 for (0,0) and (1,1). Suppose one neuron with w₁, w₂, θ computes it:
1. (0, 0) → 0 needs 0 < θ, so **θ > 0**.
2. (1, 0) → 1 needs **w₁ ≥ θ**; (0, 1) → 1 needs **w₂ ≥ θ**.
3. Adding: w₁ + w₂ ≥ 2θ > θ.
4. But (1, 1) → 0 needs **w₁ + w₂ < θ**. Contradiction.

So no weights and threshold exist. Geometrically, the 1s lie on one diagonal and the 0s on the other, and no straight line separates them: **XOR is not linearly separable**, and a single-layer net is not sufficient.

### 11. XOR with a two-layer M–P network ✏️ Diagrams 5 and 6
Write XOR as **y = x₁x̄₂ + x̄₁x₂ = z₁ OR z₂**, with z₁ = x₁x̄₂ and z₂ = x̄₁x₂. Then design each neuron by the professor's case analysis.

**Hidden neuron Z₁ = x₁x̄₂** (targets 0, 0, 1, 0 for (0,0), (0,1), (1,0), (1,1)):
- Case 1, w₁₁ = w₂₁ = 1: z₁_in = 0, 1, 1, 2. Cannot separate (1,0) from (0,1), so not possible.
- Case 2, **w₁₁ = 1, w₂₁ = −1**: z₁_in = 0, −1, 1, 0. Fires only for (1,0) with **θ = 1**. ✔

**Hidden neuron Z₂ = x̄₁x₂** (targets 0, 1, 0, 0):
- Case 1, w₁₂ = w₂₂ = 1: z₂_in = 0, 1, 1, 2. Not possible.
- Case 2, **w₁₂ = −1, w₂₂ = 1**: z₂_in = 0, 1, −1, 0. Fires only for (0,1) with **θ = 1**. ✔

**Output neuron Y = z₁ OR z₂**, with **v₁ = v₂ = 1, θ = 1**:

| x₁ | x₂ | z₁_in | z₁ | z₂_in | z₂ | y_in = z₁ + z₂ | y | XOR |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 ✔ |
| 0 | 1 | −1 | 0 | 1 | 1 | 1 | 1 | 1 ✔ |
| 1 | 0 | 1 | 1 | −1 | 0 | 1 | 1 | 1 ✔ |
| 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 | 0 ✔ |

![[u2-01-xor-network.svg|640]]

**Final XOR weights:** w₁₁ = w₂₂ = 1 (excitatory), w₁₂ = w₂₁ = −1 (inhibitory), v₁ = v₂ = 1, **θ = 1 for Z₁, Z₂ and Y**. **How it works:** each hidden neuron draws one line and isolates one "1" corner. In (z₁, z₂) space, both 0-points collapse to (0, 0), so the OR neuron separates them with one line (Diagram 6 = the two-panel figure in Part 1).

### 12. Features, advantages and limitations
1. All-or-none binary output; fixed threshold; equal excitatory weights into a neuron.
2. Absolute inhibition (θ > nw − p).
3. No learning: weights and threshold set by analysis.
4. AND, OR and NOT neurons can be combined to build any Boolean function.

| Advantages | Limitations |
|---|---|
| Very simple; verified by a truth table | No learning; weights designed by hand |
| First model linking neurons to logic | Binary inputs and outputs only |
| Any logic function possible with layers | A single neuron cannot do XOR |
| Fast: one sum and one comparison | Not biologically realistic |

### 13. Comparison tables

| Gate | w₁ | w₂ | θ | Linearly separable? | Neurons |
|---|---|---|---|---|---|
| AND | 1 | 1 | 2 | Yes | 1 |
| OR | 1 | 1 | 1 | Yes | 1 |
| ANDNOT (x₁x̄₂) | 1 | −1 | 1 | Yes | 1 |
| XOR | — | — | — | **No** | 3 (2 hidden + 1 output) |

| Basis | M–P neuron (1943) | Perceptron (Rosenblatt) |
|---|---|---|
| Weights | Fixed, set by analysis | Adjustable, learned |
| Learning | None | Perceptron learning rule |
| Inputs | Binary | Binary or bipolar |
| Inhibition | Absolute (veto) | Ordinary negative weights |
| Use | Logic functions | Pattern classification |

### 14. Conclusion
The M–P neuron is a binary threshold unit with fixed excitatory (w) and inhibitory (−p) weights; it fires when y_in ≥ θ, and absolute inhibition needs θ > nw − p. AND (w = 1, 1; θ = 2) and OR (w = 1, 1; θ = 1) need one neuron because they are linearly separable. XOR is not linearly separable, so one neuron fails, but a two-layer net (z₁ = x₁x̄₂, z₂ = x̄₁x₂, y = z₁ OR z₂, θ = 1 everywhere) solves it. Because the model cannot learn, the next step was learnable weights: the Hebb net, the perceptron and Adaline.

---

## Part 3 · Shorter answers (built from Part 2, nothing new to learn)

### 7 marks · T-11771 Q4(a): MCP model with architecture; solve AND and OR
Write Part 2 **§1, §2, §3 (diagram + bullets), §4, §7, §8, §14**. Skip the biology table if short of time. That is about 3½ pages.

### 7 marks · T-11771 Q4(b), XOR part: "why XOR cannot be implemented using the MCP model"
Write **§10** (the four inequalities and the XOR panel of the separability figure) plus one paragraph and the network figure from **§11**. Then go to the Hebb part in [[NN-U2-02 Hebb Network with AND and OR]].

### 7 marks · PU Q4(a): design an M–P net for Y = (X1 AND X2) OR (NOT X3)
Use the design method of §6, gate by gate:
- **Z₁ = X1 AND X2:** w = 1, 1; θ = 2.
- **Z₂ = NOT X3:** w = −1; θ = 0 (fires only when x₃ = 0).
- **Y = Z₁ OR Z₂:** v = 1, 1; θ = 1.

A single neuron also works because this function is linearly separable: **w = (1, 1, −2), θ = 0**.

| x₁ x₂ x₃ | 000 | 001 | 010 | 011 | 100 | 101 | 110 | 111 |
|---|---|---|---|---|---|---|---|---|
| Target Y | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 1 |
| Single neuron y_in = x₁ + x₂ − 2x₃ | 0 | −2 | 1 | −1 | 1 | −1 | 2 | 0 |
| y (θ = 0) | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 1 |

Draw the three-neuron network (two inputs to Z₁, X3 to Z₂, both to Y), then the 8-row table. Both designs were checked on all 8 rows.

### 2 marks · T-11771 Q1(c): What is the MCP neuron model?
The McCulloch–Pitts neuron (1943) is the earliest artificial neuron. It is a binary threshold unit: inputs arrive on directed weighted paths with excitatory weights (+w, all equal) or inhibitory weights (−p). The neuron fires (y = 1) if y_in = Σ xᵢwᵢ ≥ θ, otherwise y = 0. Absolute inhibition requires θ > nw − p. It has no training algorithm; weights and θ are fixed by analysis. Example: w₁ = w₂ = 1, θ = 2 gives AND. *Draw the small M–P neuron (§3).*

### 2 marks · T-11771 Q1(d) / PU Q1(c): Why is XOR not linearly separable (why can't a single-layer net solve it)?
A single neuron fires when w₁x₁ + w₂x₂ ≥ θ, so its boundary is one straight line. XOR's 1-outputs (0,1), (1,0) and 0-outputs (0,0), (1,1) lie on opposite diagonals, so no line separates them. Algebraically, θ > 0, w₁ ≥ θ and w₂ ≥ θ give w₁ + w₂ > θ, but (1,1) → 0 needs w₁ + w₂ < θ: a contradiction. A hidden layer is needed (z₁ = x₁x̄₂, z₂ = x̄₁x₂, y = z₁ OR z₂). *Draw the XOR square with ● and ○.*

### 2 marks · Likely: condition for absolute inhibition
Inhibition is absolute when one active inhibitory input stops firing however many excitatory inputs are on. The worst case is all n excitatory inputs on plus one inhibitory input: y_in = nw − p. This must stay below θ, so **θ > nw − p**. The neuron fires on k or more excitatory inputs when kw ≥ θ > (k − 1)w.

> [!tip] Remember
> - M–P (1943): binary; excitatory w (all equal), inhibitory −p; fixed θ; **no training**, design by analysis.
> - Fire if y_in ≥ θ · absolute inhibition θ > nw − p · k inputs: kw ≥ θ > (k − 1)w.
> - AND (1, 1; θ = 2) · OR (1, 1; θ = 1) · ANDNOT (1, −1; θ = 1).
> - XOR = z₁ OR z₂: w₁₁ = w₂₂ = 1, w₁₂ = w₂₁ = −1, v₁ = v₂ = 1, θ = 1 everywhere.
> - One neuron = one straight line. XOR needs two lines, so a hidden layer.

---
Previous: [[NN-U1-08 Applications of ANN]] · Next: [[NN-U2-02 Hebb Network with AND and OR]] · [[NN-U2 - Quick Revision]]
