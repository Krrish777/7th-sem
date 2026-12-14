---
type: "paper-solution"
subject: "Neural Networks"
paper_date: 2026-11-21
section: "Q1 Short Answers"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
  - "past-paper"
---

# PU 2026-11-21 · Q1 Short Answers (7 × 2 marks, compulsory)

[[NN Pre-University 2026-11-21 Solutions]] · [[NN - Home]]

**How to use this file.** Each 2-mark answer below is built to **fill one full answer-sheet page** (about 200-250 words plus one small diagram or table). Write it in this order: definition (2-3 lines) → explanation (4-6 lines) → small diagram or table → 3-4 key points → example → one-line conclusion. All numbers come from the main solutions file or were computed in Python.

---

## Q1(a) Functional equivalence of a biological neuron and an artificial neuron (2 marks)

> [!question] Q1(a) · 2 marks · CO1 (exact wording from the paper)
> State the functional equivalence between biological neuron components (soma, dendrite, axon, synapse) and artificial neuron elements.

*Page plan: one page: definition · explanation · mapping table · diagram · key points · worked example · conclusion.*

**Definition.** Functional equivalence means that every part of the artificial neuron does the **same job** as a part of the biological neuron. The biological neuron works with chemicals and electrical spikes; the artificial neuron does the same computation with numbers: weighted summation followed by a threshold decision.

**Explanation.** A biological neuron receives signals at its dendrites from thousands of other neurons. Each signal crosses a synapse, whose strength scales it up or down (excitatory or inhibitory). The soma adds all the incoming potentials, and if the total crosses the firing threshold (about −55 mV against a −70 mV resting potential), the axon hillock fires an all-or-none spike that the axon carries to the next neurons. The artificial neuron copies these steps one for one.

| Biological component | Function in the brain | Artificial equivalent |
|---|---|---|
| **Dendrites** | Receive signals from other neurons | **Inputs** x₁ … xₙ |
| **Synapse** | Junction whose strength scales the signal (excitatory/inhibitory) | **Weights** w₁ … wₙ (positive/negative) |
| **Soma (cell body)** | Adds incoming signals; fires if above threshold | **Summing junction** y_in = b + Σxᵢwᵢ and **threshold / activation function** f |
| **Axon** | Carries the output spike to other neurons | **Output** y = f(y_in) |
| **Change in synaptic strength** | Learning and memory | **Weight update** during training |

~~~
 x₁ ─w₁─┐                         (dendrites → synapses → soma → axon)
 x₂ ─w₂─┼──► [ Σ  + b ] ──► [ f ] ──► y
 x₃ ─w₃─┘      soma           firing     axon
~~~

**Key points.**
- **Excitatory vs inhibitory synapse** = positive vs negative weight.
- **Firing threshold θ** = the bias with its sign flipped (b = −θ).
- **All-or-none spike** = step activation; **firing rate** = sigmoid activation.
- Learning in the brain changes synapse strengths; learning in an ANN changes the weights.

**Example.** x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35: y_in = 0.35 + 0.08 + 0.18 − 0.08 = **0.53** ≥ 0, so the neuron "fires" (step output 1). The third input has a negative (inhibitory) weight, so it **reduced** the sum by 0.08, exactly like an inhibitory synapse.

**Conclusion.** The artificial neuron keeps the brain's computation (weigh, add, compare with a threshold, fire) and drops the chemistry.

---

## Q1(b) Binary sigmoid vs bipolar sigmoid (2 marks)

> [!question] Q1(b) · 2 marks · CO2 (exact wording from the paper)
> Differentiate between binary sigmoidal and bipolar sigmoidal activation functions with their mathematical expressions and ranges.

*Page plan: one page: definition · explanation · comparison table · graphs · value table · key points · example · conclusion.*

**Definition.** A **sigmoid** is a smooth, S-shaped, continuous and differentiable activation function. The **binary sigmoid** (logistic function) squashes any net input into (0, 1); the **bipolar sigmoid** squashes it into (−1, 1).

**Explanation.** Both turn the hard step of the perceptron into a smooth curve, so a small change in a weight gives a small change in output; this is what allows gradient-based learning (delta rule, backpropagation). λ is the **steepness parameter**: a larger λ makes the curve closer to a step. The binary form suits 0/1 data, the bipolar form suits −1/+1 data and is zero-centred.

| | Binary sigmoid (logistic) | Bipolar sigmoid |
|---|---|---|
| Formula | f(x) = 1 / (1 + e^(−λx)) | f(x) = (1 − e^(−λx)) / (1 + e^(−λx)) = tanh(λx/2) |
| Range | **(0, 1)** | **(−1, 1)** |
| Value at x = 0 | 0.5 | 0 |
| Derivative | f′ = λ f (1 − f) | f′ = (λ/2)(1 + f)(1 − f) |
| Used with | Binary data (0/1) | Bipolar data (−1/+1) |

~~~
 1 ┤        ______ binary          1 ┤        ______ bipolar
0.5┤      /                         0 ┼──────/──────
 0 ┤____/                          -1 ┤____/
~~~

**Values (λ = 1):**

| x | −2 | −1 | 0 | 1 | 2 |
|---|---|---|---|---|---|
| Binary sigmoid | 0.1192 | 0.2689 | 0.5 | 0.7311 | 0.8808 |
| Bipolar sigmoid | −0.7616 | −0.4621 | 0 | 0.4621 | 0.7616 |

**Key points.**
- Bipolar sigmoid = 2 × (binary sigmoid) − 1.
- Maximum slope at x = 0: λ/4 for binary, λ/2 for bipolar.
- Both saturate for large |x|, so the slope approaches 0 there.
- Both derivatives are computed from the output f itself, which makes backpropagation cheap.

**Example.** For y_in = 0.53 (λ = 1): binary sigmoid = 1/(1 + 0.5886) = **0.6295**; bipolar sigmoid = 0.4114/1.5886 = **0.2590**. Check: 2 × 0.6295 − 1 = 0.2590 ✓.

**Conclusion.** Both are continuous and differentiable, which is why backpropagation uses them; choose the one whose range matches the data.

---

## Q1(c) Why a single-layer perceptron cannot solve XOR (2 marks)

> [!question] Q1(c) · 2 marks · CO1 (exact wording from the paper)
> Explain why a single-layer perceptron cannot solve the XOR logic problem.

*Page plan: one page: definition · explanation · diagram with proof · key points · hidden-layer fix table · conclusion.*

**Definition.** Two classes are **linearly separable** if one straight line (a hyperplane in higher dimensions) puts all points of one class on one side and all points of the other class on the other side. A single-layer perceptron can learn only linearly separable problems.

**Explanation.** A single-layer perceptron outputs 1 when w₁x₁ + w₂x₂ + b > 0, so its decision boundary is **one straight line**. XOR outputs 1 for (0,1) and (1,0), and 0 for (0,0) and (1,1): the two classes sit on opposite diagonals of the square, and **no single line separates them** (XOR is not linearly separable).

~~~
 x₂                     Proof by contradiction:
 1 ┤ (0,1)=1   (1,1)=0   (0,0)→0 : b ≤ 0
   │                      (1,0)→1 : w₁ + b > 0
 0 ┤ (0,0)=0   (1,0)=1   (0,1)→1 : w₂ + b > 0
   └──────────────── x₁   (1,1)→0 : w₁ + w₂ + b ≤ 0
~~~

Adding the 2nd and 3rd: w₁ + w₂ + 2b > 0, so w₁ + w₂ + b > −b ≥ 0, which contradicts the 4th. So no weights exist.

**Key points.**
- One neuron = one line; XOR needs two lines (a band).
- The perceptron convergence theorem does not apply: on XOR the weights keep changing every epoch.
- Minsky & Papert (1969) made this famous, which led to the first "AI winter".
- **Fix:** add a hidden layer: XOR = (x₁ AND NOT x₂) OR (NOT x₁ AND x₂).

**Example (two-layer fix, M-P units):** z₁ = x₁ AND NOT x₂ (w = 1, −1; θ = 1), z₂ = NOT x₁ AND x₂ (w = −1, 1; θ = 1), y = z₁ OR z₂ (w = 1, 1; θ = 1).

| x₁ x₂ | z₁ | z₂ | y | XOR |
|---|---|---|---|---|
| 0 0 | 0 | 0 | 0 | 0 ✓ |
| 0 1 | 0 | 1 | 1 | 1 ✓ |
| 1 0 | 1 | 0 | 1 | 1 ✓ |
| 1 1 | 0 | 0 | 0 | 0 ✓ |

**Conclusion.** XOR is not linearly separable, so it needs at least one hidden layer.

---

## Q1(d) Perceptron learning rule vs delta learning rule (2 marks)

> [!question] Q1(d) · 2 marks · CO2 (exact wording from the paper)
> State the difference between Perceptron Learning Rule and Delta Learning Rule.

*Page plan: one page: definitions · explanation · comparison table · key points · worked example · conclusion.*

**Definition.** The **perceptron rule** (Rosenblatt, 1958) changes the weights only when the thresholded output is wrong. The **delta rule** (Widrow-Hoff / LMS, 1960) changes the weights in proportion to the error measured on the continuous net input, so that the mean squared error is minimised by gradient descent.

**Explanation.** The perceptron only knows "right or wrong", so it stops as soon as every pattern is on the correct side of the line. The delta rule knows "how wrong", so it keeps moving the line towards the position that best fits all patterns in the least-squares sense.

| Basis | Perceptron rule | Delta (Widrow-Hoff / LMS) rule |
|---|---|---|
| Update | Δw = η (t − y) x, using the **thresholded output** y | Δw = η (t − y_in) x, using the **net input** y_in (continuous) |
| When weights change | Only when the output is wrong | On every pattern (error is rarely exactly 0) |
| Activation | Hard limiter (step) | Linear / differentiable |
| Goal | Find *any* separating line | **Minimise mean squared error** (gradient descent) |
| Convergence | Guaranteed only if linearly separable | Converges to least-squares solution even if not separable |
| Used in | Perceptron | Adaline, Madaline; basis of backpropagation |

**Key points.**
- Perceptron error is discrete (0 or ±2 for bipolar); delta error is a real number.
- The delta rule is derived from E = (t − y_in)²; the perceptron rule has no explicit cost.
- The delta rule generalises to the backpropagation rule for multilayer networks.

**Example (same pattern, both rules).** x = (1, 1), t = 1, w₁ = w₂ = b = 0.1, η = 0.2: y_in = 0.1 + 0.1 + 0.1 = 0.3.
- Perceptron: y = 1 = t → **no change**.
- Delta: t − y_in = 0.7 → Δw₁ = 0.2 × 0.7 × 1 = **0.14** → w₁ = 0.24.

**Conclusion.** The perceptron rule corrects mistakes; the delta rule minimises the size of the error.

---

## Q1(e) Purpose of the momentum term (α) in backpropagation (2 marks)

> [!question] Q1(e) · 2 marks · CO2, CO5 (exact wording from the paper)
> What is the purpose of the Momentum term (α) in the Backpropagation learning algorithm?

*Page plan: one page: definition · formula · explanation · diagram · numeric table · key points · conclusion.*

**Definition.** Momentum adds a fraction α of the **previous weight change** to the current one:
**Δw(t+1) = η δ z + α Δw(t)**, with 0 < α < 1 (typically 0.9).

**Explanation.** Plain gradient descent uses only the current gradient, so on a long flat slope it crawls and in a narrow valley it zig-zags from wall to wall. Momentum gives each weight a "velocity": steps in a consistent direction keep adding up, and steps that flip sign cancel each other, like a heavy ball rolling down the error surface.

~~~
  without momentum            with momentum (α = 0.9)
   \/\/\/\/\/ → min          \__________ → min
   zig-zag across valley       smooth path along the valley
~~~

**Effect on the step size (computed: η δ z = 0.05 every step, α = 0.9):**

| Step | 1 | 2 | 3 | 4 | 5 | 6 | limit |
|---|---|---|---|---|---|---|---|
| Δw, same-sign gradient | 0.05 | 0.095 | 0.1355 | 0.172 | 0.2048 | 0.2343 | 0.05/(1 − 0.9) = 0.5 |
| Δw, gradient sign flips each step | 0.05 | −0.005 | 0.0455 | −0.009 | 0.0419 | −0.0123 | backward steps almost cancelled |

**Key points.**
- It **speeds up** learning on flat regions of the error surface, because consecutive steps in the same direction add up (up to 10× for α = 0.9).
- It **damps oscillation** in narrow valleys, because steps that alternate in sign cancel out.
- It helps the network **roll past small local minima** instead of stopping in them.
- It allows a smaller η without slow training.

**Conclusion.** Momentum makes backpropagation faster and more stable by letting the previous update carry over into the next one.

---

## Q1(f) Auto-associative vs hetero-associative memory (2 marks)

> [!question] Q1(f) · 2 marks · CO6 (exact wording from the paper)
> Define Auto-associative memory and distinguish it from Hetero-associative memory.

*Page plan: one page: definitions · explanation · diagram · comparison table · key points · example · conclusion.*

**Definition.** **Auto-associative memory** stores patterns and recalls the **same** pattern from a noisy or incomplete version of it (input vector = output vector type, s = t). **Hetero-associative memory** recalls a **different, associated** pattern (s ≠ t).

**Explanation.** Both are single-layer networks trained in one pass with the Hebb (outer-product) rule, and both recall by computing y_in = x W and taking the sign. The difference is what is stored against what: an auto-associative net pairs a pattern with itself (pattern completion), a hetero-associative net pairs one pattern with another (mapping).

~~~
 AUTO:   x (n) ──► [ W  n × n ] ──► y (n)  ≈ x itself   (noisy "A" → clean "A")
 HETERO: x (n) ──► [ W  n × m ] ──► y (m)  = partner   (name → phone number)
~~~

| Basis | Auto-associative | Hetero-associative |
|---|---|---|
| Stored pair | s : s | s : t |
| Input/output size | n = n | n ≠ m possible |
| Weight matrix | W = Σ sᵀs (square n × n, symmetric) | W = Σ sᵀt (n × m) |
| Use | Pattern completion, noise removal | Mapping (e.g. name → phone number) |

**Key points.**
- Both are content-addressable: recall is by content, not by address.
- Auto W is square and symmetric (often with the diagonal set to 0); hetero W is rectangular.
- Both tolerate a few missing (0) or mistaken (sign-flipped) components.

**Example.** Auto: s = (1, −1, 1, −1) gives a 4 × 4 W = sᵀs; the mistaken input (−1, −1, 1, −1) gives y_in = (2, −2, 2, −2) → (1, −1, 1, −1): the stored pattern is recalled. Hetero: (1, −1, 1) → (1, −1) and (−1, 1, −1) → (−1, 1) give a 3 × 2 W; testing (1, −1, 1) gives y_in = (6, −6) → (1, −1) ✓.

**Conclusion.** Auto-associative memory completes a pattern; hetero-associative memory maps it to its partner.

---

## Q1(g) BAM and its recall conditions (2 marks)

> [!question] Q1(g) · 2 marks · CO6 (exact wording from the paper)
> What is Bidirectional Associative Memory (BAM)? State its forward and backward recall activation conditions.

*Page plan: one page: definition · diagram · training rule · forward and backward recall conditions · example · key points · conclusion.*

**Definition.** **Bidirectional Associative Memory** (Kosko, 1988) is a two-layer, **recurrent** hetero-associative network: X-layer (n units) and Y-layer (m units) fully connected with weight matrix W (n × m). Signals go X → Y through W and back Y → X through Wᵀ until both layers stop changing. Training: W = Σ sᵀ(p) t(p) (bipolar).

~~~
   X-layer (n units)            Y-layer (m units)
   x₁ ○ ───────── W ─────────► ○ y₁
   x₂ ○ ◄──────── Wᵀ ───────── ○ y₂
   x₃ ○        (forward and backward until stable)
~~~

**Recall conditions.**
- **Forward recall (X → Y):** y_in_j = Σᵢ xᵢ wᵢⱼ, and
  yⱼ = +1 if y_in_j > 0; yⱼ (unchanged) if y_in_j = 0; −1 if y_in_j < 0.
- **Backward recall (Y → X):** x_in_i = Σⱼ yⱼ wᵢⱼ (i.e. using Wᵀ), and
  xᵢ = +1 if x_in_i > 0; xᵢ (unchanged) if x_in_i = 0; −1 if x_in_i < 0.
- Stop when neither layer changes (a stable, resonant pair).

**Example.** Store (1, −1, 1) ↔ (1, −1) and (−1, 1, −1) ↔ (−1, 1). Present the noisy x = (1, −1, −1):

| Pass | Net input | Output |
|---|---|---|
| X → Y | y_in = (2, −2) | y = (1, −1) |
| Y → X | x_in = (4, −4, 4) | x = (1, −1, 1), corrected |
| X → Y again | y_in = (6, −6) | y = (1, −1): no change → stable |

**Key points.**
- Same W both ways (W forward, Wᵀ backward), so no extra training.
- A zero net input keeps the previous state, which keeps the network stable.
- Kosko showed the energy E = −X W Yᵀ never increases, so recall always settles.

**Conclusion.** BAM recalls an associated pair in either direction by bouncing signals between the two layers until they resonate.

---
Previous: [[NN Pre-University 2026-11-21 Solutions]] · Next: [[PU 2026-11-21 Section A (Unit I)]] · [[NN - Home]]
