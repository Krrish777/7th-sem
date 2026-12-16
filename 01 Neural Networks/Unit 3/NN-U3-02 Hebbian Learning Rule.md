---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Hebbian Learning Rule"
priority: "P1 — asked in both GU papers"
past_paper_count: 3
prof_notes: "Unit III pp. 3–4"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 3 · Topic 2: Hebbian Learning Rule

> [!danger] ⭐ P1. Asked in all three papers
> **T-11680:** Q6 [14] define learning + Hebbian + delta · Q1(d) [2] what is the Hebbian rule. **T-11771 (2025) Q6(a) [7]:** learning types + Hebbian, correlation, competitive with examples. **Pre-University Q7(a) [7]:** rule comparison.
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U3 - Quick Revision]]

**Builds on:** [[NN-U3-01 Learning and Types of Learning]] (every rule is δw = α · signal · xᵢ). **Unit II version:** [[NN-U2-02 Hebb Network with AND and OR]]. **Supervised twin:** [[NN-U3-04 Correlation Learning Rule]]. **Used again in:** [[NN-U4-02 Hebb Rule and Outer Product Training]].

---

## Part 1 · Understand it first

### The idea
Hebb (1949) guessed how brains learn: if neuron A keeps helping to fire neuron B, the connection A → B gets stronger. The professor writes the principle as **"neurons that fire together, wire together."** As a formula: change each weight by **input × output**,

**δw = α xᵢ y**

If the input and the output have the same sign ("same phase") the product is positive and the weight grows; opposite signs shrink it; if either is 0, nothing changes.

![[u3-02-hebbian-neuron.svg|640]]

### Why it is unsupervised
The signal is the neuron's **own output y**. No target and no error appear anywhere, so no teacher is needed. The rule simply reinforces whatever the neuron already does when it sees an input.

### Unit II vs Unit III: what really changed
In Unit II's Hebb **net**, the output is clamped to the target (y = t) during training. That turns the rule into **δw = xᵢ t**, which is exactly the **correlation rule** of [[NN-U3-04 Correlation Learning Rule]], a supervised rule. Unit III's Hebbian rule uses the **actual** output instead, which is why the professor calls it unsupervised.

| | Unit II Hebb net | Unit III Hebbian rule |
|---|---|---|
| Formula | wᵢ(new) = wᵢ(old) + xᵢy, with **y = t** | δw = α xᵢ y, with **y = f(net)** |
| Learning rate | None (α = 1) | α |
| Teacher? | Yes (target clamped) | No |

### The weakness you should be able to explain: positive feedback
Because the update reinforces the current output, showing the same pattern again makes the output *more* confident, which makes the next update just as big. The weights **never stop growing**: there is no error to say "that's enough". The perceptron rule, by contrast, stops as soon as the output is right.

![[u3-02-hebbian-growth.svg|560]]

> [!tip] In terms you already know
> δw ∝ xᵢ·y is a running **correlation** between each input and the neuron's output. Summed over many inputs it picks out the directions in the data that co-occur most, which is why Hebbian learning is linked to feature extraction (principal components) and to the outer-product memories of Unit IV. Practical versions add a normalisation term to stop the unbounded growth.

---

## Part 2 · The 14-mark answer

> [!question] The Hebbian half of T-11680 Q6 [14] (also "explain the Hebbian learning rule in detail")
> Define learning (from [[NN-U3-01 Learning and Types of Learning]]), then write this Part 2 (≈ 2½–3 pages), then the delta rule.

*Page plan for this part (about 3 pages, 3 diagrams):* p1 §1–4 · p2 §5–7 · p3 §8–10.

### 1. Introduction
The Hebbian rule is the oldest and simplest learning rule. It comes from Donald Hebb's 1949 idea of how synapses in the brain strengthen with use, and it forms the foundation of many learning processes in ANNs.

### 2. Hebb's postulate and definition
*Hebb (1949):* "When an axon of cell A is near enough to excite cell B and repeatedly or persistently takes part in firing it, some growth process or metabolic change takes place in one or both cells such that A's efficiency, as one of the cells firing B, is increased."

> [!note] Definition (professor)
> *Principle:* "neurons that fire together, wire together." The Hebbian learning rule is an **unsupervised** learning algorithm used to adjust the weights between nodes. The connection strength between two neurons changes depending on their **activity patterns**.

### 3. The rule in words
1. When two neighbouring neurons operate **in the same phase at the same time**, the weight between them **increases**.
2. If they operate **in opposite phases**, the weight **decreases**.
3. When there is **no signal correlation**, the weight **remains unchanged**.

Sign of the weight: if both nodes receive inputs that are both positive **or** both negative, the resulting weight is **strongly positive**; if one is positive and the other negative, it is **strongly negative**.

### 4. Mathematical formulation ✏️ Diagram 1
> [!important] Hebbian rule
> **δw = α xᵢ y**,  **w_new = w₀ + δw**
> δw = change in weight · α = learning rate · xᵢ = input · y = output of the neuron (w₀ = old weight).

Vector form *(from the GU solutions)*: w(new) = w(old) + α f(wᵀx) x; the learning signal is the output itself.

Draw the Hebbian neuron (Part 1): inputs x₁ … xₙ, weights, Σ → f → y; y and xᵢ into a multiplier with α; δw back to the weights. Write "no target" beside it.

### 5. Phase table

| xᵢ | y | xᵢ·y | δw = α xᵢ y | Weight |
|---|---|---|---|---|
| + | + | + | positive | increases (same phase) |
| − | − | + | positive | increases (same phase) |
| + | − | − | negative | decreases (opposite phase) |
| − | + | − | negative | decreases (opposite phase) |
| 0 | any | 0 | 0 | unchanged (no correlation) |

This is also why **bipolar** values are preferred: with 0/1 data a 0 makes the product 0 and nothing is learned.

### 6. Algorithm ✏️ Diagram 2

```mermaid
flowchart TD
    A(["Start: small random weights w, choose α"]) --> B["Present the next input x"]
    B --> C["net = Σ wᵢxᵢ ;  y = f(net)"]
    C --> D["δw = α xᵢ y ;  w_new = w₀ + δw"]
    D --> E{"All inputs and cycles done?"}
    E -- "No" --> B
    E -- "Yes" --> F(["Stop (no error to check)"])
```

### 7. Worked examples
**(a) Professor-style example (bipolar sign output).** α = 0.1, w₀ = [0.2, −0.1, 0.1], x = [1, −1, 1].
- net = 0.2(1) + (−0.1)(−1) + 0.1(1) = **0.4** → y = **+1**.
- δw = 0.1 × [1, −1, 1] × 1 = **[0.1, −0.1, 0.1]** → w_new = **[0.3, −0.2, 0.2]**.

Inputs 1 and 3 were in the same phase as the output, so their weights grew; input 2 was in the opposite phase, so its weight became more negative.

**(b) One full cycle** *(asked in paper T-11680 Q6, not in prof notes; Zurada's data, α = 1, sgn output)*. w¹ = [1, −1, 0, 0.5]; x₁ = [1, −2, 1.5, 0], x₂ = [1, −0.5, −2, −1.5], x₃ = [0, 1, −1, 1.5].

| Step | Input | net = wᵀx | y = sgn(net) | New w = w + y·x |
|---|---|---|---|---|
| 1 | x₁ | 3 | +1 | [2, −3, 1.5, 0.5] |
| 2 | x₂ | −0.25 | −1 | [1, −2.5, 3.5, 2] |
| 3 | x₃ | −3 | −1 | **[1, −3.5, 4.5, 0.5]** |

With a sgn output each step adds or subtracts the whole input. **Same data, continuous bipolar sigmoid** y = 2/(1 + e^(−net)) − 1: nets 3, −0.1551, −3.3600; outputs 0.9051, −0.0774, −0.9329; final w = **[1.8277, −3.7044, 2.4454, −0.7832]**. In step 2 the output is near 0, so the weights hardly change: the continuous rule changes weights a lot only when the neuron responds strongly.

### 8. Features, advantages and limitations
- **Unsupervised:** uses only the neuron's own input and output.
- **Local:** each weight needs only the two signals at its ends.
- **Biologically inspired:** Hebb's synapse-strengthening idea.
- **Positive feedback:** weights can keep growing with repeated presentations (draw the growth figure); the result depends on the order of inputs.
- **Foundation of other rules:** correlation rule (target in place of output) and the outer-product rule for associative memories (Unit IV).

| Advantages | Limitations |
|---|---|
| Simple, local, no teacher needed | No error checking |
| Biologically plausible | Weights can grow without bound |
| One formula for any activation | Works poorly with binary (0/1) data |

### 9. Hebbian vs delta rule (for T-11680 Q6) ✏️ Diagram 3: draw the two block diagrams side by side

| Basis | Hebbian rule | Delta rule |
|---|---|---|
| Formula | δw = α xᵢ y | δw = α xᵢ (tᵢ − y) y′ |
| Learning signal | Output y | Error × slope (tᵢ − y) y′ |
| Type | Unsupervised | Supervised |
| Activation | Any (sign or sigmoid) | Must be differentiable |
| Uses error? | No | Yes, its size too |
| Stability | Weights can grow without bound | Converges towards minimum squared error |
| Main use | Associative memory, feature discovery | Adaline / LMS, back-propagation |

### 10. Applications and conclusion
**Applications:** associative memories (Hebb / outer-product rule, Unit IV), the Hebb nets of Unit II, feature extraction.

**Conclusion.** The Hebbian rule changes each weight in proportion to the product of its input and the neuron's output, δw = α xᵢ y, strengthening connections between neurons active in the same phase and weakening those in opposite phases. It is unsupervised, local and simple, but has no error control, so its weights can grow without limit. With the target in place of the output it becomes the supervised correlation rule.

---

## Part 3 · Shorter answers (built from Part 2)

### 14 marks · T-11680 Q6: define learning; Hebbian and delta
[[NN-U3-01 Learning and Types of Learning]] Part 3 gives the full recipe. From this note write §2–§7(a) and §9; add §7(b) if time allows.

### 7 marks · T-11771 Q6(a), Hebbian block (≈ ⅔–1 page)
§2 (definition), §3 (three phase cases), §4 formula + Diagram 1, the first three rows of §5, example §7(a). Then the correlation block from [[NN-U3-04 Correlation Learning Rule]] Part 3.

### 7 marks · "Hebbian rule" alone
§1–§5, §7(a), §8, §10.

### 2 marks · T-11680 Q1(d): What is the Hebbian learning rule?
The **Hebbian rule** is an **unsupervised** learning rule based on the principle "neurons that fire together, wire together": the weight between two neurons changes with their activity. If two neighbouring neurons operate in the **same phase** at the same time, the weight between them **increases**; in **opposite phases** it **decreases**; with **no correlation** it is **unchanged**. Formula: **δw = α xᵢ y**, w_new = w₀ + δw (α learning rate, xᵢ input, y output). Example: α = 0.1, x = [1, −1, 1], y = +1 gives δw = [0.1, −0.1, 0.1]. *Draw the first three rows of the phase table.*

### 2 marks · Likely: Why is the Hebbian rule called unsupervised?
Its weight change **δw = α xᵢ y** uses only the input xᵢ and the neuron's **own output y**; no target or desired output appears, so no teacher is needed. The network strengthens connections between units active together and discovers correlations in the input by itself. Replacing y by the target t gives δw = α xᵢ tⱼ, the **supervised correlation rule**.

> [!tip] Remember
> - "Neurons that fire together, wire together" (prof's principle; Hebb 1949).
> - **δw = α xᵢ y**, w_new = w₀ + δw; **unsupervised** (own output, no target).
> - Same phase → w ↑ · opposite → w ↓ · no correlation → unchanged.
> - Example: w₀ = [0.2, −0.1, 0.1], x = [1, −1, 1] → y = +1 → w = [0.3, −0.2, 0.2].
> - Weakness: no error, so weights grow without limit. Unit II Hebb net (y = t) = correlation rule.

---
Previous: [[NN-U3-01 Learning and Types of Learning]] · Next: [[NN-U3-03 Perceptron Learning Rule]] · [[NN-U3 - Quick Revision]] · [[NN - Home]]
