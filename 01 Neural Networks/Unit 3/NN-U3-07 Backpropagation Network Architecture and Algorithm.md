---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Back Propagation networks"
  - "Architecture of Back-propagation (BP) Networks"
  - "Back-propagation Learning"
priority: "P1 — very high"
past_paper_count: 2
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit III · Topic 7: Backpropagation Network — Architecture and Algorithm (exam-answer format)

*[outside prof's notes]: Sivanandam & Deepa ch. 3 (back-propagation network: architecture, training algorithm, flowchart, learning factors), Zurada ch. 4 (multilayer feedforward networks, error back-propagation training), Haykin ch. 4 (multilayer perceptrons, derivation)* · [[NN-U3 - Quick Revision]] · [[NN - Home]]

> [!danger] ⭐ PRIORITY 1: asked in the real GU university paper as a long answer, or in both papers. Study this first and write it at full length.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q7 What is back-propagation learning? Architecture of BP networks [14]
> - PU Q6(a) Derive the BP weight-update equations [8]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list.

---

## Part A — Understand it
**Builds on:** [[NN-U3-05 Delta Learning Rule]] · [[NN-U3-03 Perceptron Learning Rule]]

**The problem.** A single layer of neurons can only draw one straight boundary per output, so it cannot solve XOR. A hidden layer fixes that — two hidden neurons can draw two lines and the output neuron can combine them. But how do we train the hidden weights? The delta rule needs a target for each neuron, and hidden neurons have none: the error is only visible at the output. This is the **credit assignment problem**.

**The core idea.** The total error E = ½Σ(t − y)² still depends on every weight in the network, just through more links. So we can still do gradient descent; the chain rule tells us how much each hidden weight contributed. Computing these contributions turns out to be a backward sweep: first work out an error term δ for each output neuron, then send those δ's back through the same weights to get each hidden neuron's δ. That backward flow of errors gives the method its name, **backpropagation**, and its rule is the **generalised delta rule**.

**How it works inside.** Each training pattern goes through three phases. **Feedforward:** inputs go to the hidden layer (z = f(v₀ + Σxv)) and then to the output (y = f(w₀ + Σzw)). **Backpropagation:** each output unit forms δₖ = (tₖ − yₖ) f′(y_inₖ), exactly the delta rule; each hidden unit collects δ_inⱼ = Σₖ δₖwⱼₖ — the output errors weighted by how strongly it feeds each output — and multiplies by its own slope, δⱼ = δ_inⱼ f′(z_inⱼ). **Update:** every weight changes by α × (δ of the unit it feeds) × (signal it carries).

**Why it works.** The hidden δ formula is not a guess: it is the derivative of E with respect to the hidden unit's net input. A hidden unit changes every output through its outgoing weights, so its blame is the sum of the output errors weighted by those links, scaled by how sensitive it was. With the binary sigmoid, f′ = f(1 − f) uses outputs already computed, so the backward pass costs about the same as the forward one.

**Where it breaks.** The error surface of a multilayer network has many valleys, so gradient descent can stop in a **local minimum**. Training can be slow, especially when sigmoids saturate and f′ becomes tiny, and the δ's shrink as they travel back. Results depend on the learning rate, the initial weights and the number of hidden units — the learning factors in the next note.

---

## Part B — 14-mark answer (about 7–8 pages)

> [!tip] Exam focus
> **(a) Asked in the real papers:** GU Q7 "What is a Back-propagation Learning? Also explain Architecture of Back-propagation Networks." [14] · PU Q6(a) "Derive the weight update equations for the Backpropagation (BP) Learning Algorithm … using the generalized Delta rule and gradient descent on Mean Squared Error (MSE)." [8] · PU Q6(b) BPN architecture and data flow [6] (answered in [[NN-U3-08 Backpropagation Numerical and Learning Factors]] Part C).
> **(b) Likely 14-mark variants and (c) what to write, in order:**
> 1. *"What is back-propagation learning? Explain the architecture of BP networks."* (GU Q7) → §1 with Diagram 1, §2 with the notation table, §3 (Diagram 2 and every layer point), §4 with Diagram 3, the phase table and Steps 0–9, Diagram 5, then §7–§11. Worked full answer: [[GU T-11680 Units III-IV (Q6-Q9)]].
> 2. *"Derive the weight-update equations of BP (generalised delta rule)."* (PU Q6a) → §2, notation, Diagram 2, §6 in full with Diagram 6 and the summary table, the "why the name" paragraph, then a one-line check from [[NN-U3-08 Backpropagation Numerical and Learning Factors]]; Part C of this note is the 7-mark version.
> 3. *"Explain the BP training algorithm with a flowchart."* → §2, Diagram 2, §4 (all steps, Diagrams 3–4, testing), §5 flowchart, summary table from §6, §8.
> 4. *"Why can a single-layer network not solve XOR? How does a BP network solve it?"* → §1 with Diagram 1, §2, Diagram 2, Diagram 3 with the phase table, §7 (universal approximation), §10 comparison table.

**Likely questions [predicted]:** "Explain the architecture and training algorithm of a back-propagation network with a flowchart." · "Derive the weight-update rules of the back-propagation algorithm (generalised delta rule)." · "Why is it called back-propagation? What are its three phases?" (The predicted ones are not from a paper.)

**Asked in the real pre-university paper:** "Derive the weight update equations for the Backpropagation (BP) Learning Algorithm in a Multi-Layer Feedforward Network with one hidden layer using the generalized Delta rule and gradient descent on Mean Squared Error (MSE)." [Pre-University 21-11-2026, Q6(a), 8 marks] · "Explain the architectural configuration and data flow of a standard Backpropagation Network (BPN) …" [Pre-University 21-11-2026, Q6(b), 6 marks; full answer in [[NN-U3-08 Backpropagation Numerical and Learning Factors]] Part C].

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction (why BP was needed) · Diagram 1 (XOR: one line is not enough) · Definition (boxed) |
| 2 | Notation table · Diagram 2 (architecture) · explanation of layers, weights, bias, activation |
| 3 | Diagram 3 (the three phases of one training step) · phase table · training algorithm Steps 0–5 |
| 4 | Steps 6–9 with formulas · Diagram 4 (early stopping graph) · testing algorithm |
| 5 | Diagram 5 (flowchart of BP training) |
| 6 | Derivation: output-layer weights · hidden-layer weights · Diagram 6 (errors sent back to a hidden unit) |
| 7 | Sigmoid derivative · summary table of update equations · why "back-propagation" · characteristics |
| 7½–8 | Merits/demerits table · applications · comparison table · conclusion |

### 1. Introduction
- Single-layer networks (perceptron, Adaline) can only form **linear** decision boundaries; **Minsky & Papert (1969)** showed they cannot solve XOR, and interest in ANNs fell.
- A network with a **hidden layer** of non-linear neurons can form curved boundaries and solve XOR — but there was no rule to set the hidden weights.
- The difficulty is the **credit assignment problem**: the error is seen only at the output, so how much is each hidden weight responsible?
- The answer — propagate the output errors backwards through the network with the chain rule — was described by Werbos (1974) and popularised by **Rumelhart, Hinton & Williams (1986)** as the **back-propagation** algorithm (the **generalised delta rule**).
- Backpropagation networks (multilayer perceptrons) became the most widely used ANN for classification and prediction.

> [!example] ✏️ Draw this — Diagram 1: why a hidden layer is needed (XOR)
> *Label:* the four XOR points (○ = output 1, ● = output 0), lines L1 and L2, "no single line works".
~~~
   x₂
    1 ┤  ○ (0,1)              ● (1,1)          ○ = output 1    ● = output 0
      │        ╲                    ╲
      │    L1    ╲              L2    ╲
      │            ╲                    ╲
    0 ┤  ● (0,0)     ╲        ○ (1,0)     ╲
      └───┬──────────────────────┬──────────── x₁
          0                      1
   a single neuron draws ONE line: it cannot put both ○ on one side and both ● on the other.
   hidden unit Z₁ draws L1, Z₂ draws L2; the output unit fires "between L1 and L2" → XOR
~~~
The hidden layer is what makes the boundary non-linear; backpropagation is what makes it possible to **train** the hidden weights.

### 2. Definition (draw a box around it)
> [!note] Definition
> A **back-propagation network (BPN)** is a **multilayer feedforward** network — an input layer, one or more hidden layers and an output layer — with continuous, differentiable activation functions (usually sigmoid), trained by the **back-propagation algorithm**: the input is propagated forward to produce an output, the output error is propagated **backward** layer by layer to compute an error term δ for every neuron, and every weight is updated by **gradient descent** on the total squared error. The learning rule is called the **generalised delta rule**.

**Notation (Sivanandam) — write it before the algorithm**

| Symbol | Meaning |
|---|---|
| x = (x₁ … xₙ) | input vector; t = (t₁ … tₘ) target vector |
| vᵢⱼ, v₀ⱼ | weight from input i to hidden unit j; bias of hidden unit j |
| wⱼₖ, w₀ₖ | weight from hidden unit j to output unit k; bias of output unit k |
| z_inⱼ, zⱼ | net input and output of hidden unit j |
| y_inₖ, yₖ | net input and output of output unit k |
| δₖ, δⱼ | error terms of output unit k and hidden unit j |
| α | learning rate (0 < α ≤ 1) |

### 3. Diagram 2 — Architecture of a back-propagation network
> [!example] ✏️ Draw this in the exam
> *Label:* input units X, hidden units Z, output units Y, weights vᵢⱼ and wⱼₖ, bias units 1 with v₀ⱼ and w₀ₖ, targets tₖ, the forward and backward arrows.
~~~
     INPUT LAYER              HIDDEN LAYER               OUTPUT LAYER
     (n units)                (p units)                  (m units)
                         1 ──(v₀ⱼ bias)            1 ──(w₀ₖ bias)
                              │                          │
   x₁ ──[X₁]──┬── v₁₁ ──────► [Z₁] ──┬──── w₁₁ ────────► [Y₁] ──► y₁   ◄── t₁
              ╲ ╱  v₁ⱼ                ╲ ╱  w₁ₖ
              ╱ ╲                     ╱ ╲
   xᵢ ──[Xᵢ]──┼── vᵢⱼ ──────► [Zⱼ] ──┼──── wⱼₖ ────────► [Yₖ] ──► yₖ   ◄── tₖ
              ╲ ╱                     ╲ ╱
              ╱ ╲                     ╱ ╲
   xₙ ──[Xₙ]──┴── vₙₚ ──────► [Zₚ] ──┴──── wₚₘ ────────► [Yₘ] ──► yₘ   ◄── tₘ

   ═══════════► FEEDFORWARD: signals x → z → y
   ◄═══════════ BACKPROPAGATION: errors δₖ (output) → δⱼ (hidden)
~~~
Explain under it (write as points):
- **Input layer:** only distributes the inputs; no computation, no activation.
- **Hidden layer:** each unit Zⱼ forms z_inⱼ = v₀ⱼ + Σ xᵢvᵢⱼ and outputs zⱼ = f(z_inⱼ); it extracts features that make the problem separable.
- **Output layer:** each unit Yₖ forms y_inₖ = w₀ₖ + Σ zⱼwⱼₖ and outputs yₖ = f(y_inₖ).
- **Bias units** (constant input 1) feed every hidden and output unit; their weights v₀ⱼ, w₀ₖ are learned like other weights.
- **Fully connected, feedforward:** every unit connects to every unit of the next layer; no connections within a layer or backwards. The *errors* travel backwards only during training.
- **Activation:** binary sigmoid f(x) = 1/(1 + e⁻ˣ), f′(x) = f(x)[1 − f(x)]; or bipolar sigmoid f(x) = 2/(1 + e⁻ˣ) − 1, f′(x) = ½[1 + f(x)][1 − f(x)]. It must be **continuous, differentiable and monotonically non-decreasing**.

### 4. Training algorithm (Sivanandam's steps, grouped into three phases)
Each training pattern passes through the network three times: once forwards (signals), once backwards (error terms), and once to change the weights.

> [!example] ✏️ Draw this — Diagram 3: the three phases of one training step
> *Label:* Phase I (forward, x → z → y), the error t − y, Phase II (backward, δₖ → δⱼ), Phase III (updates of w and v).
~~~
   PHASE I   FEEDFORWARD     x ──► hidden zⱼ = f(z_inⱼ) ──► output yₖ = f(y_inₖ)
                                                                  │
                                                         error  tₖ − yₖ
                                                                  ▼
   PHASE II  BACKPROPAGATE   δⱼ = (Σₖ δₖwⱼₖ) f′(z_inⱼ) ◄── δₖ = (tₖ − yₖ) f′(y_inₖ)
                                     │                            │
                                     ▼                            ▼
   PHASE III UPDATE          Δvᵢⱼ = α δⱼ xᵢ               Δwⱼₖ = α δₖ zⱼ
   one pattern = Phase I + II + III ;  one epoch = all patterns
~~~

| Phase | Direction | What is computed | Key formulas |
|---|---|---|---|
| I Feedforward | Input → output | z_inⱼ, zⱼ, y_inₖ, yₖ | z_inⱼ = v₀ⱼ + Σ xᵢvᵢⱼ; yₖ = f(y_inₖ) |
| II Backpropagation of error | Output → input | δₖ, δⱼ, all Δw and Δv | δₖ = (tₖ − yₖ) f′(y_inₖ); δⱼ = (Σ δₖwⱼₖ) f′(z_inⱼ) |
| III Weight update | All layers at once | New w, w₀, v, v₀ | w ← w + Δw; v ← v + Δv |
| Testing (after training) | Input → output | yₖ only | Phase I only, no δ |

**Step 0 — Initialise** weights and biases to small random values (e.g. −0.5 to 0.5); choose α.
**Step 1 —** While the stopping condition is false, do Steps 2–9 (one epoch = all training pairs).
**Step 2 —** For each training pair (x, t), do Steps 3–8.

**Phase I — Feedforward**
- **Step 3:** each input unit receives xᵢ and sends it to all hidden units.
- **Step 4:** each hidden unit: **z_inⱼ = v₀ⱼ + Σᵢ xᵢ vᵢⱼ**, **zⱼ = f(z_inⱼ)**; send zⱼ to the output units.
- **Step 5:** each output unit: **y_inₖ = w₀ₖ + Σⱼ zⱼ wⱼₖ**, **yₖ = f(y_inₖ)**.

**Phase II — Backpropagation of error**
- **Step 6:** each output unit compares yₖ with its target:
  **δₖ = (tₖ − yₖ) f′(y_inₖ)**
  and computes its weight corrections **Δwⱼₖ = α δₖ zⱼ**, **Δw₀ₖ = α δₖ**; it sends δₖ back to the hidden layer.
- **Step 7:** each hidden unit sums the δ's it receives, weighted by its outgoing weights:
  **δ_inⱼ = Σₖ δₖ wⱼₖ**,  **δⱼ = δ_inⱼ f′(z_inⱼ)**
  and computes **Δvᵢⱼ = α δⱼ xᵢ**, **Δv₀ⱼ = α δⱼ**.

**Phase III — Weight and bias update**
- **Step 8:** **wⱼₖ(new) = wⱼₖ(old) + Δwⱼₖ**, **w₀ₖ(new) = w₀ₖ(old) + Δw₀ₖ**; **vᵢⱼ(new) = vᵢⱼ(old) + Δvᵢⱼ**, **v₀ⱼ(new) = v₀ⱼ(old) + Δv₀ⱼ**.
  (Note: δ_inⱼ in Step 7 uses the **old** wⱼₖ — update only after all δ's are computed.)
- **Step 9 — Stopping condition:** stop when the total squared error E = ½ ΣΣ(tₖ − yₖ)² over the epoch falls below a tolerance, or after a fixed number of epochs, or when the error on a validation set starts to rise.

> [!example] ✏️ Draw this — Diagram 4: stopping by validation error (early stopping)
> *Label:* axes (E, epochs), training-error curve (keeps falling), validation-error curve (falls, then rises), the STOP point at its minimum.
~~~
   E
    │●○
    │  ●  ○                               ○ validation error (new data)
    │    ●   ○                 ○   ○
    │      ●    ○   ○   ○   ○              ← rising again: overfitting
    │         ●                            ● training error keeps falling
    │             ●    ●
    │                      ●    ●    ●
    └─────────────────┬────────────────────── epochs
                STOP here (lowest validation error)
~~~
Training error alone always keeps falling, so it cannot tell when the network starts memorising the training set; the validation curve can.

**Testing (application) algorithm:** initialise the trained weights; for each test input do **only Phase I** (Steps 3–5) and take yₖ (thresholded if a class is needed). No δ, no update.

### 5. Diagram 5 — Flowchart of BP training
> [!example] ✏️ Draw this in the exam
> *Label:* initialise, take (x, t), the three phase boxes with their formulas, "last pair?", "E < tolerance?", STOP.
~~~
   ┌──────────────────────────────────────────┐
   │ START: initialise v, w (small random), α  │
   └─────────────────────┬────────────────────┘
                         ▼
   ┌──────────────────────────────────────────┐
   │ Take next training pair (x, t)            │◄─────────────────────┐
   └─────────────────────┬────────────────────┘                      │
                         ▼                                           │
   ┌──────────────────────────────────────────┐                      │
   │ PHASE I  z_inⱼ = v₀ⱼ + Σ xᵢvᵢⱼ ; zⱼ = f()  │                      │
   │          y_inₖ = w₀ₖ + Σ zⱼwⱼₖ ; yₖ = f()  │                      │
   └─────────────────────┬────────────────────┘                      │
                         ▼                                           │
   ┌──────────────────────────────────────────┐                      │
   │ PHASE II δₖ = (tₖ − yₖ) f′(y_inₖ)          │                      │
   │          δⱼ = (Σₖ δₖwⱼₖ) f′(z_inⱼ)          │                      │
   └─────────────────────┬────────────────────┘                      │
                         ▼                                           │
   ┌──────────────────────────────────────────┐                      │
   │ PHASE III wⱼₖ += αδₖzⱼ ; w₀ₖ += αδₖ        │                      │
   │           vᵢⱼ += αδⱼxᵢ ; v₀ⱼ += αδⱼ        │                      │
   └─────────────────────┬────────────────────┘                      │
                         ▼                                           │
                ┌─────────────────┐   no                             │
                │ last pair of    │──────────────────────────────────┤
                │ the epoch?      │                                  │
                └────────┬────────┘                                  │
                         ▼ yes                                       │
                ┌─────────────────┐   no                             │
                │ E < tolerance?  │──────── next epoch ──────────────┘
                └────────┬────────┘
                         ▼ yes
                       STOP  (use Phase I only for testing)
~~~

### 6. Derivation of the update rules (generalised delta rule)
**Error for one pattern:** **E = ½ Σₖ (tₖ − yₖ)²**, with yₖ = f(y_inₖ), y_inₖ = w₀ₖ + Σⱼ zⱼwⱼₖ, zⱼ = f(z_inⱼ), z_inⱼ = v₀ⱼ + Σᵢ xᵢvᵢⱼ.
**Gradient descent:** every weight moves by **Δ(weight) = −α ∂E/∂(weight)**.

**(a) Hidden → output weights wⱼₖ.** wⱼₖ affects only yₖ, so by the chain rule E → yₖ → y_inₖ → wⱼₖ:
- ∂E/∂yₖ = −(tₖ − yₖ)
- ∂yₖ/∂y_inₖ = f′(y_inₖ)
- ∂y_inₖ/∂wⱼₖ = zⱼ
- ⇒ ∂E/∂wⱼₖ = −(tₖ − yₖ) f′(y_inₖ) zⱼ = **−δₖ zⱼ**, where **δₖ = (tₖ − yₖ) f′(y_inₖ)**
- ⇒ **Δwⱼₖ = α δₖ zⱼ** (and for the bias, input 1: **Δw₀ₖ = α δₖ**). This is the ordinary delta rule for the output layer.

**(b) Input → hidden weights vᵢⱼ.** vᵢⱼ affects zⱼ, and zⱼ affects **every** output y₁ … yₘ, so we must sum over k:
- ∂E/∂vᵢⱼ = Σₖ (∂E/∂yₖ)(∂yₖ/∂y_inₖ)(∂y_inₖ/∂zⱼ) · (∂zⱼ/∂z_inⱼ)(∂z_inⱼ/∂vᵢⱼ)
- = Σₖ [−(tₖ − yₖ) f′(y_inₖ)] wⱼₖ · f′(z_inⱼ) · xᵢ
- = −[Σₖ δₖ wⱼₖ] f′(z_inⱼ) xᵢ = **−δⱼ xᵢ**, where **δⱼ = (Σₖ δₖ wⱼₖ) f′(z_inⱼ)**
- ⇒ **Δvᵢⱼ = α δⱼ xᵢ** (bias: **Δv₀ⱼ = α δⱼ**).

This is the answer to the **credit assignment problem**: a hidden unit has no target of its own, so its "error" is the sum of the output errors it contributed to, each weighted by the connection that carried its signal there, and scaled by its own slope f′(z_inⱼ).

> [!example] ✏️ Draw this — Diagram 6: output errors sent back to one hidden unit
> *Label:* hidden unit Zⱼ, the output δ's δ₁ … δₘ, the (old) weights wⱼ₁ … wⱼₘ, δ_inⱼ, δⱼ and the resulting Δvᵢⱼ.
~~~
                                   ◄── wⱼ₁ ─────── δ₁   (output unit Y₁)
   [ Zⱼ ]   δ_inⱼ = Σₖ δₖ wⱼₖ      ◄── wⱼ₂ ─────── δ₂   (output unit Y₂)
            δⱼ = δ_inⱼ · f′(z_inⱼ)  ◄── wⱼₘ ─────── δₘ   (output unit Yₘ)
     │
     ▼
   Δvᵢⱼ = α δⱼ xᵢ   for every input xᵢ feeding Zⱼ
   errors travel BACK along the same weights the signals used forward (old values of w)
~~~

**(c) Derivative of the binary sigmoid** (needed for numericals): f(x) = 1/(1 + e⁻ˣ) ⇒ f′(x) = e⁻ˣ/(1 + e⁻ˣ)² = f(x)[1 − f(x)]. So **f′(y_inₖ) = yₖ(1 − yₖ)** and **f′(z_inⱼ) = zⱼ(1 − zⱼ)** — computed from outputs already known.

> [!success] Result — the generalised delta rule
> For any weight: **Δw = α × δ (of the unit the weight feeds) × input carried by the weight**. Output units: δₖ = (tₖ − yₖ) f′(y_inₖ). Hidden units: δⱼ = (Σₖ δₖwⱼₖ) f′(z_inⱼ) — the errors of the next layer, sent back through the same weights. For more hidden layers, repeat (b) layer by layer.

**Summary of the update equations (binary sigmoid)**

| Layer | Error term δ | Weight update | Bias update |
|---|---|---|---|
| Output unit k | δₖ = (tₖ − yₖ) yₖ(1 − yₖ) | Δwⱼₖ = α δₖ zⱼ | Δw₀ₖ = α δₖ |
| Hidden unit j | δⱼ = (Σₖ δₖ wⱼₖ) zⱼ(1 − zⱼ) | Δvᵢⱼ = α δⱼ xᵢ | Δv₀ⱼ = α δⱼ |
| Any extra hidden layer | δ of the layer above, sent back through its weights, × own f′ | α × δ × input on the weight | α × δ |

In the standard 2-2-1 numerical ([[NN-U3-08 Backpropagation Numerical and Learning Factors]]) one pass of these three phases raises the output from 0.5227 to 0.5363 for target 1: the error falls, as gradient descent promises.

**Why the name "back-propagation":** the δ of a hidden unit is built from the δ's of the layer above, so the error terms are computed starting at the output and moving **backwards** towards the input — the reverse of the forward signal flow.

### 7. Characteristics / properties
1. **Multilayer, feedforward, fully connected**; at least one hidden layer.
2. **Supervised**; uses targets only at the output layer.
3. **Gradient descent** on total squared error; each phase is local (a unit needs only its inputs, its δ and its outgoing weights).
4. **Differentiable activation** required (sigmoid); f′ is computed from the output.
5. **Universal approximator:** one hidden layer with enough sigmoid units can approximate any continuous function to any accuracy (Cybenko/Hornik; Haykin ch. 4).
6. **Iterative** — usually many epochs; result depends on α, initial weights, number of hidden units (see [[NN-U3-08 Backpropagation Numerical and Learning Factors]]).

### 8. Merits and demerits (short; detailed in the next note)

| Merits | Demerits |
|---|---|
| Solves non-linearly separable problems (XOR) | May get stuck in local minima |
| General method for any number of layers | Slow convergence (many epochs) |
| Simple, local computations; easy to implement | Sensitive to α, initial weights, architecture |
| Learns continuous mappings (regression) as well as classes | Black box; can overfit |

### 9. Applications
- **Character and handwriting recognition** (e.g. postal codes).
- **Speech recognition and synthesis** (e.g. NETtalk, text-to-speech).
- **Prediction / forecasting:** load demand, stock prices, weather.
- **Control and signal processing:** robot arm control, noise cancellation.
- **Medical diagnosis and image compression** (auto-encoder BPNs).

### 10. Comparison: single-layer delta rule vs backpropagation (always include)

| Basis | Delta rule (single layer) | Back-propagation |
|---|---|---|
| Layers trained | Output only | Output + all hidden layers |
| Error term | δ = (t − y) f′(y_in) | δₖ as delta rule; δⱼ = (Σ δₖwⱼₖ) f′(z_inⱼ) |
| Decision boundary | Linear | Non-linear (any shape) |
| XOR | Cannot solve | Solves |
| Error surface | Single minimum (linear unit) | Many local minima |
| Computation | One phase | Three phases: forward, backward, update |

### 11. Conclusion
- A back-propagation network is a multilayer feedforward network with sigmoid units, trained by the generalised delta rule.
- Each training step has three phases — feedforward, backpropagation of δ's, and weight update — and the update rules follow from the chain rule applied to E = ½Σ(t − y)².
- By giving hidden units an error signal, it removed the single-layer limitation and made multilayer networks practical, at the cost of slow training and possible local minima.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "Derive the weight update equations for the Backpropagation (BP) Learning Algorithm in a Multi-Layer Feedforward Network with one hidden layer using the generalized Delta rule and gradient descent on Mean Squared Error (MSE)." [Pre-University 21-11-2026, Q6(a), 8 marks]
(In the paper this part carries 8 marks, so write the full 3½ pages. The paper writes **η** for the learning rate; Part B, following Sivanandam, writes α. Say this in one line at the top of your answer.)

*Page plan: Page 1: introduction, definition, Diagram 1 with notation · Page 2: error function, gradient descent, output-layer derivation with Diagram 2 (chain for wⱼₖ) · Page 3: Diagram 3 (paths to the error), hidden-layer derivation, sigmoid derivative · Page 3½–4: summary table, one-iteration check, comparison, conclusion.*

### C1. Introduction
A single-layer network can only draw a straight decision boundary, so it cannot solve XOR. A hidden layer solves this but creates the **credit-assignment problem**: the error is seen only at the output, and hidden neurons have no targets. Backpropagation answers it with the **chain rule**: the output error is sent backwards through the same weights to give every hidden neuron its own error term (Werbos 1974; Rumelhart, Hinton & Williams 1986).

### C2. Definition
> [!note] Definition: Backpropagation (generalised delta rule)
> **Backpropagation** is a supervised algorithm for multilayer feedforward networks with differentiable activations. It computes the output (forward pass), measures the squared error, propagates error terms **δ** backwards from the output layer to the hidden layer, and changes every weight by gradient descent: **Δw = −η ∂E/∂w = η × δ × (input carried by that weight)**.

### C3. Diagram 1: network and notation
> [!example] ✏️ Draw this
~~~
   INPUT xᵢ (i = 1..n)     HIDDEN zⱼ (j = 1..p)      OUTPUT yₖ (k = 1..m)
                        1 ─(v₀ⱼ)                  1 ─(w₀ₖ)
    x₁ ──┐   vᵢⱼ        ┌──► z₁ ──┐    wⱼₖ       ┌──► y₁ ──► compare with t₁
    xₙ ──┘              └──► zₚ ──┘              └──► yₘ ──► compare with tₘ
   ═══════► forward: x → z → y        ◄═══════ backward: δₖ → δⱼ
~~~
z_inⱼ = v₀ⱼ + Σᵢ xᵢvᵢⱼ, zⱼ = f(z_inⱼ); y_inₖ = w₀ₖ + Σⱼ zⱼwⱼₖ, yₖ = f(y_inₖ); f = binary sigmoid; bias input = 1.

### C4. Error function and gradient descent
For one pattern, **E = ½ Σₖ (tₖ − yₖ)²**. Squaring makes all errors positive and punishes large ones more; the ½ cancels the 2 on differentiating. Gradient descent moves each weight against its slope: **Δw = −η ∂E/∂w**. So the whole derivation is: find ∂E/∂w for each weight.

### C5. Step 1: output-layer weights wⱼₖ
wⱼₖ affects E along one path: wⱼₖ → y_inₖ → yₖ → E.

| Factor | Value | Reason |
|---|---|---|
| ∂E/∂yₖ | −(tₖ − yₖ) | only the k-th term of E contains yₖ |
| ∂yₖ/∂y_inₖ | f′(y_inₖ) | slope of the activation |
| ∂y_inₖ/∂wⱼₖ | zⱼ | only the term zⱼwⱼₖ contains wⱼₖ |

So ∂E/∂wⱼₖ = −(tₖ − yₖ) f′(y_inₖ) zⱼ. Define **δₖ = (tₖ − yₖ) f′(y_inₖ)**; then
**Δwⱼₖ = η δₖ zⱼ** and **Δw₀ₖ = η δₖ**. This is the ordinary delta rule with inputs zⱼ.

> [!example] ✏️ Draw this (Diagram 2: chain for an output weight)
> *Label:* wⱼₖ → y_inₖ → yₖ → E with zⱼ, f′(y_inₖ), −(tₖ − yₖ) on the arrows.
~~~
   wⱼₖ ──(zⱼ)──► y_inₖ ──(f′(y_inₖ))──► yₖ ──(−(tₖ − yₖ))──► E = ½ Σ(tₖ − yₖ)²
   ∂E/∂wⱼₖ = −(tₖ − yₖ) f′(y_inₖ) zⱼ = −δₖ zⱼ    ⇒   Δwⱼₖ = α δₖ zⱼ
   (only ONE path: wⱼₖ reaches E through yₖ alone)
~~~

### C6. Step 2: hidden-layer weights vᵢⱼ
> [!example] ✏️ Draw this (Diagram 3: paths from a hidden weight to the error)
~~~
                                  ┌──► y_in₁ → y₁ ──┐
   vᵢⱼ ──► z_inⱼ ──► zⱼ ──────────┼──► y_in₂ → y₂ ──┼──► E = ½ Σ (tₖ − yₖ)²
        (× xᵢ)   (f′(z_inⱼ))      └──► y_inₘ → yₘ ──┘
   backward:  δⱼ = f′(z_inⱼ) · [ δ₁wⱼ₁ + δ₂wⱼ₂ + … + δₘwⱼₘ ]
~~~
zⱼ feeds every output unit, so the chain rule adds m paths:
∂E/∂vᵢⱼ = Σₖ [−(tₖ − yₖ) f′(y_inₖ)] · wⱼₖ · f′(z_inⱼ) · xᵢ = −[Σₖ δₖwⱼₖ] f′(z_inⱼ) xᵢ.
Define **δⱼ = f′(z_inⱼ) Σₖ δₖ wⱼₖ** (output errors sent back through the same weights); then
**Δvᵢⱼ = η δⱼ xᵢ** and **Δv₀ⱼ = η δⱼ**.

### C7. Step 3: derivative of the binary sigmoid
f(x) = 1/(1 + e⁻ˣ) ⇒ f′(x) = e⁻ˣ/(1 + e⁻ˣ)² = **f(x)[1 − f(x)]**, so δₖ = (tₖ − yₖ)yₖ(1 − yₖ) and δⱼ = zⱼ(1 − zⱼ)Σₖ δₖwⱼₖ, computed from outputs already found.

### C8. Final update equations (box this)

| Layer | Error term | Weight change | Bias change |
|---|---|---|---|
| Output | δₖ = (tₖ − yₖ) f′(y_inₖ) | Δwⱼₖ = η δₖ zⱼ | Δw₀ₖ = η δₖ |
| Hidden | δⱼ = f′(z_inⱼ) Σₖ δₖwⱼₖ | Δvᵢⱼ = η δⱼ xᵢ | Δv₀ⱼ = η δⱼ |

Compute all δ's with the **old** weights, then update every weight.

### C9. Check on the standard 2-2-1 example
x = [0, 1], t = 1, η = 0.25: forward pass gives y = 0.5227; δₖ = (1 − 0.5227)(0.5227)(0.4773) = 0.1191; δ₁ = 0.5498 × 0.4502 × (0.1191 × 0.4) = 0.0118. Then w₁ = 0.4 + 0.25 × 0.1191 × 0.5498 = **0.4164** and v₂₁ = −0.1 + 0.25 × 0.0118 × 1 = **−0.0971**. All new weights: w₁ = 0.4164, w₂ = 0.1212, w₀ = −0.1702; v₁₁ = 0.6 and v₁₂ = −0.3 (unchanged, because x₁ = 0); v₂₁ = −0.0971, v₂₂ = 0.4006, v₀₁ = 0.3029, v₀₂ = 0.5006. With these, y = **0.5363** and E falls from 0.1139 to 0.1075: the derived rule lowers the error.

**Properties of the derived rule (write as points).**
1. **Local:** each weight needs only its own input, the δ of the unit it feeds and, for hidden units, the outgoing weights.
2. **Same form at every layer** (η × δ × input), so it extends to any number of hidden layers by repeating Step 2.
3. **Errors shrink backwards:** each layer multiplies δ by f′ ≤ 0.25, as seen above (0.1191 at the output, 0.0118 one layer back).
4. **A weight learns only when its input is active:** v₁₁ and v₁₂ did not change because x₁ = 0.
5. **With momentum α:** Δw(t + 1) = ηδz + αΔw(t), the same rule plus a fraction of the last change.

| Basis | Delta rule (single layer) | Generalised delta rule |
|---|---|---|
| Layers trained | Output only | Output and hidden |
| Error term | δ = (t − y)f′(y_in) | adds δⱼ = f′(z_inⱼ)Σδₖwⱼₖ |
| Boundary | Linear | Non-linear (solves XOR) |
| Error surface | One minimum (linear unit) | Many local minima |

### C10. Conclusion
The chain rule on E = ½Σ(tₖ − yₖ)² gives Δwⱼₖ = ηδₖzⱼ for output weights and Δvᵢⱼ = ηδⱼxᵢ for hidden weights, with δⱼ built from the output δ's sent backwards. Every weight follows one pattern, η × δ × input, so the rule extends to any number of layers.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker (about 200–250 words, one page): **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) Why is it called back-propagation?
**Definition.** The algorithm is called **back-propagation** because the **error** computed at the output layer is **propagated backwards**, layer by layer, through the same weights, to give every hidden neuron its own error term δ, which is then used to update its weights.

**Explanation.** In a multilayer network only the output neurons have targets, so only they can compute an error directly. A hidden neuron's share of the blame depends on how strongly it is connected to output neurons that erred. The chain rule gives exactly this: δⱼ = f′(z_inⱼ) Σₖ δₖwⱼₖ. Signals flow forward during recall, but during training the error terms flow in the opposite direction, from output to input.

~~~
   forward:   x ──► hidden z ──► output y ──► compare with t
   backward:  Δv ◄── δⱼ ◄────── δₖ ◄──────── error (t − y)
~~~

**Key points.**
- It solves the **credit-assignment problem** for hidden neurons.
- The backward pass uses the same weights wⱼₖ as the forward pass.
- It is gradient descent on E = ½Σ(t − y)², computed efficiently layer by layer.
- Proposed by Werbos (1974), popularised by Rumelhart, Hinton and Williams (1986).

**Example.** In the 2-2-1 net, δₖ = 0.1191 at the output is sent back through w₁ = 0.4 and w₂ = 0.1, giving δ₁ = 0.0118 and δ₂ = 0.0024 for the hidden units.

**Conclusion.** The name describes the backward flow of error terms during training.

### (b) What are the three phases of BP training?
**Definition.** Each training step of a back-propagation network has three phases: **(I) feedforward** of the input, **(II) back-propagation of the error** terms δ, and **(III) weight and bias update**.

**Explanation.** In Phase I the input passes through the hidden layer to the output, giving zⱼ and yₖ. In Phase II the output error terms δₖ = (tₖ − yₖ)f′(y_inₖ) are computed and sent back to give δⱼ = f′(z_inⱼ)Σₖ δₖwⱼₖ. In Phase III every weight changes by α × δ × input. All δ's are computed with the old weights before any weight is changed.

| Phase | Computes | Formula |
|---|---|---|
| I Feedforward | zⱼ, yₖ | zⱼ = f(v₀ⱼ + Σxᵢvᵢⱼ), yₖ = f(w₀ₖ + Σzⱼwⱼₖ) |
| II Backpropagation | δₖ, δⱼ | δₖ = (tₖ − yₖ)f′(y_inₖ); δⱼ = f′(z_inⱼ)Σδₖwⱼₖ |
| III Update | new w, v | Δwⱼₖ = αδₖzⱼ; Δvᵢⱼ = αδⱼxᵢ |

**Key points.**
- Testing uses Phase I only; there is no δ and no update.
- One epoch applies the three phases to every training pair.
- Training stops when the total error is below a tolerance or the validation error rises.

**Example.** 2-2-1 net, x = [0, 1], t = 1, α = 0.25: Phase I gives y = 0.5227, Phase II gives δₖ = 0.1191, Phase III gives w₁ = 0.4164; the next forward pass gives y = 0.5363.

**Conclusion.** Forward, backward, update: three phases repeated until the error is small.

### (c) State the generalised delta rule.
**Definition.** The **generalised delta rule** is the back-propagation weight-update rule: every weight changes by **Δw = α · δ · (input carried by that weight)**, where δ is the error term of the neuron the weight feeds.

**Explanation.** For an output neuron δₖ = (tₖ − yₖ) f′(y_inₖ), which is the ordinary delta rule. For a hidden neuron there is no target, so its δ is built from the δ's of the layer above, sent back through the connecting weights: δⱼ = f′(z_inⱼ) Σₖ δₖwⱼₖ. "Generalised" means the same delta rule now works for hidden layers too.

| Weight | Update |
|---|---|
| Hidden → output wⱼₖ | Δwⱼₖ = α δₖ zⱼ |
| Output bias w₀ₖ | Δw₀ₖ = α δₖ |
| Input → hidden vᵢⱼ | Δvᵢⱼ = α δⱼ xᵢ |
| Hidden bias v₀ⱼ | Δv₀ⱼ = α δⱼ |

**Key points.**
- For the binary sigmoid f′ = f(1 − f), computed from the output already found.
- Derived by the chain rule from E = ½Σ(tₖ − yₖ)², so each step is gradient descent.
- The same form holds for any number of hidden layers: repeat the hidden-layer formula layer by layer.
- All δ's are computed with the **old** weights; only then are the weights changed.
- With momentum μ it becomes Δw(t + 1) = αδ·input + μΔw(t).

**Example.** w₁ = 0.4 + 0.25 × 0.1191 × 0.5498 = 0.4164; v₂₁ = −0.1 + 0.25 × 0.0118 × 1 = −0.0971.

**Conclusion.** One rule, α × δ × input, trains every layer of the network.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Need (XOR) + definition + notation + architecture + 9-step algorithm + flowchart + two-part derivation + table fills 7–8 pages for a 14-marker.

## Check your understanding
1. Why must δ_inⱼ be computed with the old wⱼₖ rather than the updated ones?
   *Hint:* The gradient is taken at one point on the error surface.
2. Why would a step (hard-limit) activation make backpropagation impossible?
   *Hint:* Look at the f′ factor in both δ formulas.
3. If all hidden weights start equal, why do the hidden units never become different?
   *Hint:* Compare their z values and δ values on every pattern.

> [!tip] Remember (last-minute)
> - BPN = multilayer feedforward + sigmoid + generalised delta rule (Rumelhart, Hinton & Williams 1986).
> - Phase I: z = f(v₀ + Σxv), y = f(w₀ + Σzw). Phase II: **δₖ = (t − y)f′(y_in)**, **δⱼ = (Σδₖwⱼₖ)f′(z_in)**. Phase III: **Δw = αδ × input**.
> - Binary sigmoid f′ = f(1 − f); bipolar f′ = ½(1 + f)(1 − f).
> - Derivation: chain rule E → y → y_in → w; for v, sum over all outputs k.
> - Testing = Phase I only. Use old weights for δ_in, then update.

---
Previous: [[NN-U3-06 Competitive Learning Rule]] · Next: [[NN-U3-08 Backpropagation Numerical and Learning Factors]] · [[NN-U3 - Quick Revision]]
