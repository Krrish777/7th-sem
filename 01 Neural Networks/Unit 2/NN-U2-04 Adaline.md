---
type: "topic"
subject: "Neural Networks"
unit: 2
syllabus_topics:
  - "Adaptive Linear Neuron (Adaline): Architecture, training and Testing algorithm"
priority: "P1 — very high"
past_paper_count: 2
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit II · Topic 4: Adaline (Adaptive Linear Neuron) — Architecture, Training and Testing (exam-answer format)

*[outside prof's notes]: Sivanandam & Deepa ch. 3, Fausett ch. 2, Haykin ch. 3, Zurada ch. 2* · [[NN-U2 - Quick Revision]] · [[NN - Home]]

> [!danger] ⭐ PRIORITY 1: asked in the real GU university paper as a long answer, or in both papers. Study this first and write it at full length.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q1(e) Describe Adaptive Linear Neuron [2]
> - PU Q4(b) Train Adaline for bipolar OR, first epoch [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A is the idea in 2 minutes. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3–3½ pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**.

---

## Part A — Understand it
**Builds on:** [[NN-U2-03 Perceptron Network]] · [[NN-U1-06 Activation Functions]]

**The problem.** The perceptron only learns whether it was right or wrong. A pattern that is barely correct teaches it nothing, and on data that cannot be separated by a line it never settles down. We want a neuron that learns from **how far off** it is, and that settles on the **best possible** weights even when no perfect line exists.

**The core idea.** **Adaline** (Widrow and Hoff, 1960) measures the error **before** the step function, on the linear output y_in itself: error = **t − y_in**. It changes every weight in proportion to that error — the **delta rule**, also called the **LMS (least mean squares)** or **Widrow–Hoff rule**: **Δwᵢ = α (t − y_in) xᵢ**, **Δb = α (t − y_in)**. The bipolar step is used only afterwards, to read off the class.

**How it works inside.** The aim is to make the squared error E = Σ (t − y_in)² as small as possible. The slope of (t − y_in)² with respect to wᵢ is −2(t − y_in)xᵢ, so a small step **downhill** (gradient descent) is exactly Δwᵢ = α(t − y_in)xᵢ, with the 2 folded into α. Training goes pattern by pattern, epoch after epoch, adding up E for each epoch, and stops when the weight changes or the fall in E become tiny. For bipolar OR, starting at w₁ = w₂ = b = 0.1 with α = 0.1, E falls from **3.0211** in epoch 1 to **1.9384** in epoch 2, ending epoch 2 at (0.3631, 0.3880, 0.3362) — already enough to classify all four inputs correctly.

**Why it works.** E is a bowl-shaped (quadratic) function of the weights with a single lowest point, so stepping downhill always moves towards that one minimum. Because the update uses the size of the error, patterns that are only just correct still pull the line towards a safer position. For OR, the bottom of the bowl is **w₁ = w₂ = b = 0.5**, where E = 1 — the **least-squares best fit**.

**Where it breaks.** Adaline is still a single linear unit, so it draws only one straight line and cannot learn XOR. A learning rate that is too large makes the weights overshoot and diverge; one that is too small makes learning slow. With a fixed α and pattern-by-pattern updates, the weights hover close to the minimum without landing exactly on it (for α = 0.1 they hover near (0.53, 0.56, 0.50)). And minimising squared error is not quite the same as minimising the number of misclassified patterns.

---

## Part B — 14-mark answer (about 7–8 pages)

> [!tip] Exam focus
> **(a) Real questions on this topic:** GU Q1(e) "Describe Adaptive Linear Neuron" [2] · PU Q4(b) "Design and train an Adaptive Linear Neuron (Adaline) network using the Delta rule (Least Mean Squares - LMS algorithm) to realize the bipolar OR function. Perform training for the first epoch starting with initial weights w1 = 0.1, w2 = 0.1, bias b = 0.1, and learning rate η = 0.2." [7] · PU Q1(d) "State the difference between Perceptron Learning Rule and Delta Learning Rule." [2].
> **(b) How it can be asked as a 14-marker, and (c) what to write in which order:**
> 1. **"Explain the architecture, training and testing algorithm of Adaline."** Introduction → Definition → Diagram 1 → delta rule derivation → Diagram 2 (error bowl) → training algorithm → Diagram 3 (flowchart) → testing → short OR epoch-1 table → characteristics → advantages/limitations → Diagram 6 (echo cancelling) → comparison → conclusion.
> 2. **"Train an Adaline for bipolar OR for one or two epochs"** (the PU question at 14 marks). Short theory (definition, Diagram 1, rule, algorithm), then the full numerical: epoch 1 with row working, epoch 2, testing table, Diagram 4 (error graph), the learning-rate table and the least-squares answer. If the paper gives η = 0.2, use the epoch table in Part C of this note.
> 3. **"Derive the delta (LMS) rule; compare the perceptron and Adaline."** Definition → Diagram 1 → derivation step by step → Diagram 2 → Diagram 5 (where the error is taken) → comparison table → learning-rate table → conclusion.
> 4. **Joined with Unit III:** "Explain the delta learning rule with Adaline as an example" — the general rule with a non-linear activation from [[NN-U3-05 Delta Learning Rule]] Part B, then this note's architecture, algorithm and OR example.


**Likely questions [predicted]:** "Explain the architecture, training and testing algorithm of Adaline." · "Train an Adaline for the OR function (bipolar, w = b = 0.1, α = 0.1) for one (or two) epochs." · "Differentiate perceptron and Adaline. Derive the delta rule." · **Asked:** "Design and train an Adaptive Linear Neuron (Adaline) network using the Delta rule (Least Mean Squares - LMS algorithm) to realize the bipolar OR function. Perform training for the first epoch starting with initial weights w1 = 0.1, w2 = 0.1, bias b = 0.1, and learning rate η = 0.2." [Pre-University 21-11-2026, Q4(b), 7 marks] · "State the difference between Perceptron Learning Rule and Delta Learning Rule." [Pre-University 21-11-2026, Q1(d), 2 marks]

**Page plan**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (architecture with error before step) |
| 2 | Delta / LMS rule: derivation step by step · Diagram 2 (error bowl, gradient descent) |
| 3 | Training algorithm · Diagram 3 (flowchart) · testing algorithm |
| 4 | Worked numerical: OR epoch 1 table with working · E for epoch 1 |
| 5 | Epoch 2 table · testing after epoch 2 · Diagram 4 (error graph) · least-squares solution |
| 6 | Effect of the learning rate (table) · Diagram 5 (perceptron vs Adaline: where the error is taken) |
| 7 | Characteristics · advantages/limitations · applications with Diagram 6 (echo cancelling) |
| 7½–8 | Perceptron vs Adaline table · Conclusion |

### 1. Introduction
**Adaline (ADAptive LINear Element / Neuron)** was developed by **Bernard Widrow and Marcian Hoff in 1960** at Stanford. Like the perceptron it is a single neuron with adjustable weights and bias and bipolar inputs and outputs.

The key difference is in how it learns. The perceptron compares its stepped output with the target; Adaline compares its **linear** output y_in with the target and corrects the weights in proportion to that error. This **delta (LMS) rule** is gradient descent on the squared error — the same idea that backpropagation (Unit III) extends to many layers. Adaline-based adaptive filters were used to cancel echoes on telephone lines, one of the first commercial uses of neural networks.

### 2. Definition (draw a box around it)
> [!note] Definition
> **Adaline** (Widrow & Hoff, 1960) is a single-unit network with bipolar inputs/outputs that, during training, uses the **linear (identity) output y_in** and adjusts weights by the **delta / LMS rule**, **Δwᵢ = α (t − y_in) xᵢ**, which minimises the squared error E = (t − y_in)². After training, a bipolar step on y_in gives the output.

### 3. Diagram 1 — Architecture
> [!example] ✏️ Draw this (Diagram 1: Adaline architecture)
~~~
    1 ──(b)──┐
   x₁ ──(w₁)─┼──► [ y_in = b + Σ xᵢwᵢ ] ──┬──► [ bipolar step ] ──► y  (used in TESTING)
   x₂ ──(w₂)─┤                            │
    ⋮        │                            ▼
   xₙ ──(wₙ)─┘                error = t − y_in  ──►  adjust w, b   (used in TRAINING)
                                     ▲
                                  target t
~~~
Explain under it (3 lines): inputs and a bias feed one linear summing unit; during training the error is taken from y_in, **before** the step; the step is applied only to produce the final class in testing.

### 4. The delta (LMS / Widrow–Hoff) rule and its derivation
1. Error for one pattern: **E = (t − y_in)²**, where y_in = b + Σ xᵢwᵢ.
2. Slope with respect to a weight: ∂E/∂wᵢ = 2(t − y_in) · ∂(t − y_in)/∂wᵢ = **−2 (t − y_in) xᵢ**.
3. Gradient descent moves opposite to the slope: Δwᵢ = −η ∂E/∂wᵢ = 2η (t − y_in) xᵢ.
4. Folding the 2 into the learning rate (α = 2η): **Δwᵢ = α (t − y_in) xᵢ**; for the bias (input 1): **Δb = α (t − y_in)**.

Meaning: a large error gives a large correction, a small error a small one, and zero error no change. The term "delta" refers to the difference (t − y_in).

**Why this is "gradient descent" (picture it).** Because y_in is linear in the weights, E = (t − y_in)² is a **bowl-shaped** (quadratic) function of each weight, with a single lowest point. The slope ∂E/∂w tells which way is uphill; the rule moves the weight the opposite way by an amount proportional to the slope. Far from the minimum the slope is steep and the steps are big; near the minimum the slope is small and the steps shrink. Summed over all patterns, the bowl's lowest point is the **least-squares solution** (for bipolar OR: w₁ = w₂ = b = 0.5, E = 1).

> [!example] ✏️ Draw this (Diagram 2: the error bowl and gradient descent)
~~~
   E
   │ ●                                    ●
   │  ╲                                  ╱
   │   ●──►                         ◄──●
   │     ╲                            ╱
   │       ╲                        ╱
   │          ╲_______ ● ________╱
   │                minimum E
   └───────────────────┼─────────────────► w
                       w* (best weight)
   left of w*:  slope ∂E/∂w < 0  →  Δw > 0 (move right)
   right of w*: slope ∂E/∂w > 0  →  Δw < 0 (move left)
   Δw = −η ∂E/∂w : every step goes downhill, towards w*
~~~
Label the bowl E(w), the minimum w*, and the two arrows showing that the step always points downhill.

### 5. Training algorithm
**Step 0:** Initialise weights and bias to small random values (or small fixed values such as 0.1); choose the learning rate α. Sivanandam's guideline: **0.1 ≤ n·α ≤ 1**, n = number of inputs.
**Step 1:** While the stopping condition is false, do Steps 2–6.
**Step 2:** For each bipolar training pair **s : t**, do Steps 3–5.
**Step 3:** Set the inputs xᵢ = sᵢ.
**Step 4:** Compute the net input **y_in = b + Σ xᵢwᵢ** (identity activation — no step).
**Step 5:** Update: **wᵢ(new) = wᵢ(old) + α (t − y_in) xᵢ**, **b(new) = b(old) + α (t − y_in)**.
**Step 6:** At the end of the epoch compute **E = Σ (t − y_in)²**. Stop if the largest weight change in the epoch is below a chosen tolerance, or E stops decreasing (or a maximum number of epochs is reached).

### 6. Diagram 3 — Flowchart of Adaline training
> [!example] ✏️ Draw this (Diagram 3: flowchart of Adaline training)
~~~
   ┌───────────────────────────────┐
   │ Init small w, b ; choose α    │
   └───────────────┬───────────────┘
                   ▼
   ┌───────────────────────────────┐
   │ Next pair s : t ; x = s       │◄───────────────┐
   └───────────────┬───────────────┘                │
                   ▼                                │
   ┌───────────────────────────────┐                │
   │ y_in = b + Σ xᵢwᵢ             │                │
   └───────────────┬───────────────┘                │
                   ▼                                │
   ┌───────────────────────────────┐                │
   │ wᵢ += α(t − y_in)xᵢ           │                │
   │ b  += α(t − y_in)             │                │
   └───────────────┬───────────────┘                │
                   ▼                                │
         ┌───────────────────┐   no                 │
         │  end of epoch?    │──────────────────────┤
         └─────────┬─────────┘                      │
                   ▼ yes                            │
         ┌───────────────────┐   no                 │
         │ E = Σ(t − y_in)²  │──────────────────────┘
         │ small / Δw small? │
         └─────────┬─────────┘
                   ▼ yes
                 STOP
~~~

### 7. Testing algorithm
**Step 0:** Load the final weights.
**Step 1:** For each test vector x: compute **y_in = b + Σ xᵢwᵢ**.
**Step 2:** Apply the bipolar step: **y = 1 if y_in ≥ 0, else −1**. No weights change during testing.

### 8. Worked numerical — Adaline for OR (bipolar), w₁ = w₂ = b = 0.1, α = 0.1
Bipolar OR: (1, 1) → 1; (1, −1) → 1; (−1, 1) → 1; (−1, −1) → −1. Check the guideline: n·α = 2 × 0.1 = 0.2, which lies in [0.1, 1].

**Epoch 1:**

| Input (x₁, x₂) | t | y_in | t − y_in | Δw₁ | Δw₂ | Δb | w₁ | w₂ | b | (t − y_in)² |
|---|---|---|---|---|---|---|---|---|---|---|
| (1, 1) | 1 | 0.3 | 0.7 | 0.07 | 0.07 | 0.07 | 0.17 | 0.17 | 0.17 | 0.49 |
| (1, −1) | 1 | 0.17 | 0.83 | 0.083 | −0.083 | 0.083 | 0.253 | 0.087 | 0.253 | 0.6889 |
| (−1, 1) | 1 | 0.087 | 0.913 | −0.0913 | 0.0913 | 0.0913 | 0.1617 | 0.1783 | 0.3443 | 0.8336 |
| (−1, −1) | −1 | 0.0043 | −1.0043 | 0.1004 | 0.1004 | −0.1004 | 0.2621 | 0.2787 | 0.2439 | 1.0086 |

**Working for the first two rows** (write this):
- Row 1: y_in = 0.1 + 0.1(1) + 0.1(1) = 0.3; error = 1 − 0.3 = 0.7; Δw₁ = Δw₂ = Δb = 0.1 × 0.7 = 0.07; new w = (0.17, 0.17), b = 0.17.
- Row 2: y_in = 0.17 + 0.17(1) + 0.17(−1) = 0.17; error = 0.83; Δw₁ = 0.083, Δw₂ = 0.1 × 0.83 × (−1) = −0.083, Δb = 0.083; new w = (0.253, 0.087), b = 0.253.

**Epoch 1 error:** E = 0.49 + 0.6889 + 0.8336 + 1.0086 = **3.0211**.

**Epoch 2** (same steps, starting from (0.2621, 0.2787, 0.2439)):

| Input (x₁, x₂) | t | y_in | t − y_in | w₁ | w₂ | b | (t − y_in)² |
|---|---|---|---|---|---|---|---|
| (1, 1) | 1 | 0.7847 | 0.2153 | 0.2837 | 0.3003 | 0.2654 | 0.0463 |
| (1, −1) | 1 | 0.2488 | 0.7512 | 0.3588 | 0.2251 | 0.3405 | 0.5643 |
| (−1, 1) | 1 | 0.2069 | 0.7931 | 0.2795 | 0.3044 | 0.4198 | 0.6290 |
| (−1, −1) | −1 | −0.1641 | −0.8359 | **0.3631** | **0.3880** | **0.3362** | 0.6988 |

**Epoch 2 error:** E = **1.9384** (it fell from 3.0211).

**Testing with the weights after epoch 2** (w₁ = 0.3631, w₂ = 0.3880, b = 0.3362):

| x₁ | x₂ | y_in | y | t |
|---|---|---|---|---|
| 1 | 1 | 1.0873 | 1 | 1 ✔ |
| 1 | −1 | 0.3113 | 1 | 1 ✔ |
| −1 | 1 | 0.3612 | 1 | 1 ✔ |
| −1 | −1 | −0.4149 | −1 | −1 ✔ |

> [!success] Answer
> Epoch 1: **E = 3.0211**, weights (0.2621, 0.2787, 0.2439). Epoch 2: **E = 1.9384**, weights **(0.3631, 0.3880, 0.3362)** — all four inputs already classified correctly. The least-squares solution is **w₁ = w₂ = b = 0.5**, with minimum **E = 1**.

### 9. Error graph and where the weights go
E per epoch (summed during the epoch, α = 0.1): 3.0211, 1.9384, 1.5493, 1.4175, 1.3782, 1.3703, then it levels off near 1.38.
> [!example] ✏️ Draw this (Diagram 4: error E per epoch)
~~~
   E
  3.0 ┤ ●  epoch 1
      │
  1.9 ┤     ●  epoch 2
  1.5 ┤          ●
  1.4 ┤- - - - - - - ●━━●━━●━━  levels off (≈ 1.38 with α = 0.1)
  1.0 ┤· · · · · · · · · · · ·  theoretical minimum E = 1 at w = b = 0.5
      └──┼──┼──┼──┼──┼──┼──► epoch
         1  2  3  4  5  6
~~~
**Effect of the learning rate α** (same data and start, E summed over each epoch):

| α (n·α) | Epoch 1 | Epoch 2 | Epoch 3 | Epoch 4 | Behaviour |
|---|---|---|---|---|---|
| 0.1 (0.2) | 3.0211 | 1.9384 | 1.5493 | 1.4175 | Falls steadily, levels off near 1.38 |
| 0.2 (0.4) | 3.0971 | 1.9208 | 1.9665 | 2.0167 | Falls once, then hovers near 2.0 |
| 0.5 (1.0) | 3.0045 | 12.2564 | 14.944 | 16.0106 | Overshoots: E grows |
| 1.0 (2.0) | 1.33 | 187.2 | 6024.0 | 184434.24 | Diverges: E explodes |

A small α takes small, safe steps down the bowl; a large α jumps across the bowl and lands higher on the other side each time, so the error grows. For this data even n·α = 1, the upper end of the usual guideline, already overshoots, so start small (α = 0.1) when solving numericals.

Why it does not reach 1 exactly: with a fixed α the weights keep being nudged by each pattern and hover near (0.53, 0.56, 0.50). Measured at those weights E ≈ 1.02, and a smaller α (e.g., 0.01) brings the weights and E closer to the least-squares values (0.5, 0.5, 0.5) and 1. In the exam, say "E decreases each epoch and approaches its minimum".

> [!example] ✏️ Draw this (Diagram 5: where the error is taken — perceptron vs Adaline)
~~~
   PERCEPTRON                                ADALINE
   x ──► [ Σ: y_in ] ──► [ step ] ──► y      x ──► [ Σ: y_in ] ──┬──► [ step ] ──► y
                                     │                           │    (testing only)
                                     ▼                           ▼
                        error = t − y (after step)   error = t − y_in (before step)
                        right / wrong only            real number: how far off
                                     │                           │
                                     ▼                           ▼
                        Δw = α t x, only if wrong    Δw = α (t − y_in) x, every pattern
~~~
Label "after step" and "before step" clearly; this one difference is why Adaline can learn from correct-but-weak outputs and the perceptron cannot.

### 10. Characteristics of Adaline
1. **Single linear unit** with bias; bipolar inputs and targets.
2. **Identity activation in training, bipolar step in testing.**
3. **Delta / LMS rule:** Δwᵢ = α (t − y_in) xᵢ — gradient descent on squared error.
4. **Updates on every pattern** (unless the error is exactly 0).
5. **Converges to the least-squares solution** when α is small enough — even for non-separable data.
6. **Error measured on y_in, before the step** — the key difference from the perceptron.

### 11. Advantages, limitations and applications

| Advantages | Limitations |
|---|---|
| Uses the size of the error → smoother, more robust learning | Still one straight line — no XOR |
| Minimises a clear cost (squared error) | α must be chosen carefully (too big diverges, too small is slow) |
| Settles to the best fit even when data are not separable | Minimising squared error ≠ minimising misclassifications |
| Basis of backpropagation (gradient descent) | Slower than the perceptron on easy separable problems |
| Works online, one pattern at a time | Sensitive to input scaling |

**Applications:** adaptive noise and **echo cancellation** in telephone lines and headsets · adaptive equalisers in modems · signal prediction · simple linear classification. **Madaline** (Many Adalines) puts several Adalines in parallel feeding an output unit to form more complex boundaries (beyond the syllabus line — one sentence is enough).

**How Adaline cancels echo (the classic application).** On a long telephone line part of the speaker's own signal comes back as an echo. An Adaline is fed the recent samples of the outgoing (far-end) signal as its inputs xᵢ; its output ŷ = Σwᵢxᵢ is its estimate of the echo. This estimate is subtracted from the incoming signal d (near-end speech + echo), and the difference e = d − ŷ is both the cleaned signal and the error for the delta rule. The weights adapt continuously, so the filter follows the echo path as the line changes.

> [!example] ✏️ Draw this (Diagram 6: Adaline as an adaptive echo canceller)
~~~
   far-end signal x ──┬─────────────────────────► line / loudspeaker
                      │                                   │ echo path
                      ▼                                   ▼
             ┌──────────────────┐   echo estimate   ┌───────────┐
             │ ADALINE filter   │──────── ŷ ───────►│  d − ŷ    │──► clean signal
             │ (weights wᵢ on   │                   │ d = near  │
             │  past x values)  │◄──── error e ─────│ end + echo│
             └──────────────────┘    (delta rule)   └───────────┘
~~~
Label x (far-end), d (near-end + echo), ŷ (estimate), e (error used by the delta rule, also the cleaned output).

### 12. Comparison: perceptron vs Adaline (always include)

| Basis | Perceptron | Adaline |
|---|---|---|
| Error used | t − y (after step) | **t − y_in (before step)** |
| Updates when | Only when wrong | Every pattern (unless error is exactly 0) |
| Rule | Δw = α t x | Δw = α (t − y_in) x |
| What it minimises | Number of errors (no explicit cost) | **Squared error** (gradient descent) |
| Non-separable data | Never converges | Settles at the least-squares best fit |
| Activation in training | Step | Identity |
| Year / inventor | 1958, Rosenblatt | 1960, Widrow & Hoff |

### 13. Conclusion
- Adaline is a single linear neuron trained by the delta (LMS) rule Δwᵢ = α (t − y_in) xᵢ, which is gradient descent on the squared error, with the error taken **before** the step.
- Testing applies a bipolar step to y_in.
- For bipolar OR (w = b = 0.1, α = 0.1), E falls from 3.0211 to 1.9384 in two epochs and the weights approach the least-squares solution (0.5, 0.5, 0.5).
- It improves on the perceptron by using the size of the error, but like any single-layer net it cannot solve XOR; extending gradient descent to hidden layers gives backpropagation (Unit III).

---

## Part C — The 7-mark answer (about 3.5-4 pages)

**Likely 7-mark question:** "Design and train an Adaptive Linear Neuron (Adaline) network using the Delta rule (Least Mean Squares - LMS algorithm) to realize the bipolar OR function. Perform training for the first epoch starting with initial weights w1 = 0.1, w2 = 0.1, bias b = 0.1, and learning rate η = 0.2." [Pre-University 21-11-2026, Q4(b)]

*Note:* this paper question uses **η = 0.2**, while Part B's worked example uses α = 0.1, so the numbers below differ from §8 (both sets computed in Python). With α = 0.1 the same steps give E = 3.0211 for epoch 1.

*Page plan: Page 1: introduction, definition, Diagram 1 (architecture), delta rule with derivation · Page 2: algorithm, Diagram 2 (flowchart), given data and formulas, row-by-row working · Page 3: epoch table, boxed answer, verification · Page 3½–4: Diagram 3 (where the error is taken), comparison with the perceptron, conclusion.*

### 1. Introduction
Adaline (ADAptive LINear Element, Widrow and Hoff, 1960) is a single neuron with bipolar inputs and output whose weights are trained by the delta (LMS) rule. Unlike the perceptron, it measures the error on the net input **before** the step, so every pattern moves the weights in proportion to how wrong the net input is.

### 2. Definition
> [!note] Definition
> **Adaline** is a single-layer network with one linear output unit, a bias and bipolar data. In training its output is the net input **y_in = b + Σ xᵢwᵢ**, and the weights are changed by the **delta rule** to minimise the squared error **E = (t − y_in)²**. In testing, the output is **y = sign(y_in)**.

### 3. Diagram 1: architecture
> [!example] ✏️ Draw this
~~~
    1 ──(b)──┐
   x₁ ──(w₁)─┼──► [ y_in = b + Σ xᵢwᵢ ] ──┬──► [ bipolar step ] ──► y   (testing)
   x₂ ──(w₂)─┘                            ▼
                         error = t − y_in ──► adjust w, b               (training)
~~~

### 4. Delta / LMS rule and its derivation
E = (t − y_in)² → ∂E/∂wᵢ = −2(t − y_in)xᵢ → gradient descent Δwᵢ = −η′ ∂E/∂wᵢ = 2η′(t − y_in)xᵢ → writing η = 2η′:
**Δwᵢ = η (t − y_in) xᵢ** and **Δb = η (t − y_in)**. A large error gives a large correction; zero error gives none.

### 5. Training algorithm
(1) Initialise small weights and set η; (2) for each pattern compute y_in; (3) update w and b by the delta rule; (4) add up E over the epoch; (5) repeat epochs until the weight change (or E) is below a tolerance.

> [!example] ✏️ Draw this (Diagram 2: flowchart)
~~~
  START → init w, b, η → ┌─► next pattern (x, t)
                         │        ▼
                         │   y_in = b + Σxᵢwᵢ
                         │        ▼
                         │   w += η(t − y_in)x ; b += η(t − y_in)
                         │        ▼
                         └── more patterns? ── no ──► E or Δw small? ── yes ──► STOP
                                                          │ no → next epoch
~~~

### 6. Given data and formulas
Bipolar OR: (1, 1) → 1, (1, −1) → 1, (−1, 1) → 1, (−1, −1) → −1. Initial w₁ = w₂ = b = 0.1, η = 0.2.

| Quantity | Formula |
|---|---|
| Net input | y_in = b + x₁w₁ + x₂w₂ |
| Error | t − y_in |
| Weight change | Δwᵢ = η (t − y_in) xᵢ |
| Bias change | Δb = η (t − y_in) |
| Pattern error | E = (t − y_in)² |

### 7. Row-by-row working
- **Pattern 1, (1, 1), t = 1:** y_in = 0.1 + 0.1 + 0.1 = 0.3; error 0.7; Δw₁ = 0.2 × 0.7 × 1 = 0.14 = Δw₂ = Δb → w = (0.24, 0.24), b = 0.24; E = 0.49.
- **Pattern 2, (1, −1), t = 1:** y_in = 0.24 + 0.24 − 0.24 = 0.24; error 0.76; Δw₁ = 0.152, Δw₂ = 0.2 × 0.76 × (−1) = −0.152, Δb = 0.152 → w = (0.392, 0.088), b = 0.392; E = 0.5776. A negative input reverses the direction of its weight change.
- **Pattern 3, (−1, 1), t = 1:** y_in = 0.392 − 0.392 + 0.088 = 0.088; error 0.912; Δw₁ = −0.1824, Δw₂ = Δb = 0.1824 → w = (0.2096, 0.2704), b = 0.5744; E = 0.8317.
- **Pattern 4, (−1, −1), t = −1:** y_in = 0.5744 − 0.2096 − 0.2704 = 0.0944; error −1.0944; Δw₁ = 0.2 × (−1.0944) × (−1) = 0.2189 = Δw₂, Δb = −0.2189 → w = (0.4285, 0.4893), b = 0.3555; E = 1.1977.

### 8. Epoch 1 table

| x₁ | x₂ | t | y_in | t − y_in | Δw₁ | Δw₂ | Δb | w₁ | w₂ | b | E |
|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | 0.1 | 0.1 | 0.1 | |
| 1 | 1 | 1 | 0.3000 | 0.7000 | 0.1400 | 0.1400 | 0.1400 | 0.2400 | 0.2400 | 0.2400 | 0.4900 |
| 1 | −1 | 1 | 0.2400 | 0.7600 | 0.1520 | −0.1520 | 0.1520 | 0.3920 | 0.0880 | 0.3920 | 0.5776 |
| −1 | 1 | 1 | 0.0880 | 0.9120 | −0.1824 | 0.1824 | 0.1824 | 0.2096 | 0.2704 | 0.5744 | 0.8317 |
| −1 | −1 | −1 | 0.0944 | −1.0944 | 0.2189 | 0.2189 | −0.2189 | 0.4285 | 0.4893 | 0.3555 | 1.1977 |

> [!success] Answer
> After epoch 1: **w₁ = 0.4285, w₂ = 0.4893, b = 0.3555**; total squared error **E = 3.0971** (0.4900 + 0.5776 + 0.8317 + 1.1977), mean 3.0971/4 ≈ 0.7743.

### 9. Verification (test with sign(y_in))
(1, 1): 0.3555 + 0.4285 + 0.4893 = 1.2733 → 1 ✓; (1, −1): 0.2947 → 1 ✓; (−1, 1): 0.4163 → 1 ✓; (−1, −1): −0.5623 → −1 ✓. All four are already classified correctly, but E is still large, so Adaline keeps training: it minimises squared error, which pushes the weights towards the least-squares solution (0.5, 0.5, 0.5) with minimum E = 1.

### 10. Comparison: perceptron vs Adaline
The perceptron would have stopped after this epoch, because every output is already right. Adaline does not, because it measures the error on y_in before the step: (1, −1) gives y_in = 0.2947, correct in sign but far from the target 1, so it still produces a correction.

> [!example] ✏️ Draw this (Diagram 3: where the error is taken)
~~~
   PERCEPTRON                                ADALINE
   x ──► [ Σ: y_in ] ──► [ step ] ──► y      x ──► [ Σ: y_in ] ──┬──► [ step ] ──► y
                                     │                           │    (testing only)
                                     ▼                           ▼
                        error = t − y (after step)   error = t − y_in (before step)
                        right / wrong only            real number: how far off
                                     │                           │
                                     ▼                           ▼
                        Δw = α t x, only if wrong    Δw = α (t − y_in) x, every pattern
~~~

| Basis | Perceptron | Adaline |
|---|---|---|
| Error used | t − y (after step) | t − y_in (before step) |
| Updates when | Only when wrong | Every pattern |
| Minimises | No explicit cost | Squared error (gradient descent) |
| Non-separable data | Never converges | Settles at least-squares fit |
| Activation in training | Step | Identity |

### 11. Conclusion
One epoch of the delta rule with η = 0.2 moves the weights from (0.1, 0.1, 0.1) to (0.4285, 0.4893, 0.3555) with E = 3.0971, and the network already realises bipolar OR. Further epochs reduce E towards its minimum of 1.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker: **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) What is Adaline?
**Definition.** **Adaline (ADAptive LINear Element)** is a single neuron with bipolar inputs and output, introduced by Widrow and Hoff in 1960. During training it uses its **linear output y_in = b + Σ xᵢwᵢ** and corrects its weights by the **delta (LMS) rule** Δwᵢ = α(t − y_in)xᵢ; in testing it passes y_in through a bipolar step.

**Explanation.** The perceptron only knows whether its stepped output is right or wrong. Adaline measures **how far** the net input is from the target, before the step, and corrects every weight in proportion to that error. This is gradient descent on the squared error E = (t − y_in)², so even patterns that are already classified correctly but lie close to the boundary still move the weights. With a small enough α, the weights settle at the least-squares best fit.

~~~
   x ──► Σ (y_in) ──► step ──► y        (testing)
            │
            └─► t − y_in ──► Δw = α(t − y_in)x   (training)
~~~

**Key points.**
- Bipolar data; identity activation in training, step in testing.
- Minimises squared error; settles even when the data are not separable.
- Still one straight-line boundary, so it cannot solve XOR.
- Many Adalines together form Madaline.

**Example.** Adaline-based adaptive filters cancel echo on telephone lines. For bipolar OR (w = b = 0.1, α = 0.1), epoch-1 E = 3.0211 and epoch-2 E = 1.9384.

**Conclusion.** Adaline is a linear neuron trained by gradient descent on squared error.

### (b) State and derive the delta rule.
**Statement.** The **delta (LMS / Widrow-Hoff) rule** changes each weight in proportion to the error before the step and to that weight's input: **Δwᵢ = α (t − y_in) xᵢ**, with **Δb = α (t − y_in)** for the bias.

**Derivation.**
1. Error for one pattern: E = (t − y_in)², where y_in = b + Σ xᵢwᵢ.
2. Slope: ∂E/∂wᵢ = 2(t − y_in) · ∂(t − y_in)/∂wᵢ = −2(t − y_in)xᵢ, since ∂y_in/∂wᵢ = xᵢ.
3. Gradient descent moves opposite to the slope: Δwᵢ = −η ∂E/∂wᵢ = 2η(t − y_in)xᵢ.
4. Writing α = 2η: **Δwᵢ = α (t − y_in) xᵢ**.

~~~
   E │╲        ╱
     │  ╲    ╱      step opposite to the slope
     │    ╲●╱  ◄──  until the bottom (least squares)
     └─────────── w
~~~

**Key points.**
- It is gradient descent on the squared error.
- A big error gives a big step; zero error gives no change.
- "Delta" means the difference t − y_in.
- Backpropagation extends it to hidden layers (generalised delta rule).

**Example.** First OR pattern (1, 1), t = 1, w = b = 0.1, α = 0.1: y_in = 0.3, error 0.7, so Δw₁ = 0.1 × 0.7 × 1 = 0.07 and w₁ becomes 0.17.

**Conclusion.** The delta rule is the gradient-descent update for a linear neuron.

### (c) State the difference between Perceptron Learning Rule and Delta Learning Rule. [Pre-University 21-11-2026, Q1(d)] (also answers "Differentiate perceptron and Adaline")
**Definition.** The **perceptron rule** (Rosenblatt, 1958) changes the weights only when the thresholded output is wrong: Δw = α t x. The **delta rule** (Widrow-Hoff / LMS, 1960, used by Adaline) changes the weights in proportion to the error on the continuous net input: Δw = α (t − y_in) x, minimising the squared error by gradient descent.

**Explanation.** The perceptron only knows "right or wrong", so it stops as soon as every pattern is on the correct side of the line. The delta rule knows "how wrong", so it keeps moving the line towards the position that best fits all patterns in the least-squares sense.

Draw the perceptron vs Adaline table from §12 (first 5 rows: error used, updates when, rule, what it minimises, non-separable data).

~~~
   perceptron:  x ──► Σ ──► step ──► y ──► error t − y      (after the step)
   delta rule:  x ──► Σ ──► y_in ──► error t − y_in         (before the step)
~~~

**Key points.**
- Perceptron error is discrete; delta error is a real number.
- The delta rule is derived from E = (t − y_in)²; the perceptron rule has no explicit cost.
- The delta rule converges to the least-squares fit even on non-separable data; the perceptron never stops there.
- Both use one straight line, so both fail on XOR.

**Example (same pattern, both rules).** x = (1, 1), t = 1, w₁ = w₂ = b = 0.1, α = 0.2: y_in = 0.3.
- Perceptron: y = 1 = t, so **no change**.
- Delta: t − y_in = 0.7, so Δw₁ = 0.2 × 0.7 × 1 = **0.14** and w₁ = 0.24.

**Conclusion.** The perceptron rule corrects mistakes; the delta rule minimises the size of the error.

### (d) Compute the first update of Adaline for bipolar OR (w = b = 0.1, α = 0.1).
**Given.** First pattern x = (1, 1), t = 1; w₁ = w₂ = b = 0.1; α = 0.1.

**Formulas.** y_in = b + x₁w₁ + x₂w₂; Δwᵢ = α (t − y_in) xᵢ; Δb = α (t − y_in); E = (t − y_in)².

**Step 1: net input.** y_in = 0.1 + 0.1(1) + 0.1(1) = **0.3**.
**Step 2: error.** t − y_in = 1 − 0.3 = **0.7**.
**Step 3: changes.** Δw₁ = 0.1 × 0.7 × 1 = 0.07; Δw₂ = 0.1 × 0.7 × 1 = 0.07; Δb = 0.1 × 0.7 = 0.07.
**Step 4: new weights.** w₁ = 0.1 + 0.07 = **0.17**, w₂ = **0.17**, b = **0.17**.
**Step 5: pattern error.** E = 0.7² = **0.49**.

| Quantity | y_in | t − y_in | Δw₁ | Δw₂ | Δb | w₁ | w₂ | b | E |
|---|---|---|---|---|---|---|---|---|---|
| Pattern 1 | 0.3 | 0.7 | 0.07 | 0.07 | 0.07 | 0.17 | 0.17 | 0.17 | 0.49 |
| Pattern 2 | 0.17 | 0.83 | 0.083 | −0.083 | 0.083 | 0.253 | 0.087 | 0.253 | 0.6889 |

~~~
 (1, 1) ──► y_in = 0.3 ──► error 0.7 ──► w: 0.1 → 0.17
~~~

**Key points.**
- Order: y_in → error → Δw → new w → squared error.
- A negative input (pattern 2, x₂ = −1) makes its weight decrease.
- Add the four squared errors at the end of the epoch: E = 3.0211.

**Check.** The next pattern (1, −1) gives y_in = 0.17 + 0.17 − 0.17 = 0.17, as in the table.

**Conclusion.** The first update raises all weights from 0.1 to 0.17.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Architecture + derivation + algorithm + flowchart + the two epoch tables + error graph + comparison table fill 4–5 pages.

## Check your understanding
1. After epoch 2 all four OR inputs are classified correctly, yet Adaline keeps changing its weights in epoch 3. Why, and would a perceptron do the same? *Hint:* what is t − y_in for (1, −1) when y_in = 0.3113?
2. What would happen to the epoch-by-epoch error if α were made very large, say 1.5 with these OR patterns? *Hint:* think of a step that jumps right across the bottom of a bowl.
3. The least-squares weights for OR are (0.5, 0.5, 0.5), giving y_in = 1.5, 0.5, 0.5, −0.5. Why can't Adaline make every y_in exactly equal to its target? *Hint:* count the equations and the unknowns.

> [!tip] Remember (last-minute)
> - Adaline = linear unit + **delta (LMS / Widrow–Hoff) rule**: **Δwᵢ = α (t − y_in) xᵢ, Δb = α (t − y_in)**.
> - Error taken on **y_in, before the step**; identity in training, bipolar step in testing.
> - Derivation: E = (t − y_in)² → ∂E/∂wᵢ = −2(t − y_in)xᵢ → step downhill.
> - OR (w = b = 0.1, α = 0.1): **E 3.0211 → 1.9384**; after epoch 2 **(0.3631, 0.3880, 0.3362)**; least squares **(0.5, 0.5, 0.5), E = 1**.
> - Perceptron: t − y, only if wrong, no convergence on non-separable data; Adaline: t − y_in, every pattern, best fit.

---
Previous: [[NN-U2-03 Perceptron Network]] · Next: [[NN-U3-01 Learning and Types of Learning]] · [[NN-U2 - Quick Revision]]
