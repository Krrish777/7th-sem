---
type: "paper-solution"
subject: "Neural Networks"
paper_code: "T-11680"
section: "Units I-II (Q2-Q5)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
  - "past-paper"
  - "gu-paper"
---

# GU T-11680 · Units I-II (Q2-Q5)

[[GU T-11680 Solutions]] · [[NN - Home]]

**How to use this file.** Attempt **one question from each unit**: Unit I = Q2 or Q3, Unit II = Q4 or Q5. Each is a **whole 14-mark question**, built to fill **7 to 8 pages** (about 1,700-2,000 words, at least 4 labelled diagrams and 4 tables). Where the question has two or three parts ("Also explain…"), each part has its own heading and the space is split in proportion. **Recommended:** Q4 in Unit II (fixed truth tables, full marks possible); in Unit I, Q3 if you know the neuron well, Q2 if you remember the timeline. All numbers come from the topic notes and were re-checked in Python.

---

## Q2 Evolution of neural networks and applications of ANN (14 marks)

> [!question] Q2 · Unit I · 14 marks (exact wording from the paper)
> Explain in detail Evolution of neural network. Also explain application of Artificial Neural Network.

> [!success] The full answer lives in two topic notes
> **Part A (3½–4 pages):** [[NN-U1-07 Evolution of Neural Networks#Part 2 · The long answer (first half of T-11680 Q2)|U1-07 Part 2, §1–§8]]: timeline, the professor's 11-row table, milestones, phases, decline vs revival, after 1988.
> **Part B (3 pages):** [[NN-U1-08 Applications of ANN#Part 2 · The long answer (second half of T-11680 Q2; T-11771 Q3(b) expanded)|U1-08 Part 2, §1–§9]]: domain tree, 20 areas, eight applications explained, OCR figure, IoT table, why ANNs fit, advantages/limitations.
> **Closing line:** the same learning, generalisation and noise tolerance that drove the evolution explain the applications.

---

## Q3 What is ANN? Need of ANN. Function of a single neuron (14 marks)

> [!question] Q3 · Unit I · 14 marks (exact wording from the paper)
> What is ANN? Why need of Artificial Neural Network? Also explain function of a single Neuron.

> [!success] The full answer lives in the topic notes
> Follow the plan in **[[NN-U1-01 Need of ANN]] Part 3 "T-11680 Q3"**: what is ANN (U1-01 §1–§4, ≈1½ pages) → need (U1-01 §5, §6, §9, ≈2 pages) → function of a single neuron ([[NN-U1-03 Structure and Function of a Single Neuron]] Part 2 §3–§6 and §8, ≈2½ pages) → one combined conclusion.

---

## Q4 McCulloch-Pitts (MCP) model: architecture and AND, OR, XOR (14 marks)

> [!question] Q4 · Unit II · 14 marks (exact wording from the paper)
> Explain the McCulloch and Pitts (MCP) model of the artificial neuron in detail. Discuss its architecture and solution of AND, OR, XOR function using MCP model.

> [!success] The full answer lives in one place
> Write **[[NN-U2-01 McCulloch-Pitts Model and Logic Gates#Part 2 · The 14-mark answer|U2-01 Part 2, §1–§14]]** (about 6 pages, 6 diagrams). It is built for exactly this question. Read Part 1 of that note first if the XOR part feels unclear.
>
> **Check your final numbers:** AND w = (1, 1), θ = 2 · OR w = (1, 1), θ = 1 · ANDNOT w = (1, −1), θ = 1 · XOR: Z₁ (1, −1; θ = 1), Z₂ (−1, 1; θ = 1), Y = Z₁ OR Z₂ (1, 1; θ = 1). One neuron cannot do XOR (θ > 0, w₁ ≥ θ, w₂ ≥ θ contradict w₁ + w₂ < θ).

---

## Q5 Supervised learning network and architecture of perceptron network (14 marks)

> [!question] Q5 · Unit II · 14 marks (exact wording from the paper)
> Explain the concept of Supervised Learning Network and also explain in detail Architecture of Perceptron Network.

*Page plan: Page 1: introduction, definition, Diagram 1 (supervised learning block diagram), working steps · Page 2: supervised networks table, comparison with unsupervised and reinforcement · Page 3: perceptron: definition, Diagram 2 (original S-A-R), Diagram 3 (single-layer perceptron), activation · Page 4: training algorithm, Diagram 4 (flowchart) · Page 5: multiple-output architecture (Diagram 5), testing, multi-output worked table · Page 6: single-output AND table with full working · Page 7: Diagram 6 (decision line), convergence theorem with proof table · Page 7½-8: characteristics, comparison, advantages/limitations, overall conclusion.*

### Part A: Concept of a supervised learning network

> [!success] Write this half from the topic note
> Follow [[NN-U3-01 Learning and Types of Learning]] Part 3 "T-11680 Q5": definition of learning, supervised learning with the teacher / error-signal block diagram (Fig 2-12), and the supervised column of the comparison table (about 2½ pages).

### Part B: Architecture of the perceptron network

> [!success] Write this half from the topic note
> **[[NN-U2-03 Perceptron Network#Part 2 · The 14-mark answer|U2-03 Part 2]]: §1, §2, §3, §4 (S-A-R diagram), §5, §6, §8, §14** (about 3½ pages). If time allows, add §7 (flowchart) and §11 (AND table with the line-moving figure).
>
> **Check your final numbers:** bipolar AND, α = 1, θ = 0 → w = (1, 1), b = −1 after 2 epochs; line x₁ + x₂ = 1.

**Overall conclusion (one paragraph to close both parts).** A supervised learning network learns from labelled pairs by reducing the error between its output and the teacher's target. The perceptron is its classic example: sensory, associator and response units, with only the response weights trained, by wᵢ += α t xᵢ when the output is wrong. It is guaranteed to converge on linearly separable data, but it cannot learn XOR, which leads to multilayer networks.

---
Previous: [[GU T-11680 Q1 Short Answers]] · Next: [[GU T-11680 Units III-IV (Q6-Q9)]] · [[GU T-11680 Solutions]] · [[NN - Home]]
