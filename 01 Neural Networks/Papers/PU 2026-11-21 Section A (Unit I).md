---
type: "paper-solution"
subject: "Neural Networks"
paper_date: 2026-11-21
section: "Section A (Unit I)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
  - "past-paper"
---

# PU 2026-11-21 · Section A (Unit I): Q2 or Q3

[[NN Pre-University 2026-11-21 Solutions]] · [[NN - Home]]

**How to use this file.** Attempt **either Q2 or Q3** (each = (a) 7 marks + (b) 7 marks). Every 7-mark answer below is built to fill **3 to 3.5 answer-sheet pages**: write the headings in the order given, draw every block marked "Draw this", and copy every table. Numbers are the ones in the main solutions file or were computed in Python.

---

## Q2(a) Biological neuron and its mapping to the artificial neuron (7 marks)

> [!question] Q2(a) · 7 marks · CO1 (exact wording from the paper)
> Explain the biological neuron architecture with a neat diagram and map each anatomical component to the mathematical model of an Artificial Neuron (ANN). Highlight the role of synaptic weights and threshold/bias.

*Page plan: Page 1: introduction, definition, Diagram 1 (biological neuron), parts and functions · Page 2: how a neuron fires, Diagram 2 (artificial neuron), mapping table · Page 3: role of synaptic weights, role of threshold/bias with the AND/OR table · Page 3½: worked trace, comparison table, conclusion.*

### 1. Introduction
- The artificial neuron is a mathematical model of the biological neuron (McCulloch & Pitts, 1943).
- Understanding the biological parts explains why the model has inputs, weights, a summation, a threshold and one output.
- The human brain has about 10¹¹ neurons, each connected to about 10⁴ others, and it stores what it learns in the strengths of these connections.

### 2. Definition
> [!note] Definition
> A **biological neuron** is a nerve cell that receives electrochemical signals through its dendrites, adds them in its cell body, and fires an all-or-none spike along its axon when the total crosses a threshold.
> An **artificial neuron** is its mathematical model: it computes the weighted sum of its inputs plus a bias, **y_in = b + Σxᵢwᵢ**, and passes it through an activation function, **y = f(y_in)**.

### 3. Diagram 1: biological neuron
> [!example] Draw this
~~~
      dendrites                                   axon terminals
   \ | /                                         ──<  (synapses onto
    \|/      ┌──────────┐   axon (myelin sheath)  ──<   next neuron)
  ───●──────│  SOMA     │══════════════════════════──<
    /|\      │ (nucleus) │  axon hillock: spike starts here
   / | \     └──────────┘
~~~

### 4. Parts and their functions
1. **Dendrites:** tree-like branches that receive chemical signals from about 10⁴ other neurons. They are the neuron's input wires.
2. **Synapse:** the gap between one neuron's axon terminal and another's dendrite. Neurotransmitters cross it; its strength decides how much of the signal passes, and it can be excitatory or inhibitory. Learning changes synaptic strength.
3. **Soma (cell body):** contains the nucleus and integrates (adds up) all incoming potentials, both in space (many dendrites) and in time (signals arriving close together).
4. **Axon hillock and axon:** if the summed potential exceeds the threshold (about −55 mV against a −70 mV resting potential), the neuron fires an all-or-none spike that travels down the axon to other neurons. The myelin sheath speeds the spike up.
5. **Axon terminals:** release neurotransmitters into the next synapses, so this neuron's output becomes the input of many others.

### 5. How a biological neuron fires (steps)
1. Signals arrive at the dendrites from other neurons.
2. Each synapse scales its signal: a strong synapse passes more, an inhibitory synapse pushes the potential down.
3. The soma adds all the potentials.
4. If the sum crosses the threshold at the axon hillock, a spike fires; otherwise nothing is sent (**all-or-none**).
5. The spike travels down the axon and becomes input to the next neurons.

### 6. Diagram 2: artificial neuron
> [!example] Draw this
~~~
   x₁ ──w₁──┐
   x₂ ──w₂──┤      ┌──────────────────┐     ┌──────┐
    ⋮        ├────►│ y_in = b + Σxᵢwᵢ │────►│ f(·) │────► y
   xₙ ──wₙ──┘      └──────────────────┘     └──────┘
   1 ──b────┘         summing junction       activation (threshold)
~~~
Each step of section 5 becomes one block: inputs → weights → Σ → f → y.

### 7. Mapping table

| Biological | Artificial | Role |
|---|---|---|
| Dendrite | Input xᵢ | Brings a signal in |
| Synaptic strength | Weight wᵢ | Scales the signal; + excitatory, − inhibitory |
| Soma | Summing junction Σ | Adds the weighted inputs |
| Firing threshold | Threshold θ / bias b | Level the sum must cross |
| Axon hillock firing | Activation function f | Decides the output |
| Axon | Output y | Sends the result on |
| Learning (synaptic change) | Weight update | Stores knowledge |

### 8. Role of synaptic weights
Weights hold the network's knowledge: a large positive weight means that input strongly pushes the neuron to fire, a negative weight means it suppresses firing, and a zero weight means no connection. Training only changes weights, exactly as experience changes synapses.

| Weight value | Biological meaning | Effect on y_in |
|---|---|---|
| Large positive | Strong excitatory synapse | Input pushes the neuron strongly towards firing |
| Small positive | Weak excitatory synapse | Small push |
| Zero | No synapse | Input is ignored |
| Negative | Inhibitory synapse | Input pulls the neuron away from firing |

### 9. Role of threshold/bias
The threshold θ is the level y_in must reach to fire. Writing b = −θ turns "Σxᵢwᵢ ≥ θ" into "b + Σxᵢwᵢ ≥ 0", so the bias is a weight on a constant input 1 that can be learned like any other weight. Geometrically, the weights set the **orientation** of the decision line and the bias **shifts** it away from the origin. Example: with w = (1, 1), b = −1.5 gives AND and b = −0.5 gives OR.

| x₁ | x₂ | b = −1.5 → AND | b = −0.5 → OR |
|---|---|---|---|
| 0 | 0 | −1.5 → 0 | −0.5 → 0 |
| 0 | 1 | −0.5 → 0 | 0.5 → 1 |
| 1 | 0 | −0.5 → 0 | 0.5 → 1 |
| 1 | 1 | 0.5 → 1 | 1.5 → 1 |

(Output 1 if b + w₁x₁ + w₂x₂ ≥ 0.) Same weights, different bias, different function: a more negative bias makes the neuron **harder to excite**, exactly like a higher biological threshold.

### 10. Worked trace: one neuron through the biological steps
Data: x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35.

| Biological step | Artificial step | Calculation | Value |
|---|---|---|---|
| Signal at synapse 1 | x₁w₁ | 0.8 × 0.1 | 0.08 |
| Signal at synapse 2 | x₂w₂ | 0.6 × 0.3 | 0.18 |
| Signal at synapse 3 (inhibitory) | x₃w₃ | 0.4 × (−0.2) | −0.08 |
| Soma sums, threshold shift | b + Σxᵢwᵢ | 0.35 + 0.18 | **y_in = 0.53** |
| All-or-none spike | Binary step, threshold 0 | 0.53 ≥ 0 | **y = 1** |
| Firing rate | Binary sigmoid | 1 / (1 + e^(−0.53)) | **y = 0.6295** |

The inhibitory input reduced the total, just as an inhibitory synapse would.

### 11. Comparison: biological vs artificial neuron

| Criterion | Biological neuron | Artificial neuron |
|---|---|---|
| Speed | About 1 ms per operation | About 1 ns per operation |
| Signal | Spike trains (timing matters) | Real numbers |
| Size of network | ~10¹¹ neurons, ~10¹⁵ synapses | Far fewer, simpler units |
| Learning | Local, continuous, lifelong | Usually a separate training phase |
| Fault tolerance | Very high | Moderate |
| Energy | ~20 W for the whole brain | Much more for comparable tasks |

**Advantages and limitations of the model.**

| Advantages | Limitations |
|---|---|
| Simple: one formula y = f(b + Σxᵢwᵢ) | Far simpler than a real neuron |
| Keeps learning, parallelism and fault tolerance | Ignores spike timing, delays and the refractory period |
| Weights and bias are easy to train | One number per synapse instead of many neurotransmitters |

### 12. Conclusion
The artificial neuron keeps the brain's essential computation, weighted summation followed by thresholding, and drops the chemistry, which is why it is simple to compute yet powerful when many are connected. Weights store the knowledge and the bias sets how easily the neuron fires.

---

## Q2(b) Activation functions and their properties (7 marks)

> [!question] Q2(b) · 7 marks · CO2 (exact wording from the paper)
> Describe various activation functions used in neural networks: Identity, Binary Step, Bipolar Step, Sigmoidal, Hyperbolic Tangent, and ReLU. Discuss the mathematical properties, continuity, and differentiability essential for gradient-based training.

*Page plan: Page 1: introduction, definition, why needed, Diagram 1 (where f sits), types table · Page 2: Diagram 2 (graphs), each function explained, derivative of the sigmoid · Page 3: properties for gradient training, worked numerical · Page 3½: advantages/limitations, applications, comparison, conclusion.*

### 1. Introduction
An activation function f converts the net input y_in into the neuron's output. Its shape decides what the network can represent and whether it can be trained by gradient descent, which needs **continuity** and a usable **derivative**.

### 2. Definition
> [!note] Definition
> An **activation (transfer) function** is the function f applied to the net input of a neuron, **y = f(y_in)**, y_in = b + Σxᵢwᵢ, that decides the neuron's output. It plays the role of the biological neuron's firing decision.

### 3. Why activation functions are needed
- To produce a **decision** (fire / don't fire) from a sum.
- To keep outputs in a **fixed range** (0 to 1, −1 to 1).
- To add **non-linearity**: without it, stacked layers collapse into one linear map (Q3b).
- To allow **learning by gradient descent**, when f is smooth.

### 4. Diagram 1: where the activation sits
> [!example] Draw this
~~~
  x₁ ──w₁──┐
  x₂ ──w₂──┼──► [ Σ + b ] ──► y_in ──► [ f ] ──► y
  1  ──b───┘    summing               activation
~~~

### 5. Types of activation functions

| Function | Formula | Range | Continuous? | Differentiable? | Derivative |
|---|---|---|---|---|---|
| **Identity (linear)** | f(x) = x | (−∞, ∞) | Yes | Yes | 1 |
| **Binary step** | 1 if x ≥ θ, else 0 | {0, 1} | No (jump at θ) | No (0 elsewhere, undefined at θ) | 0 |
| **Bipolar step** | +1 if x ≥ θ, else −1 | {−1, +1} | No | No | 0 |
| **Binary sigmoid** | 1/(1 + e^(−λx)) | (0, 1) | Yes | Yes | λ f(1 − f), max 0.25 (λ = 1) |
| **Bipolar sigmoid** | (1 − e^(−λx))/(1 + e^(−λx)) | (−1, 1) | Yes | Yes | (λ/2)(1 + f)(1 − f) |
| **Hyperbolic tangent** | (eˣ − e⁻ˣ)/(eˣ + e⁻ˣ) | (−1, 1) | Yes | Yes | 1 − f², max 1 |
| **ReLU** | max(0, x) | [0, ∞) | Yes | Everywhere except x = 0 | 1 if x > 0, 0 if x < 0 |

### 6. Diagram 2: graphs
> [!example] Draw this (six small graphs in a row)
~~~
 Identity      Binary step     Bipolar step    Sigmoid          tanh            ReLU
    /          1 ┤  ┌────      1 ┤  ┌────      1┤    ___       1┤    ___           /
   /             │  │            │  │           │  /           0┼───/───         /
  /            0 ┤──┘         -1 ┤──┘          0┤_/           -1┤__/         ___/
~~~

### 7. Each function in two lines
1. **Identity:** output equals input. Used in the input layer, Adaline training and regression outputs; adds no non-linearity.
2. **Binary step:** all-or-none firing with 0/1 output. Used in the M-P neuron and perceptron; cannot be used with backpropagation.
3. **Bipolar step:** the same with −1/+1 output. Used in the Hebb net, perceptron and Adaline testing.
4. **Binary sigmoid:** smooth S-curve in (0, 1); λ sets its steepness. Its output can be read as a probability; used in backprop output layers.
5. **Bipolar sigmoid and tanh:** smooth S-curves in (−1, 1), zero-centred. tanh(x) equals the bipolar sigmoid with λ = 2. Used in hidden layers.
6. **ReLU:** passes positive values unchanged and cuts negatives to 0. The default in deep networks.

**Derivative of the binary sigmoid (write the steps).** f(x) = (1 + e^(−λx))⁻¹, so f′(x) = λe^(−λx)/(1 + e^(−λx))² = λ · [1/(1 + e^(−λx))] · [e^(−λx)/(1 + e^(−λx))] = **λ f(x)[1 − f(x)]**. The slope is computed from the output already found, with no new exponentials.

### 8. Properties that matter for gradient-based training
- **Differentiability:** backpropagation computes ∂E/∂w through f′. Step functions have zero derivative almost everywhere (and none at the jump), so no gradient flows: they work for perceptron/MP models but not for backprop.
- **Continuity:** a small change in weights should give a small change in output; steps break this.
- **Non-linearity:** without it, stacked layers collapse into one linear map (Q3b).
- **Derivative from the output:** for sigmoids f′ is computed from f itself (f(1 − f)), which makes backprop cheap.
- **Saturation:** sigmoid and tanh flatten for large |x|, so f′ → 0 (vanishing gradient). tanh is zero-centred, which trains faster than the binary sigmoid. Because the sigmoid's slope is at most 0.25, an error signal passing back through 5 sigmoid layers is scaled by at most 0.25⁵ ≈ 0.00098.
- **ReLU:** cheap, no saturation for x > 0 (gradient 1), so deep networks train well; drawback: "dying ReLU" (units stuck at 0 for x < 0). At x = 0 a sub-gradient (0 or 1) is used.

### 9. Worked numerical
Given x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35, λ = 1, θ = 0.
**Step 1 (net input):** y_in = 0.35 + 0.8(0.1) + 0.6(0.3) + 0.4(−0.2) = 0.35 + 0.08 + 0.18 − 0.08 = **0.53**.
**Step 2 (outputs and slopes):**

| Function | Calculation | Output | Slope at 0.53 |
|---|---|---|---|
| Binary step (θ = 0) | 0.53 ≥ 0 | 1 | 0 (no gradient) |
| Binary sigmoid | 1/(1 + 0.5886) | 0.6295 | f(1 − f) = 0.2332 |
| Bipolar sigmoid | (1 − 0.5886)/(1 + 0.5886) | 0.2590 | ½(1 + f)(1 − f) = 0.4665 |
| tanh | (1.6989 − 0.5886)/(1.6989 + 0.5886) | 0.4854 | 1 − f² = 0.7644 |
| ReLU | max(0, 0.53) | 0.53 | 1 |

**Verification:** bipolar sigmoid = 2 × 0.6295 − 1 = 0.2590 ✓. The step function gives a clear decision but a zero slope, so it cannot tell a learning rule which way to move the weights; every smooth function can.

### 10. Advantages and limitations

| Function | Advantages | Limitations |
|---|---|---|
| Identity | Simple; derivative 1 | No non-linearity; unbounded |
| Step | Clear yes/no decision; models firing | Not differentiable → no backprop |
| Binary sigmoid | Smooth, bounded, cheap derivative | Saturates; not zero-centred |
| Bipolar sigmoid / tanh | Smooth, zero-centred | Also saturates in deep nets |
| ReLU | Cheap; gradient 1 for x > 0 | "Dying ReLU" for x < 0; unbounded |

### 11. Applications
Binary step: M-P logic gates and perceptron classifiers · bipolar step: Hebb net, Adaline output · identity: regression output (e.g., predicting temperature) · binary sigmoid: probability outputs (e.g., fraud probability) · tanh: hidden layers of backprop networks · ReLU: hidden layers of deep CNNs.

### 12. Comparison: step vs sigmoid vs ReLU

| Basis | Step | Sigmoid / tanh | ReLU |
|---|---|---|---|
| Output | Discrete | Continuous, bounded | Continuous, unbounded above |
| Differentiable | No | Yes | Yes except at 0 |
| Biological meaning | All-or-none firing | Firing rate | Firing rate with no upper limit |
| Learning rule | Perceptron / Hebb | Delta / backprop | Backprop (deep nets) |

### 13. Conclusion
Step functions suit simple threshold models; sigmoid and tanh made backpropagation possible; ReLU made deep networks practical.

---

## Q3(a) Evolution of ANNs and their applications (7 marks)

> [!question] Q3(a) · 7 marks · CO1, CO5 (exact wording from the paper)
> Trace the historical evolution of Artificial Neural Networks from early cybernetic models to modern deep networks. Explain the major industrial, medical, and control applications of ANNs.

*Page plan: Page 1: introduction, definition, Diagram 1 (phases), phases explained · Page 2: timeline table, reasons for decline and revival · Page 3: Diagram 2 (application pipeline), industrial, medical and control applications · Page 3½: advantages/limitations, comparison, conclusion.*

### 1. Introduction
ANNs grew from attempts in the 1940s to model the brain and control systems mathematically (cybernetics), went through a collapse in the 1970s, and returned as today's deep learning. Each phase was driven by a new learning rule, a new limitation, or new computing power.

### 2. Definition
> [!note] Definition
> The **evolution of neural networks** is the historical development of ANNs from the single threshold neuron of McCulloch and Pitts (1943) to today's multilayer, deep networks, through new learning rules (Hebb, perceptron, LMS, backpropagation), new architectures (Hopfield, CNN, LSTM, transformers) and new computing power.

### 3. Diagram 1: phases of evolution
> [!example] Draw this
~~~
 1943-1969 birth ──► 1969-1982 decline ──► 1982-2006 revival ──► 2006+ deep learning
 (MP, Hebb,           (XOR limitation)      (Hopfield, BP,        (GPUs, big data,
  perceptron)                                CNN, LSTM)            AlexNet, transformers)
~~~

### 4. The phases
1. **Birth (1943-1969).** McCulloch and Pitts showed that threshold neurons can compute logic; Hebb gave the first learning idea; Rosenblatt's perceptron learned from examples and came with a convergence theorem; Widrow and Hoff's Adaline used the LMS rule in real adaptive filters.
2. **Decline (1969-1982).** Minsky and Papert proved that single-layer perceptrons cannot solve XOR, and no one yet knew how to train multiple layers, so funding collapsed (the "AI winter"). A few researchers (Kohonen, Grossberg, Anderson) kept working on associative memories and self-organising maps.
3. **Revival (1982-2006).** Hopfield's energy-based network (1982) and backpropagation (1986) showed that multilayer networks could be trained, which solved XOR. LeCun's CNNs read handwritten digits and LSTM handled long sequences.
4. **Deep learning (2006 onwards).** Layer-wise pre-training, GPUs, large datasets and ReLU made very deep networks trainable; AlexNet (2012) won ImageNet, and transformers (2017) power today's language models.

### 5. Timeline

| Year | Milestone | Contribution |
|---|---|---|
| 1943 | McCulloch & Pitts | First mathematical neuron: binary threshold logic unit |
| 1948 | Wiener, *Cybernetics* | Feedback and control in animals and machines |
| 1949 | Hebb | Learning rule: connections strengthen when neurons fire together |
| 1958 | Rosenblatt | Perceptron: first trainable network, convergence theorem |
| 1960 | Widrow & Hoff | Adaline and the LMS (delta) rule; adaptive filters |
| 1969 | Minsky & Papert | Proved single-layer perceptrons can't solve XOR → funding collapse ("AI winter") |
| 1972-82 | Kohonen, Grossberg, Anderson | Associative memories, self-organising maps, ART |
| 1982 | Hopfield | Recurrent energy-based network; revived the field |
| 1986 | Rumelhart, Hinton & Williams | Backpropagation for multilayer networks: solves XOR and beyond |
| 1988 | Kosko | Bidirectional associative memory |
| 1989-98 | LeCun | Convolutional networks (LeNet) for handwritten digits |
| 1997 | Hochreiter & Schmidhuber | LSTM for long sequences |
| 2006 | Hinton | Deep belief nets: layer-wise pre-training of deep networks |
| 2012 | AlexNet (Krizhevsky et al.) | Deep CNN on GPUs wins ImageNet: deep-learning era |
| 2017 onwards | Transformers | Attention-based networks behind modern language models |

### 6. Reasons for decline and revival

| Decline (1969) | Revival (1982 onwards) |
|---|---|
| Single layer cannot solve XOR | Hidden layers + backpropagation solve it |
| No algorithm to train hidden layers | Backpropagation (1986) |
| Slow computers, little data | Faster hardware, GPUs, large datasets |
| Funding moved to symbolic AI | Hopfield and BP results restored interest |

### 7. Diagram 2: how an ANN application works
> [!example] Draw this
~~~
  sensors / images / records ──► pre-processing ──► trained ANN ──► decision / action
  (camera, ECG, vibration)       (scale, filter)    (weights from   (defect? disease?
                                                     past examples)  steering angle)
~~~

### 8. Applications

| Field | Applications |
|---|---|
| **Industrial** | Visual quality inspection on production lines, predictive maintenance from vibration/IoT sensor data, process modelling (chemical plants), load forecasting for power grids |
| **Medical** | Diagnosis from X-ray/MRI/CT images, ECG/EEG classification, cancer cell detection, drug discovery, patient-risk prediction |
| **Control** | Robot arm control, autonomous vehicles (ALVINN 1989 steered a van from camera images), aircraft autopilots, inverted-pendulum balancing, adaptive process control |

- **Industrial (input → output → why ANN).** Camera images of products → "defective / good"; vibration and temperature readings → "failure likely in N days". Why: defects and wear patterns are learned from examples, with no hand-written rules.
- **Medical.** Scans or ECG signals → diagnosis or risk score. Why: the network learns subtle patterns from thousands of labelled cases and tolerates noisy signals.
- **Control.** Sensor readings → motor commands. Why: the network learns the plant's behaviour without its exact equations, and adapts when conditions change.

### 9. Advantages and limitations in applications

| Advantages | Limitations |
|---|---|
| Learns from data; no explicit model needed | Needs large labelled datasets |
| Handles noisy, non-linear signals | Hard to explain (a problem for medical approval) |
| Fast once trained (real-time control) | Training is compute-heavy |
| Can be retrained as conditions change | Errors can be costly in safety-critical control |

### 10. Comparison: early vs modern networks

| Basis | Early (1943-1969) | Modern (2006 onwards) |
|---|---|---|
| Layers | One | Tens to hundreds |
| Learning | Hebb, perceptron, LMS | Backpropagation with ReLU, momentum, adaptive rates |
| Problems solved | Linearly separable only | Images, speech, language |
| Hardware | Early computers, analogue circuits | GPUs, specialised chips |

### 11. Conclusion
The core idea, weighted sum plus threshold (1943), never changed; what changed was learning algorithms (perceptron → backprop), architectures (CNN, LSTM) and computing power. Today ANNs are standard tools in industry, medicine and control.

---

## Q3(b) General model of an artificial neuron; linear vs non-linear activation (7 marks)

> [!question] Q3(b) · 7 marks · CO1, CO2 (exact wording from the paper)
> Explain the general mathematical model of an artificial neuron with summing junction, bias, and transfer function. Analyze the significance of linear vs. non-linear activation functions in multi-layer architectures.

*Page plan: Page 1: introduction, definition, Diagram 1 (general model), components · Page 2: net input and bias, Diagram 2 (bias shifts the line), worked numerical, neuron models table · Page 3: linear vs non-linear in multilayer networks with the collapse proof and example, Diagram 3 · Page 3½: comparison table, advantages/limitations, conclusion.*

### 1. Introduction
Every neural network, from the 1943 M-P neuron to modern deep networks, is built from one repeated unit: the artificial neuron. Its general model has three parts (weighted inputs, a summing junction with bias, and a transfer function), and the choice of transfer function decides what a network of such neurons can learn.

### 2. Definition
> [!note] Definition
> The **general model of an artificial neuron** computes **y = f(b + Σᵢ xᵢwᵢ)**: it multiplies each input by its weight, adds the products and a bias in a summing junction, and passes the result through a transfer (activation) function f.

### 3. Diagram 1: general model
> [!example] Draw this
~~~
   x₀ = 1 ──b──┐
   x₁ ──w₁────┤
   x₂ ──w₂────┼──►  Σ  ──► y_in ──►  f(y_in)  ──► y
    ⋮          │   summing            transfer
   xₙ ──wₙ────┘   junction            function
~~~

### 4. Components
- **Inputs xᵢ:** signals from data or other neurons.
- **Weights wᵢ:** strength and sign of each connection.
- **Summing junction:** y_in = b + Σᵢ xᵢwᵢ (a linear combination).
- **Bias b:** a weight on a constant input of 1; shifts the decision boundary (b = −θ). Without it, the boundary must pass through the origin.
- **Transfer (activation) function f:** converts y_in into output y (step, sigmoid, tanh, ReLU, identity).
- **Output:** y = f(b + Σxᵢwᵢ). The decision boundary of one neuron is the hyperplane b + Σxᵢwᵢ = 0.

### 5. Diagram 2: what the bias does
> [!example] Draw this
~~~
1.5 ┤╲                 A: x₁ + x₂ − 1.5 = 0 (b = −1.5) → AND
    │  ╲      (1,1)       only (1,1) is above A
  1 ┤●   ╲   ●
    │      ╲
0.5 ┤╲       ╲         B: x₁ + x₂ − 0.5 = 0 (b = −0.5) → OR
    │  ╲       ╲          only (0,0) is below B
  0 ┼●───╲───●───╲───── x₁
     0   0.5 1   1.5        same w = (1, 1) → same slope; b moves the line
~~~

### 6. Worked numerical
Given x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35.
- Summing junction: y_in = 0.35 + 0.08 + 0.18 − 0.08 = **0.53**.
- Linear transfer (identity): y = **0.53**.
- Non-linear transfer: binary step (θ = 0) y = **1**; binary sigmoid y = **0.6295**; tanh y = **0.4854**.
The same summing junction gives different outputs depending only on f.

### 7. Neuron models obtained from the general model

| Model | Inputs | Transfer function f | Learning |
|---|---|---|---|
| McCulloch-Pitts (1943) | Binary | Binary step with threshold θ | None (fixed weights) |
| Perceptron (1958) | Binary/bipolar | Step | Perceptron rule |
| Adaline (1960) | Bipolar | Identity in training, step in testing | Delta (LMS) rule |
| Sigmoid neuron (backprop) | Real | Sigmoid / tanh | Generalised delta rule |

### 8. Linear vs non-linear activation in multilayer networks
- **Linear layers collapse.** With f(x) = x, a two-layer network gives y = W₂(W₁x + b₁) + b₂ = (W₂W₁)x + (W₂b₁ + b₂) = W′x + b′, which is **one** linear layer. However many layers you stack, the network can only draw straight-line (hyperplane) boundaries, so it still can't solve XOR.
- *Example:* layer 1: z = 2x + 1; layer 2: y = 3z − 1. Then y = 3(2x + 1) − 1 = **6x + 2**, one linear neuron. Check x = 1: z = 3, y = 8, and 6(1) + 2 = 8 ✓.
- **Non-linearity gives power.** A non-linear f bends each layer's output, so layers compose into curved boundaries. By the **universal approximation theorem**, one hidden layer of non-linear (e.g. sigmoid) units can approximate any continuous function to any accuracy, given enough units.
- **Trainability.** The non-linearity must also be differentiable (sigmoid, tanh, ReLU almost everywhere) for backpropagation.
- **Where linear is still used:** in the output layer for regression (predicting a real number), and in Adaline.

### 9. Diagram 3: boundaries for XOR
> [!example] Draw this
~~~
   ONE line (linear network, any depth)     TWO lines (non-linear hidden layer)
    │                                 │╲
    │                                 │  ╲
  1 ┤●       ○                      1 ┤●   ╲   ○
    │                                 │      ╲
    │╲                                │╲       ╲
    │  ╲                              │  ╲       ╲
  0 ┼○───╲───●───────               0 ┼○───╲───●───╲───
     0   ½   1   x₁                    0   ½   1   x₁
   ● = XOR 1, ○ = XOR 0                   band between x₁ + x₂ = 0.5 and 1.5
   (1,1) ends on the same side as the ●s   holds both ●s; both ○s are outside
~~~

### 10. Properties of the general neuron model
1. **Many inputs, one output:** any number of inputs, combined into one number y_in.
2. **Linear combination first, non-linearity second:** the summing junction is always linear; all non-linearity comes from f.
3. **One neuron = one hyperplane:** a single neuron can only separate classes with the line (plane) b + Σxᵢwᵢ = 0.
4. **Bias gives freedom of position:** without b the line must pass through the origin, and even OR on 0/1 inputs becomes awkward.
5. **Learnable parameters:** weights and bias are the only numbers training changes; f is fixed by the designer.

### 11. Comparison

| Basis | Linear activation | Non-linear activation |
|---|---|---|
| Multilayer effect | Collapses to a single layer | Each layer adds representational power |
| Decision boundary | Straight line / hyperplane | Curved, any shape |
| XOR | Cannot | Can (with one hidden layer) |
| Use | Regression output, Adaline | Hidden layers, classification |

**Advantages and limitations.**

| | Advantages | Limitations |
|---|---|---|
| Linear | Simple, derivative 1, no saturation | No extra power from depth; unbounded |
| Non-linear | Any boundary; universal approximation | Saturation (sigmoid/tanh), more computation, local minima |

### 12. Conclusion
The summing junction and bias decide *where* the boundary is; the non-linear transfer function decides *what shapes* a network of neurons can form. That is why hidden layers always use a non-linear activation.

---
Previous: [[PU 2026-11-21 Q1 Short Answers]] · Next: [[PU 2026-11-21 Section B (Unit II)]] · [[NN - Home]]
