---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Back Propagation networks"
  - "Architecture of Back-propagation (BP) Networks"
  - "Back-propagation Learning"
priority: "P1 — asked in both GU papers"
past_paper_count: 3
prof_notes: "Unit III pp. 10–16"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 3 · Topic 7: Back-Propagation Network: Architecture and Training Algorithm

> [!danger] ⭐ P1. Asked in all three papers
> **T-11680 Q7 [14]:** what is back-propagation learning? Architecture of BP networks. **T-11771 (2025):** Q7(a) BP network, architecture, role of each layer [7] · Q7(b) algorithm step by step, how the error propagates back, weight update [7]. **Pre-University:** Q6(a) derive the update equations [8] · Q6(b) configuration and data flow [6].
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U3 - Quick Revision]]

**Builds on:** [[NN-U3-05 Delta Learning Rule]] (δ = (t − y)·y′ for one neuron), [[NN-U1-06 Activation Functions]] (sigmoid and its derivative), [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]] (why a hidden layer is needed for XOR). **Continues in:** [[NN-U3-08 Backpropagation Learning Factors and Testing]].

---

## Part 1 · Understand it first

### The problem back-propagation solves
A hidden layer is what lets a network solve XOR-type problems (Unit II). But how do you train it? At the **output** you know the error (t − y). A **hidden** unit has **no target**, so there is no direct error for it. This is the "credit assignment" problem: how much of the output's mistake was each hidden unit's fault?

### The idea: send the error backwards along the same weights
1. **Forward:** compute the output as usual.
2. **Output blame:** δₖ = (tₖ − yₖ)·f′(y_ink): the delta rule's error term for each output unit.
3. **Hidden blame:** hidden unit Zⱼ fed every output through weight wⱼₖ, so it takes a share of each output's blame in proportion to that weight: δ_inj = Σₖ δₖ wⱼₖ. Then multiply by its own slope: δⱼ = δ_inj·f′(z_inj).
4. **Update every weight** with one rule: **Δ(weight) = α × δ of the unit it feeds into × the signal it carries.**

![[u3-07-backward-flow.svg|760]]

> [!tip] In terms you already know
> This is what loss.backward() computes for a 2-layer MLP with sigmoid units and squared-error loss, trained by SGD with batch size 1. Each δ is "∂E / ∂(net input of that unit)". The chain rule turns the output δ into hidden δ's, and the gradient for any weight is then δ × its input. Back-propagation is the delta rule of [[NN-U3-05 Delta Learning Rule]] applied layer by layer.

### Watch one iteration with real numbers
Input x = (0, 1), target t = 1, α = 0.25, binary sigmoid (Sivanandam's 2-2-1 example). **Blue** numbers flow forward, **red** error terms flow back.

![[u3-07-worked-221.svg|760]]

Three things to notice:
- The output was 0.5227 when it should be 1, so δ = 0.1191 > 0: push the output **up**.
- Z₁ gets more blame (0.0118) than Z₂ (0.0024) because its outgoing weight (0.4) is bigger than Z₂'s (0.1).
- The error **shrinks** as it goes back (0.1191 → 0.0118), because each layer multiplies by a sigmoid slope of at most 0.25. With many layers this is the vanishing-gradient problem.

After the update the output becomes **0.5363** (closer to 1), and the error E = ½(t − y)² falls from **0.1139** to **0.1075**. Repeating this for every pattern, epoch after epoch, is training.

---

## Part 2 · The 14-mark answer

> [!question] T-11680 Q7 · 14 marks
> What is a Back-propagation Learning? Also explain Architecture of Back-propagation Networks.

*Page plan (about 6–7 pages, 5 diagrams):* p1 §1–3 · p2 §4–5 · p3 §6–7 · p4 §8 · p5 §9–10 · p6 §11 · p7 §12–13.

### 1. Introduction
The back-propagation learning algorithm is **one of the most important developments in neural networks** (Bryson and Ho 1969; Werbos 1974; LeCun 1985; Parker 1985; Rumelhart 1986). Single-layer networks (perceptron, Adaline) draw only one straight-line boundary and cannot solve XOR; a hidden layer can, but needs a way to train it. Back-propagation provides it. It is applied to **multilayer feed-forward networks** whose processing elements have **continuous, differentiable activation functions**; such networks are called **back-propagation networks (BPNs)**.

### 2. Definition
> [!note] Definition
> A **back-propagation network** is a multilayer feed-forward network (input, hidden and output layers) with continuous, differentiable activation functions, trained by the **back-propagation algorithm**: the output error is propagated **backwards** to the hidden units and all weights are updated by **gradient descent** on the squared error (the **generalised delta rule**).

### 3. Why it is needed and how training is organised (professor)
- The error (target − actual) is easily measured at the **output layer**, but **at the hidden layers there is no direct information of the error**. BP computes a hidden-layer error from the output errors so that the output error is minimised.
- Basic concept: the **gradient-descent method**, as in a perceptron with differentiable units; the **error is propagated back to the hidden units**.
- Aim: balance **memorisation** (correct response to training patterns) and **generalisation** (sensible response to similar, new inputs).
- Training has **three stages**: (1) feed-forward of the input pattern; (2) calculation and back-propagation of the error; (3) updation of weights. **Testing uses the feed-forward phase only.**
- One hidden layer is sufficient (more may help). Training is very slow, but a trained network answers very rapidly.

### 4. Architecture (Fig. 3-9) ✏️ Diagram 1

![[u3-07-bpn-arch.svg|780]]

- **Input layer:** n units X₁ … Xₙ. **Hidden layer:** p units Z₁ … Zₚ. **Output layer:** m units Y₁ … Yₘ.
- **Weights:** vᵢⱼ (input → hidden), wⱼₖ (hidden → output); every unit is connected to every unit of the next layer (fully connected, feed-forward only, no links within a layer).
- **Biases:** hidden and output units have biases v₀ⱼ and w₀ₖ: connections from a unit whose activation is always **1**; they act as weights.
- The figure shows the **feed-forward** direction; during back-propagation, error signals travel in the **reverse** direction.
- Output can be **binary (0, 1) or bipolar (−1, +1)**; the activation must be **continuous, differentiable and monotonically non-decreasing**.

### 5. Role of each layer

| Layer | Forward role | Backward role |
|---|---|---|
| Input X₁…Xₙ | Receives xᵢ and sends it to every hidden unit (identity activation) | None: no error term |
| Hidden Z₁…Zₚ | z_inj = v₀ⱼ + Σ xᵢvᵢⱼ, zⱼ = f(z_inj); builds internal features; makes non-linear problems (XOR) solvable | Collects δ_inj = Σ δₖwⱼₖ; δⱼ = δ_inj f′(z_inj); updates vᵢⱼ, v₀ⱼ |
| Output Y₁…Yₘ | y_ink = w₀ₖ + Σ zⱼwⱼₖ, yₖ = f(y_ink); the network's answer | Compares with tₖ; δₖ = (tₖ − yₖ) f′(y_ink); sends δₖ back; updates wⱼₖ, w₀ₖ |
| Bias units "1" | Shift each unit's net input | Updated like weights: Δv₀ⱼ = αδⱼ, Δw₀ₖ = αδₖ |

### 6. Terminology and activation (professor)
- x = input training vector; t = target vector; α = learning rate.
- **z_inj = v₀ⱼ + Σᵢ xᵢvᵢⱼ**, **zⱼ = f(z_inj)**; **y_ink = w₀ₖ + Σⱼ zⱼwⱼₖ**, **yₖ = f(y_ink)**.
- **δₖ:** error-correction term for wⱼₖ, due to an error at output unit yₖ, back-propagated to the hidden units that feed yₖ.
- **δⱼ:** error-correction term for vᵢⱼ, due to the back-propagation of error to hidden unit zⱼ.
- Activation: **binary sigmoid** (0 to 1, f′ = λf(1 − f)) or **bipolar sigmoid** (−1 to +1, f′ = (λ/2)(1 + f)(1 − f)), chosen for (i) continuity, (ii) differentiability, (iii) non-decreasing monotony. The step function cannot be used: its derivative is 0 everywhere except at the jump.

### 7. Training algorithm (professor's Steps 0–9)
- **Step 0:** Initialise weights (small random values) and the learning rate α.
- **Step 1:** Perform Steps 2–9 while the stopping condition is false.
- **Step 2:** Perform Steps 3–8 for each training pair.

*Phase I: feed-forward*
- **Step 3:** Each input unit receives xᵢ and sends it to the hidden units.
- **Step 4:** Each hidden unit: **z_inj = v₀ⱼ + Σᵢ xᵢvᵢⱼ**, **zⱼ = f(z_inj)**; sends zⱼ to the output units.
- **Step 5:** Each output unit: **y_ink = w₀ₖ + Σⱼ zⱼwⱼₖ**, **yₖ = f(y_ink)**.

*Phase II: back-propagation of error*
- **Step 6:** Each output unit: **δₖ = (tₖ − yₖ) f′(y_ink)**; **Δwⱼₖ = α δₖ zⱼ**, **Δw₀ₖ = α δₖ**; send δₖ back to the hidden layer.
- **Step 7:** Each hidden unit: **δ_inj = Σₖ δₖwⱼₖ**; **δⱼ = δ_inj f′(z_inj)**; **Δvᵢⱼ = α δⱼ xᵢ**, **Δv₀ⱼ = α δⱼ**.

*Phase III: weight and bias updation*
- **Step 8:** wⱼₖ(new) = wⱼₖ(old) + Δwⱼₖ; w₀ₖ(new) = w₀ₖ(old) + Δw₀ₖ; vᵢⱼ(new) = vᵢⱼ(old) + Δvᵢⱼ; v₀ⱼ(new) = v₀ⱼ(old) + Δv₀ⱼ. (All Δ's use the old weights.)
- **Step 9:** Stop when a set **number of epochs** is reached or the **actual output equals the target**.

### 8. Flowchart (Fig. 3-10) ✏️ Diagram 2

```mermaid
flowchart TD
    A(["Start"]) --> B["Initialize weights to small random values; set α"]
    B --> C{"For each training pair x : t"}
    C -- "Yes" --> D["Receive xᵢ and send to hidden units"]
    D --> E["z_inj = v₀ⱼ + Σ xᵢvᵢⱼ ; zⱼ = f(z_inj)"]
    E --> F["y_ink = w₀ₖ + Σ zⱼwⱼₖ ; yₖ = f(y_ink)"]
    F --> G["δₖ = (tₖ − yₖ) f′(y_ink)<br/>Δwⱼₖ = α δₖ zⱼ ; Δw₀ₖ = α δₖ"]
    G --> H["δ_inj = Σ δₖ wⱼₖ ; δⱼ = δ_inj f′(z_inj)<br/>Δvᵢⱼ = α δⱼ xᵢ ; Δv₀ⱼ = α δⱼ"]
    H --> I["Update: w(new) = w(old) + Δw ; v(new) = v(old) + Δv"]
    I --> C
    C -- "No (epoch over)" --> J{"Epochs reached or tₖ = yₖ ?"}
    J -- "No" --> C
    J -- "Yes" --> K(["Stop"])
```

(The scanned flowchart prints the output error term as "fₖ = (tₖ − yₖ) f′(y_ink)"; the algorithm text calls it δₖ. Write δₖ.)

### 9. How the error propagates backward ✏️ Diagram 3
Draw the forward/backward pair (Part 1).
1. At each output unit the error (tₖ − yₖ) is known; multiplying by the slope f′(y_ink) gives δₖ.
2. Each δₖ is sent back along the weight wⱼₖ. Hidden unit Zⱼ adds up what it receives, δ_inj = Σ δₖwⱼₖ: it is blamed in proportion to how strongly it fed each output.
3. Multiplying by its own slope f′(z_inj) gives δⱼ, the "missing" hidden error.
4. Each weight changes by α × (error term at its receiving end) × (signal at its sending end): Δwⱼₖ = αδₖzⱼ, Δvᵢⱼ = αδⱼxᵢ.

### 10. Where the formulas come from: the generalised delta rule (asked in PU Q6(a); not derived in the professor's notes)
Error for one pattern: **E = ½ Σₖ (tₖ − yₖ)²**; gradient descent: Δw = −α ∂E/∂w.
- **Output weights** (chain E → yₖ → y_ink → wⱼₖ): ∂E/∂wⱼₖ = −(tₖ − yₖ) f′(y_ink) zⱼ = −δₖzⱼ ⇒ **Δwⱼₖ = α δₖ zⱼ**.
- **Hidden weights:** vᵢⱼ affects E through zⱼ, which feeds **every** output, so sum over k: ∂E/∂vᵢⱼ = −[Σₖ δₖwⱼₖ] f′(z_inj) xᵢ = −δⱼxᵢ ⇒ **Δvᵢⱼ = α δⱼ xᵢ**.
- **Biases:** the same with input 1.
- **Binary sigmoid:** f′(x) = f(x)[1 − f(x)], so f′(y_ink) = yₖ(1 − yₖ) and f′(z_inj) = zⱼ(1 − zⱼ), computed from outputs already known.

> [!success] Rule to remember
> **Δw = α × δ (of the unit the weight feeds) × the input carried by the weight.**

### 11. Worked numerical: one iteration of a 2-2-1 network ✏️ Diagram 4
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

**Check:** a forward pass with the new weights gives **y = 0.5363** (was 0.5227), moving towards t = 1; E fell from 0.1139 to 0.1075. (All values recomputed in Python.)
- v₁₁ and v₁₂ did not change because x₁ = 0: **a weight learns only when its input is active**.
- δ₁ > δ₂ because w₁ (0.4) > w₂ (0.1): the hidden unit with the bigger outgoing weight takes more blame.
- The hidden δ's are much smaller than δₖ: the error shrinks as it travels back (vanishing gradient in deep nets).

### 12. Characteristics, merits and demerits
1. Multilayer, feed-forward, fully connected, at least one hidden layer.
2. Supervised: targets are needed only at the output layer.
3. Gradient descent on squared error; every computation is local to a unit.
4. Iterative: many epochs; the result depends on α, initial weights and the number of hidden units ([[NN-U3-08 Backpropagation Learning Factors and Testing]]).
5. Generalises: a well-trained BPN gives sensible outputs for new inputs.

| Merits | Demerits |
|---|---|
| Trains hidden layers: solves non-linear problems (XOR) | Training is slow (many epochs) |
| Simple, local computations | Can get stuck in local minima or flat plateaus |
| Fast recall once trained (feed-forward only) | Choice of α, hidden units, initial weights by trial |
| Works for classification and function approximation | Error shrinks going back (slow early layers) |

**Applications:** character and speech recognition, data compression, control, prediction and function approximation.

### 13. Conclusion
Back-propagation learning trains a multilayer feed-forward network in three phases: feed-forward of the input, back-propagation of the error (δₖ = (tₖ − yₖ)f′(y_ink), δⱼ = Σ δₖwⱼₖ · f′(z_inj)) and weight updation (Δwⱼₖ = αδₖzⱼ, Δvᵢⱼ = αδⱼxᵢ). Its architecture is an input layer that distributes, a hidden layer that builds features and an output layer that answers, fully connected with biases and sigmoid units. Computing the missing hidden-layer error is what lets the hidden layer learn, so a BPN can solve problems no single-layer network can.

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · T-11771 Q7(a): BP network with a neat diagram; architecture and role of each layer
§1 (two lines), §2, §3 (first bullet), §4 (diagram + bullets), §5 table, §13.

### 7 marks · T-11771 Q7(b): algorithm step by step; how the error propagates back; weight update
§2, §6 (first three bullets), §7 (all steps), §8 (compact flowchart), §9 (diagram + four points), the "rule to remember" box, §13.

### 8 marks · PU Q6(a): derive the update equations
§4 diagram, §6 terminology, §10 (all of it, with the chain written step by step), the binary-sigmoid derivative, and §11's δ table as the numerical illustration.

### 6 marks · PU Q6(b): configuration and data flow (+ learning rate, momentum, local minima)
§4 diagram, §3 (three stages), §9, then learning rate, momentum and local minima from [[NN-U3-08 Backpropagation Learning Factors and Testing]] Part 3.

### 2 marks · Likely: What is back-propagation learning?
Back-propagation is a **supervised** algorithm for **multilayer feed-forward networks** with continuous, differentiable activations (binary or bipolar sigmoid), based on **gradient descent**. Training has three stages: (1) **feed-forward** the input; (2) compute the output error and **propagate it back** to the hidden units (δₖ = (tₖ − yₖ) f′(y_ink), δⱼ = Σ δₖwⱼₖ · f′(z_inj)); (3) **update** all weights and biases (Δwⱼₖ = αδₖzⱼ, Δvᵢⱼ = αδⱼxᵢ). Testing uses the feed-forward phase only. *Draw: forward x → z → y → compare with t; backward δₖ → δⱼ → Δv.*

### 2 marks · Likely: Why are sigmoid functions used in a BPN?
The BPN needs f′ to compute δₖ and δⱼ, so the activation must have (i) **continuity**, (ii) **differentiability** and (iii) **non-decreasing monotony** (professor). The binary sigmoid (0 to 1, f′ = λf(1 − f)) and bipolar sigmoid (−1 to +1, f′ = (λ/2)(1 + f)(1 − f)) have all three, and their derivatives come from the output itself. A step function has zero derivative, so it cannot be used.

> [!tip] Remember
> - BPN = multilayer feed-forward + continuous differentiable f + gradient descent; error propagated back to the hidden units.
> - Problem solved: **no direct error at the hidden layers**.
> - Three phases: **feed-forward → back-propagation of error → weight and bias updation**; testing = feed-forward only.
> - **δₖ = (tₖ − yₖ) f′(y_ink)** · **δ_inj = Σ δₖwⱼₖ** · **δⱼ = δ_inj f′(z_inj)** · **Δwⱼₖ = αδₖzⱼ** · **Δvᵢⱼ = αδⱼxᵢ**.
> - Worked 2-2-1: y 0.5227 → 0.5363 after one iteration; δₖ = 0.1191, δ₁ = 0.0118, δ₂ = 0.0024.

---
Previous: [[NN-U3-06 Competitive Learning Rule]] · Next: [[NN-U3-08 Backpropagation Learning Factors and Testing]] · [[NN-U3 - Quick Revision]] · [[NN - Home]]
