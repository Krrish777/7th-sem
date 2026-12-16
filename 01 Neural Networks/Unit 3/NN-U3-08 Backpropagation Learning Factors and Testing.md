---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Back-propagation Learning"
priority: "P3 — pre-university test only"
past_paper_count: 1
prof_notes: "Unit III pp. 17–19"
layout: "understand → long answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 3 · Topic 8: Back-Propagation Learning Factors and Testing

> [!info] P3. Asked only in the college pre-university test
> **Pre-University:** Q1(e) purpose of the momentum term [2] · Q6(b) role of learning rate and momentum, local minima [6]. Also the "learning factors" section of any long BP answer (T-11771 Q7, T-11680 Q7).
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U3 - Quick Revision]]

> [!warning] Notation
> Professor: **α = learning rate**, **η = momentum factor**. The pre-university paper writes them the other way round (η learning rate, α momentum). In the exam, state your symbols once: "α = learning rate, η = momentum factor".

**Builds on:** [[NN-U3-07 Backpropagation Network Architecture and Algorithm]] (the algorithm these factors tune) and [[NN-U1-06 Activation Functions]] (sigmoid saturation).

---

## Part 1 · Understand it first

### The problem
The back-propagation algorithm is fixed, but **how fast and how well** it trains depends on choices made around it. The professor calls these the **learning factors**. Every one of them is a training knob you have met when training or fine-tuning models:

| Professor's factor | What it controls | The familiar name |
|---|---|---|
| Initial weights (+ Nguyen–Widrow) | Where training starts | Weight initialisation |
| Learning rate α | Step size downhill | Learning rate |
| Momentum factor η | Reuse of the previous step | SGD momentum |
| Generalisation | Learning the pattern vs memorising | Overfitting, early stopping |
| Number of training data | Coverage of the input space | Dataset size and diversity |
| Number of hidden nodes | Model capacity | Width / model size |

### Why the initial weights must be small
Large weights make the net input large, which pushes the sigmoid onto a **flat end** where its slope is ≈ 0. Since every update is multiplied by that slope, a saturated unit barely learns: the network sits on a flat plateau. Small random weights keep the net input in the steep middle.

![[u3-08-saturation.svg|560]]

### Learning rate and momentum, seen on the error surface
Too small an α crawls; too large an α overshoots and bounces from side to side. **Momentum** adds a fraction η of the **previous** step to the current one: steps in a consistent direction add up, steps that keep reversing partly cancel.

![[u3-08-learning-rate.svg|760]]

![[u3-08-momentum.svg|720]]

*(Both figures are real gradient-descent runs on simple bowl-shaped error functions.)*

### Local minima
The error surface of a multilayer network can have more than one valley. Gradient descent only goes downhill, so it can stop in a shallow valley (a **local minimum**) or crawl across a plateau. Momentum, small random initial weights, and retraining from several starts are the remedies.

![[u3-08-local-minima.svg|480]]

### Generalisation: stop when the test error turns up
Training error keeps falling, but beyond some point the network starts memorising the training set and its error on **new** data rises again (overfitting). The professor's remedy is to monitor the test-set error and stop there.

![[u3-08-early-stopping.svg|480]]

---

## Part 2 · The long answer

> [!question] Syllabus line "Back-propagation learning" (likely 7–14 marks; PU Q6(b) asks the α, η and local-minima part)
> Discuss the learning factors of a back-propagation network. Give the testing algorithm of BPN.

*Page plan (about 4–5 pages, 4 diagrams):* p1 §1–3 · p2 §4–5 · p3 §6–8 · p4 §9–10 · p5 §11–12.

### 1. Introduction
The training of a back-propagation network depends on the choice of several parameters. Its **convergence** depends on these **learning factors**: the initial weights, the learning rate α, the updation rule (e.g. with a momentum factor), the size and nature of the training set, and the architecture (number of layers and neurons per layer).

### 2. Definition
> [!note] Definition
> The **learning factors** of a BPN are the parameters chosen before and during training that decide how fast and how well it converges and generalises. The professor's six: **initial weights · learning rate · momentum factor · generalisation · number of training data · number of hidden-layer nodes**.

### 3. Initial weights ✏️ Diagram 1
- The final solution may be affected by the initial weights; they are set to **small random values**.
- The choice of initial weights decides **how fast the network converges**.
- They **cannot be very high**: the sigmoid would **saturate** from the start, and the system may be **stuck at a local minimum or a very flat plateau**.
- One method: choose each weight in **wᵢⱼ ∈ [−3/√oᵢ, 3/√oᵢ]**, where oᵢ is the number of processing elements j that feed forward to element i.
- **Nguyen–Widrow initialisation** (the professor spells it "Nyugen–Widrow"): leads to **faster convergence**; based on the **geometric analysis of the response of hidden neurons to a single input**; improves the **learning ability of the hidden units**.

> [!important] Nguyen–Widrow
> **vᵢⱼ(new) = γ · vᵢⱼ(old) / ‖v̄ⱼ(old)‖**, scale factor **γ = 0.7 (P)^(1/n)**
> n = number of input neurons, P = number of hidden neurons, v̄ⱼ = weight vector of hidden unit j.
> Example: n = 2, P = 4 → γ = 0.7 × 4^(1/2) = **1.4**.

Draw the saturation figure (Part 1).

### 4. Learning rate α ✏️ Diagram 2
- α affects the **convergence** of the BPN.
- **Larger α** may speed up convergence but may **overshoot**; **smaller α** has the opposite effect (slow).
- A range of **10⁻³ to 10** has been used successfully.
- In short: large α → rapid learning but **oscillation of the weights**; small α → **slower learning**.

| α | Effect |
|---|---|
| Too small | Slow learning, many epochs |
| Suitable | Steady fall of the error |
| Too large | Fast but overshooting; weights oscillate |

### 5. Momentum factor η ✏️ Diagram 3
- Gradient descent is **very slow if α is small** and **oscillates widely if α is too large**. Adding a **momentum factor** allows a **larger learning rate without oscillations**.
- **η ∈ [0, 1]**; **0.9** is often used.
- Most useful when **some training data are very different from the majority**.
- Works with **pattern-by-pattern** or **batch-mode** updating (batch mode = complete averaging over the patterns; pattern mode = partial averaging).
- Also helps **faster convergence**.

> [!important] Weight update with momentum
> **wⱼₖ(t + 1) = wⱼₖ(t) + αδₖzⱼ + η [wⱼₖ(t) − wⱼₖ(t − 1)]**
> **vᵢⱼ(t + 1) = vᵢⱼ(t) + αδⱼxᵢ + η [vᵢⱼ(t) − vᵢⱼ(t − 1)]**

The bracket is the **previous weight change**: a fraction η of the last step is added to the new step.

### 6. Generalisation ✏️ Diagram 4
- The **best network for generalisation is the BPN**. A network is **generalised** when it **sensibly interpolates** for inputs that are new to it.
- **Too many trainable parameters** for the data: it learns well but **does not generalise** (**overfitting / overtraining**). Solution: **monitor the error on the test set and stop training when that error increases**.
- **Too few parameters:** it fails to learn the training data and performs poorly on test data.
- To improve generalisation, introduce **variations of the training patterns** (small changes in the input that keep the output), which is computationally expensive.
- A net with many nodes can **memorise** the training set at the cost of generalisation, so **smaller nets are preferred**.

### 7. Number of training data
- Training data should be **sufficient and proper**; they should **cover the entire expected input space**, and training pairs should be **selected randomly**.
- If the input space is linearly separable into **L** disjoint regions and **T** is the lower bound on the number of training patterns, choosing **T/L ≫ 1** lets the network discriminate the classes by fine piecewise hyperplane partitioning.
- **Scaling or normalisation** of the data can help learning.

### 8. Number of hidden-layer nodes
- With more than one hidden layer, the single-layer calculations are **repeated for every layer**.
- The **size of the hidden layer is very important** and is **determined experimentally** for each application.
- For a network of reasonable size, the hidden nodes need be only a **relatively small fraction of the input layer**.
- If the network **does not converge**, add hidden nodes; if it converges, try **fewer** and settle on a size by overall performance.

### 9. Local minima and their remedies (asked in PU Q6(b); the professor mentions it under initial weights)
Gradient descent can stop in a **local minimum** (or a flat plateau) of the error instead of the lowest point. Remedies that follow from the factors above: (1) **small random initial weights / Nguyen–Widrow** so the sigmoids are not saturated; (2) a **momentum factor η** to carry the weights through small dips; (3) a suitable **α**; (4) **retrain from different random initial weights** and keep the best; (5) add **variations (noise) to the training inputs**. Draw the local-minimum figure (Part 1).

### 10. Summary table

| Factor | Too small | Too large | Professor's guide |
|---|---|---|---|
| Initial weights | Slow start | Saturation, local minimum, plateau | Small random; ±3/√oᵢ; Nguyen–Widrow |
| α | Slow | Overshoot, oscillation | 10⁻³ to 10 |
| η | Little smoothing | (beyond 1 unstable) | 0.9, in [0, 1] |
| Hidden nodes | No convergence | Memorises, poor generalisation | Experimental; small fraction of inputs |
| Training data | Poor coverage | (more is better if representative) | Cover the input space, T/L ≫ 1 |

### 11. Testing algorithm of BPN (professor)
- **Step 0:** Initialise the weights: take them from the training algorithm.
- **Step 1:** Perform Steps 2–4 for each input vector.
- **Step 2:** Set the activation of the input units to xᵢ (i = 1 to n).
- **Step 3:** For each hidden unit: **z_inj = v₀ⱼ + Σᵢ xᵢvᵢⱼ**, **zⱼ = f(z_inj)**.
- **Step 4:** For each output unit: **y_ink = w₀ₖ + Σⱼ zⱼwⱼₖ**, **yₖ = f(y_ink)** (sigmoidal activation).

Testing is the **feed-forward phase only**: no error, no back-propagation, no weight change.

### 12. Conclusion
Good initial weights (small random or Nguyen–Widrow), a suitable α with a momentum factor η, enough well-spread training data, and a hidden layer of the right size give a BPN that converges fast, avoids most local minima and plateaus, and generalises well. Stopping when the test error rises prevents overfitting. Testing then needs only one feed-forward pass.

---

## Part 3 · Shorter answers (built from Part 2)

### 6 marks · PU Q6(b), learning-rate / momentum / local-minima part
After the configuration and data flow from [[NN-U3-07 Backpropagation Network Architecture and Algorithm]] Part 3: §4 (table + learning-rate figure), §5 (formula + momentum figure), §9. State the notation once.

### 7 marks · "Learning factors and testing of BPN"
§1, §2, §3 (bullets + Nguyen–Widrow box), §4, §5 formula, §6 (first two bullets), §10 table, §11, §12.

### For any long BP answer (T-11680 Q7, T-11771 Q7)
Add §10's table and one line each on α and η as the "learning factors" section.

### 2 marks · PU Q1(e): What is the purpose of the momentum term in back-propagation?
(The paper calls momentum α; in the professor's notation it is **η**, and α is the learning rate.) Gradient descent is **very slow if the learning rate is small** and **oscillates widely if it is too large**. The momentum term adds a fraction η of the **previous weight change** to the current one, wⱼₖ(t + 1) = wⱼₖ(t) + αδₖzⱼ + **η[wⱼₖ(t) − wⱼₖ(t − 1)]**, which allows a **larger learning rate without oscillations** and gives **faster convergence**. η ∈ [0, 1], commonly 0.9. It is especially useful when some training data differ greatly from the majority, and it helps the weights roll through small local minima and flat regions. *Sketch the zig-zag vs momentum paths.*

### 2 marks · Likely: What is Nguyen–Widrow initialisation?
A method of initialising the **input → hidden weights** of a BPN that gives **faster convergence**. It is based on the geometric analysis of the response of the hidden neurons to a single input and improves the learning ability of the hidden units. Random weights are rescaled: **vᵢⱼ(new) = γ vᵢⱼ(old)/‖v̄ⱼ(old)‖**, with **γ = 0.7 (P)^(1/n)** (n = input units, P = hidden units). Example: n = 2, P = 4 gives γ = 1.4.

> [!tip] Remember
> - Factors: initial weights · α · momentum η · generalisation · number of training data · hidden nodes.
> - Initial weights small random (±3/√oᵢ); Nguyen–Widrow **γ = 0.7(P)^(1/n)**; large weights → saturation, plateau.
> - α: large → overshoot / oscillation; small → slow; 10⁻³ to 10.
> - Momentum **η ∈ [0, 1], 0.9**: w(t+1) = w(t) + αδz + η[w(t) − w(t−1)].
> - Overfitting → stop when the test error rises; smaller nets preferred; T/L ≫ 1. Testing = feed-forward only.

---
Previous: [[NN-U3-07 Backpropagation Network Architecture and Algorithm]] · Next: [[NN-U4-01 Associative Memory and Its Types]] · [[NN-U3 - Quick Revision]] · [[NN - Home]]
