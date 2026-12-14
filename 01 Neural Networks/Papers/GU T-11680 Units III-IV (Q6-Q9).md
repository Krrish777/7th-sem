---
type: "paper-solution"
subject: "Neural Networks"
paper_code: "T-11680"
section: "Units III-IV (Q6-Q9)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
  - "past-paper"
  - "gu-paper"
---

# GU T-11680 · Units III-IV: Q6, Q7, Q8, Q9

[[GU T-11680 Solutions]] · [[NN - Home]]

> [!info] How to use this file
> - **Choice:** attempt **one question from Unit III (Q6 or Q7)** and **one from Unit IV (Q8 or Q9)**. Q6, Q7 and Q8 are whole 14-mark questions; Q9 is split into (a) 7 + (b) 7.
> - **Length:** each 14-mark answer fills **7-8 pages** (about 1,700-2,000 words); each 7-mark part fills **3.5-4 pages** (about 850-1,000 words) (about 200-250 handwritten words per page plus the diagrams and tables).
> - Question wording is copied exactly from the paper. Every number was computed and checked in Python; numbers taken from the topic notes are unchanged.
> - Source notes: Q6 [[NN-U3-01 Learning and Types of Learning]], [[NN-U3-02 Hebbian Learning Rule]], [[NN-U3-05 Delta Learning Rule]] · Q7 [[NN-U3-07 Backpropagation Network Architecture and Algorithm]], [[NN-U3-08 Backpropagation Numerical and Learning Factors]] · Q8 [[NN-U4-01 Associative Memory and Its Types]], [[NN-U4-02 Hebb Rule and Outer Product Training]] · Q9(a) [[NN-U4-04 Hetero-associative Memory Network]] · Q9(b) [[NN-U4-03 Auto-associative Memory Network]].

---

## Q6 Learning; Hebbian Learning Rule; Delta Learning Rule (14 marks)

> [!question] Q6 · 14 marks · Unit III (exact wording from the paper)
> Define Learning. And also explain Hebbian Learning Rule and Delta Learning Rule.

*Page plan: Page 1: introduction, definition of learning (boxed), Diagram 1 (supervised learning) · Page 2: unsupervised and reinforcement learning, types table, general learning rule · Page 3: Hebbian rule: postulate, definition, Diagram 2, formula, sign table · Page 4: Hebbian algorithm, worked numericals (discrete and continuous), characteristics · Page 5: delta rule: definition, Diagram 3, derivation · Page 6: Diagram 4 (error surface), LMS special case · Page 7: delta numerical (step and cycle), properties · Page 7½: comparison tables, applications, conclusion.*

### 1. Introduction
An artificial neural network stores everything it "knows" in the values of its weights. A new network has random or zero weights, so it knows nothing; it becomes useful only after the weights are set to suitable values. Setting them by hand is impossible for large networks, so the network sets them itself from data. This process is **learning** (or training), and the formula that says how each weight changes is a **learning rule**. Two of the most important rules are the **Hebbian rule** (the oldest, unsupervised) and the **delta rule** (error-correcting, the basis of backpropagation).

---

### PART A: DEFINITION OF LEARNING

### 2. Definition
> [!note] Definition: Learning
> **Learning** in a neural network is the process by which the free parameters of the network (its **weights** and **biases**) are adapted, through stimulation by the environment in which the network is embedded (the training data), so that the network performs its task better. The type of learning is decided by the way the parameter changes take place. (Haykin)

Three things follow from this definition:
1. The network is **stimulated** by an environment (it receives input patterns).
2. It **changes its free parameters** (weights, biases) as a result.
3. It then **responds in a new, better way** to the environment.

### 3. Diagram 1: learning with a teacher (supervised)
> [!example] Draw this
~~~
                    ┌────────────────┐
   input x ────────►│ NEURAL NETWORK │──────► actual output y
                    │   weights W    │              │
                    └───────▲────────┘              ▼
                            │                 ┌──────────┐
                            │                 │ compare  │◄── desired output d
                            │                 │  d − y   │    (TEACHER)
                            │                 └────┬─────┘
                            └──── error signal ────┘
                       weights changed to reduce the error
~~~

### 4. Types of learning
The weight change needs some information about whether the network is doing well. Depending on **what information is available**, learning is of three types.
- **Supervised (with a teacher):** every input x comes with a desired output d. The network computes y, forms the error d − y and changes the weights to make it smaller. The error tells both the **direction** and the **size** of the correction. Needs labelled data.
- **Unsupervised (without a teacher):** only inputs are given, so there is no error. The network changes its weights from regularities in the inputs: inputs that occur together strengthen their links (Hebbian), or neurons compete and the winner moves towards the input (competitive). It discovers clusters or features by itself; we name them afterwards.
- **Reinforcement (with a critic):** the network is told only **how good** its output was (a reward or penalty), not the correct answer. Outputs that earn reward are made more likely. The reward is often delayed, so learning is slow.


| Basis | Supervised | Unsupervised | Reinforcement |
|---|---|---|---|
| Teacher / target | Desired output d for each input | None | Only a critic (good/bad) |
| Signal used | Error d − y | Input statistics, similarity | Scalar reward / penalty |
| Learns | Input → output mapping | Clusters, features | Actions that maximise reward |
| Rules (Unit III) | Perceptron, correlation, **delta**, backprop | **Hebbian**, competitive | — |
| Example | Digit recognition | Customer grouping | Robot walking |

**General learning rule (Zurada).** All rules have one form: **Δwᵢ = c · r(wᵢ, x, dᵢ) · x**, where c is the learning constant and r is the **learning signal**. Each rule is a different r: Hebbian uses **r = o** (the neuron's own output); delta uses **r = (d − o) f′(net)**. So every weight moves along the direction of its own input; a weight whose input is 0 does not change.

---

### PART B: HEBBIAN LEARNING RULE

### 5. Hebb's postulate and definition
**Hebb (1949):** "When an axon of cell A is near enough to excite cell B and repeatedly or persistently takes part in firing it, some growth process or metabolic change takes place in one or both cells such that A's efficiency, as one of the cells firing B, is increased." In plain words: *cells that fire together, wire together*.

> [!note] Definition: Hebbian learning rule
> Each weight changes in proportion to the product of the input it carries and the neuron's actual output: **Δwᵢⱼ = c · oᵢ · xⱼ**, with **oᵢ = f(wᵢᵀx)**. The learning signal is **r = oᵢ**. No desired output is used, so it is an **unsupervised** rule. Weights start at small random values near zero.

### 6. Diagram 2: neuron trained by the Hebbian rule
> [!example] Draw this
~~~
   x₁ ──(w₁)──┐
   x₂ ──(w₂)──┼──► [ Σ  net = wᵀx ] ──► [ f ] ──► o ──┬──► output
   xₙ ──(wₙ)──┘                                       │ r = o
        ▲                                              ▼
        │          ┌─────────────────────────────────────┐
        └──────────│ Δw = c · o · x  (no teacher, no d)   │◄── x
                   └─────────────────────────────────────┘
~~~

### 7. The rule in formula form
- **wᵢⱼ(new) = wᵢⱼ(old) + c · oᵢ · xⱼ**; vector form **w(t+1) = w(t) + c · f(wᵀx) · x**.
- **Discrete (sgn) activation:** o = ±1, so the change is simply **± c·x**.
- **Continuous (bipolar sigmoid):** o = 2/(1 + e^(−net)) − 1, so the change is a fraction of x.

| Input xⱼ | Output oᵢ | Product | Effect on wᵢⱼ |
|---|---|---|---|
| + | + | + | increases (fire together, wire together) |
| − | − | + | increases |
| + | − | − | decreases |
| − | + | − | decreases |

This is why **bipolar** values are preferred: with binary 0/1 data, a 0 makes the product 0 and nothing is learned.

### 8. Algorithm
1. Initialise weights to small random values; choose c.
2. Present an input x; compute net = wᵀx and o = f(net).
3. Update every weight: **w ← w + c · o · x**.
4. Repeat for every input (one cycle); stop after a fixed number of cycles (there is no error to check).

> [!example] Draw this (Diagram 3: Hebbian training flowchart)
~~~
   START: small random w, choose c
            │
            ▼
   ┌──► present next input x
   │        │
   │        ▼
   │   net = wᵀx ;  o = f(net)
   │        │
   │        ▼
   │   w = w + c · o · x        (no target, no error)
   │        │
   │   cycles done? ── no ──┐
   │        │ yes           │
   └────────┼───────────────┘
          STOP
~~~

### 9. Worked numerical (Zurada, discrete bipolar activation)
**Given:** w¹ = [1, −1, 0, 0.5], c = 1, f = sgn; x₁ = [1, −2, 1.5, 0], x₂ = [1, −0.5, −2, −1.5], x₃ = [0, 1, −1, 1.5]. One cycle.
- **Step 1:** net = (1)(1) + (−1)(−2) + (0)(1.5) + (0.5)(0) = 3 → o = +1 → w² = w¹ + x₁ = [2, −3, 1.5, 0.5].
- **Step 2:** net = 2 + 1.5 − 3 − 0.75 = −0.25 → o = −1 → w³ = w² − x₂ = [1, −2.5, 3.5, 2].
- **Step 3:** net = 0 − 2.5 − 3.5 + 3 = −3 → o = −1 → w⁴ = w³ − x₃ = [1, −3.5, 4.5, 0.5].

| Step | Input | net = wᵀx | o = sgn(net) | New w = w + o·x |
|---|---|---|---|---|
| 1 | x₁ | 3 | +1 | [2, −3, 1.5, 0.5] |
| 2 | x₂ | −0.25 | −1 | [1, −2.5, 3.5, 2] |
| 3 | x₃ | −3 | −1 | **[1, −3.5, 4.5, 0.5]** |

> [!success] Answer
> After one cycle **w⁴ = [1, −3.5, 4.5, 0.5]**. With sgn activation each step adds or subtracts the whole input vector.

**Same data, continuous bipolar activation** (o = 2/(1 + e^(−net)) − 1, c = 1):

| Step | Input | net = wᵀx | o = f(net) | New w |
|---|---|---|---|---|
| 1 | x₁ | 3 | 0.9051 | [1.9051, −2.8103, 1.3577, 0.5] |
| 2 | x₂ | −0.1551 | −0.0774 | [1.8277, −2.7716, 1.5126, 0.6161] |
| 3 | x₃ | −3.3600 | −0.9329 | **[1.8277, −3.7044, 2.4454, −0.7832]** |

In step 2 net is close to 0, so o is small (−0.0774) and the weights hardly change: the continuous rule changes weights a lot only when the neuron's response is strong.

**Characteristics:** unsupervised; local (each weight uses only its own two signals); correlational; positive feedback, so **weights grow without bound** if training runs long; result depends on the order of inputs. In the Hebb net of Unit II the target t replaces o (Δw = x·t), giving w = (2, 2), b = −2 for bipolar AND.

---

### PART C: DELTA LEARNING RULE

### 10. Definition
> [!note] Definition: Delta learning rule
> A **supervised gradient-descent** rule that minimises the squared error **E = ½(d − o)²** of a neuron with a continuous, differentiable activation o = f(net), net = wᵀx: **Δw = c (d − o) f′(net) x**. The learning signal **δ = (d − o) f′(net)** is called the **delta**.

### 11. Diagram 4: continuous neuron trained by the delta rule
> [!example] Draw this
~~~
   x₁ ──(w₁)──┐
   x₂ ──(w₂)──┼──► [ Σ net = wᵀx ] ──► [ f (sigmoid) ] ──► o
   xₙ ──(wₙ)──┘                                            │
        ▲                                            ┌─────▼─────┐
        │                                            │   d − o    │◄── d (teacher)
        │                                            └─────┬─────┘
        │      ┌──────────────┐        ┌─────────────────▼──┐
        └──────│ Δw = c · δ · x │◄───────│ δ = (d − o) f′(net) │
               └──────────────┘        └────────────────────┘
~~~

### 12. Derivation (gradient descent)
1. **Error:** E = ½(d − o)².
2. **Chain rule:** ∂E/∂wⱼ = (∂E/∂o)(∂o/∂net)(∂net/∂wⱼ) = [−(d − o)] · f′(net) · xⱼ.
3. **Move against the gradient:** Δwⱼ = −c ∂E/∂wⱼ.
4. **Substitute:** **Δwⱼ = c (d − o) f′(net) xⱼ**, i.e. **w(new) = w(old) + c δ x**.
5. **Derivatives:** bipolar sigmoid **f′(net) = ½(1 − o²)**; binary sigmoid **f′(net) = o(1 − o)**. Both come from the output itself.
6. **Special case:** linear neuron (f′ = 1) gives the **Widrow–Hoff (LMS)** rule Δw = c(d − wᵀx)x, used by Adaline.

> [!example] Draw this (Diagram 5: gradient descent on the error surface)
~~~
     E (error)
      │ ╲                              ╱
      │  ╲  ● w(0)   slope ∂E/∂w > 0   ╱
      │   ╲   ╲  step −c·∂E/∂w        ╱
      │    ╲   ● w(1)                ╱
      │     ╲     ╲                 ╱
      │      ╲      ● w(2)         ╱
      │       ╲______●____________╱
      │          minimum E (w*)
      └──────────────────────────────── w
   each step moves w downhill; step size ∝ c × slope
~~~
The error plotted against the weights is a surface; the delta rule moves the weight vector **downhill along the steepest slope**. Near the minimum the slope is small, so steps shrink automatically. **c too large** → overshoots and oscillates; **c too small** → very slow.

**Algorithm:** choose c, initialise w; for each pair (x, d) compute net, o, δ and update w; add ½(d − o)² to E; at the end of the cycle stop if E < Eₘₐₓ, else start a new cycle.

### 13. Worked numerical (one step, same data)
**Given:** w¹ = [1, −1, 0, 0.5], c = 0.1, bipolar sigmoid, x₁ = [1, −2, 1.5, 0], d₁ = −1.

| Quantity | Calculation | Value |
|---|---|---|
| net | (1)(1) + (−1)(−2) + 0 + 0 | 3 |
| o | 2/(1 + e⁻³) − 1 | 0.9051 |
| d − o | −1 − 0.9051 | −1.9051 |
| f′(net) | ½(1 − 0.9051²) | 0.0904 |
| c(d − o)f′ | 0.1 × (−1.9051) × 0.0904 | −0.0172 |
| New w² | w¹ − 0.0172 × x₁ | **[0.9828, −0.9656, −0.0258, 0.5]** |

> [!success] Answer and check
> **w² = [0.9828, −0.9656, −0.0258, 0.5]**. Check on x₁: E before = 1.8148, after = 1.7921, so the error **fell**, as gradient descent promises. Continuing with x₂ (d = −1) and x₃ (d = 1) gives w⁴ = [0.9236, −0.8827, 0.0391, 0.6687].

**Whole cycle** (x₂ = [1, −0.5, −2, −1.5], d₂ = −1; x₃ = [0, 1, −1, 1.5], d₃ = 1):

| Step | Input | d | net | o | E = ½(d − o)² | f′ = ½(1 − o²) | c(d − o)f′ | New w |
|---|---|---|---|---|---|---|---|---|
| 1 | x₁ | −1 | 3 | 0.9051 | 1.8148 | 0.0904 | −0.0172 | [0.9828, −0.9656, −0.0258, 0.5] |
| 2 | x₂ | −1 | 0.7672 | 0.3658 | 0.9328 | 0.4331 | −0.0592 | [0.9236, −0.9360, 0.0925, 0.5887] |
| 3 | x₃ | 1 | −0.1454 | −0.0726 | 0.5752 | 0.4974 | 0.0533 | **[0.9236, −0.8827, 0.0391, 0.6687]** |

The change in step 1 was small although the output was badly wrong, because the neuron was **saturated** (f′ = 0.0904): the "flat sigmoid" problem that also slows backpropagation.

**Properties of the delta rule:** (1) supervised and error-correcting, using the size of d − o; (2) gradient descent, so every small enough step lowers E; (3) needs a differentiable activation; (4) updates on every pattern until o ≈ d, not only on mistakes; (5) for a linear neuron it reaches the least-squares weights, even for non-separable data.

### 14. Comparison: Hebbian rule vs delta rule

| Basis | Hebbian rule | Delta rule |
|---|---|---|
| Formula | Δw = c · o · x | Δw = c (d − o) f′(net) x |
| Learning signal r | o (actual output) | (d − o) f′(net) |
| Type | Unsupervised | Supervised |
| Activation | Any (sgn or sigmoid) | Must be differentiable |
| Uses error? | No | Yes, its size too |
| Changes when correct? | Always | Until o ≈ d |
| Stability | Weights can grow without bound | Converges to a minimum of E |
| Main use | Associative memory, feature discovery | Adaline/LMS, backpropagation |

| Rule | Advantages | Limitations |
|---|---|---|
| Hebbian | Simple, local, no teacher, biologically plausible | No error checking; unbounded growth; needs bipolar data |
| Delta | Uses size of error; best-fit weights even for non-separable data | Needs differentiable f; slow when saturated; c must be chosen well |

### 15. Applications
- **Hebbian:** associative memories (outer-product rule, Unit IV), Hebb nets for AND/OR, feature extraction (principal components).
- **Delta:** Adaline adaptive filters (noise and echo cancellation), output layer of backpropagation networks, iterative regression.

### 16. Conclusion
Learning is the adaptation of weights from data, and every classical rule is Δw = c·r·x with a different learning signal. The **Hebbian rule** (r = o) strengthens connections between signals active together; it is unsupervised and simple but has no error control. The **delta rule** (r = (d − o)f′(net)) does gradient descent on the squared error, and, applied layer by layer, becomes backpropagation.

---

## Q7 Back-propagation Learning; Architecture of Back-propagation Networks (14 marks)

> [!question] Q7 · 14 marks · Unit III (exact wording from the paper)
> What is a Back-propagation Learning? Also explain Architecture of Back-propagation Networks.

*Page plan: Page 1: introduction, definition (boxed), why the name · Page 2: training algorithm in three phases, Diagram 1 (flowchart) · Page 3: generalised delta rule with chain-rule steps, Diagram 2 (error flow in one hidden unit) · Page 4: worked numerical Phase I and II · Page 5: Phase III, check, points to note · Page 6: architecture: Diagram 3, notation, layers, activation table · Page 7: Diagram 4 (XOR), learning factors, characteristics · Page 7½: merits/demerits, applications, comparison, conclusion.*

### 1. Introduction
Single-layer networks (perceptron, Adaline) can only draw a **straight-line** decision boundary; **Minsky & Papert (1969)** showed they cannot solve XOR. A network with a **hidden layer** can, but there was no rule to set the hidden weights, because the error is seen only at the output (the **credit assignment problem**). The solution, propagating the output error backwards with the chain rule, was described by Werbos (1974) and popularised by **Rumelhart, Hinton & Williams (1986)** as **back-propagation**.

---

### PART A: BACK-PROPAGATION LEARNING

### 2. Definition
> [!note] Definition: Back-propagation learning
> **Back-propagation learning** is a **supervised** training algorithm for **multilayer feedforward** networks with differentiable (sigmoid) activations. The input is propagated **forward** to produce an output; the output error is propagated **backward** layer by layer to give an error term δ for every neuron; and every weight is changed by **gradient descent** on the total squared error **E = ½ Σₖ (tₖ − yₖ)²**. Its update rule is the **generalised delta rule**.

**Why "back-propagation":** the δ of a hidden unit is built from the δ's of the layer above, so error terms are computed starting at the output and moving **backwards** towards the input, the reverse of the signal flow.

**How it works, in plain words:**
1. The network makes a guess (forward pass) and the output error is measured against the target.
2. Each output unit's share of the error is δₖ. Each hidden unit is blamed in proportion to the weights linking it to the wrong outputs: δⱼ is the weighted sum of the δₖ, scaled by the slope of its own activation.
3. Every weight is nudged downhill on the error surface by α × δ × (the input that weight carries). Repeating this over many epochs drives the total error towards a minimum.

### 3. Training algorithm (three phases)
**Step 0:** initialise weights and biases to small random values (e.g. −0.5 to 0.5); choose learning rate α. **Step 1:** repeat epochs until the stopping condition holds. **Step 2:** for each training pair (x, t):

**Phase I: Feedforward**
- Hidden unit j: **z_inⱼ = v₀ⱼ + Σᵢ xᵢvᵢⱼ**, **zⱼ = f(z_inⱼ)**.
- Output unit k: **y_inₖ = w₀ₖ + Σⱼ zⱼwⱼₖ**, **yₖ = f(y_inₖ)**.

**Phase II: Backpropagation of error**
- Output unit: **δₖ = (tₖ − yₖ) f′(y_inₖ)**; Δwⱼₖ = α δₖ zⱼ, Δw₀ₖ = α δₖ.
- Hidden unit: **δ_inⱼ = Σₖ δₖwⱼₖ**, **δⱼ = δ_inⱼ f′(z_inⱼ)**; Δvᵢⱼ = α δⱼ xᵢ, Δv₀ⱼ = α δⱼ.

**Phase III: Weight and bias update**
- wⱼₖ(new) = wⱼₖ(old) + Δwⱼₖ; vᵢⱼ(new) = vᵢⱼ(old) + Δvᵢⱼ (δ_inⱼ uses the **old** w).

**Stop** when E over an epoch falls below a tolerance or after a fixed number of epochs.

**Testing (application) algorithm:** load the trained weights; for each test input do only Phase I (z = f(v₀ + xV), y = f(w₀ + zW)); threshold y if a class label is needed. No δ is computed and no weight changes, so recall is fast.

**With momentum μ (0 ≤ μ < 1, typically 0.5–0.9):** Δwⱼₖ(t + 1) = α δₖ zⱼ + μ Δwⱼₖ(t); the same for v. Part of the previous change is carried forward, which speeds travel along long valleys of the error surface.

### 4. Diagram 1: flowchart of BP training
> [!example] Draw this
~~~
   START: initialise v, w (small random), α
                    │
                    ▼
   ┌──► take next training pair (x, t)
   │                │
   │                ▼
   │   PHASE I   z = f(v₀ + xV) ;  y = f(w₀ + zW)
   │                │
   │                ▼
   │   PHASE II  δₖ = (tₖ − yₖ) f′(y_inₖ) ;  δⱼ = (Σ δₖwⱼₖ) f′(z_inⱼ)
   │                │
   │                ▼
   │   PHASE III w += α δₖ zⱼ ;  v += α δⱼ xᵢ
   │                │
   │        last pair of epoch? ── no ──┐
   │                │ yes               │
   │        E < tolerance? ── no ───────┤
   │                │ yes               │
   └────────────────┼───────────────────┘
                  STOP (testing = Phase I only)
~~~

### 5. Generalised delta rule (where the formulas come from)
**Error for one pattern:** E = ½ Σₖ (tₖ − yₖ)². **Gradient descent:** every weight moves by Δ(weight) = −α ∂E/∂(weight).

**(a) Hidden → output weights wⱼₖ.** wⱼₖ affects only yₖ, so the chain is E → yₖ → y_inₖ → wⱼₖ:
- ∂E/∂yₖ = −(tₖ − yₖ); ∂yₖ/∂y_inₖ = f′(y_inₖ); ∂y_inₖ/∂wⱼₖ = zⱼ
- ⇒ ∂E/∂wⱼₖ = −(tₖ − yₖ) f′(y_inₖ) zⱼ = −δₖzⱼ ⇒ **Δwⱼₖ = α δₖ zⱼ** (the ordinary delta rule); bias: Δw₀ₖ = α δₖ.

**(b) Input → hidden weights vᵢⱼ.** vᵢⱼ affects zⱼ, and zⱼ affects **every** output, so we sum over k:
- ∂E/∂vᵢⱼ = Σₖ [−(tₖ − yₖ) f′(y_inₖ)] wⱼₖ · f′(z_inⱼ) · xᵢ = −[Σₖ δₖwⱼₖ] f′(z_inⱼ) xᵢ = −δⱼxᵢ
- ⇒ **Δvᵢⱼ = α δⱼ xᵢ**; bias: Δv₀ⱼ = α δⱼ. For more hidden layers, repeat (b) layer by layer.

**(c) Binary sigmoid:** f(x) = 1/(1 + e⁻ˣ) ⇒ f′(x) = e⁻ˣ/(1 + e⁻ˣ)² = **f(x)[1 − f(x)]**, so f′(y_inₖ) = yₖ(1 − yₖ) and f′(z_inⱼ) = zⱼ(1 − zⱼ): computed from outputs already known, with no extra exponential.

> [!example] Draw this (Diagram 2: how a hidden unit receives its error)
~~~
                      FORWARD                      BACKWARD
   xᵢ ──vᵢⱼ──► [ Zⱼ ] ──zⱼ──┬── wⱼ₁ ──► Y₁        δ₁ ──× wⱼ₁ ──┐
                             ├── wⱼ₂ ──► Y₂        δ₂ ──× wⱼ₂ ──┼──► δ_inⱼ = Σₖ δₖwⱼₖ
                             └── wⱼₘ ──► Yₘ        δₘ ──× wⱼₘ ──┘          │
                                                                          ▼
                                             δⱼ = δ_inⱼ · zⱼ(1 − zⱼ) ──► Δvᵢⱼ = α δⱼ xᵢ
   the same weights carry signals forward and errors backward
~~~

> [!success] Rule to remember
> **Δw = α × δ (of the unit the weight feeds) × input carried by the weight.**

### 6. Worked numerical (Sivanandam's 2-2-1 network, one iteration)
**Given:** x = [0, 1], t = 1, α = 0.25, binary sigmoid. v₁₁ = 0.6, v₂₁ = −0.1, v₀₁ = 0.3; v₁₂ = −0.3, v₂₂ = 0.4, v₀₂ = 0.5; w₁ = 0.4, w₂ = 0.1, w₀ = −0.2.

| Phase | Quantity | Calculation | Value |
|---|---|---|---|
| I | z_in₁, z₁ | 0.3 + 0(0.6) + 1(−0.1) = 0.2 → f(0.2) | 0.5498 |
| I | z_in₂, z₂ | 0.5 + 0(−0.3) + 1(0.4) = 0.9 → f(0.9) | 0.7109 |
| I | y_in, y | −0.2 + 0.5498(0.4) + 0.7109(0.1) = 0.0910 → f | **0.5227** |
| II | δₖ | (1 − 0.5227) × 0.5227 × 0.4773 | 0.1191 |
| II | δ₁ | 0.1191 × 0.4 × 0.5498 × 0.4502 | 0.0118 |
| II | δ₂ | 0.1191 × 0.1 × 0.7109 × 0.2891 | 0.0024 |

| Weight | Δ = α × δ × input | New value |
|---|---|---|
| w₁ | 0.25 × 0.1191 × 0.5498 = 0.0164 | **0.4164** |
| w₂ | 0.25 × 0.1191 × 0.7109 = 0.0212 | **0.1212** |
| w₀ | 0.25 × 0.1191 × 1 = 0.0298 | **−0.1702** |
| v₁₁, v₁₂ | input x₁ = 0, so Δ = 0 | **0.6, −0.3** |
| v₂₁ | 0.25 × 0.0118 × 1 = 0.0029 | **−0.0971** |
| v₂₂ | 0.25 × 0.0024 × 1 = 0.0006 | **0.4006** |
| v₀₁, v₀₂ | 0.0029, 0.0006 | **0.3029, 0.5006** |

> [!success] Check
> Forward pass with the new weights: **y = 0.5363** (was 0.5227), moving towards t = 1; E fell from 0.1139 to 0.1075.

**Points to write under the numerical:**
- v₁₁ and v₁₂ did not change because their input x₁ = 0: **a weight learns only when its input is active**.
- The hidden δ's (0.0118, 0.0024) are much smaller than δₖ (0.1191): the error shrinks as it travels back, because each layer multiplies by f′ ≤ 0.25 and by the weights. In deep networks this makes early layers learn slowly (vanishing gradient).
- δ₁ > δ₂ because w₁ (0.4) > w₂ (0.1): the hidden unit with the bigger outgoing weight gets more of the blame.

---

### PART B: ARCHITECTURE OF BACK-PROPAGATION NETWORKS

### 7. Diagram 3: architecture
> [!example] Draw this
~~~
     INPUT LAYER            HIDDEN LAYER              OUTPUT LAYER
     (n units)              (p units)                 (m units)
                        1 ─(v₀ⱼ)                  1 ─(w₀ₖ)
   x₁ ─[X₁]─┬── v₁₁ ──► [Z₁] ─┬──── w₁₁ ────► [Y₁] ──► y₁  ◄── t₁
            ╲╱                ╲╱
   xᵢ ─[Xᵢ]─┼── vᵢⱼ ──► [Zⱼ] ─┼──── wⱼₖ ────► [Yₖ] ──► yₖ  ◄── tₖ
            ╱╲                ╱╲
   xₙ ─[Xₙ]─┴── vₙₚ ──► [Zₚ] ─┴──── wₚₘ ────► [Yₘ] ──► yₘ  ◄── tₘ

   ════════► FEEDFORWARD: signals x → z → y
   ◄════════ BACKPROPAGATION: errors δₖ (output) → δⱼ (hidden)
~~~

| Symbol | Meaning |
|---|---|
| x = (x₁ … xₙ), t = (t₁ … tₘ) | input vector, target vector |
| vᵢⱼ, v₀ⱼ | weight input i → hidden j; bias of hidden j |
| wⱼₖ, w₀ₖ | weight hidden j → output k; bias of output k |
| zⱼ, yₖ | outputs of hidden and output units |
| δⱼ, δₖ | error terms of hidden and output units |
| α | learning rate (0 < α ≤ 1) |

### 8. Explanation of the layers
1. **Input layer (n units):** only distributes the inputs; no computation, no activation.
2. **Hidden layer (p units):** each Zⱼ computes z_inⱼ = v₀ⱼ + Σ xᵢvᵢⱼ and zⱼ = f(z_inⱼ). It extracts features that make the problem separable. There may be more than one hidden layer; the number of hidden units is chosen by trial.
3. **Output layer (m units):** each Yₖ computes y_inₖ = w₀ₖ + Σ zⱼwⱼₖ and yₖ = f(y_inₖ), compared with target tₖ during training.
4. **Bias units** (constant input 1) feed every hidden and output unit; their weights are learned.
5. **Connections:** fully connected between adjacent layers, feedforward only; no links within a layer. Only the **errors** travel backwards, and only during training.
6. **Activation:** must be continuous, differentiable and monotonically non-decreasing, so that the gradient exists and points the right way. The step function of the perceptron cannot be used: its derivative is 0 everywhere except at the jump.

| Activation | Formula | Range | Derivative (from output) |
|---|---|---|---|
| Binary sigmoid | f(x) = 1/(1 + e⁻ˣ) | 0 to 1 | f′ = f(1 − f), at most 0.25 |
| Bipolar sigmoid | f(x) = 2/(1 + e⁻ˣ) − 1 | −1 to 1 | f′ = ½(1 + f)(1 − f), at most 0.5 |
| Identity (output only, regression) | f(x) = x | any value | f′ = 1 |

7. **Size of the network:** n and m are fixed by the problem (number of input features and of output classes or values); the number of hidden units p is a design choice. Example: XOR uses a 2-2-1 network; the numerical above is also 2-2-1.

### 9. Diagram 4: why the hidden layer matters (XOR)
> [!example] Draw this
~~~
   x₂
   1 ┤ (0,1) ●  ╲         ╲  ○ (1,1)     line 1: x₁ + x₂ = 0.5 → Z₁ (OR)
     │        ╲  band  ╲                line 2: x₁ + x₂ = 1.5 → Z₂ (AND)
   0 ┤ (0,0) ○  ╲  of 1s  ╲  ● (1,0)     Y fires inside the band:
     └──────────────────────────── x₁   Y = Z₁ AND NOT Z₂ = XOR
    ● = 1, ○ = 0: no single line separates them; two hidden lines do
~~~
With one hidden layer of enough sigmoid units, a BPN can approximate any continuous function (universal approximation, Cybenko/Hornik).

### 10. Design choices (learning factors)
- **Initial weights:** small random values (e.g. −0.5 to 0.5); large values saturate the sigmoids, and equal values make all hidden units learn the same thing.
- **Learning rate α:** too small → very slow; too large → the error oscillates or diverges.
- **Momentum μ:** adds a fraction of the previous change, smoothing the path and helping to pass flat regions and small local minima.
- **Number of hidden units:** too few → cannot fit the data; too many → overfits and trains slowly; found by trial.
- **Training data:** enough, representative examples; stop when the error on a validation set starts to rise.
- **Local minima:** the error surface of a multilayer net has many valleys; gradient descent can stop in a shallow one. Remedies: momentum, re-training from several random starts, adding small noise to the weights.

### 11. Characteristics
1. Multilayer, feedforward, fully connected, at least one hidden layer.
2. Supervised; targets are needed only at the output layer.
3. Gradient descent on squared error; every computation is local to a unit.
4. Iterative: many epochs; result depends on α, initial weights and number of hidden units.
5. Generalises: a well-trained BPN gives sensible outputs for inputs it never saw.

### 12. Merits and demerits

| Merits | Demerits |
|---|---|
| Solves non-linearly separable problems (XOR) | May get stuck in local minima |
| General method for any number of layers | Slow convergence (many epochs) |
| Learns classification and continuous mappings | Sensitive to α, initial weights, architecture |
| Recall is fast once trained (Phase I only) | Black box; can overfit |
| Computation is local, easy to parallelise | Number of hidden units found only by trial |

**Applications:** handwritten character and postal-code recognition; speech synthesis (NETtalk); load, price and weather forecasting; robot control; medical diagnosis; image compression.

### 13. Comparison: single-layer delta rule vs back-propagation

| Basis | Delta rule (single layer) | Back-propagation |
|---|---|---|
| Layers trained | Output only | Output and all hidden layers |
| Error term | δ = (t − y) f′(y_in) | δₖ as delta rule; δⱼ = (Σ δₖwⱼₖ) f′(z_inⱼ) |
| Decision boundary | Linear | Non-linear |
| XOR | Cannot solve | Solves |
| Error surface | Single minimum (linear unit) | Many local minima |
| Phases | One | Three: forward, backward, update |

### 14. Conclusion
Back-propagation learning trains a multilayer feedforward network by passing signals forward, errors (δ) backward, and changing every weight by the generalised delta rule Δw = α δ × input. Its architecture (input, one or more sigmoid hidden layers, output layer, full feedforward connections, bias units) lets it form non-linear boundaries, at the cost of slow training and possible local minima.

---

## Q8 Architecture of associative memory; retrieval algorithm (14 marks)

> [!question] Q8 · 14 marks · Unit IV (exact wording from the paper)
> Explain the architecture of associative memory in detail. Also discuss its retrieval algorithm.

*Page plan: Page 1: introduction, definition (boxed), Diagram 1 (address vs content access), CAM vs RAM table · Page 2: general architecture, Diagram 2, components · Page 3: storage rule and proof Hebb = outer product · Page 4: types: auto and hetero (Diagram 3), feedforward vs recurrent (Diagram 4), BAM · Page 5: retrieval algorithm (feedforward, recurrent, BAM), Diagram 5 (flowchart) · Page 6: worked retrieval examples · Page 7: why retrieval works, Diagram 6 (vote margin), ff vs recurrent table · Page 7½: characteristics, advantages and limitations, applications, conclusion.*

### 1. Introduction
Computer memory stores each item at a numbered **address**; you must know the exact address to get it back. Human memory works by **association**: a partial or distorted cue (a smell, half a face, two notes of a song) brings back the whole memory. **Associative memory networks** copy this. They store pattern pairs in one weight matrix and recall the stored pattern that best matches the input, even when the input is incomplete or noisy.

---

### PART A: ARCHITECTURE OF ASSOCIATIVE MEMORY

### 2. Definition
> [!note] Definition: Associative memory
> An **associative memory** is a neural network that stores a set of pattern pairs s(p) : t(p) in its weight matrix and, when presented with an input vector (which may be **incomplete or noisy**), retrieves the stored pattern **associated** with it. Access is by **content**, not by address, so it is a **content-addressable memory (CAM)**. All pairs are superimposed in one matrix, usually set in one pass by the **Hebb / outer-product rule W = Σₚ sᵀ(p) t(p)**.

### 3. Diagram 1: address access vs content access
> [!example] Draw this
~~~
  ADDRESS-ADDRESSABLE (RAM)              CONTENT-ADDRESSABLE (associative)
  address 0101 ──► ┌──────────┐          partial / noisy key ──► ┌─────────────┐
                   │0100: A   │               "10?11"            │all patterns │
                   │0101: B ◄─┼─ exact  ───────────────────────► │superimposed │
                   │0110: C   │  location                        │in matrix W  │
                   └────┬─────┘                                  └──────┬──────┘
                        ▼                                               ▼
                 returns B only if                            returns the stored
                 the address is exact                         pattern closest to key
~~~

| Basis | Address-addressable (RAM) | Content-addressable (associative) |
|---|---|---|
| Access by | Address (location number) | Content (part of the pattern) |
| Storage | Each item at its own location | All items superimposed in one W |
| Partial / wrong key | Fails or returns wrong data | Still recalls the nearest pattern |
| Damage to part of memory | That item is lost | Graceful degradation |
| Capacity | Number of locations | Limited by crosstalk |

### 4. General architecture (the linear associator)
> [!example] Draw this (Diagram 2)
~~~
      INPUT LAYER (n units)                    OUTPUT LAYER (m units)
   x₁ ──[X₁]──┬──────── w₁₁ ─────────────────► [Y₁] ──► y₁ = f(y_in₁)
              │╲─────── w₁ₘ ─────╲
   x₂ ──[X₂]──┼─╲────── wᵢⱼ ───────╲──────────► [Y₂] ──► y₂
    ⋮          │  ╲                  ╲            ⋮
   xₙ ──[Xₙ]──┴──────── wₙₘ ─────────────────► [Yₘ] ──► yₘ
   W = [wᵢⱼ] is n × m;  y_inⱼ = Σᵢ xᵢwᵢⱼ ;  yⱼ = f(y_inⱼ)  (step function)
~~~
**Components:**
1. **Input layer (n units):** receives the key pattern x = (x₁ … xₙ); no computation.
2. **Weight matrix W (n × m):** wᵢⱼ joins input unit i to output unit j. Every input unit is connected to every output unit. W is the **whole memory**: every weight holds a little of every stored pair (distributed storage).
3. **Output layer (m units):** each unit forms its net input y_inⱼ = Σᵢ xᵢwᵢⱼ.
4. **Activation:** a step function: binary (1 if y_inⱼ > 0, else 0) or bipolar (+1 if > 0, −1 if < 0).
5. **Storage (training) rule:** start with W = 0 and, for each pair, wᵢⱼ(new) = wᵢⱼ(old) + sᵢtⱼ; in matrix form **W = Σₚ sᵀ(p) t(p)**. One pass, no error, no learning rate.

**Why the Hebb rule and the outer-product rule give the same W (3-line proof):**
1. Hebb starts at 0 and adds sᵢ(p)tⱼ(p) for every pair, so after all pairs **wᵢⱼ = Σₚ sᵢ(p) tⱼ(p)**.
2. The (i, j) element of the outer product sᵀ(p)t(p) is sᵢ(p)tⱼ(p), so the (i, j) element of Σₚ sᵀ(p)t(p) is **Σₚ sᵢ(p) tⱼ(p)**.
3. The two are equal for every i, j, so **W(Hebb) = Σₚ sᵀ(p)t(p)**. The Hebb rule is the element form; the outer-product rule is the matrix form.

**Storage example (binary, Sivanandam):** pairs (1 0 0 0)→(1 0), (1 1 0 0)→(1 0), (0 0 0 1)→(0 1), (0 0 1 1)→(0 1) give W = [ [2, 0], [1, 0], [0, 1], [0, 2] ]: row 1 collects (1, 0) from pairs 1 and 2; row 4 collects (0, 1) from pairs 3 and 4. Each stored pair has left its trace in the rows of its active inputs.

### 5. Types of architecture
**(a) By what is associated**
> [!example] Draw this (Diagram 3)
~~~
   AUTO-ASSOCIATIVE (s : s, n → n)       HETERO-ASSOCIATIVE (s : t, n → m)
   x₁ ─┬─────► Y₁ ──► y₁                 x₁ ─┬─────► Y₁ ──► y₁
   x₂ ─┼─ W ─► Y₂ ──► y₂                 x₂ ─┼─ W ─►  ⋮
   xₙ ─┴─────► Yₙ ──► yₙ                 xₙ ─┴─────► Yₘ ──► yₘ
   W = Σ sᵀs : n × n, symmetric          W = Σ sᵀt : n × m
   output = the same (cleaned) pattern   output = a different, associated pattern
~~~

| Basis | Auto-associative | Hetero-associative |
|---|---|---|
| Pairs stored | s : s | s : t |
| Input/output size | Same (n → n) | Can differ (n → m) |
| Weight matrix | n × n, symmetric (diagonal often 0) | n × m |
| Job | Complete / clean a noisy pattern | Map one pattern to another |
| Example | Restore a noisy image | Image → label code |

**(b) By how recall is done**
> [!example] Draw this (Diagram 4)
~~~
   RECURRENT AUTO-ASSOCIATIVE            RECURRENT HETERO-ASSOCIATIVE (BAM)
   x(0) ──► [ W ] ──► y(1)               X-layer ───── W ─────► Y-layer
             ▲          │                   ▲                      │
             └──────────┘                   └──────── Wᵀ ──────────┘
   output fed back until it stops        signals go X → Y → X → … until
   changing (stable state)               both layers stop changing
~~~
- **Feedforward (non-recurrent):** recall in a single pass, y = f(xW); simple and fast.
- **Recurrent (feedback):** the output is fed back as the next input until the state stops changing; each pass removes more noise. Examples: the iterative auto-associative net (zero diagonal) and the **Bidirectional Associative Memory (BAM)**, which recalls in both directions (W forwards, Wᵀ backwards). Stability is proved with an energy function that never increases.

**BAM architecture in more detail:** two layers, X (n units) and Y (m units), joined by one matrix W = Σ sᵀ(p)t(p). Signals go X → Y through W and Y → X through Wᵀ, so the same weights serve both directions; there are no links inside a layer. Each unit uses the bipolar step and keeps its old value when its net input is 0. Because W is shared, either member of a pair can be the key: s recalls t and t recalls s.

---

### PART B: RETRIEVAL ALGORITHM

### 6. Retrieval (testing) algorithm: feedforward net
- **Step 0:** take the weight matrix W found in training.
- **Step 1:** for each test (key) vector x, do Steps 2–4.
- **Step 2:** set the input activations to x. A **missing** component is entered as **0**; a **mistaken** one has its sign flipped.
- **Step 3:** compute the net input of every output unit: **y_inⱼ = Σᵢ xᵢwᵢⱼ** (j = 1 … m), i.e. **y_in = xW**.
- **Step 4:** apply the activation: binary yⱼ = 1 if y_inⱼ > 0, else 0; bipolar yⱼ = +1 if y_inⱼ > 0, −1 if y_inⱼ < 0 (0 = undecided).
- **Step 5:** if y equals a stored target, the input is **recognised** (associated with that target).

### 7. Retrieval algorithm: recurrent net
1. Set the initial state x(0) = test vector; use W with **zero diagonal**.
2. Compute y_in = x(k)W and x(k+1) = f(y_in); a unit with y_in = 0 keeps its previous value.
3. If x(k+1) = x(k), the net has reached a **stable state**: stop and output it. Otherwise repeat Step 2 (up to a maximum number of iterations).
4. **For BAM:** (i) present the key on the X layer (or the Y layer); (ii) y = f(xW); (iii) x = f(yWᵀ); (iv) repeat (ii) and (iii) until neither layer changes; the pair (x, y) at that point is the recalled association.

> [!example] Draw this (Diagram 5: retrieval flowchart)
~~~
   START → load trained W → present key x (missing = 0, mistake = flipped)
                                   │
                                   ▼
                         y_inⱼ = Σᵢ xᵢwᵢⱼ   (y_in = xW)
                                   │
                                   ▼
                     yⱼ = +1 if y_inⱼ > 0, −1 if < 0
                                   │
                 recurrent net?  ──yes──► y = previous state? ─no─► x = y, repeat
                                   │ no                     │ yes
                                   ▼                        ▼
                    compare y with stored targets → recognised / not recognised → STOP
~~~

### 8. Worked retrieval examples
**Example 1 (hetero-associative).** Pairs A1 = [1, −1, 1] → B1 = [1, −1] and A2 = [−1, 1, −1] → B2 = [−1, 1]. Storage: W = A1ᵀB1 + A2ᵀB2:
~~~
        [ 2 −2]
   W =  [−2  2]      (w₁₁ = (1)(1) + (−1)(−1) = 2 ; w₁₂ = (1)(−1) + (−1)(1) = −2)
        [ 2 −2]
~~~
Retrieval for A1: y_in₁ = 1(2) + (−1)(−2) + 1(2) = 6; y_in₂ = 1(−2) + (−1)(2) + 1(−2) = −6 → y = [1, −1] = B1 ✓.

| Test key | Situation | y_in = xW | Output | Result |
|---|---|---|---|---|
| [1, −1, 1] | A1 | [6, −6] | [1, −1] | B1 ✓ |
| [−1, 1, −1] | A2 | [−6, 6] | [−1, 1] | B2 ✓ |
| [−1, −1, 1] | A1, 1st component wrong | [2, −2] | [1, −1] | B1 ✓ |
| [0, −1, 1] | A1, 1st component missing | [4, −4] | [1, −1] | B1 ✓ |

**Example 2 (auto-associative).** Store S = [1, −1, 1, −1]; W = SᵀS (wᵢⱼ = sᵢsⱼ, rows ±S).

| Test key | Situation | y_in = xW | Output | Result |
|---|---|---|---|---|
| [1, −1, 1, −1] | stored | [4, −4, 4, −4] | [1, −1, 1, −1] | recalled ✓ |
| [1, 0, 1, −1] | 1 missing | [3, −3, 3, −3] | [1, −1, 1, −1] | recalled ✓ |
| [−1, −1, 1, −1] | 1 mistake | [2, −2, 2, −2] | [1, −1, 1, −1] | recalled ✓ |
| [−1, 1, 1, −1] | 2 mistakes | [0, 0, 0, 0] | undecided | fails ✗ |

> [!success] Result
> Both memories retrieve the stored pattern from the exact key, a key with a missing value and a key with one mistake. A missing value lowers the margin by 1 vote, a mistake by 2, so the net tolerates missing data better than mistakes.

### 9. Why retrieval works: signal and crosstalk
For a stored key s(k): **s(k)W = (s(k)·s(k)) t(k) + Σ_{p≠k} (s(k)·s(p)) t(p)**. The first term is the **signal** (the correct target times a positive number); the second is **crosstalk** from the other pairs. Recall is exact when the stored keys are **orthogonal** (crosstalk = 0) and degrades as they become similar or as more pairs are stored.

Seen another way, each output unit takes a **vote** of all input units. In Example 2 every input votes for the correct sign of every output, giving |y_in| = 4. A missing input withdraws one vote; a mistaken input withdraws one correct vote and adds a wrong one.

> [!example] Draw this (Diagram 6: retrieval margin, Example 2)
~~~
   |y_in|  4 ████████  stored key
           3 ██████    1 missing    (one vote lost)
           2 ████      1 mistake    (one vote lost, one wrong vote added)
           0           2 mistakes   → undecided, retrieval fails
~~~

**Feedforward vs recurrent retrieval**

| Basis | Feedforward retrieval | Recurrent retrieval |
|---|---|---|
| Passes | One: y = f(xW) | Repeated until x(k+1) = x(k) |
| Output fed back? | No | Yes (BAM: X → Y → X …) |
| Noise correction | Limited to one pass | Better: cleans step by step |
| Diagonal of W | Full W allowed | Zero diagonal |
| Stopping rule | None needed | Stable state or maximum iterations |
| Risk | Undecided units (y_in = 0) | May settle in a spurious stable state |

### 10. Characteristics of associative memory
1. **Content-addressable:** recall by a part or a distorted version of the pattern.
2. **Distributed storage:** every weight holds a little of every pattern, so damage to a few weights only slightly degrades recall.
3. **One-shot training:** W is computed directly; no epochs, no learning rate, no error term.
4. **Order-independent and additive:** W is a sum, so a new pair is added (or removed) by adding (or subtracting) its outer product.
5. **Bipolar coding preferred:** with binary data a 0 contributes nothing to W, so less information is stored and margins are smaller.
6. **Limited capacity:** too many or too similar patterns interfere (crosstalk, spurious states).

### 11. Advantages, limitations and applications

| Advantages | Limitations |
|---|---|
| Recalls from incomplete or noisy keys | Limited storage capacity |
| Very fast recall (one matrix product) | Similar patterns cause crosstalk and wrong recall |
| One-pass training, no parameters | May recall a spurious pattern never stored |
| Fault tolerant (distributed weights) | Works best with bipolar, nearly orthogonal patterns |

**Applications:** pattern completion and image restoration; character and fingerprint recognition from noisy input; image → code translation (hetero); content search (hardware CAM in routers and caches); models of human recall.

### 12. Conclusion
An associative memory is a single-layer (or two-layer, BAM) network whose weight matrix W = Σ sᵀt holds all stored pairs at once. It is auto or hetero by what it associates, and feedforward or recurrent by how it recalls. Its retrieval algorithm is a matrix product y_in = xW followed by a step function (repeated until stable in recurrent nets), which recalls the right pattern even from missing or mistaken keys, within the limits of crosstalk and capacity.

---

## Q9(a) Working of a hetero-associative memory network, with an example (7 marks)

> [!question] Q9(a) · 7 marks · Unit IV (exact wording from the paper)
> Explain the working of a Hetero-associative Memory Network with an example.

*Page plan: Page 1: introduction, definition, Diagram 1 (architecture), Diagram 2 (working: store and recall) · Page 2: training and testing algorithm, signal and crosstalk · Page 3: worked example (binary pairs): W, testing table · Page 4: bipolar version with noisy keys, characteristics, comparison, conclusion.*

### 1. Introduction
A **hetero-associative** memory links one pattern to a **different** pattern, the way we link a face to a name or a word to its meaning. Given the input pattern, even a noisy or partial one, it returns the associated output pattern. The input and output can have different sizes.

### 2. Definition
> [!note] Definition: Hetero-associative memory network
> A **hetero-associative memory network** is a single-layer feedforward network that stores pattern pairs s(p) : t(p), with s(p) ≠ t(p), in an **n × m** weight matrix **W = Σₚ sᵀ(p) t(p)** (Hebb / outer-product rule), and, when given s(p) or a noisy version of it, recalls the **associated** pattern t(p) by **y = f(xW)**.

### 3. Diagram 1: architecture
> [!example] Draw this
~~~
      INPUT LAYER (n units)                    OUTPUT LAYER (m units)
   x₁ ──[X₁]──┬──────── w₁₁ ─────────────────► [Y₁] ──► y₁
              │╲─────── w₁ₘ ─────╲
   x₂ ──[X₂]──┼─╲────── wᵢⱼ ───────╲──────────► [Y₂] ──► y₂
    ⋮          │  ╲                  ╲            ⋮
   xₙ ──[Xₙ]──┴──────── wₙₘ ─────────────────► [Yₘ] ──► yₘ
   every input unit connected to every output unit; n and m can differ
~~~
Single layer of weights; W is n × m (not symmetric); step activation at the outputs; no feedback.

### 4. Working
> [!example] Draw this (Diagram 2: store once, recall many times)
~~~
   STORAGE (once)                            RECALL (each query)
   s(1):t(1) ──► sᵀ(1)t(1) ─┐                key x (maybe noisy)
   s(2):t(2) ──► sᵀ(2)t(2) ─┼─► Σ ─► W ──┐         │
      ⋮              ⋮      │             └──► y_in = x·W
   s(P):t(P) ──► sᵀ(P)t(P) ─┘                      │
                                                    ▼
                                    y = f(y_in) ──► associated pattern t
~~~
**Training (storage):**
1. Set all weights to zero.
2. For each pair s : t, set xᵢ = sᵢ and yⱼ = tⱼ.
3. Update **wᵢⱼ(new) = wᵢⱼ(old) + xᵢyⱼ**. Matrix form: **W = Σ sᵀt**.

**Testing (recall):**
1. Present the key x (missing component = 0).
2. Compute **y_inⱼ = Σᵢ xᵢwᵢⱼ** (y_in = xW).
3. Binary: yⱼ = 1 if y_inⱼ > 0, else 0. Bipolar: yⱼ = +1 if > 0, −1 if < 0.
4. If y equals a stored t, the key is associated with that t.

**Why recall works (signal and crosstalk).** For a stored key s(k): **s(k)W = (s(k)·s(k)) t(k) + Σ_{p≠k} (s(k)·s(p)) t(p)**. The first term is the **signal** (the correct target times a positive number); the second is **crosstalk** from other pairs, weighted by how much their keys overlap with s(k). Recall is correct when the signal outweighs the crosstalk.

### 5. Worked example (Sivanandam's binary pairs)
**Given pairs:** s(1) = (1 0 0 0) → (1 0); s(2) = (1 1 0 0) → (1 0); s(3) = (0 0 0 1) → (0 1); s(4) = (0 0 1 1) → (0 1). Here n = 4, m = 2.

**Training.** Only products where sᵢ = 1 and tⱼ = 1 add anything:

| Pair | Non-zero increments sᵢtⱼ | W after this pair (rows 1 … 4) |
|---|---|---|
| 1 | w₁₁ += 1 | [1 0], [0 0], [0 0], [0 0] |
| 2 | w₁₁ += 1, w₂₁ += 1 | [2 0], [1 0], [0 0], [0 0] |
| 3 | w₄₂ += 1 | [2 0], [1 0], [0 0], [0 1] |
| 4 | w₃₂ += 1, w₄₂ += 1 | **[2 0], [1 0], [0 1], [0 2]** |

~~~
           ┌ 2  0 ┐
   W  =    │ 1  0 │     (4 × 2)
           │ 0  1 │
           └ 0  2 ┘
~~~
**Testing.** One substitution: x = (1 1 0 0): y_in₁ = 1(2) + 1(1) + 0(0) + 0(0) = 3; y_in₂ = 1(0) + 1(0) + 0(1) + 0(2) = 0 → y = (1, 0) ✓.

| Test x | y_in = xW | y | Target | Result |
|---|---|---|---|---|
| (1 0 0 0) | (2, 0) | (1, 0) | (1, 0) | ✔ |
| (1 1 0 0) | (3, 0) | (1, 0) | (1, 0) | ✔ |
| (0 0 0 1) | (0, 2) | (0, 1) | (0, 1) | ✔ |
| (0 0 1 1) | (0, 3) | (0, 1) | (0, 1) | ✔ |
| (0 1 0 0), new | (1, 0) | (1, 0) | — | associated with (1, 0) |
| (0 0 1 0), new | (0, 1) | (0, 1) | — | associated with (0, 1) |

**Signal and crosstalk for s(2):** s(2)·s(1) = 1, s(2)·s(2) = 2, s(2)·s(3) = s(2)·s(4) = 0, so s(2)W = 1·(1, 0) + 2·(1, 0) = (3, 0). The only crosstalk comes from s(1), whose target is the same, so it helps.

> [!success] Answer
> **W = [ [2, 0], [1, 0], [0, 1], [0, 2] ]**. All four keys recall their targets, and the unseen keys (0 1 0 0) and (0 0 1 0) are associated with the class whose inputs they share.

**Same pairs in bipolar form (0 → −1)** give W = [ [4, −4], [2, −2], [−2, 2], [−4, 4] ]:

| Test x | Situation | y_in = xW | y | Result |
|---|---|---|---|---|
| (1 1 −1 −1) | s(2) | (12, −12) | (1, −1) | ✔ |
| (−1 1 −1 −1) | s(2), first entry wrong | (4, −4) | (1, −1) | ✔ |
| (0 1 0 −1) | s(2), two entries missing | (6, −6) | (1, −1) | ✔ |

Bipolar coding gives larger margins (±8, ±12 instead of 2 or 3), so noisy keys are still recalled.

### 6. Characteristics
1. **One-shot storage:** W is computed in one pass; no epochs, no error, no learning rate.
2. **Content-based recall:** an unseen key is mapped to the target of the stored keys it overlaps most.
3. **Order-independent:** W is a sum, so the order of the pairs does not matter, and a pair can be added or removed by adding or subtracting its outer product.
4. **Bipolar is better than binary:** a binary 0 adds nothing to W, so less is stored and margins are small.

### 7. Comparison and limits

| Basis | Hetero-associative | Auto-associative |
|---|---|---|
| Pairs stored | s : t (different) | s : s (same) |
| W | n × m | n × n, symmetric |
| Job | Map one pattern to another | Clean / complete a pattern |
| Example | Character image → ASCII code | Noisy image → clean image |

Limits: recall in one direction only (BAM is needed for t → s); limited capacity; keys that resemble two classes give mixed outputs (for example, the binary key (1 0 1 0) gives y_in = (2, 1) → (1, 1), which is not a stored target). **Applications:** character image → ASCII code, face → name code, symptom pattern → diagnosis code.

### 8. Conclusion
A hetero-associative network stores pairs with the outer-product rule W = Σ sᵀt and recalls with y = f(xW). In the example, W = [ [2, 0], [1, 0], [0, 1], [0, 2] ] recalls every stored target and classifies unseen keys by content, and the bipolar version still recalls with a wrong or missing entry.

---

## Q9(b) Mathematical model of an auto-associative memory network (7 marks)

> [!question] Q9(b) · 7 marks · Unit IV (exact wording from the paper)
> Explain the mathematical model of an Auto-associative Memory Network.

*Page plan: Page 1: introduction, definition, Diagram 1 (architecture), notation · Page 2: the model: storage equation, properties of W, net input, activation, recall analysis and stability test · Page 3: worked numerical (one pattern) with tests · Page 4: two stored patterns, Diagram 2 (block model), advantages, comparison, conclusion.*

### 1. Introduction
An **auto-associative** memory stores each pattern with **itself** (s : s). Its job is pattern completion and noise removal: given a missing or corrupted version of a stored pattern, it returns the clean pattern. Its whole behaviour can be written as three equations: how W is formed, how the net input is computed, and how the output is decided.

### 2. Definition
> [!note] Definition: Auto-associative memory network
> An **auto-associative memory network** is a single-layer associative memory in which the training input and target vectors are the **same**. Its **n × n symmetric** weight matrix is formed by the outer-product rule **W = Σₚ sᵀ(p) s(p)**, and recall is **y = f(xW)**: it returns the stored pattern closest to a noisy or incomplete input.

### 3. Diagram 1: architecture
> [!example] Draw this
~~~
      INPUT LAYER (n)                        OUTPUT LAYER (n)
   x₁ ──[X₁]──┬─────── w₁₁ ───────────────► [Y₁] ──► y₁
              │╲      w₁₂
   x₂ ──[X₂]──┼─╲──── wᵢⱼ ────────────────► [Y₂] ──► y₂
    ⋮          │  ╲                            ⋮
   xₙ ──[Xₙ]──┴────────── wₙₙ ─────────────► [Yₙ] ──► yₙ
   W is n × n, symmetric (wᵢⱼ = wⱼᵢ); output pattern = stored input pattern
~~~

**Notation:** s(p) = (s₁(p) … sₙ(p)), p = 1 … P, are the stored bipolar patterns (rows); x is the test vector; W = [wᵢⱼ]; S is the P × n matrix with the patterns as rows.

### 4. The mathematical model
**(1) Storage (Hebb / outer-product rule).** Starting from W = 0:
- element form: **wᵢⱼ = Σₚ sᵢ(p) sⱼ(p)**
- matrix form: **W = Σₚ sᵀ(p) s(p) = SᵀS**

**(2) Properties of W.**
- **Symmetric:** wᵢⱼ = wⱼᵢ, because sᵢsⱼ = sⱼsᵢ.
- **Diagonal:** wᵢᵢ = Σₚ sᵢ(p)² = **P** for bipolar patterns.
- **Zero-diagonal version** (used in iterative nets and when several patterns are stored): **W₀ = W − P·I**, so that a unit cannot vote for its own value.

**(3) Net input of output unit j:**
**y_inⱼ = Σᵢ xᵢ wᵢⱼ**, i.e. **y_in = xW**.

**(4) Activation (bipolar step):**
yⱼ = +1 if y_inⱼ > 0; −1 if y_inⱼ < 0; y_inⱼ = 0 is undecided (in iterative nets, keep the previous value).

**(5) Recall analysis.** Substituting (1) in (3):
**xW = Σₚ (x · s(p)) s(p)**
Each stored pattern contributes itself, weighted by its **overlap** x · s(p) with the input. For one stored pattern, **xW = (x·s) s**, so recall succeeds whenever **x·s > 0**. With n components, a mistakes and b missing values, x·s = n − 2a − b: each mistake costs 2 votes, each missing value 1.

**(6) Stability (recall) test, no energy function needed.** A stored pattern s(k) is a **fixed point** if **f(s(k)W) = s(k)**. Expanding: s(k)W = n·s(k) + Σ_{p≠k} (s(k)·s(p)) s(p), i.e. **signal + crosstalk**. If the stored patterns are **orthogonal** (s(k)·s(p) = 0), crosstalk vanishes and every stored pattern is recalled exactly.

**(7) Iterative form:** x(t+1) = f(x(t) W₀), repeated until x(t+1) = x(t).

### 5. Worked numerical (one stored pattern)
**Store s = [1 1 1 −1].** By (1), wᵢⱼ = sᵢsⱼ:
~~~
          ┌  1 ┐                       ┌  1   1   1  −1 ┐
   W  =   │  1 │ [ 1  1  1  −1 ]  =    │  1   1   1  −1 │
          │  1 │                       │  1   1   1  −1 │
          └ −1 ┘                       └ −1  −1  −1   1 ┘
~~~
One product (mistake case, unit 1): y_in₁ = (−1)(1) + (1)(1) + (1)(1) + (−1)(−1) = 2.

| Case | Test x | x·s | y_in = xW = (x·s)s | y = f(y_in) | Result |
|---|---|---|---|---|---|
| Stored | [1 1 1 −1] | 4 | [4 4 4 −4] | [1 1 1 −1] | ✔ |
| 1 missing | [0 1 1 −1] | 3 | [3 3 3 −3] | [1 1 1 −1] | ✔ |
| 1 mistake | [−1 1 1 −1] | 2 | [2 2 2 −2] | [1 1 1 −1] | ✔ |
| 2 mistakes | [−1 −1 1 −1] | 0 | [0 0 0 0] | undecided | ✘ |

The table confirms equation (5): the net input is the stored pattern scaled by x·s, which drops by 1 per missing value and 2 per mistake.

### 6. Two stored patterns (crosstalk in action)
Store s(1) = [1 1 1 −1] and s(2) = [1 −1 1 1]; s(1)·s(2) = 1 − 1 + 1 − 1 = 0 (orthogonal).
~~~
                         ┌ 2   0   2   0 ┐
   W = sᵀ(1)s(1) +       │ 0   2   0  −2 │     diagonal = P = 2
       sᵀ(2)s(2)    =    │ 2   0   2   0 │
                         └ 0  −2   0   2 ┘
~~~

| Test x | x·s(1), x·s(2) | y_in = xW | y | Result |
|---|---|---|---|---|
| s(1) = [1 1 1 −1] | 4, 0 | [4 4 4 −4] | [1 1 1 −1] | ✔ |
| s(2) = [1 −1 1 1] | 0, 4 | [4 −4 4 4] | [1 −1 1 1] | ✔ |
| [0 1 1 −1] (s(1), 1 missing) | 3, −1 | [2 4 2 −4] | [1 1 1 −1] | ✔ |
| [−1 1 1 −1] (s(1), 1 mistake) | 2, −2 | [0 4 0 −4] | units 1, 3 undecided | ✘ |

Both orthogonal patterns are stable, as equation (6) predicts. But with two patterns in only 4 units, a single mistake now makes the input overlap s(2) by −2, and the crosstalk −2·s(2) cancels the signal 2·s(1) in units 1 and 3. This is the **capacity limit**: the more patterns stored in n units, the less noise the memory tolerates.

> [!example] Draw this (Diagram 2: the model as a block diagram)
~~~
   stored s(1) … s(P) ──► W = Σ sᵀs (W₀ = W − P·I) ──┐
                                                      ▼
   test x ──────────────────────────────► y_in = xW = Σ (x·s(p)) s(p)
                                                      │
                                                      ▼
                                   y = sign(y_in) ── stable? ── no ──► x = y (iterate)
                                                      │ yes
                                                      ▼
                                              recalled pattern
~~~

### 7. Advantages and limitations of the model

| Advantages | Limitations |
|---|---|
| Fills in missing values and corrects mistakes | Few patterns per n units (capacity limit) |
| One-pass storage, one product to recall | Non-orthogonal patterns cause crosstalk |
| Behaviour predicted exactly by xW = Σ (x·s(p)) s(p) | −s is also stable (reversed spurious state) |

### 8. Comparison: auto vs hetero model

| Basis | Auto-associative | Hetero-associative |
|---|---|---|
| Storage | W = Σ sᵀs | W = Σ sᵀt |
| Size, shape | n × n, symmetric, diagonal = P | n × m |
| Recall | xW = Σ (x·s(p)) s(p) | xW = Σ (x·s(p)) t(p) |
| Can iterate? | Yes (zero diagonal) | Not directly (BAM needed) |

### 9. Conclusion
The auto-associative model is: storage **W = Σ sᵀs**, net input **y_in = xW**, output **y = sign(y_in)**. Since xW = Σ (x·s(p)) s(p), a stored pattern is recalled whenever its overlap with the input dominates the crosstalk; for s = [1 1 1 −1] the net recalls from one missing value or one mistake, and orthogonal patterns are stored without interference.

---
Previous: [[GU T-11680 Units I-II (Q2-Q5)]] · [[GU T-11680 Solutions]] · [[NN - Home]]
