---
type: "topic"
subject: "Neural Networks"
unit: 1
syllabus_topics:
  - "Models of Artificial Neuron & activation functions"
priority: "P2 — asked in one GU paper"
past_paper_count: 2
prof_notes: "Unit I pp. 10–13 (models, connections); p. 6 (Figure 2-5)"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 1 · Topic 5: Models of Artificial Neuron

> [!warning] P2. Asked in two papers
> **T-11771 (2025) Q3(a) [7]:** artificial neuron model with mathematical representation (+ activation functions). **Pre-University Q3(b) [7]:** general model with summing junction, bias, transfer function; linear vs non-linear activation in multilayer networks.
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U1 - Quick Revision]]

**Builds on:** [[NN-U1-03 Structure and Function of a Single Neuron]] (net input and output). **Pairs with:** [[NN-U1-06 Activation Functions]] (the "f" in the model). **Leads to:** every network in Units II–IV is one of the architectures below.

---

## Part 1 · Understand it first

### The problem
One neuron computes y = f(net input). To describe a whole **network**, the professor says you must state **three things**: how the neurons are **wired**, how the weights are **learned**, and which **activation function** each neuron uses. Change any one of these and you have a different model.

> [!tip] In terms you already know
> | Professor's entity | What it is when you build a model |
> |---|---|
> | Synaptic interconnections | The architecture: layers and how they connect |
> | Training / learning rule | Loss + optimiser (Hebb, perceptron rule, delta rule, back-prop) |
> | Activation function | The non-linearity (step, sigmoid, tanh, ReLU) |

### The general neuron in one line
**y = f(b + Σ xᵢwᵢ)**: weigh each input, add them up together with a bias, pass the sum through f.

![[u1-05-general-model.svg|620]]

- The **bias b** is the intercept. The neuron "fires" when Σ xᵢwᵢ ≥ −b, so a bias is just a threshold moved to the other side (θ = −b). Writing it as a weight on a constant input 1 lets the learning rule train it like any other weight.
- **Tiny example:** x = (1, 0.5), w = (0.4, 0.6), b = −0.3 → y_in = 0.4 + 0.3 − 0.3 = **0.4**. With a binary sigmoid, y = 1/(1 + e^(−0.4)) = **0.599**.

### Architectures: only two questions matter
1. **Do signals only go forward?** Then it is **feed-forward** (in graph terms, no cycles), like an MLP.
2. **Does any output come back as an input?** Then it is a **feedback** network. Back to the **same** layer is **lateral** feedback. A feedback network with a **closed loop** is **recurrent**: it has a state that evolves over time, like an RNN or the Hopfield and BAM memories of Unit IV.

![[u1-05-architectures.svg|820]]

The **competitive net (Maxnet)** is a hard winner-take-all: every node inhibits every other with a fixed weight −ε until only the biggest stays on. It is an iterative, neural version of argmax.

### Why non-linear activations are not optional
If every layer were linear, two layers would compute W₂(W₁x) = (W₂W₁)x, which is just **one** linear layer. Stacking layers would add nothing, and the network could still only draw straight-line boundaries (no XOR). A non-linear f between layers is what lets depth add power.

![[u2-01-separability.svg|560]]

---

## Part 2 · The 14-mark answer

> [!question] Typical 14-mark form (T-11771 Q3(a) neuron half + PU Q3(b), expanded)
> Explain the artificial neuron model with its mathematical representation, the models (architectures) of ANN, and the significance of linear vs non-linear activation in multilayer networks.

*Page plan (about 6 pages, 5 diagrams):* p1 §1–3 · p2 §4–5 · p3 §6–7 (first figures) · p4 §7 (rest) + §8 · p5 §9–10 · p6 §11–12.

### 1. Introduction
An artificial neuron is the basic processing element of an ANN. It imitates a biological neuron: it receives signals, weighs them, adds them and produces an output. A complete ANN model is fixed by how such neurons are connected, how their weights are learned and which activation function they use.

### 2. Definition: the three basic entities
> [!note] Definition
> The models of ANN are specified by **three basic entities**: (1) the model's **synaptic interconnections**; (2) the **training or learning rules** adopted for updating and adjusting the connection weights; (3) their **activation functions**.

Learning rules are Unit III ([[NN-U3-01 Learning and Types of Learning]]); activation functions are [[NN-U1-06 Activation Functions]].

### 3. General model of an artificial neuron ✏️ Diagram 1
Draw the general model (Part 1): bias input 1 with weight b, inputs x₁ … xₙ with weights w₁ … wₙ → summing junction Σ → y_in → transfer function f → output y.

### 4. Components
- **Inputs x₁ … xₙ:** signals from the input neurons or the previous layer.
- **Weights w₁ … wₙ:** the strength of each connection; like synapses they store the network's knowledge (positive = excitatory, negative = inhibitory).
- **Bias b:** a weight on a constant input of 1; it shifts the firing point (equivalent to a threshold θ = −b).
- **Summing junction (integration function):** adds the weighted inputs and the bias to give the net input y_in.
- **Transfer (activation) function f:** turns y_in into the output y, e.g. a step, sigmoid or tanh.
- **Output y:** sent to other neurons.

### 5. Mathematical representation
- **Net input:** y_in = b + Σᵢ₌₁ⁿ xᵢwᵢ. (The professor's two-input form without bias, Figure 2-5: y_in = x₁w₁ + x₂w₂.)
- **Output:** y = f(y_in).
- With a binary step and threshold θ: y = 1 if y_in ≥ θ, else 0.
- The weight acts as the slope of a straight line (y = mx), so learning means adjusting slopes.
- **Worked example:** x = (1, 0.5), w = (0.4, 0.6), b = −0.3: y_in = 0.4 + 0.3 − 0.3 = 0.4; binary sigmoid output y = 1/(1 + e^(−0.4)) = 0.599; binary step with θ = 0 gives y = 1.

### 6. Connections and layers
- Neurons are arranged in **layers**. Each processing element is connected **through weights** to other processing elements or to itself; delay-lead and lag-free connections are allowed.
- The **arrangement of processing elements and the geometry of their interconnections** are essential: where each connection starts and ends, and what each element does.
- **Network architecture** = the arrangement of neurons into layers and the connection pattern within and between layers. A **layer** is a stage linking input to output; nets are basically **single-layer or multilayer**.

### 7. The five basic architectures (+ competitive net) ✏️ Diagrams 2–3
Draw the six-panel figure from Part 1, or at least (a), (b) and (d).
1. **Single-layer feed-forward (Fig 2-6):** input layer connected directly to the output layer with weights wᵢⱼ; every Xᵢ joins every Yⱼ; no hidden layer.
2. **Multilayer feed-forward (Fig 2-7):** input layer → one or more hidden layers → output layer. The input layer only **buffers** the input; hidden layers are internal, with **no direct contact with the outside**; there may be zero to several hidden layers. More hidden layers give more complexity but possibly a more efficient response. **Fully connected**: every output of one layer goes to every node of the next.
3. **Single node with its own feedback (Fig 2-8A):** the output of a neuron returns to its own input; the simplest recurrent net.
4. **Single-layer recurrent (Fig 2-9):** outputs of the layer are fed back to the same layer: to the node itself, to other nodes, or both.
5. **Multilayer recurrent (Fig 2-10):** outputs are fed back to a **preceding** layer (e.g. output → hidden).
6. **Competitive net, Maxnet (Fig 2-8B):** lateral connections with **fixed weights −ε** between every pair of nodes; nodes inhibit each other until only the largest stays active.

### 8. Feed-forward vs feedback

| Basis | Feed-forward | Feedback / recurrent |
|---|---|---|
| Definition | No output goes to a node in the same or a preceding layer | Outputs directed back as inputs to the same or a preceding layer |
| Loop | None | Closed loop (recurrent) |
| Lateral feedback | No | Possible (same layer) |
| Behaviour | Output depends on the current input only | Output also depends on the network's previous state |
| Examples | Perceptron, Adaline, back-propagation network | Maxnet, Hopfield, BAM (Unit IV) |

### 9. Linear vs non-linear activation in multilayer networks

| Basis | Linear activation | Non-linear activation |
|---|---|---|
| Formula | f(x) = x (identity) | Sigmoid, tanh, step, ramp |
| Several layers | Collapse into one: W₂(W₁x) = (W₂W₁)x | Each layer adds new power |
| Decision boundary | Straight line only | Curved or combined boundaries (XOR with a hidden layer) |
| Output range | Unbounded | Bounded (0 to 1, −1 to +1) |
| Use | Input layer | Hidden and output layers |

**Professor's point:** if a signal passes through a multilayer network with **linear** activations, the output is the **same as a single-layer network** would give; so non-linear functions are used. They also keep the response **bounded**.

### 10. Why non-linearity matters, shown on XOR ✏️ Diagram 4
Draw the AND / OR / XOR squares: one straight line separates AND and OR but not XOR. A linear multilayer net is still one line; a hidden layer with non-linear units gives two lines and solves XOR (see [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]]).

### 11. Properties of the neuron model
1. Simple: one weighted sum and one function.
2. The same model gives different neurons by changing f: step → M–P / perceptron; linear → Adaline; sigmoid → back-propagation unit.
3. Knowledge is stored in the weights and bias.
4. Neurons combine into any architecture of §7.

### 12. Conclusion
An artificial neuron computes y_in = b + Σ xᵢwᵢ at a summing junction and outputs y = f(y_in) through a transfer function. An ANN model is fixed by three entities (interconnections, learning rule, activation function). Its neurons can be wired as single- or multilayer feed-forward nets, single-node, single-layer or multilayer recurrent nets, or competitive nets. Non-linear activations are essential: without them a multilayer network is no more powerful than a single layer.

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · T-11771 Q3(a): neuron model with mathematical representation + activation functions
Neuron half (1½ pages): §2, §3 diagram, §4, §5. Then the activation half from [[NN-U1-06 Activation Functions]] Part 3.

### 7 marks · PU Q3(b): general model with summing junction, bias, transfer function; linear vs non-linear
§1, §3 diagram, §4, §5 (with the worked example), §9 table, §10 figure, §12.

### 2 marks · Likely: What are the three basic entities that specify an ANN model?
An ANN model is specified by (1) its **synaptic interconnections** (how neurons are arranged in layers and connected: single/multilayer, feed-forward/recurrent), (2) its **training or learning rules** (how the weights are updated: Hebb, perceptron, delta …) and (3) its **activation functions** (how net input becomes output: step, sigmoid, tanh …). Two networks with the same connections but different rules or activation functions behave differently, so all three must be stated. *Write: ANN model = connections + learning rule + activation function.*

### 2 marks · Likely: What is a competitive net (Maxnet)? What is lateral feedback?
**Lateral feedback:** outputs of processing elements are fed back as inputs to elements **in the same layer**. **Recurrent networks** are feedback networks with a closed loop. A **competitive net (Maxnet)** is a layer in which every node is joined to every other node by a **fixed inhibitory weight −ε** (each node also has a self-connection). The nodes suppress each other until only the node with the largest input stays active (winner takes all). *Draw panel (f) of the architectures figure.*

> [!tip] Remember
> - ANN model = 3 entities: interconnections · learning rules · activation functions.
> - y_in = b + Σ xᵢwᵢ, y = f(y_in); bias = weight on input 1 (θ = −b).
> - 5 architectures: single-layer FF · multilayer FF · single node own feedback · single-layer recurrent · multilayer recurrent (+ Maxnet, −ε).
> - Input layer only buffers; hidden layer has no outside contact; feedback to the same layer = lateral.
> - Linear layers collapse into one (W₂W₁x), so use non-linear f.

---
Previous: [[NN-U1-04 Biological Neuron Equivalencies]] · Next: [[NN-U1-06 Activation Functions]] · [[NN-U1 - Quick Revision]]
