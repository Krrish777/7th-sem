---
type: "paper-solution"
subject: "Neural Networks"
paper_code: "T-11680"
section: "Q1 Short Answers"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
  - "past-paper"
  - "gu-paper"
---

# GU T-11680 · Q1 Short Answers (7 × 2 = 14 marks, compulsory)

[[GU T-11680 Solutions]] · [[NN - Home]]

**How to use this file.** Q1 is compulsory: all seven parts, 2 marks each. Each answer below is built to **fill one full answer-sheet page** (about 220-280 words plus one small diagram or table). Write it in this order: definition → explanation → diagram or table → 3-4 key points → example → one-line conclusion. All numbers come from the topic notes and were re-checked in Python.

---

## Q1(a) What is a neural network? (2 marks)

> [!question] Q1(a) · 2 marks (exact wording from the paper)
> What is a neural network?

*Page plan: one page: definition · explanation · diagram · key points · example · conclusion.*

**Definition.** A **neural network** (Artificial Neural Network, ANN) is an information-processing system inspired by the human brain. It consists of a large number of simple processing elements called **neurons**, connected by **weighted links** and working **in parallel**. It learns a task from examples by adjusting these weights instead of being explicitly programmed.

**Explanation.** Each neuron receives several inputs, multiplies each input by the weight of its connection, adds the products together with a bias, and passes the sum through an activation function to produce its output: **y = f(b + Σxᵢwᵢ)**. Neurons are arranged in layers: an input layer that receives data, one or more hidden layers that extract features, and an output layer that gives the answer. During training a learning rule compares the output with the correct answer and changes the weights to reduce the error, so the knowledge of the network ends up stored in its weights.

> [!example] Draw this
~~~
   INPUT LAYER        HIDDEN LAYER        OUTPUT LAYER
     x₁ ○──────┬──────► ○ Z₁ ──────┬──────► ○ Y ──► y
               ╲╱ weights wᵢⱼ      ╲╱ weights vⱼ
     x₂ ○──────┴──────► ○ Z₂ ──────┘
   each neuron:  y = f( b + Σ xᵢwᵢ )
~~~

**Key points.**
- Made of many simple, interconnected neurons that work in parallel.
- Knowledge is stored in the connection weights, not in a program.
- Learns from examples and **generalises** to inputs it has never seen.
- Tolerant of noise and of damage to a few neurons (fault tolerant).

**Example.** A network trained on thousands of scanned postal codes learns to read the handwritten digits of people who were never in its training set.

**Conclusion.** A neural network is a brain-inspired, parallel computing model that learns from data by adjusting its weights.

---

## Q1(b) Explain Hebb network for AND. (2 marks)

> [!question] Q1(b) · 2 marks (exact wording from the paper)
> Explain Hebb network for AND.

*Page plan: one page: definition · rule · architecture · full training table · test · key points · conclusion.*

**Definition.** A **Hebb network** is a single-layer network (inputs + bias → one output) trained by the **Hebb rule**: "when two connected units are active together, strengthen the connection" (Hebb, 1949). During training the output is set to the target t, so **wᵢ(new) = wᵢ(old) + xᵢt** and **b(new) = b(old) + t**, starting from zero weights, in one pass.

**Explanation.** For AND we use **bipolar** data (+1/−1), because with binary data a target of 0 gives Δw = x·0 = 0 and the net learns nothing from three of the four rows. Bipolar AND: (1, 1) → 1; (1, −1) → −1; (−1, 1) → −1; (−1, −1) → −1.

> [!example] Draw this
~~~
  x₁ ──w₁──┐
  x₂ ──w₂──┼──► [ Y ] ──► y        Δwᵢ = xᵢ t ,  Δb = t
  1  ──b───┘
~~~

| x₁ | x₂ | b input | t | Δw₁ = x₁t | Δw₂ = x₂t | Δb = t | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 1 | −1 | 1 | −1 | −1 | 1 | −1 | 0 | 2 | 0 |
| −1 | 1 | 1 | −1 | 1 | −1 | −1 | 1 | 1 | −1 |
| −1 | −1 | 1 | −1 | 1 | 1 | −1 | **2** | **2** | **−2** |

**Final weights: w₁ = 2, w₂ = 2, b = −2.** Test with y_in = −2 + 2x₁ + 2x₂: (1, 1) → 2 → +1 ✓; (1, −1) → −2 → −1 ✓; (−1, 1) → −2 → −1 ✓; (−1, −1) → −6 → −1 ✓. Decision line: x₁ + x₂ = 1.

**Key points.**
- One epoch, no learning rate, no error calculation.
- Final weights = Σ x·t and b = Σ t, so the order of patterns does not matter.
- Bipolar data is essential; binary AND gives (1, 1, 1) and 3 rows wrong.

**Conclusion.** In one pass the Hebb net learns bipolar AND as w = (2, 2), b = −2, and all four rows are correct.

---

## Q1(c) Define unsupervised Learning. (2 marks)

> [!question] Q1(c) · 2 marks (exact wording from the paper)
> Define unsupervised Learning.

*Page plan: one page: definition · explanation · diagram · comparison table · key points · example · conclusion.*

**Definition.** **Unsupervised learning** (learning without a teacher, or self-organisation) is learning in which the network is given **only input patterns, with no desired (target) output**. It adjusts its weights from the regularities in the inputs (similarity, correlation, statistics) and forms its own groups or features.

**Explanation.** Because there is no target, there is **no error signal**. Instead, the network uses a rule that depends only on the input and its own response: inputs that occur together strengthen their connections (**Hebbian rule**), or output neurons compete and only the winner moves towards the input (**competitive / winner-take-all rule**). After training, similar inputs produce the same output, so the network has discovered **clusters**; we give meaning to each cluster afterwards.

> [!example] Draw this
~~~
                    ┌────────────────┐
   input x ────────►│ NEURAL NETWORK │────────► output y (cluster / feature)
                    │   weights W    │
                    └───────▲────────┘
                            │ weights adjusted from the INPUT only
                            │ (no target d, no error signal)
~~~

| Basis | Supervised | Unsupervised |
|---|---|---|
| Target given? | Yes (labelled data) | No |
| Error signal | d − y | None |
| Learns | Input → output mapping | Clusters, features |
| Rules | Perceptron, delta, backprop | Hebbian, competitive |

**Key points.**
- Needs only raw data, which is cheap to collect.
- Discovers structure but cannot name it.
- Weights change from input statistics only.

**Example (competitive rule, η = 0.5).** Two neurons with w₁ = (0.8, 0.2) and w₂ = (0.2, 0.8); input x = (0.9, 0.1). Squared distances: 0.02 and 0.98, so neuron 1 wins and moves towards x: w₁ = w₁ + 0.5(x − w₁) = **(0.85, 0.15)**. Neuron 1 becomes the "class of x".

**Conclusion.** Unsupervised learning finds groups in unlabelled data without any teacher.

---

## Q1(d) What is Hebbian Learning Rule? (2 marks)

> [!question] Q1(d) · 2 marks (exact wording from the paper)
> What is Hebbian Learning Rule.

*Page plan: one page: statement · explanation · diagram · table of cases · key points · worked example · conclusion.*

**Statement.** The **Hebbian learning rule** changes each weight in proportion to the product of its input and the neuron's actual output: **Δwᵢ = c · o · xᵢ**, where **o = f(wᵀx)** and c is a positive learning constant. In Zurada's general learning rule the learning signal is **r = o**.

**Explanation.** It is the mathematical form of Hebb's postulate (1949): "cells that fire together, wire together". When the input (pre-synaptic) and output (post-synaptic) neurons are active together, the connection between them is strengthened. If the input and output have the same sign, the product is positive and the weight grows; if they have opposite signs, it shrinks. Because no desired output is used, the rule is **unsupervised**, and it uses only the two connected units, so it is **local**.

> [!example] Draw this
~~~
   x ──(w)──► Σ ──► f ──► o
         ▲                │
         └── Δw = c·o·x ◄─┘     (no target d anywhere)
~~~

| Input | Output | Bipolar product x·o | Effect on w |
|---|---|---|---|
| +1 | +1 | +1 | increase |
| −1 | −1 | +1 | increase |
| +1 | −1 | −1 | decrease |
| −1 | +1 | −1 | decrease |

**Key points.**
- Unsupervised, local, feedforward; weights start small (near 0).
- Weights change on every input, right or wrong.
- Bipolar data is preferred: a 0 makes the product 0.
- Without a decay term, weights can grow without bound.

**Example.** w¹ = [1, −1, 0, 0.5], x₁ = [1, −2, 1.5, 0], c = 1, sgn activation: net = 1 + 2 + 0 + 0 = 3, o = sgn(3) = +1, so w² = w¹ + x₁ = **[2, −3, 1.5, 0.5]**.

**Conclusion.** Hebbian learning strengthens connections between co-active units: Δw = c·o·x.

---

## Q1(e) Describe Adaptive Linear Neuron. (2 marks)

> [!question] Q1(e) · 2 marks (exact wording from the paper)
> Describe Adaptive Linear Neuron.

*Page plan: one page: definition · explanation · diagram · first-update table · key points · conclusion.*

**Definition.** **Adaline (ADAptive LINear NEuron / Element)** is a single neuron with bipolar inputs and output, a bias, and adjustable weights, introduced by **Widrow and Hoff in 1960**. During training it uses its **linear output y_in = b + Σxᵢwᵢ** and corrects its weights by the **delta (LMS) rule Δwᵢ = α(t − y_in)xᵢ**, Δb = α(t − y_in). In testing it passes y_in through a bipolar step.

**Explanation.** The perceptron only knows whether its stepped output is right or wrong. Adaline measures **how far** the net input is from the target, before the step, and corrects every weight in proportion to that error. This is gradient descent on the squared error **E = (t − y_in)²**, so even correctly classified patterns that lie close to the boundary still move the weights. With a small α, the weights settle at the least-squares best fit, even for data that are not separable.

> [!example] Draw this
~~~
   x₁ ──w₁──┐
   x₂ ──w₂──┼──► y_in = b + Σxᵢwᵢ ──► step ──► y      (testing)
   1  ──b───┘         │
                      └─► t − y_in ──► Δw = α(t − y_in)x   (training)
~~~

**First two updates, bipolar OR (w₁ = w₂ = b = 0.1, α = 0.1):**

| Pattern (x₁, x₂), t | y_in | t − y_in | Δw₁ | Δw₂ | Δb | w₁ | w₂ | b | E |
|---|---|---|---|---|---|---|---|---|---|
| (1, 1), 1 | 0.3 | 0.7 | 0.07 | 0.07 | 0.07 | 0.17 | 0.17 | 0.17 | 0.49 |
| (1, −1), 1 | 0.17 | 0.83 | 0.083 | −0.083 | 0.083 | 0.253 | 0.087 | 0.253 | 0.6889 |

**Key points.**
- Identity activation in training, bipolar step in testing.
- Updates on every pattern; minimises squared error.
- Still one straight-line boundary, so no XOR; many Adalines form **Madaline**.

**Example (application).** Adaline adaptive filters cancel echo on telephone lines.

**Conclusion.** Adaline is a linear neuron trained by gradient descent on squared error (the LMS rule).

---

## Q1(f) Explain Correlation Learning Rule. (2 marks)

> [!question] Q1(f) · 2 marks (exact wording from the paper)
> Explain Correlation Learning Rule.

*Page plan: one page: statement · explanation · diagram · comparison table · key points · worked example · conclusion.*

**Statement.** The **correlation learning rule** changes each weight in proportion to the product of its input and the **desired** output: **Δwᵢⱼ = c · dᵢ · xⱼ**, i.e. w(new) = w(old) + c·d·x. The learning signal is **r = d**, and the weights normally start at zero.

**Explanation.** It is the Hebbian rule with the actual output o replaced by the teacher's target d, so it is **supervised**. If an input and the target have the same sign, the weight grows; if they have opposite signs, it shrinks. Starting from zero, after one pass the weight vector is **w = c Σₚ dₚxₚ**, the cross-correlation between inputs and targets, which gives the rule its name. No output and no error are computed during training, so the order of the patterns does not matter.

> [!example] Draw this
~~~
   x ──(w)──► Σ ──► f ──► o     (o not used in training)
         ▲
         └── Δw = c · d · x ◄── d (teacher)
~~~

| Basis | Hebbian rule | Correlation rule |
|---|---|---|
| Formula | Δw = c·o·x | Δw = c·d·x |
| Learning signal r | Actual output o | Desired output d |
| Type | Unsupervised | Supervised |
| Initial weights | Small random | Zero |

**Key points.**
- Supervised, one pass, no error term; weights change for every pattern.
- The Hebb net of Unit II (Δw = x·t, Δb = t) is this rule with c = 1.
- It is the storage rule of associative memories: W = Σ sᵀt.

**Example.** w¹ = [1, −1, 0, 0.5], x₁ = [1, −2, 1.5, 0], d₁ = −1, c = 1: w = [1, −1, 0, 0.5] − [1, −2, 1.5, 0] = **[0, 1, −1.5, 0.5]**.

**Conclusion.** The correlation rule stores the input-target correlation: Δw = c·d·x.

---

## Q1(g) What do you understand by Bidirectional Associative Memory? (2 marks)

> [!question] Q1(g) · 2 marks (exact wording from the paper)
> What do you understand by Bidirectional Associative Memory?

*Page plan: one page: definition · explanation · diagram · recall conditions · worked recall table · key points · conclusion.*

**Definition.** **Bidirectional Associative Memory (BAM)**, proposed by **Kosko (1988)**, is a two-layer, **recurrent, hetero-associative** network: an X-layer (n units) and a Y-layer (m units) fully connected by a weight matrix W (n × m). Signals go X → Y through W and back Y → X through **Wᵀ** until both layers stop changing. Training (bipolar): **W = Σₚ sᵀ(p) t(p)**.

**Explanation.** A stored pair can be recalled from **either side**: give x and get its partner y, or give y and get x. Because the signals bounce between the layers, a noisy input is cleaned step by step until the pair is stable (a "resonant" pair).

> [!example] Draw this
~~~
   X-layer (n units)            Y-layer (m units)
   x₁ ○ ───────── W ─────────► ○ y₁
   x₂ ○ ◄──────── Wᵀ ───────── ○ y₂
   x₃ ○       (forward and backward until stable)
~~~

**Recall conditions.** Forward: y_inⱼ = Σᵢ xᵢwᵢⱼ, yⱼ = +1 if y_inⱼ > 0, unchanged if 0, −1 if < 0. Backward: x_inᵢ = Σⱼ wᵢⱼyⱼ, with the same rule.

**Example.** Store (1, −1, 1) ↔ (1, −1) and (−1, 1, −1) ↔ (−1, 1); present noisy x = (1, −1, −1):

| Pass | Net input | Output |
|---|---|---|
| X → Y | y_in = (2, −2) | y = (1, −1) |
| Y → X | x_in = (4, −4, 4) | x = (1, −1, 1), corrected |
| X → Y | y_in = (6, −6) | y = (1, −1): stable |

**Key points.**
- Same W both ways; a zero net input keeps the previous state.
- Energy E = −xWyᵀ never increases, so recall always settles.
- Capacity is limited to about min(n, m) pairs.

**Conclusion.** BAM recalls a stored pair in either direction by bouncing signals between two layers until they agree.

---
Next: [[GU T-11680 Units I-II (Q2-Q5)]] · [[GU T-11680 Solutions]] · [[NN - Home]]
