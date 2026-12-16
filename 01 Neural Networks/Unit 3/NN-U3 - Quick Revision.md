---
type: "quick-revision"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Introduction to learning and type of learning"
  - "Hebbian Learning Rule"
  - "Perceptron Learning Rule"
  - "Correlation Learning Rule"
  - "Delta Learning Rule"
  - "Competitive Learning Rule"
  - "Back Propagation networks"
  - "Architecture of Back-propagation (BP) Networks"
  - "Back-propagation Learning"
priority: "High"
past_paper_count: 0
prof_notes: "Unit III pp. 1–19"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# NN Unit 3 · Quick Revision: Learning Rules and Back-Propagation

Back to [[NN - Home]] · Previous: [[NN-U2 - Quick Revision]] · Next: [[NN-U4 - Quick Revision]]

> [!info] What this sheet is
> One-sheet summary of the professor's Unit III notes (pp. 1–19), in the professor's notation: **α = learning rate**, **η = momentum**, **θ = threshold**, BPN weights **vᵢⱼ / wⱼₖ**, biases **v₀ⱼ / w₀ₖ**. Real-paper questions on this unit: T-11771 (2025) Q1(e), Q1(f), Q6(a), Q6(b), Q7(a), Q7(b) · T-11680 Q1(c), Q1(d), Q1(f), Q5, Q6, Q7 · Pre-University Q1(d), Q1(e), Q6, Q7(a).

**Syllabus:** *"Learning Rules: Introduction to learning and type of learning, Hebbian Learning Rule, Perceptron Learning Rule, Correlation Learning Rule, Delta Learning Rule, Competitive Learning Rule. Back propagation Network: Back Propagation networks, Architecture of Back-propagation(BP) Networks, Back-propagation Learning."*

## Unit III as one story (read this first)

Every learning rule in this unit has the same shape: **δw = α × (learning signal) × xᵢ**. Only the learning signal changes:

| Rule | Learning signal | Needs a target? | Unit II / IV twin |
|---|---|---|---|
| Hebbian | actual output y | No (unsupervised) | Unit II Hebb net clamps y = t |
| Perceptron | t − y (step output) | Yes | [[NN-U2-03 Perceptron Network]] (α t x form) |
| Correlation | target t | Yes | = Unit II Hebb net; Unit IV outer-product rule |
| Delta (LMS) | (t − y)·y′ | Yes | [[NN-U2-04 Adaline]] (y′ = 1) |
| Competitive | x − w, winner only | No | Kohonen SOM; = online k-means |

```mermaid
flowchart LR
    A["Delta rule for ONE neuron<br/>δ = (t − y)·y′"] -->|"apply it layer by layer"| B["Back-propagation<br/>δₖ = (tₖ − yₖ) f′ ; δⱼ = Σ δₖwⱼₖ · f′"]
    B -->|"tune how it trains"| C["Learning factors<br/>init weights, α, momentum η,<br/>data, hidden nodes"]
```

**The one idea behind back-propagation:** hidden units have no target, so they get their error from the output errors, sent back along the same weights: δⱼ = (Σ δₖ wⱼₖ)·f′. Then every weight changes by α × δ (of the unit it feeds) × its input.

**Which note answers which question:** each topic note's **Part 3** names the sections for every real paper question (T-11680 Q5, Q6, Q7 · T-11771 Q6(a), Q6(b), Q7(a), Q7(b) · PU Q6(a), Q6(b), Q7(a)). The solved-paper notes point there.

## Unit map
~~~
                         UNIT III
        ┌───────────────────┼──────────────────────┐
   LEARNING (pp. 1–3)   SIX RULES (pp. 3–9)    BACK-PROPAGATION (pp. 10–19)
   parameter/structure  Hebbian    (unsup.)    intro, architecture Fig 3-9
   supervised   (teacher) Perceptron (sup.)    terminology, flowchart Fig 3-10
   unsupervised (none)  Delta/LMS  (sup.)      training Steps 0–9 (3 phases)
   reinforcement(critic) Correlation(sup.)     learning factors (6)
                        Competitive(unsup.)    testing Steps 0–4
                        Out Star (named only)
~~~

## 1. Learning and its types → [[NN-U3-01 Learning and Types of Learning]]
- **Learning:** the network adapts itself to a stimulus by making **proper parameter adjustments**, producing the desired response.
- **Parameter learning** (weights) vs **structure learning** (number of units, connection types); simultaneous or separate.

| Type | Help | Feedback | Prof's example | Figure |
|---|---|---|---|---|
| Supervised | teacher | exact error D − Y (instructive) | child taught at school | 2-12: error signal generator gets D |
| Unsupervised | none | none; clusters, new class if none fits (self-organizing) | tadpole learns to swim | 2-13: no D |
| Reinforcement | critic | grade only, e.g. "50% correct" (evaluative) | — | 2-14: generator gets R |

## 2. The learning rules → notes U3-02 … U3-06

| Rule | Prof's principle | Formula (prof) | Supervised? |
|---|---|---|---|
| **Hebbian** | neurons that fire together wire together | **δw = α xᵢ y** | No |
| **Perceptron** | adjust weights to minimize classification errors | e = tᵢ − y, **δw = α xᵢ (tᵢ − y)**, y = 1 if net ≥ θ else 0 | Yes |
| **Delta (LMS)** | minimize error by gradient descent; continuous f | e = (tᵢ − y) y′, **δw = α xᵢ (tᵢ − y) y′** | Yes |
| **Correlation** | weights follow input–target correlation; Hebbian but supervised | **δw = α xᵢ tⱼ** | Yes |
| **Competitive** | neurons compete; only the winner updates (WTA) | winner = highest output → 1, others 0; textbook **Δwₖ = α(x − wₖ)** | No |

All: **w_new = w₀ + δw**.
- **Hebbian phases:** same phase → w ↑; opposite → w ↓; no correlation → unchanged. Both signs equal → strongly positive.
- **Delta cases:** t = y → no change; t ≠ y → update. (Prof prints y″ and ∫: write y′ and Σ.)
- **Perceptron vs delta (T-11771 Q6(b)):** step vs continuous f · (t − y) vs (t − y)y′ · fixed-size correction on wrong class vs correction ∝ error size · finite steps if linearly separable vs gradual convergence to minimum MSE · AND/OR classification vs Adaline, adaptive filters, basis of BP.
- **Examples (α = 0.1, w₀ = [0.2, −0.1, 0.1], x = [1, −1, 1]):** Hebbian y = +1 → δw = [0.1, −0.1, 0.1]; correlation t = −1 → δw = [−0.1, 0.1, −0.1]. Competitive w₁ = [0.8, 0.2], w₂ = [0.2, 0.6], x = [1, 0], α = 0.5 → Y₁ wins → w₁ = [0.9, 0.1].

## 3. Back-propagation network → [[NN-U3-07 Backpropagation Network Architecture and Algorithm]]
- Multilayer **feed-forward** net, **continuous differentiable** activation, trained by **gradient descent**; error propagated back to hidden units (no direct error at hidden layers).
- Aim: balance **memorization** and **generalization**. Training slow; trained net fast. One hidden layer sufficient.
- **Architecture (Fig 3-9):** X₁…Xₙ → Z₁…Zₚ → Y₁…Yₘ; weights vᵢⱼ, wⱼₖ; biases v₀ⱼ, w₀ₖ (unit with activation 1).
- Activation: binary sigmoid (0 to 1), bipolar sigmoid (−1 to +1); reasons: continuity, differentiability, nondecreasing monotony. f′ = λf(1 − f) (binary), (λ/2)(1 + f)(1 − f) (bipolar).

~~~
✏️ Draw this — the three phases
 PHASE I   feed-forward   z_inj = v₀ⱼ + Σ xᵢvᵢⱼ, zⱼ = f(z_inj) ; y_ink = w₀ₖ + Σ zⱼwⱼₖ, yₖ = f(y_ink)
 PHASE II  back-prop      δₖ = (tₖ − yₖ) f′(y_ink) ; δ_inj = Σ δₖwⱼₖ ; δⱼ = δ_inj f′(z_inj)
 PHASE III update         Δwⱼₖ = αδₖzⱼ, Δw₀ₖ = αδₖ ; Δvᵢⱼ = αδⱼxᵢ, Δv₀ⱼ = αδⱼ ; new = old + Δ
 Step 9: stop when epochs reached or output = target.   Testing = Phase I only.
Label: one training pair = I + II + III; one epoch = all pairs.
~~~

**Training algorithm skeleton:** Step 0 init small random weights, α · Step 1 while not stop · Step 2 for each pair · Steps 3–5 Phase I · Steps 6–7 Phase II · Step 8 Phase III · Step 9 stopping test.

**Role of each layer (T-11771 Q7(a)):** input = passes xᵢ (identity), no error · hidden = features, z_inj and zⱼ, gets δ_inj, computes δⱼ, updates vᵢⱼ · output = answer yₖ, compares with tₖ, computes δₖ, sends it back, updates wⱼₖ.

## 4. Learning factors and testing → [[NN-U3-08 Backpropagation Learning Factors and Testing]]

| Factor | Prof's points |
|---|---|
| Initial weights | small random; large → sigmoid saturates, local minimum / flat plateau; range ±3/√oᵢ; **Nguyen–Widrow** vᵢⱼ(new) = γ vᵢⱼ(old)/‖v̄ⱼ(old)‖, **γ = 0.7(P)^(1/n)** |
| Learning rate α | large → fast but overshoot, oscillation; small → slow; 10⁻³ to 10 |
| Momentum η | allows larger α without oscillation; **η ∈ [0, 1], 0.9**; w(t + 1) = w(t) + αδₖzⱼ + η[w(t) − w(t − 1)] |
| Generalization | too many parameters → overfitting; stop when test error rises; add input variations; smaller nets preferred |
| Training data | sufficient, cover input space, random selection, T/L ≫ 1, scaling/normalization |
| Hidden nodes | found experimentally; small fraction of input layer; more if no convergence |

**Testing (p19):** Step 0 weights from training · Step 1 for each input · Step 2 set xᵢ · Step 3 z_inj, zⱼ · Step 4 y_ink, yₖ.

> [!warning] Paper notation
> The Pre-University paper writes learning rate η and momentum α (opposite of the prof). State your symbols once in the answer.

> [!tip] Remember
> - Supervised = teacher · unsupervised = tadpole/clusters · reinforcement = critic, "50% correct".
> - Hebbian αxᵢy (unsup.) · correlation αxᵢtⱼ (sup.) · perceptron αxᵢ(t − y) · delta αxᵢ(t − y)y′ · competitive: winner only.
> - BPN three phases; δₖ = (tₖ − yₖ)f′(y_ink); δⱼ = (Σ δₖwⱼₖ) f′(z_inj); Δw = α × δ × input signal.
> - Factors: initial weights (Nguyen–Widrow 0.7P^(1/n)) · α · η = 0.9 · generalization · data · hidden nodes.
> - Testing = feed-forward only.
