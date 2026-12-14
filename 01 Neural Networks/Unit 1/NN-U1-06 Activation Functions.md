---
type: "topic"
subject: "Neural Networks"
unit: 1
syllabus_topics:
  - "Models of Artificial Neuron & activation functions"
priority: "P2 — high"
past_paper_count: 2
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit I · Topic 6: Activation Functions (exam-answer format)

*[outside prof's notes]: Sivanandam & Deepa ch. 2, Zurada ch. 2, Haykin ch. 1, Fausett ch. 1* · [[NN-U1 - Quick Revision]] · [[NN - Home]]

> [!warning] PRIORITY 2 — asked in one of the two real papers.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - PU Q1(b) Binary vs bipolar sigmoid [2]
> - PU Q2(b) Identity, step, sigmoid, tanh, ReLU; continuity, differentiability [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A is the idea in 2 minutes. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3–3½ pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**.

---

## Part A — Understand it
**Builds on:** [[NN-U1-05 Models of Artificial Neuron]]

**The problem.** The net input y_in = b + Σ xᵢwᵢ can be any real number, from very negative to very positive. A real neuron, though, either fires or stays quiet, and its firing rate levels off. Worse, if each neuron simply passed y_in on unchanged, a whole network of them would be no more powerful than one neuron. Something has to turn y_in into a useful output.

**The core idea.** The **activation function** f does this: y = f(y_in). It does three jobs. It **bounds** the output to a fixed range (such as {0, 1}, (0, 1) or (−1, 1)). It adds **non-linearity**, so extra layers add real power. And, when it is smooth, it has a **derivative**, which gradient-based learning (backpropagation) needs.

**How it works inside.** The **step** functions (binary and bipolar) compare y_in with a threshold θ and output one of two values — this copies all-or-none firing and is used by the MP neuron, the Hebb net and the perceptron. **Identity** passes y_in through unchanged (Adaline uses it during training) and **ramp** is identity clipped to [0, 1]. The **sigmoids** are smooth S-curves: the binary sigmoid 1/(1 + e^(−λx)) runs from 0 to 1, while the bipolar sigmoid and **tanh** run from −1 to 1. Their steepness λ controls how sharp the S is; as λ grows the sigmoid approaches a step.

**Why it works.** Without a non-linear f, two layers compute W₂(W₁x) = (W₂W₁)x — just one matrix, so depth adds nothing and XOR stays out of reach. A smooth f gives a slope that tells learning which way to move each weight, and the sigmoid's slope is cheap to compute from its own output: **f′ = λf(1 − f)**. For the standard example y_in = 0.53, the binary sigmoid gives 0.6295 and its slope is 0.2332.

**Where it breaks.** Step functions have no usable derivative (zero everywhere except at the jump), so gradient methods cannot train them. Sigmoids **saturate**: for large |y_in| their slope is almost zero, so learning slows down in those regions. The binary sigmoid is also not centred on zero, which can slow training compared with tanh.

---

## Part B — 14-mark answer (about 7–8 pages)

**Likely questions [predicted]:** "What is an activation function? Explain different activation functions with graphs." · "For x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35, find the output using binary and bipolar sigmoid." · "Derive the derivative of the binary sigmoid function." · **Asked:** "Describe various activation functions used in neural networks: Identity, Binary Step, Bipolar Step, Sigmoidal, Hyperbolic Tangent, and ReLU. Discuss the mathematical properties, continuity, and differentiability essential for gradient-based training." [Pre-University 21-11-2026, Q2(b), 7 marks] · "Differentiate between binary sigmoidal and bipolar sigmoidal activation functions with their mathematical expressions and ranges." [Pre-University 21-11-2026, Q1(b), 2 marks]

**Page plan**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Why needed (3 reasons) · Diagram 1 (where f sits) |
| 2 | Identity, binary step, bipolar step — formula, range, graph, use |
| 3 | Ramp, binary sigmoid, bipolar sigmoid — formula, range, graph, use |
| 4 | tanh, ReLU — formula, range, graph, use · effect of λ · sample-values table |
| 5 | Derivatives with the sigmoid derivation · saturation: slope table and Diagram 2 (bell curve) · summary table |
| 6 | Worked numerical (y_in = 0.53, all functions + slopes) |
| 7 | Choosing a function (Diagram 3) · Characteristics · Advantages/limitations table |
| 7½–8 | Applications · Comparison table · Conclusion |

### 1. Introduction
- A neuron's net input y_in can be any real number. Real neurons, however, either fire or don't, and their firing rate saturates.
- The **activation function** (also called **transfer function** or **squashing function**) models this: it maps y_in to the output signal.
- The choice of activation decides what the neuron can represent and how it can be trained.

### 2. Definition (draw a box around it)
> [!note] Definition
> An **activation function** f is a function applied to the net input y_in of a neuron to produce its output, **y = f(y_in)**. It decides whether, and how strongly, the neuron "fires", limits the output to a range, and introduces non-linearity into the network.

### 3. Why activation functions are needed
1. **Bounding (squashing):** keeps outputs in a fixed range such as {0, 1}, (0, 1) or (−1, 1), so signals don't grow without limit layer after layer.
2. **Non-linearity:** if every neuron were linear, two layers would give W₂(W₁x) = (W₂W₁)x — one matrix, i.e., **one linear layer**. Depth would add nothing and problems like XOR could not be solved.
3. **Differentiability:** smooth functions (sigmoid, tanh) have a derivative, which backpropagation uses to know how to change each weight.

> [!example] ✏️ Draw this (Diagram 1: where the activation function sits)
~~~
  x₁ ──(w₁)──┐
  x₂ ──(w₂)──┼──► [ Σ : y_in = b + Σxᵢwᵢ ] ──► [ ACTIVATION f ] ──► y = f(y_in)
  x₃ ──(w₃)──┘                                  (step / sigmoid / …)
~~~

### 4. Types of activation functions (write each: formula → range → graph → use)
**λ** = steepness parameter (λ > 0); **θ** = threshold.

**(1) Identity (linear) function** — f(x) = x for all x. Range (−∞, ∞). Used in the **input layer** and in **Adaline training** (error on y_in).
> [!example] ✏️ Draw this (Graph 1: identity; label the axes, range and key points)
~~~
   f(x)
     │      ╱
     │    ╱      45° line through origin
   ──┼──╱──────► x
     │╱
~~~

**(2) Binary step function (with threshold θ)** — f(x) = 1 if x ≥ θ; 0 if x < θ. Range {0, 1}. Used in **MP neuron, perceptron** with binary outputs. Also called the **Heaviside** or threshold function.
> [!example] ✏️ Draw this (Graph 2: binary step; label the axes, range and key points)
~~~
   f(x)
    1 ┤        ●━━━━━━━━━
      │        ┃
    0 ┤━━━━━━━━○
      └────────┼────────► x
               θ
~~~

**(3) Bipolar step function (signum)** — f(x) = 1 if x ≥ θ; −1 if x < θ. Range {−1, 1}. Used in **Hebb net, perceptron, Adaline testing** with bipolar data.
> [!example] ✏️ Draw this (Graph 3: bipolar step; label the axes, range and key points)
~~~
   f(x)
   +1 ┤        ●━━━━━━━━━
      │        ┃
  ────┼────────┃────────► x
      │        ┃ θ
   −1 ┤━━━━━━━━○
~~~

**(4) Ramp function** — f(x) = 1 if x > 1; x if 0 ≤ x ≤ 1; 0 if x < 0. Range [0, 1]. A linear function clipped at both ends; a bounded linear unit.
> [!example] ✏️ Draw this (Graph 4: ramp; label the axes, range and key points)
~~~
   f(x)
    1 ┤          ●━━━━━━━
      │        ╱
      │      ╱
    0 ┤━━━━●
      └────┼─────┼──────► x
           0     1
~~~

**(5) Binary sigmoid (logistic / unipolar sigmoid)** — f(x) = 1 / (1 + e^(−λx)). Range (0, 1); f(0) = 0.5. Smooth S-curve; used in **backpropagation** networks with outputs between 0 and 1.
> [!example] ✏️ Draw this (Graph 5: binary sigmoid; label the axes, range and key points)
~~~
   f(x)
    1 ┤               ....━━━━
      │           ..''
  0.5 ┤- - - - - ●
      │       ..'
    0 ┤━━━━..''
      └─────────┼─────────► x
                0
~~~

**(6) Bipolar sigmoid** — f(x) = (1 − e^(−λx)) / (1 + e^(−λx)) = 2/(1 + e^(−λx)) − 1. Range (−1, 1); f(0) = 0. Used in backprop with bipolar data. With λ = 1 it equals **tanh(x/2)**.

**(7) Hyperbolic tangent (tanh)** — f(x) = (eˣ − e⁻ˣ) / (eˣ + e⁻ˣ). Range (−1, 1); f(0) = 0. Zero-centred S-curve, steeper than the bipolar sigmoid; common in **hidden layers**.
> [!example] ✏️ Draw this (Graph 6: tanh; label the axes, range and key points)
~~~
   f(x)
   +1 ┤               ....━━━━
      │            .''
    0 ┤- - - - - -●- - - - -     (passes through origin)
      │        .''
   −1 ┤━━━━...'
      └──────────┼─────────► x
~~~

**(8) ReLU (Rectified Linear Unit)** — f(x) = max(0, x), i.e. x for x > 0 and 0 for x ≤ 0. Range **[0, ∞)**. Continuous everywhere. Derivative **1 for x > 0, 0 for x < 0**; at x = 0 there is a corner with no derivative, so a **sub-gradient** (any value in [0, 1], in practice 0) is used. **Why it avoids vanishing gradients:** for positive inputs its slope is exactly 1, so the error signal passing back through many ReLU layers is not shrunk, whereas the binary sigmoid's slope is at most 0.25 and 5 sigmoid layers scale it by at most 0.25⁵ ≈ 0.00098. **Dying ReLU:** if a neuron's net input stays negative for every training input, its output and gradient are both 0, its weights never change again and the neuron is "dead". Cheap (one comparison); the default in hidden layers of deep networks.
> [!example] ✏️ Draw this (Graph 7: ReLU; label the axes, range and key points)
~~~
   f(x)
     │            ╱
     │          ╱     slope 1 for x > 0
     │        ╱
   ━━━━━━━━━━●──────► x
             0
   output 0 and slope 0 for x < 0
~~~

**Effect of λ (steepness):** larger λ → steeper S-curve; as λ → ∞ the binary sigmoid becomes the binary step. Example at y_in = 0.53: λ = 1 gives 0.6295; λ = 2 gives 0.7427 (closer to 1).

Sample values (λ = 1) to plot the curves accurately:

| x | −2 | −1 | 0 | 1 | 2 |
|---|---|---|---|---|---|
| Binary sigmoid | 0.1192 | 0.2689 | 0.5 | 0.7311 | 0.8808 |
| Bipolar sigmoid | −0.7616 | −0.4621 | 0 | 0.4621 | 0.7616 |
| tanh | −0.9640 | −0.7616 | 0 | 0.7616 | 0.9640 |
| ReLU | 0 | 0 | 0 | 1 | 2 |

### 5. Derivatives (needed for backpropagation)
**Derivation of the binary sigmoid derivative (write all steps):**
1. f(x) = (1 + e^(−λx))⁻¹
2. f′(x) = −1 · (1 + e^(−λx))⁻² · (−λe^(−λx)) = λe^(−λx) / (1 + e^(−λx))²
3. Split: f′(x) = λ · [1 / (1 + e^(−λx))] · [e^(−λx) / (1 + e^(−λx))]
4. The first bracket is f(x). The second is 1 − f(x), because 1 − 1/(1 + e^(−λx)) = e^(−λx)/(1 + e^(−λx)).
5. **f′(x) = λ f(x) [1 − f(x)]**

Why this is useful: the slope comes from the output already computed — no extra exponentials. The maximum slope is at x = 0, where f = 0.5 and f′ = λ × 0.25.

**Saturation — what the derivative tells us.** Learning changes a weight in proportion to the slope f′ at the neuron's net input. Away from 0 the sigmoid flattens, so its slope collapses:

| x | Binary sigmoid f(x) | Slope f(1 − f) | tanh slope 1 − f² |
|---|---|---|---|
| 0 | 0.5 | 0.25 | 1 |
| 1 | 0.7311 | 0.1966 | 0.4200 |
| 2 | 0.8808 | 0.1050 | 0.0707 |
| 5 | 0.9933 | 0.0066 | 0.0002 |

A neuron whose net input is around 5 learns about 38 times more slowly than one near 0 (0.25 / 0.0066): it is **saturated**. This is why weights are started small (so net inputs start near 0) and why deep sigmoid networks suffer from the **vanishing gradient** that ReLU avoids.

> [!example] ✏️ Draw this (Diagram 2: slope of the binary sigmoid, a bell curve)
~~~
  f′(x)
 0.25 ┤            ●             x = 0: f′ = 0.25 (maximum)
      │         ╱     ╲
0.105 ┤       ●         ●        x = ±2: f′ = 0.1050
      │    ╱               ╲
      │  ●                   ●   x = ±5: f′ = 0.0066 (saturated)
      └──┼────┼────┼────┼────┼──► x
        −5   −2    0    2    5
~~~
Label the peak 0.25 at x = 0 and the flat tails; write "saturation → slow learning" beside the tails.

**Bipolar sigmoid:** since bipolar f = 2·(binary sigmoid) − 1, the same steps give **f′(x) = (λ/2) [1 + f(x)] [1 − f(x)]**; maximum λ/2 at x = 0.
**tanh:** **f′(x) = 1 − f(x)²**.
**ReLU:** **f′(x) = 1 for x > 0, 0 for x < 0**; not defined at x = 0, where a sub-gradient (in practice 0) is used.

| # | Function | Formula | Range | Derivative | Used in |
|---|---|---|---|---|---|
| 1 | Identity | f(x) = x | (−∞, ∞) | 1 | Input layer, Adaline training |
| 2 | Binary step | 1 if x ≥ θ else 0 | {0, 1} | not defined at θ, 0 elsewhere | MP, perceptron |
| 3 | Bipolar step | 1 if x ≥ θ else −1 | {−1, 1} | not defined at θ, 0 elsewhere | Hebb, perceptron |
| 4 | Ramp | 1 if x > 1; x if 0 ≤ x ≤ 1; 0 if x < 0 | [0, 1] | 1 inside (0, 1), else 0 | Bounded linear |
| 5 | Binary sigmoid | 1 / (1 + e^(−λx)) | (0, 1) | λ f (1 − f) | Backprop |
| 6 | Bipolar sigmoid | (1 − e^(−λx)) / (1 + e^(−λx)) | (−1, 1) | (λ/2)(1 + f)(1 − f) | Backprop (bipolar) |
| 7 | tanh | (eˣ − e⁻ˣ) / (eˣ + e⁻ˣ) | (−1, 1) | 1 − f² | Hidden layers |
| 8 | ReLU | max(0, x) | [0, ∞) | 1 if x > 0, 0 if x < 0 (sub-gradient at 0) | Hidden layers of deep networks |

### 6. Worked numerical (most likely numerical of the unit)
**Question:** x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35. Find the output with each activation function (θ = 0, λ = 1) and the slopes of the sigmoids.

**Step 1 — net input:**

| Step | Calculation | Value |
|---|---|---|
| x₁w₁ | 0.8 × 0.1 | 0.08 |
| x₂w₂ | 0.6 × 0.3 | 0.18 |
| x₃w₃ | 0.4 × (−0.2) | −0.08 |
| + bias | 0.35 + 0.08 + 0.18 − 0.08 | **y_in = 0.53** |

**Step 2 — exponentials:** e^(−0.53) = 0.5886, e^(0.53) = 1.6989.

**Step 3 — outputs:**

| Function | Calculation | Output |
|---|---|---|
| Identity | f = y_in | 0.53 |
| Binary step | 0.53 ≥ 0 | 1 |
| Bipolar step | 0.53 ≥ 0 | 1 |
| Ramp | 0 ≤ 0.53 ≤ 1 → f = x | 0.53 |
| Binary sigmoid | 1 / (1 + 0.5886) = 1 / 1.5886 | **0.6295** |
| Bipolar sigmoid | (1 − 0.5886) / (1 + 0.5886) = 0.4114 / 1.5886 | **0.2590** |
| tanh | (1.6989 − 0.5886) / (1.6989 + 0.5886) = 1.1103 / 2.2875 | **0.4854** |
| ReLU | max(0, 0.53) | 0.53 |

**Step 4 — slopes (derivatives at y_in = 0.53):**

| Function | Formula | Calculation | Slope |
|---|---|---|---|
| Binary sigmoid | f(1 − f) | 0.6295 × 0.3705 | **0.2332** |
| Bipolar sigmoid | ½(1 + f)(1 − f) | 0.5 × 1.2590 × 0.7410 | 0.4665 |
| tanh | 1 − f² | 1 − 0.2356 | 0.7644 |
| ReLU | 1 for x > 0 | 0.53 > 0 | 1 |

> [!success] Answer
> y_in = **0.53**; binary sigmoid **0.6295**; bipolar sigmoid **0.2590**; tanh **0.4854**; binary-sigmoid slope **0.2332**. Check: bipolar sigmoid = 2 × 0.6295 − 1 = 0.2590 ✔, and tanh(0.53/2) = 0.2590 ✔.

### 7. Choosing an activation function
> [!example] ✏️ Draw this (Diagram 3: choosing an activation function)
~~~
                 Does the network learn with gradients?
                       │                       │
                       No                      Yes
                       ▼                       ▼
                 Step output              Sigmoid / tanh
                  │          │             │            │
              data 0/1   data ±1      range (0,1)   range (−1,1)
                  ▼          ▼             ▼            ▼
             Binary step  Bipolar      Binary       Bipolar sigmoid
                          step         sigmoid      / tanh
~~~

### 8. Characteristics of a good activation function
1. **Non-linear** — so that layers add power.
2. **Bounded** — keeps outputs in a fixed range.
3. **Differentiable** — needed for gradient learning.
4. **Monotonic** — larger input never gives a smaller output, so the error surface is simpler.
5. **Cheap derivative** — sigmoid's f(1 − f) uses the output itself.
6. **Zero-centred** (tanh, bipolar sigmoid) — often speeds up learning compared to (0, 1) outputs.

### 9. Advantages and limitations

| Function | Advantages | Limitations |
|---|---|---|
| Identity | Simple; derivative 1 | No non-linearity; unbounded |
| Binary / bipolar step | Clear yes/no decision; models firing | Not differentiable → cannot use backprop |
| Ramp | Bounded and simple | Flat ends → zero gradient there |
| Binary sigmoid | Smooth, bounded, easy derivative | Saturates (slope near 0 at large \|x\|); not zero-centred |
| Bipolar sigmoid / tanh | Smooth, zero-centred | Also saturates → slow learning in deep nets |
| ReLU | Cheap; slope 1 for x > 0, so no vanishing gradient | "Dying ReLU" (stuck at 0 for x < 0); unbounded; not differentiable at 0 |

### 10. Applications
- **Binary step:** MP neuron logic gates, perceptron classifiers (Unit II).
- **Bipolar step:** Hebb net and perceptron with bipolar data; Adaline output.
- **Identity:** Adaline training, input layer, output layer for regression (predicting a number such as temperature).
- **Binary sigmoid:** backpropagation output layer when the answer is a probability (e.g., fraud probability).
- **Bipolar sigmoid / tanh:** hidden layers of backprop networks.
- **ReLU:** hidden layers of deep networks (e.g. deep CNNs for image recognition).

### 11. Comparison: step vs sigmoid vs ReLU (always include)

| Basis | Step function | Sigmoid / tanh | ReLU |
|---|---|---|---|
| Output | Discrete {0, 1} or {−1, 1} | Continuous (0, 1) or (−1, 1) | Continuous [0, ∞) |
| Biological meaning | All-or-none firing | Firing rate | Firing rate with no upper limit |
| Continuous | No | Yes | Yes |
| Differentiable | No | Yes | Yes, except at 0 |
| Saturation | — | At both ends (vanishing gradient) | None for x > 0 |
| Learning rule | Perceptron / Hebb | Delta / backprop | Backprop (deep nets) |
| Used in | MP, Hebb, perceptron | MLP (Unit III) | Deep networks |

### 12. Conclusion
- The activation function turns the net input into the neuron's output and gives the network its non-linear power.
- Steps model all-or-none firing; sigmoids and tanh model smooth firing rates and allow gradient learning.
- The sigmoid's derivative λf(1 − f) is cheap to compute, which is why it was central to backpropagation.
- ReLU, max(0, x), keeps a slope of 1 for positive inputs, which avoids vanishing gradients and made deep networks practical.
- For y_in = 0.53: binary sigmoid 0.6295, bipolar sigmoid 0.2590, tanh 0.4854, ReLU 0.53.

---

## Part C — The 7-mark answer (about 3-3.5 pages)

**Likely 7-mark question:** "Describe various activation functions used in neural networks: Identity, Binary Step, Bipolar Step, Sigmoidal, Hyperbolic Tangent, and ReLU. Discuss the mathematical properties, continuity, and differentiability essential for gradient-based training." [Pre-University 21-11-2026, Q2(b)]

*Page plan: Page 1: introduction, definition, why needed, Diagram 1 (where f sits), types table · Page 2: Diagram 2 (graphs), each function in 2 lines, sigmoid derivative · Page 3: ReLU in detail, properties for gradient training · Page 3½: worked numerical, comparison table, conclusion.*

### 1. Introduction
The net input y_in = b + Σ xᵢwᵢ can be any real number; the activation function converts it into the output. Its shape decides what a network can represent and whether gradient descent can train it, which needs a **continuous** function with a usable **derivative**.

### 2. Definition
> [!note] Definition
> An **activation (transfer) function** f is applied to the net input of a neuron to produce its output, **y = f(y_in)**. It decides whether and how strongly the neuron fires, keeps the output in a range and introduces non-linearity into the network.

### 3. Why activation functions are needed
It turns a sum into a **decision**, keeps outputs **bounded**, adds **non-linearity** (otherwise two layers give W₂(W₁x) = (W₂W₁)x, one linear layer) and, when smooth, gives the **derivative** that backpropagation uses.

> [!example] ✏️ Draw this (Diagram 1)
~~~
  x₁ ──w₁──┐
  x₂ ──w₂──┼──► [ Σ + b ] ──► y_in ──► [ f ] ──► y
  1  ──b───┘    summing               activation
~~~

### 4. Types of activation functions (λ = steepness, θ = threshold)

| Function | Formula | Range | Continuous? | Differentiable? | Derivative |
|---|---|---|---|---|---|
| **Identity** | f(x) = x | (−∞, ∞) | Yes | Yes | 1 |
| **Binary step** | 1 if x ≥ θ, else 0 | {0, 1} | No (jump at θ) | No | 0 except at θ (undefined) |
| **Bipolar step** | +1 if x ≥ θ, else −1 | {−1, +1} | No | No | 0 except at θ (undefined) |
| **Binary sigmoid** | 1/(1 + e^(−λx)) | (0, 1) | Yes | Yes | λf(1 − f), max λ/4 |
| **Bipolar sigmoid** | (1 − e^(−λx))/(1 + e^(−λx)) | (−1, 1) | Yes | Yes | (λ/2)(1 + f)(1 − f) |
| **tanh** | (eˣ − e⁻ˣ)/(eˣ + e⁻ˣ) | (−1, 1) | Yes | Yes | 1 − f², max 1 |
| **ReLU** | max(0, x) | [0, ∞) | Yes | Yes, except at x = 0 | 1 if x > 0, 0 if x < 0 |

> [!example] ✏️ Draw this (Diagram 2: graphs)
~~~
 Identity    Binary step   Bipolar step   Sigmoid       tanh          ReLU
     /       1┤  ●━━━     +1┤  ●━━━      1┤    ...    +1┤    ...         /
    /         │  ┃          ─┼──┃──       ½┤- -●       0 ┼- -●- -        /
   /         0┤━━○        −1┤━━○         0┤...      −1┤...       ━━━━━●
              θ               θ                                       0
~~~

### 5. Each function in two lines
1. **Identity:** output = input; input layer, Adaline training, regression outputs; no non-linearity.
2. **Binary step:** all-or-none 0/1 firing; M-P neuron and perceptron; unusable with backpropagation.
3. **Bipolar step:** the same with −1/+1; Hebb net, perceptron, Adaline testing.
4. **Binary sigmoid:** smooth S-curve in (0, 1), f(0) = 0.5; larger λ makes it steeper.
5. **Bipolar sigmoid and tanh:** zero-centred S-curves in (−1, 1); bipolar = 2 × binary − 1; tanh(x) = bipolar sigmoid with λ = 2.

**Derivative of the binary sigmoid.** f = (1 + e^(−λx))⁻¹, so f′ = λe^(−λx)/(1 + e^(−λx))² = λ · [1/(1 + e^(−λx))] · [e^(−λx)/(1 + e^(−λx))] = **λf(1 − f)**. The slope comes from the output already computed.

### 6. ReLU (Rectified Linear Unit)
- **Formula:** f(x) = max(0, x): x for x > 0, 0 for x ≤ 0. **Range [0, ∞).**
- **Continuity:** continuous everywhere (the two pieces meet at 0).
- **Derivative:** **1 for x > 0, 0 for x < 0.** At x = 0 there is a corner and no derivative, so a **sub-gradient** (any value in [0, 1], in practice 0) is used.
- **Why it avoids vanishing gradients:** for positive inputs the slope is exactly 1, so an error signal passing back through many ReLU layers is not shrunk. The binary sigmoid's slope is at most 0.25, so after 5 sigmoid layers the signal is scaled by at most 0.25⁵ ≈ 0.00098.
- **Dying ReLU:** if a neuron's net input stays negative for every training input, its output and its gradient are both 0, so its weights never change again and the neuron is "dead".
- Cheap (one comparison); the default in hidden layers of deep networks.

### 7. Properties essential for gradient-based training
- **Continuity:** a small change in weights must give a small change in output; steps break this.
- **Differentiability:** backpropagation computes ∂E/∂w through f′. Steps have zero slope except at the jump, so no gradient flows; they suit only M-P, Hebb and perceptron models.
- **Cheap derivative:** sigmoid f(1 − f), tanh 1 − f², ReLU 0 or 1.
- **Saturation:** sigmoid and tanh flatten for large |x| (f′ → 0, vanishing gradient); ReLU does not for x > 0. Zero-centred tanh trains faster than the binary sigmoid.

### 8. Worked numerical
Given x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35, λ = 1, θ = 0.
y_in = 0.35 + 0.08 + 0.18 − 0.08 = **0.53**; e^(−0.53) = 0.5886, e^(0.53) = 1.6989.

| Function | Calculation | Output | Slope at 0.53 |
|---|---|---|---|
| Identity | f = y_in | 0.53 | 1 |
| Binary step | 0.53 ≥ 0 | 1 | 0 (no gradient) |
| Binary sigmoid | 1/1.5886 | 0.6295 | 0.6295 × 0.3705 = 0.2332 |
| Bipolar sigmoid | 0.4114/1.5886 | 0.2590 | ½(1.2590)(0.7410) = 0.4665 |
| tanh | 1.1103/2.2875 | 0.4854 | 1 − 0.2356 = 0.7644 |
| ReLU | max(0, 0.53) | 0.53 | 1 |

Check: 2 × 0.6295 − 1 = 0.2590 ✓. For y_in = −0.53, ReLU gives 0 with slope 0: no learning from that input.

### 9. Comparison: step vs sigmoid/tanh vs ReLU

| Basis | Step | Sigmoid / tanh | ReLU |
|---|---|---|---|
| Output | Discrete | Continuous, bounded | Continuous, unbounded above |
| Continuous | No | Yes | Yes |
| Differentiable | No | Yes, everywhere | Yes except at 0 |
| Saturation | — | Both ends | None for x > 0 |
| Main problem | No gradient | Vanishing gradient | Dying ReLU |
| Used with | Perceptron / Hebb | Delta rule / backprop | Backprop in deep nets |

### 10. Conclusion
Step functions suit simple threshold models but cannot be trained by gradients. Sigmoid and tanh are continuous and differentiable, which made backpropagation possible, but they saturate. ReLU keeps a slope of 1 for positive inputs, which avoids vanishing gradients and made deep networks practical.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker: **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) What is an activation function? Why is non-linearity needed?
**Definition.** An **activation (transfer) function** f maps a neuron's net input to its output, y = f(y_in). It decides whether and how strongly the neuron fires, keeps the output in a fixed range, and gives the network its non-linear power.

**Explanation.** The summing junction of a neuron is linear: y_in = b + Σ xᵢwᵢ. If f were also linear, two layers would compute W₂(W₁x) = (W₂W₁)x, which is just one matrix, so a network of any depth would behave like a single linear layer. It could only draw one straight-line boundary and could never learn XOR. A non-linear f bends each layer's output, so the layers combine into curved boundaries. When f is also smooth, its derivative tells the learning rule which way to move each weight.

~~~
   y_in ──► [ f ] ──► y        linear f:     layers collapse into one
                               non-linear f: layers add power
~~~

**Key points.**
- **Bounds** the output: {0, 1}, (0, 1), (−1, 1) or [0, ∞).
- **Adds non-linearity**, so hidden layers are useful.
- **Smooth** functions (sigmoid, tanh, ReLU except at 0) give derivatives for backpropagation.
- Steps model all-or-none firing; sigmoids model the firing rate.

**Example.** For y_in = 0.53, the binary sigmoid gives 0.6295, tanh gives 0.4854 and ReLU gives 0.53; the identity would just pass 0.53 on.

**Conclusion.** Without a non-linear activation, a deep network is no better than one neuron.

### (b) Derive the derivative of the binary sigmoid.
**Definition.** The **binary sigmoid** (logistic function) is f(x) = 1/(1 + e^(−λx)), a smooth S-curve with range (0, 1), where λ is the steepness parameter. Its derivative is needed by the delta rule and backpropagation.

**Derivation.**
1. Write f(x) = (1 + e^(−λx))⁻¹.
2. Chain rule: f′(x) = −1 · (1 + e^(−λx))⁻² · (−λe^(−λx)) = λe^(−λx)/(1 + e^(−λx))².
3. Split: f′(x) = λ · [1/(1 + e^(−λx))] · [e^(−λx)/(1 + e^(−λx))].
4. The first bracket is f(x); the second is 1 − f(x), since 1 − 1/(1 + e^(−λx)) = e^(−λx)/(1 + e^(−λx)).
5. Therefore **f′(x) = λ f(x) [1 − f(x)]**.

| y_in | f (λ = 1) | f′ = f(1 − f) |
|---|---|---|
| 0 | 0.5 | 0.25 (maximum) |
| 0.53 | 0.6295 | 0.2332 |
| 6 | ≈ 0.9975 | ≈ 0.0025 (saturated) |

**Key points.**
- The slope is computed from the output itself, so no new exponential is needed.
- Maximum slope λ/4 at x = 0.
- For large |x| the slope is nearly 0 (saturation), which slows learning.

**Example.** At y_in = 0.53: f = 0.6295, slope = 0.6295 × 0.3705 = **0.2332**.

**Conclusion.** f′ = λf(1 − f) made the sigmoid the standard activation of backpropagation.

### (c) Differentiate between binary sigmoidal and bipolar sigmoidal activation functions with their mathematical expressions and ranges. [Pre-University 21-11-2026, Q1(b)]
**Definition.** A **sigmoid** is a smooth, S-shaped, continuous and differentiable activation function. The **binary sigmoid** f(x) = 1/(1 + e^(−λx)) squashes any input into **(0, 1)**; the **bipolar sigmoid** f(x) = (1 − e^(−λx))/(1 + e^(−λx)) squashes it into **(−1, 1)**.

**Explanation.** Both replace the hard step with a smooth curve, so a small change in a weight gives a small change in output, which is what gradient learning needs. λ is the steepness: a larger λ brings the curve closer to a step. The binary form suits 0/1 data; the bipolar form suits −1/+1 data and is zero-centred.

| Basis | Binary sigmoid | Bipolar sigmoid |
|---|---|---|
| Expression | 1/(1 + e^(−λx)) | (1 − e^(−λx))/(1 + e^(−λx)) |
| Range | (0, 1) | (−1, 1) |
| Value at x = 0 | 0.5 | 0 |
| Derivative | λf(1 − f) | (λ/2)(1 + f)(1 − f) |
| Used with | Binary data | Bipolar data |

~~~
 1 ┤      ___ binary          1 ┤      ___ bipolar
½ ┤    /                     0 ┼────/────
 0 ┤___/                     −1 ┤___/
~~~

**Key points.**
- Bipolar sigmoid = 2 × binary sigmoid − 1 = tanh(λx/2).
- Maximum slope at 0: λ/4 (binary), λ/2 (bipolar).
- Both saturate for large |x|.

**Example.** For y_in = 0.53, λ = 1: binary = 1/1.5886 = **0.6295**; bipolar = 0.4114/1.5886 = **0.2590**; check 2 × 0.6295 − 1 = 0.2590 ✓.

**Conclusion.** Choose the sigmoid whose range matches the data.

### (d) Find the output of a neuron for x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35 with binary sigmoid.
**Given.** x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35, binary sigmoid with λ = 1.

**Formulas.** Net input y_in = b + Σ xᵢwᵢ; output f(y_in) = 1/(1 + e^(−y_in)).

**Step 1: net input.**

| Term | Calculation | Value |
|---|---|---|
| x₁w₁ | 0.8 × 0.1 | 0.08 |
| x₂w₂ | 0.6 × 0.3 | 0.18 |
| x₃w₃ | 0.4 × (−0.2) | −0.08 |
| y_in | 0.35 + 0.08 + 0.18 − 0.08 | **0.53** |

**Step 2: output.** e^(−0.53) = 0.5886, so f = 1/(1 + 0.5886) = 1/1.5886 = **0.6295**.

**Step 3: other functions for comparison.** Bipolar sigmoid = (1 − 0.5886)/(1 + 0.5886) = 0.4114/1.5886 = 0.2590. Binary step (θ = 0): 0.53 ≥ 0 → 1. ReLU: max(0, 0.53) = 0.53.

~~~
 0.8 ─(0.1)──┐
 0.6 ─(0.3)──┼──► Σ + 0.35 = 0.53 ──► sigmoid ──► 0.6295
 0.4 ─(−0.2)─┘
~~~

**Key points.**
- Always compute y_in first, then apply f.
- The negative weight is inhibitory: it lowered y_in by 0.08.
- Keep 4 decimal places and state λ = 1.

**Check.** 2 × 0.6295 − 1 = 0.2590 equals the bipolar sigmoid ✓; slope f(1 − f) = 0.2332.

**Answer.** The neuron's output is **0.6295**.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Eight functions × (formula + graph + use) + the derivation + the numerical tables fill 4–5 pages.

## Check your understanding
1. A network uses binary step activations everywhere. Why can't backpropagation train it, even though it can represent AND and OR? *Hint:* look at the derivative column of the §5 table.
2. Two sigmoid neurons receive y_in = 0.53 and y_in = 6. Which one changes its weights faster under gradient learning, and why? *Hint:* f′ = f(1 − f) — what is f near 6?
3. The bipolar sigmoid at 0.53 equals 2 × 0.6295 − 1. Why should the bipolar sigmoid be a stretched and shifted binary sigmoid? *Hint:* compare their ranges and their values at x = 0.

> [!tip] Remember (last-minute)
> - Jobs: bound · non-linearity (else W₂W₁x = one layer) · derivative for backprop.
> - Step (binary/bipolar) for MP/Hebb/perceptron; sigmoid/tanh for backprop; identity for Adaline training.
> - Binary sigmoid f′ = **λf(1 − f)**; bipolar **(λ/2)(1 + f)(1 − f)**; tanh **1 − f²**.
> - Bipolar sigmoid (λ = 1) = tanh(x/2) = 2·binary − 1.
> - y_in = 0.53 → **0.6295**, **0.2590**, tanh **0.4854**, slope **0.2332**.
> - Larger λ → steeper; λ → ∞ gives a step.
> - **ReLU** = max(0, x), range [0, ∞), f′ = 1 (x > 0) / 0 (x < 0), sub-gradient at 0; no vanishing gradient for x > 0; risk: dying ReLU.

---
Previous: [[NN-U1-05 Models of Artificial Neuron]] · Next: [[NN-U1-07 Evolution of Neural Networks]] · [[NN-U1 - Quick Revision]]
