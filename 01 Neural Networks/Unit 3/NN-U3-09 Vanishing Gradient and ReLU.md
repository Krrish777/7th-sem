---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Not in the syllabus units (asked inside Q6(b) of the 21-11-2026 pre-university paper; extends Back-propagation Learning)"
priority: "P2 — high"
past_paper_count: 2
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit III · Topic 9: Vanishing Gradient and ReLU (exam-answer format)

*[outside syllabus units — asked in the 21-11-2026 pre-university paper]: Goodfellow, Bengio & Courville "Deep Learning" (2016) ch. 6 (rectified linear units), ch. 8 (exploding gradients, initialisation, batch normalisation) and ch. 10 (long-term dependencies, LSTM); Haykin ch. 4 (back-propagation, activation choice); Hochreiter & Schmidhuber (1997, LSTM). Method papers named in the text: Glorot & Bengio (2010, Xavier), He et al. (2015, He initialisation; 2016, residual networks), Ioffe & Szegedy (2015, batch normalisation).* · [[NN-U3 - Quick Revision]] · [[NN - Home]]

> [!warning] PRIORITY 2 — asked in one of the two real papers.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - PU Q6(b) … vanishing gradient issues [6, part]
> - PU Q2(b) … ReLU [7, part]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list. All numbers were computed in Python.

---

## Part A — Understand it
**Builds on:** [[NN-U3-07 Backpropagation Network Architecture and Algorithm]] · [[NN-U3-08 Backpropagation Numerical and Learning Factors]] · [[NN-U3-05 Delta Learning Rule]]

**The problem.** Backpropagation gives every hidden neuron an error term by sending the output error backwards: δⱼ = f′(z_inⱼ) Σₖ δₖwⱼₖ. Each layer the error passes through multiplies it by a weight and by the slope f′ of that layer's activation. In a network with many layers, the error that reaches the first layers is a **product of many such factors**. If the factors are smaller than 1, the product shrinks towards zero and the early layers stop learning: this is the **vanishing gradient problem**. If they are larger than 1, the product blows up: the **exploding gradient problem**.

**The core idea.** The binary sigmoid's slope is f′ = f(1 − f), which is at most **0.25** (at net input 0) and much smaller when the neuron saturates (0.105 at net 2, 0.0066 at net 5). So every sigmoid layer cuts the error signal by at least a factor of 4, and after L layers it is at most 0.25ᴸ of what it was: 0.0156 after 3 layers, 0.00098 after 5. You can already see it in the small 2-2-1 numerical: the output δ of 0.1191 becomes a hidden δ of 0.0118, about ten times smaller, after just one layer.

**How it works inside.** Picture the backward pass as a signal travelling down a chain of amplifiers whose gain is |w × f′|. Gain below 1 at every stage gives a fading signal; gain above 1 gives an exploding one; only a gain near 1 passes the signal intact. With sigmoids the f′ part of the gain is stuck at ≤ 0.25, and large weights push neurons into saturation, making f′ even smaller. The last layers, close to the error, learn at normal speed while the first layers, which should learn the basic features, barely move. The same thing happens **through time** in a recurrent network, where the "layers" are time steps.

**Why the remedies work.** Every remedy aims to keep the gain near 1. **ReLU**, f(x) = max(0, x), has slope exactly 1 for positive inputs, so it does not shrink the signal. **Xavier/He initialisation** chooses the size of the random initial weights from the number of inputs so the signal keeps its size from layer to layer. **Batch normalisation** re-centres each layer's net inputs so they stay out of the flat, saturated region. **Residual (skip) connections** add the input to the output, y = x + F(x), so the backward path has a "+1" route that never vanishes. **LSTM/GRU gates** do the same for time: the cell state is carried forward by multiplication with a forget gate near 1.

**Where it breaks / limits.** ReLU has its own failure: a neuron whose net input is always negative has slope 0 and never learns again (a **dying ReLU**), which Leaky ReLU fixes with a small slope (0.01) for negative inputs. Initialisation and batch normalisation reduce the problem but do not remove it for very deep plain networks; skip connections are what made networks with 100+ layers trainable. Exploding gradients are handled separately, by **gradient clipping**. None of these remedies helps with local minima; they only keep the error signal alive.

---

## Part B — 14-mark answer (about 7–8 pages)

**Likely questions [predicted]:** "What is the vanishing gradient problem? Why does it occur in deep networks with sigmoid activations? Explain the remedies." · "Explain ReLU and its variants. Why is ReLU preferred in deep networks?" · "Differentiate the vanishing and exploding gradient problems." (The predicted ones are not from a paper.)

**Asked in the real pre-university paper:** "… Discuss the role of learning rate (η), momentum factor (α), and strategies to overcome local minima and vanishing gradient issues." [Pre-University 21-11-2026, Q6(b), 6 marks; full answer in [[NN-U3-08 Backpropagation Numerical and Learning Factors]] Part C] · Related (Unit I): "Describe various activation functions …: Identity, Binary Step, Bipolar Step, Sigmoidal, Hyperbolic Tangent, and ReLU. Discuss the mathematical properties, continuity, and differentiability essential for gradient-based training." [Pre-University 21-11-2026, Q2(b), 7 marks].

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (error shrinking backwards) |
| 2 | Why it happens: the δ chain, sigmoid slope table, 0.25ᴸ table |
| 3 | Diagram 2 (sigmoid and its slope) · exploding gradient |
| 4 | Worked numerical (five layers, sigmoid vs ReLU) · Diagram 3 (error factor per layer) · batch-normalisation example |
| 5 | Remedies: ReLU and variants (table) · Diagram 4 (ReLU and leaky ReLU) · initialisation · batch normalisation |
| 6 | Residual connections (Diagram 5) · LSTM gating · other measures |
| 7 | Characteristics · advantages/limitations of remedies · applications |
| 7½ | Comparison table · conclusion |

### 1. Introduction
- Backpropagation trains every layer with the generalised delta rule, Δw = α δ × input, where a hidden δ is built from the δ's of the layer above.
- In a **deep** network (many hidden layers) the δ reaching the first layers is a product of many factors w × f′(net), one per layer.
- With sigmoid activations each factor is usually much smaller than 1, so the product **vanishes**: the early layers get almost no error signal and almost stop learning.
- This was the main reason deep networks were hard to train before about 2010 (Hochreiter identified it in 1991; Bengio, Simard & Frasconi analysed it for recurrent nets in 1994).
- Its mirror image, the **exploding gradient**, happens when the factors are larger than 1.
- Modern remedies (ReLU, careful initialisation, batch normalisation, skip connections, LSTM gates) are what made deep learning possible.

### 2. Definition (draw a box around it)
> [!note] Definition
> The **vanishing gradient problem** is the exponential shrinking of the error gradient (the δ terms) as it is propagated backwards through many layers (or time steps), because it is multiplied at each layer by w × f′(net), which is usually less than 1 in magnitude. Early layers then receive almost no gradient and learn very slowly or not at all. When the per-layer factor is greater than 1 the gradient instead grows exponentially: the **exploding gradient problem**.

### 3. Diagram 1 — The error signal shrinking backwards
> [!example] ✏️ Draw this in the exam
~~~
   INPUT ──► [Layer 1] ──► [Layer 2] ──► [Layer 3] ──► [Layer 4] ──► [Layer 5] ──► OUTPUT ──► error
                 ▲             ▲             ▲             ▲             ▲                       │
   δ reaching:  0.00098       0.0039       0.0156        0.0625         0.25   ◄── × f′ ≤ 0.25 ──┘
               (≈ nothing)                                              (per unit of output error)
   ◄═══════════════ backward pass: each sigmoid layer multiplies δ by at most 0.25 ════════════════
~~~
Explain under it: the layers nearest the output learn normally, the first layers hardly learn, though they should learn the basic features (edges, simple patterns) that everything else builds on.

### 4. Why it happens — the δ chain
**Step 1: the backpropagation formula.** For a hidden unit, **δⱼ = f′(z_inⱼ) Σₖ δₖwⱼₖ**. Each layer back, δ is multiplied by a weight and by a slope.

**Step 2: a chain of L layers.** Take one neuron per layer (the general case is a sum of such paths). Then
**δ(layer 1) = δ(output) × Πₗ [wₗ × f′(netₗ)]**
— a product of L factors.

**Step 3: the size of each factor.** The binary sigmoid f(x) = 1/(1 + e⁻ˣ) has f′(x) = f(x)[1 − f(x)], which is largest at x = 0:

| Net input x | f(x) | f′(x) = f(1 − f) |
|---|---|---|
| 0 | 0.5 | **0.25** (maximum) |
| 2 | 0.8808 | 0.105 |
| 5 | 0.9933 | 0.0066 |
| 10 | ≈ 1.0 | 0.000045 |

**Step 4: the product.** With |w| ≤ 1 and the best case f′ = 0.25, the error signal after L layers is at most 0.25ᴸ:

| Layers back (L) | Upper bound 0.25ᴸ |
|---|---|
| 1 | 0.25 |
| 2 | 0.0625 |
| 3 | 0.0156 |
| 5 | 0.00098 |
| 10 | 0.00000095 |

**Seen in our own numerical** ([[NN-U3-08 Backpropagation Numerical and Learning Factors]]): δₖ = 0.1191 at the output became δ₁ = 0.0118 one layer back, about **10 times smaller**.

### 5. Diagram 2 — Sigmoid and its slope
> [!example] ✏️ Draw this in the exam
~~~
   f(x)  1 ┤                    ________  saturated: f′ ≈ 0
           │                ___/
       0.5 ┤ ............../            (f′ = 0.25 at x = 0, the steepest point)
           │        ____/
         0 ┤_______/                    saturated: f′ ≈ 0
           └──────────────┼───────────── x
                          0
   f′(x) 0.25 ┤          /\
              │         /  \            slope is never above 0.25
            0 ┤________/    \________   and almost 0 beyond |x| ≈ 5
              └──────────────┼───────── x
~~~
- The slope is never above 0.25, so a sigmoid layer always shrinks δ (unless the weight is large).
- Large weights push net inputs into the flat tails, where f′ is close to 0 (**saturation**), making it worse.
- tanh is better (f′ up to 1, zero-centred) but still saturates: f′ = 0.42 at x = 1, 0.0707 at x = 2, 0.0099 at x = 3.

### 6. The exploding gradient problem
- If each factor |w × f′| is **greater than 1**, the product grows exponentially. With a sigmoid this needs |w| > 4 (because f′ ≤ 0.25); with linear or ReLU units any |w| > 1 can do it.
- Example: a factor of 2 per layer (w = 8 at f′ = 0.25) gives 2¹⁰ = **1024** after 10 layers and 2²⁰ = 1,048,576 after 20; a factor of 1.5 gives 1.5¹⁰ = **57.7**.
- **Symptoms:** the error suddenly jumps, weights become very large or NaN (not a number), training diverges.
- It is most common in **recurrent networks**, where the same weight is used at every time step: 1.2 per step gives 1.2¹⁰ = 6.19 after 10 steps.
- **Remedy: gradient clipping.** If the gradient's length ‖g‖ exceeds a threshold c, rescale it: g ← g × c/‖g‖. Example: g = (6, 8), ‖g‖ = 10, c = 5 → g = (3, 4): same direction, safe length.

### 7. Worked numerical — five sigmoid layers vs five ReLU layers
**Given:** a chain of 5 layers, one neuron each, all weights 1. Compare the factor by which the output error is multiplied before it reaches layer 1.

| Layer back | Sigmoid, best case (net = 0, f′ = 0.25) | Sigmoid, saturated (net = 2, f′ = 0.105) | ReLU (net > 0, f′ = 1) |
|---|---|---|---|
| 1 | 0.25 | 0.105 | 1 |
| 3 | 0.0156 | 0.0012 | 1 |
| 5 | **0.00098** | 0.000013 | **1** |

*Meaning:* even in the sigmoid's best case, layer 1 receives less than one-thousandth of the output error; with ReLU (positive net inputs) it receives all of it.

> [!example] ✏️ Draw this — Diagram 3: fraction of the output error reaching each layer
> *Label:* axes (error factor, layers back from the output), the sigmoid points 0.25, 0.0625, 0.0156, 0.0039, 0.00098, the flat ReLU line at 1.
~~~
   error factor
     1   ┤ ○──────○──────○──────○──────○   ReLU (net > 0): 1 at every layer
         │
   0.25  ┤ ●                               sigmoid, best case (× 0.25 per layer)
   0.0625┤        ●
   0.0156┤               ●
   0.0039┤                      ●
   0.001 ┤                             ●   0.00098 at layer 5
         └─┬──────┬──────┬──────┬──────┬── layers back from the output
           1      2      3      4      5
~~~

**Batch-normalisation example.** A sigmoid unit receives net inputs 8, 10 and 12 over a small batch: it is saturated, slopes f′ = 0.000335, 0.0000454 and 0.0000061. Batch normalisation subtracts the batch mean (10) and divides by the standard deviation (√2.6667 = 1.633): the inputs become **−1.2247, 0, 1.2247**, and the slopes become **0.1755, 0.25, 0.1755** — about 520, 5,500 and 28,600 times larger. (A learned scale γ and shift β follow, so the layer can still represent what it needs.)

### 8. Remedies
#### 8.1 ReLU and its variants

| Activation | Formula | Slope f′ | Note |
|---|---|---|---|
| Sigmoid | 1/(1 + e⁻ˣ) | f(1 − f) ≤ 0.25 | Vanishes; outputs not zero-centred |
| tanh | (eˣ − e⁻ˣ)/(eˣ + e⁻ˣ) | 1 − f² ≤ 1 | Zero-centred, still saturates |
| **ReLU** | max(0, x) | 1 if x > 0, 0 if x < 0 | No shrinking for x > 0; cheap; can "die" |
| Leaky ReLU | x if x > 0, 0.01x if x ≤ 0 | 1 or 0.01 | Never fully dead |
| Parametric ReLU | x if x > 0, a·x if x ≤ 0 | 1 or a | a is learned |
| ELU | x if x > 0, a(eˣ − 1) if x ≤ 0 | 1 or a·eˣ | Smooth, outputs near zero mean |

- **Why ReLU helps:** its slope is exactly 1 for every positive input, so a chain of active ReLU units passes the error back unchanged; it is also cheap (a comparison, no exponential) and gives **sparse** activations (many exact zeros).
- **Dying ReLU:** a unit whose net input is negative for every input has slope 0 and never updates again (often after a too-large learning step). Leaky/Parametric ReLU or a smaller learning rate prevent it.
- ReLU is not differentiable at exactly 0; in practice the slope there is taken as 0.

> [!example] ✏️ Draw this — Diagram 4: ReLU and leaky ReLU with their slopes
> *Label:* left: f(x) for ReLU (0 then a 45° line) and leaky ReLU (small slope 0.01 for x < 0); right: slope 0 or 0.01 for x < 0 and 1 for x > 0.
~~~
        ReLU: f(x) = max(0, x)                     slope f′(x)
   f(x)                                      f′
     │          ╱                              1 ┤          ━━━━━━━━━   x > 0: slope 1
     │        ╱   f = x  (x > 0)                 │
     │      ╱                                    │
   ━━┿━━━━━●━━━━━━━━ x                      0.01 ┤ - - - - -            leaky ReLU, x < 0
   f = 0 for x < 0 (ReLU)                      0 ┤━━━━━━━━━○            ReLU, x < 0: "dead"
   f = 0.01x for x < 0 (leaky: just below)       └─────────┼─────────── x
                                                           0
~~~

#### 8.2 Careful weight initialisation
- **Xavier/Glorot (2010)** for sigmoid/tanh: variance 2/(n_in + n_out). Example n_in = n_out = 100 → standard deviation 0.1 (or uniform in ±0.1732).
- **He (2015)** for ReLU: variance 2/n_in. Example n_in = 100 → standard deviation 0.1414.
- Aim: keep the variance of signals and of δ's the same from layer to layer, so the per-layer gain is about 1.

#### 8.3 Batch normalisation (Ioffe & Szegedy, 2015)
- Normalise each unit's net input over a mini-batch: x̂ = (x − μ)/√(σ² + ε), then y = γx̂ + β.
- Keeps net inputs near zero, where sigmoid/tanh slopes are largest (numerical above), and allows larger learning rates.

#### 8.4 Residual (skip) connections (He et al., 2016)
> [!example] ✏️ Draw this — Diagram 5: residual block
> *Label:* input x, two layers giving F(x), the identity shortcut, the "+" node, output y = x + F(x), the backward "1" path.
~~~
   x ──┬──► [ layer ] ──► [ layer ] ──► F(x) ──(+)──► y = x + F(x)
       └──────────────── identity shortcut ──────┘
   backward: ∂y/∂x = 1 + F′(x)  → the "1" path never vanishes
~~~
- The gradient has a direct route back through the "+", so very deep networks (100+ layers) can be trained.

#### 8.5 Gating in recurrent networks (LSTM, GRU)
- An LSTM cell state is updated as cₜ = fₜcₜ₋₁ + iₜgₜ, so ∂cₜ/∂cₜ₋₁ = fₜ (the forget gate). A forget gate near 1 passes the gradient through many time steps: 0.9¹⁰ = 0.349 compared with 0.8¹⁰ = 0.107 for a plain recurrent weight of 0.8. Details: [[NN-U3-11 Recurrent Neural Networks]].

#### 8.6 Other measures
- **Fewer layers**, or **layer-wise pre-training**, for small problems.
- **Gradient clipping** for exploding gradients (§6).
- **Input scaling** to a small range so first-layer units do not saturate.

### 9. Characteristics / properties
1. **Exponential in depth:** the effect grows as (factor)ᴸ, so it is negligible for 1–2 layers and severe for 10+.
2. **Uneven learning:** the last layers train, the first layers do not.
3. **Activation-dependent:** worst for sigmoid (f′ ≤ 0.25), milder for tanh, largely removed by ReLU.
4. **Initialisation-dependent:** large weights saturate sigmoids (vanishing) or amplify (exploding).
5. **Also occurs over time** in recurrent networks (backpropagation through time).
6. **Not the same as a local minimum:** the error is still high and the gradient is small because the signal faded, not because a valley was reached.

### 10. Advantages and limitations of the main remedies

| Remedy | Advantage | Limitation |
|---|---|---|
| ReLU | Slope 1, cheap, sparse | Dying units; unbounded output |
| Leaky ReLU | No dead units | One more choice (slope 0.01) |
| Xavier / He initialisation | Free, no extra computation | Only fixes the start of training |
| Batch normalisation | Faster training, larger η | Depends on batch size; extra computation |
| Residual connections | Trains 100+ layers | Changes the architecture |
| LSTM / GRU gates | Long memory in sequences | 3–4 times more parameters |
| Gradient clipping | Stops explosions | Does nothing for vanishing |

### 11. Applications (where it matters)
- **Deep image classifiers (CNNs):** ReLU, He initialisation, batch normalisation and residual connections are standard ([[NN-U3-10 Convolutional Neural Networks]]).
- **Speech, text and sensor sequences (RNNs):** LSTM/GRU and gradient clipping ([[NN-U3-11 Recurrent Neural Networks]]).
- **Any deep backpropagation network:** choosing ReLU-type activations in hidden layers and a sigmoid/softmax only at the output.

### 12. Comparison: vanishing vs exploding gradient (always include)

| Basis | Vanishing gradient | Exploding gradient |
|---|---|---|
| Per-layer factor |w·f′| | Less than 1 | Greater than 1 |
| Effect | δ → 0 in early layers | δ → very large |
| Symptom | Early layers stop learning; loss plateaus | Loss jumps, weights overflow (NaN) |
| Typical cause | Sigmoid/tanh saturation, small weights | Large weights, long recurrences |
| Main fixes | ReLU, initialisation, batch norm, skip connections, LSTM | Gradient clipping, smaller weights, LSTM |

### 13. Conclusion
- Backpropagation multiplies the error by w × f′ at every layer, so in deep networks the gradient reaching the first layers vanishes (factor < 1) or explodes (factor > 1).
- With sigmoids the bound is 0.25ᴸ: 0.00098 after five layers.
- ReLU (slope 1), Xavier/He initialisation, batch normalisation, residual connections and LSTM gating keep the per-layer factor near 1, and gradient clipping controls explosions; together they made deep learning practical.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "What is the vanishing gradient problem? Explain why it occurs in deep networks with sigmoid activations and how ReLU and other techniques overcome it." [predicted]
(The real paper asks for "strategies to overcome … vanishing gradient issues" inside Q6(b) [Pre-University 21-11-2026, Q6(b)]; C3–C6 below are that part.)

*Page plan: Page 1: introduction, definition, Diagram 1 (signal shrinking backwards) · Page 2: the δ chain, sigmoid slope table, 0.25ᴸ table · Page 3: Diagram 2 (sigmoid vs ReLU slope), remedies with ReLU table · Page 3½–4: exploding gradient, comparison table, conclusion.*

### C1. Introduction
Backpropagation gives every hidden neuron an error term by sending the output error backwards. In a network with many layers, the error that reaches the first layers is a product of many factors, one per layer. When these factors are smaller than 1 the product shrinks towards zero and the early layers stop learning. This **vanishing gradient problem** kept deep networks untrainable until ReLU and related remedies appeared.

### C2. Definition
> [!note] Definition
> The **vanishing gradient problem** is the exponential shrinking of the error gradient (δ) as it is propagated backwards through many layers or time steps, because at each layer it is multiplied by w × f′(net), usually less than 1. The first layers then learn very slowly or not at all. If the factor exceeds 1 the gradient grows instead: the **exploding gradient problem**.

### C3. Diagram 1
> [!example] ✏️ Draw this
~~~
   x ──► [L1] ──► [L2] ──► [L3] ──► [L4] ──► [L5] ──► y ──► error
          ▲        ▲        ▲        ▲        ▲               │
   δ:  0.00098   0.0039   0.0156   0.0625    0.25  ◄─ × f′ ≤ 0.25 per layer
   ◄════════════ backward pass: the signal fades layer by layer ════════════
~~~

### C4. Why it happens
For a hidden unit, **δⱼ = f′(z_inⱼ) Σₖ δₖwⱼₖ**. For a chain of L layers, **δ(first) = δ(output) × Π [wₗ f′(netₗ)]**. The binary sigmoid has f′ = f(1 − f), at most 0.25:

| Net input | f′ = f(1 − f) |
|---|---|
| 0 | 0.25 (maximum) |
| 2 | 0.105 |
| 5 | 0.0066 |
| 10 | 0.000045 |

So with |w| ≤ 1 the signal after L layers is at most **0.25ᴸ**: 0.25 (1 layer), 0.0156 (3), 0.00098 (5), 0.00000095 (10). Large weights make it worse by pushing units into saturation. In the standard 2-2-1 numerical, δₖ = 0.1191 at the output already became δ₁ = 0.0118 one layer back.

In numbers: through five sigmoid layers the error is multiplied by at most 0.25⁵ = 0.00098, while through five active ReLU layers it is multiplied by 1.

### C5. Remedies
> [!example] ✏️ Draw this (Diagram 2: slope of sigmoid vs ReLU)
~~~
   sigmoid f′(x)                       ReLU f′(x)
   0.25 ┤     /\                       1 ┤        ┌──────────
        │    /  \                        │        │
      0 ┤___/    \___                  0 ┤────────┘
        └─────┼────── x                  └────────┼───────── x
              0                                   0
   never above 0.25                    exactly 1 for every x > 0
~~~

| Activation | Formula | Slope | Effect on δ |
|---|---|---|---|
| Sigmoid | 1/(1 + e⁻ˣ) | ≤ 0.25 | Shrinks at every layer |
| ReLU | max(0, x) | 1 (x > 0), 0 (x < 0) | Passes δ unchanged when active |
| Leaky ReLU | x or 0.01x | 1 or 0.01 | Same, and never fully dead |

1. **ReLU:** slope 1 for positive inputs, cheap, sparse. Risk: "dying" units with negative input for every pattern; Leaky ReLU fixes it.
2. **Xavier/He initialisation:** initial weight variance 2/(n_in + n_out) (Xavier) or 2/n_in (He, for ReLU) keeps the signal size constant from layer to layer; for n_in = 100, He gives standard deviation 0.1414.
3. **Batch normalisation:** re-centres net inputs; inputs 8, 10, 12 become −1.2247, 0, 1.2247 and the sigmoid slopes rise from at most 0.000335 to 0.1755–0.25.
4. **Residual connections:** y = x + F(x), so ∂y/∂x = 1 + F′(x); the "1" path never vanishes.
5. **LSTM/GRU gates** in recurrent nets: the cell state is multiplied by a forget gate near 1, not by a shrinking factor.

**Effects you can observe in training (write as points).**
- The training error falls at first (the last layers learn) and then plateaus at a high value.
- The weights of the first layers stay close to their random initial values.
- Adding more sigmoid layers makes results worse, not better.
- Changing η does not cure it: a larger η also blows up the last layers.

### C6. Exploding gradient
If |w·f′| > 1 at each layer the gradient grows: a factor 2 gives 2¹⁰ = 1024 after 10 layers. The fix is **gradient clipping**: if ‖g‖ > c, use g × c/‖g‖ (e.g. g = (6, 8), c = 5 → (3, 4)).

| Basis | Vanishing | Exploding |
|---|---|---|
| Per-layer factor | < 1 | > 1 |
| Symptom | Early layers stop learning | Loss jumps, weights overflow |
| Main fix | ReLU, initialisation, batch norm, skips | Gradient clipping, smaller weights |

| Remedy | Advantage | Limitation |
|---|---|---|
| ReLU | Slope 1, cheap, sparse | Dying units |
| Batch normalisation | Faster training, larger η | Depends on batch size |
| Residual connections | Trains 100+ layers | Changes the architecture |
| LSTM / GRU | Long memory in sequences | 3–4 times more parameters |

**Where it matters:** deep CNNs for images (ReLU, batch norm, residual blocks) and RNNs for speech, text and sensor sequences (LSTM/GRU, clipping).

### C7. Conclusion
The error signal is multiplied by w × f′ at every layer, and with sigmoids it shrinks to at most 0.25ᴸ. ReLU, careful initialisation, batch normalisation, residual connections and LSTM gating keep the factor near 1, and clipping controls explosions; together they made deep networks trainable.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker (about 200–250 words, one page): **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) What is the vanishing gradient problem?
**Definition.** The **vanishing gradient problem** is the exponential shrinking of the error gradient as backpropagation sends it from the output layer back to the early layers of a deep network (or back through many time steps of a recurrent network), so the early layers learn very slowly or not at all.

**Explanation.** A hidden unit's error term is δⱼ = f′(z_inⱼ) Σₖ δₖwⱼₖ, so each layer multiplies the signal by a weight and an activation slope. The sigmoid's slope is at most 0.25, and close to 0 when the unit saturates. After L layers the signal is at most 0.25ᴸ of the output error. The last layers learn normally while the first layers, which should learn the basic features, stay almost random.

| Layers back | Upper bound 0.25ᴸ |
|---|---|
| 1 | 0.25 |
| 3 | 0.0156 |
| 5 | 0.00098 |

**Key points.**
- Caused by repeated multiplication by w × f′ < 1.
- Worst with sigmoid/tanh, large weights (saturation) and many layers.
- Also occurs over time in RNNs.
- Remedies: ReLU, Xavier/He initialisation, batch normalisation, residual connections, LSTM/GRU.

**Example.** In the 2-2-1 back-propagation numerical, the output δₖ = 0.1191 becomes the hidden δ₁ = 0.0118, about ten times smaller, after one layer.

**Conclusion.** Deep sigmoid networks fail to train their early layers because the error signal fades on the way back.

### (b) What is ReLU? Why does it help in deep networks?
**Definition.** The **Rectified Linear Unit (ReLU)** is the activation function **f(x) = max(0, x)**: it passes positive inputs unchanged and outputs 0 for negative inputs. Its slope is 1 for x > 0 and 0 for x < 0.

**Explanation.** In backpropagation each layer multiplies the error by the activation's slope. The sigmoid's slope is at most 0.25, so deep sigmoid networks lose the error signal. ReLU's slope is exactly 1 for every active unit, so the error passes back unchanged through any number of active layers. It is also cheap (a comparison, no exponential) and produces sparse activations.

~~~
   f(x)  │        ╱            f′(x)  1 ┤        ┌─────
         │      ╱                       │        │
         │____╱                       0 ┤────────┘
         └────┼──── x                   └────────┼──── x
              0                                  0
~~~

| Variant | Negative side | Why |
|---|---|---|
| ReLU | 0 | Simple, fast |
| Leaky ReLU | 0.01x | Avoids dead units |
| Parametric ReLU | a·x, a learned | Learns the slope |

**Key points.**
- Slope 1 → no vanishing for active units.
- **Dying ReLU:** a unit with negative input for every pattern never learns again.
- Not differentiable at exactly 0 (slope taken as 0 there).

**Example.** Five layers with positive net inputs pass a factor of 1 to layer 1 with ReLU, but at most 0.25⁵ = 0.00098 with sigmoids.

**Conclusion.** ReLU keeps the error signal alive, which is why it is the default hidden activation in deep networks.

### (c) What is the exploding gradient problem? How is it controlled?
**Definition.** The **exploding gradient problem** is the exponential growth of the error gradient as it is propagated back through many layers or time steps, because the per-layer factor |w × f′| is greater than 1. Weight updates become huge and training diverges.

**Explanation.** It is the mirror image of the vanishing gradient. It is most common in recurrent networks, where the same recurrent weight multiplies the gradient at every time step, and in networks with large initial weights. Symptoms are a sudden jump in the error, very large weights, or overflow (NaN values).

| Per-layer factor | After 10 layers |
|---|---|
| 1.2 | 6.19 |
| 1.5 | 57.7 |
| 2 | 1024 |

**Control.**
- **Gradient clipping:** if the gradient's length ‖g‖ is above a threshold c, rescale it to g × c/‖g‖ (same direction, safe size).
- Smaller initial weights (Xavier/He initialisation).
- LSTM/GRU gating in recurrent networks.
- A smaller learning rate.

**Key points.**
- Factor > 1 per layer → explosion; < 1 → vanishing.
- Clipping fixes explosions but not vanishing.

**Example.** g = (6, 8) has ‖g‖ = √(36 + 64) = 10; with threshold c = 5 it is clipped to (6, 8) × 5/10 = (3, 4): same direction, half the length.

**Conclusion.** Exploding gradients are tamed by clipping the gradient's length before each update.

### (d) What is batch normalisation and how does it help?
**Definition.** **Batch normalisation** (Ioffe & Szegedy, 2015) normalises each unit's net input over a mini-batch to zero mean and unit variance, **x̂ = (x − μ)/√(σ² + ε)**, and then applies a learned scale and shift, **y = γx̂ + β**.

**Explanation.** If a layer's net inputs drift to large values, sigmoid or tanh units saturate and their slopes (and the backpropagated error) almost vanish. Re-centring the net inputs keeps them in the steep part of the activation, so gradients stay healthy. It also lets training use larger learning rates and makes it less sensitive to the initial weights. γ and β let the layer undo the normalisation if that is better.

| Net input | Before (f′) | After BN | After (f′) |
|---|---|---|---|
| 8 | 0.000335 | −1.2247 | 0.1755 |
| 10 | 0.0000454 | 0 | 0.25 |
| 12 | 0.0000061 | 1.2247 | 0.1755 |

**Key points.**
- Uses the mini-batch mean μ and variance σ².
- Keeps activations out of saturation.
- Allows faster training with larger η.
- At test time, stored running averages of μ and σ² are used.

**Example.** The table: a saturated sigmoid unit with inputs 8, 10, 12 (mean 10, variance 2.6667) has its slopes raised from at most 0.000335 to between 0.1755 and 0.25.

**Conclusion.** Batch normalisation keeps every layer in its sensitive range, so the error signal does not vanish.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Definition + Diagram 1 + the δ-chain derivation + the two tables (slope, 0.25ᴸ) + Diagram 2 + exploding gradient + the remedies table + the vanishing-vs-exploding comparison fills 7–8 pages for a 14-marker.

## Check your understanding
1. If every weight in a 5-layer sigmoid chain were 4 instead of 1, what would the best-case factor per layer be, and would the gradient still vanish?
   *Hint:* Multiply w by the largest possible f′.
2. Why does ReLU not suffer from vanishing gradients for active units, yet a "dead" ReLU unit learns nothing at all?
   *Hint:* Look at the slope on each side of zero.
3. Batch normalisation and residual connections both help deep networks. Which one would still help if every activation were ReLU, and why?
   *Hint:* Think about what ∂y/∂x = 1 + F′(x) gives regardless of activation.

> [!tip] Remember (last-minute)
> - δ is multiplied by **w × f′** at every layer; sigmoid f′ = f(1 − f) **≤ 0.25** → at most **0.25ᴸ** (0.0156 after 3, 0.00098 after 5).
> - Saturation makes it worse: f′ = 0.105 at net 2, 0.0066 at net 5.
> - Factor > 1 → **exploding** (2¹⁰ = 1024) → **gradient clipping**.
> - Remedies: **ReLU** (slope 1), Leaky ReLU (0.01), **Xavier/He** init, **batch norm**, **residual** y = x + F(x), **LSTM/GRU** gates.
> - Seen in BP numerical: δₖ 0.1191 → δ₁ 0.0118.

---
Previous: [[NN-U3-08 Backpropagation Numerical and Learning Factors]] · Next: [[NN-U3-10 Convolutional Neural Networks]] · [[NN-U3 - Quick Revision]]
