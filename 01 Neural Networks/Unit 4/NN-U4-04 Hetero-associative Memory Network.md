---
type: "topic"
subject: "Neural Networks"
unit: 4
syllabus_topics:
  - "Associative Memory Networks: Auto associative and Hetero associative memory and their architecture"
  - "Training (insertion) and testing (Retrieval) algorithm using Hebb rule and Outer Product rule"
priority: "P1 — asked in both GU papers"
past_paper_count: 3
prof_notes: "Unit IV p. 8"
layout: "understand → long answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 4 · Topic 4: Heteroassociative Memory Network

> [!danger] ⭐ P1. Asked in all three papers
> **T-11771 (2025) Q8(b) [7]:** hetero memory in detail: architecture, training and testing with the outer-product rule + storage capacity. **T-11680 Q9(a) [7]:** working of a hetero-associative net with an example. **Pre-University:** Q8(b) A1 → B1, A2 → B2: compute W, test A1 [7] · Q1(f) auto vs hetero [2].
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U4 - Quick Revision]]

**Builds on:** [[NN-U4-01 Associative Memory and Its Types]] (what associative memory is) and [[NN-U4-02 Hebb Rule and Outer Product Training]] (how W is built). **Completes T-11771 Q8(b) with:** [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]]. **Its two-way, iterative version:** [[NN-U4-06 Bidirectional Associative Memory]].

---

## Part 1 · Understand it first

### The problem
Sometimes a cue should recall something **different** from itself: a name recalls a face, a question recalls its answer. A heteroassociative memory stores **pairs** (s, t), with s of length n and t of length m, and when shown s (or a damaged s) it returns t.

### How it works in two lines
- **Store** every pair by adding its outer product: **W = Σₚ sᵀ(p) t(p)** (an n × m matrix). This is the Hebb rule ("input and output on together → strengthen") written for all weights at once.
- **Recall** with one matrix-vector product and a sign: **y = sign(x W)**, giving 1 / 0 / −1.

### Why recall works
x W = Σₚ (x·s(p)) t(p). If x is close to s(1) and far from the other stored inputs, the term (x·s(1)) t(1) dominates, so the sign of x W points to t(1). A missing or wrong entry in x only lowers x·s(1) a little; as long as it stays the biggest term, the right t comes out.

![[u4-04-hetero-example.svg|760]]

> [!tip] In terms you already know
> It is a **fuzzy key → value lookup** in one linear layer: keys are the s's, values are the t's, and W is the sum of key-value outer products. Recall is "dot the query with every stored key, weight the values by those scores, take the sign", a hard, untrained ancestor of attention. Interference between similar keys (crosstalk) is what limits how much it can store.

### What it is not
It is **not iterative**: one pass from input to output, then stop. If you want the network to bounce back and forth until it settles (and to recall in both directions), that is the BAM.

---

## Part 2 · The long answer

> [!question] T-11771 Q8(b) hetero part / T-11680 Q9(a), written in full
> Explain hetero-associative memory in detail: its architecture, training and testing algorithms using the outer-product rule, with an example.

*Page plan (about 4 pages, 3 diagrams):* p1 §1–3 · p2 §4–5 · p3 §6 · p4 §7–8.

### 1. Introduction
Associative memories recall stored patterns by **content**, not by address. When the recalled pattern differs from the key (a name recalling a face), the memory is **heteroassociative**. It is a single-layer network trained by the Hebb / outer-product rule.

### 2. Definition and theory (professor)
> [!note] Definition
> In a **heteroassociative neural net**, the **training input and the target output vectors are different**. The weights are determined so that the net can **store a set of pattern associations**.

- Each association is a pair of training input–target output vectors **(s(p), t(p))**, p = 1, …, P.
- Each s(p) has **n** components and each t(p) has **m** components.
- The weights are determined by the **Hebb rule or the delta rule**.
- For an input vector x, the net finds an **appropriate output vector**; x may be **one of the stored patterns or a new pattern** (e.g. a noisy one).

### 3. Architecture (Fig. 4-5) ✏️ Diagram 1

![[u4-04-hetero-arch.svg|560]]

- **Input layer: n units; output layer: m units**, joined by weighted interconnections wᵢⱼ (W is n × m; n ≠ m allowed).
- The input and output units are **not correlated** with each other (unlike the auto net, where unit i in and unit i out carry the same component).
- The **training flowchart and algorithm are the same as the Hebb rule** ([[NN-U4-02 Hebb Rule and Outer Product Training]]).

### 4. Training algorithm (Hebb / outer product)
- **Step 0:** Initialise all weights to zero: wᵢⱼ = 0.
- **Step 1:** For each training pair s : t, do Steps 2–4.
- **Step 2:** Set the input activations: xᵢ = sᵢ.
- **Step 3:** Set the output activations: yⱼ = tⱼ.
- **Step 4:** Update the weights: **wᵢⱼ(new) = wᵢⱼ(old) + xᵢyⱼ**.

Equivalent outer-product form: **W = Σₚ sᵀ(p) t(p)** (n × m).

### 5. Testing algorithm (professor) ✏️ Diagram 2
Used to test the net with **either a noisy input or a known input**.
- **Step 0:** Initialise the weights from the training algorithm.
- **Step 1:** Perform Steps 2–4 for each input vector presented.
- **Step 2:** Set the activations of the input units to the current input vector xᵢ.
- **Step 3:** Net input to the output units: **y_inj = Σᵢ₌₁ⁿ xᵢwᵢⱼ** (j = 1 to m).
- **Step 4:** Output activations:

> [!important] Three-valued activation (bipolar targets)
> **yⱼ = 1 if y_inj > 0;  0 if y_inj = 0;  −1 if y_inj < 0**
> For **binary** responses: yⱼ = 1 if y_inj ≥ 0; 0 if y_inj < 0.

The middle value 0 means "undecided". **Heteroassociative memory is not an iterative memory network** (professor).

```mermaid
flowchart LR
    A["Input x (n)<br/>known or noisy"] --> B["y_inj = Σ xᵢ wᵢⱼ"]
    B --> C["yⱼ = 1 / 0 / −1"]
    C --> D["Output y (m)<br/>= associated pattern"]
```

### 6. Worked example (data of PU Q8(b); answers T-11680 Q9(a) "with an example") ✏️ Diagram 3
Pairs: **A1 = [1, −1, 1] → B1 = [1, −1]**; **A2 = [−1, 1, −1] → B2 = [−1, 1]** (n = 3, m = 2).

**Training:** W = A1ᵀB1 + A2ᵀB2:

| | col 1 | col 2 |
|---|---|---|
| A1ᵀB1 | [1, −1, 1]ᵀ | [−1, 1, −1]ᵀ |
| A2ᵀB2 | [1, −1, 1]ᵀ | [−1, 1, −1]ᵀ |
| **W** | **[2, −2, 2]ᵀ** | **[−2, 2, −2]ᵀ** |

So **W = [ [2, −2], [−2, 2], [2, −2] ]** (3 × 2).

**Testing:**

| Input x | Situation | y_in = xW | y | Recalled |
|---|---|---|---|---|
| [1, −1, 1] | A1, known | [6, −6] | [1, −1] | B1 ✔ |
| [−1, 1, −1] | A2, known | [−6, 6] | [−1, 1] | B2 ✔ |
| [0, −1, 1] | A1 with 1 missing | [4, −4] | [1, −1] | B1 ✔ |
| [−1, −1, 1] | A1 with 1 mistake | [2, −2] | [1, −1] | B1 ✔ |

**Working for A1:** y_in1 = 1(2) + (−1)(−2) + 1(2) = 6; y_in2 = 1(−2) + (−1)(2) + 1(−2) = −6 → y = [1, −1] = B1. (All rows recomputed in Python.)

Draw the colour-square figure in Part 1, or write the table.

### 7. Auto vs hetero; advantages and limitations

| Basis | Autoassociative | Heteroassociative |
|---|---|---|
| Pair stored | s : s | s : t |
| Layers | n → n | n → m |
| Correlation of layers | Component by component | Not correlated |
| Test activation | +1 (> 0), −1 (≤ 0) | 1 / 0 / −1 |
| Iterative? | Can be made iterative | Not iterative |
| Use | Pattern completion, noise removal | Pattern-to-pattern mapping |

| Advantages | Limitations |
|---|---|
| One-shot training (just add outer products) | Capacity limited by crosstalk between similar inputs |
| Fast one-pass recall | Works best with orthogonal, bipolar inputs |
| Tolerates missing and mistaken entries | Not iterative: no self-correction over steps |
| Simple: one weight matrix | Recall direction is one way only (BAM fixes this) |

### 8. Conclusion
A heteroassociative net stores pattern pairs (s(p), t(p)) in an n × m weight matrix built by the Hebb / outer-product rule, W = Σ sᵀ(p)t(p). In one feed-forward pass with a three-valued step activation it returns the pattern associated with a known or noisy input: in the example, A1 and its damaged versions all recall B1.

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · T-11771 Q8(b): hetero memory + outer-product training and testing + storage capacity
Here (≈2 pages): §1, §2, §3 diagram, §4 (with the outer-product form), §5, the W of §6. Then storage capacity (½ page) from [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]] Part 3.

### 7 marks · T-11680 Q9(a): working of a hetero-associative net with an example
§2, §3 diagram, §5 (Steps 0–4 + activation), **§6 in full** (training table, working for A1, test table), the auto-vs-hetero table of §7, §8.

### 7 marks · PU Q8(b): A1 → B1, A2 → B2; compute W; test A1
§2 definition, §3 diagram, §4 formula, then §6: both outer products written out, W, the full substitution for A1, and the result B1.

### 2 marks · Likely: What is a heteroassociative memory network?
A **heteroassociative memory** is a single-layer associative net in which the **training input and target output vectors are different**: it stores pairs s(p):t(p), s with n components and t with m. Weights come from the Hebb / outer-product rule, **W = Σ sᵀ(p)t(p)** (n × m). At recall, y_inj = Σ xᵢwᵢⱼ and yⱼ = 1 (> 0), 0 (= 0), −1 (< 0), giving the associated pattern. It is **not iterative**. Example: A1 = [1, −1, 1] stored with B1 = [1, −1] is recalled as y_in = [6, −6] → [1, −1]. *Draw: x (n) → [W, n × m] → y_in → 1/0/−1 → t (m).*

### 2 marks · PU Q1(f): Auto vs hetero
Answered once in [[NN-U4-01 Associative Memory and Its Types]] (Part 3); the §7 table here can be added as the diagram.

> [!tip] Remember
> - Hetero: **input ≠ target**; pairs (s(p), t(p)); s has n, t has m components; layers not correlated.
> - Training = Hebb rule: wᵢⱼ += xᵢyⱼ, i.e. **W = Σ sᵀ(p)t(p)** (n × m).
> - Testing: y_inj = Σ xᵢwᵢⱼ; **1 / 0 / −1** (binary: 1 if ≥ 0, else 0). **Not iterative**.
> - Example: W = [ [2, −2], [−2, 2], [2, −2] ]; A1 → [6, −6] → B1; missing → [4, −4]; mistake → [2, −2]; both B1.

---
Previous: [[NN-U4-03 Auto-associative Memory Network]] · Next: [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]] · [[NN-U4 - Quick Revision]] · [[NN - Home]]
