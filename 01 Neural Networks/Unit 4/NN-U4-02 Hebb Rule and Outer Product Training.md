---
type: "topic"
subject: "Neural Networks"
unit: 4
syllabus_topics:
  - "Training (insertion) and testing (Retrieval) algorithm using Hebb rule and Outer Product rule"
priority: "P1 — asked in both GU papers"
past_paper_count: 3
prof_notes: "Unit IV pp. 2–4"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 4 · Topic 2: Hebb Rule and Outer Products Rule (Training for Pattern Association)

> [!danger] ⭐ P1. Asked in all three papers
> **T-11771 (2025):** Q8(a) training (insertion) using the Hebb rule [7] · Q8(b) training using the outer product rule [7]. **Pre-University:** Q8(b) collective W for A1 → B1, A2 → B2 by the Hebbian / outer product rule, test A1 [7] · Q8(a) W for S = [1, −1, 1, −1] by the outer product rule [7].
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U4 - Quick Revision]]

**Builds on:** [[NN-U2-02 Hebb Network with AND and OR]] (the Hebb net: Δw = x·t, final w = Σ x·t) and [[NN-U3-04 Correlation Learning Rule]] (Hebb with the target in place of the output). **Used by:** [[NN-U4-03 Auto-associative Memory Network]], [[NN-U4-04 Hetero-associative Memory Network]], [[NN-U4-06 Bidirectional Associative Memory]].

---

## Part 1 · Understand it first

### The problem
An associative memory must put several pattern pairs s : t into **one** weight matrix W so that later the key s brings back t. How do we choose W?

### You already know the answer: it is the Hebb rule again
In Unit II the Hebb net clamped the output to the target and added **input × target** to each weight; after one pass each weight was **Σ x·t** (the "weights are just a sum" insight in [[NN-U2-02 Hebb Network with AND and OR]]). Unit IV does exactly the same, now with **many outputs**: weight wᵢⱼ (input i → output j) collects **sᵢ · tⱼ** from every pair.

### The outer product is that same sum, written as one matrix
For one pair, put s as a **column** (n × 1) and t as a **row** (1 × m). Their product **sᵀt** is an n × m table whose entry (i, j) is sᵢtⱼ: precisely what the Hebb rule adds to wᵢⱼ for that pair. Sum over all pairs: **W = Σₚ sᵀ(p) t(p)**.

![[u4-02-outer-product.svg|780]]

> [!tip] In terms you already know
> W = Sᵀ T, where S stacks the keys as rows and T stacks the values as rows: a **sum of rank-one outer products**. Recall is y = f(xW) = f(Σₚ (x·s(p)) t(p)): each stored value is weighted by **how similar its key is to the query** (dot product), then thresholded. It is a crude, one-shot ancestor of "similarity-weighted lookup". There is no loss, no gradient and no learning rate.

### Why it works, and when it doesn't
If the stored keys are **orthogonal** (dot product 0 with each other), the query s(k) "sees" only its own pair and t(k) comes back exactly. If keys are similar, the other pairs leak in (**crosstalk**), and too many pairs overwhelm the signal ([[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]]).

---

## Part 2 · The 14-mark answer

> [!question] Typical long form (T-11771 Q8(a)/(b) training parts + PU Q8(b), expanded)
> Explain the training (insertion) and testing (retrieval) algorithms of pattern association using the Hebb rule and the outer products rule, with an example.

*Page plan (about 5–6 pages, 4 diagrams):* p1 §1–3 · p2 §4 (flowchart) · p3 §5–6 · p4 §7 · p5 §8–9 · p6 §10–11.

### 1. Introduction
A pattern-association (associative memory) net stores input–output pairs in its weights. **Training (insertion)** finds those weights; **testing (retrieval)** uses them to recall the stored output for a given input. The professor gives **two algorithms** for training pattern-association nets: the **Hebb rule** and the **outer products rule**.

### 2. Notation
Training pairs are written **s : t** (input s, target t); stored pairs are indexed p = 1 … P; s has n components and t has m. W = [wᵢⱼ] is n × m (wᵢⱼ from input unit i to output unit j).

### 3. Hebb rule (professor, pp. 2–3)
The Hebb rule is **widely used for finding the weights of an associative memory net**.
- **Step 0:** Set all initial weights to zero: **wᵢⱼ = 0** (i = 1 to n, j = 1 to m).
- **Step 1:** For each training input–target pair **s : t**, perform Steps 2–4.
- **Step 2:** Activate the input units to the current training input: **xᵢ = sᵢ** (i = 1 to n).
- **Step 3:** Activate the output units to the current target output: **yⱼ = tⱼ** (j = 1 to m).
- **Step 4:** Adjust the weights: **wᵢⱼ(new) = wᵢⱼ(old) + xᵢyⱼ** (i = 1 to n, j = 1 to m).

There is **no learning rate**; initial weights are 0; it can be used with **binary or bipolar** patterns. Because the output is clamped to the target, each pair adds sᵢtⱼ to wᵢⱼ.

### 4. Flowchart of the Hebb rule (Fig. 4-2) ✏️ Diagram 1

```mermaid
flowchart TD
    A(["Start"]) --> B["Initialize all weights:<br/>wᵢⱼ = 0 (i = 1..n, j = 1..m)"]
    B --> C{"For each s : t"}
    C -- "Yes" --> D["Present input signals: xᵢ = sᵢ"]
    D --> E["Present output signals: yⱼ = tⱼ"]
    E --> F["Weight adjustment:<br/>wᵢⱼ(new) = wᵢⱼ(old) + xᵢ yⱼ"]
    F --> C
    C -- "No" --> G(["Stop"])
```

### 5. Outer products rule (professor, p. 4) ✏️ Diagram 2
An **alternative method** for finding the weights of an associative net.
- Input s = (s₁, …, sᵢ, …, sₙ); output t = (t₁, …, tⱼ, …, tₘ).
- The **outer product** of the two vectors is the matrix product of **S = sᵀ** ([n × 1]) and **T = t** ([1 × m]); the transpose is taken for the input. The result **sᵀt** is n × m, with entry (i, j) = **sᵢtⱼ**:

| | t₁ | … | tⱼ | … | tₘ |
|---|---|---|---|---|---|
| **s₁** | s₁t₁ | … | s₁tⱼ | … | s₁tₘ |
| **sᵢ** | sᵢt₁ | … | sᵢtⱼ | … | sᵢtₘ |
| **sₙ** | sₙt₁ | … | sₙtⱼ | … | sₙtₘ |

- This matrix is the **same as the weight matrix obtained by the Hebb rule** to store the association s : t.
- For a set of associations s(p) : t(p), p = 1 … P:

> [!important] Outer products rule
> **wᵢⱼ = Σₚ₌₁ᴾ sᵢ(p) tⱼ(p)**, i.e. **W = Σₚ₌₁ᴾ sᵀ(p) t(p)**
> Autoassociative (t = s): **W = Σₚ sᵀ(p) s(p)** ([[NN-U4-03 Auto-associative Memory Network]]).

- As with the Hebb rule, the **delta rule** can also be used for storing the weights of pattern-association nets (professor).

### 6. Why the two rules give the same W (3-line proof)
1. The Hebb rule starts at 0 and adds sᵢ(p)tⱼ(p) for every pair, so after all pairs **wᵢⱼ = Σₚ sᵢ(p)tⱼ(p)**.
2. Entry (i, j) of the outer product sᵀ(p)t(p) is sᵢ(p)tⱼ(p), so entry (i, j) of Σₚ sᵀ(p)t(p) is **Σₚ sᵢ(p)tⱼ(p)**.
3. They are equal for every i, j: the Hebb rule builds W **one element and one pair at a time**; the outer products rule writes it **as a matrix in one step**.

### 7. Worked example (PU Q8(b)) ✏️ Diagram 3
Pairs: **A1 = [1, −1, 1] → B1 = [1, −1]**, **A2 = [−1, 1, −1] → B2 = [−1, 1]**; n = 3, m = 2.

A1ᵀB1 (column × row): rows 1·[1, −1], (−1)·[1, −1], 1·[1, −1] = [ [1, −1], [−1, 1], [1, −1] ].
A2ᵀB2: rows (−1)·[−1, 1], 1·[−1, 1], (−1)·[−1, 1] = [ [1, −1], [−1, 1], [1, −1] ] (equal, because A2 = −A1 and B2 = −B1).

| W = A1ᵀB1 + A2ᵀB2 | j = 1 | j = 2 |
|---|---|---|
| i = 1 | 1 + 1 = **2** | −1 − 1 = **−2** |
| i = 2 | −1 − 1 = **−2** | 1 + 1 = **2** |
| i = 3 | 1 + 1 = **2** | −1 − 1 = **−2** |

(Element check: w₁₁ = (1)(1) + (−1)(−1) = 2; w₁₂ = (1)(−1) + (−1)(1) = −2.) Draw the heat-grid figure from Part 1.

### 8. Testing (retrieval) after training
- **Step 0:** Use the trained W. **Step 1:** For each test vector x, do Steps 2–4.
- **Step 2:** Set the input activations to x.
- **Step 3:** **y_inⱼ = Σᵢ xᵢwᵢⱼ** (y_in = xW).
- **Step 4:** Step activation (the exact form is in each net's note: auto +1 if > 0, −1 if ≤ 0; hetero 1 / 0 / −1).

**Test A1:** y_in₁ = 1(2) + (−1)(−2) + 1(2) = **6**; y_in₂ = 1(−2) + (−1)(2) + 1(−2) = **−6** → y = [1, −1] = **B1** ✔. **Test A2:** y_in = [−6, 6] → [−1, 1] = **B2** ✔. (Noisy versions of A1: [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]].)

### 9. Training and testing as one block diagram ✏️ Diagram 4
Draw: stored pairs s(p) : t(p) → [W = Σ sᵀ(p)t(p)] → (test x) → y_in = xW → step f → recalled t.

### 10. Points to state, advantages and limitations
- One pass; no learning rate; initial weights 0; pattern order does not matter (W is a sum).
- Adding a new pair = adding its outer product; removing it = subtracting it.
- Works with binary or bipolar data; **bipolar is more reliable** (a 0 contributes nothing to W).
- The delta rule can be used instead when exact recall of non-orthogonal patterns is needed.

| Advantages | Limitations |
|---|---|
| Simple, one-shot, no parameters to tune | Exact recall only for orthogonal (or nearly orthogonal) keys |
| Same W from element form (Hebb) or matrix form (outer product) | Crosstalk grows with the number of stored pairs |
| Easy to add or remove associations | Binary data store less information |

### 11. Conclusion
Pattern-association nets are trained by the Hebb rule, wᵢⱼ(new) = wᵢⱼ(old) + xᵢyⱼ from zero weights with x = s and y = t, or equivalently by the outer products rule W = Σ sᵀ(p)t(p). For A1 → B1 and A2 → B2 this gives W = [ [2, −2], [−2, 2], [2, −2] ], and retrieval y = f(A1·W) = f([6, −6]) = B1 recalls the stored association.

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · T-11771 Q8(a), training (insertion) part
§3 (Hebb Steps 0–4) and the §4 flowchart (≈1 page), inside the auto-associative answer of [[NN-U4-03 Auto-associative Memory Network]] Part 3.

### 7 marks · T-11771 Q8(b), training part (outer product rule)
§5 (definition, table, boxed formula), §6 (three-line proof), §7 (W in one table) (≈1¼ pages), between the hetero architecture of [[NN-U4-04 Hetero-associative Memory Network]] and the storage capacity of [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]].

### 7 marks · PU Q8(b): compute W by the Hebbian / outer product rule and test A1
Definition of hetero-associative memory and its architecture from [[NN-U4-04 Hetero-associative Memory Network]] Part 2, then §5 formula, **§7 in full**, §8 (test A1 and A2), §11.

### 2 marks · Likely: What is the outer products rule?
The outer products rule finds the weight matrix of an associative net as the sum of the outer products of input and target vectors. The outer product of s (column sᵀ, n × 1) and t (row, 1 × m) is the n × m matrix with entry (i, j) = sᵢtⱼ. For P pairs **W = Σₚ sᵀ(p)t(p)**, wᵢⱼ = Σₚ sᵢ(p)tⱼ(p). It gives the **same weights as the Hebb rule**. Auto-associative: W = Σ sᵀ(p)s(p). *Example: [1, −1, 1]ᵀ·[1, −1] = [ [1, −1], [−1, 1], [1, −1] ].*

### 2 marks · Likely: Write the Hebb rule algorithm for pattern association
Step 0: set all weights to zero, wᵢⱼ = 0. Step 1: for each training pair s : t, do Steps 2–4. Step 2: xᵢ = sᵢ. Step 3: yⱼ = tⱼ. Step 4: wᵢⱼ(new) = wᵢⱼ(old) + xᵢyⱼ. No learning rate; binary or bipolar patterns; the final matrix equals Σ sᵀ(p)t(p). *Draw the Fig 4-2 flowchart.*

> [!tip] Remember
> - Two training algorithms: **Hebb rule** and **outer products rule**; same W.
> - Hebb: w = 0 → x = s → y = t → **wᵢⱼ(new) = wᵢⱼ(old) + xᵢyⱼ** (no α).
> - Outer product: sᵀt (n×1 · 1×m = n×m), entry sᵢtⱼ; **W = Σ sᵀ(p) t(p)**; auto W = Σ sᵀs.
> - A1 = [1, −1, 1] → B1 = [1, −1], A2 = −A1 → B2 = −B1: W = [[2, −2], [−2, 2], [2, −2]]; A1·W = [6, −6] → B1.
> - Delta rule can also store pattern associations.

---
Previous: [[NN-U4-01 Associative Memory and Its Types]] · Next: [[NN-U4-03 Auto-associative Memory Network]] · [[NN-U4 - Quick Revision]] · [[NN - Home]]
