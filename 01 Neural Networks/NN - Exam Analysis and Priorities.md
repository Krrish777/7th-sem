---
type: "analysis"
subject: "Neural Networks"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Neural Networks: Exam Analysis, Priorities and Predicted Paper

*Updated 2026-12-14 with the professor's notes and the 2025 GU paper for your branch.* · [[NN - Home]]

## 1. The three papers

| | **GU T-11771 (2025, CSE-IoT — your branch)** | GU T-11680 (year not printed) | College pre-university (21-11-2026) |
|---|---|---|---|
| Q1 | 7 × 2, compulsory | 7 × 2, compulsory | 7 × 2, compulsory |
| Long questions | **All split 7 + 7** | Q2–Q8 whole 14; Q9 split 7 + 7 | All split 7 + 7 |
| Wording | Syllabus lines, 2–4 topics bundled per half | Syllabus lines, 2–3 topics per question | Analytical: derive, design, numericals |
| Numericals | Only MCP AND/OR and Hebb AND/OR | MCP AND/OR/XOR | Five (M-P design, Adaline epoch, Hebb, auto/hetero) |
| Beyond the syllabus | Nothing | Nothing | ReLU, vanishing gradient, CNN/RNN, Hopfield |

**What this means**
- Both GU papers stay **inside the syllabus and inside the professor's notes.** The out-of-syllabus topics came only from the college test, so they now sit in [[NN - Home#Extras|Extras]].
- Your own branch's 2025 paper is **all 7 + 7**. So the **7-mark answer in each note is the unit you practise**. A whole 14-mark question = two 7-mark answers joined (each note has a "For a 14-mark question" list).
- GU asks **theory with algorithms and diagrams**, not long numericals. The only numericals to know cold are the professor's: MCP AND / ANDNOT / XOR and Hebb AND / OR.

## 2. Page budget (about 37 pages)
You attempt 5 questions: Q1 + one from each unit.

| Question | Marks | Pages | What fills it |
|---|---|---|---|
| Q1 (7 parts) | 14 | ~7 (1 page each) | Definition, 3–4 points, a small diagram or table |
| Each unit question (7 + 7) | 14 | 7–8 (3.5–4 per half) | Intro, boxed definition, 2–3 diagrams, algorithm steps or points, a table, conclusion |
| **Total** | **70** | **≈ 37** | |

Time: 180 min → about 25 min for Q1, 35 min per unit question, 15 min to label diagrams and re-read.

## 3. How each unit's two questions split the syllabus (from T-11771)
You only need **one** of the two questions per unit. In 2025 the two questions of each unit covered the whole unit between them, so master one block per unit fully and know the other at 2-mark level.

| Unit | Question A | Question B | Recommended block to master |
|---|---|---|---|
| I | Need + evolution · biological neuron + memory + equivalence | Neuron model + activation functions · applications | **A** (Need, Evolution, Biological neuron, Single neuron, Equivalence). Also asked whole in T-11680 Q2/Q3 |
| II | MCP AND/OR · XOR + Hebb net AND/OR | Perceptron (single + multi output) · Adaline | **A** (easy full marks from fixed tables), then perceptron |
| III | Learning types + Hebbian/correlation/competitive · perceptron vs delta | BP architecture + role of layers · BP algorithm | **B** (BP was a long question in all three papers), then learning types + rules |
| IV | Auto-associative (Hebb) · hetero-associative (outer product) + capacity | Missing/mistaken data · BAM | **A** (auto + hetero), then BAM |

## 4. Topic frequency and priority

| Topic note | T-11771 (2025) | T-11680 | Pre-univ | Priority |
|---|---|---|---|---|
| [[NN-U1-01 Need of ANN\|U1-01 Need of ANN]] | 2 (long) | 2 (long) | 0 | **P1** |
| [[NN-U1-02 Biological Neurons and Memory\|U1-02 Biological Neurons and Memory]] | 1 (long) | 0 | 0 | **P2** |
| [[NN-U1-03 Structure and Function of a Single Neuron\|U1-03 Structure and Function of a Single Neuron]] | 1 (long) | 1 (long) | 1 | **P1** |
| [[NN-U1-04 Biological Neuron Equivalencies\|U1-04 Biological Neuron Equivalencies]] | 2 (long) | 0 | 2 | **P2** |
| [[NN-U1-05 Models of Artificial Neuron\|U1-05 Models of Artificial Neuron]] | 1 (long) | 0 | 1 | **P2** |
| [[NN-U1-06 Activation Functions\|U1-06 Activation Functions]] | 1 (long) | 0 | 2 | **P2** |
| [[NN-U1-07 Evolution of Neural Networks\|U1-07 Evolution of Neural Networks]] | 1 (long) | 1 (long) | 1 | **P1** |
| [[NN-U1-08 Applications of ANN\|U1-08 Applications of ANN]] | 1 (long) | 1 (long) | 1 | **P1** |
| [[NN-U2-01 McCulloch-Pitts Model and Logic Gates\|U2-01 McCulloch-Pitts Model and Logic Gates]] | 4 (long) | 1 (long) | 1 | **P1** |
| [[NN-U2-02 Hebb Network with AND and OR\|U2-02 Hebb Network with AND and OR]] | 1 (long) | 1 | 1 | **P1** |
| [[NN-U2-03 Perceptron Network\|U2-03 Perceptron Network]] | 1 (long) | 1 (long) | 2 | **P1** |
| [[NN-U2-04 Adaline\|U2-04 Adaline]] | 1 (long) | 1 | 1 | **P1** |
| [[NN-U3-01 Learning and Types of Learning\|U3-01 Learning and Types of Learning]] | 2 (long) | 3 (long) | 1 | **P1** |
| [[NN-U3-02 Hebbian Learning Rule\|U3-02 Hebbian Learning Rule]] | 1 (long) | 2 (long) | 1 | **P1** |
| [[NN-U3-03 Perceptron Learning Rule\|U3-03 Perceptron Learning Rule]] | 1 (long) | 0 | 2 | **P2** |
| [[NN-U3-04 Correlation Learning Rule\|U3-04 Correlation Learning Rule]] | 1 (long) | 1 | 1 | **P1** |
| [[NN-U3-05 Delta Learning Rule\|U3-05 Delta Learning Rule]] | 2 (long) | 1 (long) | 2 | **P1** |
| [[NN-U3-06 Competitive Learning Rule\|U3-06 Competitive Learning Rule]] | 1 (long) | 0 | 1 | **P2** |
| [[NN-U3-07 Backpropagation Network Architecture and Algorithm\|U3-07 Backpropagation Network Architecture and Algorithm]] | 2 (long) | 1 (long) | 1 | **P1** |
| [[NN-U3-08 Backpropagation Learning Factors and Testing\|U3-08 Backpropagation Learning Factors and Testing]] | 0 | 0 | 2 | **P3** |
| [[NN-U4-01 Associative Memory and Its Types\|U4-01 Associative Memory and Its Types]] | 1 (long) | 1 (long) | 1 | **P1** |
| [[NN-U4-02 Hebb Rule and Outer Product Training\|U4-02 Hebb Rule and Outer Product Training]] | 2 (long) | 1 (long) | 1 | **P1** |
| [[NN-U4-03 Auto-associative Memory Network\|U4-03 Auto-associative Memory Network]] | 2 (long) | 1 (long) | 2 | **P1** |
| [[NN-U4-04 Hetero-associative Memory Network\|U4-04 Hetero-associative Memory Network]] | 1 (long) | 1 (long) | 2 | **P1** |
| [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data\|U4-05 Storage Capacity and Testing with Missing and Mistaken Data]] | 2 (long) | 0 | 2 | **P2** |
| [[NN-U4-06 Bidirectional Associative Memory\|U4-06 Bidirectional Associative Memory]] | 1 (long) | 1 | 2 | **P1** |

**P1** = asked in both GU papers (18 topics). **P2** = asked in one GU paper (7). **P3** = only in the college test (1). Each note's banner lists the exact question numbers.

## 5. Bundled questions: which notes make one answer
Several 7-mark halves join topics. Write the parts in this order; each note's 7-mark section is written as its share and names its partners.

| Question | Write in this order |
|---|---|
| T-11771 2(a) Need + evolution | [[NN-U1-01 Need of ANN\|U1-01 Need of ANN]] → [[NN-U1-07 Evolution of Neural Networks\|U1-07 Evolution of Neural Networks]] |
| T-11771 2(b) Bio neuron + memory + single neuron + equivalence | [[NN-U1-02 Biological Neurons and Memory\|U1-02 Biological Neurons and Memory]] → [[NN-U1-03 Structure and Function of a Single Neuron\|U1-03 Structure and Function of a Single Neuron]] → [[NN-U1-04 Biological Neuron Equivalencies\|U1-04 Biological Neuron Equivalencies]] |
| T-11771 3(a) Neuron model + activation functions | [[NN-U1-05 Models of Artificial Neuron\|U1-05 Models of Artificial Neuron]] → [[NN-U1-06 Activation Functions\|U1-06 Activation Functions]] |
| T-11771 4(b) XOR + Hebb net | [[NN-U2-01 McCulloch-Pitts Model and Logic Gates\|U2-01 McCulloch-Pitts Model and Logic Gates]] (XOR part) → [[NN-U2-02 Hebb Network with AND and OR\|U2-02 Hebb Network with AND and OR]] |
| T-11771 6(a) Learning + Hebbian, correlation, competitive | [[NN-U3-01 Learning and Types of Learning\|U3-01 Learning and Types of Learning]] → [[NN-U3-02 Hebbian Learning Rule\|U3-02 Hebbian Learning Rule]] → [[NN-U3-04 Correlation Learning Rule\|U3-04 Correlation Learning Rule]] → [[NN-U3-06 Competitive Learning Rule\|U3-06 Competitive Learning Rule]] |
| T-11771 6(b) Perceptron vs delta rule | [[NN-U3-03 Perceptron Learning Rule\|U3-03 Perceptron Learning Rule]] → [[NN-U3-05 Delta Learning Rule\|U3-05 Delta Learning Rule]] |
| T-11771 8(a) Associative memory + auto-associative | [[NN-U4-01 Associative Memory and Its Types\|U4-01 Associative Memory and Its Types]] → [[NN-U4-02 Hebb Rule and Outer Product Training\|U4-02 Hebb Rule and Outer Product Training]] (Hebb rule) → [[NN-U4-03 Auto-associative Memory Network\|U4-03 Auto-associative Memory Network]] |
| T-11771 8(b) Hetero-associative + outer product + capacity | [[NN-U4-04 Hetero-associative Memory Network\|U4-04 Hetero-associative Memory Network]] → [[NN-U4-02 Hebb Rule and Outer Product Training\|U4-02 Hebb Rule and Outer Product Training]] (outer product) → [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data\|U4-05 Storage Capacity and Testing with Missing and Mistaken Data]] (capacity) |
| T-11680 Q3 What is ANN + need + single neuron | [[NN-U1-01 Need of ANN\|U1-01 Need of ANN]] → [[NN-U1-03 Structure and Function of a Single Neuron\|U1-03 Structure and Function of a Single Neuron]] |
| T-11680 Q5 Supervised learning + perceptron architecture | [[NN-U3-01 Learning and Types of Learning\|U3-01 Learning and Types of Learning]] → [[NN-U2-03 Perceptron Network\|U2-03 Perceptron Network]] |
| T-11680 Q6 Learning + Hebbian + delta | [[NN-U3-01 Learning and Types of Learning\|U3-01 Learning and Types of Learning]] → [[NN-U3-02 Hebbian Learning Rule\|U3-02 Hebbian Learning Rule]] → [[NN-U3-05 Delta Learning Rule\|U3-05 Delta Learning Rule]] |
| T-11680 Q8 Associative memory architecture + retrieval | [[NN-U4-01 Associative Memory and Its Types\|U4-01 Associative Memory and Its Types]] → [[NN-U4-02 Hebb Rule and Outer Product Training\|U4-02 Hebb Rule and Outer Product Training]] → [[NN-U4-03 Auto-associative Memory Network\|U4-03 Auto-associative Memory Network]] (testing algorithm) |

## 6. Study order
1. [[NN-U2-01 McCulloch-Pitts Model and Logic Gates\|U2-01 McCulloch-Pitts Model and Logic Gates]] and [[NN-U2-02 Hebb Network with AND and OR\|U2-02 Hebb Network with AND and OR]]: asked in all three papers, fixed tables.
2. [[NN-U3-07 Backpropagation Network Architecture and Algorithm\|U3-07 Backpropagation Network Architecture and Algorithm]]: long question in all three papers.
3. [[NN-U3-01 Learning and Types of Learning\|U3-01 Learning and Types of Learning]], then [[NN-U3-02 Hebbian Learning Rule\|U3-02 Hebbian Learning Rule]], [[NN-U3-05 Delta Learning Rule\|U3-05 Delta Learning Rule]]: learning is in every paper.
4. [[NN-U4-03 Auto-associative Memory Network\|U4-03 Auto-associative Memory Network]], [[NN-U4-04 Hetero-associative Memory Network\|U4-04 Hetero-associative Memory Network]], [[NN-U4-02 Hebb Rule and Outer Product Training\|U4-02 Hebb Rule and Outer Product Training]], [[NN-U4-01 Associative Memory and Its Types\|U4-01 Associative Memory and Its Types]]: the Unit IV core.
5. [[NN-U1-01 Need of ANN\|U1-01 Need of ANN]], [[NN-U1-07 Evolution of Neural Networks\|U1-07 Evolution of Neural Networks]], [[NN-U1-08 Applications of ANN\|U1-08 Applications of ANN]], [[NN-U1-03 Structure and Function of a Single Neuron\|U1-03 Structure and Function of a Single Neuron]]: Unit I's repeat questions.
6. [[NN-U2-03 Perceptron Network\|U2-03 Perceptron Network]], [[NN-U2-04 Adaline\|U2-04 Adaline]], [[NN-U4-06 Bidirectional Associative Memory\|U4-06 Bidirectional Associative Memory]]: the second block of Units II and IV.
7. P2 topics: U1-02, U1-04, U1-05, U1-06, U3-03, U3-06, U4-05; then U3-04 and U3-08.

## 7. Predicted next paper

| Unit | Most likely |
|---|---|
| I | (1) Need of ANN + evolution, or "What is ANN + need + single neuron". (2) Biological neuron vs artificial neuron with diagram. (3) Neuron model + activation functions, or applications (≥ 5). |
| II | (1) MCP architecture + AND/OR (+ XOR). (2) Hebb net for AND/OR. (3) Perceptron training/testing algorithm; Adaline and how it differs from the perceptron. |
| III | (1) BP architecture, role of layers, training algorithm (Phases I–III). (2) Learning + types + two or three rules (Hebbian, delta, perceptron, correlation, competitive). (3) BP learning factors (not yet asked by GU: the one syllabus line still due). |
| IV | (1) Associative memory + auto-associative (Hebb rule). (2) Hetero-associative with outer product + storage capacity. (3) BAM architecture and recall; testing with missing/mistaken data. |

**Likely 2-markers:** what is a neural network / need of ANN; biological vs artificial neuron (two differences); MCP neuron; why XOR is not linearly separable; learning and its types; Hebbian rule; delta rule; correlation rule; Adaline; Hebb net for AND; auto-associative memory + application; BAM; Hamming distance; momentum factor.

## 8. What changed in the notes (2026-12-14)
- Every topic note now follows the professor's notes, order and notation (α learning rate, θ threshold, y_in, vᵢⱼ / wⱼₖ in BP, η = momentum). Layout: **Core notes → 7-mark answer → For a 14-mark question → 2-mark answers → Remember.** The repeated 14-mark copy, "how to stretch" and "check your understanding" sections are gone; notes went from ~5,500 to ~1,200–2,800 words.
- Content beyond the professor stays only where a paper asks it, marked "(asked in paper, not in prof notes)".
- CNN, RNN, vanishing gradient/ReLU and Hopfield moved to Extras.
- The professor's notes: [[Prof Unit I transcript]] · [[Prof Unit II transcript]] · [[Prof Unit III transcript]] · [[Prof Unit IV transcript]] (PDFs in `_prof notes/`).
- **Unit II rebuilt (2026-12-14, second pass):** each Unit II topic note is now Part 1 Understand it → Part 2 the 14-mark answer → Part 3 shorter answers. The duplicated Unit II answers in [[GU T-11680 Units I-II (Q2-Q5)]] (Q4, Q5 Part B) and [[PU 2026-11-21 Section B (Unit II)]] are now pointers to these notes, with the final numbers kept for checking. ASCII sketches were replaced by 15 SVG figures checked against the textbook figures (research and sources: `research/7th-sem-figures/nn-u2-diagram-research.md` in the vault root). The "same rule, two notations" bridges link U2-03 ↔ U3-03 and U2-04 ↔ U3-05. Pre-edit copies: `.archive/7th-sem-unit2-before-2026-12-14/`.
- **Units I, III and IV rebuilt the same way (2026-12-14, third pass):** every topic note now has Part 1 Understand it → Part 2 long answer → Part 3 shorter answers; Quick Revision sheets open with "Unit as one story"; the long Unit I, III and IV answers in [[GU T-11680 Units I-II (Q2-Q5)]], [[GU T-11680 Units III-IV (Q6-Q9)]] and the PU Section A/C/D notes are pointers now (PU Q7(b) CNN/RNN stays in full: it is outside the professor's notes). Figure scripts: `research/7th-sem-figures/` (vault root). Pre-edit copies: `.archive/7th-sem-unit{1,3,4}-before-2026-12-14/`.
