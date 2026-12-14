---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Back-propagation Learning"
priority: "P2 — high"
past_paper_count: 2
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit III · Topic 8: Backpropagation — Numerical and Learning Factors (exam-answer format)

*[outside prof's notes]: Sivanandam & Deepa ch. 3 (BPN worked example, learning factors of back-propagation, merits and demerits), Zurada ch. 4 (learning factors: initial weights, learning constant, momentum, network architecture), Haykin ch. 4 (momentum, local minima, generalisation)* · [[NN-U3 - Quick Revision]] · [[NN - Home]]

> [!warning] PRIORITY 2 — asked in one of the two real papers.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - PU Q1(e) Purpose of the momentum term [2]
> - PU Q6(b) BPN data flow; η, α; local minima; vanishing gradient [6]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list.

---

## Part A — Understand it
**Builds on:** [[NN-U3-07 Backpropagation Network Architecture and Algorithm]]

**The problem.** The backpropagation formulas are easy to state but easy to misapply in an exam: which weight is multiplied by which δ, which input, which old or new value. And in practice, the same algorithm can train in minutes or fail completely depending on a handful of choices. This note covers both: one full worked iteration, and the factors that decide whether training succeeds.

**How the numerical works.** Every BP iteration is three tables. The **forward** table computes each hidden unit's net input and sigmoid output, then the output unit's. The **backward** table computes δₖ = (t − y) y(1 − y) at the output, then each hidden δⱼ = δₖ wⱼ zⱼ(1 − zⱼ), using the old weights. The **update** table changes every weight by α × δ × (the signal on that weight); bias weights use the signal 1. A final forward pass with the new weights should give an output closer to the target — in the standard 2-2-1 example, 0.5227 becomes 0.5363 for target 1.

**What the numbers teach.** A weight whose input is 0 does not change at all, because it carried nothing and so cannot be blamed. The hidden δ's are much smaller than the output δ, because each backward step multiplies by a weight and by a sigmoid slope of at most 0.25 — so layers far from the output learn slowly. And a hidden unit with a larger outgoing weight gets a larger share of the blame.

**Why the learning factors matter.** Gradient descent only follows the local slope. Large initial weights put sigmoids in their flat regions, where the slope is nearly zero; identical initial weights make every hidden unit learn the same thing. A large learning rate overshoots, a small one crawls; **momentum** adds part of the previous step so consistent directions speed up and zig-zags cancel. Too few hidden units cannot fit the data; too many memorise it. Because the error surface has many valleys, the descent can stop in a **local minimum**.

**Where it breaks.** BP has no guarantee of finding the best weights, needs many epochs, and its learned weights are hard to interpret. These are the demerits examiners expect, and the factors above are the practical ways to reduce them.

---

## Part B — 14-mark answer (about 7–8 pages)

**Likely questions [predicted]:** "Using back-propagation, find the new weights of the network shown (2-2-1, binary sigmoid) for input [0, 1], target 1, α = 0.25." · "Discuss the factors affecting back-propagation learning." · "What is momentum? Explain local minima. Give merits and demerits of BPN." (The predicted ones are not from a paper.)

**Asked in the real pre-university paper:** "Explain the architectural configuration and data flow of a standard Backpropagation Network (BPN). Discuss the role of learning rate (η), momentum factor (α), and strategies to overcome local minima and vanishing gradient issues." [Pre-University 21-11-2026, Q6(b), 6 marks] · "What is the purpose of the Momentum term (α) in the Backpropagation learning algorithm?" [Pre-University 21-11-2026, Q1(e), 2 marks].

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · given network (Diagram 1) · data · formulas |
| 2 | Phase I table · Phase II table |
| 3 | Phase III table · boxed new weights · check (new output) · points under the numerical |
| 4 | Diagram 2 (the iteration drawn on the network: forward values, backward δ's) |
| 5 | Learning factors 1–2: initial weights, learning rate with Diagram 3 (error curves for small/good/large α) |
| 6 | Factor 3: momentum with mini-numerical and Diagram 4 (zig-zag vs smooth path) · factor 4: hidden units |
| 7 | Factor 5: local minima (Diagram 5) · factors 6–7 · summary table of factors |
| 7½ | Merits/demerits table · conclusion |

### 1. Introduction
- Back-propagation trains a multilayer network in three phases: feedforward, backpropagation of the error terms δ, and weight update (see [[NN-U3-07 Backpropagation Network Architecture and Algorithm]]).
- Exams test it in two ways: a **numerical** (one complete iteration on a small network) and a **theory question** on what affects learning.
- The numerical shows the mechanism concretely; the learning factors explain why practical BP training can be slow or fail.

### 2. Definition (draw a box around it)
> [!note] Definition
> **Back-propagation learning** is supervised gradient-descent training of a multilayer feedforward network: for each training pattern the output is computed (feedforward), the error terms **δₖ = (tₖ − yₖ) f′(y_inₖ)** and **δⱼ = (Σₖ δₖwⱼₖ) f′(z_inⱼ)** are computed backwards, and every weight is changed by **Δw = α · δ · (input to that weight)**. **Learning factors** are the choices — initial weights, learning rate, momentum, network size, training data — that control its speed and success.

### 3. Worked numerical (Sivanandam's 2-2-1 example)
**Problem.** Find the new weights for the network below when presented with input **x = [0, 1]**, target **t = 1**, learning rate **α = 0.25**, binary sigmoid activation f(x) = 1/(1 + e⁻ˣ).

> [!example] ✏️ Draw this in the exam — Diagram 1 (the given network)
~~~
                    1                          1
                    │ v₀₁ = 0.3                │ w₀ = −0.2
                    ▼                          ▼
   x₁ = 0 ──[X₁]──┬── v₁₁ = 0.6 ───► [Z₁] ──── w₁ = 0.4 ───► [Y] ──► y   (t = 1)
                  ╲ ╱                                          ▲
                  ╱ ╲  v₁₂ = −0.3                              │
                 ╱   ╲ v₂₁ = −0.1                              │
   x₂ = 1 ──[X₂]──┴── v₂₂ = 0.4 ───► [Z₂] ──── w₂ = 0.1 ──────┘
                    ▲
                    │ v₀₂ = 0.5
                    1
~~~
**Given weights:** v₁₁ = 0.6, v₂₁ = −0.1, v₀₁ = 0.3 (into Z₁) · v₁₂ = −0.3, v₂₂ = 0.4, v₀₂ = 0.5 (into Z₂) · w₁ = 0.4, w₂ = 0.1, w₀ = −0.2 (into Y).

**Formulas used:** z_inⱼ = v₀ⱼ + Σ xᵢvᵢⱼ · zⱼ = f(z_inⱼ) · y_in = w₀ + Σ zⱼwⱼ · y = f(y_in) · δₖ = (t − y) y(1 − y) · δⱼ = δₖwⱼ · zⱼ(1 − zⱼ) · Δw = αδₖzⱼ · Δvᵢⱼ = αδⱼxᵢ.

#### Phase I — Feedforward

| Quantity | Calculation | Value |
|---|---|---|
| z_in₁ | v₀₁ + x₁v₁₁ + x₂v₂₁ = 0.3 + 0(0.6) + 1(−0.1) | 0.2 |
| z₁ | 1/(1 + e^−0.2) | 0.5498 |
| z_in₂ | v₀₂ + x₁v₁₂ + x₂v₂₂ = 0.5 + 0(−0.3) + 1(0.4) | 0.9 |
| z₂ | 1/(1 + e^−0.9) | 0.7109 |
| y_in | w₀ + z₁w₁ + z₂w₂ = −0.2 + 0.5498(0.4) + 0.7109(0.1) | 0.0910 |
| y | 1/(1 + e^−0.0910) | **0.5227** |

Error before training: E = ½(1 − 0.5227)² = 0.1139.

#### Phase II — Backpropagation of error

| Quantity | Calculation | Value |
|---|---|---|
| f′(y_in) | y(1 − y) = 0.5227 × 0.4773 | 0.2495 |
| δₖ | (t − y) f′(y_in) = (1 − 0.5227) × 0.2495 | 0.1191 |
| δ_in₁ | δₖ w₁ = 0.1191 × 0.4 | 0.0476 |
| δ_in₂ | δₖ w₂ = 0.1191 × 0.1 | 0.0119 |
| f′(z_in₁) | z₁(1 − z₁) = 0.5498 × 0.4502 | 0.2475 |
| f′(z_in₂) | z₂(1 − z₂) = 0.7109 × 0.2891 | 0.2055 |
| δ₁ | δ_in₁ f′(z_in₁) = 0.0476 × 0.2475 | 0.0118 |
| δ₂ | δ_in₂ f′(z_in₂) = 0.0119 × 0.2055 | 0.0024 |

(δ_in uses the **old** w₁, w₂.)

#### Phase III — Weight and bias update

| Weight | Change Δ = α × δ × input | New value |
|---|---|---|
| w₁ | 0.25 × 0.1191 × 0.5498 = 0.0164 | 0.4 + 0.0164 = **0.4164** |
| w₂ | 0.25 × 0.1191 × 0.7109 = 0.0212 | 0.1 + 0.0212 = **0.1212** |
| w₀ | 0.25 × 0.1191 × 1 = 0.0298 | −0.2 + 0.0298 = **−0.1702** |
| v₁₁ | 0.25 × 0.0118 × x₁(= 0) = 0 | **0.6** (unchanged) |
| v₁₂ | 0.25 × 0.0024 × 0 = 0 | **−0.3** (unchanged) |
| v₂₁ | 0.25 × 0.0118 × 1 = 0.0029 | −0.1 + 0.0029 = **−0.0971** |
| v₂₂ | 0.25 × 0.0024 × 1 = 0.0006 | 0.4 + 0.0006 = **0.4006** |
| v₀₁ | 0.25 × 0.0118 = 0.0029 | **0.3029** |
| v₀₂ | 0.25 × 0.0024 = 0.0006 | **0.5006** |

> [!success] Answer (box this)
> **w₁ = 0.4164, w₂ = 0.1212, w₀ = −0.1702**
> **v₁₁ = 0.6, v₁₂ = −0.3, v₂₁ = −0.0971, v₂₂ = 0.4006, v₀₁ = 0.3029, v₀₂ = 0.5006**

#### Check — forward pass with the new weights

| Quantity | Value |
|---|---|
| z_in₁ = 0.3029 + 1(−0.0971) | 0.2059 → z₁ = 0.5513 |
| z_in₂ = 0.5006 + 1(0.4006) | 0.9012 → z₂ = 0.7112 |
| y_in = −0.1702 + 0.5513(0.4164) + 0.7112(0.1212) | 0.1455 |
| y | **0.5363** |

The output moved from **0.5227 to 0.5363**, towards t = 1; the error fell from 0.1139 to 0.1075. Repeating over many iterations drives y close to 1. (Every value above computed and checked with Python.)

**Points to write under the numerical (they earn marks):**
- v₁₁ and v₁₂ did not change because their input x₁ = 0 — **a weight learns only when its input is active**.
- The hidden δ's (0.0118, 0.0024) are much smaller than δₖ (0.1191): the error shrinks as it is propagated back (each layer multiplies by f′ ≤ 0.25 and by the weights). In deep networks this makes early layers learn slowly.
- δ₁ > δ₂ because w₁ (0.4) > w₂ (0.1): the hidden unit with the bigger outgoing weight gets more of the blame.

> [!example] ✏️ Draw this — Diagram 2: the whole iteration drawn on the network
> *Label:* forward values above the arrows (z₁, z₂, y), the error t − y at the output, backward δ's below the arrows (δₖ, δ₁, δ₂), and the two input-1 weights that do not change.
~~~
   FORWARD  ═══►    z₁ = 0.5498                y = 0.5227      t = 1
   x₁ = 0 ──[X₁]──────────► [Z₁] ─── w₁ ───►                 error t − y = 0.4773
                 ╲     ╱                        [Y] ─────────► 
                  ╲   ╱                        ▲
   x₂ = 1 ──[X₂]──────────► [Z₂] ─── w₂ ───────┘
                    z₂ = 0.7109
   BACKWARD ◄═══   δ₁ = 0.0118 ◄── δₖw₁ ── δₖ = 0.1191
                   δ₂ = 0.0024 ◄── δₖw₂ ──┘
   updates: w's use δₖ and z; v's use δⱼ and x → v₁₁, v₁₂ unchanged (x₁ = 0)
~~~
The error term shrinks about ten-fold from the output to the hidden layer (0.1191 → 0.0118, 0.0024), which is the start of the vanishing-gradient effect studied in [[NN-U3-09 Vanishing Gradient and ReLU]].

### 4. Learning factors of back-propagation
#### 4.1 Initial weights
- **What:** the starting values of all v and w.
- **Why it matters:** if they are **large**, the net inputs are large, the sigmoids **saturate** (output near 0 or 1), f′ ≈ 0 and learning almost stops. If they are **all equal**, every hidden unit computes the same thing, receives the same δ and stays identical for ever (**symmetry problem**).
- **Usual choice:** small random values, e.g. between −0.5 and 0.5 (Sivanandam); Nguyen–Widrow initialisation scales them to the number of inputs and hidden units for faster training.

#### 4.2 Learning rate α
- **What:** the step size in Δw = α δ × input.
- **Too small:** very slow convergence (thousands of epochs). **Too large:** steps overshoot the minimum → oscillation or divergence.
- **Usual choice:** 0.1–0.9 by trial; it can also be adapted — increase α while the error keeps falling, decrease it when the error rises.

> [!example] ✏️ Draw this — Diagram 3: effect of the learning rate on training
> *Label:* axes (E, epochs) and three curves: α too small (slow, almost flat), α suitable (smooth fall), α too large (oscillating or rising).
~~~
   E
    │╲   ╱╲    ╱╲    ╱╲              α too large: overshoots, oscillates / diverges
    │ ╲ ╱  ╲  ╱  ╲  ╱  ╲  ╱
    │──●────────────────────────────  α too small: falls very slowly
    │   ╲      ─────────────────────
    │    ╲
    │     ╲___
    │         ‾‾‾───______________     α suitable: fast, smooth fall to a low error
    └──────────────────────────────── epochs
~~~

#### 4.3 Momentum μ
- **What:** add a fraction of the previous weight change to the current one:
  **Δw(t + 1) = α δ z + μ Δw(t)**, 0 ≤ μ < 1 (typically 0.5–0.9).
- **Why:** where the gradient keeps the same sign, the changes accumulate and training **speeds up** across flat regions; where the gradient changes sign (zig-zag across a narrow valley), the terms cancel and **oscillation is damped**. It can also carry the weights **through small local minima**.

**Mini-numerical (same 2-2-1 net, second iteration on the same pattern, μ = 0.9; computed and checked with Python):**

| Weight w₁ | Without momentum | With momentum μ = 0.9 |
|---|---|---|
| Gradient term αδₖz₁ (iteration 2) | 0.0159 | 0.0159 |
| + μ × previous Δw₁ (0.9 × 0.0164) | — | + 0.0147 |
| Δw₁ | 0.0159 | **0.0306** |
| New w₁ | 0.4323 | 0.4470 |
| Output y after iteration 2 | 0.5494 | **0.5615** |

Momentum nearly doubled the step because the gradient pointed the same way twice, so y moved faster towards 1.

> [!example] ✏️ Draw this — Diagram 4: path to the minimum without and with momentum
> *Label:* oval error contours of a narrow valley, the minimum (★), a zig-zag path (no momentum) and a smooth path (with momentum).
~~~
        without momentum                       with momentum μ
     ╭─────────────────────────╮           ╭─────────────────────────╮
     │  ╭───────────────────╮  │           │  ╭───────────────────╮  │
     │  │ ● ╲  ╱╲  ╱╲  ╱╲ ★ │  │           │  │ ●───────────────► ★ │  │
     │  │    ╲╱  ╲╱  ╲╱     │  │           │  │  steps add up along │  │
     │  ╰───────────────────╯  │           │  │  the valley floor   │  │
     ╰─────────────────────────╯           ╰──╰───────────────────╯──╯
     steps bounce across the valley         sideways parts cancel, forward parts add
~~~

#### 4.4 Number of hidden units (network architecture)
- **Too few:** the network cannot represent the mapping → high training error (**underfitting**).
- **Too many:** it memorises the training data including noise → low training error but poor results on new data (**overfitting**), and training is slower.
- **Usual choice:** trial and error — start small and add units until the validation error stops improving; one hidden layer is enough for most problems (universal approximation).

#### 4.5 Local minima
> [!example] ✏️ Draw this in the exam — Diagram 5 (error surface)
~~~
   E
   │╲          ╱╲
   │ ╲   ●    ╱  ╲                 ╱
   │  ╲ ╱ ╲  ╱    ╲               ╱
   │   ╲   ╲╱      ╲             ╱
   │    local        ╲     ●     ╱
   │    minimum       ╲___╱ ╲___╱
   │  (gradient = 0,       global minimum
   │   but E not lowest)   (lowest E)
   └───────────────────────────────────── w
~~~
- **What:** a point where the gradient is zero but the error is not the lowest possible. Gradient descent stops there because every small step goes uphill.
- **Why it happens:** with hidden layers and sigmoids the error surface is not a single bowl; it has many valleys and flat plateaus.
- **Remedies:** momentum; several runs from different random initial weights (keep the best); adding small random noise to weights; changing α or the number of hidden units.

#### 4.6 Training data, epochs and generalisation
- Training data must **represent** all situations the network will meet; patterns should be presented in **random order** each epoch.
- **Too many epochs** → overfitting. Use a separate **validation set** and stop when its error starts to rise (**early stopping**).
- Inputs are best **scaled** to a similar range (e.g. 0–1 or −1 to 1) so no input dominates and units do not saturate.

#### 4.7 Activation function
- Must be continuous, differentiable and non-decreasing: binary sigmoid (outputs 0–1) or bipolar sigmoid (−1 to 1).
- Bipolar inputs/sigmoid often train faster because inputs of 0 do not block learning of their weights (as seen with x₁ = 0 above).

**Summary table of learning factors**

| Factor | Too small / bad choice | Too large / bad choice | Usual choice |
|---|---|---|---|
| Initial weights | All equal → symmetry, no learning | Large → saturation, f′ ≈ 0 | Small random (−0.5, 0.5) |
| Learning rate α | Very slow | Oscillation / divergence | 0.1–0.9, tuned or adaptive |
| Momentum μ | No speed-up | Overshoot, instability | 0.5–0.9 |
| Hidden units | Underfit | Overfit, slow | Trial and error |
| Epochs | Undertrained | Overfit | Early stopping on validation set |

### 5. Merits and demerits of back-propagation (always include)

| Merits | Demerits |
|---|---|
| Solves non-linearly separable problems (XOR) | Can get stuck in **local minima** |
| Simple, systematic, general algorithm | **Slow convergence**; many epochs |
| Works for any number of layers and outputs | Sensitive to α, μ, initial weights, architecture |
| Learns both classification and continuous mappings | Number of hidden units found only by trial |
| Computation is local; easy to parallelise | **Black box** — learned weights are hard to interpret |
| Once trained, recall is very fast (Phase I only) | Risk of overfitting; needs much labelled data |

### 6. Conclusion
- One BP iteration is three tables — forward, backward, update — and in the standard 2-2-1 example it lifts the output from 0.5227 to 0.5363 towards the target 1.
- How well BP trains depends on its learning factors: small random initial weights, a suitable learning rate, momentum, the right number of hidden units and enough representative data with early stopping.
- BP's power (non-linear mapping) comes with costs — local minima, slow training and tuning — which the momentum term and careful design reduce but do not remove.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "Explain the architectural configuration and data flow of a standard Backpropagation Network (BPN). Discuss the role of learning rate (η), momentum factor (α), and strategies to overcome local minima and vanishing gradient issues." [Pre-University 21-11-2026, Q6(b), 6 marks]
(The paper writes **η = learning rate, α = momentum**; Part B, following Sivanandam, writes α and μ. Use the paper's letters here and say so in one line. If the 7 marks are instead the numerical, write Part B §3: the given network, the three phase tables, the boxed answer and the check 0.5227 → 0.5363.)

*Page plan: Page 1: introduction, definition, Diagram 1 (configuration), layer table, data flow · Page 2: learning rate η table, momentum α with numbers · Page 3–3½: Diagram 2 (local minimum) and strategies, vanishing gradient with table and remedies, conclusion.*

### C1. Introduction
A backpropagation network (BPN) is the standard multilayer feedforward network. How well it trains depends on its configuration and on two settings, the learning rate η and the momentum α. Two problems limit it: getting stuck in **local minima**, and error signals that **vanish** as they travel back through many layers.

### C2. Definition
> [!note] Definition: Backpropagation network
> A **BPN** is a fully connected **multilayer feedforward** network (input layer, one or more hidden layers, output layer) with differentiable activations, trained by the **generalised delta rule**: a forward pass, a backward pass of error terms δ, and a gradient-descent weight update Δw = η δ × input.

### C3. Configuration
> [!example] ✏️ Draw this (Diagram 1)
~~~
     INPUT LAYER         HIDDEN LAYER           OUTPUT LAYER
     (no computation)    (sigmoid units)        (sigmoid units)
                         1 ─ bias v₀ⱼ           1 ─ bias w₀ₖ
      x₁ ──[X₁]──┬─ vᵢⱼ ─► [Z₁] ──┬── wⱼₖ ────► [Y₁] ──► y₁
                 ╲ ╱              ╲ ╱
                 ╱ ╲              ╱ ╲
      xₙ ──[Xₙ]──┴─────► [Zₚ] ────┴──────────► [Yₘ] ──► yₘ
      fully connected, feedforward; no links within a layer
~~~

| Layer | Job | Computation |
|---|---|---|
| Input | Distributes the inputs | None |
| Hidden | Extracts features that make the problem separable | zⱼ = f(v₀ⱼ + Σ xᵢvᵢⱼ) |
| Output | Gives the answer | yₖ = f(w₀ₖ + Σ zⱼwⱼₖ) |
| Bias units | Shift each unit's threshold | Constant input 1, learned weight |

### C4. Data flow (one training step)
1. **Forward:** x → hidden → output, giving yₖ.
2. **Error:** E = ½ Σ(tₖ − yₖ)².
3. **Backward:** δₖ = (tₖ − yₖ)f′(y_inₖ), then δⱼ = f′(z_inⱼ) Σ δₖwⱼₖ.
4. **Update:** Δwⱼₖ = ηδₖzⱼ, Δvᵢⱼ = ηδⱼxᵢ; take the next pattern.

In the standard 2-2-1 numerical, one such step changes the output from 0.5227 to 0.5363 for target 1, and the error term shrinks from δₖ = 0.1191 at the output to 0.0118 and 0.0024 at the hidden units.

### C5. Role of the learning rate η (0 < η ≤ 1)
η is the step size along the negative gradient.

| η | Effect |
|---|---|
| Too small (e.g. 0.01) | Very slow; thousands of epochs |
| Suitable (about 0.1–0.5) | Steady fall of the error |
| Too large (near 1) | Overshoots the minimum: oscillation or divergence |
| Adaptive | Raise η while E falls, lower it when E rises |

### C6. Role of the momentum factor α (0 < α < 1, often 0.9)
**Δw(t + 1) = η δ z + α Δw(t)**: a fraction of the previous change is added to the current one.
- Same-direction gradients add up, so training **accelerates**; on a long uniform slope the step grows towards η/(1 − α) × gradient, ten times the plain step for α = 0.9.
- Gradients that flip sign cancel, so **zig-zag oscillation is damped**.
- The built-up speed can carry the weights **through shallow local minima**.

**In numbers** (2-2-1 network, η = 0.25, second iteration): the gradient term for w₁ is 0.0159; momentum adds 0.9 × 0.0164 = 0.0147, so Δw₁ = **0.0306** instead of 0.0159, and the output reaches **0.5615** instead of 0.5494.

### C7. Local minima and strategies
> [!example] ✏️ Draw this (Diagram 2)
~~~
   E │╲          ╱╲
     │ ╲   ●    ╱  ╲                ╱
     │  ╲ ╱ ╲  ╱    ╲              ╱
     │   local ╲╱     ╲      ●     ╱
     │   minimum        ╲___╱ ╲___╱
     │  (gradient 0,      global minimum
     │   E not lowest)
     └──────────────────────────────────── w
~~~
At a local minimum the gradient is zero but E is not the lowest, so gradient descent stops. **Strategies:** momentum; several runs from different random initial weights (keep the best); small random initial weights so sigmoids do not saturate; adaptive η; patterns in random order each epoch; small random noise on the weights (simulated annealing); changing the number of hidden units.

### C8. Vanishing gradient and remedies
Each layer back multiplies δ by f′, and the sigmoid's slope is at most 0.25, so after L layers the signal is scaled by at most **0.25ᴸ**: 0.25 (1 layer), 0.0156 (3), 0.00098 (5). In our numerical δₖ = 0.1191 became δ₁ = 0.0118 one layer back, ten times smaller. Early layers of a deep sigmoid network therefore barely learn.
**Remedies:** ReLU activations (f′ = 1 for positive input); Xavier/He initialisation; batch normalisation; residual (skip) connections; fewer layers; LSTM/GRU gating in recurrent nets (details in [[NN-U3-09 Vanishing Gradient and ReLU]]).

| Problem | Cause | Main fix |
|---|---|---|
| Slow training | η too small, flat regions | Momentum, adaptive η |
| Oscillation | η too large | Smaller η, momentum damping |
| Local minimum | Non-convex error surface | Momentum, restarts, noise |
| Vanishing gradient | Repeated multiplication by f′ ≤ 0.25 | ReLU, good initialisation, skip connections |

### C9. Conclusion
A BPN is a fully connected feedforward net trained by a forward-backward-update cycle. η sets the step size and α smooths and speeds it; local minima are handled by momentum, restarts and noise, and vanishing gradients by ReLU, careful initialisation and skip connections.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker (about 200–250 words, one page): **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) What is the purpose of the Momentum term (α) in the Backpropagation learning algorithm?
*[Pre-University 21-11-2026, Q1(e), 2 marks · CO2, CO5] (exact wording; the paper writes α for momentum and η for the learning rate)*

**Definition.** Momentum adds a fraction α of the **previous weight change** to the current one:
**Δw(t + 1) = η δ z + α Δw(t)**, with 0 < α < 1 (typically 0.9).

**Explanation.** Plain gradient descent uses only the current gradient, so on a long flat slope it crawls and in a narrow valley it zig-zags from wall to wall. Momentum gives each weight a "velocity": steps in a consistent direction keep adding up, and steps that flip sign cancel each other, like a heavy ball rolling down the error surface.

| Step | 1 | 2 | 3 | 4 | 5 | 6 | limit |
|---|---|---|---|---|---|---|---|
| Δw, same-sign gradient (ηδz = 0.05, α = 0.9) | 0.05 | 0.095 | 0.1355 | 0.172 | 0.2048 | 0.2343 | 0.05/(1 − 0.9) = 0.5 |
| Δw, gradient sign flips each step | 0.05 | −0.005 | 0.0455 | −0.009 | 0.0419 | −0.0123 | backward steps almost cancelled |

**Key points.**
- It **speeds up** learning on flat regions (up to 10 times for α = 0.9).
- It **damps oscillation** in narrow valleys.
- It helps the weights **roll past small local minima**.
- It allows a smaller η without slow training.

**Example.** 2-2-1 network, second iteration: Δw₁ = 0.0159 without momentum but 0.0159 + 0.9 × 0.0164 = 0.0306 with α = 0.9; the output reaches 0.5615 instead of 0.5494.

**Conclusion.** Momentum makes backpropagation faster and more stable by carrying the previous update into the next one.

### (b) What is a local minimum? How is it avoided?
**Definition.** A **local minimum** is a point on the error surface where the gradient is zero and every small step increases the error, but the error is **not the lowest possible** (that is the global minimum).

**Explanation.** Gradient descent only looks at the local slope. When it reaches the bottom of any valley, the slope is zero, so the weight changes become zero and training stops, even if a deeper valley exists elsewhere. With hidden layers and sigmoid activations the error surface has many such valleys and flat plateaus, so a BPN can stop with a high error.

~~~
   E │╲      ╱╲
     │ ╲ ● ╱  ╲            ╱
     │  ╲_╱    ╲    ●     ╱
     │ local    ╲__╱ ╲___╱
     │ minimum     global minimum
     └─────────────────────── w
~~~

**Ways to avoid it.**
- **Momentum:** built-up speed carries the weights over shallow bumps.
- **Restarts:** train several times from different random initial weights and keep the best.
- **Noise / annealing:** add small random changes so the weights can climb out.
- **Adaptive learning rate, or more hidden units:** change the shape of the search.

**Key points.** The gradient is zero at local and global minima alike, so the algorithm cannot tell them apart; only the error value shows it is stuck.

**Example.** If one run's training error stops falling at a high value while a second run from different random initial weights reaches a much lower error on the same data, the first run stopped in a local minimum.

**Conclusion.** Local minima are a property of the error surface; momentum and restarts are the usual cure.

### (c) List the factors affecting back-propagation learning.
**Definition.** **Learning factors** are the design choices that control how fast and how well a back-propagation network trains: initial weights, learning rate, momentum, number of hidden units, training data and epochs, and the activation function.

**Explanation.** BP is gradient descent on a complicated error surface. Where it starts (initial weights), how big each step is (learning rate), how steps carry over (momentum), how flexible the network is (hidden units) and what it sees (data) all decide whether it converges quickly to a low error, crawls, oscillates or overfits.

| Factor | Bad choice | Usual choice |
|---|---|---|
| Initial weights | Large → saturation; all equal → symmetry | Small random (−0.5 to 0.5) |
| Learning rate α | Too small slow, too large oscillates | 0.1–0.9, tuned or adaptive |
| Momentum μ | Too large → overshoot | 0.5–0.9 |
| Hidden units | Too few underfit, too many overfit | Trial and error |
| Epochs | Too many → overfitting | Early stopping on a validation set |
| Activation | Not differentiable → no gradient | Binary/bipolar sigmoid |

**Key points.**
- Scale the inputs to a similar range so no input dominates.
- Present patterns in random order each epoch.
- Use a validation set to decide when to stop.

**Example.** In the 2-2-1 numerical the weights from x₁ = 0 did not change: with bipolar inputs (−1 instead of 0) every weight would have learned.

**Conclusion.** Good BP training is mostly good choices of these factors.

### (d) Give two merits and two demerits of BPN.
**Definition.** A **back-propagation network (BPN)** is a multilayer feedforward network trained by the generalised delta rule. Its merits and demerits both come from using gradient descent through hidden layers.

**Explanation.** The hidden layer lets a BPN form curved decision boundaries, which single-layer nets cannot, and the algorithm is the same for any size of network. But gradient descent on a non-convex error surface is slow, depends on settings, and can stop in a local minimum; and the learned weights do not explain the decision.

| Merits | Demerits |
|---|---|
| Solves non-linearly separable problems such as XOR | Can get stuck in local minima |
| Simple, general algorithm for any number of layers | Slow convergence; many epochs |
| Learns classification and continuous mappings | Sensitive to α, μ, initial weights and architecture |
| Recall is fast once trained (Phase I only) | Black box; can overfit |

**Key points.**
- Write two from each column with one line of reason each.
- The demerits are what momentum, restarts and early stopping try to reduce.
- Merits explain why BPN became the most widely used ANN.

**Example.** One BP iteration on the 2-2-1 net lifts the output only from 0.5227 to 0.5363 towards t = 1: it works, but many iterations are needed (slow convergence).

**Conclusion.** BPN is powerful and general, but slow and settings-sensitive.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). For the numerical, always write the formula before substituting, show every product, box the final weights, and add the check and the three observation points — that alone fills 3 pages.

## Check your understanding
1. If the input had been bipolar, x = [−1, 1], would v₁₁ and v₁₂ have changed? What does that say about binary coding?
   *Hint:* Δvᵢⱼ = αδⱼxᵢ.
2. Why does momentum speed up learning in the example but could make it worse near a narrow minimum?
   *Hint:* Momentum keeps moving in the previous direction.
3. Adding hidden units lowers training error. Why might it still make the network worse in use?
   *Hint:* Compare training error with error on unseen data.

> [!tip] Remember (last-minute)
> - 2-2-1: x = [0, 1], t = 1, α = 0.25. z = (0.5498, 0.7109), **y = 0.5227**; δₖ = 0.1191; δ₁ = 0.0118, δ₂ = 0.0024.
> - New: **w = (0.4164, 0.1212), w₀ = −0.1702; v₂₁ = −0.0971, v₂₂ = 0.4006, v₀₁ = 0.3029, v₀₂ = 0.5006**; v₁₁, v₁₂ unchanged (x₁ = 0). Check: **y = 0.5363**.
> - Factors: initial weights · α · momentum Δw(t+1) = αδz + μΔw(t) · hidden units · local minima · data/epochs · activation.
> - Demerits: local minima, slow, tuning, black box, overfitting.

---
Previous: [[NN-U3-07 Backpropagation Network Architecture and Algorithm]] · Next: [[NN-U3-09 Vanishing Gradient and ReLU]] · [[NN-U3 - Quick Revision]]
