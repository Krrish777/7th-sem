---
type: "topic"
subject: "Neural Networks"
unit: 1
syllabus_topics:
  - "Need of Artificial Neural Network"
priority: "P1 — very high"
past_paper_count: 2
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit I · Topic 1: Need of Artificial Neural Network (exam-answer format)

*[outside prof's notes]: Sivanandam & Deepa ch. 2, Haykin ch. 1, Zurada ch. 1* · [[NN-U1 - Quick Revision]] · [[NN - Home]]

> [!danger] ⭐ PRIORITY 1: asked in the real GU university paper as a long answer, or in both papers. Study this first and write it at full length.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q1(a) What is a neural network? [2]
> - GU Q3 What is ANN? Why need of ANN? (+ single neuron) [14]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains how and why it works, in paragraphs. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3–3½ pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**.

---

## Part A — Understand it
**Builds on:** nothing — this is the first topic of the course.

Some problems come with a rule you can write down. Sorting marks, computing tax or finding a shortest path all have an exact procedure, and a conventional computer executes that procedure perfectly, billions of times a second. Other problems have no rule anyone can write: reading handwriting, recognising a face, understanding speech, spotting a fraudulent transaction. You know a handwritten "7" when you see one, but you cannot list the conditions that make it a 7. Every rule you try ("a horizontal bar on top and a diagonal stroke") is broken by some real 7 — slanted, crossed, curved, smudged — and each patch adds more rules that start contradicting each other. This is **rule explosion**, and it is why conventional programming fails on perception-type problems: the knowledge needed isn't available in a form that can be written as code.

Humans solve these problems not by following rules but by **learning from examples**. A child shown enough 7s learns to recognise new ones it has never seen. The brain does this with hardware that is, element for element, far slower than a computer: a neuron takes about 1 ms to respond, while a transistor switches in about 1 ns. Yet you recognise a face in about 0.1 s — only about 100 neuron-steps one after another. No sequential program can do face recognition in 100 steps, so the brain must be doing an enormous amount of work **in parallel**, across ~10¹¹ neurons. And because nothing in the brain is "programmed", its knowledge must be stored somewhere else: in the **strengths of the connections** (synapses) between neurons, which change with experience.

An Artificial Neural Network copies exactly these three design choices: many simple processing units (neurons), weighted connections between them (where the knowledge lives), and a **learning rule** that adjusts the weights from examples. Each neuron only computes a weighted sum of its inputs and passes it through a simple function — nothing clever on its own. The intelligence comes from the right weights. Because the same neuron computes AND with one bias value and OR with another, "learning" a task just means finding the right numbers, and that can be automated: show an example, measure the error, nudge the weights to reduce it, repeat.

This design explains every advantage listed later — they are consequences, not extra features. Knowledge spread over thousands of weights means a few damaged weights or noisy inputs change the weighted sums only slightly, so the output usually survives (**fault tolerance, noise robustness**). Learning a boundary between classes, rather than memorising a table, lets the network handle inputs it never saw (**generalisation**). Non-linear activation functions let layered networks represent curved, complex relationships (**non-linear mapping**). Independent neurons can all compute at once (**parallelism**).

The same design also explains the limits. Knowledge stored as numbers in weights cannot be read as rules, so the network can't explain its decisions (**black box**). Finding good weights needs many examples and much computation, and the search can get stuck in a poor solution. So ANNs do not replace conventional programs; they are the tool for problems where examples are available but rules are not.

---

## Part B — 14-mark answer (about 7–8 pages)

> [!tip] Exam focus
> **(a) Real questions on this topic:** GU Q1(a) "What is a neural network?" [2] · GU Q3 "What is ANN? Why need of ANN? Also explain function of a single neuron." [14].
> **(b) How it can be asked as a 14-marker, and (c) what to write in which order:**
> 1. **The GU Q3 form: "What is ANN? Why need of ANN? Also explain function of a single neuron."** This note gives the first half (about 4 pages): Introduction → Definition → Diagram 1 → Limitations of conventional computers (Diagram 2) → Inspiration from the brain → Need of ANN points 1-8 → Need-to-brain mapping table → Conclusion of the half. The second half (about 3-4 pages) comes from [[NN-U1-03 Structure and Function of a Single Neuron]] Part B: its Diagram 1 (neuron), parts table, function steps, action potential and the biological vs artificial comparison.
> 2. **"What is ANN? Explain the need of ANN with its characteristics, advantages and limitations."** Write this whole Part B in order (every section).
> 3. **"Why do conventional computers fail on recognition tasks? Compare the brain with a von Neumann computer and explain the need for ANNs."** Lead with Limitations (Diagram 2), brain vs computer table and the 100-step argument, then Need points, the learning loop (Diagram 4), the fault-tolerance worked example (Diagram 5), and finish with the conventional computer vs ANN comparison table.
> 4. **"What is ANN? Explain its need and applications."** Write Introduction → Definition → Diagram 1 → Need points → Types of problems table → Characteristics, then the applications half from [[NN-U1-08 Applications of ANN]] Part B (task-type diagram, applications in detail, IoT table).


**Likely questions:** "What is an ANN? Explain the need for artificial neural networks." · "Why do we need ANNs? Discuss their characteristics, advantages and limitations." · Half of a 14-marker: "Need of ANN" (7 marks).

**Page plan**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (basic ANN) |
| 2 | Limitations of conventional computers · Diagram 2 (von Neumann) · Brain vs computer table · 100-step argument with Diagram 2b |
| 3 | Need of ANN — points 1 to 5 |
| 4 | Need of ANN — points 6 to 8 · AND/OR mini-table · Need-to-brain mapping table · Diagram 3 (programming vs learning) |
| 5 | How an ANN learns a task (Diagram 4, learning loop) · steps |
| 6 | Worked example: fault tolerance and noise (table) · Diagram 5 (graceful degradation) · Characteristics |
| 7 | Types of problems table · Advantages/limitations table · Applications |
| 7½–8 | Comparison table · Conclusion |

### 1. Introduction
- Computers are very fast at arithmetic and following instructions, yet a small child beats them at recognising faces, voices and handwriting.
- The reason: such tasks have no explicit step-by-step algorithm; they are learned from experience.
- The human brain does them with about 10¹¹ slow neurons working in parallel and storing knowledge in about 10¹⁴–10¹⁵ synaptic connections.
- Artificial Neural Networks (ANNs) are computing systems inspired by this structure of the brain.
- They are a part of soft computing and artificial intelligence, used where data is noisy, incomplete and non-linear.

### 2. Definition (draw a box around it)
> [!note] Definition
> An **Artificial Neural Network (ANN)** is an information-processing system made of a large number of simple, highly interconnected processing elements called **neurons**, which work in parallel. Each connection has a **weight**, and the knowledge of the network is stored in these weights. The network **learns** a task from examples by adjusting its weights, instead of being explicitly programmed.

Haykin's form (quote if you remember it): "A neural network is a massively parallel distributed processor made up of simple processing units that has a natural propensity for storing experiential knowledge and making it available for use."

### 3. Diagram 1 — Basic structure of an ANN
> [!example] ✏️ Draw this in the exam
~~~
     INPUT LAYER            HIDDEN LAYER            OUTPUT LAYER
        ( x₁ ) ────────┬─────► ( Z₁ ) ────────┬─────► ( Y₁ ) ──► output 1
                       ╲      ╱                ╲      ╱
                        ╲    ╱  weights wᵢⱼ     ╲    ╱  weights vⱼₖ
                         ╲  ╱                    ╲  ╱
                          ╲╱                      ╲╱
                          ╱╲                      ╱╲
                         ╱  ╲                    ╱  ╲
        ( x₂ ) ────────┴─────► ( Z₂ ) ────────┴─────► ( Y₂ ) ──► output 2
   receives data          processes features        gives the result
~~~
Explain under it (3 lines): input layer receives data; hidden layer extracts features; output layer gives the answer; each arrow carries a weight that is learned.

### 4. Limitations of conventional computers (the problem)
> [!example] ✏️ Draw this in the exam
~~~
   ┌──────────┐   one instruction / data   ┌──────────┐
   │   CPU    │◄──────────────────────────►│  MEMORY  │
   │ one step │      item at a time        │ program  │
   │ at a time│        (the bus)           │ + data   │
   └──────────┘                            └──────────┘
        ▲
        │  every step written in advance by a programmer
~~~
- **Must be programmed:** a conventional (von Neumann) computer needs an explicit algorithm; when no rule can be written (handwriting, faces), there is nothing to program.
- **Rule explosion:** trying rules for a handwritten "7" (a top bar + a diagonal) fails for slanted 7s, crossed 7s, curved tops, smudges — each fix adds rules that conflict.
- **Sequential processing:** one instruction at a time through one CPU–memory channel, the **von Neumann bottleneck**.
- **Brittle:** one wrong bit can crash the program; there is no "almost right".
- **Needs exact input:** noisy or incomplete input breaks rule-based programs.
- **Cannot learn:** behaviour changes only when a programmer rewrites the code.

### 5. Inspiration from the brain

| Feature | Human brain | Conventional computer |
|---|---|---|
| Processing elements | ~10¹¹ neurons | One to a few thousand cores |
| Speed of one element | Slow: ~1 ms | Fast: ~1 ns |
| Processing style | Massively parallel | Mostly sequential |
| Where knowledge is stored | Connection (synapse) strengths | Memory addresses |
| Learning | From examples | Programmed |
| Fault tolerance | High | Low |
| Good at | Recognition, noisy data | Exact arithmetic, logic |

- **100-step argument (Feldman & Ballard, 1982):** a neuron needs ~1 ms per step, yet we recognise a face in ~0.1 s, so the brain gets only about 100 sequential steps. No sequential program can recognise a face in 100 steps, so the brain must work **massively in parallel**.

> [!example] ✏️ Draw this (Diagram 2b: the 100-step argument)
~~~
   time ──►  0 ms                                             100 ms
             │ step 1 │ step 2 │ step 3 │  . . .  │ step 100 │
             └─1 ms───┘                                       │
                                                       face recognised

   SEQUENTIAL: only ~100 steps fit  ──►  far too few for any program
   PARALLEL:   each step done by millions of neurons at once
               (~10¹¹ neurons)       ──►  enough work in 100 steps
~~~
Label: the 1 ms neuron step, the 0.1 s recognition time, and "parallel" as the only way the numbers fit.
- **Conclusion of this section:** copy the brain's design — many simple units, weighted connections, learning by changing the connections. That is an ANN.

**The three design choices an ANN copies from the brain.** First, **many simple processing units**: each neuron does very little (a weighted sum and a threshold), but there are very many of them. Second, **knowledge in the connections**: there is no separate program; what the system "knows" is the pattern of connection strengths. Third, **learning by changing the connections**: experience strengthens some connections and weakens others (Hebb's idea, 1949). Each need listed below follows from one of these three choices.

### 6. Need of ANN — the main points
Write each as a sub-heading + 2–3 lines.

1. **Learning from examples (adaptivity).** No algorithm is needed: the network is shown inputs with correct outputs and adjusts its weights until its outputs are right. It can be retrained when conditions change. *Example:* fraud patterns change every few months; the network is retrained on recent data instead of rules being rewritten.
2. **Non-linear mapping.** Real relationships are rarely straight lines. Because each neuron applies a non-linear activation function, a network of neurons can approximate complex non-linear input–output relations. *Example:* house price depends non-linearly on area, location and age together.
3. **Generalisation.** A trained network gives correct outputs for inputs it never saw, because it learns a decision boundary, not a lookup table. *Example:* it reads handwriting of people who were not in the training set.
4. **Fault tolerance (graceful degradation).** Knowledge is distributed over many weights; damage to a few neurons or weights reduces accuracy slightly instead of causing failure. *Contrast:* one corrupted instruction can crash a program.
5. **Robustness to noisy and incomplete data.** A few wrong or missing input values change the weighted sum only a little, so the output usually stays correct. *Example:* recognising a smudged or partly hidden character.
6. **Massive parallelism and speed.** All neurons in a layer compute at the same time, so ANNs suit parallel hardware (VLSI chips, GPUs); once trained, they give answers in real time using only multiply-and-add operations.
7. **No mathematical model of the system needed.** The network builds its own internal model from data. *Example:* controlling a chemical process or robot whose exact equations are unknown.
8. **Knowledge stored in weights (adaptable behaviour).** The same neuron can do different jobs just by changing numbers: with weights (1, 1) and bias −1.5 it computes AND; with bias −0.5 it computes OR. No code is changed — this is why learning is possible.
9. **Handles problems with many interacting inputs.** When the output depends on dozens or thousands of inputs together (all pixels of an image, all readings of a sensor), writing rules for every combination is impossible, but a network combines all inputs at once in its weighted sums. *Example:* a 28 × 28 digit image has 784 pixel inputs; no programmer can write rules over 784 values, but a network learns them.

**AND vs OR with one neuron** (optional mini-table to impress; output 1 if w₁x₁ + w₂x₂ + b ≥ 0)

| x₁ | x₂ | b = −1.5 → AND | b = −0.5 → OR |
|---|---|---|---|
| 0 | 0 | −1.5 → 0 | −0.5 → 0 |
| 0 | 1 | −0.5 → 0 | 0.5 → 1 |
| 1 | 0 | −0.5 → 0 | 0.5 → 1 |
| 1 | 1 | 0.5 → 1 | 1.5 → 1 |

**Mapping each need to the brain feature it copies** (write as a table; it shows the examiner *why* each need is met)

| Need of ANN | Brain feature copied | ANN mechanism that delivers it |
|---|---|---|
| Learning from examples | Synapses change with experience | Learning rule adjusts weights from (input, target) pairs |
| Non-linear mapping | Neuron fires only above a threshold | Non-linear activation function in every neuron |
| Generalisation | Brain recognises faces it never saw | Network learns a boundary, not a lookup table |
| Fault tolerance | Brain loses neurons daily and still works | Knowledge spread over many weights |
| Noise robustness | We read smudged writing | Weighted sum averages out a few wrong inputs |
| Parallel speed | ~10¹¹ neurons work at once | All neurons in a layer compute together |
| No model needed | Child learns to walk without equations | Network builds its own internal model from data |

### 7. Diagram 3 — Conventional programming vs neural network
> [!example] ✏️ Draw this in the exam
~~~
   CONVENTIONAL PROGRAMMING            NEURAL NETWORK
   rules + data                        examples (inputs + correct outputs)
        │                                   │
        ▼                                   ▼
   ┌───────────┐                       ┌──────────────────────────┐
   │  program  │                       │ learning rule adjusts    │
   └─────┬─────┘                       │ the weights              │
         ▼                             └────────────┬─────────────┘
      answers                                       ▼
                                       trained network (rules now
                                       hidden in the weights)
                                                    │  new data
                                                    ▼
                                                 answers
~~~
One line under it: a program needs the rules as input; a neural network produces the rules (as weights) from examples.

### 8. How an ANN learns a task (working)
Every learning ANN follows the same loop: it starts with random weights, makes a guess, measures how wrong the guess is, and changes the weights a little in the direction that reduces the error. Repeating this over many examples moves the weights to values that solve the task.

> [!example] ✏️ Draw this (Diagram 4: the learning loop)
~~~
            ┌──────────────────────────────┐
            │ 1. Initialise weights        │
            │    (small random values)     │
            └──────────────┬───────────────┘
                           ▼
            ┌──────────────────────────────┐
     ┌─────►│ 2. Present a training input x│
     │      └──────────────┬───────────────┘
     │                     ▼
     │      ┌──────────────────────────────┐
     │      │ 3. Compute output y          │
     │      │    (weighted sum + f)        │
     │      └──────────────┬───────────────┘
     │                     ▼
     │      ┌──────────────────────────────┐
     │      │ 4. Error = target t − y      │
     │      └──────────────┬───────────────┘
     │                     ▼
     │      ┌──────────────────────────────┐
     │      │ 5. Adjust weights to reduce  │
     │      │    the error (learning rule) │
     │      └──────────────┬───────────────┘
     │                     ▼
     │              ◇ error small enough? ◇
     │        no  ◄────────┴────────►  yes
     └────────┘                         ▼
                                 trained network:
                                 use it on new data
~~~

**Steps in words.**
1. **Initialise:** weights start as small random numbers, so the network knows nothing yet.
2. **Present an example:** an input pattern (say, the pixels of a "7") and its correct output (the label 7).
3. **Forward pass:** each neuron forms its weighted sum and applies its activation function; the output layer gives a guess.
4. **Measure the error:** compare the guess with the correct output.
5. **Update:** change each weight in proportion to how much it contributed to the error (the exact formula is the learning rule: Hebb, perceptron, delta, backpropagation, Units II-III).
6. **Repeat** over all examples (one pass = one **epoch**) until the error is small; then **freeze** the weights and use the network on new inputs.

This loop is the answer to "how can a machine solve a problem nobody can write rules for?": the rules are never written; they are *found* by the loop and stored as weights.

### 9. Worked example — why distributed knowledge survives damage and noise
Take one neuron with **10 inputs, every weight 0.1** and threshold **θ = 0.5** (it fires if y_in ≥ 0.5). Show it a pattern with all 10 features present (every xᵢ = 1). Then damage it, remove inputs, and add noise:

| Case | What changed | y_in = Σxᵢwᵢ | Fires? (y_in ≥ 0.5) |
|---|---|---|---|
| Intact | nothing | 1.0 | Yes |
| 1 weight destroyed | w₁ = 0 | 0.9 | Yes |
| 3 weights destroyed | w₁..w₃ = 0 | 0.7 | Yes |
| 5 weights destroyed | w₁..w₅ = 0 | 0.5 | Yes (just) |
| 6 weights destroyed | w₁..w₆ = 0 | 0.4 | No |
| 2 inputs missing | x₁ = x₂ = 0 | 0.8 | Yes |
| 4 inputs missing | x₁..x₄ = 0 | 0.6 | Yes |
| Noisy inputs | x = (0.8, 1.2, 0.9, 1, 1, 1.1, 0.7, 1, 1, 1) | 0.97 | Yes |

**Reading the table.** Because each weight carries only a tenth of the evidence, the neuron keeps the right answer until half of its connections are destroyed, and missing or noisy inputs only shift the sum slightly. A rule-based program written as "IF all 10 features are present THEN class A" fails as soon as **one** feature is missing. This is **graceful degradation**: performance falls slowly, not all at once.

> [!example] ✏️ Draw this (Diagram 5: graceful degradation vs brittle failure)
~~~
   (a) CONVENTIONAL PROGRAM  "IF all 10 features present"
   correct?
    yes ┤ ●
        │ │
    no  ┤ └───●───●───●───●───●───●
        └─┼───┼───┼───┼───┼───┼───┼──► faults
          0   1   2   3   4   5   6

   (b) ANN NEURON  (10 weights of 0.1, θ = 0.5)
   correct?
    yes ┤ ●───●───●───●───●───●
        │                     │
    no  ┤                     └───●
        └─┼───┼───┼───┼───┼───┼───┼──► destroyed weights
          0   1   2   3   4   5   6
~~~
Write under it: the program drops to failure after one fault; the ANN keeps working until a large part of the network is damaged.

### 10. Characteristics of an ANN
1. It is a **neurally inspired mathematical model**.
2. It has a **large number of interconnected processing elements** (neurons).
3. The **weighted interconnections hold the information** (knowledge).
4. It can **learn, recall and generalise** from training data by adjusting weights.
5. Its computing power comes from the **collective behaviour** of neurons; **no single neuron carries specific information**.
6. It is **parallel and distributed**, hence fault tolerant.

### 11. Types of problems that need ANNs

| Type of problem | What the network does | Example |
|---|---|---|
| Pattern recognition | Identifies a pattern in raw data | Handwriting, face, fingerprint |
| Classification | Assigns input to a class | Spam / not spam, disease / healthy |
| Prediction / forecasting | Estimates a future value | Load demand, stock price, weather |
| Clustering | Groups similar inputs without labels | Customer segmentation |
| Association / memory | Recalls a full pattern from a partial one | Recognising a partly hidden image (Unit IV) |
| Optimisation | Finds a good solution among many | Travelling-salesman problem |
| Control | Learns how to act | Robot arm, self-driving car |

### 12. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Learns without explicit rules | Needs a large amount of training data |
| Generalises to new inputs | Works as a "black box": hard to explain decisions |
| Fault tolerant | Training is slow and compute-heavy |
| Handles noisy, non-linear data | May reach a local minimum; no guarantee of best answer |
| Parallel, fast once trained | Network size and structure chosen by trial and error |

### 13. Applications (one line each)
- **Pattern recognition:** postal-code and cheque reading, face recognition.
- **Medicine:** diagnosis from scans and ECG.
- **Finance:** credit scoring, fraud detection.
- **Speech and language:** speech recognition, translation.
- **Control:** robots, autonomous vehicles.
- **IoT:** sensor anomaly detection, predictive maintenance, network intrusion detection.

### 14. Comparison: conventional computer vs ANN (always include a table)

| Basis | Conventional computer | ANN |
|---|---|---|
| Approach | Algorithmic (programmed) | Learns from examples |
| Processing | Sequential | Parallel |
| Memory | Localised, at addresses | Distributed in weights |
| Fault tolerance | Low | High |
| Noisy input | Fails | Handles well |
| Explanation of output | Easy | Difficult |
| Best for | Exact, rule-based tasks | Pattern-based tasks |

### 15. Conclusion
- ANNs are needed because many real-world problems have no explicit algorithm but can be learned from examples.
- Inspired by the brain, they offer learning, generalisation, fault tolerance, noise robustness and parallelism that conventional computers lack.
- They do not replace conventional computers: exact, rule-based tasks are still best done by programs.
- Together, the two complement each other, which is why ANNs are central to modern AI.

---

## Part C — The 7-mark answer (about 3.5-4 pages)

**Likely 7-mark question:** "What is an Artificial Neural Network? Explain the need for ANNs and how they overcome the limitations of conventional computers." [predicted]

*Page plan: Page 1: introduction, definition, Diagram 1 (basic ANN) · Page 2: limitations of conventional computers, Diagram 2 (programming vs learning), brain vs computer table · Page 3: need of ANN (6 points), AND/OR example, learning loop with Diagram 3 · Page 3½–4: advantages and limitations table, conclusion.*

### 1. Introduction
Conventional computers are extremely fast at arithmetic and at following written instructions, yet a small child beats them at recognising faces, voices and handwriting. Such tasks have no step-by-step algorithm that can be written down; they are learned from experience. The human brain does them with about 10¹¹ slow neurons working in parallel. Artificial Neural Networks (ANNs) copy this design so that a machine can learn such tasks from examples.

### 2. Definition
> [!note] Definition
> An **Artificial Neural Network (ANN)** is an information-processing system made of a large number of simple, highly interconnected processing elements called **neurons**, working in parallel. Each connection carries a **weight**, the knowledge of the network is stored in these weights, and the network **learns** a task from examples by adjusting them instead of being explicitly programmed.

### 3. Diagram 1: basic structure of an ANN
> [!example] ✏️ Draw this
~~~
   INPUT LAYER          HIDDEN LAYER          OUTPUT LAYER
     ( x₁ ) ──w──┬────► ( Z₁ ) ──v──┬────► ( Y₁ ) ──► output
                  ╲    ╱              ╲    ╱
                   ╲  ╱   weights      ╲  ╱   weights
                    ╳     wᵢⱼ           ╳     vⱼₖ
                   ╱  ╲                ╱  ╲
     ( x₂ ) ──w──┴────► ( Z₂ ) ──v──┴────► ( Y₂ ) ──► output
   receives data      extracts features     gives the answer
~~~
The input layer receives the data, the hidden layer extracts features, and the output layer gives the result. Every arrow carries a weight that is learned.

### 4. Limitations of conventional computers (the problem)
1. **Must be programmed:** a von Neumann computer needs an explicit algorithm; for faces or handwriting no such rule can be written.
2. **Rule explosion:** rules for a handwritten "7" (a top bar plus a diagonal) fail for slanted, crossed or smudged 7s, and every patch adds conflicting rules.
3. **Sequential processing:** one instruction at a time through a single CPU–memory channel (the von Neumann bottleneck).
4. **Brittle and exact:** one wrong bit or one noisy input value can break the program, and it cannot learn on its own.

> [!example] ✏️ Draw this (Diagram 2: programming vs learning)
~~~
   CONVENTIONAL PROGRAM                 NEURAL NETWORK
   rules + data                         examples (input + correct output)
        │                                       │
        ▼                                       ▼
   ┌──────────┐                        ┌─────────────────────┐
   │ program  │                        │ learning rule        │
   └────┬─────┘                        │ adjusts the weights  │
        ▼                              └──────────┬──────────┘
     answers                    new data ──► trained network ──► answers
~~~
A program needs the rules as input; a neural network produces the rules (as weights) from examples.

### 5. Inspiration from the brain

| Feature | Human brain | Conventional computer |
|---|---|---|
| Processing elements | ~10¹¹ neurons | One to a few thousand cores |
| Speed of one element | Slow, ~1 ms | Fast, ~1 ns |
| Processing style | Massively parallel | Mostly sequential |
| Knowledge stored in | Synapse strengths | Memory addresses |
| Learning | From examples | Programmed |
| Fault tolerance | High | Low |

**100-step argument:** a neuron needs about 1 ms per step, yet we recognise a face in about 0.1 s, so the brain gets only about 100 sequential steps. It must therefore work massively in parallel. An ANN copies this: many simple units, weighted connections and learning by changing the connections.

### 6. Need of ANN — the main points
1. **Learning from examples:** no algorithm is needed; the weights are adjusted until outputs match the targets, and the network can be retrained when conditions change (e.g. new fraud patterns).
2. **Non-linear mapping:** non-linear activation functions let a network model curved relationships such as house price versus area, location and age together.
3. **Generalisation:** it learns a decision boundary, not a lookup table, so it handles unseen inputs (handwriting of a new person).
4. **Fault tolerance:** knowledge is spread over many weights, so damage to a few weights lowers accuracy slightly instead of causing failure.
5. **Robustness to noise:** a few wrong or missing inputs change the weighted sum only a little, so a smudged character is still recognised.
6. **Parallelism and speed:** all neurons of a layer compute at once, so a trained network answers in real time on parallel hardware (GPUs, VLSI chips).

**Knowledge lives in the numbers.** One neuron with weights (1, 1) computes AND with bias −1.5 and OR with bias −0.5 (output 1 if w₁x₁ + w₂x₂ + b ≥ 0):

| x₁ | x₂ | b = −1.5 → AND | b = −0.5 → OR |
|---|---|---|---|
| 0 | 0 | −1.5 → 0 | −0.5 → 0 |
| 0 | 1 | −0.5 → 0 | 0.5 → 1 |
| 1 | 0 | −0.5 → 0 | 0.5 → 1 |
| 1 | 1 | 0.5 → 1 | 1.5 → 1 |

No code changed, only one number; that is why learning (finding numbers) can be automated.

**How the network finds those numbers (the learning loop).** It starts with small random weights, computes an output for a training example, compares it with the correct output, and changes each weight slightly to reduce the error. One pass over all examples is an epoch; the loop repeats until the error is small, and then the weights are frozen and used on new data.

> [!example] ✏️ Draw this (Diagram 3: the learning loop)
~~~
   initialise weights (random)
            │
            ▼
   ┌──► present example (x, target t)
   │        │
   │        ▼
   │    compute output y ──► error = t − y
   │                              │
   │                              ▼
   │                  adjust weights to reduce error
   │                              │
   │        no                    ▼
   └─────────────── ◇ error small enough? ◇
                                  │ yes
                                  ▼
                     trained network → new data → answers
~~~
Label each box; the "no" arrow back to the top is the repetition over epochs.

### 7. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Learns without explicit rules | Needs a large amount of training data |
| Generalises to new inputs | "Black box": decisions are hard to explain |
| Fault tolerant and noise robust | Training is slow and compute-heavy |
| Models non-linear relations | May stop at a local minimum |
| Parallel and fast once trained | Size and structure chosen by trial and error |

### 8. Conclusion
ANNs are needed because many real problems have no explicit algorithm but plenty of examples. By learning weights from data they gain generalisation, fault tolerance, noise robustness and parallelism that conventional computers lack. They complement, not replace, conventional programs, which remain best for exact, rule-based tasks.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker: **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) Define Artificial Neural Network.
**Definition.** An **Artificial Neural Network (ANN)** is an information-processing system inspired by the human brain. It consists of a large number of simple processing elements called neurons, connected by weighted links and working in parallel. It learns a task from examples by adjusting these weights instead of being explicitly programmed.

**Explanation.** Each neuron receives several inputs, multiplies each input by the weight of its connection, adds the products together with a bias, and passes the sum through an activation function to produce its output. Neurons are arranged in layers: an input layer that receives data, one or more hidden layers that extract features, and an output layer that gives the answer. During training a learning rule compares the output with the correct answer and changes the weights to reduce the error, so the knowledge of the network ends up stored in its weights.

~~~
   x₁ ──(w₁)──┐
   x₂ ──(w₂)──┼──► [ Σ + b ] ──► [ f ] ──► y
   x₃ ──(w₃)──┘     summing      activation
~~~

**Key points.**
- Made of many simple, interconnected neurons that work in parallel.
- Knowledge is stored in the connection weights, not in a program.
- Learns from examples and generalises to inputs it has never seen.
- Tolerant of noise and of damage to a few neurons.

**Example.** A network trained on thousands of scanned postal codes learns to read the handwritten digits of people who were never in its training set.

**Conclusion.** An ANN is a brain-inspired, learning, parallel computing model.

### (b) Why do we need ANNs? / What is the need of ANN?
**Definition.** The need for ANNs arises because many real-world problems, such as recognising faces, speech or handwriting and detecting fraud, have **no explicit algorithm** that can be programmed, while examples of correct answers are easy to collect.

**Explanation.** A conventional computer must be told every step in advance, works one instruction at a time, and fails when its input is noisy or incomplete. Writing rules for perception tasks leads to rule explosion: every new rule for a handwritten "7" is broken by some real 7. The brain solves such tasks by learning from experience with many slow neurons working in parallel. An ANN copies this approach, so it can be trained on examples instead of being programmed.

Draw the comparison table from §14 (first 3–4 rows: approach, processing, memory, fault tolerance).

**Needs that ANNs fulfil.**
- **Learning and adaptation** from data; retraining when conditions change.
- **Generalisation** to unseen inputs.
- **Fault tolerance and robustness** to noisy or missing data.
- **Non-linear mapping and parallel processing** for real-time answers.

~~~
   no rule can be written ──► collect examples ──► train ANN ──► answers
~~~

**Example.** Fraud patterns change every few months; a fraud-detection network is retrained on recent transactions instead of a programmer rewriting hundreds of rules.

**Conclusion.** ANNs are needed for pattern-based problems where examples exist but rules do not.

### (c) List the characteristics of an ANN.
**Definition.** The characteristics of an ANN are the properties that make it behave like a brain rather than like a programmed computer: its behaviour comes from many simple neurons working together, not from written instructions.

**Explanation.** Because knowledge is spread across thousands of weights, no single neuron is essential; because neurons in a layer are independent, they compute at the same time; and because weights can be changed by a learning rule, the network improves with experience. These three facts produce the characteristics below.

1. **Neurally inspired mathematical model** of the brain.
2. **Large number of interconnected processing elements** (neurons).
3. **Weighted interconnections hold the knowledge.**
4. **Ability to learn, recall and generalise** by adjusting the weights.
5. **Collective behaviour:** no single neuron carries specific information, so the network is fault tolerant.
6. **Parallel and distributed processing**, giving speed once trained.

~~~
   many neurons ──► weighted links ──► learning ──► generalisation
   (parallel)       (knowledge)        (adjust w)    (new inputs)
~~~

**Key points.**
- Every characteristic follows from storing knowledge in weights.
- Distributed storage gives graceful degradation, not sudden failure.
- Parallelism suits GPUs and VLSI hardware.

**Example.** If a few neurons of a trained digit-recognition network are damaged, it still recognises most digits correctly, only slightly less accurately.

**Conclusion.** An ANN is parallel, distributed, adaptive and fault tolerant by design.

### (d) Differentiate a conventional computer and an ANN.
**Definition.** A **conventional (von Neumann) computer** solves a problem by executing a stored program one instruction at a time. An **ANN** solves a problem by learning from examples with many neurons that work in parallel and store knowledge in weights.

**Explanation.** The two differ in where knowledge lives and how it is obtained. In a computer, knowledge is the program written by a person and data stored at fixed addresses; a single wrong bit can stop it. In an ANN, knowledge is spread across the weights learned from data; damage or noise only lowers accuracy a little. This makes the computer ideal for exact, rule-based work and the ANN ideal for recognition and prediction.

| Basis | Conventional computer | ANN |
|---|---|---|
| How it gets its knowledge | Written program (algorithm) | Learned from examples |
| Order of work | Sequential, one CPU step at a time | Parallel, all neurons of a layer at once |
| Where memory is | Localised at addresses | Distributed over the weights |
| Effect of damage or noise | Fails or crashes | Degrades gracefully |
| Explaining an output | Easy (trace the code) | Difficult (black box) |
| Best suited to | Exact calculations, logic | Pattern recognition, prediction |

**Key points.**
- A computer needs rules; an ANN needs data.
- Computer is brittle; ANN is fault tolerant.
- Each is best at a different class of problem.

**Example.** Interest calculation in a bank is done by a program; recognising the signature on a cheque is done by an ANN.

**Conclusion.** Conventional computers suit rule-based tasks; ANNs suit pattern-based tasks learned from data.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Eight need-points × 3 lines + 3 diagrams + 2 tables is what fills 4–5 pages for a 14-marker.

## Check your understanding
1. A smudge changes 5 of the 784 pixels of a handwritten "7". Why is a trained ANN likely to still answer "7", while a rule that checks for "a horizontal top stroke" may fail?
   *Hint:* how much can 5 small changes move a weighted sum of 784 terms, compared with flipping one yes/no condition?
2. Fault tolerance is not a feature someone designed into ANNs separately. What property of how ANNs store knowledge makes it automatic?
   *Hint:* compare losing one memory address in a computer with losing one weight out of thousands.
3. If ANNs are so capable, why would a bank still compute interest with an ordinary program rather than a neural network?
   *Hint:* think about exactness, explainability, and whether a rule already exists.

> [!tip] Remember (last-minute)
> - Definition: simple interconnected neurons, weighted links, parallel, learns from examples.
> - Conventional limits: programmed, rule explosion, sequential (von Neumann bottleneck), brittle, exact input, can't learn.
> - 100-step rule ⇒ brain is massively parallel.
> - 8 needs: learning · non-linearity · generalisation · fault tolerance · noise robustness · parallelism/speed · no model needed · knowledge in weights.
> - Always draw: basic ANN, von Neumann, programming vs learning. Always add: comparison table + conclusion.

---
Next: [[NN-U1-02 Biological Neurons and Memory]] · [[NN-U1 - Quick Revision]]
