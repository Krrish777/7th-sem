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
priority: "P1 — very high"
past_paper_count: 15
prof_notes: "Unit I pp. 1–18"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# NN Unit I — Quick Revision: Introduction to ANN

> [!info] Source and use
> Built from the professor's Unit I notes (pp. 1–18), in his order and notation. One sheet for the night before; the topic notes have the full answers. Asked in all three papers: T-11771 (2025) Q1(a), Q1(b), Q2(a), Q2(b), Q3(a), Q3(b) · T-11680 Q1(a), Q2, Q3 · Pre-University Q1(a), Q1(b), Q2(a), Q2(b), Q3(a), Q3(b). See [[NN - Exam Analysis and Priorities]].

Back to [[NN - Home]] · Topics: [[NN-U1-01 Need of ANN]] · [[NN-U1-02 Biological Neurons and Memory]] · [[NN-U1-03 Structure and Function of a Single Neuron]] · [[NN-U1-04 Biological Neuron Equivalencies]] · [[NN-U1-05 Models of Artificial Neuron]] · [[NN-U1-06 Activation Functions]] · [[NN-U1-07 Evolution of Neural Networks]] · [[NN-U1-08 Applications of ANN]]

**Syllabus (word for word):** *"Introduction to ANN: Need of Artificial Neural Network, Biological Neurons and Memory, Structure & Function of a single Neuron, Biological neuron equivalencies to artificial neuron model, Evolution of neural network, Application of Artificial Neural Network. Models of Artificial Neuron & activation functions."*

## Unit I as one story (read this first)

Unit I answers four questions, in this order:

```mermaid
flowchart LR
    A["Why build ANNs?<br/>(U1-01 need)"] --> B["What are we copying?<br/>(U1-02 biological neuron,<br/>U1-03 single neuron,<br/>U1-04 equivalences)"]
    B --> C["How is it written as maths?<br/>(U1-05 model y = f(b + Σxw),<br/>U1-06 activation functions)"]
    C --> D["Where did it come from and<br/>what is it used for?<br/>(U1-07 evolution, U1-08 applications)"]
```

| Idea | One line | Applied-AI equivalent |
|---|---|---|
| Neuron | Weighted sum, then a function: y = f(b + Σ xᵢwᵢ) | A dot product + bias + non-linearity |
| Weights | Store the knowledge, like synapse strength | Model parameters |
| Activation | Steps decide; sigmoids are smooth, so they can be trained by gradients | The non-linearity; sigmoid = logistic |
| Architecture | Feed-forward (no loops) or recurrent (loops = state) | MLP vs RNN |
| Evolution | Each model fixed the previous one's limit | (Unit II is the first four rows) |

## Which note answers which question
Every topic note has **Part 1 Understand it**, **Part 2 the long (14-mark) answer** and **Part 3 shorter answers** (which sections make each 7-mark paper question, plus 2-mark answers).

| Paper question | Write from |
|---|---|
| T-11680 Q2 evolution + applications [14] | U1-07 Part 2, then U1-08 Part 2 |
| T-11680 Q3 what is ANN, need, function of a single neuron [14] | U1-01 Part 3 list (+ U1-03) |
| T-11771 Q2(a) need + evolution [7] | U1-01 Part 3 + U1-07 Part 3 |
| T-11771 Q2(b) bio neuron + memory, single neuron, equivalence [7] | U1-02 Part 3 (+ U1-03, U1-04) |
| T-11771 Q3(a) neuron model + activation functions [7] | U1-05 Part 3 + U1-06 Part 3 |
| T-11771 Q3(b) applications, at least five [7] | U1-08 Part 3 |
| PU Q2(a) bio neuron + mapping · Q2(b) activations · Q3(a) evolution + applications · Q3(b) general model | U1-02/U1-04 · U1-06 · U1-07 + U1-08 · U1-05 |

## 1. Neural network and need (prof p1–2, p8)
- **Definition:** a processing device, **algorithm or hardware**, inspired by the design and functioning of **animal brains**. It **learns** (no task algorithm needed) and is **fast** (parallel architecture) → real-time.
- **ANN (p5):** efficient information-processing system resembling a biological network; many highly interconnected processing elements (neurons) working in parallel; each link has a **weight** holding information.
- **Importance (5):** identify complex patterns · learn from data · drive key technologies (NLP, self-driving) · boost efficiency · backbone of AI.
- **Need (10):** non-linear data · learns from examples · rules can't be written · classification/prediction/recognition · image/speech/text · better with more data · generalises · deep learning · real-time decisions · less manual feature extraction.
- **Characteristics (6):** neurally implemented math model · many interconnected neurons · weighted links hold knowledge · inputs arrive via weights · learn, recall, generalise · power from collective behaviour, no single neuron holds specific information.

## 2. Biological neuron and memory (prof p3–4, p7)
~~~
   dendrites ╲│╱ ⊰ synapse
          ┌─────────┐
  nucleus │   (•)   │═════ axon ═════╋─⊰  strands end in synapses
          └─────────┘  soma
~~~
- ~**10¹¹** neurons, ~**10⁴** synapses per neuron, ~**10¹⁵** interconnections.
- **Soma** (nucleus) · **dendrites** (tree-like fibres, receive) · **axon** (single long fibre, carries impulse; ends in strands → **synapses**).
- Firing: chemical transmitter → potential up/down → reaches **threshold** → **action potential** (fixed strength and duration) → **refractory period**.
- **Excitatory** synapse helps firing; **inhibitory** hinders it.
- **Memory:** stored in **synapse strength**; new information added without destroying old (ANN may overwrite). Hebb (1949): repeated joint firing strengthens the synapse. Recall by content; distributed, so fault tolerant.

## 3. Single neuron (prof p5–6)
~~~
   x₁ ─► (X₁) ─w₁─╮
                  ├─► (Y) ─► y        y_in = x₁w₁ + x₂w₂  (Σ xᵢwᵢ)
   x₂ ─► (X₂) ─w₂─╯                   y = f(y_in)
~~~
- X₁, X₂ input neurons; Y output neuron; w₁, w₂ weights. **Activation** = internal state; one signal at a time, sent to many neurons.
- **Weight = slope:** net of y = mx (Figures 2-2, 2-3).

## 4. Biological ↔ artificial (prof p4, p7–8)
- **Table 2-1:** cell → neuron · dendrites → weights/interconnections · soma → net input · axon → output. Add: synapse → weight (±), threshold → θ (bias b = −θ), firing → activation, synaptic change → learning.
- **Brain vs computer (6):**

| Criterion | Brain | Computer / ANN |
|---|---|---|
| Speed | ms | ns (faster) |
| Processing | Massively parallel | Parallel, faster |
| Size, complexity | 10¹¹ neurons, 10¹⁵ links | Set by design, much smaller |
| Storage | Synapse strength; keeps old data | Memory locations; may overwrite |
| Tolerance | Fault tolerant, accepts redundancy | Not naturally fault tolerant |
| Control | No central control; chemical | Control unit; simpler |

## 5. Models and connections (prof p10–13)
- **ANN model = 3 entities:** synaptic interconnections · learning rules · activation functions.
- **5 architectures:** single-layer feed-forward · multilayer feed-forward · single node with own feedback · single-layer recurrent · multilayer recurrent.

![[u1-05-architectures.svg|640]]
- Input layer only **buffers**; hidden layer has **no contact with the outside**; 0 to several hidden layers; fully connected = every output to every next node.
- Feedback to the same layer = **lateral feedback**; **recurrent** = feedback with closed loop; **competitive net / Maxnet**: fixed weights **−ε**.
- General model (papers): **y_in = b + Σ xᵢwᵢ**, **y = f(y_in)**; linear activations in all layers collapse into one layer.

## 6. Activation functions (prof p14–16)

| Function | Formula | Range | Derivative |
|---|---|---|---|
| Identity | f(x) = x | all x | 1 (input layer) |
| Binary step | 1 if x ≥ θ, else 0 | 0, 1 | — (single-layer nets) |
| Bipolar step | 1 if x ≥ θ, else −1 | −1, 1 | — |
| Binary sigmoid | 1/(1 + e^(−λx)) | 0 to 1 | λf(1 − f) |
| Bipolar sigmoid | 2/(1 + e^(−λx)) − 1 | −1 to 1 | (λ/2)(1 + f)(1 − f) |
| tanh | (eˣ − e⁻ˣ)/(eˣ + e⁻ˣ) | −1 to 1 | (1 + h)(1 − h) |
| Ramp | 0 (x < 0), x (0–1), 1 (x > 1) | 0 to 1 | — |

- Non-linear f keeps the response bounded and gives multilayer nets their power; sigmoids are used in BP because f′ comes from f.
- Prof's underlined advice: **binary data → convert to bipolar, use bipolar sigmoid or tanh**. ReLU = max(0, x) only if asked.

## 7. Evolution (prof p9)

![[u1-07-timeline.svg|720]]

| Year | Network | Designer |
|---|---|---|
| 1943 | M–P neuron (threshold) | McCulloch, Pitts |
| 1949 | Hebb network | Hebb |
| 1958–62, 1988 | Perceptron (adjustable weights) | Rosenblatt, Block, Minsky–Papert |
| 1960 | Adaline (MSE) | Widrow, Hoff |
| 1972 | Kohonen SOM (winner-take-all) | Kohonen |
| 1982–87 | Hopfield (fixed weights, associative memory) | Hopfield, Tank |
| 1986 | Back-propagation | Rumelhart, Hinton, Williams |
| 1988 | Counter-propagation | Grossberg |
| 1987–90 | ART (binary and analog, any order) | Carpenter, Grossberg |
| 1988 | RBF (Gaussian) | Broomhead, Lowe |
| 1988 | Neocognitron (character recognition) | Fukushima |

## 8. Applications (prof p17–18, 20 areas)
Air traffic control · animal behaviour · appraisal/valuation · betting · criminal sentencing · complex physical/chemical processes · data mining · direct mail · echo patterns (sonar, radar, seismic) · econometric modelling · employee hiring · expert consultants · fraud detection · handwriting (OCR: grid squares as inputs) · lake water levels · machinery control · medical diagnosis · medical research · music composition · photos and fingerprints. For each one you write: **input → output**.

---
Next unit: [[NN-U2 - Quick Revision]] · Home: [[NN - Home]]
