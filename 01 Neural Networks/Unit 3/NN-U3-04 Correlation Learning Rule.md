---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Correlation Learning Rule"
priority: "P2 — high"
past_paper_count: 2
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit III · Topic 4: Correlation Learning Rule (exam-answer format)

*[outside prof's notes]: Zurada ch. 2 (correlation learning rule) and ch. 6 (associative memories), Sivanandam & Deepa ch. 2 and ch. 4 (Hebb/outer-product storage)* · [[NN-U3 - Quick Revision]] · [[NN - Home]]

> [!warning] PRIORITY 2 — asked in one of the two real papers.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q1(f) Explain correlation learning rule [2]
> - PU Q7(a) Learning-rule comparison [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list.

---

## Part A — Understand it
**Builds on:** [[NN-U3-02 Hebbian Learning Rule]]

**The problem.** The Hebbian rule cannot be told what to learn, because it uses the neuron's own output. If a teacher can provide the desired output d, what is the simplest way to put it into the weights?

**The core idea.** Replace the actual output o in the Hebbian rule with the desired output d: **Δw = c · d · x**, learning signal r = d. This is the **correlation rule** — "supervised Hebb". It starts from zero weights and simply adds each input, signed by its target, into the weight vector. No output is computed during training and no error is checked.

**How it works inside.** After one pass over P pairs, w = c Σ dₚ xₚ. When we later present a stored input xₖ, the net input splits into two parts: dₖ(xₖ·xₖ), which always has the correct sign because xₖ·xₖ is positive, and the sum of dₚ(xₚ·xₖ) over the other patterns, called **crosstalk**. If the stored inputs are dissimilar (nearly orthogonal), the crosstalk is small and the correct term wins.

**Where it breaks.** Similar inputs give large crosstalk that can flip the sign, and the rule never corrects such mistakes, so the number of patterns it can store is limited. Its strength is storage, not fine classification: written for many outputs at once it becomes the outer-product rule W = Σ xᵀd that builds every associative memory in Unit IV.

---

## Part B — 14-mark answer (about 7–8 pages)

**Likely questions [predicted]:** "Explain the correlation learning rule. How is it different from the Hebbian rule?" · "Apply the correlation rule to the given data." · Part of "Explain the various learning rules" (14 marks). (The predicted ones are not from a real GU paper.) · **Asked:** "Compare and contrast different learning rules in neural networks: Hebbian Learning, Perceptron Learning, Correlation Learning, Delta Learning, and Competitive Learning (Winner-Take-All) with their mathematical weight update formulations and supervisory paradigms." [Pre-University 21-11-2026, Q7(a), 7 marks] (full answer in [[NN-U3-01 Learning and Types of Learning]] Part C)

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (neuron with correlation learning) |
| 2 | Formula and meaning · relation to other rules · algorithm · Diagram 2 (one-pass training) |
| 3 | Worked numerical 1 (Zurada data from w¹) · worked numerical 2 (from zero) with recall test |
| 4 | Why it works: signal + crosstalk · signal/crosstalk table · Diagram 3 (bars) |
| 5 | When it fails: a fourth, similar pattern · Diagram 4 (net inputs on a number line) · perceptron comparison |
| 6 | Matrix form · Diagram 5 (outer product) · characteristics |
| 7 | Advantages/limitations · applications · comparison tables · conclusion |

### 1. Introduction
- The Hebbian rule (Topic 2) strengthens a connection by input × **actual** output. It is unsupervised, so it cannot be told what to learn.
- If a teacher can supply the desired response d, the simplest way to use it is to **replace o by d** in the Hebbian rule.
- The result is the **correlation learning rule**: the weight between input j and neuron i grows when xⱼ and dᵢ agree in sign and shrinks when they disagree.
- Because the final weight equals the summed product of inputs and targets, it is literally the **cross-correlation** between input and desired output — hence the name.
- It needs no error computation and no iteration: one pass through the data is enough. This makes it ideal for **storing** patterns (associative memory) rather than for fine classification.

### 2. Definition (draw a box around it)
> [!note] Definition
> The **correlation learning rule** changes each weight in proportion to the product of the input and the **desired** output: **Δwᵢ = c · dᵢ · x**, i.e. **Δwᵢⱼ = c · dᵢ · xⱼ**. The learning signal is **r = dᵢ**. It is a **supervised** rule — a special case of Hebbian learning in which the output is forced to the target value. Weights are initialised to **zero**.

### 3. Diagram 1 — Neuron trained by the correlation rule
> [!example] ✏️ Draw this in the exam
~~~
   x₁ ──(wᵢ₁)──┐
   x₂ ──(wᵢ₂)──┼──► [ Σ  netᵢ = wᵢᵀx ] ──► [ f ] ──► oᵢ   (NOT used for learning)
    ⋮           │
   xₙ ──(wᵢₙ)──┘
        ▲
        │                ┌───────────────────────────┐
        └────────────────│  Δwᵢ = c · dᵢ · x          │◄──── dᵢ  (teacher)
                         └───────────────────────────┘◄──── x
~~~
Explain under it: the learning block takes the teacher's dᵢ directly; the actual output oᵢ plays no part in training (compare: Hebbian uses oᵢ, perceptron uses dᵢ − oᵢ).

### 4. Formula and meaning
- **wᵢ(new) = wᵢ(old) + c · dᵢ · x**
- Starting from w = 0 and showing P patterns once: **wᵢ = c Σₚ dᵢ(p) x(p)** — the sum of all inputs, each signed by its target.
- **Sign cases (bipolar):** xⱼ and dᵢ same sign → weight increases; opposite signs → weight decreases. So each weight records whether input j "votes for" or "against" output i.
- **Relation to other rules:**
  - **Hebbian:** Δw = c·o·x → replace o by d → correlation.
  - **Perceptron:** when the perceptron is wrong, d − o = 2d, so its correction 2c·d·x has the same direction as the correlation step; but the perceptron does nothing when correct, while the correlation rule always adds.
  - **Hebb net (Unit II):** Δwᵢ = xᵢ t, Δb = t — exactly the correlation rule with c = 1 and the bias as a weight on input 1.

### 5. Algorithm
1. Set all weights to **0** (or to given initial values) and choose c (usually 1).
2. For each training pair (x, d): **w ← w + c · d · x**.
3. After **one pass** through all pairs, training is complete (no error, no stopping test).
4. **Testing:** o = f(wᵀx) for a test input; compare with the stored target.

> [!example] ✏️ Draw this — Diagram 2: one-pass training and testing
> *Label:* the training pairs, the single sum w = c Σ dₚxₚ, the test o = sgn(wᵀx); write "no output used in training".
~~~
   pairs (x₁,d₁) … (x_P,d_P) ──► w = c Σ dₚ xₚ  (one pass) ──► test: o = sgn(wᵀx)
~~~

### 6. Worked numerical 1 — Zurada's data, starting from w¹
**Given:** w¹ = [1, −1, 0, 0.5], c = 1, x₁ = [1, −2, 1.5, 0], x₂ = [1, −0.5, −2, −1.5], x₃ = [0, 1, −1, 1.5]; desired outputs d₁ = −1, d₂ = −1, d₃ = +1.

| Step | Input | d | Δw = d·x | New w |
|---|---|---|---|---|
| 1 | x₁ | −1 | [−1, 2, −1.5, 0] | **[0, 1, −1.5, 0.5]** |
| 2 | x₂ | −1 | [−1, 0.5, 2, 1.5] | [−1, 1.5, 0.5, 2] |
| 3 | x₃ | +1 | [0, 1, −1, 1.5] | **[−1, 2.5, −0.5, 3.5]** |

> [!success] Answer
> One step from w¹ gives **[0, 1, −1.5, 0.5]** (the value in the Quick Revision); the full cycle gives **[−1, 2.5, −0.5, 3.5]**. Check: wᵀx₁ = −6.75, wᵀx₂ = −6.5, wᵀx₃ = 8.25 → signs −1, −1, +1 = d. All three are now classified correctly. (Computed and checked with Python.)

Note: no net or output was computed during training — the rule never looks at the output.

### 7. Worked numerical 2 — starting from zero (the standard use)
**Given:** same x and d, c = 1, w = 0.
- w = d₁x₁ + d₂x₂ + d₃x₃ = −x₁ − x₂ + x₃
- = [−1, 2, −1.5, 0] + [−1, 0.5, 2, 1.5] + [0, 1, −1, 1.5] = **[−2, 3.5, −0.5, 3]**

**Recall test:**

| Input | wᵀx | o = sgn | d | |
|---|---|---|---|---|
| x₁ | −9.75 | −1 | −1 | ✔ |
| x₂ | −7.25 | −1 | −1 | ✔ |
| x₃ | 8.5 | +1 | +1 | ✔ |

### 8. Why it works — signal plus crosstalk
For a stored input xₖ: **wᵀxₖ = c [ dₖ (xₖ·xₖ) + Σ_{p≠k} dₚ (xₚ·xₖ) ]**
- The first term is the **signal**: the correct target scaled by ‖xₖ‖² (always positive, so it has the right sign).
- The second term is **crosstalk** from the other stored patterns; it depends on how similar (correlated) the inputs are.
- In numerical 2: x₁·x₁ = 7.25, x₂·x₁ = −1, x₃·x₁ = −3.5, so wᵀx₁ = (−1)(7.25) + (−1)(−1) + (1)(−3.5) = −7.25 + 1 − 3.5 = **−9.75** — the crosstalk here happens to help.
- The same split for all three inputs (computed in Python):

| Input | Signal dₖ(xₖ·xₖ) | Crosstalk from the other two | Total wᵀxₖ | Sign = d? |
|---|---|---|---|---|
| x₁ (d = −1) | −7.25 | +1 (x₂), −3.5 (x₃) | −9.75 | ✔ |
| x₂ (d = −1) | −7.5 | +1 (x₁), −0.75 (x₃) | −7.25 | ✔ |
| x₃ (d = +1) | 4.25 | +3.5 (x₁), +0.75 (x₂) | 8.5 | ✔ |

> [!example] ✏️ Draw this — Diagram 3: signal and crosstalk for each stored input
> *Label:* for each input its signal bar and its total bar, the zero line, "right side of 0 = +1".
~~~
                −10        −5         0         +5        +10
                 ┼─────────┼─────────┼─────────┼─────────┼
   x₁  signal         ███████████████│                      −7.25
       total     ████████████████████│                      −9.75 ✔
   x₂  signal         ███████████████│                      −7.5
       total          ███████████████│                      −7.25 ✔
   x₃  signal                        │█████████             +4.25
       total                         │█████████████████     +8.5 ✔
   bars left of 0 → output −1, right of 0 → +1;  crosstalk = total − signal
~~~
- If the inputs are **orthogonal** (xₚ·xₖ = 0), crosstalk vanishes and recall is perfect; if they are very similar, crosstalk can flip the sign and recall fails. This is the storage-capacity issue of Unit IV ([[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]]).

### 8A. When the correlation rule fails — a similar pattern with the opposite target
Add a fourth pattern **x₄ = [1, −2, 1, 0.5]** with **d₄ = +1**. It is very similar to x₁ (x₁·x₄ = 6.5) but has the opposite target. From zero, the rule gives w = −x₁ − x₂ + x₃ + x₄ = **[−1, 1.5, 0.5, 3.5]**, and the recall test (computed in Python) gives wᵀx₁ = −3.25 ✔, wᵀx₂ = −8 ✔, wᵀx₃ = 6.25 ✔, but **wᵀx₄ = −1.75 ✘** (should be positive).

For x₄ the signal is +6.25 but the crosstalk is −6.5 (from x₁) + 0.75 (from x₂) − 2.25 (from x₃) = −8, which flips the sign. The perceptron rule, which corrects only its mistakes and keeps iterating, finds weights for all four patterns: from w = 0 with c = 0.1 it converges in 8 cycles to w = [0, −0.1, −0.2, 1.3] (net inputs −0.1, −1.5, 2.05, 0.65; all signs correct). So the data are linearly separable; the failure is the correlation rule's, not the data's.

> [!example] ✏️ Draw this — Diagram 4: net inputs after correlation training, on a number line
> *Label:* the threshold 0, the four net inputs, the targets, and the one point on the wrong side (x₄).
~~~
        should be −1 (left of 0)                  should be +1 (right of 0)
   ─────●─────────────●──────●──────────┼──────────────────●──────────────► wᵀx
       −8           −3.25  −1.75        0                 6.25
       x₂            x₁     x₄ ✘                           x₃
   x₄ lands on the wrong side: crosstalk from the similar x₁ outweighs its own signal
~~~

| Basis | Correlation rule | Perceptron rule |
|---|---|---|
| Uses the actual output? | No | Yes: o = sgn(wᵀx) |
| When w changes | Every pattern, always | Only when o ≠ d |
| Passes over the data | One | Repeats until no errors |
| Four-pattern example | x₄ wrong after training | All four correct after 8 cycles |
| Guarantee | Exact only for orthogonal inputs | Converges for any linearly separable set |

### 9. Matrix form — many output neurons (bridge to Unit IV)
- With m output neurons and target vector d = [d₁ … dₘ], apply the rule to every neuron at once: **W = c Σₚ x(p)ᵀ d(p)** (an n × m matrix: column × row = **outer product**).
- This is exactly the **Hebb / outer-product rule** used to train associative memories: W = Σ sᵀ(p) t(p).
> [!example] ✏️ Draw this — Diagram 5: one pattern's contribution to W
> *Label:* column x (n × 1), row d (1 × m), the n × m block with element xᵢdⱼ.
~~~
   x (n × 1) column  ×  d (1 × m) row  =  n × m block added to W
   ┌ x₁ ┐                ┌ x₁d₁ … x₁dₘ ┐
   │ ⋮  │ [d₁ … dₘ]  =   │  ⋮       ⋮  │
   └ xₙ ┘                └ xₙd₁ … xₙdₘ ┘
~~~

### 10. Characteristics / properties
1. **Supervised** — uses the desired output, never the actual output.
2. **No error term** — weights change for every pattern, right or wrong.
3. **One-shot** — a single pass stores all patterns; no iteration, no convergence question.
4. **Initial weights zero** — the final weights are then purely the input–target correlation.
5. **Additive and order-independent** — the final w is a sum, so presentation order does not matter (unlike Hebbian and perceptron learning).
6. **Works best with bipolar, nearly orthogonal inputs.**

### 11. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Extremely simple and fast (one pass) | No error correction: cannot fix wrong outputs |
| Order of patterns does not matter | Crosstalk between correlated inputs causes wrong recall |
| Directly builds associative memories | Limited storage capacity |
| No learning rate tuning needed | Weights grow with the number of patterns |
| Activation function can be anything | Not suitable for non-linearly separable mappings |

### 12. Applications
- **Associative memories** (auto, hetero, BAM) — weights by the outer-product rule (Unit IV).
- **Hebb net** for AND / OR with bipolar data (Unit II).
- **Initialising** weights before a slower error-correcting rule.
- **Simple pattern association**, e.g. linking a character image to its code.

### 13. Comparison with the Hebbian rule (always include)

| Basis | Hebbian rule | Correlation rule |
|---|---|---|
| Formula | Δw = c · o · x | Δw = c · d · x |
| Learning signal | Actual output o = f(wᵀx) | Desired output d |
| Type | Unsupervised | Supervised |
| Initial weights | Small random ≈ 0 | Zero |
| Output computed during training? | Yes | No |
| Order of presentation | Matters | Does not matter |
| Main use | Feature/correlation discovery | Pattern storage (associative memory) |

### 14. Conclusion
- The correlation rule, Δw = c·d·x, is the supervised form of Hebbian learning: the target replaces the actual output.
- It stores the correlation between inputs and targets in one pass, without computing errors, and is the basis of the outer-product rule for associative memories.
- Its simplicity has a price: correlated inputs cause crosstalk, so capacity is limited and errors are never corrected — the job of the perceptron and delta rules.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "Explain the correlation learning rule. How is it different from the Hebbian rule? Apply it to x₁ = [1, −2, 1.5, 0], x₂ = [1, −0.5, −2, −1.5], x₃ = [0, 1, −1, 1.5] with d = −1, −1, +1." [predicted] · The correlation part of [Pre-University 21-11-2026, Q7(a)] is answered by §2, §3 and §7 below.

*Page plan: Page 1: introduction, definition, Diagram 1 (neuron with correlation learning), formula and sign cases · Page 2: algorithm, worked numerical from w¹ and from zero with recall test · Page 3: why it works (signal + crosstalk), Diagram 2 (outer product) · Page 3½–4: advantages/limitations, comparison with Hebbian, conclusion.*

### 1. Introduction
The Hebbian rule strengthens a connection by input × **actual** output, so it is unsupervised and cannot be told what to learn. If a teacher supplies the desired response d, the simplest way to use it is to **replace the output o by d** in the Hebbian rule. The result is the **correlation learning rule**: the final weight equals the summed product of inputs and targets, the cross-correlation between them. It needs one pass and no error computation, which makes it ideal for storing patterns in associative memories.

### 2. Definition
> [!note] Definition
> The **correlation learning rule** changes each weight in proportion to the product of the input and the **desired** output: **Δwᵢⱼ = c · dᵢ · xⱼ** (vector form Δwᵢ = c · dᵢ · x). The learning signal is **r = dᵢ**. It is a **supervised** special case of Hebbian learning, with weights initialised to **zero**.

> [!example] ✏️ Draw this (Diagram 1)
~~~
   x₁ ──(wᵢ₁)──┐
   x₂ ──(wᵢ₂)──┼──► [ Σ netᵢ = wᵢᵀx ] ──► [ f ] ──► oᵢ  (NOT used for learning)
   xₙ ──(wᵢₙ)──┘
        ▲
        └──────── Δwᵢ = c · dᵢ · x ◄──── dᵢ (teacher), x
~~~

### 3. Formula and meaning
- **wᵢ(new) = wᵢ(old) + c · dᵢ · x**; from w = 0 after P patterns: **wᵢ = c Σₚ dᵢ(p) x(p)**.
- Bipolar sign cases: xⱼ and dᵢ with the same sign → weight increases; opposite signs → weight decreases. Each weight records whether input j "votes for" or "against" output i.
- **Hebb net link (Unit II):** Δwᵢ = xᵢt, Δb = t is exactly this rule with c = 1.
- **Perceptron link:** when the perceptron is wrong, d − o = 2d, so its step has the same direction; but the perceptron does nothing when correct, while the correlation rule always adds.

### 4. Algorithm
1. Set all weights to 0 (or the given initial values); choose c (usually 1).
2. For each training pair (x, d): w ← w + c · d · x.
3. One pass completes training (no error, no stopping test).
4. Test: o = sgn(wᵀx) and compare with the stored target.

### 5. Worked numerical
**Given:** c = 1; x₁ = [1, −2, 1.5, 0], x₂ = [1, −0.5, −2, −1.5], x₃ = [0, 1, −1, 1.5]; d = −1, −1, +1.

**(a) Starting from w¹ = [1, −1, 0, 0.5]:**

| Step | Input | d | Δw = d·x | New w |
|---|---|---|---|---|
| 1 | x₁ | −1 | [−1, 2, −1.5, 0] | [0, 1, −1.5, 0.5] |
| 2 | x₂ | −1 | [−1, 0.5, 2, 1.5] | [−1, 1.5, 0.5, 2] |
| 3 | x₃ | +1 | [0, 1, −1, 1.5] | [−1, 2.5, −0.5, 3.5] |

Sample working (step 1): w = [1, −1, 0, 0.5] + (−1)[1, −2, 1.5, 0] = [1 − 1, −1 + 2, 0 − 1.5, 0.5] = **[0, 1, −1.5, 0.5]**. Check after the cycle: wᵀx = −6.75, −6.5, 8.25 → signs −1, −1, +1 = d ✓. No output was computed during training.

**(b) Starting from zero (the standard use):** w = −x₁ − x₂ + x₃ = **[−2, 3.5, −0.5, 3]**.

| Input | wᵀx | o = sgn | d |
|---|---|---|---|
| x₁ | −9.75 | −1 | −1 ✓ |
| x₂ | −7.25 | −1 | −1 ✓ |
| x₃ | 8.5 | +1 | +1 ✓ |

> [!success] Answer
> One step from w¹: **[0, 1, −1.5, 0.5]**; full cycle: **[−1, 2.5, −0.5, 3.5]**; from zero: **[−2, 3.5, −0.5, 3]**, which recalls all three targets.

### 6. Why it works: signal plus crosstalk
For a stored input xₖ: **wᵀxₖ = c [ dₖ(xₖ·xₖ) + Σ_{p≠k} dₚ(xₚ·xₖ) ]**. The first term is the **signal** (the correct target times ‖xₖ‖², always the right sign); the second is **crosstalk** from the other patterns. Here x₁·x₁ = 7.25, x₂·x₁ = −1, x₃·x₁ = −3.5, so wᵀx₁ = −7.25 + 1 − 3.5 = −9.75. If the inputs are orthogonal, crosstalk vanishes and recall is perfect; if they are similar, crosstalk can flip the sign.

> [!example] ✏️ Draw this (Diagram 2: many outputs = outer product)
~~~
   W = c Σₚ x(p)ᵀ d(p)       (n × 1 column) × (1 × m row) = n × m block
   ┌ x₁ ┐                ┌ x₁d₁ … x₁dₘ ┐
   │ ⋮  │ [d₁ … dₘ]  =   │  ⋮       ⋮  │   added to W for every pair
   └ xₙ ┘                └ xₙd₁ … xₙdₘ ┘
~~~
This is the Hebb / outer-product rule that trains associative memories (Unit IV).

### 7. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Very simple and fast (one pass) | No error correction |
| Order of patterns does not matter | Crosstalk between correlated inputs |
| Directly builds associative memories | Limited storage capacity |
| No learning rate to tune | Not for non-separable mappings |

### 8. Comparison with the Hebbian rule

| Basis | Hebbian | Correlation |
|---|---|---|
| Formula | Δw = c·o·x | Δw = c·d·x |
| Learning signal | Actual output o | Desired output d |
| Type | Unsupervised | Supervised |
| Initial weights | Small random ≈ 0 | Zero |
| Output computed in training? | Yes | No |
| Order of presentation | Matters | Does not matter |

### 9. Conclusion
The correlation rule Δw = c·d·x is the supervised form of Hebbian learning: the target replaces the output. It stores input–target correlations in one pass and underlies the outer-product rule of associative memories, but crosstalk limits its capacity and it never corrects errors.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker: **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) State the correlation learning rule.
**Statement.** The **correlation learning rule** changes each weight in proportion to the product of its input and the **desired** output: **Δwᵢⱼ = c · dᵢ · xⱼ**, i.e. w(new) = w(old) + c·d·x. The learning signal is **r = d**, and the weights start at zero.

**Explanation.** It is the Hebbian rule with the actual output o replaced by the teacher's target d, so it is **supervised**. If an input and the target have the same sign, the weight grows; if they have opposite signs, it shrinks. Starting from zero, after one pass the weight vector is w = c Σₚ dₚxₚ, the cross-correlation between inputs and targets, which gives the rule its name. No output and no error are computed during training.

~~~
   x ──(w)──► Σ ──► f ──► o     (o not used)
         ▲
         └── Δw = c · d · x ◄── d (teacher)
~~~

**Key points.**
- Supervised, one pass, no error term.
- Weights initialised to 0; order of patterns does not matter.
- Weights change for every pattern, right or wrong.
- The Hebb net of Unit II (Δw = x·t, Δb = t) is this rule with c = 1.

**Example.** w¹ = [1, −1, 0, 0.5], x₁ = [1, −2, 1.5, 0], d₁ = −1, c = 1: w = [1, −1, 0, 0.5] − [1, −2, 1.5, 0] = **[0, 1, −1.5, 0.5]**.

**Conclusion.** The correlation rule stores the input–target correlation: Δw = c·d·x.

### (b) Differentiate the Hebbian and correlation rules.
**Definition.** The **Hebbian rule** changes a weight by input × **actual output**: Δw = c·o·x with o = f(wᵀx). The **correlation rule** changes it by input × **desired output**: Δw = c·d·x. The only change in the formula is o → d, but it changes the type of learning.

**Explanation.** Because the Hebbian rule uses the neuron's own output, it needs no teacher (unsupervised) and must compute the output at every step, so the result depends on the order of inputs and the weights can run away. The correlation rule uses a teacher's target, so it is supervised, never computes the output during training, and its result is a simple sum that does not depend on order. Hebbian learning discovers correlations in the data; correlation learning stores given input–target pairs.

Draw the comparison table from §13 (first 4 rows: formula, learning signal, type, initial weights).

~~~
   Hebbian:     Δw = c · o · x     (o from the neuron)
   Correlation: Δw = c · d · x     (d from the teacher)
~~~

**Key points.**
- Hebbian: unsupervised, order-dependent, output computed.
- Correlation: supervised, order-independent, output not computed.
- Both change weights for every pattern, right or wrong; neither corrects errors.

**Example.** With Zurada's data and c = 1, one Hebbian cycle from w¹ gives [1, −3.5, 4.5, 0.5]; one correlation step on x₁ gives [0, 1, −1.5, 0.5].

**Conclusion.** Correlation learning is Hebbian learning with the target in place of the output.

### (c) Why is the correlation rule used for associative memory?
**Answer in one line.** Because it stores every input–target pair in **one pass** by simply adding their outer products to a weight matrix, W = Σ x(p)ᵀd(p), and a stored input then recalls its target through wᵀx = signal + crosstalk.

**Explanation.** An associative memory must store several pairs and recall the right target from an input, possibly a noisy one. The correlation rule builds exactly such a matrix: with many outputs, each pair adds the block x(p)ᵀd(p), which is the Hebb / outer-product rule of Unit IV. When a stored xₖ is applied, wᵀxₖ = dₖ‖xₖ‖² + Σ_{p≠k} dₚ(xₚ·xₖ). The first term has the correct sign; the second (crosstalk) is small when the stored inputs are nearly orthogonal, so the correct target is recalled.

| Property needed by a memory | Correlation rule |
|---|---|
| Store many pairs | Adds one outer product per pair |
| Fast training | One pass, no iteration |
| Order-free storage | Sum, so order does not matter |
| Recall by content | wᵀx gives signal + crosstalk |

**Key points.**
- Perfect recall if inputs are orthogonal (crosstalk = 0).
- Similar inputs cause crosstalk, which limits storage capacity.

**Example.** From w = 0, storing x₁, x₂, x₃ with d = −1, −1, +1 gives w = [−2, 3.5, −0.5, 3]; recall gives wᵀx = −9.75, −7.25, 8.5, signs −1, −1, +1, all correct.

**Conclusion.** The correlation rule is the storage rule of associative memories.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Definition + diagram + relation to Hebb/perceptron + two numericals + crosstalk + matrix form + table fills 7–8 pages for a 14-marker.

## Check your understanding
1. If two stored inputs were exactly orthogonal, what would the crosstalk term be when recalling one of them?
   *Hint:* xₚ·xₖ = 0.
2. Why does presentation order not matter for the correlation rule but matter for the Hebbian rule?
   *Hint:* Does the correlation step use the current w?

> [!tip] Remember (last-minute)
> - **Δw = c · d · x**; r = d; supervised Hebb; start from 0; one pass, no error.
> - One step from w¹: **[0, 1, −1.5, 0.5]**; full cycle: [−1, 2.5, −0.5, 3.5].
> - From zero: w = Σ dₚxₚ = [−2, 3.5, −0.5, 3] → recalls all three.
> - Recall = signal + crosstalk; orthogonal inputs ⇒ no crosstalk.
> - Matrix form W = Σ xᵀd = outer-product rule of Unit IV.

---
Previous: [[NN-U3-03 Perceptron Learning Rule]] · Next: [[NN-U3-05 Delta Learning Rule]] · [[NN-U3 - Quick Revision]]
