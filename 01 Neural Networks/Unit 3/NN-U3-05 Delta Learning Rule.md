---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Delta Learning Rule"
priority: "P1 — very high"
past_paper_count: 3
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit III · Topic 5: Delta Learning Rule (exam-answer format)

*[outside prof's notes]: Zurada ch. 2 (delta learning rule, derivation, example) and ch. 3 (continuous perceptron), Haykin ch. 3 (LMS / Widrow–Hoff), Sivanandam & Deepa ch. 3 (Adaline, delta rule)* · [[NN-U3 - Quick Revision]] · [[NN - Home]]

> [!danger] ⭐ PRIORITY 1: asked in the real GU university paper as a long answer, or in both papers. Study this first and write it at full length.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q6 … and delta learning rule [14]
> - PU Q1(d) Perceptron rule vs delta rule [2]
> - PU Q7(a) Learning-rule comparison [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list.

---

## Part A — Understand it
**Builds on:** [[NN-U3-03 Perceptron Learning Rule]] · [[NN-U2-04 Adaline]]

**The problem.** The perceptron only knows whether its output is right or wrong, because its hard threshold gives an error of 0 or ±2. It cannot tell a nearly-right answer from a badly wrong one, and it never converges on data that no line separates. We want a rule that uses **how wrong** the output is and always makes the error smaller.

**The core idea.** Give the neuron a continuous, differentiable activation (a sigmoid), so its output o can lie anywhere between −1 and +1. Then define a smooth error, **E = ½(d − o)²**, and treat learning as going downhill on E. The slope of E with respect to each weight tells which way is uphill; stepping the opposite way (**gradient descent**) reduces the error.

**How it works inside.** E depends on o, o depends on net, and net depends on each weight. The chain rule multiplies the three links: ∂E/∂o = −(d − o), ∂o/∂net = f′(net), ∂net/∂w = x. So ∂E/∂w = −(d − o) f′(net) x, and stepping against it with step size c gives **Δw = c (d − o) f′(net) x**. The factor δ = (d − o) f′(net) is the learning signal: error times the neuron's sensitivity at its current operating point. For the bipolar sigmoid, f′ = ½(1 − o²), so the slope comes from the output already computed.

**Why it works.** Near the minimum the slope is small, so steps shrink automatically and the weights settle instead of jumping about. With a linear neuron (f′ = 1) the rule becomes the Widrow–Hoff/LMS rule of Adaline, which converges to the least-squares solution even when the classes overlap. And because the derivation is just the chain rule, it extends layer by layer to hidden neurons — that extension is backpropagation.

**Where it breaks.** The f′ factor is also a weakness: when the neuron is saturated (|net| large, o near ±1), f′ is nearly 0, so even a badly wrong output produces a tiny change. The learning rate must be chosen with care — too big oscillates, too small crawls. And a single neuron still draws only one boundary, so XOR remains out of reach.

---

## Part B — 14-mark answer (about 7–8 pages)

> [!tip] Exam focus
> **(a) Asked in the real papers:** GU Q6 "Define Learning. And also explain Hebbian Learning Rule and Delta Learning Rule." [14] · PU Q1(d) "State the difference between Perceptron Learning Rule and Delta Learning Rule." [2] · PU Q7(a) learning-rule comparison [7].
> **(b) Likely 14-mark variants and (c) what to write, in order:**
> 1. *"Derive the delta learning rule for a neuron with a continuous activation function."* → §1, §2, Diagram 1, §4 in full with Diagrams 2–3, §5 (Diagram 4), §6 with Diagram 5, §7, §9, §13.
> 2. *"Define learning. Explain the Hebbian and delta rules."* (GU Q6) → learning half from [[NN-U3-01 Learning and Types of Learning]], Hebbian half from [[NN-U3-02 Hebbian Learning Rule]], then here §2, Diagram 1, §4 steps 1–4 with Diagram 2, Diagram 4, §8 step-1 table, §12 table (≈ 3 pages). Worked full answer: [[GU T-11680 Units III-IV (Q6-Q9)]].
> 3. *"Explain the delta rule and apply it for one step / one cycle to the given data."* → §2, Diagram 1, §4 (formula only), §6 with Diagram 5, §8 in full, the ten-cycle table with Diagram 6, §9.
> 4. *"Compare the perceptron and delta rules"* (or "explain the delta rule and the Widrow–Hoff rule") → §1, §2, §4, Diagram 3, §7, §12 table, §10.

**Likely questions [predicted]:** "Derive the delta learning rule for a single neuron with a continuous activation function." · "Explain the delta rule and apply it for one step / one cycle to the given data." · "Compare the perceptron and delta rules." (The predicted ones are not from a paper.)

**Asked in the real pre-university paper:** "State the difference between Perceptron Learning Rule and Delta Learning Rule." [Pre-University 21-11-2026, Q1(d), 2 marks] · "Compare and contrast different learning rules … Hebbian, Perceptron, Correlation, Delta, and Competitive Learning (Winner-Take-All) with their mathematical weight update formulations and supervisory paradigms." [Pre-University 21-11-2026, Q7(a), 7 marks] · Related (Unit II): "Design and train an Adaline network using the Delta rule (LMS algorithm) to realize the bipolar OR function …" [Pre-University 21-11-2026, Q4(b), 7 marks].

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (continuous neuron with delta learning) |
| 2 | Derivation from the squared error, steps 1–4 · Diagram 2 (chain of dependencies) |
| 3 | Step 5: derivatives of the sigmoids · activation table · Diagram 3 (sigmoid and its slope) |
| 4 | Diagram 4 (error surface, gradient descent) · algorithm · Diagram 5 (flowchart) · LMS special case |
| 5 | Worked numerical: step 1 table and whole-cycle table · error check |
| 6 | Training over ten cycles: table for c = 0.1, 0.5, 1 · Diagram 6 (error vs cycle) · characteristics |
| 7 | Advantages/limitations table · applications |
| 7½–8 | Perceptron vs delta comparison table · conclusion |

### 1. Introduction
- The perceptron rule uses a hard-limiting output, so its error d − o is only 0 or ±2: it cannot tell a nearly-right answer from a badly-wrong one.
- If the neuron instead has a **continuous** activation (e.g. sigmoid), its output can be anywhere between −1 and +1, and the error d − o measures **how far** it is from the target.
- We can then define a smooth **error function** and minimise it by calculus — the method of **gradient descent** (steepest descent).
- This gives the **delta rule** ("delta" refers to the difference d − o). Zurada calls the neuron trained this way the **continuous perceptron**.
- It is the most important single-neuron rule because **backpropagation is the delta rule generalised to multilayer networks**.

### 2. Definition (draw a box around it)
> [!note] Definition
> The **delta learning rule** is a supervised gradient-descent rule that minimises the squared error **E = ½(d − o)²** of a neuron with a continuous, differentiable activation o = f(net), net = wᵀx. Each weight is changed in proportion to the negative gradient of E: **Δw = c (d − o) f′(net) x**. The learning signal is **r = (d − o) f′(net)**, called the **delta (δ)**. Weights may start at any values.

### 3. Diagram 1 — Continuous neuron trained by the delta rule
> [!example] ✏️ Draw this in the exam
> *Label:* inputs, weights, Σ, sigmoid f, output o, teacher d, comparator d − o, the "× f′(net)" box giving δ, the update block.
~~~
   x₁ ──(w₁)──┐
   x₂ ──(w₂)──┼──► [ Σ  net = wᵀx ] ──► [ f (sigmoid) ] ──► o   (continuous, −1 … +1)
    ⋮          │                                           │
   xₙ ──(wₙ)──┘                                           ▼
        ▲                                           ┌────────────┐
        │                                           │   d − o     │◄──── d (teacher)
        │                                           └─────┬──────┘
        │                                                 ▼   × f′(net)
        │        ┌──────────────────────────────┐   ┌────────────────────┐
        └────────│ Δw = c · δ · x                │◄──│ δ = (d − o) f′(net) │
                 └──────────────────────────────┘   └────────────────────┘
~~~
Explain under it: unlike the perceptron, the error is multiplied by the slope f′(net) of the activation at the current point; that product δ scales the input to give the weight change.

### 4. Derivation of the delta rule from the squared error (the main part)
**Given:** one neuron, input x, weights w, net = wᵀx = Σⱼ wⱼxⱼ, output o = f(net), desired output d.

**Step 1 — define the error to be minimised.**
**E = ½ (d − o)²**  (the ½ is only to cancel the 2 when we differentiate).

**Step 2 — find the gradient of E with respect to one weight wⱼ by the chain rule.**
E depends on o, o depends on net, net depends on wⱼ:

**∂E/∂wⱼ = (∂E/∂o) · (∂o/∂net) · (∂net/∂wⱼ)**

- ∂E/∂o = ½ · 2 (d − o) · (−1) = **−(d − o)**
- ∂o/∂net = **f′(net)**
- ∂net/∂wⱼ = ∂(Σₖ wₖxₖ)/∂wⱼ = **xⱼ**

So **∂E/∂wⱼ = −(d − o) f′(net) xⱼ**, or in vector form **∇E = −(d − o) f′(net) x**.

> [!example] ✏️ Draw this — Diagram 2: the chain of dependencies used in the derivation
> *Label:* the four quantities wⱼ, net, o, E and the partial derivative on each arrow.
~~~
   wⱼ ───────────► net ───────────► o ───────────► E = ½(d − o)²
        ∂net/∂wⱼ          ∂o/∂net          ∂E/∂o
         = xⱼ             = f′(net)        = −(d − o)

   ∂E/∂wⱼ = (product of the three links) = −(d − o) · f′(net) · xⱼ
~~~

**Step 3 — move against the gradient (steepest descent).**
The gradient points in the direction where E increases fastest, so to reduce E we step the opposite way, with step size c > 0:

**Δwⱼ = −c · ∂E/∂wⱼ**

**Step 4 — substitute.**
**Δwⱼ = c (d − o) f′(net) xⱼ**  ⇒ **w(new) = w(old) + c (d − o) f′(net) x**

> [!success] Result
> Delta rule: **Δw = c (d − o) f′(net) x = c δ x**, with **δ = (d − o) f′(net)**. It matches Zurada's general rule Δw = c·r·x with r = δ.

**Step 5 — the derivative for the common activations (write this for full marks).**

*Bipolar sigmoid (λ = 1):* o = f(net) = 2/(1 + e^(−net)) − 1
- f′(net) = 2e^(−net)/(1 + e^(−net))²
- Since 1 + o = 2/(1 + e^(−net)) and 1 − o = 2e^(−net)/(1 + e^(−net)), we get (1 − o)(1 + o) = 4e^(−net)/(1 + e^(−net))² = 2 f′(net)
- ⇒ **f′(net) = ½ (1 − o²)** (with steepness λ: f′ = (λ/2)(1 − o²))
- Delta rule becomes **Δw = ½ c (d − o)(1 − o²) x**.

*Unipolar (binary) sigmoid:* o = 1/(1 + e^(−net)) ⇒ **f′(net) = o (1 − o)** ⇒ **Δw = c (d − o) o (1 − o) x**.

Both derivatives are computed from the **output itself**, so no extra exponential is needed — a big practical advantage (also used in backpropagation).

| Activation f(net) | Derivative f′(net) | Delta-rule update Δw | Largest slope |
|---|---|---|---|
| Bipolar sigmoid 2/(1 + e^(−net)) − 1 | ½(1 − o²) | ½ c (d − o)(1 − o²) x | 0.5 at net = 0 |
| Binary sigmoid 1/(1 + e^(−net)) | o(1 − o) | c (d − o) o(1 − o) x | 0.25 at net = 0 |
| Linear, o = net | 1 | c (d − net) x (LMS) | 1 everywhere |
| Hard limiter sgn(net) | 0 (undefined at 0) | cannot be used | none |

> [!example] ✏️ Draw this — Diagram 3: the bipolar sigmoid and its slope
> *Label:* left: o against net (S-curve, o = 0.9051 at net = 3); right: f′ against net (peak 0.5 at net = 0, 0.0904 at net = 3), "saturation".
~~~
   o = f(net)                              f′(net) = ½(1 − o²)
   +1 ┤          ______● o = 0.9051         0.5 ┤      ●  peak 0.5 at net = 0
      │        ╱         at net = 3             │    ╱   ╲
    0 ┼──────●────────── net                    │  ╱       ╲
      │    ╱                                    │╱           ╲___● 0.0904 at net = 3
   −1 ┤___╱                                   0 ┼──────┼──────────┼── net
        −3     0     3                                 0          3
   steep in the middle → big steps          flat at the ends → saturation, tiny steps
~~~

### 5. Diagram 4 — Gradient descent on the error surface
> [!example] ✏️ Draw this in the exam
> *Label:* axes (E, w), the bowl-shaped curve, w(0), w(1), w(2), the minimum w*, "step = −c × slope".
~~~
     E (error)
      │ ╲                                ╱
      │  ╲                              ╱
      │   ╲  ● w(0)  slope ∂E/∂w > 0   ╱
      │    ╲   ╲  step −c·∂E/∂w        ╱
      │     ╲   ● w(1)                ╱
      │      ╲    ╲                  ╱
      │       ╲     ● w(2)          ╱
      │        ╲______●___________╱
      │            minimum E (w*)
      └──────────────────────────────────── w
   each step moves w downhill; step size ∝ c × slope
~~~
- The error E plotted against the weights forms a surface; the delta rule moves the weight vector **downhill along the steepest slope**.
- Near the minimum the slope is small, so the steps become small automatically.
- **c too large** → overshoots and oscillates; **c too small** → very slow.

### 6. Algorithm (training)
1. Choose c > 0, initialise weights (any small values), set E = 0.
2. For each training pair (x, d):
   - net = wᵀx, o = f(net);
   - w ← w + ½ c (d − o)(1 − o²) x  (bipolar sigmoid);
   - E ← E + ½ (d − o)².
3. At the end of the cycle, if **E < Eₘₐₓ** (chosen tolerance), stop; else set E = 0 and start a new cycle.

> [!example] ✏️ Draw this — Diagram 5: flowchart of delta-rule training
> *Label:* initialise (c, Eₘₐₓ, w, E = 0), compute o, δ, update w and E, "all pairs used?", "E < Eₘₐₓ?".
~~~
   START: choose c > 0 and Eₘₐₓ; initialise w; E = 0
                     │
                     ▼
   ┌──► take next pair (x, d)  ◄─────────────────────┐
   │                 │                               │
   │                 ▼                               │
   │    net = wᵀx ;  o = f(net)                      │
   │                 │                               │
   │                 ▼                               │
   │    δ = (d − o) · ½(1 − o²)                      │
   │    w ← w + c · δ · x ;   E ← E + ½(d − o)²      │
   │                 │                               │
   │                 ▼              no               │
   │        all pairs used? ─────────────────────────┘
   │                 │ yes
   │                 ▼
   │   no       E < Eₘₐₓ ?
   └── (E = 0) ──────┤
                     │ yes
                     ▼
                   STOP
~~~

### 7. Special case — Widrow–Hoff (LMS) rule
- If the neuron is **linear**, f(net) = net, then f′ = 1 and o = wᵀx:
- **Δw = c (d − wᵀx) x** — the **Widrow–Hoff** or **Least Mean Square (LMS)** rule.
- This is the rule used to train **Adaline** in Unit II: there the error is taken on y_in before the step function. For bipolar OR with w = b = 0.1, α = 0.1, it gives E = 3.0211 (epoch 1) and 1.9384 (epoch 2), approaching the least-squares solution 0.5, 0.5, 0.5 with minimum E = 1 (see [[NN-U2 - Quick Revision]]).
- So: **delta rule = LMS for a non-linear (differentiable) neuron**; **LMS = delta rule for a linear neuron**.

### 8. Worked numerical (one cycle, same data as the other rule notes)
**Given:** w¹ = [1, −1, 0, 0.5], c = 0.1, bipolar sigmoid (λ = 1). x₁ = [1, −2, 1.5, 0], d₁ = −1 · x₂ = [1, −0.5, −2, −1.5], d₂ = −1 · x₃ = [0, 1, −1, 1.5], d₃ = 1.

**Step 1 in full (this is the "one step" question):**

| Quantity | Calculation | Value |
|---|---|---|
| net | (1)(1) + (−1)(−2) + 0 + 0 | 3 |
| o | 2/(1 + e⁻³) − 1 | 0.9051 |
| d − o | −1 − 0.9051 | −1.9051 |
| f′(net) | ½(1 − 0.9051²) | 0.0904 |
| c(d − o)f′ | 0.1 × (−1.9051) × 0.0904 | −0.0172 |
| Δw | −0.0172 × [1, −2, 1.5, 0] | [−0.0172, 0.0344, −0.0258, 0] |
| New w² | w¹ + Δw | **[0.9828, −0.9656, −0.0258, 0.5]** |

**Whole cycle:**

| Step | Input | d | net | o | E = ½(d − o)² | f′ = ½(1 − o²) | c(d − o)f′ | New w |
|---|---|---|---|---|---|---|---|---|
| 1 | x₁ | −1 | 3 | 0.9051 | 1.8148 | 0.0904 | −0.0172 | [0.9828, −0.9656, −0.0258, 0.5] |
| 2 | x₂ | −1 | 0.7672 | 0.3658 | 0.9328 | 0.4331 | −0.0592 | [0.9236, −0.9360, 0.0925, 0.5887] |
| 3 | x₃ | 1 | −0.1454 | −0.0726 | 0.5752 | 0.4974 | 0.0533 | **[0.9236, −0.8827, 0.0391, 0.6687]** |

> [!success] Answer and check
> One step: **w² = [0.9828, −0.9656, −0.0258, 0.5]**. One cycle: **w⁴ = [0.9236, −0.8827, 0.0391, 0.6687]**. Check on x₁: before the update net = 3, o = 0.9051, E = 1.8148; after, net = 2.8752, o = 0.8932, E = 1.7921 — the error went **down**, as gradient descent promises. (All values computed and checked with Python.)

Look at step 1: the output was badly wrong (0.9051 vs −1), yet the change was tiny, because the neuron was **saturated** (net = 3, f′ = 0.0904). This is the "flat sigmoid" problem that also slows backpropagation.

**Training over several cycles (same data, computed in Python).** The total error of a cycle is E₁ + E₂ + E₃, each taken before its update; for cycle 1 with c = 0.1 it is 3.3227 (the rounded values in the table above add to 3.3228).

| Cycle | Total E, c = 0.1 | Total E, c = 0.5 | Total E, c = 1 |
|---|---|---|---|
| 1 | 3.3227 | 3.1622 | 3.0337 |
| 2 | 2.8353 | 1.6443 | 1.2893 |
| 3 | 2.4264 | 0.8309 | 0.0207 |
| 5 | 1.8737 | 0.0590 | 0.0120 |
| 10 | 0.6178 | 0.0218 | 0.0066 |

After 10 cycles the outputs for (x₁, x₂, x₃) are (−0.1706, −0.6061, 0.8196) with c = 0.1 and (−0.9161, −0.9353, 0.9706) with c = 1, against targets (−1, −1, 1). On this data even c = 1 is stable; a much larger c would overshoot the minimum and the error would oscillate.

> [!example] ✏️ Draw this — Diagram 6: total error against cycles
> *Label:* axes (total E, cycle), the two curves (c = 0.1 slow, c = 1 fast), the start value 3.32 and the end values 0.62 and 0.0066.
~~~
   total E
   3.32 ┤ ●○                               ● c = 0.1 : slow, steady fall
        │    ●                             ○ c = 1   : fast fall
   2.43 ┤       ●
        │ ○        ●  ●
   1.29 ┤  (cycle 2)     ●  ●
        │                      ●
   0.62 ┤                         ●  cycle 10
   0.02 ┤      ○  ○  ○  ○  ○  ○  ○
        └──┬──┬──┬──┬──┬──┬──┬──┬──┬──┬── cycle
           1  2  3  4  5  6  7  8  9  10
~~~

### 9. Characteristics / properties
1. **Supervised, error-correcting** — uses d − o, including its size.
2. **Gradient descent** on E = ½(d − o)²; every step reduces E for a small enough c.
3. **Needs a differentiable activation** (sigmoid, tanh, linear); not usable with a hard step.
4. **Updates on every pattern**, even when the sign is right, until the output is close to the target.
5. **Converges to a minimum** of E (for a single linear neuron, the least-squares solution), not just to "a" separating line.
6. **Learning rate c** controls speed vs stability.

### 10. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Uses the size of the error — finer than the perceptron | Needs differentiable activation |
| Minimises squared error; gives a best-fit solution even for non-separable data | Slow when the neuron saturates (f′ ≈ 0) |
| Works for continuous outputs (regression) | Choice of c is critical (too big → oscillation) |
| Derivative computed from the output itself | Single neuron still can't solve XOR |
| Extends directly to multilayer nets (backpropagation) | For non-linear f, may stop at a local minimum |

### 11. Applications
- **Adaline / LMS adaptive filters:** noise and echo cancellation, channel equalisation (Widrow–Hoff).
- **Continuous-output prediction** with a single neuron.
- **Output layer of backpropagation networks** — δₖ = (t − y) f′(y_in) is exactly the delta rule.
- **Linear regression** by iterative least squares.

### 12. Comparison: perceptron rule vs delta rule (always include)

| Basis | Perceptron rule | Delta rule |
|---|---|---|
| Formula | Δw = c(d − o)x | Δw = c(d − o)f′(net)x |
| Activation | Hard limiter (sgn) | Continuous, differentiable (sigmoid) |
| Error used | Only right/wrong (0 or ±2) | Actual size of d − o |
| Basis | Error correction | Gradient descent on E = ½(d − o)² |
| Updates when sign is correct? | No | Yes (until o ≈ d) |
| Non-separable data | Never converges | Converges to minimum-error weights |
| Extends to hidden layers | No | Yes — backpropagation |

### 13. Conclusion
- The delta rule minimises the squared error of a continuous neuron by gradient descent, giving Δw = c(d − o)f′(net)x.
- Its derivation is a three-link chain rule (E → o → net → w); for the bipolar sigmoid f′ = ½(1 − o²), for the binary sigmoid f′ = o(1 − o).
- With a linear neuron it reduces to the Widrow–Hoff (LMS) rule of Adaline; applied layer by layer it becomes backpropagation, the subject of the next topics.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "Derive the delta learning rule for a single neuron with a continuous activation function and apply it for one step to the given data." [predicted]
(The real paper's Q7(a) [Pre-University 21-11-2026, Q7(a)] asks for the delta rule inside a comparison of five rules; C2, C4 and C7 below are the delta part of that answer.)

*Page plan: Page 1: introduction, definition, Diagram 1 · Page 2: derivation in four steps with Diagram 2 (chain), derivative table · Page 3: Diagram 3 (error surface), one-step numerical · Page 3½–4: comparison table, advantages/limitations, conclusion.*

### C1. Introduction
The perceptron rule only knows whether its output is right or wrong, because its hard threshold makes the error 0 or ±2. If the neuron is given a **continuous, differentiable** activation such as the sigmoid, its output can lie anywhere between −1 and +1, and the error d − o tells **how far** it is from the target. The delta rule uses this size of the error and reduces the squared error by **gradient descent**. It is the single-neuron form of backpropagation.

### C2. Definition
> [!note] Definition
> The **delta learning rule** is a supervised rule that changes the weights of a neuron with a continuous activation o = f(net), net = wᵀx, by gradient descent on the squared error **E = ½(d − o)²**: **Δw = c (d − o) f′(net) x**. The factor **δ = (d − o) f′(net)** is the learning signal and c (0 < c ≤ 1) is the learning constant.

### C3. Diagram 1: neuron trained by the delta rule
> [!example] ✏️ Draw this
~~~
   x₁ ──w₁──┐
   x₂ ──w₂──┼──► [ Σ  net = wᵀx ] ──► [ f (sigmoid) ] ──► o
   xₙ ──wₙ──┘                                          │
        ▲                                              ▼
        │                          d ──► (d − o) × f′(net) = δ
        └────────── Δw = c · δ · x ◄───────────────────┘
~~~
The error is multiplied by the slope f′(net) of the activation at the current point; that product δ, times the input, gives the weight change.

### C4. Derivation of the rule
**Step 1: error to be minimised.** E = ½(d − o)². The ½ only cancels the 2 that appears on differentiating.

**Step 2: gradient by the chain rule.** E depends on o, o on net, and net on each weight wⱼ:
∂E/∂wⱼ = (∂E/∂o)(∂o/∂net)(∂net/∂wⱼ) = [−(d − o)] · f′(net) · xⱼ

**Step 3: steepest descent.** The gradient points in the direction in which E rises fastest, so we step the opposite way: Δwⱼ = −c ∂E/∂wⱼ.

**Step 4: substitute.** **Δwⱼ = c (d − o) f′(net) xⱼ**, i.e. **w(new) = w(old) + c δ x**.

**Derivative of the usual activations (write this table):**

| Activation | o = f(net) | f′(net) | Delta rule becomes |
|---|---|---|---|
| Bipolar sigmoid | 2/(1 + e^(−net)) − 1 | ½(1 − o²) | Δw = ½c(d − o)(1 − o²)x |
| Binary sigmoid | 1/(1 + e^(−net)) | o(1 − o) | Δw = c(d − o)o(1 − o)x |
| Linear | net | 1 | Δw = c(d − net)x (Widrow–Hoff LMS, used in Adaline) |

The slope is computed from the output already found, so no extra exponential is needed.

> [!example] ✏️ Draw this (Diagram 2: chain of dependencies)
> *Label:* wⱼ → net → o → E with xⱼ, f′(net), −(d − o) on the arrows.
~~~
   wⱼ ──(xⱼ)──► net ──(f′(net))──► o ──(−(d − o))──► E = ½(d − o)²
   ∂E/∂wⱼ = −(d − o) f′(net) xⱼ   ⇒   Δwⱼ = c (d − o) f′(net) xⱼ
~~~

### C5. Diagram 3: gradient descent on the error surface
> [!example] ✏️ Draw this
~~~
   E │╲                              ╱
     │ ╲  ● w(0)   slope > 0        ╱
     │  ╲   ╲  step −c·∂E/∂w       ╱
     │   ╲   ● w(1)               ╱
     │    ╲     ● w(2)           ╱
     │     ╲________●___________╱
     │            minimum E
     └──────────────────────────────── w
~~~
Every step moves w downhill. Near the minimum the slope is small, so the steps shrink by themselves. If c is too large the weights overshoot and oscillate; if c is too small training crawls.

### C6. Worked numerical (one step)
**Given:** w¹ = [1, −1, 0, 0.5], x₁ = [1, −2, 1.5, 0], d₁ = −1, c = 0.1, bipolar sigmoid (λ = 1).
**Formulas:** net = wᵀx, o = 2/(1 + e^(−net)) − 1, f′ = ½(1 − o²), Δw = c(d − o)f′x.

| Quantity | Calculation | Value |
|---|---|---|
| net | (1)(1) + (−1)(−2) + (0)(1.5) + (0.5)(0) | 3 |
| o | 2/(1 + e⁻³) − 1 | 0.9051 |
| d − o | −1 − 0.9051 | −1.9051 |
| f′(net) | ½(1 − 0.9051²) | 0.0904 |
| c(d − o)f′ | 0.1 × (−1.9051) × 0.0904 | −0.0172 |
| Δw | −0.0172 × [1, −2, 1.5, 0] | [−0.0172, 0.0344, −0.0258, 0] |
| New w² | w¹ + Δw | **[0.9828, −0.9656, −0.0258, 0.5]** |

**Check:** with w² the same input gives net = 2.8752, o = 0.8932, and E = ½(d − o)² falls from 1.8148 to 1.7921: the error went down, as gradient descent promises. The change is small even though the output was badly wrong, because the neuron is saturated (f′ = 0.0904).

### C7. Comparison: perceptron rule vs delta rule

| Basis | Perceptron rule | Delta rule |
|---|---|---|
| Formula | Δw = c(d − o)x | Δw = c(d − o)f′(net)x |
| Activation | Hard limiter (sgn) | Continuous, differentiable |
| Error used | Right or wrong only (0 or ±2) | Actual size of d − o |
| Updates when the sign is right? | No | Yes, until o ≈ d |
| Non-separable data | Never settles | Settles at minimum squared error |

### C8. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Uses the size of the error, so corrections are graded | Needs a differentiable activation |
| Minimises squared error; best fit even for overlapping classes | Very slow when the neuron saturates (f′ ≈ 0) |
| Works for continuous outputs | Choice of c is critical |
| Extends to hidden layers (backpropagation) | One neuron still cannot solve XOR |

### C9. Conclusion
The delta rule follows from a three-link chain rule on E = ½(d − o)² and gives Δw = c(d − o)f′(net)x. With a linear neuron it becomes the Widrow–Hoff (LMS) rule of Adaline, and applied layer by layer it becomes backpropagation.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker (about 200–250 words, one page): **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) What is the delta learning rule?
**Definition.** The **delta rule** is a supervised learning rule for a neuron with a continuous, differentiable activation. It changes the weights by gradient descent on the squared error E = ½(d − o)²: **Δw = c (d − o) f′(net) x**.

**Explanation.** The name comes from the learning signal **δ = (d − o) f′(net)**: the error (how wrong the output is) multiplied by the slope of the activation (how sensitive the neuron is at its present operating point). A large error at a sensitive point gives a large correction; a small error, or a saturated neuron, gives a small one. Because the step is taken against the gradient of E, every small enough step lowers the error.

~~~
   x ──► [ Σ net ] ──► [ sigmoid ] ──► o ──► δ = (d − o)·f′(net) ──► Δw = c·δ·x
                                       ▲
                                       d (teacher)
~~~

**Key points.**
- Supervised: needs the desired output d.
- Needs a differentiable f; for the bipolar sigmoid f′ = ½(1 − o²).
- Updates on every pattern until o is close to d, not only when the output is wrong.
- Extended to hidden layers, it becomes backpropagation.

**Example.** w = [1, −1, 0, 0.5], x = [1, −2, 1.5, 0], d = −1, c = 0.1: net = 3, o = 0.9051, f′ = 0.0904, so c·δ = −0.0172 and the new w = [0.9828, −0.9656, −0.0258, 0.5].

**Conclusion.** The delta rule is gradient descent on squared error for one continuous neuron.

### (b) Derive the delta rule (short form).
**Definition.** The delta rule is obtained by minimising **E = ½(d − o)²** for a neuron with o = f(net), net = wᵀx, by steepest descent.

**Derivation (write the steps).**
1. E depends on o, o on net, net on each weight wⱼ, so by the chain rule:
   ∂E/∂wⱼ = (∂E/∂o)(∂o/∂net)(∂net/∂wⱼ).
2. The three links are ∂E/∂o = −(d − o), ∂o/∂net = f′(net), ∂net/∂wⱼ = xⱼ.
3. So ∂E/∂wⱼ = −(d − o) f′(net) xⱼ.
4. Steepest descent moves against the gradient: Δwⱼ = −c ∂E/∂wⱼ.
5. Therefore **Δwⱼ = c (d − o) f′(net) xⱼ**.

| Activation | f′(net) | Rule |
|---|---|---|
| Binary sigmoid | o(1 − o) | Δw = c(d − o)o(1 − o)x |
| Bipolar sigmoid | ½(1 − o²) | Δw = ½c(d − o)(1 − o²)x |
| Linear | 1 | Δw = c(d − net)x (LMS) |

**Key points.**
- The ½ in E only cancels the 2 from differentiating the square.
- The minus sign in step 4 makes the step go downhill on the error surface.
- The slope f′ is computed from the output already found, which is cheap.

**Example.** For net = 3 with the bipolar sigmoid, o = 0.9051 and f′ = ½(1 − 0.9051²) = 0.0904: a nearly flat slope, so the step is small.

**Conclusion.** Three chain-rule links and one minus sign give the whole delta rule.

### (c) What is the Widrow–Hoff (LMS) rule?
**Definition.** The **Widrow–Hoff** or **Least Mean Square (LMS)** rule is the delta rule for a **linear** neuron (f(net) = net, so f′ = 1): **Δw = c (d − wᵀx) x**. It minimises the mean squared error between the target and the linear output.

**Explanation.** Widrow and Hoff (1960) used it to train **Adaline**. The error is measured on the net input y_in **before** the step function, so every pattern moves the weights in proportion to how far y_in is from the target. The step function is used only to give the final class at test time. Because the error surface of a linear neuron is a single bowl, LMS converges to the least-squares weights even when the classes overlap.

~~~
   x ──► [ Σ  y_in = wᵀx ] ──► error d − y_in ──► Δw = c(d − y_in)x
                    └──► step function (only for the final output)
~~~

**Key points.**
- Special case of the delta rule with f′ = 1.
- Error is taken before the threshold.
- Converges to the least-squares solution (one minimum).
- Used in adaptive filters (echo and noise cancellation).

**Example.** Adaline for bipolar OR (w = b = 0.1, α = 0.1): the epoch error falls from E = 3.0211 (epoch 1) to 1.9384 (epoch 2), approaching the least-squares weights 0.5, 0.5, 0.5 with minimum E = 1.

**Conclusion.** LMS is the delta rule for a linear neuron, and the delta rule is LMS for a non-linear one.

### (d) State the difference between Perceptron Learning Rule and Delta Learning Rule.
*[Pre-University 21-11-2026, Q1(d), 2 marks · CO2] (exact wording)*

**Definition.** The **perceptron rule** changes the weights only when the thresholded output is wrong: Δw = c(d − o)x with o = sgn(net). The **delta rule** changes the weights in proportion to the size of the error of a continuous output: Δw = c(d − o)f′(net)x, which minimises the squared error by gradient descent.

**Explanation.** The perceptron only knows "right or wrong", so it stops as soon as every pattern is on the correct side of the line, and it never settles if no such line exists. The delta rule knows "how wrong", so it keeps moving the weights towards the position that fits all patterns best in the least-squares sense.

| Basis | Perceptron rule | Delta rule |
|---|---|---|
| Output used | Thresholded o = sgn(net) | Continuous o = f(net) (or y_in in LMS) |
| Error values | 0 or ±2 | Any real number |
| When weights change | Only on a wrong output | On every pattern |
| Goal | Any separating line | Minimum squared error |
| Non-separable data | Never converges | Converges to best fit |

**Key points.**
- Perceptron error is discrete; delta error is graded.
- The delta rule comes from a cost function E = ½(d − o)²; the perceptron rule has none.
- Only the delta rule extends to hidden layers (backpropagation).

**Example.** x = (1, 1), t = 1, w₁ = w₂ = b = 0.1, η = 0.2, so y_in = 0.3. Perceptron: y = 1 = t, **no change**. Delta (LMS): t − y_in = 0.7, Δw₁ = 0.2 × 0.7 × 1 = **0.14**, so w₁ = 0.24.

**Conclusion.** The perceptron rule corrects mistakes; the delta rule minimises the size of the error.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Definition + diagram + 5-step derivation + f′ derivation + error-surface diagram + numerical + comparison table fills 7–8 pages for a 14-marker.

## Check your understanding
1. In step 1 the output was very wrong (0.9051 vs −1) but the change was tiny. Which factor caused this, and what does it imply for initial weights?
   *Hint:* Compute f′ at net = 3.
2. Why is the derivative of the activation not needed in the perceptron rule but essential in the delta rule?
   *Hint:* What would ∂o/∂net be for a hard step?
3. If c were made 10 times larger in the numerical, would the error on x₁ still fall after step 1? What could go wrong in general?
   *Hint:* Think about overshooting the bottom of the error bowl.

> [!tip] Remember (last-minute)
> - E = ½(d − o)² → chain rule → **Δw = c (d − o) f′(net) x**; δ = (d − o)f′(net).
> - Bipolar sigmoid f′ = ½(1 − o²); binary sigmoid f′ = o(1 − o); linear f′ = 1 → LMS/Adaline.
> - One step: net 3, o 0.9051, f′ 0.0904, factor −0.0172 → **[0.9828, −0.9656, −0.0258, 0.5]**.
> - Delta = perceptron + continuous activation + size of error. Extended to hidden layers = backpropagation.

---
Previous: [[NN-U3-04 Correlation Learning Rule]] · Next: [[NN-U3-06 Competitive Learning Rule]] · [[NN-U3 - Quick Revision]]
