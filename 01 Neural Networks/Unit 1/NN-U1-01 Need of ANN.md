---
type: "topic"
subject: "Neural Networks"
unit: 1
syllabus_topics:
  - "Need of Artificial Neural Network"
priority: "P1 — asked in both GU papers"
past_paper_count: 2
prof_notes: "Unit I pp. 1–2, 5, 8"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 1 · Topic 1: Need of Artificial Neural Network

> [!danger] ⭐ P1 — asked in both GU papers
> **T-11680 Q3 [14]:** what is ANN? why need of ANN? also function of a single neuron · **Q1(a) [2]:** what is a neural network. **T-11771 (2025):** Q2(a) need for ANNs + evolution [7] · Q1(a) need for ANNs [2]. **Pre-University:** not asked.
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U1 - Quick Revision]]

**Leads to:** [[NN-U1-02 Biological Neurons and Memory]] (what the ANN copies) and [[NN-U1-03 Structure and Function of a Single Neuron]] (its building block).

---

## Part 1 · Understand it first

### The problem
A normal program is a set of rules a person wrote. That works for payroll, sorting or banking. It fails for jobs where **nobody can write the rule**: recognising a face, a voice or a handwritten "7". Every rule you write ("a 7 is a top bar plus a diagonal") is broken by some real 7 that is slanted, crossed or smudged. Yet a child does these tasks easily, because the brain **learns from examples**.

### The idea
An artificial neural network (ANN) is a program, or a chip, that copies that trick. It is built from many tiny units (neurons) joined by weighted links. You don't write the rules; you show it **examples with the right answers**, and a learning rule adjusts the weights until its answers match. After training, the "rules" exist only as numbers in the weights.

> [!tip] In terms you already know
> This is exactly what you do as an applied AI engineer: a model is a function whose behaviour lives in its **parameters**, set by training on labelled data, not by hand-written logic. The professor's phrase "no need to understand the internal mechanism of the task" means the same thing: you supply data and a target, not an algorithm.

![[u1-01-program-vs-ann.svg|680]]

### Why "parallel" makes it fast
Inside one layer, every neuron does the same small sum at the same time, independently. That is why ANNs suit **real-time systems** and why we run them on GPUs: one layer is one matrix multiplication.

### The 10 "needs" are really four ideas
The professor lists 10 needs. They collapse into four:
1. **No rule, but examples exist** → it *learns* (needs 2, 3, 10).
2. **The world is non-linear and messy** → it fits curved relationships in image, speech and text data (needs 1, 4, 5).
3. **It must work on new inputs** → it *generalises* and gets better with more data (needs 6, 7, 8).
4. **Answers are needed fast** → parallel weighted sums (need 9).

Remember the four ideas and you can rebuild all 10 points in the exam.

### One subtle point: is an ANN fault tolerant?
Characteristic 6 says knowledge is spread over many weights and "no single neuron carries specific information", so a trained net degrades gradually if a few weights are disturbed. But the professor's **Brain vs Computer** list (in [[NN-U1-04 Biological Neuron Equivalencies]]) says an ANN, as computer hardware, has "no natural fault tolerance": if interconnections fail, processing is corrupted. Both are in the notes. In a brain-vs-computer answer, write the professor's line. When explaining characteristics, say "knowledge is distributed".

---

## Part 2 · The 14-mark answer

> [!question] Typical 14-mark form (T-11680 Q3 Parts A–B as one question)
> What is an Artificial Neural Network? Why is it needed? Explain its characteristics and importance.

*Page plan (about 6 pages, 3 diagrams):* p1 §1–3 · p2 §4–5 · p3–4 §6 · p5 §7–8 · p6 §9–11.

### 1. Introduction
Computers are very fast at arithmetic and at following instructions, yet a small child beats them at recognising faces, voices and handwriting. Such tasks have no explicit step-by-step algorithm; they are learned from experience. The human brain does them with about 10¹¹ neurons working in parallel, storing what it learns in the strengths of its connections. Artificial neural networks copy this structure, so that a machine can learn a task from examples instead of being programmed for it.

### 2. Definition
> [!note] Definition (prof p1)
> A **neural network** is a processing device, either an **algorithm or actual hardware**, whose design was **inspired by the design and functioning of animal brains** and their components. It is also called an **artificial neural network (ANN)** or neural net.

> [!note] Definition of ANN (prof p5)
> An **ANN** is an **efficient information processing system** that **resembles a biological neural network** in its characteristics. It has a **large number of highly interconnected processing elements** called nodes, units or neurons, which usually **operate in parallel** and are configured in **regular architectures**. Each connection link has a **weight** that holds information about the input signal.

Three properties the professor attaches to the definition:
- **It learns:** there is no need to devise an algorithm for the task, so no need to understand the task's internal mechanism. This makes neural networks flexible and powerful.
- **It is fast:** fast response and computation times suit **real-time systems**.
- **Why it is fast:** its **parallel architecture**.

### 3. Basic structure of an ANN ✏️ Diagram 1

![[u1-01-ann-layers.svg|620]]

- **Input layer:** receives the data (acts as a buffer).
- **Hidden layer:** processes the data and finds useful features.
- **Output layer:** gives the answer.
- **Weights** (wᵢⱼ, vⱼₖ) on every link hold the knowledge; all neurons of a layer work at the same time.

### 4. Characteristics of an ANN (prof p8)
1. It is a **neurally implemented mathematical model**.
2. It has a **large number of highly interconnected processing elements** called neurons.
3. The **interconnections with their weighted linkages hold the informative knowledge**.
4. The input signals arrive at the processing elements **through connections and connecting weights**.
5. The processing elements can **learn, recall and generalise** from the given data by suitable assignment or adjustment of weights.
6. The computational power comes **only from the collective behaviour of neurons**; **no single neuron carries specific information**.

### 5. Why conventional computers are not enough ✏️ Diagram 2
*(Beyond the professor's notes; it builds the case for the need.)*
- **Must be programmed:** a conventional computer needs an explicit algorithm; for handwriting or faces no rule can be written.
- **Rule explosion:** rules for a handwritten "7" fail for slanted, crossed or smudged 7s; every fix adds conflicting rules.
- **Sequential:** one instruction at a time through one CPU–memory channel (the von Neumann bottleneck).
- **Brittle:** noisy or incomplete input breaks the program.
- **Cannot learn:** behaviour changes only when a programmer rewrites the code.

Draw the program-vs-ANN figure from Part 1: a program needs the rules as input; an ANN produces the rules (as weights) from examples.

### 6. Need of Artificial Neural Network (prof p1–2, all 10 points)

| # | Need (prof's words) | What it means | Example |
|---|---|---|---|
| 1 | Handles complex, non-linear data | Output does not change in a straight line with the inputs; non-linear activations model this | House price from area, location and age together |
| 2 | Learns patterns automatically from examples | Given inputs with correct outputs, the net adjusts its own weights | Spam vs not-spam from labelled e-mails |
| 3 | Useful when rules cannot be written manually | Examples exist but no exact rule does | Reading a handwritten "7" |
| 4 | Works well for classification, prediction and recognition | The three task families where ANNs are strongest | Fraud yes/no, sales forecast, face recognition |
| 5 | Supports image, speech and text processing | Handles raw, high-dimensional data | Speech-to-text, OCR, translation |
| 6 | Improves accuracy with more data | More examples give better weights | Retraining with new records |
| 7 | Can generalise to unseen data | Learns a boundary, not a lookup table | Reads digits of writers not in the training set |
| 8 | Enables deep learning applications | Deep learning = ANNs with many hidden layers | Self-driving vision, NLP |
| 9 | Useful for real-time decision making | Once trained, the output is a fast parallel weighted sum | Air-traffic or machine-control decisions |
| 10 | Reduces human effort in feature extraction | Hidden layers find useful features themselves | No hand-made edge detectors for images |

Write each row as a numbered point with its example (about 2 lines each). That fills 1½ pages.

**The same neuron, a different job, by changing numbers only** (illustrates needs 2 and 10): with weights (1, 1), bias −1.5 gives AND and bias −0.5 gives OR. Copy the 4-row table from [[NN-U1-04 Biological Neuron Equivalencies]] §6.

### 7. Types of problems that need ANNs
*(Beyond the professor's notes.)*

| Type of problem | What the network does | Example |
|---|---|---|
| Pattern recognition | Identifies a pattern in raw data | Handwriting, face, fingerprint |
| Classification | Assigns an input to a class | Spam / not spam, disease / healthy |
| Prediction | Estimates a future value | Load demand, weather |
| Clustering | Groups similar inputs without labels | Customer segmentation |
| Association / memory | Recalls a full pattern from a partial one | Partly hidden character (Unit IV) |
| Control | Learns how to act | Robot arm, self-driving car |

### 8. Importance of neural networks (prof p1)

| # | Importance | What it means |
|---|---|---|
| 1 | Identify complex patterns | Recognise intricate structures and relationships; adapt to changing environments |
| 2 | Learn from data | Handle vast datasets; improve with experience and retraining |
| 3 | Drive key technologies | Natural language processing, self-driving vehicles, automated decision-making |
| 4 | Boost efficiency | Streamline workflows; raise productivity across industries |
| 5 | Backbone of AI | Core driver of AI progress; shapes future technology |

### 9. Conventional program vs ANN

| Basis | Conventional program | ANN |
|---|---|---|
| Knowledge comes from | Rules written by a person | Examples (learning) |
| Knowledge is kept in | The program | The weights |
| Processing | Mostly sequential | Parallel |
| New, unseen input | Fails if no rule covers it | Generalises |
| Changing the task | Rewrite the code | Retrain the weights |

### 10. Advantages and limitations of ANNs

| Advantages | Limitations |
|---|---|
| Learns without explicit rules | Needs a large amount of training data |
| Generalises to new inputs | "Black box": decisions are hard to explain |
| Handles noisy, non-linear data | Training is slow and compute-heavy |
| Parallel, fast once trained | Structure is chosen by trial and error |

### 11. Conclusion
An ANN is a parallel network of simple, highly interconnected neurons that stores its knowledge in weighted links and learns a task from examples. It is needed for problems where examples exist but rules do not: it handles non-linear data, classifies, predicts and recognises, works on images, speech and text, generalises to unseen data, improves with more data, decides in real time and reduces manual feature extraction. Exact, rule-based tasks are still best done by ordinary programs.

---

## Part 3 · Shorter answers (built from Part 2 and its neighbours)

### 14 marks · T-11680 Q3: What is ANN? Why need of ANN? Also explain function of a single neuron
- **What is ANN (≈1½ pages):** §1, §2, §3 (diagram), §4.
- **Need (≈2 pages):** §5 (short), §6 (all 10 points with examples), §9 table.
- **Function of a single neuron (≈2½ pages):** [[NN-U1-03 Structure and Function of a Single Neuron]] Part 2 §3, §4, §5, §6, §8 (one example). If time is left, add ½ page on how a biological neuron fires: [[NN-U1-02 Biological Neurons and Memory]] §5 with its figure.
- Close with one combined conclusion: ANN = many simple neurons; needed where rules can't be written; each neuron receives, weighs, sums and activates.

### 7 marks · T-11771 Q2(a): need for ANNs + evolution with major milestones
Need half (≈1½ pages): §2 (first definition), §3 diagram, §6 (all 10 points, one line each). Evolution half: [[NN-U1-07 Evolution of Neural Networks]] (see its Part 3).

### 2 marks · T-11771 Q1(a): State the need for Artificial Neural Networks
Many real problems have **no rule that can be written down** (faces, speech, handwriting), while examples of correct answers are easy to collect. An ANN learns from these examples instead of being programmed. It is needed because it: (1) handles complex, non-linear data; (2) learns patterns automatically from examples; (3) is useful when rules cannot be written manually; (4) classifies, predicts and recognises; (5) supports image, speech and text processing; (6) improves with more data; (7) generalises to unseen data; (8) enables deep learning; (9) supports real-time decisions; (10) reduces human effort in feature extraction. *Draw the program-vs-ANN figure.* **In short:** ANNs are needed wherever examples exist but rules do not.

### 2 marks · T-11680 Q1(a): What is a neural network?
A **neural network** is a processing device, either an algorithm or actual hardware, whose design is inspired by the design and functioning of animal brains. It is made of many simple, highly interconnected processing elements (neurons) joined by weighted links that work in parallel; for each neuron y_in = Σ xᵢwᵢ and y = f(y_in). Key points: (1) it **learns** from examples, so no task algorithm has to be devised; (2) knowledge is stored in the **weights**; (3) its **parallel architecture** gives a fast response suitable for real-time systems; (4) it **generalises** to new inputs. *Draw the three-layer diagram (§3).*

### 2 marks · Likely: List the characteristics of an ANN
Write the six points of §4 in one line each, then add: because knowledge is spread over all the weights, no single neuron is essential.

> [!tip] Remember
> - Definition: algorithm **or** hardware, inspired by animal brains; learns (no task algorithm needed); parallel, so real-time.
> - Need (10) = four ideas: learns where no rule exists · fits non-linear, messy data · generalises and improves with data · fast parallel answers.
> - Importance (5): patterns · learn from data · key technologies · efficiency · backbone of AI.
> - Characteristics (6): math model · many neurons · knowledge in weights · inputs via weights · learn/recall/generalise · collective behaviour.
> - Draw: three-layer ANN + program-vs-ANN.

---
Previous: [[NN - Home]] · Next: [[NN-U1-02 Biological Neurons and Memory]] · [[NN-U1 - Quick Revision]]
