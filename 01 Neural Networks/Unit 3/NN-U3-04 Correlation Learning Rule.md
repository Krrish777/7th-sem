---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Correlation Learning Rule"
priority: "P1 — asked in both GU papers"
past_paper_count: 3
prof_notes: "Unit III pp. 7–8"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 3 · Topic 4: Correlation Learning Rule

> [!danger] ⭐ P1. Asked in all three papers
> **T-11771 (2025) Q6(a) [7]:** learning types + Hebbian, correlation, competitive with examples. **T-11680 Q1(f) [2]:** explain the correlation learning rule. **Pre-University Q7(a) [7]:** rule comparison.
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U3 - Quick Revision]]

**Builds on:** [[NN-U3-02 Hebbian Learning Rule]] (same form, output y). **Already seen as:** the Unit II Hebb net, [[NN-U2-02 Hebb Network with AND and OR]]. **Used again in:** [[NN-U4-02 Hebb Rule and Outer Product Training]].

---

## Part 1 · Understand it first

### The idea in one line
Take the Hebbian rule δw = α xᵢ y and replace the neuron's output y with the **target** tⱼ:

**δw = α xᵢ tⱼ**

Each weight moves in the direction of "this input × the answer it should give". Because the target comes from a teacher, the rule is **supervised**, but there is **no error term**. The weight changes on every pattern, even when the network is already right.

![[u3-04-correlation-rule.svg|640]]

### Why the name "correlation"
Start from zero weights and add α xᵢ tⱼ for every training pair. Each weight ends up as α × Σ (input i × target j): literally the (un-normalised) **correlation** between input i and target j. Inputs that usually agree with the target get large positive weights; inputs that usually disagree get negative ones.

### You have already used this rule
Unit II's Hebb **net** clamps the output to the target (y = t) and uses wᵢ(new) = wᵢ(old) + xᵢy. That is δw = xᵢ t: the correlation rule with α = 1. The bipolar AND weights (2, 2, −2) in [[NN-U2-02 Hebb Network with AND and OR]] are a correlation-rule result. And over many pairs, W = Σ xᵀt is the **outer-product rule** for associative memories in Unit IV.

### Hebbian vs correlation on the same input
Same weights, same input x = [1, −1, 1], α = 0.1. The neuron's actual output is +1 (net = 0.4), but suppose the target is −1. Hebbian follows the output; correlation follows the target, so they move the weights in **opposite directions**:

![[u3-04-hebb-vs-correlation.svg|560]]

> [!tip] In terms you already know
> It is a one-pass, closed-form "fit": weights = Xᵀt (input–label correlation), with no loss being minimised. It is fast and good for storing associations, but it doesn't correct mistakes, so correlated input patterns interfere with each other (crosstalk).

---

## Part 2 · The 14-mark answer

> [!question] "Explain the correlation learning rule" in long form (the correlation block of T-11771 Q6(a) expanded; PU Q7(a) correlation row)
> Correlation is never a 14-mark question on its own; this Part 2 (≈ 2½ pages) is the full block for a "learning rules" long answer.

*Page plan (about 2½ pages, 2 diagrams):* p1 §1–4 · p2 §5–7 · p2½ §8–9.

### 1. Introduction
The correlation learning rule is the **supervised form of the Hebbian rule**. It keeps Hebb's "same phase → stronger, opposite phase → weaker" idea, but uses the teacher's target instead of the neuron's own output.

### 2. Principle and definition
> [!note] Definition (professor)
> *Principle:* the rule **updates weights based on the correlation between input and output signals.** The correlation learning rule is based on principles **similar to the Hebbian rule**, but it is **supervised**: it uses the **target response** to calculate the change in weight.

### 3. The rule in words
- If two neighbouring neurons operate **in the same phase** at the same time, the weight between them becomes **more positive**.
- If they operate **in opposite phases**, the weight becomes **more negative**.
- **Unlike the Hebbian rule, the correlation rule is supervised**: the second factor of the product is the **target tⱼ**, not the actual output.

### 4. Formula and block diagram ✏️ Diagram 1
> [!important] Correlation rule
> **δw = α xᵢ tⱼ**,  w_new = w₀ + δw
> δw = change in weight · α = learning rate · xᵢ = input · tⱼ = target value.

- The **actual output y does not appear**, so the weight changes even when the network is already correct.
- Initial weights are usually **zero**; after all pairs, each weight is proportional to the correlation of its input with the target.
- "This supervised approach allows for more precise adjustments based on the desired output, improving the learning process" (professor).

Draw the figure in Part 1: inputs → weights → hard limiter → y; the target tⱼ goes straight into the multiplier with xᵢ and α; δw goes back to the weights. (The professor's p8 figure is his perceptron figure with an extra summing circle and still labels the line "tᵢ − y"; the formula on the same page, δw = α xᵢ tⱼ, uses the target alone. Draw the target going straight into the multiplier.)

### 5. Hebbian vs correlation (the main point examiners want) ✏️ Diagram 2

| Basis | Hebbian | Correlation |
|---|---|---|
| Formula | δw = α xᵢ y | δw = α xᵢ tⱼ |
| Second factor | Actual output y | Target tⱼ |
| Type (professor) | Unsupervised | Supervised |
| Same phase | Weight increases | Weight more positive |
| Opposite phase | Weight decreases | Weight more negative |
| Changes when output already correct? | Yes | Yes (no error term) |
| Initial weights | Small random | Zero |

Draw the bar chart from Part 1 (same input, opposite directions).

### 6. Worked example
Same data as the Hebbian example: α = 0.1, w₀ = [0.2, −0.1, 0.1], x = [1, −1, 1]; target **t = −1**.
- δw = α x t = 0.1 × [1, −1, 1] × (−1) = **[−0.1, 0.1, −0.1]**.
- w_new = [0.2, −0.1, 0.1] + [−0.1, 0.1, −0.1] = **[0.1, 0, 0]**.

The actual output for this input was +1 (net = 0.4), but the rule follows the **target −1**, lowering the net input for this pattern. The Hebbian rule with the same data gave [0.3, −0.2, 0.2], the opposite direction.

*(Asked in paper PU Q7(a), not in prof notes:)* on Zurada's data, α = 1, one step on x₁ = [1, −2, 1.5, 0] with t = −1: w¹ = [1, −1, 0, 0.5] → **[0, 1, −1.5, 0.5]**.

### 7. Link to associative memory
With zero initial weights and α = 1, summing δw over all training pairs gives **W = Σ xᵀt**, the **outer-product** weight matrix used for associative memories in Unit IV ([[NN-U4-02 Hebb Rule and Outer Product Training]]). The Unit II Hebb net (y = t) is the same rule.

### 8. Features, advantages and limitations
- **Supervised**, Hebbian-type, **no error term**.
- Weights set **directly** by input–target products; one pass is enough.
- Use: pattern association, where each input must be linked to a known target.

| Advantages | Limitations |
|---|---|
| One-pass training; very simple | No error correction |
| Uses the target, so more precise than Hebbian | Keeps changing weights even when already correct |
| Builds associative memories directly | Correlated input patterns interfere (crosstalk) |

### 9. Conclusion
The correlation rule is the supervised form of the Hebbian rule: each weight changes in proportion to its input times the desired output, δw = α xᵢ tⱼ, becoming more positive for inputs in the same phase as the target and more negative for inputs in the opposite phase. It has no error term, trains in one pass and, summed over all pairs, gives the outer-product weights of associative memories.

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · T-11771 Q6(a), correlation block (≈ ⅔ page)
Write after the Hebbian block ([[NN-U3-02 Hebbian Learning Rule]] Part 3): §2 definition, §3 three lines, §4 formula + Diagram 1, §6 example (first two bullets), and one line "Hebbian uses the actual output y (unsupervised); correlation uses the target t (supervised)". Then the competitive block from [[NN-U3-06 Competitive Learning Rule]] Part 2.

### 7 marks · "Correlation rule" alone
§1–§6, §8, §9.

### 7 marks · PU Q7(a), correlation row
The correlation row in [[NN-U3-01 Learning and Types of Learning]] §8 tables, plus §7 here.

### 2 marks · T-11680 Q1(f): Explain the correlation learning rule
The correlation rule updates weights based on the correlation between the input and the **desired** output. Like the Hebbian rule, neurons in the **same phase** make the weight **more positive** and in **opposite phases** **more negative**; unlike Hebbian, it is **supervised** because it uses the **target**. Formula: **δw = α xᵢ tⱼ**, w_new = w₀ + δw (α learning rate, xᵢ input, tⱼ target). Example: α = 0.1, x = [1, −1, 1], t = −1 gives δw = [−0.1, 0.1, −0.1]. *Draw xᵢ and tⱼ into a multiplier with α → δw, and the two-row Hebbian vs correlation table (formula, type).*

> [!tip] Remember
> - Correlation = **supervised Hebbian**: replace y by the target tⱼ.
> - **δw = α xᵢ tⱼ**, w_new = w₀ + δw; initial weights 0.
> - Same phase → more positive; opposite → more negative; no error term.
> - Example: x = [1, −1, 1], t = −1, α = 0.1 → w = [0.1, 0, 0] (Hebbian gave [0.3, −0.2, 0.2]).
> - Unit II Hebb net (y = t) and Unit IV outer product W = Σ xᵀt are this rule.

---
Previous: [[NN-U3-03 Perceptron Learning Rule]] · Next: [[NN-U3-05 Delta Learning Rule]] · [[NN-U3 - Quick Revision]] · [[NN - Home]]
