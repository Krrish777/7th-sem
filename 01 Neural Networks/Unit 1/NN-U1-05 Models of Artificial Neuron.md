---
type: "topic"
subject: "Neural Networks"
unit: 1
syllabus_topics:
  - "Models of Artificial Neuron & activation functions"
priority: "P2 — high"
past_paper_count: 1
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit I · Topic 5: Models of Artificial Neuron and Network Architectures (exam-answer format)

*[outside prof's notes]: Sivanandam & Deepa ch. 2, Zurada ch. 2, Haykin ch. 1, Fausett ch. 1* · [[NN-U1 - Quick Revision]] · [[NN - Home]]

> [!warning] PRIORITY 2 — asked in one of the two real papers.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - PU Q3(b) General mathematical model; linear vs non-linear activation [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A is the idea in 2 minutes. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3–3½ pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**.

---

## Part A — Understand it
**Builds on:** [[NN-U1-04 Biological Neuron Equivalencies]]

**The problem.** We have a single artificial neuron that copies the biological one. Two questions follow: what exactly goes inside that neuron (and how do the different historical models differ), and how should many neurons be wired together, since one neuron on its own can do very little?

**The core idea.** Every neuron model does the same two steps: compute the **net input** y_in = b + Σ xᵢwᵢ, then the **output** y = f(y_in). Models differ only in three choices: what the activation f is, whether the weights are fixed or learned, and how neurons are connected. Sivanandam puts it as three entities that define any ANN: **architecture**, **learning rule** and **activation function**.

**How it works inside.** The **bias** b is a weight on a constant input of 1. It plays the role of the threshold: firing when Σ xᵢwᵢ ≥ θ is the same as firing when b + Σ xᵢwᵢ ≥ 0 with **b = −θ**. The models line up in historical order: the **McCulloch–Pitts** neuron (fixed weights, threshold), the **perceptron** (learned weights, step output), **Adaline** (learned weights, error measured before the step) and the **sigmoid neuron** (smooth output, trained by backpropagation). Neurons are then arranged in **architectures**: **feedforward** networks send signals one way, through a single layer of weights or through several layers with hidden units in between; **recurrent** networks feed outputs back as inputs — a single node into itself, within one layer, or from a later layer back to an earlier one.

**Why it works.** With two inputs, the boundary b + w₁x₁ + w₂x₂ = 0 is a straight line: the weights set its slope and the bias shifts it. So one neuron is a "one straight line" classifier, and changing only the bias turns AND into OR. Hidden layers combine several such lines into bent or closed regions, and feedback gives the network a state — a memory of its previous outputs.

**Where it breaks.** A single layer can only separate classes that a straight line divides (**linearly separable** classes), so it fails on XOR. Multilayer networks fix that but are slower to train and their size is found by trial and error. Recurrent networks can oscillate instead of settling down, so they need stability conditions.

---

## Part B — 14-mark answer (about 7–8 pages)

**Likely questions [predicted]:** "Explain the general model of an artificial neuron. Discuss the different network architectures with neat diagrams." · "What is the role of bias and threshold in an artificial neuron?" · "Explain single-layer, multilayer feedforward and recurrent networks." · **Asked:** "Explain the general mathematical model of an artificial neuron with summing junction, bias, and transfer function. Analyze the significance of linear vs. non-linear activation functions in multi-layer architectures." [Pre-University 21-11-2026, Q3(b), 7 marks]

**Page plan**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (general neuron model) · basic elements |
| 2 | Net input, bias and threshold · worked numerical (y_in = 0.53) · AND/OR bias table |
| 3 | Models of the neuron: MP, perceptron, Adaline, sigmoid neuron (table + 2 lines each) |
| 4 | Why the activation must be non-linear: collapse derivation, Diagram 2 (linear layers collapse) |
| 5 | Architectures: Diagram 3 (classification tree) · single-layer feedforward (Diagram 4, worked example) |
| 6 | Multilayer feedforward (Diagram 5) · recurrent: self-feedback (Diagram 6) and single-layer recurrent (Diagram 7) |
| 7 | Multilayer recurrent (Diagram 8) · Characteristics · Advantages/limitations table |
| 7½–8 | Applications · Comparison table · Conclusion |

### 1. Introduction
- The artificial neuron is the processing element (PE) of every ANN; it was introduced by McCulloch and Pitts in 1943.
- All neuron models share the same skeleton — weighted sum of inputs followed by an activation function — and differ in details.
- A single neuron is limited; real power comes from **connecting many neurons** into an **architecture** (also called topology).
- An ANN model is fully specified by its **architecture**, its **learning rule** (how weights are set) and its **activation function**.

### 2. Definition (draw a box around it)
> [!note] Definition
> A **model of an artificial neuron** is a mathematical description of a processing unit that receives inputs x₁ … xₙ through weighted connections w₁ … wₙ, computes the **net input** y_in = b + Σ xᵢwᵢ, and produces the output **y = f(y_in)**, where f is the **activation function** and b is the **bias** (b = −θ, the negative of the threshold).

**Network architecture (definition):** the arrangement of neurons into layers and the pattern of connections between them, within and across layers.

### 3. Diagram 1 — General model of an artificial neuron
> [!example] ✏️ Draw this (Diagram 1: general neuron model)
~~~
   x₀ = 1 ──(w₀ = b)──┐            BIAS
   x₁ ────(w₁)────────┤
   x₂ ────(w₂)────────┤            ┌──────────────┐      ┌──────────┐
    ⋮                 ├──────────► │ Σ  summing   │ ───► │ f(y_in)  │ ───► y
   xₙ ────(wₙ)────────┘            │ y_in=b+Σxᵢwᵢ │      │activation│
                                   └──────────────┘      └──────────┘
   INPUTS       WEIGHTS (synapses)  SUMMING JUNCTION      ACTIVATION    OUTPUT
~~~
**Basic elements (write each with one line):**
1. **Inputs (xᵢ):** the signals coming in — features such as pixel values or sensor readings.
2. **Weights (wᵢ):** the strength of each connection; positive = excitatory, negative = inhibitory. They store the knowledge.
3. **Bias (b):** a weight on a constant input x₀ = 1; shifts the firing point.
4. **Summing junction (Σ):** computes the net input y_in.
5. **Activation function (f):** turns y_in into the output (step, sigmoid, etc. — Topic 6).
6. **Output (y):** sent to the next neurons or used as the answer.

### 4. Net input, bias and threshold
- **Net input:** y_in = b + x₁w₁ + x₂w₂ + … + xₙwₙ = b + Σ xᵢwᵢ. In vector form, y_in = b + **x**·**w**.
- **Threshold θ:** the neuron fires if Σ xᵢwᵢ ≥ θ.
- **Equivalence:** Σ xᵢwᵢ ≥ θ ⇔ Σ xᵢwᵢ − θ ≥ 0 ⇔ **b + Σ xᵢwᵢ ≥ 0 with b = −θ**.
- **Why a bias is needed:** without it, the decision line b + w₁x₁ + w₂x₂ = 0 must pass through the origin. The bias moves the line, so the neuron can separate classes anywhere in the input space.
- **Bias vs threshold:** the bias is added to the net input and is usually learned; the threshold is a level the net input is compared against and is usually fixed.

**Worked numerical (net input):** x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35

| Step | Calculation | Value |
|---|---|---|
| x₁w₁ | 0.8 × 0.1 | 0.08 |
| x₂w₂ | 0.6 × 0.3 | 0.18 |
| x₃w₃ | 0.4 × (−0.2) | −0.08 |
| + bias | 0.35 + 0.08 + 0.18 − 0.08 | **y_in = 0.53** |

With a binary step (θ = 0): 0.53 ≥ 0 → **y = 1**. In threshold form: Σ xᵢwᵢ = 0.18 ≥ θ = −b = −0.35 → fires (same answer). The outputs for all activation functions are worked in [[NN-U1-06 Activation Functions]].

**Geometry — one neuron = one straight line.** With two inputs the boundary b + w₁x₁ + w₂x₂ = 0 is a line; points on one side give 1, on the other side 0. Example: w₁ = w₂ = 1.

| x₁ | x₂ | b = −1.5 → AND | b = −0.5 → OR |
|---|---|---|---|
| 0 | 0 | −1.5 → 0 | −0.5 → 0 |
| 0 | 1 | −0.5 → 0 | 0.5 → 1 |
| 1 | 0 | −0.5 → 0 | 0.5 → 1 |
| 1 | 1 | 0.5 → 1 | 1.5 → 1 |

Changing only the bias moves the line (x₁ + x₂ = 1.5 for AND, x₁ + x₂ = 0.5 for OR). No single line can separate XOR — such problems are **not linearly separable** and need more layers (Unit II).

### 5. Models of the artificial neuron (types)

| Model | Year | Inputs/outputs | Weights | Activation | Learns? |
|---|---|---|---|---|---|
| **McCulloch–Pitts** | 1943 | Binary | Fixed by designer (excitatory +w, inhibitory −p) | Threshold (step) | No |
| **Perceptron** | 1958 | Binary/bipolar | Adjustable + bias | Step (with undecided band θ) | Perceptron rule |
| **Adaline** | 1960 | Bipolar | Adjustable | Identity in training, step at output | Delta (LMS) rule |
| **Sigmoid neuron** (in MLP) | 1986 | Real values | Adjustable | Sigmoid / tanh | Backpropagation |

1. **McCulloch–Pitts neuron — the general model.** The first neuron model: binary inputs, fixed weights and threshold, output 1 if y_in ≥ θ. It showed that networks of such neurons can compute any logic function. It is the "general model" because every later neuron is MP + something (learnable weights, smoother activation).
2. **Perceptron.** MP neuron with **learnable** weights and bias; updates weights only when the output is wrong. Converges for linearly separable data.
3. **Adaline (Adaptive Linear Neuron).** Same structure but learns from the **size** of the error t − y_in using the delta rule; minimises squared error.
4. **Sigmoid neuron.** Uses a smooth activation so its derivative exists — needed for training multilayer networks by backpropagation.

### 6. Why the activation function must be non-linear in a multilayer network
A neuron is "linear first, non-linear second": the summing junction is always linear, and **all** of the neuron's non-linearity comes from f. This decides whether adding layers helps.

**Step 1 — stack two linear layers.** With f(x) = x, layer 1 gives h = W₁x + b₁ and layer 2 gives y = W₂h + b₂.
**Step 2 — substitute.** y = W₂(W₁x + b₁) + b₂ = (W₂W₁)x + (W₂b₁ + b₂).
**Step 3 — rename.** Let W′ = W₂W₁ and b′ = W₂b₁ + b₂. Then y = W′x + b′, which is **one** linear layer.
**Step 4 — conclude.** However many linear layers are stacked, the network still draws a single straight line (hyperplane), so it still cannot solve XOR.

*Numerical check:* layer 1: z = 2x + 1; layer 2: y = 3z − 1. Then y = 3(2x + 1) − 1 = 6x + 2. For x = 1: z = 3, y = 8, and 6(1) + 2 = 8 ✓; for x = 2: z = 5, y = 14 = 6(2) + 2 ✓.

With a non-linear f between the layers the substitution no longer simplifies, each layer bends the space, and by the **universal approximation theorem** one hidden layer of sigmoid units can approximate any continuous function given enough units. The non-linearity should also be **differentiable** so that backpropagation can train the hidden layers.

> [!example] ✏️ Draw this (Diagram 2: stacked linear layers collapse into one)
~~~
   WITH LINEAR f (f(x) = x):
   x ──► [ layer 1: W₁x + b₁ ] ──► [ layer 2: W₂(·) + b₂ ] ──► y
                         ║  multiply out
                         ▼
   x ──► [ ONE layer: (W₂W₁)x + (W₂b₁ + b₂) ] ──► y      depth wasted

   WITH NON-LINEAR f (sigmoid, tanh, ReLU):
   x ──► [ W₁x + b₁ ] ──► f ──► [ W₂(·) + b₂ ] ──► f ──► y
                          ▲ bends the output, so the layers cannot merge
~~~
Label W₁, W₂, the merged matrix W₂W₁, and the f boxes that stop the merge.

### 7. Network architectures — classification
> [!example] ✏️ Draw this (Diagram 3: classification of architectures)
~~~
                    ANN ARCHITECTURES
                           │
          ┌────────────────┴────────────────┐
          ▼                                 ▼
     FEEDFORWARD                      FEEDBACK (RECURRENT)
   signals one way                   outputs loop back
          │                                 │
     ┌────┴────┐                ┌───────────┼───────────┐
     ▼         ▼                ▼           ▼           ▼
  Single-   Multilayer     Single node   Single-     Multilayer
  layer     (hidden        with own      layer       recurrent
            layers)        feedback      recurrent
~~~
**Layer:** a group of neurons at the same stage. The **input layer** only passes data on (no computing), so layers are counted by layers of **weights**.

### 8. Feedforward architectures
**(a) Single-layer feedforward network** — one layer of weights from inputs straight to outputs; no loops.
> [!example] ✏️ Draw this (Diagram 4: single-layer feedforward network)
~~~
  INPUT LAYER                OUTPUT LAYER
   ( x₁ ) ──w₁₁──────────────► ( Y₁ )
          ╲  w₁₂           ╱
           ╲             ╱ w₂₁
            ╲          ╱
             ╳───────╳
            ╱          ╲
   ( x₂ ) ──w₂₂──────────────► ( Y₂ )
   y_inⱼ = bⱼ + Σᵢ xᵢwᵢⱼ     (wᵢⱼ = weight from input i to output j)
~~~
- Used by: perceptron, Adaline, Hebb net. Can solve only linearly separable problems.
- **Small worked example (2 inputs, 2 outputs):** x = [1, 0.5], w₁₁ = 0.2, w₂₁ = 0.4, w₁₂ = −0.1, w₂₂ = 0.3, b₁ = 0.1, b₂ = −0.2.
  y_in₁ = 0.1 + 1(0.2) + 0.5(0.4) = **0.5** → step output 1; y_in₂ = −0.2 + 1(−0.1) + 0.5(0.3) = **−0.15** → step output 0.

**(b) Multilayer feedforward network** — one or more **hidden layers** between input and output; signals still flow one way.
> [!example] ✏️ Draw this (Diagram 5: multilayer feedforward network)
~~~
   INPUT         HIDDEN           OUTPUT
   ( x₁ ) ──┬───► ( Z₁ ) ──┬───► ( Y₁ )
            ╲ ╱  vᵢⱼ        ╲ ╱  wⱼₖ
            ╱ ╲             ╱ ╲
   ( x₂ ) ──┴───► ( Z₂ ) ──┴───► ( Y₂ )
~~~
- Hidden layers extract features and combine several straight lines, so the network can solve **non-linear** problems such as XOR.
- **Fully connected:** every neuron in one layer connects to every neuron in the next. Trained by backpropagation (Unit III).

### 9. Feedback (recurrent) architectures
A **recurrent network** has at least one **feedback loop**: an output is fed back as an input, so the network has memory of its previous state.

**(c) Single node with its own feedback**
> [!example] ✏️ Draw this (Diagram 6: single node with self-feedback)
~~~
          ┌──────── w (self-loop) ────────┐
          ▼                               │
   x ──► ( Y ) ──────────────────────────►┴──► y
~~~
Example (identity activation, w_self = 0.5, input x = 1 each step, start y = 0): y(t+1) = x + 0.5·y(t) → 1, 1.5, 1.75, 1.875 … — the output depends on its own history.

**(d) Single-layer recurrent network**
> [!example] ✏️ Draw this (Diagram 7: single-layer recurrent network)
~~~
   ( x₁ ) ─────► ( Y₁ ) ──┬──► y₁
                  ▲  ╲    │
                  │   ╲───┼── lateral / feedback links
   ( x₂ ) ─────► ( Y₂ ) ◄─┘──► y₂
~~~
Outputs feed back to the same layer (to themselves or to each other). **Lateral inhibition** (each neuron inhibits its neighbours) gives **competitive** nets such as MAXNET.

**(e) Multilayer recurrent network**
> [!example] ✏️ Draw this (Diagram 8: multilayer recurrent network)
~~~
   ( x ) ──► ( Z ) ──► ( Y ) ──► y
              ▲          │
              └──────────┘  output fed back to hidden layer
~~~
Outputs of a later layer feed back to an earlier layer. Used for sequence and memory tasks; the BAM in Unit IV is a two-layer network with feedback in both directions.

### 10. Characteristics of a neuron model / architecture
1. **Determined by three entities:** connections, learning rule, activation function.
2. **Parallel:** neurons in a layer compute at the same time.
3. **Distributed knowledge:** spread across all weights.
4. **Feedforward = static mapping** (output depends only on current input); **recurrent = dynamic** (output depends on past states too).
5. **Depth adds power:** single layer → linear boundaries only; hidden layers → non-linear boundaries.

### 11. Advantages and limitations

| Architecture | Advantages | Limitations |
|---|---|---|
| Single-layer feedforward | Simple, fast, easy to train | Only linearly separable problems |
| Multilayer feedforward | Any non-linear mapping (with enough hidden units) | Slow training, local minima, size chosen by trial |
| Recurrent | Memory of past states, associative recall | May oscillate; harder to train and analyse |

### 12. Applications
- **Single-layer:** simple classification (AND/OR, linearly separable data), adaptive noise cancelling (Adaline).
- **Multilayer feedforward:** handwriting and face recognition, credit scoring, IoT sensor fault classification.
- **Recurrent:** associative memory (recall a pattern from a noisy one), time-series prediction, optimisation.

### 13. Comparison: feedforward vs recurrent (always include)

| Basis | Feedforward | Recurrent (feedback) |
|---|---|---|
| Signal flow | One direction, input → output | Loops back from output |
| Memory | None (static) | Has state (dynamic) |
| Output depends on | Current input only | Current input + past outputs |
| Stability | Always stable | May oscillate; needs stability conditions |
| Training | Perceptron, delta, backpropagation | More complex |
| Examples | Perceptron, Adaline, MLP | MAXNET, BAM, Hopfield |

### 14. Conclusion
- Every artificial neuron computes **y = f(b + Σ xᵢwᵢ)**; the bias equals the negative threshold.
- Neuron models evolved from the fixed MP neuron to learnable perceptron, Adaline and sigmoid neurons.
- Neurons are connected in **feedforward** (single-layer, multilayer) or **recurrent** (self-feedback, single-layer, multilayer) architectures.
- A single layer draws straight lines only; hidden layers and feedback give non-linear mapping and memory.
- The choice of model and architecture depends on the problem: linear vs non-linear, static vs sequential.

---

## Part C — The 7-mark answer (about 3.5-4 pages)

**Likely 7-mark question:** "Explain the general mathematical model of an artificial neuron with summing junction, bias, and transfer function. Analyze the significance of linear vs. non-linear activation functions in multi-layer architectures." [Pre-University 21-11-2026, Q3(b)]

*Page plan: Page 1: introduction, definition, Diagram 1 (general model), components · Page 2: net input, bias and threshold, worked numerical, neuron models table · Page 3: linear vs non-linear activation in multilayer networks (collapse proof with Diagram 2, example), Diagram 3 (XOR boundaries) · Page 3½–4: comparison table, conclusion.*

### 1. Introduction
Every neural network, from the 1943 McCulloch-Pitts neuron to modern deep networks, is built from one repeated unit, the artificial neuron. Its general model has three parts: weighted inputs, a summing junction with a bias, and a transfer (activation) function. The choice of transfer function decides what a network of such neurons can learn.

### 2. Definition
> [!note] Definition
> The **general model of an artificial neuron** receives inputs x₁ … xₙ through weights w₁ … wₙ, computes the **net input y_in = b + Σ xᵢwᵢ** in a summing junction, and produces the output **y = f(y_in)**, where f is the **transfer (activation) function** and b is the **bias** (b = −θ, the negative of the threshold).

### 3. Diagram 1: general model
> [!example] ✏️ Draw this
~~~
   x₀ = 1 ──(w₀ = b)──┐            BIAS
   x₁ ────(w₁)────────┤
   x₂ ────(w₂)────────┼──► [ Σ : y_in = b + Σxᵢwᵢ ] ──► [ f(y_in) ] ──► y
    ⋮                 │      SUMMING JUNCTION           TRANSFER
   xₙ ────(wₙ)────────┘                                 FUNCTION
   INPUTS   WEIGHTS                                                  OUTPUT
~~~

### 4. Components
1. **Inputs xᵢ:** signals from data or from other neurons (pixel values, sensor readings).
2. **Weights wᵢ:** strength and sign of each connection; positive = excitatory, negative = inhibitory. They store the knowledge.
3. **Summing junction Σ:** computes the net input y_in = b + x₁w₁ + … + xₙwₙ, a **linear** combination (vector form y_in = b + **x**·**w**).
4. **Bias b:** a weight on a constant input x₀ = 1. It shifts the decision boundary; without it the boundary b + Σ xᵢwᵢ = 0 must pass through the origin.
5. **Transfer function f:** converts y_in into the output (identity, step, sigmoid, tanh, ReLU).
6. **Output y = f(b + Σ xᵢwᵢ):** sent to the next layer or used as the answer.

**Bias and threshold are the same idea:** Σ xᵢwᵢ ≥ θ ⇔ Σ xᵢwᵢ − θ ≥ 0 ⇔ b + Σ xᵢwᵢ ≥ 0 with **b = −θ**.

### 5. Worked numerical
Given x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35.
- Summing junction: y_in = 0.35 + 0.8(0.1) + 0.6(0.3) + 0.4(−0.2) = 0.35 + 0.08 + 0.18 − 0.08 = **0.53**.
- Identity (linear) transfer: y = **0.53**.
- Binary step (θ = 0): 0.53 ≥ 0 → y = **1**. Threshold form gives the same: Σ xᵢwᵢ = 0.18 ≥ −0.35.
- Binary sigmoid: y = 1/(1 + e^(−0.53)) = **0.6295**; tanh: y = **0.4854**.
The same summing junction gives different outputs depending only on f.

### 6. Neuron models obtained from the general model

| Model | Inputs | Transfer function f | Learning |
|---|---|---|---|
| McCulloch-Pitts (1943) | Binary | Binary step with threshold θ | None (fixed weights) |
| Perceptron (1958) | Binary/bipolar | Step | Perceptron rule |
| Adaline (1960) | Bipolar | Identity in training, step at output | Delta (LMS) rule |
| Sigmoid neuron (MLP, 1986) | Real | Sigmoid / tanh | Backpropagation |

### 7. Linear vs non-linear activation in multilayer networks
**(a) Linear layers collapse.** With f(x) = x, a two-layer network gives
y = W₂(W₁x + b₁) + b₂ = (W₂W₁)x + (W₂b₁ + b₂) = W′x + b′,
which is a **single** linear layer. However many linear layers are stacked, the network can only draw one straight-line (hyperplane) boundary, so it still cannot solve XOR.

*Example:* layer 1: z = 2x + 1; layer 2: y = 3z − 1. Then y = 3(2x + 1) − 1 = **6x + 2**, one linear neuron. Check x = 1: z = 3, y = 8, and 6(1) + 2 = 8 ✓.

> [!example] ✏️ Draw this (Diagram 2: stacked linear layers collapse into one)
~~~
   WITH LINEAR f (f(x) = x):
   x ──► [ layer 1: W₁x + b₁ ] ──► [ layer 2: W₂(·) + b₂ ] ──► y
                         ║  multiply out
                         ▼
   x ──► [ ONE layer: (W₂W₁)x + (W₂b₁ + b₂) ] ──► y      depth wasted

   WITH NON-LINEAR f (sigmoid, tanh, ReLU):
   x ──► [ W₁x + b₁ ] ──► f ──► [ W₂(·) + b₂ ] ──► f ──► y
                          ▲ bends the output, so the layers cannot merge
~~~
Label W₁, W₂, the merged matrix W₂W₁, and the f boxes that stop the merge.

**(b) Non-linearity gives power.** A non-linear f bends each layer's output, so layers combine into curved or multi-line boundaries. By the **universal approximation theorem**, one hidden layer of non-linear (e.g. sigmoid) units can approximate any continuous function to any accuracy, given enough units.

**(c) Trainability.** The non-linearity must also be differentiable (sigmoid, tanh; ReLU almost everywhere) so that backpropagation can compute gradients.

**(d) Where linear is still used:** the output layer for regression (predicting a real number) and Adaline training.

> [!example] ✏️ Draw this (Diagram 3: XOR boundaries)
~~~
   ONE line (linear network, any depth)    TWO lines (non-linear hidden layer)
  1 ┤●       ○                          1 ┤●   ╲   ○
    │╲                                    │╲     ╲
    │  ╲                                  │  ╲     ╲
  0 ┼○───╲───●──── x₁                   0 ┼○───╲───●───╲── x₁
   one side always holds a wrong point     band between x₁ + x₂ = 0.5 and 1.5
   ● = XOR 1, ○ = XOR 0                    holds both ●; both ○ outside
~~~

### 8. Comparison: linear vs non-linear activation

| Basis | Linear activation | Non-linear activation |
|---|---|---|
| Multilayer effect | Collapses to one layer | Each layer adds representational power |
| Decision boundary | Straight line / hyperplane | Curved, any shape |
| XOR | Cannot solve | Solves with one hidden layer |
| Derivative | Constant 1, no saturation | Varies; sigmoid/tanh saturate |
| Typical use | Regression output, Adaline | Hidden layers, classification |

### 9. Properties of the general model
- **Many inputs, one output**, combined into one number y_in.
- **Linear first, non-linear second:** all non-linearity comes from f.
- **One neuron = one hyperplane** b + Σ xᵢwᵢ = 0.
- **Learnable parameters:** only the weights and bias change in training; f is fixed by the designer.

### 10. Conclusion
The summing junction and bias decide **where** the boundary lies; the non-linear transfer function decides **what shapes** a network can form. Without it, depth adds nothing, which is why hidden layers always use a non-linear activation.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker: **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) Draw the general model of an artificial neuron.
**Definition.** The general model of an artificial neuron is a processing unit that multiplies each input by a weight, adds the products and a bias in a summing junction to get the net input y_in = b + Σ xᵢwᵢ, and passes y_in through an activation function to give the output y = f(y_in).

~~~
   x₀ = 1 ──(b)──┐
   x₁ ──(w₁)─────┤
   x₂ ──(w₂)─────┼──► [ Σ  y_in = b + Σxᵢwᵢ ] ──► [ f ] ──► y
    ⋮            │       summing junction        activation   output
   xₙ ──(wₙ)─────┘
~~~

**Explanation (label each block in one line).**
- **Inputs x₁ … xₙ:** the features or signals entering the neuron.
- **Weights w₁ … wₙ:** connection strengths; positive = excitatory, negative = inhibitory; they hold the knowledge.
- **Bias b:** a weight on a constant input of 1; equal to −θ; shifts the firing point.
- **Summing junction:** adds the weighted inputs and bias into the net input y_in.
- **Activation function f:** converts y_in into the output (step, sigmoid, tanh, ReLU).
- **Output y:** sent to the next layer or used as the answer.

**Key points.**
- The whole neuron is one formula: y = f(b + Σ xᵢwᵢ).
- The summing part is linear; all non-linearity comes from f.
- One neuron draws one straight-line boundary b + Σ xᵢwᵢ = 0.

**Example.** x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35 gives y_in = 0.53; with a binary step (θ = 0) the output is 1, and with a binary sigmoid it is 0.6295.

**Conclusion.** Every neuron model (MP, perceptron, Adaline) is this general model with a particular f and learning rule.

### (b) Why is bias used in a neuron?
**Definition.** The **bias b** is an adjustable weight on a constant input of 1, added to the weighted sum: y_in = b + Σ xᵢwᵢ. It equals the negative of the threshold (b = −θ) and shifts the point at which the neuron fires.

**Explanation.** The decision boundary of a neuron is the line b + w₁x₁ + w₂x₂ = 0. If b = 0, this line must pass through the origin, so many simple problems cannot be solved: for example, with 0/1 inputs, the point (0, 0) would always give y_in = 0 whatever the weights. The bias moves the line parallel to itself, so the neuron can place its boundary anywhere. Because the bias is just another weight, the learning rule adjusts it automatically.

| x₁ | x₂ | w = (1, 1), b = −1.5 | w = (1, 1), b = −0.5 |
|---|---|---|---|
| 0 | 0 | −1.5 → 0 | −0.5 → 0 |
| 1 | 1 | 0.5 → 1 | 1.5 → 1 |
| 0 or 1 mixed | | −0.5 → 0 (AND) | 0.5 → 1 (OR) |

**Key points.**
- Bias gives freedom of **position**; weights give **orientation**.
- b = −θ turns "Σ xᵢwᵢ ≥ θ" into "b + Σ xᵢwᵢ ≥ 0".
- A negative bias makes the neuron harder to fire.

**Example.** For x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], the weighted sum is only 0.18; adding b = 0.35 gives y_in = 0.53, so the neuron fires.

**Conclusion.** Bias lets a neuron's boundary move off the origin, so it can learn functions such as AND and OR.

### (c) Differentiate single-layer and multilayer feedforward networks.
**Definition.** A **single-layer feedforward network** has one layer of weights connecting the inputs directly to the outputs. A **multilayer feedforward network** has one or more **hidden layers** between input and output. In both, signals flow one way, from input to output, with no loops.

**Explanation.** Each output neuron of a single-layer network draws one straight line, so the network can only solve linearly separable problems (AND, OR) and fails on XOR. Hidden neurons each draw their own line and the next layer combines them, so a multilayer network with non-linear activations can form curved or multi-line boundaries and solve non-linear problems. The price is harder training: backpropagation is needed to set the hidden weights.

~~~
 single-layer:  x ──w──► Y          multilayer:  x ──v──► Z ──w──► Y
                                                     (hidden layer)
~~~

| Basis | Single-layer | Multilayer |
|---|---|---|
| Layers of weights | One | Two or more |
| Hidden layer | None | One or more |
| Problems solved | Linearly separable only | Non-linear (XOR and beyond) |
| Training rule | Hebb, perceptron, delta | Backpropagation |
| Examples | Perceptron, Adaline | MLP (backprop network) |

**Key points.**
- The input layer only passes data on, so layers are counted by layers of weights.
- Depth helps only if activations are non-linear.

**Example.** XOR needs two lines; a 2-2-1 network with a hidden layer solves it, a single perceptron cannot.

**Conclusion.** Hidden layers turn straight-line classifiers into non-linear ones.

### (d) What is a recurrent network?
**Definition.** A **recurrent (feedback) network** is a neural network with at least one **feedback loop**, in which the output of a neuron is fed back as an input to itself, to its own layer or to an earlier layer. Its output therefore depends on the current input and on its previous state.

**Explanation.** A feedforward network is static: the same input always gives the same output. A recurrent network has memory, because the fed-back output carries information from earlier time steps. This lets it handle sequences, settle into stored patterns (associative memory) and implement competition between neurons. Because of the loop, the output may change over several steps before it settles, so stability must be checked.

~~~
          ┌──── w (feedback) ────┐
          ▼                      │
   x ──► ( Y ) ──────────────────┴──► y
~~~

**Types (key points).**
- **Single node with self-feedback.**
- **Single-layer recurrent:** lateral links, e.g. MAXNET with lateral inhibition.
- **Multilayer recurrent:** later layers feed back to earlier ones, e.g. BAM (Unit IV).

**Example.** Self-loop with identity activation, w = 0.5, input x = 1 each step, start y = 0: y(t+1) = x + 0.5·y(t) gives 1, 1.5, 1.75, 1.875 …; the output depends on its own history.

**Conclusion.** Recurrent networks add memory and dynamics at the cost of possible oscillation.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). The general model diagram + five architecture diagrams + the 0.53 table + the models table + the comparison table fill 4–5 pages.

## Check your understanding
1. Remove the bias from a two-input neuron. Which straight lines can it still draw, and why does that make even AND impossible? *Hint:* the line w₁x₁ + w₂x₂ = 0 always passes through one fixed point.
2. Why would stacking two layers of neurons with identity (linear) activation be no more powerful than a single layer? *Hint:* write the output as W₂(W₁x).
3. In the self-feedback example the output goes 1, 1.5, 1.75, 1.875. What value is it heading towards, and what would happen if the self-weight were 1.5 instead of 0.5? *Hint:* solve y = 1 + 0.5y, then think about growth.

> [!tip] Remember (last-minute)
> - **y = f(y_in), y_in = b + Σ xᵢwᵢ**, **b = −θ**; bias = weight on constant input 1.
> - Three entities of an ANN: architecture, learning rule, activation function.
> - Models: MP 1943 (fixed) → Perceptron 1958 → Adaline 1960 → sigmoid/MLP 1986.
> - 5 architectures: single-layer FF, multilayer FF, self-feedback node, single-layer recurrent, multilayer recurrent.
> - One neuron = one straight line → linearly separable only.
> - Numerical: 0.08 + 0.18 − 0.08 + 0.35 = **0.53**.

---
Previous: [[NN-U1-04 Biological Neuron Equivalencies]] · Next: [[NN-U1-06 Activation Functions]] · [[NN-U1 - Quick Revision]]
