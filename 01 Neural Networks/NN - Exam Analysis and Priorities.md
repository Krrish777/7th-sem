---
type: "analysis"
subject: "Neural Networks"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
  - "past-paper"
---

# Neural Networks: Exam Analysis, Priorities and Predicted Paper

*Built from two real papers: the **GU university paper T-11680** ([[GU T-11680 Solutions]]) and the **college pre-university paper of 21-11-2026** ([[NN Pre-University 2026-11-21 Solutions]]).* · [[NN - Home]]

> [!warning] How much to trust this
> Two papers is a small sample, and one of them is a college mock. The pattern below is a strong guide for what to study **first**, not a guarantee of what will be asked. GU papers often repeat syllabus wording, so the topics asked in both papers are the safest bets.

## 1. How the two papers compare

| | GU university paper (T-11680) | Pre-university paper (21-11-2026) |
|---|---|---|
| Q1 | 7 × 2 marks, compulsory | 7 × 2 marks, compulsory |
| Long questions | **Q2-Q8 are whole 14-mark questions**; only Q9 split 7 + 7 | Every long question split (a) + (b), 7 marks each |
| Choice | One of two per unit | One of two per section (unit) |
| Wording | Close to the syllabus text, often 2-3 topics joined ("What is ANN? Why need of ANN? Also explain function of a single neuron") | More analytical: "derive", "prove", "design", numericals with given data |
| Numericals | None stated with numbers; "solution of AND, OR, XOR using MCP" | Five numericals (M-P design, Adaline epoch, Hebb AND, auto- and hetero-associative) |
| Beyond the syllabus units | None | ReLU, vanishing gradient, CNN/RNN, Hopfield capacity |

**What this means:** the university exam rewards long, well-structured theory answers (14 marks each) built around diagrams. Numericals still appear inside them (the MCP AND/OR/XOR and Hebb AND tables), so learn the standard worked examples by heart.

## 2. Page budget for the real exam (about 37 pages)
You attempt 5 questions: Q1 plus one from each unit.

| Question | Marks | Pages | Words (≈ 230 per page) | Minimum content |
|---|---|---|---|---|
| Q1 (7 parts) | 14 | ~7 (1 page each) | 200-280 each | Definition, explanation, small diagram/table, points, example |
| Unit I long | 14 | 7-8 | 1,700-2,000 | 4+ diagrams, 4+ tables |
| Unit II long | 14 | 7-8 | 1,700-2,000 | 4+ diagrams, 4+ tables, worked table |
| Unit III long | 14 | 7-8 | 1,700-2,000 | 4+ diagrams, 4+ tables |
| Unit IV long | 14 | 7-8 | 1,700-2,000 | 4+ diagrams, 4+ tables, worked numerical |
| **Total** | **70** | **≈ 37** | | |

If a unit's question is split 7 + 7, write each half at 3.5-4 pages (850-1,000 words). **Time check:** 3 hours = 180 minutes. Budget about 25 minutes for Q1 and about 35 minutes per long answer, leaving 15 minutes to label diagrams and re-read.

## 3. Topic frequency (both papers)

| Topic note | GU | PU | Long | Short | Priority |
|---|---|---|---|---|---|
| [[NN-U1-01 Need of ANN\|U1-01 Need of ANN]] | 2 | 0 | 1 | 1 | **P1** |
| [[NN-U1-02 Biological Neurons and Memory\|U1-02 Biological Neurons and Memory]] | 0 | 0 | 0 | 0 | P3 |
| [[NN-U1-03 Structure and Function of a Single Neuron\|U1-03 Structure and Function of a Single Neuron]] | 1 | 1 | 2 | 0 | **P1** |
| [[NN-U1-04 Biological Neuron Equivalencies\|U1-04 Biological Neuron Equivalencies]] | 0 | 2 | 1 | 1 | P2 |
| [[NN-U1-05 Models of Artificial Neuron\|U1-05 Models of Artificial Neuron]] | 0 | 1 | 1 | 0 | P2 |
| [[NN-U1-06 Activation Functions\|U1-06 Activation Functions]] | 0 | 2 | 1 | 1 | P2 |
| [[NN-U1-07 Evolution of Neural Networks\|U1-07 Evolution of Neural Networks]] | 1 | 1 | 2 | 0 | **P1** |
| [[NN-U1-08 Applications of ANN\|U1-08 Applications of ANN]] | 1 | 1 | 2 | 0 | **P1** |
| [[NN-U2-01 McCulloch-Pitts Model and Logic Gates\|U2-01 McCulloch-Pitts Model and Logic Gates]] | 1 | 1 | 2 | 0 | **P1** |
| [[NN-U2-02 Hebb Network with AND and OR\|U2-02 Hebb Network with AND and OR]] | 1 | 1 | 1 | 1 | **P1** |
| [[NN-U2-03 Perceptron Network\|U2-03 Perceptron Network]] | 1 | 2 | 2 | 1 | **P1** |
| [[NN-U2-04 Adaline\|U2-04 Adaline]] | 1 | 1 | 1 | 1 | **P1** |
| [[NN-U3-01 Learning and Types of Learning\|U3-01 Learning and Types of Learning]] | 3 | 1 | 3 | 1 | **P1** |
| [[NN-U3-02 Hebbian Learning Rule\|U3-02 Hebbian Learning Rule]] | 2 | 1 | 2 | 1 | **P1** |
| [[NN-U3-03 Perceptron Learning Rule\|U3-03 Perceptron Learning Rule]] | 0 | 2 | 1 | 1 | P2 |
| [[NN-U3-04 Correlation Learning Rule\|U3-04 Correlation Learning Rule]] | 1 | 1 | 1 | 1 | P2 |
| [[NN-U3-05 Delta Learning Rule\|U3-05 Delta Learning Rule]] | 1 | 2 | 2 | 1 | **P1** |
| [[NN-U3-06 Competitive Learning Rule\|U3-06 Competitive Learning Rule]] | 0 | 1 | 1 | 0 | P2 |
| [[NN-U3-07 Backpropagation Network Architecture and Algorithm\|U3-07 Backpropagation Network Architecture and Algorithm]] | 1 | 1 | 2 | 0 | **P1** |
| [[NN-U3-08 Backpropagation Numerical and Learning Factors\|U3-08 Backpropagation Numerical and Learning Factors]] | 0 | 2 | 1 | 1 | P2 |
| [[NN-U3-09 Vanishing Gradient and ReLU\|U3-09 Vanishing Gradient and ReLU]] | 0 | 2 | 2 | 0 | P2 |
| [[NN-U3-10 Convolutional Neural Networks\|U3-10 Convolutional Neural Networks]] | 0 | 1 | 1 | 0 | P2 |
| [[NN-U3-11 Recurrent Neural Networks\|U3-11 Recurrent Neural Networks]] | 0 | 1 | 1 | 0 | P2 |
| [[NN-U4-01 Associative Memory and Its Types\|U4-01 Associative Memory and Its Types]] | 1 | 1 | 1 | 1 | **P1** |
| [[NN-U4-02 Hebb Rule and Outer Product Training\|U4-02 Hebb Rule and Outer Product Training]] | 1 | 1 | 2 | 0 | **P1** |
| [[NN-U4-03 Auto-associative Memory Network\|U4-03 Auto-associative Memory Network]] | 1 | 2 | 2 | 1 | **P1** |
| [[NN-U4-04 Hetero-associative Memory Network\|U4-04 Hetero-associative Memory Network]] | 1 | 2 | 2 | 1 | **P1** |
| [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data\|U4-05 Storage Capacity and Testing with Missing and Mistaken Data]] | 0 | 2 | 2 | 0 | P2 |
| [[NN-U4-06 Bidirectional Associative Memory\|U4-06 Bidirectional Associative Memory]] | 1 | 2 | 1 | 2 | **P1** |
| [[NN-U4-07 Hopfield Network Storage Capacity and Spurious States\|U4-07 Hopfield Network Storage Capacity and Spurious States]] | 0 | 1 | 1 | 0 | P2 |

**P1** = asked in the real GU paper as a long answer, or asked in both papers. **P2** = asked once. **P3** = not asked yet.

## 4. Study order (most important first)
Learn each one at full 14-mark length (Part B of the note), then its 7-mark version (Part C) and 2-markers (Part D).

| Rank | Topic | Why it's ranked here |
|---|---|---|
| 1 | [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]] | Long question in **both** papers; AND/OR/XOR tables are easy full marks |
| 2 | [[NN-U3-07 Backpropagation Network Architecture and Algorithm]] | Long question in **both** papers (architecture in GU, derivation in PU) |
| 3 | [[NN-U4-03 Auto-associative Memory Network]] + [[NN-U4-04 Hetero-associative Memory Network]] | Long in **both** papers, with numericals; Unit IV's core |
| 4 | [[NN-U2-03 Perceptron Network]] | Long in both papers + a 2-marker (XOR) |
| 5 | [[NN-U3-01 Learning and Types of Learning]] | Appears 4 times: supervised, unsupervised, "define learning", rule comparison |
| 6 | [[NN-U3-02 Hebbian Learning Rule]] + [[NN-U3-05 Delta Learning Rule]] | GU Q6 asks both together; also 2-markers |
| 7 | [[NN-U1-07 Evolution of Neural Networks]] + [[NN-U1-08 Applications of ANN]] | Long in **both** papers, always asked together |
| 8 | [[NN-U1-01 Need of ANN]] + [[NN-U1-03 Structure and Function of a Single Neuron]] | GU Q3 joins them; PU asks the neuron diagram |
| 9 | [[NN-U4-06 Bidirectional Associative Memory]] | Three appearances (two 2-markers + energy proof) |
| 10 | [[NN-U2-02 Hebb Network with AND and OR]] | In both papers (2-mark and 7-mark); the AND table is a must |
| 11 | [[NN-U4-01 Associative Memory and Its Types]] + [[NN-U4-02 Hebb Rule and Outer Product Training]] | GU Q8: architecture + retrieval algorithm |
| 12 | [[NN-U2-04 Adaline]] | In both papers (2-mark and numerical) |
| 13 | P2 topics: activation functions, neuron models, bio-equivalence, perceptron/correlation/competitive rules, BP learning factors, vanishing gradient, storage capacity, Hopfield, CNN/RNN | Asked once each |
| 14 | P3: [[NN-U1-02 Biological Neurons and Memory]] | Not asked yet |

## 5. Predicted next paper (GU pattern)
Most likely long questions per unit, based on what was asked and what the syllabus still has left. Each unit offers two, so prepare at least the top two per unit.

| Unit | Most likely 14-mark questions |
|---|---|
| I | (1) Evolution of NN + applications (asked twice). (2) What is ANN, need of ANN, biological neuron vs artificial neuron with diagram. (3) Models of artificial neuron + activation functions (not yet asked as a GU long question, so it's due). |
| II | (1) MCP model with AND, OR, XOR (asked twice). (2) Perceptron architecture, training algorithm and convergence, or "supervised learning network + perceptron". (3) Hebb network for AND/OR, or Adaline architecture and algorithm. |
| III | (1) Backpropagation: architecture, algorithm, derivation (asked twice). (2) Learning and its types + two learning rules (Hebbian/delta asked; perceptron, correlation and competitive are the remaining combinations). |
| IV | (1) Associative memory architecture, training (Hebb/outer product) and retrieval. (2) Auto- and hetero-associative networks with an example, or BAM (architecture, algorithm, energy). (3) Storage capacity and testing with missing/mistaken data (in the syllabus, only partly asked so far). |

**Likely Q1 two-markers:** what is a neural network; biological vs artificial neuron; activation function / binary vs bipolar sigmoid; linear separability and XOR; Hebb net for AND; Hebbian rule; perceptron vs delta rule; Adaline; supervised vs unsupervised learning; correlation rule; momentum in backpropagation; auto vs hetero memory; BAM; storage capacity.

## 6. How the notes were updated from this analysis
- Every topic note now opens with a **priority banner** (P1/P2/P3) listing exactly where it was asked, and its frontmatter holds the priority and the number of times asked.
- **All 14-mark answers (Part B) are being expanded to the 7-8 page target** (about 1,700-2,000 words, 4+ diagrams, 4+ tables). **P1 notes get the most depth**: an "Exam focus" box with the question variants, extra worked examples and longer explanations.
- Both papers are solved at full length: [[GU T-11680 Solutions]] and [[NN Pre-University 2026-11-21 Solutions]].
