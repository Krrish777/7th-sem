---
type: "paper-solution"
subject: "Neural Networks"
paper_code: "T-11680"
section: "Units III-IV (Q6-Q9)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
  - "past-paper"
  - "gu-paper"
---

# GU T-11680 · Units III-IV: Q6, Q7, Q8, Q9

[[GU T-11680 Solutions]] · [[NN - Home]]

> [!info] How to use this file
> - **Choice:** attempt **one question from Unit III (Q6 or Q7)** and **one from Unit IV (Q8 or Q9)**. Q6, Q7 and Q8 are whole 14-mark questions; Q9 is split into (a) 7 + (b) 7.
> - **Length:** each 14-mark answer fills **7-8 pages** (about 1,700-2,000 words); each 7-mark part fills **3.5-4 pages** (about 850-1,000 words) (about 200-250 handwritten words per page plus the diagrams and tables).
> - Question wording is copied exactly from the paper. Every number was computed and checked in Python; numbers taken from the topic notes are unchanged.
> - Source notes: Q6 [[NN-U3-01 Learning and Types of Learning]], [[NN-U3-02 Hebbian Learning Rule]], [[NN-U3-05 Delta Learning Rule]] · Q7 [[NN-U3-07 Backpropagation Network Architecture and Algorithm]], [[NN-U3-08 Backpropagation Learning Factors and Testing]] · Q8 [[NN-U4-01 Associative Memory and Its Types]], [[NN-U4-02 Hebb Rule and Outer Product Training]] · Q9(a) [[NN-U4-04 Hetero-associative Memory Network]] · Q9(b) [[NN-U4-03 Auto-associative Memory Network]].

---

## Q6 Learning; Hebbian Learning Rule; Delta Learning Rule (14 marks)

> [!question] Q6 · 14 marks · Unit III (exact wording from the paper)
> Define Learning. And also explain Hebbian Learning Rule and Delta Learning Rule.

> [!success] The full answer lives in the topic notes
> Follow **[[NN-U3-01 Learning and Types of Learning]] Part 3 "T-11680 Q6"**: definition and types of learning (U3-01 Part 2) → Hebbian rule ([[NN-U3-02 Hebbian Learning Rule]] Part 2, with the worked cycle) → delta rule ([[NN-U3-05 Delta Learning Rule]] Part 2 §2, §4–§6, §8, with the derivation and the error bowl) → the Hebbian-vs-delta table.

---

## Q7 Back-propagation Learning; Architecture of Back-propagation Networks (14 marks)

> [!question] Q7 · 14 marks · Unit III (exact wording from the paper)
> What is a Back-propagation Learning? Also explain Architecture of Back-propagation Networks.

> [!success] The full answer lives in one place
> Write **[[NN-U3-07 Backpropagation Network Architecture and Algorithm#Part 2 · The 14-mark answer|U3-07 Part 2, §1–§13]]** (about 6–7 pages, 5 diagrams): definition, why hidden layers need back-propagation, architecture, role of each layer, algorithm, flowchart, backward error flow, the generalised-delta derivation, the 2-2-1 worked numerical, merits/demerits. Add the learning-factors table from [[NN-U3-08 Backpropagation Learning Factors and Testing]] if time allows.
>
> **Check your numbers:** z = (0.5498, 0.7109), y = 0.5227, δₖ = 0.1191, δ₁ = 0.0118, δ₂ = 0.0024; new w = (0.4164, 0.1212), w₀ = −0.1702; y after the update 0.5363.

---

## Q8 Architecture of associative memory; retrieval algorithm (14 marks)

> [!question] Q8 · 14 marks · Unit IV (exact wording from the paper)
> Explain the architecture of associative memory in detail. Also discuss its retrieval algorithm.

> [!success] The full answer lives in one place
> Write **[[NN-U4-01 Associative Memory and Its Types#Part 2 · The 14-mark answer|U4-01 Part 2]]** (definition, CAM, architecture, types, Hamming distance, storage, feed-forward and iterative retrieval algorithm, comparison tables), following its Part 3 "T-11680 Q8" plan. Training detail: [[NN-U4-02 Hebb Rule and Outer Product Training]].

---

## Q9(a) Working of a hetero-associative memory network, with an example (7 marks)

> [!question] Q9(a) · 7 marks · Unit IV (exact wording from the paper)
> Explain the working of a Hetero-associative Memory Network with an example.

> [!success] Write it from
> [[NN-U4-04 Hetero-associative Memory Network]] Part 3 "T-11680 Q9(a)": definition, Fig 4-5, testing Steps 0–4, the §6 example in full (W, working for A1, test table with missing and mistaken inputs), the auto-vs-hetero table.

---

## Q9(b) Mathematical model of an auto-associative memory network (7 marks)

> [!question] Q9(b) · 7 marks · Unit IV (exact wording from the paper)
> Explain the mathematical model of an Auto-associative Memory Network.

> [!success] Write it from
> [[NN-U4-03 Auto-associative Memory Network]] Part 3 "T-11680 Q9(b)": architecture (Fig 4-3), W = Σ sᵀs with zero diagonal, recall xW = Σ (x·s) s = signal + crosstalk, the activation, and the worked examples.

---
Previous: [[GU T-11680 Units I-II (Q2-Q5)]] · [[GU T-11680 Solutions]] · [[NN - Home]]
