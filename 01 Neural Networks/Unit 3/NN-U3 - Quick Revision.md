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
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# NN Unit III — Quick Revision: Learning Rules and Backpropagation

> [!warning] Sources
> **[outside prof's notes]** — Zurada *Introduction to Artificial Neural Systems* (ch. 2–4: learning-signal framework and rule examples), Sivanandam & Deepa (ch. 2–3: backpropagation algorithm and example), Haykin (definition of learning). Exam questions **[predicted, not from a paper]**. Numericals re-computed and checked.

Back to [[NN - Home]] · Previous: [[NN-U2 - Quick Revision]] · Next: [[NN-U4 - Quick Revision]]

**Syllabus (word for word):** *"Learning Rules: Introduction to learning and type of learning, Hebbian Learning Rule, Perceptron Learning Rule, Correlation Learning Rule, Delta Learning Rule, Competitive Learning Rule. Back propagation Network: Back Propagation networks, Architecture of Back-propagation(BP) Networks, Back-propagation Learning."*

## Unit map
~~~
                      UNIT III: How networks learn
                                  │
          ┌───────────────────────┼─────────────────────────┐
          ▼                       ▼                         ▼
   3.1 LEARNING            3.2 FIVE RULES              3.3 BACKPROPAGATION
   • what learning is      (one formula family:        • architecture
   • supervised            Δw = c · r · x)             • 3 phases: forward,
   • unsupervised          • Hebbian       (unsup.)      backward, update
   • reinforcement         • Perceptron    (sup.)      • learning factors
   • general rule          • Correlation   (sup.)      • numerical
                           • Delta         (sup.)
                           • Competitive   (unsup.)
~~~
Look at: every rule in 3.2 is the same formula with a different "learning signal" r; backpropagation (3.3) is the delta rule extended to hidden layers.

---

## 3.1 Introduction to learning and types of learning

> [!note] Definition
> **Learning** in a neural network is the process by which its free parameters (weights and biases) are adapted, through stimulation by its environment (the training data), so that the network performs its task better. (Haykin)

**Two kinds (Sivanandam):** **parameter learning** — update the weights (this unit); **structure learning** — change the network's structure (number of neurons, connections).

### The three types
~~~
 SUPERVISED                    UNSUPERVISED                REINFORCEMENT
 x ──► [ NN ] ──► y            x ──► [ NN ] ──► y          x ──► [ NN ] ──► y
          ▲        │                    ▲                           ▲        │
          │        ▼                    │                           │        ▼
          │   [ compare ]◄── d          └── adjusts itself          │   [ CRITIC ]
          │        │        (teacher)      from input               │        │
          └─ error d − y ◄─┘               statistics only          └── reward /
                                           (no target)                  penalty only
~~~

| | Supervised | Unsupervised | Reinforcement |
|---|---|---|---|
| Teacher / target | Yes: desired output d for every input | None | Only a critic's evaluation (good/bad) |
| Signal used | Error d − y | Input statistics, similarity | Scalar reward/penalty |
| Learns | Input → output mapping | Clusters, features, regularities | Actions that maximise reward |
| Rules in this unit | Perceptron, correlation, delta, backprop | Hebbian, competitive (WTA) | — |
| Example | Digit recognition from labelled images | Grouping customers with no labels | Robot learning to walk; game playing |

### The general learning rule (Zurada) — ties all five rules together
For neuron i with weight vector wᵢ and input x:

**Δwᵢ = c · r(wᵢ, x, dᵢ) · x**

- c = learning constant (learning rate), positive.
- r = **learning signal**; each rule is just a different choice of r.
- dᵢ = desired output (only for supervised rules).
~~~
   x ──► [ neuron: wᵢ ] ──► oᵢ
              ▲            │
              │            ▼
        Δwᵢ = c·r·x ◄── [ learning signal generator r(wᵢ, x, dᵢ) ] ◄── dᵢ (if supervised)
~~~

> [!tip] Remember
> - Learning = adapting weights from data.
> - Supervised (teacher, error) · Unsupervised (no target) · Reinforcement (critic, reward).
> - General rule: **Δw = c · r · x**; rules differ only in r.

**Exam questions [predicted, not from a paper]**
- *(2) Differentiate supervised and unsupervised learning.* — Supervised uses a target output for each input and learns from the error; unsupervised has no targets and discovers structure (clusters) from the inputs alone.
- *(14) What is learning? Explain the types of learning with block diagrams.* — Definition → parameter vs structure → three diagrams with explanation → comparison table → general learning rule.

---

## 3.2 The five learning rules

Running data for the numericals (Zurada's example): initial weights **w¹ = [1, −1, 0, 0.5]**, inputs
**x₁ = [1, −2, 1.5, 0]**, **x₂ = [1, −0.5, −2, −1.5]**, **x₃ = [0, 1, −1, 1.5]**; sgn = bipolar step.

### (a) Hebbian learning rule
> [!note] Definition
> The **Hebbian rule** strengthens a weight in proportion to the product of the input and the neuron's own output: **Δw = c · o · x**, with o = f(wᵀx). Learning signal r = o. It is **unsupervised** (no target).

Initial weights: small random values around 0. Weights can grow without limit (a known drawback).

**Numerical (c = 1, sgn activation):**

| Step | Input | net = wᵀx | o = sgn(net) | New w = w + o·x |
|---|---|---|---|---|
| 1 | x₁ | 1 + 2 + 0 + 0 = **3** | 1 | [2, −3, 1.5, 0.5] |
| 2 | x₂ | 2 + 1.5 − 3 − 0.75 = **−0.25** | −1 | [1, −2.5, 3.5, 2] |
| 3 | x₃ | 0 − 2.5 − 3.5 + 3 = **−3** | −1 | **[1, −3.5, 4.5, 0.5]** |

### (b) Perceptron learning rule
> [!note] Definition
> The **perceptron rule** changes weights only when the output is wrong: **Δw = c (d − o) x**, o = sgn(wᵀx). Learning signal r = d − o. **Supervised**; for bipolar outputs d − o is 0 or ±2.

**Numerical (c = 0.1, targets d = −1, −1, 1):**

| Step | Input | net | o | d | Δw = 0.1(d − o)x | New w |
|---|---|---|---|---|---|---|
| 1 | x₁ | 3 | 1 | −1 | −0.2·x₁ | [0.8, −0.6, −0.3, 0.5] |
| 2 | x₂ | 0.95 | 1 | −1 | −0.2·x₂ | [0.6, −0.5, 0.1, 0.8] |
| 3 | x₃ | 0.6 | 1 | 1 | 0 (correct) | **[0.6, −0.5, 0.1, 0.8]** |

### (c) Correlation learning rule
> [!note] Definition
> The **correlation rule** adds the input scaled by the **desired** output: **Δw = c · d · x**. Learning signal r = d. It is the **supervised version of Hebb** (o replaced by d). Initial weights 0. Used to build associative memories (Unit IV).

**One step (c = 1, d₁ = −1):** w = [1, −1, 0, 0.5] + (−1)·[1, −2, 1.5, 0] = **[0, 1, −1.5, 0.5]**.

### (d) Delta learning rule
> [!note] Definition
> The **delta rule** is gradient descent on the squared error E = ½(d − o)² for a neuron with a **continuous, differentiable** activation: **Δw = c (d − o) f′(net) x**. Learning signal r = (d − o) f′(net). **Supervised.**

**Derivation (4 lines — often asked):**
1. E = ½ (d − o)², o = f(net), net = wᵀx.
2. ∂E/∂w = −(d − o) · f′(net) · x  (chain rule: E → o → net → w).
3. Move **against** the gradient: Δw = −c · ∂E/∂w.
4. ⇒ **Δw = c (d − o) f′(net) x**.

For the bipolar sigmoid o = 2/(1 + e^(−net)) − 1: **f′(net) = ½(1 − o²)**.
Special case: linear f (f′ = 1) gives **Widrow–Hoff / LMS** Δw = c(d − wᵀx)x = the Adaline rule (Unit II).

**Numerical (one step, c = 0.1, input x₁, d = −1):**

| Quantity | Calculation | Value |
|---|---|---|
| net | w¹ · x₁ | 3 |
| o | 2/(1 + e⁻³) − 1 | 0.9051 |
| f′(net) | ½(1 − 0.9051²) | 0.0904 |
| c(d − o)f′ | 0.1 × (−1.9051) × 0.0904 | −0.0172 |
| Δw | −0.0172 · x₁ | [−0.0172, 0.0344, −0.0258, 0] |
| New w | w¹ + Δw | **[0.9828, −0.9656, −0.0258, 0.5]** |

### (e) Competitive learning rule (winner-take-all)
> [!note] Definition
> In **competitive learning**, output neurons compete for each input; only the **winner** (the neuron whose weight vector is closest to the input, or has the largest wᵀx) updates its weights, moving them towards the input: **Δwₘ = α (x − wₘ)**; all losers keep their weights. **Unsupervised** — it discovers clusters.

~~~
          x
          │  (all neurons receive x)
   ┌──────┼──────┐
   ▼      ▼      ▼
  [Y₁]   [Y₂]   [Y₃]     lateral inhibition: neurons suppress each other
   │      │      │
   └──────┼──────┘
          ▼
   winner m = closest wₘ to x  ──►  wₘ += α(x − wₘ),  others unchanged
~~~
**Numerical:** w₁ = [0.5, 0.5], w₂ = [0.9, 0.1], x = [0.2, 0.8], α = 0.5.
Distances²: ‖x − w₁‖² = 0.09 + 0.09 = **0.18**; ‖x − w₂‖² = 0.49 + 0.49 = 0.98 → **winner Y₁**.
w₁ = [0.5, 0.5] + 0.5·([0.2, 0.8] − [0.5, 0.5]) = **[0.35, 0.65]**; w₂ unchanged. Over many inputs each weight vector moves to the centre of a cluster.

### Summary table (the most useful table in the unit)

| Rule | Learning signal r | Weight change Δw | Initial weights | Learning | Activation |
|---|---|---|---|---|---|
| Hebbian | o = f(wᵀx) | c·o·x | ≈ 0 (small random) | Unsupervised | any |
| Perceptron | d − o | c(d − o)x | any | Supervised | binary/bipolar step |
| Correlation | d | c·d·x | 0 | Supervised | any |
| Delta | (d − o)f′(net) | c(d − o)f′(net)x | any | Supervised | continuous (sigmoid) |
| Widrow–Hoff (LMS) | d − wᵀx | c(d − wᵀx)x | any | Supervised | linear |
| Competitive (WTA) | — | α(x − wₘ), winner only | random, normalised | Unsupervised | continuous |

> [!tip] Remember
> - All rules: **Δw = c · r · x**.
> - Hebbian r = o (unsupervised); correlation r = d (supervised Hebb).
> - Perceptron r = d − o (changes only on error).
> - Delta r = (d − o)f′(net): gradient descent, needs differentiable f.
> - LMS = delta rule with linear f = Adaline.
> - Competitive: winner only, Δw = α(x − w), finds clusters.

**Exam questions [predicted, not from a paper]**
- *(2) What is the delta learning rule?* — A supervised gradient-descent rule minimising squared error for continuous neurons: Δw = c(d − o)f′(net)x.
- *(2) Differentiate the Hebbian and correlation rules.* — Hebbian uses the actual output (Δw = c·o·x, unsupervised); correlation uses the desired output (Δw = c·d·x, supervised).
- *(14) Explain Hebbian, perceptron, correlation, delta and competitive learning rules.* — General rule + diagram → each rule: definition, formula, type, one-line example → summary table → conclusion.
- *(14) Derive the delta rule and apply one step.* — Derivation → bipolar sigmoid derivative → step table.

---

## 3.3 Backpropagation network

> [!note] Definition
> A **backpropagation (BP) network** is a multilayer feedforward network (input, one or more hidden layers, output) with differentiable activations (usually sigmoid), trained by the **generalised delta rule**: the output error is propagated **backwards** through the layers to compute each weight's share of the error, and all weights are updated by gradient descent.

**Why it was needed:** single-layer nets can't solve non-linearly separable problems (XOR). Hidden layers can, but the delta rule needs a target for each neuron, and hidden neurons have no target. Backpropagation computes a hidden neuron's error from the errors of the neurons it feeds — this solved the 1969 problem (popularised 1986).

### Architecture
~~~
     INPUT LAYER            HIDDEN LAYER             OUTPUT LAYER
                     v₀ⱼ (bias)              w₀ₖ (bias)
                       │                        │
   x₁ ──┬─── v₁₁ ───► [Z₁] ──┬──── w₁₁ ────► [Y₁] ──► y₁   ◄── t₁
        ╲  ╱                  ╲  ╱
        ╱  ╲ v₁₂, v₂₁         ╱  ╲ w₁₂, w₂₁
   x₂ ──┴─── v₂₂ ───► [Z₂] ──┴──── w₂₂ ────► [Y₂] ──► y₂   ◄── t₂

   ───────────► forward: signals                ◄─────────── backward: errors δ
~~~
v_ij = weight input i → hidden j; w_jk = weight hidden j → output k; bias units feed every hidden and output neuron. Activation: binary sigmoid f(x) = 1/(1 + e⁻ˣ), f′ = f(1 − f).

### The algorithm: three phases
~~~
   ┌──────────────────────────────────────────┐
   │ 0. Initialise weights to small random     │
   │    values; choose α                       │
   └────────────────────┬─────────────────────┘
                        ▼
   ┌──────────────────────────────────────────┐
   │ 1. FEEDFORWARD                            │
   │    z_inⱼ = v₀ⱼ + Σ xᵢ vᵢⱼ ;  zⱼ = f(z_inⱼ) │
   │    y_inₖ = w₀ₖ + Σ zⱼ wⱼₖ ;  yₖ = f(y_inₖ) │
   └────────────────────┬─────────────────────┘
                        ▼
   ┌──────────────────────────────────────────┐
   │ 2. BACKPROPAGATE ERROR                    │
   │    δₖ = (tₖ − yₖ) f′(y_inₖ)    output     │
   │    δ_inⱼ = Σₖ δₖ wⱼₖ                       │
   │    δⱼ = δ_inⱼ f′(z_inⱼ)        hidden     │
   └────────────────────┬─────────────────────┘
                        ▼
   ┌──────────────────────────────────────────┐
   │ 3. UPDATE WEIGHTS                         │
   │    Δwⱼₖ = α δₖ zⱼ ;  Δw₀ₖ = α δₖ           │
   │    Δvᵢⱼ = α δⱼ xᵢ ;  Δv₀ⱼ = α δⱼ           │
   └────────────────────┬─────────────────────┘
                        ▼
             ┌─────────────────────┐   no
             │ error small enough? │──────► next pattern / epoch (back to 1)
             └──────────┬──────────┘
                        ▼ yes
                      STOP
~~~
**Why δⱼ = (Σ δₖ wⱼₖ) f′(z_inⱼ):** hidden neuron j has no target, but it influenced every output k through weight wⱼₖ; so its blame is the outputs' errors weighted by those connections, times how sensitive it was (f′). This is the chain rule applied layer by layer.

**Testing:** run only phase 1 (feedforward) with the final weights.

### Worked numerical (Sivanandam's 2-2-1 example)
Input x = [0, 1], target t = 1, α = 0.25, binary sigmoid.
Weights: v₁₁ = 0.6, v₂₁ = −0.1, v₀₁ = 0.3; v₁₂ = −0.3, v₂₂ = 0.4, v₀₂ = 0.5; w₁ = 0.4, w₂ = 0.1, w₀ = −0.2.

**Phase 1 — forward**

| Quantity | Calculation | Value |
|---|---|---|
| z_in₁ | 0.3 + 0(0.6) + 1(−0.1) | 0.2 |
| z₁ | 1/(1 + e^−0.2) | 0.5498 |
| z_in₂ | 0.5 + 0(−0.3) + 1(0.4) | 0.9 |
| z₂ | 1/(1 + e^−0.9) | 0.7109 |
| y_in | −0.2 + 0.5498(0.4) + 0.7109(0.1) | 0.0910 |
| y | 1/(1 + e^−0.091) | **0.5227** |

**Phase 2 — backward**

| Quantity | Calculation | Value |
|---|---|---|
| δₖ | (1 − 0.5227) × 0.5227 × (1 − 0.5227) | 0.1191 |
| δ_in₁ | 0.1191 × 0.4 | 0.0476 |
| δ_in₂ | 0.1191 × 0.1 | 0.0119 |
| δ₁ | 0.0476 × 0.5498 × 0.4502 | 0.0118 |
| δ₂ | 0.0119 × 0.7109 × 0.2891 | 0.0024 |

**Phase 3 — update**

| Weight | Change | New value |
|---|---|---|
| w₁ | 0.25 × 0.1191 × 0.5498 = 0.0164 | **0.4164** |
| w₂ | 0.25 × 0.1191 × 0.7109 = 0.0212 | **0.1212** |
| w₀ | 0.25 × 0.1191 = 0.0298 | **−0.1702** |
| v₁₁, v₁₂ | α δⱼ × x₁ = 0 (x₁ = 0) | **0.6, −0.3** (unchanged) |
| v₂₁ | 0.25 × 0.0118 × 1 = 0.0029 | **−0.0971** |
| v₂₂ | 0.25 × 0.0024 × 1 = 0.0006 | **0.4006** |
| v₀₁ | 0.0029 | **0.3029** |
| v₀₂ | 0.0006 | **0.5006** |

> [!success] Check
> With the new weights the output rises from **0.5227 to 0.5363** — closer to t = 1. Note v₁₁ and v₁₂ don't change because their input x₁ = 0 (a weight only learns when its input is active).

### Learning factors (what affects BP training)

| Factor | Effect | Usual choice |
|---|---|---|
| Initial weights | Too large → sigmoids saturate (f′ ≈ 0), learning stalls; all equal → hidden units learn the same thing | Small random, e.g. −0.5 to 0.5 |
| Learning rate α | Too small → very slow; too large → oscillates/diverges | 0.1–0.9, tuned |
| Momentum μ | Δw(t+1) = α δ z + **μ Δw(t)**: smooths updates, speeds through flat regions, helps escape small local minima | 0.5–0.9 |
| Number of hidden units | Too few → can't fit; too many → memorises (overfits) | Trial and error |
| Training data / epochs | Too many epochs → overfitting; use a validation set to stop | Stop when validation error rises |
| Activation | Must be differentiable | Binary/bipolar sigmoid |

| Merits | Demerits |
|---|---|
| Solves non-linearly separable problems (XOR) | Can get stuck in **local minima** |
| Simple, general algorithm | Slow convergence; many epochs |
| Works for any number of layers | Sensitive to α, initial weights, architecture |
| Widely applicable (recognition, prediction) | Black box; risk of overfitting |

> [!tip] Remember
> - BP = generalised delta rule for multilayer nets.
> - Three phases: **feedforward → backpropagate δ → update weights**.
> - δₖ = (t − y) f′(y_in);  δⱼ = (Σ δₖ wⱼₖ) f′(z_in);  Δw = α δ × (input to that weight).
> - Sigmoid f′ = f(1 − f) — computed from the output itself.
> - Momentum: + μ Δw(previous).
> - Weights with zero input don't change.
> - Problems: local minima, slow, overfitting.

**Exam questions [predicted, not from a paper]**
- *(2) Why is it called backpropagation?* — The output error is propagated backwards, layer by layer, to compute the error terms δ of hidden neurons, which have no targets of their own; these δ values are used to update all weights.
- *(2) What is momentum in BP?* — Adding a fraction μ of the previous weight change to the current one, Δw(t+1) = αδz + μΔw(t), to speed convergence and reduce oscillation.
- *(14) Explain the architecture and training algorithm of a backpropagation network.* — Need (XOR) → architecture diagram → three phases with formulas → flowchart → learning factors → merits/demerits.
- *(14) Numerical: one BP iteration on a 2-2-1 net.* — Forward table → backward table → update table → boxed new weights → check output moved towards target.

---
Next unit: [[NN-U4 - Quick Revision]] · Home: [[NN - Home]]

## Added topics (from the pre-university paper)
*[outside syllabus units — asked in the 21-11-2026 pre-university paper (Q6(b), Q7(b))]: Goodfellow, Bengio & Courville (2016) ch. 6, 8, 9, 10; LeCun et al. (1998); Hochreiter & Schmidhuber (1997). Full notes linked below.*

| Topic | Core idea | Numbers to remember | Note |
|---|---|---|---|
| Vanishing gradient and ReLU | δ is multiplied by w × f′ at every layer; sigmoid f′ ≤ 0.25, so the signal shrinks to at most 0.25ᴸ; factor > 1 explodes | 0.25³ = 0.0156, 0.25⁵ = 0.00098; BP example δₖ 0.1191 → δ₁ 0.0118; 2¹⁰ = 1024 | [[NN-U3-09 Vanishing Gradient and ReLU]] |
| Convolutional Neural Networks | Small shared filters slide over the image → feature maps → ReLU → pooling → FC + softmax | o = (n + 2p − f)/s + 1; 5×5 ⊛ 3×3 → [ [4,3,4], [2,4,3], [2,3,4] ]; edge map rows [0, 3, 3, 0] → max pool [ [3,3], [3,3] ]; FC 529,984 weights vs 9 + 1 | [[NN-U3-10 Convolutional Neural Networks]] |
| Recurrent Neural Networks | Hidden state hₜ = tanh(W_xh xₜ + W_hh hₜ₋₁ + b) carries memory; trained by BPTT; LSTM/GRU gates stop vanishing over time | hₜ = tanh(0.5xₜ + 0.8hₜ₋₁): 0.4621, 0.3537, 0.2757, 0.2170; 0.8¹⁰ = 0.107, 1.2¹⁰ = 6.19; LSTM cₜ = fₜcₜ₋₁ + iₜgₜ | [[NN-U3-11 Recurrent Neural Networks]] |

> [!tip] Remember (added topics)
> - Remedies for vanishing gradients: **ReLU** (slope 1), Leaky ReLU, **Xavier/He** initialisation, **batch normalisation**, **residual** y = x + F(x), **LSTM/GRU**; for exploding: **gradient clipping**.
> - CNN = space (local receptive field + weight sharing + pooling); RNN = time (hidden state + recurrence + BPTT).
> - The paper's Q7(b) (CNN and RNN) is answered in full in [[NN-U3-11 Recurrent Neural Networks]] Part C.
