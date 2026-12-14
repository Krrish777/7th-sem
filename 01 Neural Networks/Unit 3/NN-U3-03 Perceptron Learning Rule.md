---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Perceptron Learning Rule"
priority: "P2 — high"
past_paper_count: 2
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit III · Topic 3: Perceptron Learning Rule (exam-answer format)

*[outside prof's notes]: Zurada ch. 2 (perceptron learning rule, example) and ch. 3 (single-layer perceptron classifiers), Sivanandam & Deepa ch. 3 (perceptron networks), Haykin ch. 3 (perceptron convergence theorem)* · [[NN-U3 - Quick Revision]] · [[NN - Home]]

> [!warning] PRIORITY 2 — asked in one of the two real papers.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - PU Q1(d) Perceptron rule vs delta rule [2]
> - PU Q7(a) Learning-rule comparison [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list.

---

## Part A — Understand it
**Builds on:** [[NN-U3-01 Learning and Types of Learning]] · [[NN-U3-02 Hebbian Learning Rule]]

**The problem.** The Hebbian rule reinforces whatever the neuron already does, right or wrong. For classification we need a rule that **learns from its mistakes**: compare the answer with the correct one and fix the weights only when they are wrong.

**The core idea.** Rosenblatt's perceptron (1958) is a neuron with a hard threshold: o = sgn(wᵀx), so the output is +1 or −1. Its rule is **Δw = c (d − o) x**, with learning signal r = d − o. If the output is right, d − o = 0 and nothing changes. If it is wrong, d − o is +2 or −2, so the whole input is added to or subtracted from the weights (scaled by 2c). The rule is **supervised** because it needs the target d.

**How it works inside.** Suppose the neuron said +1 but should have said −1. The update w ← w − 2c·x changes the net input for that same x by −2c·‖x‖², which is always negative, so the response to x moves towards −1. The opposite error moves it towards +1. Geometrically, wᵀx = 0 is a straight line (a hyperplane in more dimensions) that splits the input space into a + side and a − side; each correction turns and shifts this line so the misclassified point moves towards the correct side. Sivanandam's form "if y ≠ t, w ← w + α t x" is the same rule with α = 2c.

**Why it works.** The **perceptron convergence theorem** says that if some hyperplane separates the two classes (the data are **linearly separable**), the rule reaches a separating weight vector after a finite number of corrections, from any starting weights. Each correction moves w measurably closer in direction to a true solution, while its length grows only slowly, so the corrections cannot go on for ever.

**Where it breaks.** If no straight line separates the classes — XOR is the classic case — the weights keep cycling and the rule never stops. It also uses only right/wrong, never how wrong, so it cannot tell a near miss from a bad error, and the line it finds is just one that works, not the best one. Continuous neurons (delta rule) and hidden layers (backpropagation) remove these limits.

---

## Part B — 14-mark answer (about 7–8 pages)

**Likely questions [predicted]:** "Explain the perceptron learning rule. Apply it for one cycle to the given data." · "State and explain the perceptron convergence theorem. Why can't a perceptron solve XOR?" · Part of "Explain the various learning rules" (14 marks). (The predicted ones are not from a real GU paper.) · **Asked:** "Compare and contrast different learning rules in neural networks: Hebbian Learning, Perceptron Learning, Correlation Learning, Delta Learning, and Competitive Learning (Winner-Take-All) with their mathematical weight update formulations and supervisory paradigms." [Pre-University 21-11-2026, Q7(a), 7 marks] · "Detail the architecture and convergence theorem of the Single-Layer Perceptron. Formulate the Perceptron weight update algorithm for linearly separable patterns and show how decision boundaries are formed in 2D space." [Pre-University 21-11-2026, Q5(b), 7 marks] · "Explain why a single-layer perceptron cannot solve the XOR logic problem." [Pre-University 21-11-2026, Q1(c), 2 marks] · "State the difference between Perceptron Learning Rule and Delta Learning Rule." [Pre-University 21-11-2026, Q1(d), 2 marks]

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (perceptron with learning block) |
| 2 | The rule: formula, the three cases table, link to Sivanandam's form |
| 3 | Algorithm · Diagram 2 (flowchart) |
| 4 | Worked numerical: one full cycle step by step + table · check of the next cycle |
| 5 | Training to convergence (table) · Diagram 3 (errors per cycle) |
| 6 | Geometric meaning (Diagram 4) · convergence theorem |
| 7 | XOR limitation with proof · Diagram 5 (XOR points) · characteristics |
| 7½–8 | Advantages/limitations · applications · comparison table · conclusion |

### 1. Introduction
- The Hebbian rule strengthens whatever the neuron already does; it never checks whether the answer is right. A classifier needs a rule that **learns from mistakes**.
- **Frank Rosenblatt (1958)** built the **perceptron**, a neuron with adjustable weights and a hard-limiting (step) activation, and gave it a learning rule driven by the error.
- The rule is the first **error-correction** (supervised) rule: it uses the desired output d supplied by a teacher.
- It changes the weights **only when the output is wrong**, so once all training patterns are classified correctly, learning stops by itself.
- It is used for **binary (two-class) classification** of linearly separable patterns.

### 2. Definition (draw a box around it)
> [!note] Definition
> The **perceptron learning rule** updates the weights of a hard-limiting neuron in proportion to the difference between the desired and actual outputs: **Δwᵢ = c (dᵢ − oᵢ) x**, where **oᵢ = sgn(wᵢᵀx)**. The learning signal is **r = dᵢ − oᵢ**. It is **supervised**; weights change **only when the output is wrong**, and the initial weights can be any values.

### 3. Diagram 1 — Perceptron with its learning rule
> [!example] ✏️ Draw this in the exam
~~~
   x₁ ──(w₁)──┐
   x₂ ──(w₂)──┼──► [ Σ  net = wᵀx ] ──► [ sgn ] ──► o (+1 / −1)
    ⋮          │                                     │
   xₙ ──(wₙ)──┘                                     ▼
        ▲                                     ┌────────────┐
        │                                     │  d − o     │◄──── d (teacher)
        │                                     └─────┬──────┘
        │          ┌──────────────────────┐         │ r = d − o
        └──────────│ Δw = c (d − o) x      │◄────────┘
                   └──────────────────────┘◄──── x, c
   (a bias is included as an extra input fixed at 1 or −1 with its own weight)
~~~
Explain under it: the output passes through a hard limiter; the comparator forms d − o; the learning block changes the weights only when d − o ≠ 0.

### 4. The rule — formula and the three cases
**w(new) = w(old) + c (d − o) x**,  o = sgn(wᵀx) = +1 if wᵀx > 0, −1 if wᵀx < 0

| Case | d | o | d − o | Δw | Meaning |
|---|---|---|---|---|---|
| Correct | +1 | +1 | 0 | 0 | No change |
| Correct | −1 | −1 | 0 | 0 | No change |
| Wrong (should be +1) | +1 | −1 | +2 | **+2c·x** | Add x → wᵀx increases |
| Wrong (should be −1) | −1 | +1 | −2 | **−2c·x** | Subtract x → wᵀx decreases |

- **Why adding x helps:** after w ← w + 2c·x, the new net is wᵀx + 2c·‖x‖², which is larger, so the output moves towards +1. Subtracting works the other way.
- **Sivanandam's form (used in Unit II):** if y ≠ t then **wᵢ(new) = wᵢ(old) + α t xᵢ**, b(new) = b(old) + α t; else no change. This is the same rule: when wrong, d − o = 2d, so c(d − o)x = 2c·d·x, i.e. α = 2c.
- **Bias / threshold:** a bias b is treated as a weight on an extra input fixed at 1 (so it is learned like any weight); Sivanandam also uses a small threshold θ with an "undecided" band −θ ≤ y_in ≤ θ giving output 0.

### 5. Algorithm (training)
1. **Initialise** weights and bias (zero or small random) and choose the learning constant c (or α) and θ.
2. For each training pair (x, d):
   - compute **net = wᵀx** (+ b) and **o = sgn(net)**;
   - if **o ≠ d**, update **w ← w + c (d − o) x**; otherwise leave w unchanged.
3. One pass through all pairs = one **cycle / epoch**.
4. **Stop** when a complete epoch produces **no weight change** (all patterns correct), or after a maximum number of epochs.

**Testing:** apply the final weights to a new input and take o = sgn(wᵀx); no learning happens.

> [!example] ✏️ Draw this in the exam — Diagram 2: flowchart of perceptron training
> *Label:* initialise w and c, present (x, d), o = sgn(wᵀx), "o = d?" branch, update, "errors in the cycle?" loop.
~~~
   ┌──────────────────────────────┐
   │ Start: initialise w, b, c     │
   └───────────────┬──────────────┘
                   ▼
   ┌──────────────────────────────┐
   │ Take next training pair (x,d) │◄──────────────────────┐
   └───────────────┬──────────────┘                        │
                   ▼                                       │
   ┌──────────────────────────────┐                        │
   │ net = wᵀx ;  o = sgn(net)    │                        │
   └───────────────┬──────────────┘                        │
                   ▼                                       │
            ┌─────────────┐  yes (correct)                 │
            │   o = d ?   │──────────────┐                 │
            └──────┬──────┘              │                 │
                   ▼ no                  │                 │
   ┌──────────────────────────────┐      │                 │
   │ w = w + c (d − o) x          │      │                 │
   └───────────────┬──────────────┘      │                 │
                   ▼◄────────────────────┘                 │
          ┌──────────────────┐   no                        │
          │ any change in    │─────── (epoch done,         │
          │ this epoch?      │         all correct) ──► STOP
          └────────┬─────────┘                             │
                   ▼ yes                                   │
             next epoch ───────────────────────────────────┘
~~~

### 6. Worked numerical (same data as the other rule notes)
**Given:** w¹ = [1, −1, 0, 0.5], c = 0.1, bipolar sgn activation.
x₁ = [1, −2, 1.5, 0], d₁ = −1 · x₂ = [1, −0.5, −2, −1.5], d₂ = −1 · x₃ = [0, 1, −1, 1.5], d₃ = +1.

**Step 1 — x₁**
- net = (1)(1) + (−1)(−2) + (0)(1.5) + (0.5)(0) = **3** → o = sgn(3) = +1, but d₁ = −1 → **wrong**.
- Δw = 0.1 × (−1 − 1) × x₁ = −0.2 × [1, −2, 1.5, 0] = [−0.2, 0.4, −0.3, 0]
- w² = [1, −1, 0, 0.5] + [−0.2, 0.4, −0.3, 0] = **[0.8, −0.6, −0.3, 0.5]**

**Step 2 — x₂**
- net = (0.8)(1) + (−0.6)(−0.5) + (−0.3)(−2) + (0.5)(−1.5) = 0.8 + 0.3 + 0.6 − 0.75 = **0.95** → o = +1, d₂ = −1 → **wrong**.
- Δw = −0.2 × [1, −0.5, −2, −1.5] = [−0.2, 0.1, 0.4, 0.3]
- w³ = **[0.6, −0.5, 0.1, 0.8]**

**Step 3 — x₃**
- net = (0.6)(0) + (−0.5)(1) + (0.1)(−1) + (0.8)(1.5) = −0.5 − 0.1 + 1.2 = **0.6** → o = +1 = d₃ → **correct, no change**.
- w⁴ = **[0.6, −0.5, 0.1, 0.8]**

| Step | Input | net | o | d | Δw = 0.1(d − o)x | New w |
|---|---|---|---|---|---|---|
| 1 | x₁ | 3 | 1 | −1 | −0.2·x₁ = [−0.2, 0.4, −0.3, 0] | [0.8, −0.6, −0.3, 0.5] |
| 2 | x₂ | 0.95 | 1 | −1 | −0.2·x₂ = [−0.2, 0.1, 0.4, 0.3] | [0.6, −0.5, 0.1, 0.8] |
| 3 | x₃ | 0.6 | 1 | 1 | 0 (correct) | **[0.6, −0.5, 0.1, 0.8]** |

> [!success] Answer and check
> After one cycle **w⁴ = [0.6, −0.5, 0.1, 0.8]**. Is training finished? Check the next cycle: x₁ gives net = 1.75 → o = +1 but d = −1 (**still wrong**); x₂ gives net = −0.55 → o = −1 ✔; x₃ gives 0.6 → +1 ✔. So one more correction is needed — training continues until a full cycle has no error. (Computed and checked with Python.)

**See the correction working:** after step 1, net for x₁ fell from 3 to 3 − 0.2 × ‖x₁‖² = 3 − 0.2 × 7.25 = **1.55**: the rule moved the output towards the target, but one step was not enough.

For a full multi-epoch example with bias (bipolar AND, α = 1, θ = 0 → **w = (1, 1), b = −1 after 2 epochs**), see [[NN-U2 - Quick Revision]].

**Training to convergence (same data, updates made during each cycle, computed in Python).** The check above shows that one cycle is not enough. Continuing the training:

| Cycle | net for x₁, x₂, x₃ (at the time each is shown) | Errors in the cycle | w at the end of the cycle |
|---|---|---|---|
| 1 | 3, 0.95, 0.6 | 2 | [0.6, −0.5, 0.1, 0.8] |
| 2 | 1.75, −0.35, 1.3 | 1 | [0.4, −0.1, −0.2, 0.8] |
| 3 | 0.3, −0.15, 2 | 1 | [0.2, 0.3, −0.5, 0.8] |
| 4 | −1.15, −0.15, 2 | 0 | [0.2, 0.3, −0.5, 0.8] → **stop** |

In cycle 2 the net for x₂ is −0.35, not the −0.55 of the check, because x₁ has already changed w earlier in the same cycle. The final weights classify all three inputs correctly, exactly as the convergence theorem (§8) promises for separable data.

> [!example] ✏️ Draw this — Diagram 3: errors per cycle until convergence
> *Label:* axes (errors, cycle), the bars 2, 1, 1, 0, "stop: a whole cycle without error".
~~~
   errors
     2 ┤ ██
     1 ┤ ██   ██   ██
     0 ┤ ██   ██   ██   ──   ← cycle 4: no error → STOP
       └──┬────┬────┬────┬──── cycle
          1    2    3    4
   final w = [0.2, 0.3, −0.5, 0.8]; weights change only in cycles that have errors
~~~

### 7. Geometric meaning — the decision boundary
> [!example] ✏️ Draw this in the exam — Diagram 4: the decision boundary moves
~~~
          x₂
          │        +  +            wᵀx + b = 0  is a straight line
          │     +    +   class +1  (a plane / hyperplane in n dimensions)
          │  ╲      +
          │    ╲   ◄── the line moves each time a point is misclassified
          │  −   ╲
          │ −   −  ╲    class −1
          │   −      ╲
          └────────────╲──────────── x₁
   wrong +1 point → w = w + 2c·x : line turns/shifts so the point moves to the + side
   wrong −1 point → w = w − 2c·x : line moves the other way
~~~
- The perceptron splits the input space with the **hyperplane wᵀx + b = 0**; points on one side give +1, the other −1.
- Each correction **rotates and shifts** this boundary towards classifying the wrong point correctly.
- Hence the perceptron can only learn problems whose classes can be separated by such a hyperplane — **linearly separable** problems.

### 8. Perceptron convergence theorem
> [!note] Theorem
> If the training patterns of two classes are **linearly separable**, the perceptron learning rule (with any c > 0) finds a weight vector that classifies all of them correctly in a **finite number of updates**. (Rosenblatt; proof in Haykin ch. 3 and Zurada ch. 3.)

- Idea of the proof (one line): each correction increases the projection of w on a true solution w* steadily (linear in the number of steps) while ‖w‖² grows at most linearly, so the angle between w and w* must close within a bounded number of corrections.
- If the classes are **not** separable, the weights keep changing for ever (cycle) — the theorem gives no guarantee.

### 9. Limitation — XOR is not linearly separable (proof)
For a single perceptron to give XOR (binary inputs, output 1 if w₁x₁ + w₂x₂ + b > 0):
- (0, 0) → 0: b ≤ 0 · (1, 0) → 1: w₁ + b > 0 · (0, 1) → 1: w₂ + b > 0 · (1, 1) → 0: w₁ + w₂ + b ≤ 0.
- Adding the middle two: w₁ + w₂ + 2b > 0, so w₁ + w₂ + b > −b ≥ 0, which contradicts the last condition.
> [!example] ✏️ Draw this — Diagram 5: XOR is not linearly separable
> *Label:* the four input points with their XOR outputs (○ = 1, ● = 0), a few trial lines, "every line leaves one point on the wrong side".
~~~
   x₂
    1 ┤  ○ (0,1) → 1                 ● (1,1) → 0
      │            ╲   trial line: (1,1) is on the same side as (0,1) and (1,0) ✘
      │              ╲
    0 ┤  ● (0,0) → 0   ╲              ○ (1,0) → 1
      └───┬─────────────────────────────┬────── x₁
          0                             1
   the two ○ are on one diagonal and the two ● on the other: no straight line separates them
~~~
- So **no** w₁, w₂, b exist; the rule can never converge. Minsky & Papert (1969) used this to show the limits of single-layer perceptrons; the fix is a hidden layer trained by **backpropagation** ([[NN-U3-07 Backpropagation Network Architecture and Algorithm]]).

### 10. Characteristics / properties
1. **Supervised, error-correcting:** needs d; learns only from mistakes.
2. **Discrete output:** works with hard-limiting (sgn / step) activation; the error is only "right/wrong", not how far.
3. **Any initial weights:** convergence does not depend on the starting values (only the number of steps does).
4. **Finite convergence** for linearly separable data; never stops otherwise.
5. **Learning rate c only scales** the solution when starting from zero (the boundary found is the same), so c is less critical than in the delta rule.
6. **Multi-output:** for several outputs, one perceptron per output is trained independently with the same rule.

### 11. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Simple; only additions/subtractions of x | Solves only linearly separable problems (not XOR) |
| Guaranteed convergence when separable | Never converges if data are not separable |
| Stops changing once all patterns are correct | Uses only right/wrong, not the size of the error |
| Any starting weights work | Boundary found is just "a" solution, not the best margin; sensitive to noise |
| Works for binary and bipolar data | Single layer only — cannot train hidden units |

### 12. Applications
- **Linear two-class classification:** e.g. pass/fail decisions from a few features.
- **Logic gates:** AND, OR, NAND, NOR (all linearly separable).
- **Simple character recognition** of well-separated patterns (Rosenblatt's original use).
- **Building block** of multilayer networks and of the multi-output perceptron.

### 13. Comparison table (always include)

| Basis | Hebbian rule | Perceptron rule | Delta rule |
|---|---|---|---|
| Learning signal r | o | d − o | (d − o) f′(net) |
| Δw | c·o·x | c(d − o)x | c(d − o)f′(net)x |
| Type | Unsupervised | Supervised | Supervised |
| Activation | Any | Hard limiter (sgn/step) | Continuous, differentiable |
| Update when correct? | Yes | **No** | Yes (small) |
| Guarantee | None | Converges if linearly separable | Converges to a minimum of squared error |

### 14. Conclusion
- The perceptron rule, Δw = c(d − o)x, is the first supervised error-correction rule: it changes the weights only when the output is wrong.
- It moves the decision hyperplane until every training pattern is on the correct side, and the convergence theorem guarantees success for linearly separable classes.
- It fails for non-separable problems such as XOR; this limitation led to continuous neurons (delta rule) and multilayer networks trained by backpropagation.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "Explain the perceptron learning rule. Apply it for one cycle to w¹ = [1, −1, 0, 0.5] with x₁ = [1, −2, 1.5, 0], d₁ = −1; x₂ = [1, −0.5, −2, −1.5], d₂ = −1; x₃ = [0, 1, −1, 1.5], d₃ = 1 (c = 0.1). State its limitation." [predicted] · Related real questions: [Pre-University 21-11-2026, Q5(b)] (full answer in [[NN-U2-03 Perceptron Network]] Part C) and the perceptron part of Q7(a).

*Page plan: Page 1: introduction, definition, Diagram 1 (perceptron with learning block), the three cases table · Page 2: algorithm, worked numerical with full working · Page 3: result table, boxed answer, check of next cycle, Diagram 2 (moving boundary), convergence theorem · Page 3½–4: XOR limitation, comparison table, conclusion.*

### 1. Introduction
The Hebbian rule strengthens whatever the neuron already does and never checks whether the answer is right. A classifier needs a rule that learns from mistakes. Rosenblatt (1958) gave the perceptron, a neuron with adjustable weights and a hard-limiting activation, an error-driven rule: the first **supervised error-correction** rule. It changes the weights only when the output is wrong, so learning stops by itself once all patterns are correct.

### 2. Definition
> [!note] Definition
> The **perceptron learning rule** updates the weights of a hard-limiting neuron in proportion to the difference between the desired and actual outputs: **Δwᵢ = c (dᵢ − oᵢ) x**, with **oᵢ = sgn(wᵢᵀx)**. The learning signal is **r = dᵢ − oᵢ**. It is supervised, weights change only when the output is wrong, and the initial weights can be anything.

> [!example] ✏️ Draw this (Diagram 1)
~~~
   x₁ ──(w₁)──┐
   x₂ ──(w₂)──┼──► [ Σ net = wᵀx ] ──► [ sgn ] ──► o (+1/−1)
   xₙ ──(wₙ)──┘                                    │
        ▲                                          ▼
        │                                    [ d − o ] ◄── d (teacher)
        └──────── Δw = c (d − o) x ◄───────────────┘
~~~

### 3. The three cases

| Case | d | o | d − o | Δw | Effect |
|---|---|---|---|---|---|
| Correct | ±1 | same as d | 0 | 0 | No change |
| Should be +1 | +1 | −1 | +2 | +2c·x | wᵀx increases |
| Should be −1 | −1 | +1 | −2 | −2c·x | wᵀx decreases |

After w ← w + 2c·x the new net is wᵀx + 2c‖x‖², so the output moves towards +1. Sivanandam's form "if y ≠ t, w += α t x" is the same rule with α = 2c.

### 4. Algorithm
1. Initialise w (and bias) to zero or small values; choose c.
2. For each pair (x, d): net = wᵀx, o = sgn(net); if o ≠ d, w ← w + c(d − o)x.
3. One pass = one cycle; stop when a whole cycle has no change.

### 5. Worked numerical (c = 0.1, sgn activation)
**Step 1 (x₁, d₁ = −1):** net = (1)(1) + (−1)(−2) + (0)(1.5) + (0.5)(0) = **3** → o = +1 ≠ −1 (wrong). Δw = 0.1(−1 − 1)x₁ = −0.2 × [1, −2, 1.5, 0] = [−0.2, 0.4, −0.3, 0] → w² = **[0.8, −0.6, −0.3, 0.5]**.
**Step 2 (x₂, d₂ = −1):** net = 0.8 + 0.3 + 0.6 − 0.75 = **0.95** → o = +1 (wrong). Δw = −0.2 × x₂ = [−0.2, 0.1, 0.4, 0.3] → w³ = **[0.6, −0.5, 0.1, 0.8]**.
**Step 3 (x₃, d₃ = +1):** net = 0 − 0.5 − 0.1 + 1.2 = **0.6** → o = +1 = d (correct) → no change.

| Step | Input | net | o | d | Δw = 0.1(d − o)x | New w |
|---|---|---|---|---|---|---|
| 1 | x₁ | 3 | 1 | −1 | [−0.2, 0.4, −0.3, 0] | [0.8, −0.6, −0.3, 0.5] |
| 2 | x₂ | 0.95 | 1 | −1 | [−0.2, 0.1, 0.4, 0.3] | [0.6, −0.5, 0.1, 0.8] |
| 3 | x₃ | 0.6 | 1 | 1 | 0 | [0.6, −0.5, 0.1, 0.8] |

> [!success] Answer
> After one cycle **w⁴ = [0.6, −0.5, 0.1, 0.8]**.

**Check of the next cycle:** x₁ gives net = 1.75 → o = +1, still wrong; x₂ gives −0.55 → −1 ✓; x₃ gives 0.6 → +1 ✓. So training continues. The correction did work: after step 1 the net for x₁ fell from 3 to 3 − 0.2 × ‖x₁‖² = 3 − 0.2 × 7.25 = 1.55.

### 6. Geometric meaning and convergence
> [!example] ✏️ Draw this (Diagram 2)
~~~
        x₂
        │      +  +        class +1
        │  ╲     +
        │    ╲  ◄── wᵀx + b = 0 moves after each mistake
        │ −    ╲
        │  −  −  ╲    class −1
        └──────────╲──── x₁
~~~
The boundary wᵀx + b = 0 is a hyperplane; each correction rotates or shifts it towards classifying the wrong point correctly. **Convergence theorem (Rosenblatt):** if the classes are linearly separable, the rule finds a separating w in a finite number of updates, from any start; otherwise the weights cycle forever.

### 7. Limitation: XOR
For XOR with binary inputs: (0,0) → 0 needs b ≤ 0; (1,0) → 1 needs w₁ + b > 0; (0,1) → 1 needs w₂ + b > 0; (1,1) → 0 needs w₁ + w₂ + b ≤ 0. Adding the middle two gives w₁ + w₂ + b > −b ≥ 0, a contradiction. So no single perceptron solves XOR; a hidden layer trained by backpropagation is needed.

### 8. Comparison

| Basis | Hebbian | Perceptron | Delta |
|---|---|---|---|
| Learning signal r | o | d − o | (d − o) f′(net) |
| Type | Unsupervised | Supervised | Supervised |
| Activation | Any | Hard limiter | Continuous, differentiable |
| Updates when correct? | Yes | No | Yes (small) |
| Guarantee | None | Converges if separable | Minimum of squared error |

### 9. Conclusion
The perceptron rule Δw = c(d − o)x corrects only mistakes and moves the decision hyperplane until every pattern is on the correct side, with guaranteed convergence for linearly separable data. It fails on XOR, which led to the delta rule and multilayer networks.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker: **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) State the perceptron learning rule.
**Statement.** The **perceptron learning rule** (Rosenblatt, 1958) updates the weights of a hard-limiting neuron in proportion to the difference between the desired and actual outputs: **Δw = c (d − o) x**, where **o = sgn(wᵀx)** and c is the learning constant. The learning signal is **r = d − o**.

**Explanation.** Because o and d are both ±1, d − o is 0 when the output is right and ±2 when it is wrong. So the weights change **only on mistakes**: if the output should be +1, the input vector is added (scaled by 2c), which raises wᵀx; if it should be −1, it is subtracted, which lowers wᵀx. Each correction moves the decision boundary towards classifying the wrong point correctly. Training stops when a whole cycle has no change. Sivanandam writes the same rule as w += α t x when y ≠ t (α = 2c).

| d | o | d − o | Δw |
|---|---|---|---|
| +1 | +1 | 0 | 0 |
| −1 | −1 | 0 | 0 |
| +1 | −1 | +2 | +2c·x |
| −1 | +1 | −2 | −2c·x |

**Key points.**
- Supervised, error-correcting; uses a teacher's d.
- Any initial weights can be used.
- Converges in finite steps if the data are linearly separable.
- Uses only right/wrong, not the size of the error.

**Example.** w = [1, −1, 0, 0.5], x₁ = [1, −2, 1.5, 0], d = −1, c = 0.1: net = 3, o = +1 (wrong), Δw = −0.2x₁, new w = [0.8, −0.6, −0.3, 0.5].

**Conclusion.** The perceptron rule learns only from its mistakes.

### (b) State the perceptron convergence theorem.
**Statement.** If the training patterns of two classes are **linearly separable**, the perceptron learning rule (with any c > 0) finds a weight vector that classifies all of them correctly in a **finite number of updates**, starting from any initial weights (Rosenblatt; proof in Haykin ch. 3, Zurada ch. 3).

**Explanation.** Suppose a perfect solution w* exists. Each correction increases the projection w·w* by at least a fixed amount, so it grows in proportion to the number of corrections k, while the length ‖w‖ grows only like √k. Since the cosine of the angle between w and w* cannot exceed 1, k cannot grow for ever: the corrections must stop after a bounded number, at most (R/γ)², where R is the largest input length and γ the margin.

~~~
  separable:      updates ──► finite ──► STOP (all correct)
  not separable:  updates ──► cycle for ever (e.g. XOR)
~~~

| Condition | What the rule does |
|---|---|
| Linearly separable | Converges in finite steps |
| Not separable (XOR) | Weights keep changing |
| Larger margin γ | Fewer updates |

**Key points.**
- The guarantee depends on separability, not on the starting weights.
- The solution found is *a* separating line, not the best one.
- The theorem says nothing about how good the line is on new data.

**Example.** Bipolar AND is separable, so the perceptron (α = 1, θ = 0) converges in 2 epochs to w = (1, 1), b = −1.

**Conclusion.** The theorem guarantees finite learning for linearly separable classes.

### (c) Explain why a single-layer perceptron cannot solve the XOR logic problem. [Pre-University 21-11-2026, Q1(c)]
**Definition.** Two classes are **linearly separable** if one straight line (a hyperplane in higher dimensions) puts all points of one class on one side and all points of the other on the other side. A single-layer perceptron can learn only linearly separable problems.

**Explanation.** A perceptron outputs 1 when w₁x₁ + w₂x₂ + b > 0, so its boundary is **one straight line**. XOR outputs 1 for (0,1) and (1,0) and 0 for (0,0) and (1,1): the classes lie on opposite diagonals of the square, so no single line separates them.

~~~
 x₂                      Proof by contradiction:
 1 ┤ (0,1)=1   (1,1)=0   (0,0)→0 : b ≤ 0
 0 ┤ (0,0)=0   (1,0)=1   (1,0)→1 : w₁ + b > 0
   └──────────────── x₁  (0,1)→1 : w₂ + b > 0
                         (1,1)→0 : w₁ + w₂ + b ≤ 0
~~~

Adding the 2nd and 3rd: w₁ + w₂ + 2b > 0, so w₁ + w₂ + b > −b ≥ 0, contradicting the 4th. No weights exist.

**Key points.**
- One neuron = one line; XOR needs two lines (a band).
- The convergence theorem does not apply: on XOR the weights change every epoch.
- Minsky and Papert (1969) made this famous.
- **Fix:** a hidden layer, XOR = (x₁ AND NOT x₂) OR (NOT x₁ AND x₂), trained by backpropagation.

| x₁ x₂ | z₁ | z₂ | y = z₁ OR z₂ |
|---|---|---|---|
| 0 0 | 0 | 0 | 0 ✓ |
| 0 1 | 0 | 1 | 1 ✓ |
| 1 0 | 1 | 0 | 1 ✓ |
| 1 1 | 0 | 0 | 0 ✓ |

**Conclusion.** XOR is not linearly separable, so it needs at least one hidden layer.

### (d) State the difference between Perceptron Learning Rule and Delta Learning Rule. [Pre-University 21-11-2026, Q1(d)]
**Definition.** The **perceptron rule** changes the weights only when the thresholded output is wrong: Δw = c(d − o)x with o = sgn(net). The **delta rule** changes the weights in proportion to the error of a continuous output, scaled by the slope: Δw = c(d − o)f′(net)x, which is gradient descent on the squared error E = ½(d − o)².

**Explanation.** The perceptron only knows "right or wrong", so it stops as soon as every pattern is on the correct side. The delta rule knows "how wrong", so it keeps moving the weights towards the position that minimises the squared error over all patterns. With a linear activation the delta rule becomes the Widrow-Hoff LMS rule of Adaline.

Draw the comparison table from §13 (Perceptron and Delta columns: learning signal, Δw, activation, update when correct, guarantee).

~~~
   perceptron:  net ──► sgn ──► o ──► d − o (0 or ±2)
   delta:       net ──► f (smooth) ──► o ──► (d − o)·f′(net) (any real value)
~~~

**Key points.**
- Perceptron needs a hard limiter; delta needs a differentiable f.
- Perceptron converges only if separable; delta settles at a minimum of squared error even if not.
- The delta rule generalises to backpropagation for multilayer networks.

**Example (same data, c = 0.1, x₁ = [1, −2, 1.5, 0], d = −1, net = 3).** Perceptron: Δw = −0.2x₁ → w = [0.8, −0.6, −0.3, 0.5]. Delta (bipolar sigmoid, o = 0.9051, f′ = 0.0904): w = [0.9828, −0.9656, −0.0258, 0.5], a much smaller step.

**Conclusion.** The perceptron rule corrects mistakes; the delta rule minimises the size of the error.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Definition + diagram + case table + algorithm/flowchart + full numerical + geometry + theorem + XOR proof fills 7–8 pages for a 14-marker.

## Check your understanding
1. Why does subtracting 2c·x from w always lower the net input for that same x?
   *Hint:* Compute the change in wᵀx: it involves xᵀx.
2. After one cycle x₁ is still misclassified. Does that contradict the convergence theorem?
   *Hint:* The theorem promises a finite number of steps, not one cycle.
3. What would happen to the perceptron rule if the data contained one mislabelled point that makes the classes non-separable?
   *Hint:* Think about what the rule does on every epoch with a point it can never get right.

> [!tip] Remember (last-minute)
> - **Δw = c (d − o) x**, o = sgn(wᵀx); r = d − o; supervised; changes only on error.
> - Bipolar: d − o ∈ {0, ±2} → Δw = ±2c·x. Sivanandam: w += α t x when y ≠ t (α = 2c).
> - Numerical: nets 3, 0.95, 0.6 → **w = [0.6, −0.5, 0.1, 0.8]**; x₁ still wrong in cycle 2 (net 1.75).
> - Convergence theorem: linearly separable ⇒ finite steps. XOR ⇒ never (four-inequality proof).

---
Previous: [[NN-U3-02 Hebbian Learning Rule]] · Next: [[NN-U3-04 Correlation Learning Rule]] · [[NN-U3 - Quick Revision]]
