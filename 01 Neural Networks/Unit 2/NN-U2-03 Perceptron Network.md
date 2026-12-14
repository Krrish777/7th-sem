---
type: "topic"
subject: "Neural Networks"
unit: 2
syllabus_topics:
  - "Supervised Learning Network: Architecture of Perceptron Network"
  - "Training and Testing algorithm for single output and multi-output model"
priority: "P1 — very high"
past_paper_count: 3
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit II · Topic 3: Perceptron Network — Architecture, Training and Testing (Single and Multiple Output) (exam-answer format)

*[outside prof's notes]: Sivanandam & Deepa ch. 3, Fausett ch. 2, Zurada ch. 3, Haykin ch. 3* · [[NN-U2 - Quick Revision]] · [[NN - Home]]

> [!danger] ⭐ PRIORITY 1: asked in the real GU university paper as a long answer, or in both papers. Study this first and write it at full length.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q5 … explain in detail architecture of perceptron network [14]
> - PU Q5(b) Single-layer perceptron architecture, convergence theorem, decision boundary [7]
> - PU Q1(c) Why a single-layer perceptron cannot solve XOR [2]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A is the idea in 2 minutes. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3–3½ pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**.

---

## Part A — Understand it
**Builds on:** [[NN-U2-02 Hebb Network with AND and OR]] · [[NN-U1-05 Models of Artificial Neuron]]

**The problem.** The Hebb net changes its weights for every pattern without checking whether its answer was right, so it cannot fix its own mistakes and has no guarantee of reaching a solution. We want a rule that **learns from errors** — and that is guaranteed to finish whenever a solution exists.

**The core idea.** The **perceptron** (Rosenblatt, 1958) computes y_in = b + Σ xᵢwᵢ, passes it through a step function, and compares the output y with the target t. **If y = t, nothing changes. If y ≠ t, it moves the weights towards the target:** wᵢ(new) = wᵢ(old) + **α·t·xᵢ**, b(new) = b(old) + α·t, where α is the **learning rate**. Training repeats over the data, epoch after epoch, until a whole epoch passes with **no weight change**.

**How it works inside.** The perceptron's step function has an **undecided band**: y = 1 if y_in > θ, y = 0 if −θ ≤ y_in ≤ θ, and y = −1 if y_in < −θ. A pattern that lands in the band counts as wrong, which forces the weights to move until every pattern is clearly on its correct side. With bipolar AND (α = 1, θ = 0, weights starting at 0) there are three corrections in epoch 1, ending at w = (1, 1), b = −1, and epoch 2 makes no change — training is done. A **multiple-output** perceptron is simply several perceptrons sharing the same inputs: output unit j has its own weights wᵢⱼ and bias bⱼ, and each is corrected only when its own output yⱼ is wrong. **Testing** runs the same forward computation with the final weights and makes no updates.

**Why it works.** Adding α·t·x to the weights raises t·y_in for that pattern by α·(|x|² + 1), so the misclassified pattern moves towards its correct side. The **perceptron convergence theorem** shows that if some weight vector separates the classes perfectly (the data are **linearly separable**), these corrections cannot go on for ever: a solution is reached in a **finite** number of updates.

**Where it breaks.** If the classes are not linearly separable — XOR is the standard case — no separating line exists, and the perceptron keeps changing its weights for ever. It only reports right or wrong and ignores how far off it was, and the solution it stops at is whichever separating line it reaches first, not necessarily the best one. Adaline (next topic) uses the size of the error instead.

---

## Part B — 14-mark answer (about 7–8 pages)

> [!tip] Exam focus
> **(a) Real questions on this topic:** GU Q5 "Explain the concept of Supervised Learning Network and also explain in detail Architecture of Perceptron Network." [14] · PU Q5(b) "Detail the architecture and convergence theorem of the Single-Layer Perceptron. Formulate the Perceptron weight update algorithm for linearly separable patterns and show how decision boundaries are formed in 2D space." [7] · PU Q1(c) "Explain why a single-layer perceptron cannot solve the XOR logic problem." [2].
> **(b) How it can be asked as a 14-marker, and (c) what to write in which order:**
> 1. **The GU Q5 form: supervised learning network + perceptron architecture.** First part (about 2½-3 pages): the supervised learning concept, its block diagram (input → network → output compared with target → error → weight change) and the supervised vs unsupervised table from [[NN-U3-01 Learning and Types of Learning]] Part B. Second part (about 4-5 pages) from here: Definition → Diagram 1 (S-A-R) → Diagram 2 (single layer) → activation (Diagram 3) → training algorithm → Diagram 4 (flowchart) → Diagram 5 (multi-output) → testing → AND table → convergence theorem. Ready-made version: [[GU T-11680 Units I-II (Q2-Q5)]] Q5.
> 2. **"Explain the architecture, training and testing algorithm of the perceptron (single and multiple output); train it for AND."** Write this whole Part B in order.
> 3. **"State and prove the perceptron convergence theorem; show how the decision boundary forms in 2-D"** (PU form at 14 marks). Definition → Diagram 2 → update rule → geometric meaning of an update → AND table → Diagram 6 (final boundary) → convergence theorem and proof idea (proof table in Part C) → XOR non-convergence (table + Diagram 7) → conclusion.
> 4. **"Why can't a single-layer perceptron solve XOR?"** (2-marker that can grow into a 7- or 14-mark part). Linear separability → XOR trace table → Diagram 7 (weights cycle) → the XOR proof from [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]] → hidden-layer fix.


**Likely questions [predicted]:** "Explain the architecture of the perceptron network and its training and testing algorithm for single-output and multi-output models." · "Train a perceptron for the AND function with bipolar inputs and targets." · "State and explain the perceptron convergence theorem." · **Asked:** "Detail the architecture and convergence theorem of the Single-Layer Perceptron. Formulate the Perceptron weight update algorithm for linearly separable patterns and show how decision boundaries are formed in 2D space." [Pre-University 21-11-2026, Q5(b), 7 marks] · "Explain why a single-layer perceptron cannot solve the XOR logic problem." [Pre-University 21-11-2026, Q1(c), 2 marks]

**Page plan**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (original S–A–R architecture) |
| 2 | Diagram 2 (single-layer perceptron) · activation with θ and Diagram 3 (band graph) |
| 3 | Training algorithm (single output) · geometric meaning of an update · Diagram 4 (flowchart) |
| 4 | Multiple-output model: Diagram 5, algorithm · testing algorithm |
| 5 | Worked numerical: AND (bipolar) epoch table with working · Diagram 6 (final decision line) |
| 6 | Multi-output AND + OR table · convergence theorem + linear separability |
| 7 | XOR: trace table and Diagram 7 (weights cycle) · characteristics · advantages/limitations |
| 7½–8 | Comparison table · Conclusion |

### 1. Introduction
The perceptron was introduced by **Frank Rosenblatt in 1958** as the first network that learns its weights from labelled examples by correcting its errors. It is a **supervised learning network**: each training input comes with the correct output (the target).

It extends the MP neuron with adjustable weights and a bias, and it improves on the Hebb net by updating only when it makes a mistake. Rosenblatt proved that it always succeeds on linearly separable problems, and its failure on XOR later showed why hidden layers are needed.

### 2. Definition (draw a box around it)
> [!note] Definition
> A **perceptron** is a single-layer **supervised** network with adjustable weights and bias that computes y = f(b + Σ xᵢwᵢ) with a step activation, and updates its weights **only when its output is wrong**: **wᵢ(new) = wᵢ(old) + α·t·xᵢ**, **b(new) = b(old) + α·t**. It can learn any **linearly separable** classification.

### 3. Diagram 1 — Original perceptron (Rosenblatt) architecture
> [!example] ✏️ Draw this (Diagram 1: original perceptron, S–A–R)
~~~
  SENSORY (S) UNITS        ASSOCIATION (A) UNITS          RESPONSE (R) UNIT
  ┌────────────┐           ┌──────────────┐               ┌──────────────┐
  │ "retina":  │──fixed──► │ feature      │──adjustable──►│ y = f(y_in)  │──► y
  │ input grid │  weights  │ detectors    │  weights wᵢ   │ step output  │
  └────────────┘           └──────────────┘               └──────────────┘
       binary             fixed, random links         only these weights learn
~~~
Explain under it (3 lines): the sensory layer receives the input pattern; association units detect features through fixed connections; only the weights from association units to the response unit are learned. In exams we usually draw the simplified single layer below.

### 4. Diagram 2 — Single-layer perceptron (single output)
> [!example] ✏️ Draw this (Diagram 2: single-layer perceptron)
~~~
      1 ───(b)───┐
     x₁ ───(w₁)──┤
     x₂ ───(w₂)──┼──► [ y_in = b + Σ xᵢwᵢ ] ──► [ step with band θ ] ──► y ──► compare with t
      ⋮          │                                                            │
     xₙ ───(wₙ)──┘           ◄──────── if y ≠ t: wᵢ += α t xᵢ ; b += α t ◄────┘
~~~

### 5. Activation function with threshold θ (Sivanandam)
~~~
           ┌  1   if y_in >  θ
   y  =    ┤  0   if −θ ≤ y_in ≤ θ      (undecided band)
           └ −1   if y_in < −θ
~~~
The band forces the net to place every pattern clearly on one side; with θ = 0 the band shrinks to the single value y_in = 0.

> [!example] ✏️ Draw this (Diagram 3: perceptron activation with the undecided band)
~~~
   y
  +1 ┤                  ●━━━━━━━━━━  y = 1 (y_in > θ)
     │                  ┃
   0 ┤        ━━━━━━━━━━━   y = 0: undecided band (−θ ≤ y_in ≤ θ)
     │        ┃
  −1 ┤━━━━━━━━●             y = −1 (y_in < −θ)
     └────────┼────┼────┼──────► y_in
             −θ    0    θ
~~~
Label −θ, θ and the three output levels; an output of 0 always counts as wrong, so it forces an update.

### 6. Training algorithm — single output
**Step 0:** Initialise weights and bias (0 or small random values); set the learning rate α (0 < α ≤ 1) and the threshold θ.
**Step 1:** While the stopping condition is false, do Steps 2–6.
**Step 2:** For each training pair **s : t**, do Steps 3–5.
**Step 3:** Set the inputs xᵢ = sᵢ.
**Step 4:** Compute **y_in = b + Σ xᵢwᵢ** and **y = f(y_in)** (activation of §5).
**Step 5:** If **y ≠ t**: **wᵢ(new) = wᵢ(old) + α t xᵢ**, **b(new) = b(old) + α t**. If y = t: no change.
**Step 6:** Stopping condition: if **no weight changed** during the whole epoch, stop; otherwise go to Step 2.

**What one update does (geometric meaning).** Suppose a pattern with t = +1 is wrongly put on the −1 side. The update adds αx to w, so the new net input for the same pattern is b + α + (w + αx)·x = old y_in + α(1 + |x|²), which is larger: the boundary line turns and shifts towards putting x on the correct side. For t = −1 the update subtracts αx and the net input falls. Correct patterns cause no change, so a pattern that is already right is never disturbed. Learning stops only when every pattern lies on its correct side.

### 7. Diagram 3 — Flowchart of perceptron training
> [!example] ✏️ Draw this (Diagram 4: flowchart of perceptron training)
~~~
   ┌─────────────────────────────┐
   │ Init w, b (0 or small), α, θ│
   └──────────────┬──────────────┘
                  ▼
   ┌─────────────────────────────┐
   │ Take next pair s : t, x = s │◄──────────────┐
   └──────────────┬──────────────┘               │
                  ▼                              │
   ┌─────────────────────────────┐               │
   │ y_in = b + Σ xᵢwᵢ ; y = f() │               │
   └──────────────┬──────────────┘               │
                  ▼                              │
        ┌───────────────────┐  yes   ┌────────────────────────┐
        │     y ≠ t ?       │───────►│ wᵢ += α t xᵢ ; b += α t │
        └─────────┬─────────┘        └───────────┬────────────┘
                  │ no (no change)               │
                  ▼                              │
        ┌───────────────────┐   no               │
        │  end of epoch?    │────────────────────┤
        └─────────┬─────────┘                    │
                  ▼ yes                          │
        ┌───────────────────┐   yes              │
        │ any weight changed│────────────────────┘
        │ in this epoch?    │
        └─────────┬─────────┘
                  ▼ no
               STOP (trained)
~~~

### 8. Multiple-output perceptron
When there are several classes or outputs, use **m output units** Y₁ … Yₘ, all connected to the same inputs. Weight **wᵢⱼ** joins input i to output j; each output has its own bias **bⱼ**.
> [!example] ✏️ Draw this (Diagram 5: multiple-output perceptron)
~~~
        1 ─────(b₁)──────────► ( Y₁ ) ──► y₁
        1 ─────(b₂)──────────► ( Y₂ ) ──► y₂
   x₁ ──┬──(w₁₁)────────────► ( Y₁ )
        └──(w₁₂)────────────► ( Y₂ )
   x₂ ──┬──(w₂₁)────────────► ( Y₁ )
        └──(w₂₂)────────────► ( Y₂ )
   every input feeds every output; each output has its own weights and bias
~~~
**Training algorithm (multiple output):**
**Step 0:** Initialise all wᵢⱼ and bⱼ; set α and θ.
**Step 1:** While the stopping condition is false, for each pair **s : t** (t is now a vector t₁ … tₘ):
**Step 2:** Set xᵢ = sᵢ.
**Step 3:** For each output j: **y_inⱼ = bⱼ + Σᵢ xᵢwᵢⱼ**, **yⱼ = f(y_inⱼ)**.
**Step 4:** For each output j separately: if **yⱼ ≠ tⱼ**, **wᵢⱼ(new) = wᵢⱼ(old) + α tⱼ xᵢ**, **bⱼ(new) = bⱼ(old) + α tⱼ**; otherwise no change for that output.
**Step 5:** Stop when no weight of any output changes during a whole epoch.

Each output unit is in effect an **independent perceptron** that shares the inputs; one output being wrong does not change the others' weights.

### 9. Testing algorithm (single or multiple output)
**Step 0:** Load the final weights from training.
**Step 1:** For each test vector x, set the inputs.
**Step 2:** Compute y_in (or each y_inⱼ) and apply the activation to get y (or each yⱼ).
**Step 3:** Report the output; **no weights are updated** during testing. Accuracy = correctly classified test patterns ÷ all test patterns.

### 10. Worked numerical — perceptron for AND (bipolar), α = 1, θ = 0, w = b = 0

| Epoch | Input (x₁, x₂) | t | y_in | y | Update? | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|---|
| 1 | (1, 1) | 1 | 0 | 0 | yes: +(1, 1), +1 | 1 | 1 | 1 |
| 1 | (1, −1) | −1 | 1 | 1 | yes: +(−1, 1), −1 | 0 | 2 | 0 |
| 1 | (−1, 1) | −1 | 2 | 1 | yes: +(1, −1), −1 | 1 | 1 | −1 |
| 1 | (−1, −1) | −1 | −3 | −1 | no | 1 | 1 | −1 |
| 2 | (1, 1) | 1 | 1 | 1 | no | 1 | 1 | −1 |
| 2 | (1, −1) | −1 | −1 | −1 | no | 1 | 1 | −1 |
| 2 | (−1, 1) | −1 | −1 | −1 | no | 1 | 1 | −1 |
| 2 | (−1, −1) | −1 | −3 | −1 | no | 1 | 1 | −1 |

**Working for epoch 1** (write this):
- (1, 1): y_in = 0 + 0 + 0 = 0 → y = 0 ≠ 1 → w = (0 + 1·1·1, 0 + 1·1·1) = (1, 1), b = 0 + 1 = 1.
- (1, −1): y_in = 1 + 1 − 1 = 1 → y = 1 ≠ −1 → w = (1 − 1, 1 + 1) = (0, 2), b = 1 − 1 = 0.
- (−1, 1): y_in = 0 + 0 + 2 = 2 → y = 1 ≠ −1 → w = (0 + 1, 2 − 1) = (1, 1), b = 0 − 1 = −1.
- (−1, −1): y_in = −1 − 1 − 1 = −3 → y = −1 = t → no change.

> [!success] Answer
> No change in epoch 2 ⇒ converged: **w₁ = 1, w₂ = 1, b = −1**. Decision line **x₁ + x₂ − 1 = 0** (x₂ = −x₁ + 1); only (1, 1) is on the positive side.

> [!example] ✏️ Draw this (Diagram 6: final AND decision line and weight vector)
~~~
                     x₂
   ○ (−1,+1)         × (0,1)           ● (+1,+1)
                     │        ╲             ↗ w = (1, 1)
─────────────────────┼─────────────────×──────────► x₁
                     │                (1,0)     ╲
   ○ (−1,−1)         │                 ○ (+1,−1)         ╲
                        line x₁ + x₂ − 1 = 0; w points to the +1 side
~~~
Label the line, the two crossing points (0, 1) and (1, 0), the four patterns, and the weight vector w = (1, 1) at right angles to the line.

(For comparison: with **binary inputs** (0/1), bipolar targets, α = 1 and θ = 0.2, the same algorithm needs **10 epochs** and ends at w = (2, 3), b = −4 — bipolar inputs converge much faster because zero inputs never change their weights.)

### 11. Worked numerical — multiple output (Y₁ = AND, Y₂ = OR), bipolar, α = 1, θ = 0
Targets (t₁, t₂): (1, 1) → (1, 1); (1, −1) → (−1, 1); (−1, 1) → (−1, 1); (−1, −1) → (−1, −1). All weights start at 0.

| Ep | (x₁, x₂) | (t₁, t₂) | (y_in₁, y_in₂) | (y₁, y₂) | Update Y₁? | Update Y₂? | (w₁₁, w₂₁, b₁) | (w₁₂, w₂₂, b₂) |
|---|---|---|---|---|---|---|---|---|
| 1 | (1, 1) | (1, 1) | (0, 0) | (0, 0) | yes | yes | (1, 1, 1) | (1, 1, 1) |
| 1 | (1, −1) | (−1, 1) | (1, 1) | (1, 1) | yes | no | (0, 2, 0) | (1, 1, 1) |
| 1 | (−1, 1) | (−1, 1) | (2, 1) | (1, 1) | yes | no | (1, 1, −1) | (1, 1, 1) |
| 1 | (−1, −1) | (−1, −1) | (−3, −1) | (−1, −1) | no | no | (1, 1, −1) | (1, 1, 1) |
| 2 | (1, 1) | (1, 1) | (1, 3) | (1, 1) | no | no | (1, 1, −1) | (1, 1, 1) |
| 2 | (1, −1) | (−1, 1) | (−1, 1) | (−1, 1) | no | no | (1, 1, −1) | (1, 1, 1) |
| 2 | (−1, 1) | (−1, 1) | (−1, 1) | (−1, 1) | no | no | (1, 1, −1) | (1, 1, 1) |
| 2 | (−1, −1) | (−1, −1) | (−3, −1) | (−1, −1) | no | no | (1, 1, −1) | (1, 1, 1) |

> [!success] Answer
> Converged after epoch 2: **Y₁ (AND): w₁₁ = 1, w₂₁ = 1, b₁ = −1**; **Y₂ (OR): w₁₂ = 1, w₂₂ = 1, b₂ = 1**. Y₁ follows exactly the single-output AND run, which shows each output is trained independently.

### 12. Perceptron convergence theorem and linear separability
**Linearly separable:** two classes are linearly separable if a straight line (a plane or hyperplane in more dimensions) puts all of one class on one side and all of the other class on the other side.

**Theorem (Rosenblatt, 1962):** if the training patterns of two classes are **linearly separable**, the perceptron learning rule finds weights that classify all of them correctly in a **finite number of weight updates**, from any starting weights.

**Why (idea of the proof, 3 lines):** let w* be a perfect separating weight vector. Each correction increases w·w* by at least a fixed positive amount, so it grows at least linearly with the number of updates k; meanwhile |w|² grows at most linearly with k. Since the cosine of the angle between w and w* cannot exceed 1, k cannot grow without limit.

**If not separable:** the theorem does not apply — on **XOR** the weights keep changing every epoch and training never stops (checked over 6 epochs: there are corrections every epoch). Use a hidden layer instead.

**XOR trace (bipolar, α = 1, θ = 0, w = b = 0), epoch 1:**

| (x₁, x₂) | t | y_in | y | Update? | (w₁, w₂, b) |
|---|---|---|---|---|---|
| (1, 1) | −1 | 0 | 0 | yes | (−1, −1, −1) |
| (1, −1) | 1 | −1 | −1 | yes | (0, −2, 0) |
| (−1, 1) | 1 | −2 | −1 | yes | (−1, −1, 1) |
| (−1, −1) | −1 | 3 | 1 | yes | (0, 0, 0) |

All four patterns are wrong and the weights end the epoch exactly where they started, so epoch 2 repeats epoch 1, and so on for ever (4 corrections in each of the 6 epochs checked).

> [!example] ✏️ Draw this (Diagram 7: on XOR the perceptron's weights go round in a circle)
~~~
 pattern : target →
 start           (1,1):−1        (1,−1):+1       (−1,1):+1       (−1,−1):−1
┌───────────┐   ┌───────────┐   ┌───────────┐   ┌───────────┐   ┌───────────┐
│ w₁ = 0    │   │ w₁ = −1   │   │ w₁ = 0    │   │ w₁ = −1   │   │ w₁ = 0    │
│ w₂ = 0    │──►│ w₂ = −1   │──►│ w₂ = −2   │──►│ w₂ = −1   │──►│ w₂ = 0    │
│ b  = 0    │   │ b  = −1   │   │ b  = 0    │   │ b  = 1    │   │ b  = 0    │
└───────────┘   └───────────┘   └───────────┘   └───────────┘   └───────────┘
      ▲                                                               │
      └───────────────────────────────────────────────────────────────┘
                    same as the start: epoch 2 repeats epoch 1
~~~
Label the last box "back to (0, 0, 0)" and the return arrow "never converges".

### 13. Characteristics of the perceptron
1. **Supervised**, single layer of adjustable weights plus bias.
2. **Error-driven:** updates only on misclassification.
3. **Learning rate α** controls step size.
4. **Undecided band θ** in the activation.
5. **Several epochs** until a full epoch has no change.
6. **Guaranteed convergence** for linearly separable data.
7. **Multi-output** = independent perceptrons sharing inputs.

### 14. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Learns from errors; converges if a solution exists | Only linearly separable problems (no XOR) |
| Simple, fast updates | Never stops on non-separable data |
| Works with binary or bipolar data | Uses only right/wrong, not the size of the error |
| Extends naturally to many outputs | Final line depends on the order of patterns and start weights; not the "best" line |
| Online: can learn one pattern at a time | Sensitive to noisy, overlapping classes |

**Applications:** simple pattern classification (printed characters on a grid), linearly separable logic functions, spam-style yes/no decisions on simple features, and as the building block of multilayer networks.

### 15. Comparison: Hebb net vs perceptron (always include)

| Basis | Hebb net | Perceptron |
|---|---|---|
| When weights change | Every pattern | **Only on error** |
| Update | Δw = x·t | Δw = α·t·x |
| Learning rate | None | α |
| Epochs | One | Until no change |
| Activation | Bipolar step | Step with undecided band θ |
| Guarantee | None | Converges if linearly separable |

### 16. Conclusion
- The perceptron is a single-layer supervised network that updates weights by wᵢ += α t xᵢ, b += α t, only when its output is wrong, and stops when a full epoch has no change.
- The multiple-output model trains one set of weights per output, each independently; testing uses the final weights with no updates.
- Bipolar AND (α = 1, θ = 0) converges in 2 epochs to **w = (1, 1), b = −1**.
- The convergence theorem guarantees success for linearly separable data, but XOR is never learned — a limitation that leads to Adaline's error measure and to multilayer networks.

---

## Part C — The 7-mark answer (about 3.5-4 pages)

**Likely 7-mark question:** "Detail the architecture and convergence theorem of the Single-Layer Perceptron. Formulate the Perceptron weight update algorithm for linearly separable patterns and show how decision boundaries are formed in 2D space." [Pre-University 21-11-2026, Q5(b)]

*Page plan: Page 1: introduction, definition, Diagram 1 (architecture), activation with Diagram 2 (band graph) · Page 2: weight update algorithm, convergence theorem with proof sketch · Page 3: decision boundary in 2-D, worked AND example with the line after each update, Diagram 3 · Page 3½–4: advantages/limitations, comparison, conclusion.*

### 1. Introduction
The perceptron (Rosenblatt, 1958) was the first network that learns its weights from labelled examples by correcting its errors. It extends the McCulloch-Pitts neuron with adjustable weights and a bias, and it updates only when it makes a mistake. For linearly separable data it is guaranteed to stop at a correct solution.

### 2. Definition
> [!note] Definition
> A **single-layer perceptron** has one layer of adjustable weights connecting the inputs (plus a bias) to threshold output units. It computes y = f(b + Σ xᵢwᵢ) and updates **only when the output is wrong**: **wᵢ(new) = wᵢ(old) + α t xᵢ**, **b(new) = b(old) + α t** (α = learning rate, written η in some books).

### 3. Architecture
> [!example] ✏️ Draw this (Diagram 1)
~~~
  SENSORY (S) UNITS     ASSOCIATION (A) UNITS        RESPONSE (R) UNIT
   x₁ ──┐
   x₂ ──┼──(fixed)──►  feature detectors  ──(w, trainable)──► [ Σ + b ] ──► step ──► y
   xₙ ──┘                                        1 ──(b)──┘
~~~
- **Sensory units** receive the input pattern (a "retina").
- **Association units** extract features through fixed, random connections.
- **Response unit** forms y_in = b + Σ xᵢwᵢ and applies the step activation; only these weights learn.

**Activation with threshold θ:** y = 1 if y_in > θ; 0 if −θ ≤ y_in ≤ θ (undecided band); −1 if y_in < −θ. An output of 0 never equals a bipolar target, so a pattern inside the band is treated as wrong and forces an update; this pushes every pattern clearly to one side.

> [!example] ✏️ Draw this (Diagram 2: activation with the undecided band)
~~~
   y
  +1 ┤                  ●━━━━━━━━━━  y = 1 (y_in > θ)
     │                  ┃
   0 ┤        ━━━━━━━━━━━   y = 0: undecided band (−θ ≤ y_in ≤ θ)
     │        ┃
  −1 ┤━━━━━━━━●             y = −1 (y_in < −θ)
     └────────┼────┼────┼──────► y_in
             −θ    0    θ
~~~

### 4. Weight update algorithm
- **Step 0:** initialise weights and bias (0 or small), set α (0 < α ≤ 1) and θ.
- **Step 1:** while the stopping condition is false, for each training pair s : t do Steps 2–4.
- **Step 2:** set xᵢ = sᵢ; compute y_in = b + Σ xᵢwᵢ and y = f(y_in).
- **Step 3:** if y ≠ t: wᵢ(new) = wᵢ(old) + α t xᵢ, b(new) = b(old) + α t. If y = t: no change.
- **Step 4:** stop when a whole epoch produces no weight change.

### 5. Perceptron convergence theorem
**Statement (Rosenblatt, 1962):** if the training patterns of two classes are **linearly separable**, the perceptron rule finds weights that classify all of them correctly in a **finite number of updates**, from any starting weights.

**Proof sketch.** Let w* be a unit-length separating vector with margin γ (t(w*·x) ≥ γ for every pattern), and let every ‖x‖ ≤ R.

| Step of the proof | Result after k updates |
|---|---|
| Each update raises w·w* by at least αγ | w·w* ≥ kαγ (grows like k) |
| Each update raises ‖w‖² by at most α²R² | ‖w‖ ≤ √k αR (grows like √k) |
| Cauchy-Schwarz: w·w* ≤ ‖w‖ | kαγ ≤ √k αR |
| Conclusion | **k ≤ (R/γ)²**, finite |

A wider margin means fewer updates. If the data are not separable (XOR), the weights keep changing forever.

### 6. How the decision boundary forms in 2-D
The boundary is the line **b + w₁x₁ + w₂x₂ = 0**, i.e. x₂ = −(w₁/w₂)x₁ − b/w₂. The weight vector (w₁, w₂) is perpendicular to the line and points to the +1 side; the bias shifts the line away from the origin. Every correction rotates or shifts the line towards the misclassified point.

**Worked example: bipolar AND, α = 1, θ = 0, w = b = 0.**

| Epoch | (x₁, x₂) | t | y_in | y | Update | (w₁, w₂, b) | Boundary after this step |
|---|---|---|---|---|---|---|---|
| 1 | (1, 1) | 1 | 0 | 0 | +(1, 1), +1 | (1, 1, 1) | x₁ + x₂ + 1 = 0 |
| 1 | (1, −1) | −1 | 1 | 1 | +(−1, 1), −1 | (0, 2, 0) | x₂ = 0 |
| 1 | (−1, 1) | −1 | 2 | 1 | +(1, −1), −1 | (1, 1, −1) | x₁ + x₂ − 1 = 0 |
| 1 | (−1, −1) | −1 | −3 | −1 | none | (1, 1, −1) | unchanged |
| 2 | all four | | 1, −1, −1, −3 | all correct | none | (1, 1, −1) | converged |

Sample substitution: for (1, −1) in epoch 1, y_in = 1 + 1(1) + 1(−1) = 1 → y = 1 ≠ −1, so w = (1 − 1, 1 + 1) = (0, 2) and b = 1 − 1 = 0.

> [!success] Answer
> Converged after 2 epochs: **w₁ = 1, w₂ = 1, b = −1**; boundary **x₁ + x₂ − 1 = 0** (x₂ = −x₁ + 1).

> [!example] ✏️ Draw this (Diagram 3: the line moving)
~~~
   x₂            ③ final: x₁ + x₂ = 1
  +1 ┤ (−1,+1) −   ╲      (+1,+1) +
     │               ╲
   0 ┼ ─ ─ ─ ─ ─ ─ ─ ─╲─ ─ ─ ─ ─ ─   ② after pattern 2: x₂ = 0
     │                  ╲
  −1 ┤ (−1,−1) −          ╲ (+1,−1) −
     └────────────────────────────── x₁
   ① after pattern 1: x₁ + x₂ = −1 (bottom-left corner)
~~~
Check: (1, 1) is perpendicular to the line's direction (1, −1), since 1·1 + 1·(−1) = 0, and points towards (+1, +1).

### 7. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Learns from errors; converges if a solution exists | Only linearly separable problems (no XOR) |
| Simple, fast, online updates | Never stops on non-separable data |
| Works with binary or bipolar data | Uses only right/wrong, not the size of the error |
| Extends to many outputs | Final line depends on pattern order and start weights |

### 8. Conclusion
The perceptron updates its weights by α t x only on errors, and the convergence theorem guarantees a correct line in at most (R/γ)² updates for linearly separable data. In 2-D each update moves one line, so the perceptron can never solve XOR, which needs hidden layers: on XOR its weights return to their starting values after every epoch.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker: **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) State the perceptron learning rule.
**Statement.** The **perceptron learning rule** updates the weights only when the output y differs from the target t: **wᵢ(new) = wᵢ(old) + α t xᵢ** and **b(new) = b(old) + α t**; if y = t, the weights are unchanged. α (0 < α ≤ 1) is the learning rate.

**Explanation.** The rule is error-driven. When the perceptron says +1 for a −1 pattern, adding α t x = −αx moves the weight vector away from that pattern; when it says −1 (or 0) for a +1 pattern, adding +αx moves it towards the pattern. Either way the decision line shifts so that the misclassified point moves towards its correct side. Training repeats over epochs until one full epoch gives no change.

~~~
   x ──► [ y_in = b + Σxᵢwᵢ ] ──► step ──► y
                                          │ compare with t
            w += α t x ; b += α t  ◄── only if y ≠ t
~~~

**Key points.**
- Updates **only on mistakes**; correct patterns leave the weights alone.
- The size of the error is not used, only whether the output is wrong.
- Converges in finite steps if the data are linearly separable.
- Activation: step with an undecided band θ.

**Example.** w = b = 0, α = 1, pattern (1, 1), t = 1: y_in = 0 → y = 0 ≠ 1, so w = (1, 1), b = 1. Next pattern (1, −1), t = −1: y_in = 1 → y = 1 ≠ −1, so w = (0, 2), b = 0.

**Conclusion.** The perceptron rule corrects mistakes by adding α t x to the weights.

### (b) State the perceptron convergence theorem.
**Statement (Rosenblatt, 1962).** If the training patterns of two classes are **linearly separable**, the perceptron learning rule finds a weight vector that classifies all of them correctly in a **finite number of weight updates**, starting from any initial weights.

**Explanation.** Let w* be a perfect separating vector of unit length with margin γ, and let every input satisfy ‖x‖ ≤ R. Each correction increases w·w* by at least a fixed amount, so it grows like the number of updates k, while ‖w‖ grows only like √k. Because w·w* can never exceed ‖w‖, k cannot keep growing: it is bounded by **k ≤ (R/γ)²**.

| Quantity after k updates | Bound |
|---|---|
| w·w* | ≥ kαγ |
| ‖w‖ | ≤ √k αR |
| Number of updates k | ≤ (R/γ)² |

**Key points.**
- The guarantee needs linear separability; it says nothing for XOR.
- A larger margin γ means faster convergence.
- The final line is *a* separating line, not necessarily the best one.
- On non-separable data the weights cycle forever.

**Example.** Bipolar AND is separable, so the perceptron (α = 1, θ = 0) converges in 2 epochs to w = (1, 1), b = −1; on XOR the weights change in every epoch.

**Conclusion.** The theorem guarantees success in finite time whenever a separating line exists.

### (c) How does a multiple-output perceptron differ from a single-output one?
**Definition.** A **single-output perceptron** has one output unit Y with weights wᵢ and bias b. A **multiple-output perceptron** has m output units Y₁ … Yₘ, all connected to the same inputs; weight **wᵢⱼ** joins input i to output j, and each output has its own bias **bⱼ**.

**Explanation.** In the multiple-output model each output computes its own y_inⱼ = bⱼ + Σᵢ xᵢwᵢⱼ and its own yⱼ, and is compared with its own target tⱼ. Only the outputs that are wrong are updated: wᵢⱼ += α tⱼ xᵢ, bⱼ += α tⱼ. So each output is an **independent perceptron** that shares the inputs, and one output being wrong does not change the others. Training stops when no weight of any output changes during an epoch.

~~~
   x₁ ──┬──(w₁₁)──► Y₁ ──► y₁   (own bias b₁)
        └──(w₁₂)──► Y₂ ──► y₂   (own bias b₂)
   x₂ ──┬──(w₂₁)──► Y₁
        └──(w₂₂)──► Y₂
~~~

| Basis | Single output | Multiple output |
|---|---|---|
| Output units | 1 | m |
| Weights | wᵢ | wᵢⱼ (matrix) |
| Target | Scalar t | Vector (t₁ … tₘ) |
| Update | When y ≠ t | Per output, when yⱼ ≠ tⱼ |

**Key points.**
- Used for more than two classes or several functions at once.
- Each output can learn only a linearly separable function.

**Example.** Y₁ = AND and Y₂ = OR with bipolar data (α = 1, θ = 0) converge in 2 epochs to (w₁₁, w₂₁, b₁) = (1, 1, −1) and (w₁₂, w₂₂, b₂) = (1, 1, 1).

**Conclusion.** A multi-output perceptron is several perceptrons sharing one input layer.

### (d) Train a perceptron for bipolar AND (α = 1, θ = 0).
**Given.** (1, 1) → 1; (1, −1) → −1; (−1, 1) → −1; (−1, −1) → −1. Start w = b = 0. Rule: if y ≠ t, w += α t x, b += α t.

| Ep | (x₁, x₂) | t | y_in | y | Update? | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|---|
| 1 | (1, 1) | 1 | 0 | 0 | yes | 1 | 1 | 1 |
| 1 | (1, −1) | −1 | 1 | 1 | yes | 0 | 2 | 0 |
| 1 | (−1, 1) | −1 | 2 | 1 | yes | 1 | 1 | −1 |
| 1 | (−1, −1) | −1 | −3 | −1 | no | 1 | 1 | −1 |
| 2 | all four | | 1, −1, −1, −3 | correct | no | 1 | 1 | −1 |

**Working.** Row 1: y_in = 0 → y = 0 ≠ 1 → w = (0 + 1, 0 + 1) = (1, 1), b = 1. Row 2: y_in = 1 + 1 − 1 = 1 → y = 1 ≠ −1 → w = (1 − 1, 1 + 1) = (0, 2), b = 0. Row 3: y_in = 0 − 0 + 2 = 2 → y = 1 ≠ −1 → w = (1, 1), b = −1. Row 4: y_in = −3 → y = −1 = t, no change.

**Answer.** No change in epoch 2, so the net has converged: **w₁ = 1, w₂ = 1, b = −1**.

**Decision line.** x₁ + x₂ − 1 = 0 (x₂ = −x₁ + 1); only (1, 1) lies on the positive side.

**Key points.** Updates happen only on errors; convergence is guaranteed because AND is linearly separable.

**Conclusion.** The perceptron learns bipolar AND in 2 epochs.

### (e) Explain why a single-layer perceptron cannot solve the XOR logic problem. [Pre-University 21-11-2026, Q1(c)]
**Definition.** Two classes are **linearly separable** if one straight line (a hyperplane in higher dimensions) puts all points of one class on one side and all points of the other class on the other side. A single-layer perceptron can learn only linearly separable problems.

**Explanation.** A perceptron outputs 1 when w₁x₁ + w₂x₂ + b > 0, so its decision boundary is **one straight line**. XOR outputs 1 for (0,1) and (1,0) and 0 for (0,0) and (1,1): the two classes sit on opposite diagonals of the square, so no single line separates them.

~~~
 x₂                      Proof by contradiction:
 1 ┤ (0,1)=1   (1,1)=0   (0,0)→0 : b ≤ 0
 0 ┤ (0,0)=0   (1,0)=1   (1,0)→1 : w₁ + b > 0
   └──────────────── x₁  (0,1)→1 : w₂ + b > 0
                         (1,1)→0 : w₁ + w₂ + b ≤ 0
~~~

Adding the 2nd and 3rd: w₁ + w₂ + 2b > 0, so w₁ + w₂ + b > −b ≥ 0, which contradicts the 4th. No weights exist.

**Key points.**
- One neuron = one line; XOR needs two lines (a band).
- The convergence theorem does not apply: on XOR the weights change every epoch.
- Minsky and Papert (1969) made this famous, leading to the first "AI winter".
- **Fix:** a hidden layer, XOR = (x₁ AND NOT x₂) OR (NOT x₁ AND x₂).

| x₁ x₂ | z₁ = x₁ AND NOT x₂ | z₂ = NOT x₁ AND x₂ | y = z₁ OR z₂ |
|---|---|---|---|
| 0 0 | 0 | 0 | 0 ✓ |
| 0 1 | 0 | 1 | 1 ✓ |
| 1 0 | 1 | 0 | 1 ✓ |
| 1 1 | 0 | 0 | 0 ✓ |

**Conclusion.** XOR is not linearly separable, so it needs at least one hidden layer.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Two architecture diagrams + flowchart + both algorithms + the epoch table with working + the convergence theorem fill 4–5 pages.

## Check your understanding
1. In epoch 1 of §10, the first pattern gives y_in = 0 and y = 0. Why is that treated as an error even though 0 is not "the wrong sign"? *Hint:* look at the undecided band in §5 when θ = 0.
2. The perceptron stopped at w = (1, 1), b = −1, so the pattern (1, 1) has y_in = 1, only just above zero. Why doesn't the perceptron try to push it further from the line, and how would Adaline differ? *Hint:* when does the perceptron rule make any change?
3. With binary inputs the AND perceptron took 10 epochs instead of 2. Which inputs make the difference, and why? *Hint:* what is α·t·xᵢ when xᵢ = 0?

> [!tip] Remember (last-minute)
> - Update only when y ≠ t: **wᵢ += α t xᵢ, b += α t**; stop when a whole epoch has no change.
> - Activation band: 1 if y_in > θ, 0 if −θ ≤ y_in ≤ θ, −1 if y_in < −θ.
> - Multi-output: wᵢⱼ += α tⱼ xᵢ per wrong output; each output is independent.
> - **AND (bipolar, α = 1, θ = 0) → w = (1, 1), b = −1 after 2 epochs.**
> - Convergence theorem: linearly separable ⇒ finite updates; XOR ⇒ never stops.

---
Previous: [[NN-U2-02 Hebb Network with AND and OR]] · Next: [[NN-U2-04 Adaline]] · [[NN-U2 - Quick Revision]]
