---
type: "paper-solution"
subject: "Neural Networks"
paper_date: 2026-11-21
section: "C (Unit III)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
  - "past-paper"
---

# PU 2026-11-21 · Section C (Unit III): Backpropagation, learning rules, CNN and RNN

[[NN Pre-University 2026-11-21 Solutions]] · [[NN - Home]]

> [!info] How to use this section
> - **Choice:** attempt **either Q6 or Q7** (14 marks). Q6 = 6(a) 8 marks + 6(b) 6 marks. Q7 = 7(a) 7 marks + 7(b) 7 marks.
> - **Notation:** the paper writes **η = learning rate, α = momentum**; the topic notes follow the professor (**α = learning rate, η = momentum**). Write one line at the top of your answer saying which letters you use.
- Q6(a), Q6(b) and Q7(a) now point to the one place each answer is written in the topic notes. Q7(b) (CNN, RNN) is outside the professor's notes and stays here in full.
> - Question wording is exact, copied from the paper photo. Every number below was computed and checked in Python.
> - Length guide: 8 marks ≈ 3.5-4 pages, 7 marks ≈ 3-3.5 pages, 6 marks ≈ 3 pages.

---

## Q6(a) Derivation of the backpropagation weight-update equations (8 marks)

> [!question] Q6(a) · 8 marks · CO3, CO5 (exact wording from the paper)
> Derive the weight update equations for the Backpropagation (BP) Learning Algorithm in a Multi-Layer Feedforward Network with one hidden layer using the generalized Delta rule and gradient descent on Mean Squared Error (MSE).

> [!success] Write it from
> [[NN-U3-07 Backpropagation Network Architecture and Algorithm]] Part 3 "PU Q6(a)": network diagram (§4), terminology (§6), the generalised-delta derivation (§10) written chain-step by chain-step, the sigmoid derivative, and the δ table of the worked 2-2-1 example (§11) as the check.

---

## Q6(b) BPN configuration, data flow, η, α, local minima and vanishing gradients (6 marks)

> [!question] Q6(b) · 6 marks · CO3 (exact wording from the paper)
> Explain the architectural configuration and data flow of a standard Backpropagation Network (BPN). Discuss the role of learning rate (η), momentum factor (α), and strategies to overcome local minima and vanishing gradient issues.

> [!success] Write it from
> Configuration and data flow: [[NN-U3-07 Backpropagation Network Architecture and Algorithm]] §3, §4, §9. Learning rate, momentum, local minima: [[NN-U3-08 Backpropagation Learning Factors and Testing]] Part 3 "PU Q6(b)". Vanishing gradient (not in the professor's notes): [[NN-U3-09 Vanishing Gradient and ReLU]] (Extras). Say once: "here η = learning rate, α = momentum, as in the paper".

---

## Q7(a) Comparison of learning rules (7 marks)

> [!question] Q7(a) · 7 marks · CO3 (exact wording from the paper)
> Compare and contrast different learning rules in neural networks: Hebbian Learning, Perceptron Learning, Correlation Learning, Delta Learning, and Competitive Learning (Winner-Take-All) with their mathematical weight update formulations and supervisory paradigms.

> [!success] Write it from
> [[NN-U3-01 Learning and Types of Learning]] Part 3 "PU Q7(a)" (the all-rules table with formulas and supervisory paradigms, plus the one-step comparison on the same data). Competitive formula: [[NN-U3-06 Competitive Learning Rule]] §4.

---

## Q7(b) CNN and RNN: workflow and principles (7 marks)

> [!question] Q7(b) · 7 marks · CO4 (exact wording from the paper)
> Explain the operational workflow and architectural principles of Deep Convolutional Neural Networks (CNN) and Recurrent Neural Networks (RNN). How do CNNs handle spatial feature extraction and RNNs process temporal sequences?

**Page plan:** Page 1: introduction, definitions, Diagram 1 (CNN) · Page 2: CNN workflow, how it handles spatial features, convolution example · Page 3: Diagram 2 (RNN), RNN workflow, how it handles temporal sequences, memory example · Page 4 (half): comparison table, advantages/limitations, conclusion.

### 1. Introduction
Plain fully connected networks ignore the structure in data: they treat a pixel in one corner the same as its neighbour, and a word at the start of a sentence the same as one at the end. A **CNN** exploits **spatial** structure (neighbouring pixels are related); an **RNN** exploits **temporal** structure (the order of a sequence matters). Both are trained by backpropagation.

### 2. Definitions

> [!note] Definitions
> A **Convolutional Neural Network (CNN)** is a feedforward network in which some layers compute **convolutions**: small learnable filters slide over the input and the same filter weights are used at every position, producing feature maps; pooling and fully connected layers follow.
> A **Recurrent Neural Network (RNN)** is a network with a **feedback loop**: it processes a sequence one element at a time and keeps a **hidden state** hₜ that depends on the current input and the previous state, so it remembers what came before.

### 3. CNN: architecture and workflow
> [!example] Draw this: Diagram 1
~~~
 image ─► [CONV + ReLU] ─► [POOL] ─► [CONV + ReLU] ─► [POOL] ─► flatten ─► [FULLY CONNECTED] ─► softmax ─► class
  28×28     feature maps     downsample   deeper features                                       ("7")
            26×26 (3×3)      13×13 (2×2)
~~~
**Workflow:**
1. **Convolution layer:** small learnable filters (kernels, e.g. 3×3) slide over the image; each position computes a weighted sum of a local patch, producing a **feature map**. A 3×3 filter on a 28×28 image gives a 26×26 map (28 − 3 + 1).
2. **ReLU** after each convolution adds non-linearity (f(x) = max(0, x)).
3. **Pooling (max/average):** shrinks the feature map (e.g. 2×2 max: 26×26 → 13×13), keeping the strongest responses.
4. **Repeat** conv + pool: early filters detect edges; deeper ones detect shapes and objects.
5. **Flatten + fully connected + softmax:** combine the features into class probabilities.
6. **Training:** backpropagation; the filter weights are learned, not hand-designed.

### 4. How a CNN handles spatial features
- **Local receptive field:** each neuron sees only a small patch, so it learns local patterns (edges, corners).
- **Weight sharing:** the same filter is used at every position, so parameters are few and a feature is detected wherever it appears (**translation invariance**).
- **Pooling:** gives tolerance to small shifts and reduces computation.
- **Hierarchy:** edges → textures → parts → objects, layer by layer.

**Mini example: a vertical-edge filter.** A 6×6 image, left half dark (0), right half bright (1); filter K = [ [−1, 0, 1], [−1, 0, 1], [−1, 0, 1] ] (stride 1, no padding).
One position: the patch over columns 2-4 (counting from 1) has rows [0, 0, 1], so each row gives (−1)(0) + 0(0) + 1(1) = 1, and three rows give **3**.

| Step | Result |
|---|---|
| Feature map (6 − 3 + 1 = 4 × 4), every row | [0, 3, 3, 0] |
| Meaning | 3 where the filter sits on the edge, 0 on flat regions |
| 2×2 max pooling | [ [3, 3], [3, 3] ]: "edge present" survives, map is 4 times smaller |

**Why weight sharing matters:** a fully connected layer from a 28×28 image (784 inputs) to a 26×26 layer (676 units) needs 784 × 676 = **529,984** weights; one 3×3 convolution filter producing the same 26×26 map needs **9 weights + 1 bias**.

### 5. RNN: architecture and workflow
> [!example] Draw this: Diagram 2
~~~
  folded:          unrolled in time:
   ┌──┐             x₁        x₂        x₃
   ▼  │              ▼         ▼         ▼
  [h]─┘    ═►   h₀─►[h₁]─W_hh─►[h₂]─W_hh─►[h₃]
   ▲                 ▼         ▼         ▼
   x                 y₁        y₂        y₃
~~~
**Workflow:**
1. Start with h₀ = 0.
2. At each time step: **hₜ = f(W_xh xₜ + W_hh hₜ₋₁ + b)**, output **yₜ = g(W_hy hₜ)** (f usually tanh).
3. **Shared weights across time:** the same W_xh, W_hh, W_hy at every step, so any sequence length works.
4. **Training: backpropagation through time (BPTT):** unroll the network over the sequence and backpropagate through all time steps.

### 6. How an RNN handles temporal sequences
- It processes one element at a time and **carries context forward** in hₜ, a summary of everything seen so far (e.g. the next word depends on the earlier words).
- **Memory example** (scalar RNN, hₜ = tanh(0.5xₜ + 0.8hₜ₋₁), input 1 at t = 1 and then zeros):

| t | xₜ | hₜ | Meaning |
|---|---|---|---|
| 1 | 1 | tanh(0.5) = 0.4621 | input stored in the state |
| 2 | 0 | tanh(0.8 × 0.4621) = 0.3537 | still remembered with no new input |
| 3 | 0 | 0.2757 | fading |
| 4 | 0 | 0.2170 | fading further |

- **Problem:** the gradient through time is multiplied by W_hh (times f′) at every step. With 0.8 per step, 10 steps give 0.8¹⁰ = 0.107 and 20 steps give 0.0115 (**vanishing**); with 1.2 per step, 10 steps give 6.19 (**exploding**). So plain RNNs forget long-range context.
- **LSTM/GRU** add gates (input, forget, output) and a cell state that control what to keep, solving this.

### 7. Comparison

| Basis | CNN | RNN |
|---|---|---|
| Data | Grid / spatial (images) | Sequential / temporal (text, speech, sensor streams) |
| Key idea | Convolution + weight sharing over space | Recurrence + weight sharing over time |
| Memory | None between inputs | Hidden state carries the past |
| Connections | Feedforward | Feedback loop |
| Training | Backpropagation | Backpropagation through time |
| Applications | Image classification, object detection, medical imaging | Speech recognition, translation, time-series forecasting (e.g. IoT sensor data) |

| Network | Advantages | Limitations |
|---|---|---|
| CNN | Few parameters; shift-tolerant; learns features automatically | Needs much labelled data; fixed-size input; ignores order in time |
| RNN | Any sequence length; remembers context | Vanishing/exploding gradients; slow sequential training |

### 8. Conclusion
CNNs and RNNs are both trained with backpropagation; they add structural assumptions (locality in space, order in time) that let them learn far more efficiently than plain fully connected networks. Use a CNN for images and grids, an RNN (or LSTM/GRU) for sequences.

---
Previous: [[PU 2026-11-21 Section B (Unit II)]] · Next: [[PU 2026-11-21 Section D (Unit IV)]] · Back to [[NN Pre-University 2026-11-21 Solutions]]
