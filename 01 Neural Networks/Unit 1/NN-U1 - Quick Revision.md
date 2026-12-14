---
type: "quick-revision"
subject: "Neural Networks"
unit: 1
syllabus_topics:
  - "Need of Artificial Neural Network"
  - "Biological Neurons and Memory"
  - "Structure & Function of a single Neuron"
  - "Biological neuron equivalencies to artificial neuron model"
  - "Evolution of neural network"
  - "Application of Artificial Neural Network"
  - "Models of Artificial Neuron & activation functions"
priority: "High"
past_paper_count: 0
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# NN Unit I — Quick Revision: Introduction to ANN

> [!warning] Sources
> Professor's NN PDFs are 0 bytes, so everything here is **[outside prof's notes]**: Sivanandam & Deepa *Principles of Soft Computing*, Zurada, Haykin. No GU NN past papers found (2024/2025), so every exam question is **[predicted, not from a paper]**.

Back to [[NN - Home]] · Detailed topics: [[NN-U1-01 Need of ANN]]

**Syllabus (word for word):** *"Introduction to ANN: Need of Artificial Neural Network, Biological Neurons and Memory, Structure & Function of a single Neuron, Biological neuron equivalencies to artificial neuron model, Evolution of neural network, Application of Artificial Neural Network. Models of Artificial Neuron & activation functions."*

## Unit map
~~~
                         UNIT I: Introduction to ANN
                                    │
     ┌──────────────┬───────────────┼───────────────┬────────────────┐
     ▼              ▼               ▼               ▼                ▼
  WHY ANN?      BIOLOGY         THE BRIDGE      ARTIFICIAL        CONTEXT
  Note 1.1      Note 1.1        Note 1.2        Notes 1.2–1.3     Note 1.4
  • need        • neuron parts  • bio ↔ ANN     • neuron models   • evolution
                • firing          mapping       • architectures   • applications
                • memory                        • activation fns
~~~
Study order: left to right; each note uses the one before it.

---

## 1.1 Need for ANN, the biological neuron, memory

> [!note] Definition
> An **artificial neural network (ANN)** is an information-processing system made of many simple, interconnected processing units (neurons). Each connection has a **weight**. The network learns a task by adjusting these weights from examples, instead of being programmed with explicit rules.

**The concept.** A conventional computer runs a program someone wrote. That fails when nobody can write the rule (recognising a handwritten "7", a face, a voice). Humans learn such tasks from examples; ANNs copy that.

**Why we need ANNs:**
1. **Learning from examples (adaptivity)** — no explicit algorithm needed.
2. **Non-linear mapping** — networks of non-linear neurons approximate non-linear relations.
3. **Generalisation** — sensible outputs for unseen inputs.
4. **Fault tolerance** — knowledge is spread over many weights; damage degrades gracefully.
5. **Massive parallelism** — many neurons compute at once; suits VLSI hardware.
6. **Noisy / incomplete data** — still recognises a distorted pattern.
7. **Real-time operation** once trained.

| Aspect | Conventional (von Neumann) computer | ANN |
|---|---|---|
| How it solves a task | Programmed: explicit algorithm | Trained: learns from examples |
| Processing | Sequential, one CPU | Parallel, many simple units |
| Memory | Separate from processor, at addresses | Distributed in the weights |
| Fault tolerance | Low | High, graceful degradation |
| Good at | Exact arithmetic, logic, rules | Pattern recognition, noisy data |
| Explains its answer? | Yes | Poorly ("black box") |

### Structure of a biological neuron

> [!note] Definition
> A **biological neuron** is a nerve cell that receives signals through its **dendrites**, sums them in the **soma**, and, if the sum crosses a **threshold**, sends a pulse along its **axon** to other neurons across **synapses**.

Scale: about **10¹¹ neurons**, each connected to **10³–10⁴** others → **10¹⁴–10¹⁵ synapses**.

| Part | Structure | Function | ANN equivalent |
|---|---|---|---|
| Dendrites | Branching fibres | Receive inputs | Inputs xᵢ |
| Soma | Cell body with nucleus | Sums signals | Σ |
| Axon hillock | Axon's starting point | Threshold check, spike starts | θ |
| Axon | Long fibre (myelin) | Carries output pulse | Output line |
| Axon terminals | Branched ends | Pass signal on | Fan-out |
| Synapse | Gap to next neuron | Chemical transmission; **strength = influence** | Weight wᵢ |

> [!example] Draw this in the exam
~~~
     Signals from other neurons
                │
                ▼
      ┌───────────────────┐
      │    DENDRITES      │  receive inputs
      └─────────┬─────────┘
                ▼
      ┌───────────────────┐
      │  SOMA (nucleus)   │  sums incoming signals
      └─────────┬─────────┘
                ▼
      ┌───────────────────┐   no
      │  AXON HILLOCK     │──────►  stays at rest
      │  sum > threshold? │
      └─────────┬─────────┘
                │ yes: fires a spike
                ▼
      ┌───────────────────┐
      │       AXON        │  carries the spike
      └─────────┬─────────┘
                ▼
      ┌───────────────────┐
      │  SYNAPSES         │  pass it on, scaled by strength
      └─────────┬─────────┘
                ▼
       Next neurons' dendrites
~~~
Look at: one-way flow, inputs → sum → threshold → output — exactly what the artificial neuron copies.

**How it fires:**
1. Rest: inside ≈ **−70 mV** (ion pumps: Na⁺ out, K⁺ in).
2. Neurotransmitters at synapses shift dendrite voltage: **excitatory** up, **inhibitory** down.
3. Soma sums shifts over space and time (spatial + temporal summation).
4. If axon hillock crosses ≈ **−55 mV** → **action potential** (~+30 mV, ~1 ms), **all-or-none**.
5. **Refractory period** (few ms): strength is coded as **firing rate**, not spike size.
6. Spike travels down axon, releases neurotransmitter at next synapses.

### Biological neurons and memory

> [!note] Definition
> Memory in the brain is stored as the **pattern of synaptic strengths across many neurons**; learning changes these strengths.

**Hebb (1949):** *"When an axon of cell A is near enough to excite a cell B and repeatedly or persistently takes part in firing it, some growth process or metabolic change takes place in one or both cells such that A's efficiency, as one of the cells firing B, is increased."* → "fire together, wire together".

| Memory type | Duration | Mechanism (simplified) |
|---|---|---|
| Short-term (working) | seconds–minutes | Ongoing activity; temporary synapse changes |
| Long-term | days–lifetime | Lasting synapse-strength changes (long-term potentiation), new synapses |

Properties ANNs copy: **distributed** (fault tolerant), **content-addressable** (recall by content → Unit IV), **learned by changing weights**.

> [!tip] Remember
> - ANN = many simple neurons + weighted connections; learns from examples.
> - Need: learning, non-linearity, generalisation, fault tolerance, parallelism, noisy data.
> - Dendrites (in) → soma (sum) → axon hillock (threshold) → axon (out) → synapse (weight).
> - Firing is all-or-none; strength = firing rate.
> - Excitatory = positive weight; inhibitory = negative weight.
> - Memory = distributed synaptic strengths; recall is content-addressable.
> - ~10¹¹ neurons, ~10⁴ connections each.

**Exam questions [predicted, not from a paper]**
- *(2 marks) Why do we need ANNs?* — Problems like face/speech/handwriting recognition have no explicit rules; ANNs **learn from examples** and give non-linear mapping, generalisation, fault tolerance, parallelism and robustness to noisy data.
- *(14 marks) Explain the structure and function of a biological neuron with a diagram. How is memory stored?* — Intro (2 lines) → labelled diagram (3 marks) → parts table (4) → firing steps (4) → memory: synaptic, Hebb, short/long-term, content-addressable (3) → conclusion linking to the artificial neuron.

---

## 1.2 Biological → artificial neuron; models of the artificial neuron

> [!note] Definition
> An **artificial neuron** is a mathematical model of a biological neuron: it multiplies each input by a weight, adds them plus a bias to get the **net input**, and passes it through an **activation function** to give the output.

| Biological | Artificial | Symbol |
|---|---|---|
| Dendrites | Input lines | x₁ … xₙ |
| Synapse strength | Weight | wᵢ |
| Excitatory / inhibitory synapse | Positive / negative weight | wᵢ > 0 / < 0 |
| Soma | Summing junction | y_in = b + Σ xᵢwᵢ |
| Threshold at axon hillock | Threshold / bias | θ, b |
| Firing | Activation function | f(·) |
| Axon | Output | y |
| Learning | Weight update | Δw |

> [!example] Draw this in the exam
~~~
  x₁ ──(w₁)──┐
  x₂ ──(w₂)──┤
   ⋮         ├──►  [ Σ :  y_in = b + Σ xᵢwᵢ ]  ──►  [ f(y_in) ]  ──►  y
  xₙ ──(wₙ)──┘              ▲
                            │
                   bias b (weight on a constant input 1)
~~~

| Criterion | Biological neuron / brain | Artificial neuron / ANN |
|---|---|---|
| Speed | ms per operation (10⁻³ s) | ns per operation (10⁻⁹ s) |
| Processing | Massively parallel | Parallel in design, often simulated sequentially |
| Size | ~10¹¹ neurons, ~10¹⁵ synapses | Far fewer, far simpler units |
| Storage | Synapse strengths; new learning adjusts, rarely erases | Weights; new training can overwrite |
| Fault tolerance | Very high | Moderate |
| Control | No central control | Central computer runs it |
| Signal | Spike trains | Real numbers |
| Energy | ~20 W | Much more for comparable tasks |

**Terms:** net input y_in = b + Σ xᵢwᵢ · weight = learnable strength · **bias** = weight on constant input 1 · **threshold** θ: firing when Σxᵢwᵢ ≥ θ ≡ Σxᵢwᵢ + b ≥ 0 with **b = −θ**.

**Geometry:** with 2 inputs, b + x₁w₁ + x₂w₂ = 0 is a **straight line**; one neuron only separates **linearly separable** classes (why XOR fails, Unit II).

| Model | Year | Weights | Activation | Learns? |
|---|---|---|---|---|
| McCulloch–Pitts | 1943 | Fixed by designer | Threshold | No |
| Perceptron | 1958 | Adjustable + bias | Step | Perceptron rule |
| Adaline | 1960 | Adjustable | Identity in training, step at output | Delta (LMS) rule |
| Sigmoid neuron (MLP) | 1986 | Adjustable | Sigmoid | Backpropagation |

**Architectures** (Sivanandam's five basic types):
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
~~~
  SINGLE-LAYER FEEDFORWARD          MULTILAYER FEEDFORWARD
  x₁ ──┬────► Y₁                    x₁ ──┬───► Z₁ ──┬───► Y₁
       ╲ ╱                               ╲ ╱        ╲ ╱
       ╱ ╲                               ╱ ╲        ╱ ╲
  x₂ ──┴────► Y₂                    x₂ ──┴───► Z₂ ──┴───► Y₂
  input    output                   input   hidden   output
~~~
Count layers by layers of **weights**; the input layer does no computing.

**Worked numerical (net input):** x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35

| Step | Calculation | Value |
|---|---|---|
| x₁w₁ | 0.8 × 0.1 | 0.08 |
| x₂w₂ | 0.6 × 0.3 | 0.18 |
| x₃w₃ | 0.4 × (−0.2) | −0.08 |
| + bias | 0.35 + 0.08 + 0.18 − 0.08 | **y_in = 0.53** |

> [!tip] Remember
> - dendrite → input, synapse → weight, soma → Σ, hillock → θ, firing → f, axon → output.
> - y = f(b + Σ xᵢwᵢ) is behind every model.
> - b = −θ; bias is a weight on constant input 1.
> - One neuron = one straight line → linearly separable only.
> - Feedforward (single/multilayer) vs recurrent (self-loop, single, multilayer).

**Exam questions [predicted, not from a paper]**
- *(2) What is bias? How is it related to threshold?* — Adjustable weight on constant input 1, added to net input; shifts the boundary off the origin; equivalent to threshold with b = −θ.
- *(14) Compare biological and artificial neurons with diagrams.* — Intro → both diagrams → equivalence table → comparison table → conclusion (inspired by, not a copy).
- *(14) Explain ANN architectures.* — Classification tree + drawing and 2 lines per type.

---

## 1.3 Activation functions

> [!note] Definition
> An **activation function** f maps net input to output, y = f(y_in); it decides whether and how strongly the neuron fires.

**Why:** (1) bounds the output, (2) adds **non-linearity** — without it W₂(W₁x) = (W₂W₁)x collapses layers into one, (3) smooth ones give the derivative backprop needs.

| # | Function | Formula | Range | Derivative | Used in |
|---|---|---|---|---|---|
| 1 | Identity | f(x) = x | (−∞, ∞) | 1 | Input layer, Adaline training |
| 2 | Binary step | 1 if x ≥ θ else 0 | {0, 1} | — | MP, perceptron |
| 3 | Bipolar step (signum) | 1 if x ≥ θ else −1 | {−1, 1} | — | Hebb, perceptron |
| 4 | Binary sigmoid | 1 / (1 + e^(−λx)) | (0, 1) | λ f (1 − f) | Backprop |
| 5 | Bipolar sigmoid | (1 − e^(−λx)) / (1 + e^(−λx)) | (−1, 1) | (λ/2)(1 + f)(1 − f) | Backprop (bipolar) |
| 6 | tanh | (eˣ − e⁻ˣ) / (eˣ + e⁻ˣ) | (−1, 1) | 1 − f² | Hidden layers |
| 7 | Ramp | 1 if x > 1; x if 0 ≤ x ≤ 1; 0 if x < 0 | [0, 1] | 1 inside, else 0 | Bounded linear |

λ = steepness. Bipolar sigmoid (λ=1) = tanh(x/2). Modern extra: ReLU = max(0, x).

**Sigmoid derivative:** f = (1 + e^(−λx))⁻¹ → f′ = λe^(−λx)/(1 + e^(−λx))²; since 1 − f = e^(−λx)/(1 + e^(−λx)), **f′ = λ f (1 − f)**.

> [!example] Draw this in the exam
~~~
 BINARY STEP (θ = 0)                   BINARY SIGMOID (λ = 1)
  f(x)                                  f(x)
   1 ┤        ●━━━━━━━━━                 1 ┤               ....━━━━
     │        ┃                            │           ..''
     │        ┃                        0.5 ┤- - - - - ●
     │        ┃                            │       ..'
   0 ┤━━━━━━━━○                          0 ┤━━━━..''
     └────────┼─────────► x                └─────────┼─────────► x
              0                                      0
~~~
Others: bipolar step jumps −1 → +1 at θ; bipolar sigmoid/tanh S-curve −1 → +1 through 0; ramp 0 → line to (1,1) → flat; identity 45° line.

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

**Worked numerical** — y_in = 0.53 (from 1.2), θ = 0, λ = 1, e^(−0.53) = 0.5886

| Function | Calculation | Output |
|---|---|---|
| Identity | 0.53 | 0.53 |
| Binary step | 0.53 ≥ 0 | 1 |
| Bipolar step | 0.53 ≥ 0 | 1 |
| Binary sigmoid | 1 / 1.5886 | **0.6295** |
| Bipolar sigmoid | 0.4114 / 1.5886 | **0.2590** |
| tanh | — | 0.4854 |
| Ramp | 0 ≤ 0.53 ≤ 1 | 0.53 |
| Sigmoid slope | 0.6295 × 0.3705 | 0.2332 |

> [!tip] Remember
> - Bounds output, adds non-linearity, gives gradients.
> - No non-linearity → many layers = one linear layer.
> - Steps for MP/perceptron; sigmoids for backprop.
> - Binary sigmoid f′ = λf(1−f); bipolar f′ = (λ/2)(1+f)(1−f).
> - Larger λ → steeper; λ → ∞ gives a step.

**Exam questions [predicted, not from a paper]**
- *(2) Why is a non-linear activation needed?* — Linear layers compose to one linear map (W₂W₁x), so depth adds nothing and XOR can't be learned; smooth non-linearity also gives the derivative for backprop.
- *(14) Explain activation functions with graphs; for x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35 find binary and bipolar sigmoid outputs.* — Definition + 3 reasons → each function (formula, range, graph, use) → sigmoid derivative → step table, answers **0.6295** and **0.2590**.

---

## 1.4 Evolution and applications

> [!note] Definition
> The **evolution of neural networks** is the sequence of models and learning methods from the McCulloch–Pitts neuron (1943) to deep learning, through phases of enthusiasm, decline ("AI winter") and revival, each triggered by a key result.

~~~
   1943–1958   BIRTH            MP neuron, Hebb rule
       │
       ▼
   1958–1969   EARLY SUCCESS    Perceptron, Adaline
       │
       ▼
   1969–1982   DECLINE          "Perceptrons": single layer can't do XOR
       │
       ▼
   1982–1986   REVIVAL          Hopfield net, backpropagation
       │
       ▼
   1986–2006   GROWTH           MLPs, CNNs, LSTM, associative memories
       │
       ▼
   2006–now    DEEP LEARNING    GPUs + big data + deep nets
~~~
Look at: decline caused by a limitation (XOR), revival by its fix (training hidden layers).

| Year | Who | Contribution | Why it mattered |
|---|---|---|---|
| 1943 | McCulloch & Pitts | MP neuron | Threshold units compute logic |
| 1949 | Hebb | Hebbian learning | First learning rule |
| 1958 | Rosenblatt | Perceptron (convergence proof 1962) | First trainable net |
| 1960 | Widrow & Hoff | Adaline/Madaline, LMS rule | Adaptive filters (phone echo) |
| 1969 | Minsky & Papert | *Perceptrons*: no XOR | Funding collapsed |
| 1972 | Kohonen; Anderson | Correlation-matrix associative memory | Unit IV basis |
| 1974 | Werbos | Backprop in PhD thesis | Unnoticed then |
| 1982 | Hopfield | Recurrent net with energy function | Revival |
| 1986 | Rumelhart, Hinton & Williams | Backprop popularised | Multilayer nets trainable |
| 1988 | Kosko | BAM | Unit IV |
| 1989–98 | LeCun et al. | CNN (LeNet) | Digit recognition |
| 1997 | Hochreiter & Schmidhuber | LSTM | Sequences |
| 2006 | Hinton et al. | Deep belief nets | "Deep learning" |
| 2012 | Krizhevsky, Sutskever & Hinton | AlexNet on GPUs | Deep-learning boom |

> [!note] Definition
> ANNs are applied wherever a task needs **pattern recognition, prediction, classification, optimisation or control** from complex, noisy, non-linear data that resists explicit rules.

| Field | Application | Why ANN fits |
|---|---|---|
| Pattern recognition | Handwriting, faces, fingerprints | Too much variation for rules |
| Speech | Recognition, speaker ID | Noisy, time-varying |
| Medicine | Scan diagnosis, ECG/EEG | Subtle patterns from cases |
| Finance | Credit scoring, fraud, forecasting | Non-linear, noisy |
| Control / robotics | Robot arms, self-driving | Learns control mapping |
| Signal processing | Noise/echo cancellation (Adaline) | Adapts online |
| Image processing | Compression, denoising | Learns compact codes |
| Optimisation | TSP (Hopfield) | Energy minimum |
| **IoT** | Sensor anomaly detection, predictive maintenance, intrusion detection | Learns "normal", flags deviation |
| Language | Translation, chatbots | Sequence models |

| Advantages | Limitations |
|---|---|
| No explicit rules needed | Needs lots of data |
| Generalises | Black box |
| Fault tolerant | Slow, compute-heavy training |
| Handles noise, non-linearity | Local minima, no optimality guarantee |
| Fast once trained | Architecture by trial and error |

**Example — fraud detection:** inputs (amount, location, time, merchant, distance from last transaction) → trained on labelled history → outputs fraud probability; learns combinations no single rule catches.

> [!tip] Remember
> - 1943 MP → 1949 Hebb → 1958 Perceptron → 1960 Adaline → **1969 XOR decline** → 1982 Hopfield → **1986 backprop revival** → 1988 BAM → 2006/2012 deep learning.
> - Unit II ≈ 1943–60, Unit III ≈ 1949 & 1986, Unit IV ≈ 1972–88.
> - Five application groups: recognition, prediction, classification, optimisation, control.
> - Always give an IoT example.

**Exam questions [predicted, not from a paper]**
- *(2) Contribution of Minsky and Papert?* — *Perceptrons* (1969) proved single-layer perceptrons solve only linearly separable problems (no XOR), cutting NN funding until Hopfield (1982) and backprop (1986).
- *(14) Trace the evolution of NNs and discuss applications.* — Intro → phase diagram + timeline (≥ 8 rows) → applications table (≥ 7 fields incl. IoT) → advantages/limitations → conclusion.

---
Next unit: [[NN-U2 - Quick Revision]] · Home: [[NN - Home]]
