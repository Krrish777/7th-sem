---
type: "topic"
subject: "Neural Networks"
unit: 1
syllabus_topics:
  - "Biological neuron equivalencies to artificial neuron model"
priority: "P2 — high"
past_paper_count: 2
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit I · Topic 4: Biological Neuron Equivalencies to the Artificial Neuron Model (exam-answer format)

*[outside prof's notes]: Sivanandam & Deepa ch. 2, Zurada ch. 2, Haykin ch. 1, Fausett ch. 1* · [[NN-U1 - Quick Revision]] · [[NN - Home]]

> [!warning] PRIORITY 2 — asked in one of the two real papers.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - PU Q1(a) Functional equivalence soma/dendrite/axon/synapse [2]
> - PU Q2(a) Map each anatomical component to the artificial neuron [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A is the idea in 2 minutes. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3–3½ pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**.

---

## Part A — Understand it
**Builds on:** [[NN-U1-03 Structure and Function of a Single Neuron]]

**The problem.** We want a computing unit that behaves like a neuron but that we can write down as mathematics and run on a computer. That means deciding which features of the living cell to keep and which to throw away — and every part of the artificial neuron should have a clear biological reason to exist.

**The core idea.** Keep the neuron's **computation** and drop its **chemistry**. The biological neuron collects signals, weighs them by synapse strength, adds them, compares the sum with a threshold and fires. The artificial neuron does exactly that with numbers: **inputs xᵢ** for dendrites, **weights wᵢ** for synapse strengths, a **sum** for the soma, a **threshold θ (or bias b = −θ)** for the axon hillock, an **activation function f** for firing, and an **output y** for the axon.

**How it works inside.** Each input is multiplied by its weight — a positive weight plays the role of an excitatory synapse, a negative weight an inhibitory one. The products are added together with the bias to give the **net input** y_in = b + Σ xᵢwᵢ, which stands in for the membrane voltage. The activation function then decides the output: a step function copies all-or-none firing, a smooth sigmoid copies the firing rate. Learning, which in the brain is a change in synapse strength, becomes a change in the weights, Δw.

**Why it works.** The parts kept are the ones that do the computing. Weighted summation plus a threshold is enough to make decisions, and changing the weights is enough to make the unit learn. Everything else in the cell — keeping itself alive, the chemistry of transmission — is support work that a computer does not need.

**Where it breaks.** The artificial neuron is **inspired by** the biological one, not a copy of it. It ignores spike timing, delays and the refractory period; it passes real numbers instead of spike trains; artificial networks are far smaller and far more power-hungry than the brain (about 20 W); and their usual training method (backpropagation) has no clear biological counterpart.

---

## Part B — 14-mark answer (about 7–8 pages)

**Likely questions [predicted]:** "Explain the equivalence between a biological neuron and an artificial neuron with diagrams." · "Compare biological and artificial neural networks." · "With a neat sketch, explain the artificial neuron model and relate each part to a biological neuron." · **Asked:** "Explain the biological neuron architecture with a neat diagram and map each anatomical component to the mathematical model of an Artificial Neuron (ANN). Highlight the role of synaptic weights and threshold/bias." [Pre-University 21-11-2026, Q2(a), 7 marks] · "State the functional equivalence between biological neuron components (soma, dendrite, axon, synapse) and artificial neuron elements." [Pre-University 21-11-2026, Q1(a), 2 marks]

**Page plan**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (biological neuron, labelled) |
| 2 | Diagram 2 (artificial neuron) · Diagram 3 (side-by-side mapping) |
| 3 | Equivalence table (all 14 rows) |
| 4 | Explanation of each pair (inputs, weights, sum, threshold, activation, output, learning) · network-level mapping |
| 5 | Threshold and bias: derivation, Diagram 4 (bias shifts the decision line) |
| 6 | Worked numerical: y_in = 0.53 traced through the biological steps · Diagram 5 (spike vs firing rate) |
| 7 | Characteristics · What the model leaves out (table) · Advantages/limitations |
| 7½–8 | Comparison: biological vs artificial (9 criteria) · Conclusion |

### 1. Introduction
- An ANN is built by copying the brain's basic unit, the neuron, in a simplified mathematical form.
- The biological neuron receives signals, adds them, compares with a threshold and fires; the artificial neuron does the same with numbers.
- Making this **equivalence** explicit tells us *why* each part of the artificial neuron exists: weights because synapses have strengths, a threshold because neurons fire only above one, a non-linear activation because firing is not proportional to input.
- The copy keeps the **computational idea** and drops the **biological detail** (chemistry, spike timing, cell maintenance).

### 2. Definition (draw a box around it)
> [!note] Definition
> An **artificial neuron** is a mathematical model of a biological neuron: it multiplies each input xᵢ by a weight wᵢ (the synaptic strength), adds them together with a bias b to get the **net input** y_in = b + Σ xᵢwᵢ (the soma's summation), and passes y_in through an **activation function** f (the firing decision at the axon hillock) to give the output y = f(y_in) (the signal on the axon).

### 3. Diagram 1 — Biological neuron
> [!example] ✏️ Draw this in the exam
~~~
   inputs from other neurons
        │     │     │
     ▷|─┘  ▷|─┘  ▷|─┘    ← SYNAPSES (strengths)
        ╲    │    ╱
         DENDRITES
             ▼
        ┌─────────┐
        │  SOMA   │  sums signals
        └────┬────┘
             ▼  AXON HILLOCK (threshold)
             ║
             ║  AXON (output spike)
             ▼
        to next neurons
~~~

### 4. Diagram 2 — Artificial neuron
> [!example] ✏️ Draw this in the exam
~~~
  x₁ ──(w₁)──┐
  x₂ ──(w₂)──┤
   ⋮         ├──►  [ Σ :  y_in = b + Σ xᵢwᵢ ]  ──►  [ f(y_in) ]  ──►  y
  xₙ ──(wₙ)──┘              ▲
                            │
                   bias b (weight on a constant input 1)
~~~

### 5. Diagram 3 — Side-by-side mapping (draw both, join with arrows)
> [!example] ✏️ Draw this in the exam
~~~
   BIOLOGICAL NEURON                       ARTIFICIAL NEURON
   ─────────────────                       ─────────────────
   Dendrites            ───────────────►   Inputs x₁ … xₙ
   Synapse strength     ───────────────►   Weights w₁ … wₙ
   Excitatory/inhibitory───────────────►   +w / −w
   Soma (summation)     ───────────────►   Σ : y_in = b + Σ xᵢwᵢ
   Threshold (hillock)  ───────────────►   θ  (or bias b = −θ)
   Firing / no firing   ───────────────►   Activation f(y_in)
   Axon (output)        ───────────────►   Output y
   Synaptic change      ───────────────►   Weight update Δw (learning)
~~~
Explain under it (2 lines): each row is one part of the neuron and its mathematical stand-in; together they turn "a cell that fires" into "a function that computes".

### 6. The equivalence table (main content — write every row)

| Biological neuron | Artificial neuron | Symbol | What is copied |
|---|---|---|---|
| Dendrites | Input lines / input units | x₁ … xₙ | Many incoming signals |
| Synapse | Connection (link) | — | Point where one unit affects another |
| Synaptic strength (efficacy) | Weight | wᵢ | How much an input matters |
| Excitatory synapse | Positive weight | wᵢ > 0 | Pushes towards firing |
| Inhibitory synapse | Negative weight | wᵢ < 0 | Holds back firing |
| Soma (cell body) | Summing junction | Σ | Adds all weighted inputs |
| Membrane potential | Net input | y_in = b + Σ xᵢwᵢ | Total stimulation |
| Threshold at axon hillock | Threshold / bias | θ, b = −θ | Fire only above a level |
| Firing (action potential) | Activation function | f(·) | Non-linear decision |
| Firing rate | Real-valued (e.g., sigmoid) output | y ∈ (0, 1) | Strength of response |
| Axon | Output line | y | Carries the result |
| Axon terminals (fan-out) | Output connected to many units | — | One output feeds many neurons |
| Learning (synaptic plasticity) | Weight update rule | Δw | Change strengths from experience |
| Brain (network of neurons) | ANN (layers of units) | — | Parallel, distributed processing |

**Explain each pair in 2 lines in the exam.** Examples:
1. **Dendrites → inputs:** dendrites collect signals from many neurons; the artificial neuron has n input lines carrying values x₁ … xₙ (pixel values, sensor readings).
2. **Synapse → weight:** a strong synapse lets a signal have a big effect; a large weight lets an input have a big effect. Weights are the knowledge of the network.
3. **Soma → summation:** the soma adds the voltage changes; the artificial neuron computes the weighted sum y_in.
4. **Axon hillock → threshold:** the real neuron fires only if voltage ≥ about −55 mV; the artificial neuron outputs 1 only if y_in ≥ θ.
5. **Firing → activation function:** the spike is all-or-none (step function); the firing rate is smooth (sigmoid).
6. **Axon → output:** carries the result to the next layer.
7. **Plasticity → learning rule:** synapses change with experience (Hebb); weights change by Δw.

**The same mapping at the level of a whole network.** The equivalence also holds when many neurons are joined. **Sensory neurons**, which carry signals in from the eyes, ears and skin, correspond to the **input layer**: they pass the raw data in without deciding anything. **Interneurons** inside the brain, which combine signals from many sources, correspond to the **hidden layers**, where features are built up. **Motor neurons**, which carry commands out to muscles, correspond to the **output layer**, which gives the answer. And just as the brain's knowledge is the pattern of strengths across all its synapses, an ANN's knowledge is its whole set of weight matrices.

### 7. Threshold and bias — the same thing in two forms
- **Threshold form:** fire if Σ xᵢwᵢ ≥ θ.
- **Bias form:** move θ to the left side: Σ xᵢwᵢ − θ ≥ 0, and call **b = −θ**: fire if **b + Σ xᵢwᵢ ≥ 0**.
- The bias is treated as a **weight on a constant input of 1**, so it can be learned like any other weight.
- **Biological meaning:** the threshold is how "hard" the neuron is to excite; a negative bias makes it harder to fire, a positive bias makes it easier.
- **Geometric meaning (two inputs):** the neuron fires on one side of the line w₁x₁ + w₂x₂ + b = 0. The **weights** set the direction (slope) of this line; the **bias** slides it without turning it. With w = (1, 1), the bias b = −1.5 puts the line at x₁ + x₂ = 1.5 and the neuron computes **AND**; b = −0.5 puts it at x₁ + x₂ = 0.5 and the neuron computes **OR**. Same "synapses", different threshold, different behaviour.

> [!example] ✏️ Draw this (Diagram 4: the bias shifts the decision line)
~~~
  x₂
  1.5 ┤ ╲
    1 ┤ ◐   ╲   ●
  0.5 ┤ ╲       ╲
    0 ┤ ○   ╲   ◐   ╲
      └─┼───┼───┼───┼──► x₁
        0  0.5  1  1.5
   left line  = OR  boundary: x₁ + x₂ = 0.5  (b = −0.5)
   right line = AND boundary: x₁ + x₂ = 1.5  (b = −1.5)
   ● fires for AND and OR   ◐ fires for OR only   ○ fires for neither
~~~
Label both lines with their equations and biases, and mark the four input points with their outputs.

### 8. Worked numerical — tracing one artificial neuron through the biological steps
Data: x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35 (from [[NN-U1 - Quick Revision]]).

| Biological step | Artificial step | Calculation | Value |
|---|---|---|---|
| Signal at synapse 1 | x₁w₁ | 0.8 × 0.1 | 0.08 |
| Signal at synapse 2 | x₂w₂ | 0.6 × 0.3 | 0.18 |
| Signal at synapse 3 (**inhibitory**, w < 0) | x₃w₃ | 0.4 × (−0.2) | −0.08 |
| Soma sums them | Σ xᵢwᵢ | 0.08 + 0.18 − 0.08 | 0.18 |
| Add bias (threshold shift) | + b | 0.18 + 0.35 | **y_in = 0.53** |
| Threshold check at hillock (θ = −b = −0.35) | Σ xᵢwᵢ ≥ θ ? | 0.18 ≥ −0.35 | yes → fires |
| All-or-none spike | Binary step f(y_in), threshold 0 | 0.53 ≥ 0 | **y = 1** |
| Firing rate | Binary sigmoid 1/(1 + e^(−0.53)) | 1 / 1.5886 | **y = 0.6295** |

> [!success] Answer
> y_in = **0.53**; the neuron "fires": step output **1**; as a firing rate (binary sigmoid) **0.6295**. Note how the inhibitory input (w₃ < 0) **reduced** the total, just like an inhibitory synapse.

> [!example] ✏️ Draw this (Diagram 5: all-or-none spike vs firing rate for the same y_in)
~~~
    y
  1.0 ┤             ┏━━━━━━━━━━━━ binary step (spike): y = 1
      │             ┃     ········
 0.63 ┤ - - - - - - ┃ - ◆··
  0.5 ┤          ···●
      │   ·······   ┃
    0 ┤━━━━━━━━━━━━━┛
      └─────────────┼───┼──────────► y_in
                    0  0.53
   ━ binary step (all-or-none spike)   ··· binary sigmoid (firing rate)
   ◆ y_in = 0.53: step gives y = 1, sigmoid gives y = 0.6295
~~~
Label the step, the sigmoid, the point y_in = 0.53 and both outputs; this shows why one biological neuron gives two artificial models (step = spike, sigmoid = rate).

If instead the neuron had **no bias** and a threshold **θ = 0.5**, then Σ xᵢwᵢ − θ = 0.18 − 0.5 = −0.32 < 0 → it would **not** fire: a higher threshold = a neuron that is harder to excite.

### 9. Characteristics carried over from biology
1. **Many inputs, one output** per neuron.
2. **Weighted connections** store the knowledge.
3. **Summation then non-linear decision.**
4. **Excitation and inhibition** through the sign of the weight.
5. **Learning by changing connection strengths.**
6. **Parallel, distributed operation** when many neurons form a network.

### 10. What the artificial model leaves out (limits of the analogy)

| Biological feature | In the simple artificial neuron |
|---|---|
| Spikes with precise timing | Replaced by a single real number |
| Temporal summation, delays | Ignored (all inputs arrive together) |
| Chemical variety (many neurotransmitters) | One number per connection |
| Refractory period | Not modelled |
| Neurons grow, die, rewire | Fixed architecture |
| Learning is local (Hebb) | Often global error signal (backpropagation) |

**Why dropping these details is acceptable.** The goal of an ANN is to compute, not to imitate cells. McCulloch and Pitts showed that weighted summation followed by a threshold is already enough to build any logic function, and layers of such units can approximate any continuous mapping. Spike timing, chemistry and cell repair matter for how a living brain stays alive and saves energy, but they are not needed to classify a pattern. So the model keeps the parts that do the **computing** (weights, sum, threshold, activation, learning) and leaves out the parts that do the **housekeeping**. Spiking neural networks put timing back when energy efficiency matters.

### 11. Advantages and limitations of the bio-inspired model

| Advantages | Limitations |
|---|---|
| Simple — one formula y = f(b + Σ xᵢwᵢ) | Far simpler than a real neuron |
| Inherits learning, parallelism, fault tolerance | Needs much more energy for similar tasks |
| Weights and bias are easy to train | Biologically implausible training (backprop) |
| Works with any number of inputs | Ignores spike timing information |

### 12. Comparison: biological neural network vs artificial neural network (always include)

| Criterion | Biological neuron / brain | Artificial neuron / ANN |
|---|---|---|
| Speed | ms per operation (10⁻³ s) | ns per operation (10⁻⁹ s) |
| Processing | Massively parallel | Parallel in design, often simulated sequentially |
| Size and complexity | ~10¹¹ neurons, ~10¹⁵ synapses | Far fewer, far simpler units |
| Storage | Synapse strengths; new learning adjusts, rarely erases | Weights; new training can overwrite |
| Fault tolerance | Very high | Moderate |
| Control | No central control | Central computer runs it |
| Signal | Spike trains | Real numbers |
| Energy | ~20 W | Much more for comparable tasks |
| Learning | Local, continuous, lifelong | Usually a separate training phase |

### 13. Conclusion
- Every part of the artificial neuron has a biological counterpart: inputs ↔ dendrites, weights ↔ synapses, Σ ↔ soma, θ/b ↔ axon hillock, f ↔ firing, y ↔ axon, Δw ↔ plasticity.
- The single formula **y = f(b + Σ xᵢwᵢ)** captures this whole mapping.
- The artificial neuron is **inspired by**, not a copy of, the biological neuron: it keeps weighted summation and thresholding and drops spike timing and chemistry.
- This simple model is the base of all later models — MP neuron, perceptron, Adaline and multilayer networks.

---

## Part C — The 7-mark answer (about 3.5-4 pages)

**Likely 7-mark question:** "Explain the biological neuron architecture with a neat diagram and map each anatomical component to the mathematical model of an Artificial Neuron (ANN). Highlight the role of synaptic weights and threshold/bias." [Pre-University 21-11-2026, Q2(a)]

*Page plan: Page 1: introduction, definition, Diagram 1 (biological neuron), parts and how it fires · Page 2: Diagram 2 (artificial neuron), mapping table · Page 3: role of synaptic weights (table), role of threshold/bias with the AND/OR table and Diagram 3 (bias shifts the line) · Page 3½–4: worked trace, comparison, conclusion.*

### 1. Introduction
The artificial neuron is a mathematical model of the biological neuron (McCulloch and Pitts, 1943). Knowing the biological parts explains why the model has inputs, weights, a summation, a threshold and one output. The brain has about 10¹¹ neurons, each connected to about 10⁴ others, and stores what it learns in the strengths of these connections.

### 2. Definition
> [!note] Definition
> A **biological neuron** receives signals through its dendrites, adds them in its cell body and fires an all-or-none spike along its axon when the total crosses a threshold. An **artificial neuron** is its mathematical model: it computes the net input **y_in = b + Σ xᵢwᵢ** and the output **y = f(y_in)**, where f is the activation function.

### 3. Diagram 1: biological neuron
> [!example] ✏️ Draw this
~~~
   inputs from other neurons
     ▷|─┐  ▷|─┐  ▷|─┐     ← SYNAPSES (strengths)
        ╲   │   ╱
        DENDRITES
            ▼
       ┌─────────┐
       │  SOMA   │  sums signals (nucleus inside)
       └────┬────┘
            ▼  AXON HILLOCK (threshold ≈ −55 mV)
            ║  AXON (myelin sheath) → output spike
            ▼
      axon terminals → next neurons
~~~

### 4. Parts and how the neuron fires
1. **Dendrites** receive signals from about 10⁴ other neurons.
2. **Synapses** scale each signal; strong synapses pass more, inhibitory ones push the voltage down.
3. **Soma** adds all incoming potentials (in space and in time).
4. **Axon hillock** fires an all-or-none spike if the sum reaches the threshold (about −55 mV against a −70 mV resting potential).
5. **Axon** carries the spike to the axon terminals, which pass it to many other neurons.

### 5. Diagram 2: artificial neuron
> [!example] ✏️ Draw this
~~~
  x₁ ──(w₁)──┐
  x₂ ──(w₂)──┤
   ⋮         ├──► [ Σ : y_in = b + Σ xᵢwᵢ ] ──► [ f(y_in) ] ──► y
  xₙ ──(wₙ)──┘              ▲                  activation      output
                    bias b (weight on a constant input 1)
~~~

### 6. Mapping: biological component → artificial element

| Biological | Artificial | Role |
|---|---|---|
| Dendrites | Inputs x₁ … xₙ | Bring signals in |
| Synaptic strength | Weight wᵢ | Scales the signal |
| Excitatory / inhibitory synapse | wᵢ > 0 / wᵢ < 0 | Pushes towards / away from firing |
| Soma | Summing junction Σ | Adds weighted inputs: y_in |
| Threshold at axon hillock | θ, or bias b = −θ | Level the sum must cross |
| Firing (spike) | Activation function f | Non-linear decision |
| Axon | Output y | Carries the result on |
| Synaptic plasticity | Weight update Δw | Learning |

### 7. Role of synaptic weights
Weights hold the network's knowledge. Training changes only the weights (and bias), exactly as experience changes synapses. The sign of a weight says whether the input helps or blocks firing, and its size says how much that input matters compared with the others.

| Weight value | Biological meaning | Effect on y_in |
|---|---|---|
| Large positive | Strong excitatory synapse | Strong push towards firing |
| Small positive | Weak excitatory synapse | Small push |
| Zero | No synapse | Input ignored |
| Negative | Inhibitory synapse | Pulls away from firing |

### 8. Role of threshold / bias
The threshold θ is the level the weighted sum must reach to fire: Σ xᵢwᵢ ≥ θ. Moving θ to the left and writing **b = −θ** gives b + Σ xᵢwᵢ ≥ 0, so the bias is a weight on a constant input 1 that is learned like any other weight. Geometrically, the weights set the **orientation** of the decision line and the bias **shifts** it. A more negative bias makes the neuron harder to excite, like a higher biological threshold. With w = (1, 1):

| x₁ | x₂ | b = −1.5 → AND | b = −0.5 → OR |
|---|---|---|---|
| 0 | 0 | −1.5 → 0 | −0.5 → 0 |
| 0 | 1 | −0.5 → 0 | 0.5 → 1 |
| 1 | 0 | −0.5 → 0 | 0.5 → 1 |
| 1 | 1 | 0.5 → 1 | 1.5 → 1 |

Same weights, different bias, different function. In picture form, the neuron fires on one side of the line x₁ + x₂ + b = 0; changing the bias slides this line, so it moves from the OR position to the AND position without turning:

> [!example] ✏️ Draw this (Diagram 3: the bias shifts the decision line)
~~~
  x₂
  1.5 ┤ ╲
    1 ┤ ◐   ╲   ●
  0.5 ┤ ╲       ╲
    0 ┤ ○   ╲   ◐   ╲
      └─┼───┼───┼───┼──► x₁
        0  0.5  1  1.5
   left line  = OR  boundary: x₁ + x₂ = 0.5  (b = −0.5)
   right line = AND boundary: x₁ + x₂ = 1.5  (b = −1.5)
   ● fires for AND and OR   ◐ fires for OR only   ○ fires for neither
~~~
Label both lines with their equations and biases, and mark the four input points with their outputs.

### 9. Worked trace
x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35.
- Synapses: x₁w₁ = 0.08, x₂w₂ = 0.18, x₃w₃ = 0.4 × (−0.2) = −0.08 (inhibitory).
- Soma: Σ xᵢwᵢ = 0.18; add bias: **y_in = 0.18 + 0.35 = 0.53**.
- All-or-none spike (binary step, threshold 0): 0.53 ≥ 0 → **y = 1**.
- Firing rate (binary sigmoid): 1/(1 + e^(−0.53)) = 1/1.5886 = **0.6295**.
The inhibitory input reduced the total by 0.08, just as an inhibitory synapse would. With no bias and θ = 0.5 instead, 0.18 − 0.5 = −0.32 < 0 and the neuron would not fire.

### 10. Comparison: biological vs artificial neuron

| Criterion | Biological neuron | Artificial neuron |
|---|---|---|
| Speed | ~1 ms per operation | ~1 ns per operation |
| Signal | Spike trains (timing matters) | Real numbers |
| Size | ~10¹¹ neurons, ~10¹⁵ synapses | Far fewer, simpler units |
| Learning | Local, continuous, lifelong | Usually a separate training phase |
| Fault tolerance | Very high | Moderate |
| Energy | ~20 W for the whole brain | Much more for comparable tasks |

### 11. Conclusion
The artificial neuron keeps the brain's essential computation, weighted summation followed by thresholding, y = f(b + Σ xᵢwᵢ), and drops the chemistry. Weights store the knowledge (sign = excitatory or inhibitory), and the bias sets how easily the neuron fires.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker: **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) State the functional equivalence between biological neuron components (soma, dendrite, axon, synapse) and artificial neuron elements. [Pre-University 21-11-2026, Q1(a)]
**Definition.** Functional equivalence means that each part of the artificial neuron does the **same job** as a part of the biological neuron. The biological neuron works with chemicals and spikes; the artificial neuron does the same computation with numbers: a weighted sum followed by a threshold decision.

**Explanation.** A biological neuron receives signals at its dendrites from thousands of neurons. Each signal crosses a synapse whose strength scales it (excitatory or inhibitory). The soma adds all incoming potentials, and if the total crosses the threshold (about −55 mV against −70 mV at rest), the axon hillock fires a spike that the axon carries to other neurons. The artificial neuron copies these steps one for one.

| Biological component | Job in the brain | Artificial element |
|---|---|---|
| **Dendrite** | Receives signals | Input xᵢ |
| **Synapse** | Scales the signal (+ or −) | Weight wᵢ |
| **Soma** | Adds signals, fires above threshold | Summing junction y_in = b + Σ xᵢwᵢ and activation f |
| **Axon** | Carries the output spike | Output y = f(y_in) |

~~~
 x₁ ─w₁─┐
 x₂ ─w₂─┼──► [ Σ + b ] ──► [ f ] ──► y
 x₃ ─w₃─┘      soma         firing    axon
~~~

**Key points.**
- Excitatory / inhibitory synapse = positive / negative weight.
- Firing threshold θ = bias with its sign flipped (b = −θ).
- All-or-none spike = step activation; firing rate = sigmoid.

**Example.** x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35: y_in = 0.35 + 0.08 + 0.18 − 0.08 = **0.53** ≥ 0, so the neuron fires; the negative weight reduced the sum by 0.08, like an inhibitory synapse.

**Conclusion.** The artificial neuron keeps the brain's computation and drops its chemistry.

### (b) What is bias? How is it related to threshold?
**Definition.** **Bias (b)** is an extra adjustable weight attached to a constant input of 1, added to the weighted sum: y_in = b + Σ xᵢwᵢ. It shifts the point at which the neuron fires. It is the **negative of the threshold**: **b = −θ**.

**Explanation.** In threshold form the neuron fires if Σ xᵢwᵢ ≥ θ. Moving θ to the left gives Σ xᵢwᵢ − θ ≥ 0, and writing b = −θ gives b + Σ xᵢwᵢ ≥ 0. So a threshold and a bias express the same idea; the bias form is preferred because the bias can be learned like any other weight. Geometrically, the weights fix the slope of the decision line and the bias moves the line away from the origin.

~~~
  1 ──(b)──┐
  x₁ ─(w₁)─┼──► Σ ──► fire if b + Σ xᵢwᵢ ≥ 0   ⇔   Σ xᵢwᵢ ≥ θ  (θ = −b)
  x₂ ─(w₂)─┘
~~~

**Key points.**
- Without bias, the decision line must pass through the origin.
- A negative bias makes the neuron harder to fire (a high threshold); a positive bias makes it easier.
- Biological meaning: how hard the neuron is to excite.

**Example.** With w = (1, 1), bias −1.5 gives AND (only (1,1) gives 0.5 ≥ 0) and bias −0.5 gives OR (any input 1 gives ≥ 0.5). For x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2]: with b = 0.35, y_in = 0.53 and the neuron fires; with no bias and θ = 0.5, 0.18 − 0.5 = −0.32 and it does not.

**Conclusion.** Bias is a learnable threshold with the sign reversed.

### (c) Give four differences between a biological and an artificial neuron.
**Definition.** A **biological neuron** is a living nerve cell that processes electrochemical spikes. An **artificial neuron** is a mathematical function y = f(b + Σ xᵢwᵢ) inspired by it. The artificial version keeps the computation (weighted sum and threshold) but simplifies everything else.

**Explanation.** The biological neuron is slow but works in huge numbers, signals with timed spikes, and learns continuously throughout life. The artificial neuron is fast, uses one real number per signal, and usually learns in a separate training phase. These differences explain why the brain is so energy-efficient and fault tolerant, while ANNs are fast but need far more power.

Draw the comparison table from §12 (first 4 rows: speed, processing, size, storage), then add:

| Basis | Biological neuron | Artificial neuron |
|---|---|---|
| Signal | Spike trains (timing matters) | Real numbers |
| Energy | Whole brain ≈ 20 W | Much more for similar tasks |

**Key points (the four differences to write).**
1. **Speed:** ~1 ms per operation vs ~1 ns.
2. **Size:** ~10¹¹ neurons and ~10¹⁵ synapses vs far fewer units.
3. **Signal:** spikes with timing vs real numbers.
4. **Learning:** local and lifelong vs a separate training phase that can overwrite old knowledge.

**Example.** A child keeps learning new faces without forgetting old ones; a network retrained only on new faces can overwrite what it knew.

**Conclusion.** The artificial neuron is inspired by, not a copy of, the biological neuron.

### (d) What do excitatory and inhibitory connections correspond to in an ANN?
**Definition.** An **excitatory synapse** raises the voltage of the next neuron and pushes it towards firing; an **inhibitory synapse** lowers it and holds it back. In an ANN, excitatory connections are **positive weights** (wᵢ > 0) and inhibitory connections are **negative weights** (wᵢ < 0).

**Explanation.** The net input y_in = b + Σ xᵢwᵢ adds each input multiplied by its weight. When an input is active and its weight is positive, the product increases y_in and makes firing more likely. When the weight is negative, the product decreases y_in and makes firing less likely. The size |wᵢ| plays the role of synaptic strength. In the McCulloch-Pitts neuron, a strong inhibitory weight can even block firing completely (absolute inhibition).

| Connection | Biology | ANN weight | Effect on y_in |
|---|---|---|---|
| Excitatory | Raises voltage | wᵢ > 0 | Increases |
| Inhibitory | Lowers voltage | wᵢ < 0 | Decreases |
| None | No synapse | wᵢ = 0 | No effect |

**Key points.**
- The sign of the weight = type of synapse; the size = its strength.
- Learning can change a weight's size and even its sign.
- Inhibitory weights make NOT and "AND NOT" logic possible.

**Example.** In x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], the third input contributes 0.4 × (−0.2) = −0.08, lowering y_in from 0.61 to 0.53: an inhibitory effect.

**Conclusion.** Excitation and inhibition become positive and negative weights.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Three diagrams (biological, artificial, side-by-side) + the equivalence table + the numerical trace + the comparison table fill 4–5 pages.

## Check your understanding
1. Suppose every weight in an artificial neuron were forced to be positive. Which biological feature would be lost, and what could the neuron no longer do? *Hint:* in the §8 trace, look at what x₃w₃ = −0.08 contributes.
2. Why is it useful to treat the threshold as a bias — a weight on a constant input of 1 — instead of keeping it as a separate fixed number? *Hint:* think about what a learning rule can and cannot change.
3. A biological neuron codes strength by firing rate, but a binary step neuron outputs only 0 or 1. What information is lost, and which activation function brings some of it back? *Hint:* compare the step and sigmoid outputs in §8.

> [!tip] Remember (last-minute)
> - dendrite → xᵢ, synapse → wᵢ, soma → Σ, hillock → θ, firing → f, axon → y, plasticity → Δw.
> - y = f(y_in), **y_in = b + Σ xᵢwᵢ**, **b = −θ**.
> - Excitatory = +w, inhibitory = −w.
> - Numerical: 0.08 + 0.18 − 0.08 + 0.35 = **0.53** → step 1, sigmoid **0.6295**.
> - Bio: slow, parallel, spikes, 20 W, very fault tolerant. Artificial: fast, numbers, simpler, central control.
> - Always draw: side-by-side mapping. Always add: equivalence table + comparison table.

---
Previous: [[NN-U1-03 Structure and Function of a Single Neuron]] · Next: [[NN-U1-05 Models of Artificial Neuron]] · [[NN-U1 - Quick Revision]]
