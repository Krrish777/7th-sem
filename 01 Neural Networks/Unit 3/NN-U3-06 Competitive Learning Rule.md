---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Competitive Learning Rule"
priority: "P2 — asked in one GU paper"
past_paper_count: 2
prof_notes: "Unit III pp. 8–9"
layout: "understand → long answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 3 · Topic 6: Competitive Learning Rule (Winner-Takes-All)

> [!warning] P2. Asked in two papers
> **T-11771 (2025) Q6(a) [7]:** learning types + Hebbian, correlation and **competitive** rules with examples. **Pre-University Q7(a) [7]:** "Competitive Learning (Winner-Take-All) with mathematical weight update formulation".
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U3 - Quick Revision]]

**Builds on:** [[NN-U1-05 Models of Artificial Neuron]] (the competitive net / Maxnet, weights −ε). **Pairs with:** [[NN-U3-02 Hebbian Learning Rule]] and [[NN-U3-04 Correlation Learning Rule]] (the other rules in T-11771 Q6(a)). **History:** Kohonen's self-organising map (1972) in [[NN-U1-07 Evolution of Neural Networks]].

---

## Part 1 · Understand it first

### The problem
With no labels at all, can a network discover **groups** in its data by itself? Competitive learning does it with one simple idea: output units **compete** for each input, and **only the winner learns**.

### How one step works
1. Every output unit computes its net input y_inⱼ = Σ xᵢwᵢⱼ: how well its weight vector matches the input.
2. The unit with the **largest** net input wins: output **1**; all others **0** (winner takes all).
3. **Only the winner's weights move**, a fraction α of the way **towards the input**: **Δwₖ = α (x − wₖ)**. The losers don't change.

![[u3-06-competitive-net.svg|560]]

### Why that produces clusters
Each time a unit wins, its weight vector is pulled toward that input. Over many inputs, a unit keeps winning the inputs that are near it and gets pulled into the **middle of that group**. Each output unit ends up as the **centre (prototype) of one cluster**, and the input's cluster is simply "which unit wins".

![[u3-06-winner-moves.svg|480]]

> [!tip] In terms you already know
> This is **online k-means**: the weight vectors are the centroids, "winner" = the nearest centroid, and Δw = α(x − w) moves that centroid toward the point. No labels and no loss function are needed. The output is a one-hot vector (a hard argmax). Kohonen's self-organising map adds "neighbours of the winner also move a little".

### Where the competition comes from
In the network, the output units are joined to each other by **inhibitory** (negative) lateral connections, like the Maxnet of Unit I (fixed weights −ε). Each unit suppresses the others until only the strongest stays on.

---

## Part 2 · The long answer

> [!question] PU Q7(a) / competitive part of T-11771 Q6(a), written in full
> Explain the competitive (winner-takes-all) learning rule with its mathematical weight-update formulation and a suitable example.

*Page plan (about 3–3½ pages, 3 diagrams):* p1 §1–3 · p2 §4–5 · p3 §6–8.

### 1. Introduction
Competitive learning is an **unsupervised** learning rule: there is no target output. The output neurons compete to respond to each input, and only the winning neuron learns, so each neuron becomes specialised for one group of similar inputs. It is the basis of clustering networks such as Kohonen's self-organising map.

### 2. Definition and principle
> [!note] Definition
> *Principle:* **neurons compete to activate, and only the winner gets updated (Winner-Takes-All).** In the competitive learning rule, the output nodes compete to represent the input pattern, and only one node, the **winner**, is activated.

### 3. The professor's three points ✏️ Diagram 1
1. **Competition among nodes:** all output nodes compete to represent the input pattern. The node with the **highest output** is declared the **winner** and assigned output **1**; all others are assigned **0**.
2. **Neuron activation:** a subset of neurons with **randomly initialised weights** undergoes activation, but only **one neuron, the winner, remains active** at a time.
3. **Weight update:** **only the weights of the winning neuron are updated**; the weights of all other neurons remain unchanged.

Draw the competitive network (Part 1): input layer X₁ … Xₙ fully connected to output layer Y₁ … Yₘ; dashed inhibitory links between the outputs; winner Y₁ = 1, others 0; the winner's incoming weights highlighted.

### 4. Mathematical weight-update formulation (asked in paper, not in the professor's notes)
- Net input of output unit j: **y_inⱼ = Σᵢ xᵢwᵢⱼ**.
- Winner k: the unit with the **largest** y_inⱼ (equivalently, for normalised vectors, the weight vector **closest** to x).
- Output: yₖ = 1 for the winner, yⱼ = 0 for every j ≠ k.

> [!important] Competitive (winner-take-all) rule
> **Δwᵢₖ = α (xᵢ − wᵢₖ)** for the winner k only; **Δwᵢⱼ = 0** for every other unit j ≠ k.

The winner's weight vector moves **a fraction α of the way towards the input**. Repeated over many inputs, each unit's weights settle near the **centre of one cluster**.

### 5. Worked example ✏️ Diagram 2
Two output units with weights w₁ = [0.8, 0.2] (into Y₁) and w₂ = [0.2, 0.6] (into Y₂); input x = [1, 0]; α = 0.5.
- Net inputs: Y₁ = 0.8(1) + 0.2(0) = **0.8**; Y₂ = 0.2(1) + 0.6(0) = **0.2**.
- **Y₁ wins** → Y₁ = 1, Y₂ = 0.
- Update the winner only: w₁(new) = [0.8 + 0.5(1 − 0.8), 0.2 + 0.5(0 − 0.2)] = **[0.9, 0.1]**; w₂ stays [0.2, 0.6].

Y₁'s weights moved closer to x, so Y₁ will win even more strongly for similar inputs: it is becoming the detector for this cluster. Draw the plot from Part 1 (input, winner moving half-way toward it, loser unchanged).

### 6. Features and applications
- **Unsupervised:** no target; the network forms its own categories.
- **Winner-takes-all:** exactly one output active (1), the rest 0.
- **Local update:** only one unit's weights change per input.
- **Lateral inhibition** between outputs creates the competition (Maxnet, −ε).
- **Applications:** clustering, feature detection, vector quantisation, pattern classification without labels (grouping similar images or signals); basis of Kohonen self-organising maps.

### 7. Hebbian vs competitive ✏️ Diagram 3 (optional: the two update arrows)

| Basis | Hebbian | Competitive |
|---|---|---|
| Who updates | Every connection | Only the winner's connections |
| Formula | δw = α xᵢ y | Δwₖ = α (x − wₖ), winner only |
| Output | Any pattern of activity | One unit 1, others 0 |
| Weight growth | Can grow without limit | Bounded: moves toward the inputs |
| Type | Unsupervised | Unsupervised |
| Use | Association, correlation | Clustering, feature detection |

### 8. Conclusion
In competitive learning the output units compete for each input; the unit with the largest net input wins (output 1, others 0), and only its weights move towards the input, Δwₖ = α(x − wₖ). Repeated over many inputs, each unit becomes the representative (centre) of one cluster, so the rule performs unsupervised clustering and feature detection.

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · T-11771 Q6(a), competitive part (written last, after Hebbian and correlation)
About ⅔–1 page: §2, §3 (three points + diagram), §4 formula, §5 example in three lines. Then the closing table and conclusion from [[NN-U3-01 Learning and Types of Learning]].

### 7 marks · PU Q7(a), competitive part
§3, §4 (boxed formula), §5, plus the competitive row of the rule-comparison table in [[NN-U3-01 Learning and Types of Learning]].

### 2 marks · Likely: What is competitive (winner-takes-all) learning?
**Competitive learning** is an **unsupervised** rule in which the output nodes **compete** to represent the input. The node with the **highest output** is the **winner** and outputs **1**; all others output **0**. **Only the winner's weights are updated**: Δwₖ = α(x − wₖ), moving them towards the input; all other weights stay the same. Repeating this makes each output unit represent one cluster of similar inputs, so the rule is used for **clustering and feature detection**. *Draw: x → all Yⱼ compute Σxw → largest wins → only the winner: wₖ ← wₖ + α(x − wₖ).*

> [!tip] Remember
> - Neurons **compete**; only the **winner** is updated (Winner-Takes-All); unsupervised.
> - Highest output → winner = 1, others = 0; one active neuron at a time.
> - **Δwₖ = α(x − wₖ)** for the winner only (formula from the paper; the professor states the idea).
> - Each unit → centre of one cluster (= online k-means). Clustering, feature detection, Kohonen SOM.
> - Example: nets 0.8 vs 0.2 → Y₁ wins → w₁ = [0.9, 0.1].

---
Previous: [[NN-U3-05 Delta Learning Rule]] · Next: [[NN-U3-07 Backpropagation Network Architecture and Algorithm]] · [[NN-U3 - Quick Revision]] · [[NN - Home]]
