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

*Page plan: Page 1: introduction, definition, Diagram 1 (phases) · Page 2: Phase 1 birth and Phase 2 early success · Page 3: Phase 3 decline with Diagram 2 (XOR), Phase 4 revival · Page 4: Phases 5-6, timeline table · Page 5: decline vs revival, early vs modern, characteristics, Diagram 3 (fixed to learned), generations table · Page 6: applications: definition, Diagram 4 (task tree), applications 1-8 · Page 7: why ANNs fit, fraud-detection example, IoT table, Diagram 5 (pipeline) · Page 7½-8: advantages/limitations, comparison table, overall conclusion.*

### Part A: Evolution of neural networks

#### 1. Introduction
The idea of building machines that learn like the brain is about 80 years old. Its history is not a straight line: periods of high hopes were followed by periods of disappointment when a limit was discovered. Each decline was caused by a **limitation** (for example, XOR), and each revival by a **solution** to that limitation (for example, training hidden layers). The syllabus itself follows this order: MP neuron, Hebb, perceptron, Adaline, backpropagation, associative memories.

#### 2. Definition
> [!note] Definition
> The **evolution of neural networks** is the sequence of models and learning methods from the McCulloch-Pitts neuron (1943) to deep learning, through phases of enthusiasm, decline ("AI winter") and revival, each triggered by a key result.

#### 3. Diagram 1: phases of evolution
> [!example] Draw this (Diagram 1)
~~~
   1943–1958   BIRTH            MP neuron, Hebb rule
       │
       ▼
   1958–1969   EARLY SUCCESS    Perceptron, Adaline
       │
       ▼
   1969–1982   DECLINE          "Perceptrons": single layer can't do XOR
       │
       ▼
   1982–1986   REVIVAL          Hopfield net, backpropagation
       │
       ▼
   1986–2006   GROWTH           MLPs, CNNs, LSTM, associative memories
       │
       ▼
   2006–now    DEEP LEARNING    GPUs + big data + deep nets
~~~

#### 4. Phase 1: Birth (1943-1958)
1. **1943, McCulloch & Pitts:** neurophysiologist Warren McCulloch and logician Walter Pitts proposed the first mathematical neuron: binary inputs, fixed weights and a threshold. They showed that networks of such neurons can compute any logical function.
2. **1949, Donald Hebb:** in *The Organization of Behavior* he proposed that a connection strengthens when the two neurons fire together. This was the first **learning rule**, Δw = x·y.
3. **1950s:** early computer simulations tested these ideas; the field of artificial intelligence was named at the Dartmouth conference (1956).

#### 5. Phase 2: Early success (1958-1969)
1. **1958, Frank Rosenblatt, the perceptron:** a network with **adjustable weights** that learns from its errors, built in hardware (the Mark I Perceptron) to recognise simple visual patterns. In 1962 he proved the **perceptron convergence theorem**: if a solution exists, the rule finds it in a finite number of steps.
2. **1960, Widrow & Hoff, Adaline:** a linear neuron trained with the **LMS (delta) rule**, which minimises squared error. **Madaline** (many Adalines) followed. Adaline filters cancelled echo on telephone lines, one of the first commercial uses of neural networks.
3. **Mood:** great optimism; perceptrons were expected soon to recognise speech and translate languages.

#### 6. Phase 3: Decline (1969-1982)
1. **1969, Minsky & Papert, *Perceptrons*:** proved that a **single-layer** perceptron can solve only **linearly separable** problems; the simple **XOR** function cannot be computed.
2. They doubted that multilayer networks could be trained, since no method for training hidden layers was known.
3. **Result:** funding moved away from neural networks for over a decade (the "AI winter" for NNs).
4. **Work that continued quietly:** Kohonen and Anderson (1972) built correlation-matrix **associative memories**; Werbos (1974) described **backpropagation** in his PhD thesis, unnoticed at the time; Grossberg (from 1976) developed adaptive resonance ideas.

> [!example] Draw this (Diagram 2: why XOR stopped the field)
~~~
   x₂
   1 ┤ ●(0,1)=1   ○(1,1)=0     AND, OR: one straight line separates  ✔
     │                         XOR    : 1s on one diagonal, 0s on the
   0 ┤ ○(0,0)=0   ●(1,0)=1              other → no single line works ✘
     └──┼──────────┼── x₁
        0          1
~~~

#### 7. Phase 4: Revival (1982-1986)
1. **1982, John Hopfield:** a **recurrent** network with an **energy function**; patterns are stored as energy minima and recalled from noisy versions. A respected physicist's work made the field credible again.
2. **1985, Ackley, Hinton & Sejnowski:** the Boltzmann machine, which could learn with hidden units.
3. **1986, Rumelhart, Hinton & Williams:** popularised **backpropagation**, which trains **hidden layers** by sending the error backwards with the chain rule. This solved exactly the problem Minsky and Papert had raised: XOR becomes easy for a two-layer network.

#### 8. Phase 5: Growth (1986-2006) and Phase 6: Deep learning (2006-now)
1. **1988, Kosko:** Bidirectional Associative Memory (BAM). **1989-1998, LeCun:** convolutional networks (LeNet) read handwritten digits on cheques and postal codes. **1997, Hochreiter & Schmidhuber:** LSTM for long sequences.
2. **2006, Hinton et al.:** deep belief networks trained layer by layer; the term **deep learning** spreads.
3. **2012, AlexNet (Krizhevsky, Sutskever & Hinton):** a deep convolutional network trained on GPUs won the ImageNet competition by a large margin and started the modern boom (speech, translation, self-driving perception, large language models).
4. **Three enablers:** big data, GPU computing power, and better methods (ReLU, dropout, better initialisation).

#### 9. Timeline table

| Year | Who | Contribution | Why it mattered |
|---|---|---|---|
| 1943 | McCulloch & Pitts | MP neuron | Threshold units compute logic |
| 1949 | Hebb | Hebbian learning | First learning rule |
| 1958 | Rosenblatt | Perceptron (convergence proof 1962) | First trainable net |
| 1960 | Widrow & Hoff | Adaline/Madaline, LMS rule | Adaptive filters (phone echo) |
| 1969 | Minsky & Papert | *Perceptrons*: no XOR | Funding collapsed |
| 1972 | Kohonen; Anderson | Associative memory | Basis of Unit IV |
| 1974 | Werbos | Backprop in PhD thesis | Unnoticed then |
| 1982 | Hopfield | Recurrent net with energy | Revival |
| 1986 | Rumelhart, Hinton & Williams | Backprop popularised | Multilayer nets trainable |
| 1988 | Kosko | BAM | Unit IV |
| 1989-98 | LeCun et al. | CNN (LeNet) | Digit recognition |
| 1997 | Hochreiter & Schmidhuber | LSTM | Sequences |
| 2006 | Hinton et al. | Deep belief nets | "Deep learning" |
| 2012 | Krizhevsky, Sutskever & Hinton | AlexNet on GPUs | Deep-learning boom |

#### 10. Reasons for decline and revival

| Decline (1969) | Revival (1982-86) |
|---|---|
| Single layer cannot solve XOR | Hidden layers solve XOR |
| No method to train hidden layers | Backpropagation trains them |
| Slow computers | Faster computers |
| Overpromising | Clear theory (Hopfield energy, backprop maths) |

#### 11. Comparison: early vs modern networks

| Basis | Early (1943-1969) | Modern (2006-now) |
|---|---|---|
| Layers | One | Many (deep) |
| Learning | None / perceptron rule | Backprop with variants |
| Data | Tiny, hand-made | Millions of examples |
| Hardware | Custom circuits, slow computers | GPUs, TPUs |
| Problems | Logic, simple patterns | Vision, speech, language |

**Characteristics of the evolution.**
1. **Cyclic:** hype → limitation → decline → fix → revival. Each "winter" ended when someone solved the exact problem that caused it.
2. **Driven by limitations:** XOR led to hidden layers; slow training and vanishing gradients led to ReLU, better initialisation and GPUs.
3. **Driven by hardware and data:** the backprop maths of 1986 only became world-changing in 2012, when GPUs and millions of labelled images arrived.
4. **Interdisciplinary:** neuroscience (McCulloch, Hebb), psychology (Rosenblatt, Rumelhart), engineering (Widrow), physics (Hopfield) and computer science all contributed.
5. **From fixed to learned:** each generation let the machine learn one more thing that people used to set by hand.

> [!example] Draw this (Diagram 3: from fixed to learned)
~~~
  MP neuron (1943)      Perceptron / Adaline      MLP + backprop (1986)      Deep learning (2006+)
  weights fixed    ──►  one layer of weights ──►  hidden layers learned ──►  features learned
  by the designer       learned from errors       (solves XOR)               automatically from raw data
~~~

| Generation | Strength | Limitation (which caused the next step) |
|---|---|---|
| MP neuron | Showed neurons compute logic | No learning |
| Perceptron / Adaline | Learn from data | Linearly separable only (no XOR) |
| MLP + backprop | Any non-linear mapping | Slow, local minima, needs data |
| Deep learning | Learns features automatically, very accurate | Huge data and compute; black box |

**Conclusion of Part A.** The field grew from fixed-weight logic neurons to learned single layers, then learned multilayer and deep networks; it fell when the XOR limit was proved and rose again when backpropagation trained hidden layers.

### Part B: Applications of Artificial Neural Networks

#### 12. Introduction and definition
ANNs learn input-output relationships from examples, generalise to new inputs, tolerate noise and work in parallel. These properties make them useful wherever data is plentiful but rules are hard to write.

> [!note] Definition
> **Applications of ANN** are the real-world uses of neural networks wherever a task needs **pattern recognition, classification, prediction, optimisation, control or association** from complex, noisy, non-linear data that resists explicit rules.

> [!example] Draw this (Diagram 4: applications by task type)
~~~
                         APPLICATIONS OF ANN
                                 │
    ┌──────────────┬─────────────┼─────────────┬──────────────┬──────────────┐
    ▼              ▼             ▼             ▼              ▼              ▼
 RECOGNITION  CLASSIFICATION  PREDICTION  OPTIMISATION     CONTROL      ASSOCIATION
 handwriting  spam / not spam  load demand  travelling     robot arm    recall a full
 face, voice  disease / not    stock price  salesman       self-driving pattern from a
 fingerprint  fraud / genuine  weather      scheduling     process ctrl noisy one
~~~

#### 13. Applications in detail (field → input → output → why ANN)
1. **Pattern recognition:** image pixels → which character or person. Too much variation for rules; ANNs learn from examples. *Example:* reading PIN codes and cheque amounts, face unlock.
2. **Speech recognition:** sound features → words or speaker. Speech varies with accent and speed. *Example:* voice assistants, voice typing.
3. **Medical diagnosis:** scans, ECG/EEG, test results → disease present or absent. Learns subtle patterns from thousands of past cases. *Example:* diabetic retinopathy from eye images, abnormal heartbeats from ECG.
4. **Finance:** transaction and customer data → fraud probability, credit score. Patterns are non-linear and keep changing, so the net is retrained. *Example:* card-fraud alerts.
5. **Control and robotics:** sensor readings → motor command. Learns the control mapping without an exact model. *Example:* robot arm grasping, lane keeping, chemical process control.
6. **Signal processing:** noisy signal → cleaned signal. *Example:* Adaline filters cancel echo on telephone lines.
7. **Optimisation:** a Hopfield network settles into a low-energy state that represents a good solution. *Example:* travelling-salesman problem, job scheduling.
8. **Language and association:** text → translation, sentiment; noisy pattern → complete stored pattern (auto-associative nets, BAM).

**Why ANNs fit these applications (the properties each one uses).**
1. **Learning from examples:** no rules are needed, only labelled data (handwriting, diagnosis).
2. **Generalisation:** new handwriting, new voices and new transactions are handled correctly.
3. **Non-linear mapping:** real relationships, such as load against temperature and time of day, are not straight lines.
4. **Noise tolerance:** smudged images and noisy sensors change the weighted sum only a little.
5. **Adaptivity:** retraining on recent data follows changing fraud tactics or machine wear.
6. **Speed once trained:** a forward pass is only multiply-and-add, so a fraud check takes milliseconds.

**Worked example: credit-card fraud detection.**

| Stage | Detail |
|---|---|
| Inputs | Amount, location, time of day, merchant type, distance from last transaction |
| Training data | Past transactions labelled fraud / genuine |
| Network | Multilayer feedforward, sigmoid output |
| Output | Fraud probability between 0 and 1 (alert above a chosen level) |
| Why ANN | Learns **combinations** (large amount + new city + 3 a.m.) that no single rule catches |
| Maintenance | Retrained on recent data as fraudsters change tactics |

#### 14. IoT applications

| IoT application | Input data | Network output | Why ANN |
|---|---|---|---|
| Sensor anomaly detection | Temperature, vibration, current over time | Normal / abnormal | Learns "normal", flags deviations |
| Predictive maintenance | Vibration, temperature, run hours | Service needed | Non-linear wear patterns |
| Intrusion detection | Traffic features from devices | Attack / normal | New attacks, noisy traffic |
| Smart energy | Past load, weather, time | Next-hour demand | Seasonal, non-linear load |

> [!example] Draw this (Diagram 5: how an ANN application is built)
~~~
  COLLECT data ──► PRE-PROCESS ──► TRAIN ANN ──► TEST on unseen ──► DEPLOY
   (labels)        clean, scale    adjust w      data              new inputs
                                      ▲                               │
                                      └──── retrain when data changes ┘
~~~

#### 15. Advantages and limitations in applications

| Advantages | Limitations |
|---|---|
| No explicit rules needed | Needs lots of labelled data |
| Generalises to new cases | Black box: hard to explain (medicine, loans) |
| Handles noise and non-linearity | Slow, compute-heavy training |
| Fast once trained | Architecture chosen by trial and error |

**When not to use an ANN:** when exact rules exist (payroll, tax), when data is very scarce, or when every decision must be explained.

#### 16. Comparison of application areas

| Field | Task type | Typical network | Example |
|---|---|---|---|
| Pattern recognition | Recognition | Multilayer / CNN | Handwritten digits |
| Medicine | Classification | Multilayer feedforward | ECG abnormality |
| Finance | Classification / prediction | Multilayer feedforward | Fraud detection |
| Control | Control | Feedforward / recurrent | Robot arm |
| Signal processing | Filtering | Adaline | Echo cancelling |
| Optimisation | Optimisation | Hopfield | TSP |
| Memory | Association | Auto-associative, BAM | Noisy pattern recall |

#### 17. Overall conclusion
Neural networks evolved from the 1943 MP neuron through the perceptron and Adaline to multilayer and deep networks, falling after the XOR result and rising again with Hopfield nets and backpropagation. The same learning, generalisation and noise tolerance that drove this evolution explain their applications today: recognition, diagnosis, finance, control, signal processing, optimisation, IoT and memory.

---

## Q3 What is ANN? Need of ANN. Function of a single neuron (14 marks)

> [!question] Q3 · Unit I · 14 marks (exact wording from the paper)
> What is ANN? Why need of Artificial Neural Network? Also explain function of a single Neuron.

*Page plan: Page 1: introduction, definition of ANN, Diagram 1 (layered ANN), characteristics · Page 2: limitations of conventional computers with Diagram 2 (von Neumann), brain vs computer table · Page 3: need of ANN, points 1-8, AND/OR table · Page 4: Diagram 3 (programming vs learning), types of problems, advantages/limitations · Page 5: single neuron: Diagram 4 (labelled neuron), parts table · Page 6: how a neuron fires, Diagram 5 (action potential), worked illustration · Page 7: key properties, types of neurons · Page 7½-8: artificial neuron with Diagram 6 and worked example, comparison table, overall conclusion.*

### Part A: What is ANN?

#### 1. Introduction
Computers are very fast at arithmetic and at following instructions, yet a small child beats them at recognising faces, voices and handwriting. Such tasks have no explicit step-by-step algorithm; they are learned from experience. The human brain does them with about 10¹¹ slow neurons working in parallel and storing knowledge in about 10¹⁴-10¹⁵ synaptic connections. Artificial Neural Networks copy this structure.

#### 2. Definition
> [!note] Definition
> An **Artificial Neural Network (ANN)** is an information-processing system made of a large number of simple, highly interconnected processing elements called **neurons**, which work in parallel. Each connection has a **weight**, and the knowledge of the network is stored in these weights. The network **learns** a task from examples by adjusting its weights, instead of being explicitly programmed.

Haykin: "A neural network is a massively parallel distributed processor made up of simple processing units that has a natural propensity for storing experiential knowledge and making it available for use."

#### 3. Diagram 1: basic structure of an ANN
> [!example] Draw this (Diagram 1)
~~~
     INPUT LAYER            HIDDEN LAYER            OUTPUT LAYER
        ( x₁ ) ────────┬─────► ( Z₁ ) ────────┬─────► ( Y₁ ) ──► output 1
                       ╲      ╱                ╲      ╱
                        ╲    ╱  weights wᵢⱼ     ╲    ╱  weights vⱼₖ
                         ╲  ╱                    ╲  ╱
                          ╳                        ╳
                         ╱  ╲                    ╱  ╲
        ( x₂ ) ────────┴─────► ( Z₂ ) ────────┴─────► ( Y₂ ) ──► output 2
   receives data          extracts features         gives the result
~~~
The input layer receives data, the hidden layer extracts features, the output layer gives the answer; every arrow carries a weight that is learned.

#### 4. Characteristics of an ANN
1. A **neurally inspired mathematical model** of the brain.
2. A **large number of interconnected processing elements** (neurons).
3. The **weighted interconnections hold the knowledge**.
4. It can **learn, recall and generalise** by adjusting its weights.
5. **Collective behaviour:** no single neuron carries specific information, so it is **fault tolerant**.
6. **Parallel and distributed** processing, fast once trained.

### Part B: Why do we need ANNs?

#### 5. Limitations of conventional computers (the problem)
> [!example] Draw this (Diagram 2: the von Neumann bottleneck)
~~~
   ┌──────────┐   one instruction / data   ┌──────────┐
   │   CPU    │◄──────────────────────────►│  MEMORY  │
   │ one step │      item at a time        │ program  │
   │ at a time│        (the bus)           │ + data   │
   └──────────┘                            └──────────┘
        ▲
        │  every step written in advance by a programmer
~~~
- **Must be programmed:** a von Neumann computer needs an explicit algorithm; for handwriting or faces no rule can be written.
- **Rule explosion:** rules for a handwritten "7" (top bar + diagonal) fail for slanted, crossed or smudged 7s; each fix adds conflicting rules.
- **Sequential:** one instruction at a time through one CPU-memory channel (the **von Neumann bottleneck**).
- **Brittle and exact:** one wrong bit can crash a program; noisy or incomplete input breaks it.
- **Cannot learn:** behaviour changes only when a programmer rewrites the code.

| Feature | Human brain | Conventional computer |
|---|---|---|
| Processing elements | ~10¹¹ neurons | One to a few thousand cores |
| Speed of one element | Slow: ~1 ms | Fast: ~1 ns |
| Processing style | Massively parallel | Mostly sequential |
| Knowledge stored in | Synapse strengths | Memory addresses |
| Learning | From examples | Programmed |
| Fault tolerance | High | Low |

**100-step argument (Feldman & Ballard, 1982):** a neuron needs ~1 ms per step, yet we recognise a face in ~0.1 s, so the brain gets only about 100 sequential steps; it must work **massively in parallel**. An ANN copies this design.

#### 6. Need of ANN: the main points
1. **Learning from examples (adaptivity):** no algorithm is needed; the net adjusts its weights from inputs with correct outputs and is retrained when conditions change (e.g. fraud patterns).
2. **Non-linear mapping:** non-linear activations let a network approximate complex input-output relations (e.g. house price from area, location and age together).
3. **Generalisation:** correct outputs for unseen inputs, because it learns a boundary, not a lookup table.
4. **Fault tolerance:** knowledge is spread over many weights; damage lowers accuracy slightly instead of causing failure.
5. **Robustness to noise:** a few wrong inputs change the weighted sum only a little (smudged characters).
6. **Parallelism and speed:** all neurons in a layer compute at once; suits GPUs and VLSI chips.
7. **No mathematical model needed:** the net builds its own model from data (process or robot control).
8. **Knowledge in weights:** the same neuron does different jobs by changing numbers; weights (1, 1) with bias −1.5 give AND, with bias −0.5 give OR.

| x₁ | x₂ | b = −1.5 → AND | b = −0.5 → OR |
|---|---|---|---|
| 0 | 0 | −1.5 → 0 | −0.5 → 0 |
| 0 | 1 | −0.5 → 0 | 0.5 → 1 |
| 1 | 0 | −0.5 → 0 | 0.5 → 1 |
| 1 | 1 | 0.5 → 1 | 1.5 → 1 |

> [!example] Draw this (Diagram 3: conventional programming vs neural network)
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
                                       trained network (rules now hidden
                                       in the weights) ──► new data ──► answers
~~~
A program needs the rules as input; a neural network produces the rules (as weights) from examples.

**Types of problems that need ANNs.**

| Type of problem | What the network does | Example |
|---|---|---|
| Pattern recognition | Identifies a pattern in raw data | Handwriting, face, fingerprint |
| Classification | Assigns input to a class | Spam / not spam, disease / healthy |
| Prediction | Estimates a future value | Load demand, weather |
| Clustering | Groups similar inputs without labels | Customer segmentation |
| Association / memory | Recalls a full pattern from a partial one | Partly hidden character (Unit IV) |
| Optimisation | Finds a good solution among many | Travelling-salesman problem |
| Control | Learns how to act | Robot arm, self-driving car |

**Advantages and limitations of ANNs.**

| Advantages | Limitations |
|---|---|
| Learns without explicit rules | Needs a large amount of training data |
| Generalises to new inputs | "Black box": hard to explain decisions |
| Fault tolerant; handles noisy, non-linear data | Training is slow and compute-heavy |
| Parallel, fast once trained | Structure chosen by trial and error |

**Conclusion of Part B.** ANNs are needed for pattern-based problems where examples exist but rules do not; exact, rule-based tasks are still best done by ordinary programs.

### Part C: Function of a single neuron

#### 7. Definition and structure
> [!note] Definition
> A **biological neuron** is a nerve cell that receives signals from other neurons through its **dendrites**, sums them in its **soma**, and, if the sum exceeds a **threshold** at the **axon hillock**, fires an all-or-none **action potential** that travels along its **axon** to other neurons through **synapses**.

> [!example] Draw this (Diagram 4: structure of a biological neuron)
~~~
                 DENDRITES (receive inputs)
              ╲   ╲  │  ╱   ╱
                ┌───────────┐
   dendrites ───│   SOMA    │───  dendrites
                │ (nucleus) │
                └─────┬─────┘
                      ▼  AXON HILLOCK (threshold, spike starts here)
                   ┌──╨──┐  MYELIN SHEATH (speeds the signal)
                   └──╥──┘
                      ║   AXON (carries output spike)
                ╱─────╨─────╲
              ▷|     ▷|      ▷|    AXON TERMINALS → SYNAPSES
~~~

| Part | Function | ANN equivalent |
|---|---|---|
| Dendrites | Receive signals from thousands of neurons | Inputs x₁ … xₙ |
| Synapse | Junction whose strength scales the signal (excitatory / inhibitory) | Weights wᵢ (+ / −) |
| Soma | **Sums** incoming signals over space and time | Summing junction Σ |
| Axon hillock | **Compares** the sum with the threshold; starts the spike | Threshold θ / activation f |
| Axon and terminals | **Carry** the spike to many neurons | Output y |

#### 8. How a single neuron works (function, step by step)
1. **Resting potential:** with no input the inside is about **−70 mV**.
2. **Input:** at each synapse, an **excitatory** input raises the voltage slightly; an **inhibitory** input lowers it.
3. **Summation:** the soma adds the changes: **spatial** (different synapses at the same time) and **temporal** (one synapse, inputs in quick succession).
4. **Threshold check:** if the hillock reaches about **−55 mV**, the neuron fires; otherwise it stays quiet.
5. **Action potential:** Na⁺ rushes in and the voltage shoots to about **+30 mV**, then K⁺ flows out and it falls back, briefly below −70 mV.
6. **Propagation and transmission:** the spike travels down the axon without losing size and releases neurotransmitter at the synapses.

> [!example] Draw this (Diagram 5: the action potential)
~~~
  voltage (mV)
   +30 ┤              ●  peak
       │             ╱ ╲   repolarisation (K⁺ out)
     0 ┤            ╱   ╲
       │  depolarisation ╲
   −55 ┤- - - - - ●- - - -╲- - - - - -  THRESHOLD
   −70 ┤━━━━━━━━━╱         ╲_____╱━━━━  RESTING
       │                 hyperpolarisation (refractory)
       └──────────────────────────────► time (≈ 1–2 ms)
~~~
The spike is **all-or-none**; a stronger input is signalled by **more spikes per second** (rate coding), which is why artificial neurons use a sigmoid output. Temporal summation in numbers: inputs of +6 mV each from −70 mV need 3 quick inputs (−70 + 18 = −52 mV ≥ −55 mV) to fire.

**Worked illustration (threshold 0.5; w₁ = +0.5, w₂ = +0.4, w₃ = −0.3):**

| Active inputs (x₁, x₂, x₃) | Sum = 0.5x₁ + 0.4x₂ − 0.3x₃ | Sum ≥ 0.5? | Neuron |
|---|---|---|---|
| (1, 1, 0) | 0.9 | yes | fires |
| (1, 1, 1) | 0.6 | yes | fires (inhibition too weak) |
| (1, 0, 1) | 0.2 | no | silent |
| (0, 1, 0) | 0.4 | no | silent |

**Key properties of the neuron's function.**
- **All-or-none:** if the threshold is reached the spike is always the same size; there is no "half spike".
- **Refractory period:** for a few ms after a spike the neuron cannot fire again (absolute) or needs a stronger input (relative), which caps its firing rate at a few hundred spikes per second.
- **Many inputs, one output:** thousands of dendritic inputs are reduced to one decision, which the branching axon sends to many neurons (fan-in and fan-out).
- **Adaptive synapses:** synapse strengths change with experience; this is learning and memory, copied in ANNs as weight updates.

| Type (by function) | Role | ANN layer it inspired |
|---|---|---|
| Sensory (afferent) | Carry signals from sense organs to the brain | Input units |
| Interneurons | Connect neurons inside the brain; do most of the "computing" | Hidden units |
| Motor (efferent) | Carry signals from the brain to muscles and glands | Output units |

#### 9. The single artificial neuron (the same function in numbers)
> [!example] Draw this (Diagram 6: single artificial neuron)
~~~
 x₁ ─w₁─┐                         (dendrites → synapses → soma → axon)
 x₂ ─w₂─┼──► [ y_in = b + Σxᵢwᵢ ] ──► [ f ] ──► y
 x₃ ─w₃─┘          soma (sum)        hillock     axon
~~~
**Function:** (1) receive inputs, (2) weight them, (3) add with bias, **y_in = b + Σxᵢwᵢ**, (4) apply activation, **y = f(y_in)** (step for all-or-none firing, sigmoid for firing rate), (5) send y on.

**Example.** x = [0.8, 0.6, 0.4], w = [0.1, 0.3, −0.2], b = 0.35: y_in = 0.35 + 0.08 + 0.18 − 0.08 = **0.53**. Step output: 0.53 ≥ 0 → **1** (fires). Binary sigmoid: 1/(1 + e^(−0.53)) = **0.6295**. The inhibitory third input reduced the sum by 0.08.

| Basis | Biological neuron | Artificial neuron |
|---|---|---|
| Inputs | Dendrites (thousands) | x₁ … xₙ |
| Strength | Synaptic strength | Weight wᵢ |
| Processing | Soma sums potentials | Σwᵢxᵢ + b |
| Decision | Threshold ~−55 mV | Activation f with θ |
| Output | Spike train (rate-coded) | A number y |
| Speed | ~1 ms | ~1 ns |
| Learning | Synaptic plasticity | Weight update rule |

#### 10. Overall conclusion
An ANN is a parallel network of simple neurons that stores knowledge in its weights and learns from examples. It is needed because many real problems have no algorithm, while ANNs offer learning, generalisation, fault tolerance, noise robustness and parallelism. Its building block, the single neuron, **receives, weighs, sums, compares with a threshold and fires**: exactly the weighted sum plus activation of the artificial neuron.

---

## Q4 McCulloch-Pitts (MCP) model: architecture and AND, OR, XOR (14 marks)

> [!question] Q4 · Unit II · 14 marks (exact wording from the paper)
> Explain the McCulloch and Pitts (MCP) model of the artificial neuron in detail. Discuss its architecture and solution of AND, OR, XOR function using MCP model.

*Page plan: Page 1: introduction, definition, Diagram 1 (architecture), components, biological mapping table · Page 2: firing rule with Diagram 2 (step graph), absolute inhibition with derivation and 8-row table · Page 3: working steps, design method, AND (Diagram 3 and table) · Page 4: OR (Diagram 4 and table), Diagram 5 (linear separability) · Page 5: AND-NOT and NOT (Diagram 6 and table) · Page 6: XOR impossibility proof · Page 7: two-layer XOR network (Diagram 7), table, mechanism and timing · Page 7½-8: features, advantages/limitations, comparison tables, conclusion.*

### 1. Introduction
In 1943 neurophysiologist **Warren McCulloch** and logician **Walter Pitts** published the first mathematical model of a neuron. They reduced the biological neuron to its essentials: inputs, connection strengths, summation, and a threshold that decides "fire" or "not fire". They showed that networks of these units can carry out any **logical (Boolean) computation**, linking the brain to computing. Logic gates are therefore the natural first use of the model, and also where its main limit (XOR) shows up. The perceptron, Adaline and modern networks all extend this neuron.

### 2. Definition
> [!note] Definition
> The **McCulloch-Pitts (MCP) neuron** (1943) is the first mathematical model of a neuron. It takes **binary inputs** connected by **fixed** excitatory (positive) or inhibitory (negative) weights, computes the net input **y_in = Σxᵢwᵢ**, and outputs **y = 1 if y_in ≥ θ, else 0**. Its weights and threshold θ are set by analysis, not learned.

### 3. Architecture (Diagram 1)
> [!example] Draw this (Diagram 1: MCP neuron)
~~~
   x₁ ──(+w)──┐   excitatory inputs (weight w > 0)
   x₂ ──(+w)──┤
    ⋮         ├──► [ Σ : y_in ] ──► [ y = 1 if y_in ≥ θ else 0 ] ──► y
   xₙ ──(+w)──┤
   xₙ₊₁ ─(−p)─┤   inhibitory inputs (weight −p, p > 0)
    ⋮         │
   xₙ₊ₘ ─(−p)─┘
~~~
n excitatory inputs carry weight +w and m inhibitory inputs carry weight −p. The neuron sums them into y_in and compares the sum with θ; the binary output can feed other MCP neurons, so they can be connected in layers.

### 4. Components of the model
1. **Inputs x₁ … xₙ₊ₘ:** binary signals, 0 (off) or 1 (on).
2. **Excitatory connections (+w):** push the neuron towards firing; in the strict model all excitatory weights into a neuron are **equal**.
3. **Inhibitory connections (−p):** push it away from firing; with **absolute inhibition** one active inhibitory input vetoes firing.
4. **Net input:** y_in = Σxᵢwᵢ = w·(active excitatory inputs) − p·(active inhibitory inputs).
5. **Threshold θ:** a fixed number; fire only if y_in ≥ θ.
6. **Output y:** 1 (fires) or 0 (does not fire), sent after one time step (synaptic delay).

**Mapping to the biological neuron.**

| Biological part | MCP element | Meaning |
|---|---|---|
| Dendrites | Binary inputs xᵢ | A signal is present (1) or absent (0) |
| Excitatory synapse | Weight +w | Helps the neuron fire |
| Inhibitory synapse | Weight −p | Blocks firing (veto) |
| Soma | Σ (net input y_in) | Adds the incoming signals |
| Axon hillock | Threshold θ | Fire only if y_in ≥ θ |
| Axon | Output y ∈ {0, 1} | All-or-none spike after one time step |

### 5. Firing rule (activation function)
~~~
          ┌ 1   if y_in ≥ θ        (neuron fires)
   y  =   ┤
          └ 0   if y_in < θ        (neuron does not fire)
~~~
> [!example] Draw this (Diagram 2: binary step with threshold θ)
~~~
   y
   1 ┤          ●━━━━━━━━━
     │          ┃
   0 ┤━━━━━━━━━━○
     └──────────┼─────────► y_in
                θ
~~~
This is the all-or-none firing of a real neuron.

### 6. Threshold and absolute inhibition
The largest net input with one inhibitory input on is when all n excitatory inputs are on: y_in = n·w − p. For the neuron to stay off it must be below θ, so **θ > n·w − p** (and θ ≤ n·w so that the neuron can fire at all).

**Example:** n = 2 (w = 1), one inhibitory input (p = 1): θ > 2(1) − 1 = 1, so choose **θ = 2**; y_in = x₁ + x₂ − x₃.

| x₁ | x₂ | x₃ (inhibitory) | y_in = x₁ + x₂ − x₃ | y (θ = 2) |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | −1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 2 | **1** |
| 1 | 1 | 1 | 1 | 0 |

The neuron fires only for (1, 1, 0), so it computes x₁ AND x₂ AND NOT x₃; whenever x₃ = 1 the largest net input is 1 < 2, so the inhibitory input really acts as a veto.

### 7. Working of the MCP neuron (steps)
1. **Receive** the binary inputs at time t.
2. **Weight** each input: +w (excitatory) or −p (inhibitory).
3. **Sum:** y_in = Σxᵢwᵢ.
4. **Compare** with θ: y = 1 if y_in ≥ θ, else 0.
5. **Transmit** y at time t + 1.

**Design method for gates:** (1) write the truth table; (2) choose weights (+1 for inputs that help, −1 for inputs that block); (3) compute y_in for every row; (4) choose θ so that every 1-row has y_in ≥ θ and every 0-row has y_in < θ; (5) if no θ works, the function is not linearly separable, so use more neurons in layers.

### 8. Solution of AND
AND outputs 1 only when both inputs are 1. Take w₁ = w₂ = 1, so y_in = x₁ + x₂. Only (1, 1) gives 2; the others give at most 1, so **θ = 2** (any 1 < θ ≤ 2 works).

> [!example] Draw this (Diagram 3: AND neuron)
~~~
   x₁ ─(1)─┐
           ├─► Σ ─► [ y_in ≥ 2 ? ] ─► y = x₁ AND x₂
   x₂ ─(1)─┘
~~~

| x₁ | x₂ | y_in = x₁ + x₂ | y_in ≥ 2? | y (AND) |
|---|---|---|---|---|
| 0 | 0 | 0 | no | 0 |
| 0 | 1 | 1 | no | 0 |
| 1 | 0 | 1 | no | 0 |
| 1 | 1 | 2 | yes | **1** |

### 9. Solution of OR
OR outputs 1 when at least one input is 1. Same weights w₁ = w₂ = 1; every row with an active input gives y_in ≥ 1 and only (0, 0) gives 0, so **θ = 1** (any 0 < θ ≤ 1 works). AND and OR differ only in θ.

> [!example] Draw this (Diagram 4: OR neuron)
~~~
   x₁ ─(1)─┐
           ├─► Σ ─► [ y_in ≥ 1 ? ] ─► y = x₁ OR x₂
   x₂ ─(1)─┘
~~~

| x₁ | x₂ | y_in = x₁ + x₂ | y_in ≥ 1? | y (OR) |
|---|---|---|---|---|
| 0 | 0 | 0 | no | **0** |
| 0 | 1 | 1 | yes | 1 |
| 1 | 0 | 1 | yes | 1 |
| 1 | 1 | 2 | yes | 1 |

**Why one neuron works:** the neuron fires when x₁w₁ + x₂w₂ ≥ θ, so its boundary x₁w₁ + x₂w₂ = θ is a **straight line**. AND and OR are **linearly separable**: one line splits their 1s from their 0s.

> [!example] Draw this (Diagram 5: linear separability)
~~~
   AND                           OR                            XOR
   x₂                            x₂                            x₂
   1 ┤ ○      ●                  1 ┤ ●      ●                  1 ┤ ●      ○
     │   ╲                         │ ╲                           │
     │     ╲ x₁+x₂=2               │   ╲ x₁+x₂=1                 │   no single
   0 ┤ ○     ○                   0 ┤ ○  ╲   ●                  0 ┤ ○      ●  line works
     └──┼──────┼── x₁              └──┼──────┼── x₁              └──┼──────┼── x₁
        0      1                      0      1                      0      1
   ● = output 1, ○ = output 0
~~~

**Gates with inhibition: AND-NOT and NOT (needed for XOR).** Inhibitory (negative) weights let one input block the other.
- **x₁ AND NOT x₂:** weights (+1, −1), so y_in = x₁ − x₂. Only (1, 0) gives 1; the others give 0 or −1, so **θ = 1**. (Another valid design: weights (2, −1), θ = 2.)
- **NOT x (one input):** w = −1, **θ = 0**: x = 0 gives y_in = 0 ≥ 0 → 1; x = 1 gives −1 < 0 → 0.

> [!example] Draw this (Diagram 6: AND-NOT and NOT neurons)
~~~
   x₁ ─(+1)─┐                               x ─(−1)─► Σ ─► [ ≥ 0 ? ] ─► y = NOT x
            ├─► Σ ─► [ ≥ 1 ? ] ─► y = x₁ AND NOT x₂
   x₂ ─(−1)─┘
~~~

| x₁ | x₂ | y_in = x₁ − x₂ | x₁ AND NOT x₂ (θ = 1) | NOT x₁ (w = −1, θ = 0) |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 |
| 0 | 1 | −1 | 0 | 1 |
| 1 | 0 | 1 | **1** | 0 |
| 1 | 1 | 0 | 0 | 0 |

### 10. XOR: why a single MCP neuron cannot do it
XOR gives 1 for (0, 1) and (1, 0), and 0 for (0, 0) and (1, 1). Suppose one neuron with weights w₁, w₂ and threshold θ computes it:
1. (0, 0) → 0 ⇒ 0 < θ, so **θ > 0**.
2. (1, 0) → 1 ⇒ **w₁ ≥ θ**; (0, 1) → 1 ⇒ **w₂ ≥ θ**.
3. Adding: w₁ + w₂ ≥ 2θ > θ (since θ > 0).
4. But (1, 1) → 0 needs **w₁ + w₂ < θ**. Contradiction, so it is **impossible**.

Geometrically, XOR's 1s lie on one diagonal and its 0s on the other (Diagram 5), so it needs **two lines**, i.e. two neurons in a hidden layer.

### 11. Solution of XOR with a two-layer MCP network
**Idea:** XOR = (x₁ AND NOT x₂) OR (x₂ AND NOT x₁).
- Hidden **Z₁ = x₁ AND NOT x₂:** weights (+1, −1), θ = 1.
- Hidden **Z₂ = x₂ AND NOT x₁:** weights (−1, +1), θ = 1.
- Output **Y = Z₁ OR Z₂:** weights (+1, +1), θ = 1.

> [!example] Draw this (Diagram 7: XOR network)
~~~
   x₁ ──(+1)──► Z₁ ◄──(−1)── x₂        Z₁ = x₁ AND NOT x₂   (θ = 1)
   x₁ ──(−1)──► Z₂ ◄──(+1)── x₂        Z₂ = x₂ AND NOT x₁   (θ = 1)
                │         │
              (+1)      (+1)
                └──► Y ◄──┘            Y  = Z₁ OR Z₂        (θ = 1)
~~~

| x₁ | x₂ | z₁_in = x₁ − x₂ | z₁ | z₂_in = −x₁ + x₂ | z₂ | y_in = z₁ + z₂ | **y** | XOR |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | **0** | 0 ✔ |
| 0 | 1 | −1 | 0 | 1 | 1 | 1 | **1** | 1 ✔ |
| 1 | 0 | 1 | 1 | −1 | 0 | 1 | **1** | 1 ✔ |
| 1 | 1 | 0 | 0 | 0 | 0 | 0 | **0** | 0 ✔ |

> [!success] Answer
> **AND:** w = (1, 1), θ = 2. **OR:** w = (1, 1), θ = 1. **XOR:** not possible with one neuron; two hidden neurons Z₁ (1, −1; θ = 1), Z₂ (−1, 1; θ = 1) and an OR output (1, 1; θ = 1). All rows verified. The XOR output appears two time steps after the input.

**How the XOR network works (mechanism).** Each hidden neuron draws one straight line: Z₁ fires only in the corner (1, 0), Z₂ only in the corner (0, 1). The output OR neuron fires if the input is in either corner. So the two lines together cut out the two "1" corners that no single line could separate: the hidden layer has turned a non-separable problem into a separable one (in the (z₁, z₂) space, OR is easy).

**Timing.** Each connection costs one time step (synaptic delay): the inputs arrive at t, Z₁ and Z₂ answer at t + 1, and Y answers at t + 2.

### 12. Features of the MCP model
1. **All-or-none** binary output, like a spike.
2. **Fixed threshold** per neuron; **equal excitatory weights** into a neuron.
3. **Absolute inhibition:** θ > nw − p.
4. **Synaptic delay:** one time step per connection.
5. **No learning:** weights and structure are fixed by the designer.
6. **Logic power:** AND, OR and NOT neurons can build any Boolean function.

### 13. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Very simple; easy to verify by truth table | No learning; weights designed by hand |
| First model linking neurons to logic | Binary inputs and outputs only |
| Any Boolean function possible with layers | Single neuron fails on XOR |
| Fast: one sum and one comparison | Not biologically realistic |

**Applications:** threshold-logic circuits, the theory of computation, simple on/off rules (alarm = door open AND armed AND NOT owner present), teaching linear separability.

### 14. Comparison tables

| Gate | w₁ | w₂ | θ | Linearly separable? | Neurons needed |
|---|---|---|---|---|---|
| AND | 1 | 1 | 2 | Yes | 1 |
| OR | 1 | 1 | 1 | Yes | 1 |
| AND-NOT | 1 | −1 | 1 | Yes | 1 |
| NOT (1 input) | −1 | — | 0 | Yes | 1 |
| XOR | — | — | — | **No** | 3 (2 hidden + 1 output) |

| Basis | MCP neuron (1943) | Perceptron (1958) |
|---|---|---|
| Weights | Fixed, set by designer | Adjustable, learned |
| Learning | None | Perceptron learning rule |
| Inputs | Binary | Binary, bipolar or real |
| Inhibition | Absolute (veto) | Negative weights, no veto |
| Purpose | Logic computation | Pattern classification |

### 15. Conclusion
The MCP neuron has binary inputs, fixed excitatory and inhibitory weights, a threshold and a binary output; absolute inhibition needs θ > nw − p. AND (θ = 2) and OR (θ = 1) each need one neuron because they are linearly separable. XOR is not linearly separable, since the four inequalities contradict, but a two-layer MCP network solves it. The model cannot learn; adding learnable weights gives the Hebb net, perceptron and Adaline.

---

## Q5 Supervised learning network and architecture of perceptron network (14 marks)

> [!question] Q5 · Unit II · 14 marks (exact wording from the paper)
> Explain the concept of Supervised Learning Network and also explain in detail Architecture of Perceptron Network.

*Page plan: Page 1: introduction, definition, Diagram 1 (supervised learning block diagram), working steps · Page 2: supervised networks table, comparison with unsupervised and reinforcement · Page 3: perceptron: definition, Diagram 2 (original S-A-R), Diagram 3 (single-layer perceptron), activation · Page 4: training algorithm, Diagram 4 (flowchart) · Page 5: multiple-output architecture (Diagram 5), testing, multi-output worked table · Page 6: single-output AND table with full working · Page 7: Diagram 6 (decision line), convergence theorem with proof table · Page 7½-8: characteristics, comparison, advantages/limitations, overall conclusion.*

### Part A: Concept of a supervised learning network

#### 1. Introduction
A neural network stores its knowledge in its weights, and **learning** is the process of setting those weights from data. The way the weights are changed decides the type of learning: supervised, unsupervised or reinforcement. In **supervised learning** a "teacher" supplies the correct answer for every training input, so the network always knows how wrong it is. Most networks of Unit II (perceptron, Adaline, Madaline) and the backpropagation network of Unit III are supervised learning networks.

#### 2. Definition
> [!note] Definition
> A **supervised learning network** is a neural network trained on **labelled pairs (x, d)**: for every input x a **desired (target) output d** is given by a teacher. The network computes its actual output y, forms the **error signal e = d − y**, and changes its weights to reduce this error, repeating over all patterns (epochs) until the error is acceptable.

#### 3. Diagram 1: block diagram
> [!example] Draw this (Diagram 1: supervised learning)
~~~
                         ┌────────────────┐
   input x ─────────────►│ NEURAL NETWORK │───────────► actual output y
                         │   weights W    │                  │
                         └───────▲────────┘                  ▼
                                 │                    ┌──────────┐
                                 │                    │ compare  │◄──── desired output d
                                 │                    │  d − y   │      (from the TEACHER)
                                 │                    └────┬─────┘
                                 │      error signal       │
                                 └─────────────────────────┘
                              weights changed to reduce the error
~~~

#### 4. How a supervised network learns (steps)
1. **Initialise** the weights (zero or small random values) and the learning rate.
2. **Present** an input x from the training set.
3. **Compute** the actual output y = f(b + Σxᵢwᵢ).
4. **Compare** y with the target d: error e = d − y.
5. **Update** the weights in proportion to the error, e.g. Δwᵢ = α·e·xᵢ (delta form) or Δwᵢ = α·t·xᵢ only when wrong (perceptron form).
6. **Repeat** for all patterns (one epoch) and for many epochs until the error is small or no weight changes.
7. **Test** on new inputs with the weights frozen.

The error gives both the **direction** and the **size** of the needed correction, which is why supervised learning is fast and accurate.

#### 5. Supervised learning networks in the syllabus

| Network | Learning rule (weight update) | Error used | Layers |
|---|---|---|---|
| Perceptron (1958) | Δwᵢ = α t xᵢ, only if y ≠ t | Right / wrong after the step | Single |
| Adaline (1960) | Δwᵢ = α (t − y_in) xᵢ | t − y_in before the step | Single |
| Madaline | Many Adalines in parallel feeding an output unit | t − y_in | Two |
| Backpropagation network (1986) | Generalised delta rule | Propagated back through hidden layers | Multilayer |

#### 6. Comparison with the other types of learning

| Basis | Supervised | Unsupervised | Reinforcement |
|---|---|---|---|
| Teacher / target | Yes: d for each input | None | Only a critic (good/bad) |
| Signal for learning | Error d − y | Input statistics | Scalar reward / penalty |
| Learns | Input → output mapping | Clusters, features | Actions that earn reward |
| Data | Labelled pairs (x, d) | Unlabelled x | x + reward |
| Example | Digit recognition | Customer grouping | Robot learning to walk |

**Advantages:** fast and accurate; clear goal and measurable error. **Limitations:** needs labelled data, which is costly; may overfit; cannot discover classes nobody labelled. **Applications:** handwritten digit recognition, spam filtering, medical diagnosis, credit scoring.

### Part B: Architecture of the perceptron network

#### 7. Introduction and definition
The perceptron was introduced by **Frank Rosenblatt in 1958** as the first network that learns its weights from labelled examples. It is the standard **supervised learning network**: it extends the MCP neuron with adjustable weights and a bias, and updates only when it makes a mistake.

> [!note] Definition
> A **perceptron** is a single-layer **supervised** network with adjustable weights and bias that computes **y = f(b + Σxᵢwᵢ)** with a step activation and updates its weights **only when its output is wrong**: **wᵢ(new) = wᵢ(old) + α t xᵢ**, **b(new) = b(old) + α t**. It can learn any **linearly separable** classification.

#### 8. Original architecture (Rosenblatt): three layers of units
> [!example] Draw this (Diagram 2: S-A-R architecture)
~~~
  SENSORY (S) UNITS        ASSOCIATION (A) UNITS          RESPONSE (R) UNIT
  ┌────────────┐           ┌──────────────┐               ┌──────────────┐
  │ "retina":  │──fixed──► │ feature      │──adjustable──►│ y = f(y_in)  │──► y
  │ input grid │  weights  │ detectors    │  weights wᵢ   │ step output  │
  └────────────┘           └──────────────┘               └──────────────┘
       binary             fixed, random links         only these weights learn
~~~
- **Sensory units:** a grid (retina) of binary inputs that receives the pattern.
- **Association units:** detect features through **fixed**, random connections.
- **Response unit:** weighted sum of the features plus bias, then a step; **only the A → R weights are trained**, which is why it is called a single-layer network.

#### 9. Simplified single-layer perceptron (single output)
> [!example] Draw this (Diagram 3)
~~~
      1 ───(b)───┐
     x₁ ───(w₁)──┤
     x₂ ───(w₂)──┼──► [ y_in = b + Σ xᵢwᵢ ] ──► [ step with band θ ] ──► y ──► compare with t
      ⋮          │                                                            │
     xₙ ───(wₙ)──┘           ◄──────── if y ≠ t: wᵢ += α t xᵢ ; b += α t ◄────┘
~~~
**Components:** input units x₁ … xₙ, a bias input fixed at 1 with weight b, adjustable weights wᵢ, a summing unit, a step activation, and an error-correction loop that compares y with the target t.

**Activation with threshold θ:** y = 1 if y_in > θ; y = 0 if −θ ≤ y_in ≤ θ (undecided band); y = −1 if y_in < −θ.

#### 10. Training algorithm (single output)
**Step 0:** initialise w and b (0 or small), set α (0 < α ≤ 1) and θ. **Step 1:** while the stopping condition is false, do Steps 2-6. **Step 2:** for each pair s : t, set xᵢ = sᵢ. **Step 3:** compute y_in = b + Σxᵢwᵢ and y = f(y_in). **Step 4:** if y ≠ t, wᵢ(new) = wᵢ(old) + α t xᵢ and b(new) = b(old) + α t; else no change. **Step 5:** stop when a whole epoch produces no weight change.

> [!example] Draw this (Diagram 4: flowchart)
~~~
  START → init w, b, α, θ → next (x, t) → y_in = b + Σxᵢwᵢ → y = f(y_in)
                                ▲                                 │
                                │                    y ≠ t ? ──yes──► w += αtx ; b += αt
                                │                       │ no                 │
                                └──── more patterns ◄───┴────────────────────┘
          end of epoch: any weight changed? ── yes ──► next epoch ;  no ──► STOP
~~~

#### 11. Multiple-output perceptron
For several classes use **m output units** Y₁ … Yₘ, all connected to the same inputs. Weight wᵢⱼ joins input i to output j; each output has its own bias bⱼ. Each output is trained independently: if yⱼ ≠ tⱼ, wᵢⱼ += α tⱼ xᵢ and bⱼ += α tⱼ.

> [!example] Draw this (Diagram 5)
~~~
        1 ─────(b₁)──────────► ( Y₁ ) ──► y₁
        1 ─────(b₂)──────────► ( Y₂ ) ──► y₂
   x₁ ──┬──(w₁₁)────────────► ( Y₁ )
        └──(w₁₂)────────────► ( Y₂ )
   x₂ ──┬──(w₂₁)────────────► ( Y₁ )
        └──(w₂₂)────────────► ( Y₂ )
~~~
**Testing algorithm.** Step 0: load the final weights. Step 1: for each test vector x, set the inputs. Step 2: compute y_in (or each y_inⱼ) and apply the activation. Step 3: report y; **no weights are updated**. Accuracy = correctly classified test patterns ÷ all test patterns.

**Worked multi-output example (Y₁ = AND, Y₂ = OR), bipolar, α = 1, θ = 0, all weights 0.**

| Ep | (x₁, x₂) | (t₁, t₂) | (y_in₁, y_in₂) | (y₁, y₂) | Update Y₁? | Update Y₂? | (w₁₁, w₂₁, b₁) | (w₁₂, w₂₂, b₂) |
|---|---|---|---|---|---|---|---|---|
| 1 | (1, 1) | (1, 1) | (0, 0) | (0, 0) | yes | yes | (1, 1, 1) | (1, 1, 1) |
| 1 | (1, −1) | (−1, 1) | (1, 1) | (1, 1) | yes | no | (0, 2, 0) | (1, 1, 1) |
| 1 | (−1, 1) | (−1, 1) | (2, 1) | (1, 1) | yes | no | (1, 1, −1) | (1, 1, 1) |
| 1 | (−1, −1) | (−1, −1) | (−3, −1) | (−1, −1) | no | no | (1, 1, −1) | (1, 1, 1) |
| 2 | all four | | (1, 3), (−1, 1), (−1, 1), (−3, −1) | all correct | no | no | (1, 1, −1) | (1, 1, 1) |

Result: **Y₁ (AND): w = (1, 1), b₁ = −1; Y₂ (OR): w = (1, 1), b₂ = 1.** Y₁ follows exactly the single-output AND run, which shows each output unit is trained independently.

#### 12. Worked example: bipolar AND (α = 1, θ = 0, w = b = 0)

| Epoch | (x₁, x₂) | t | y_in | y | Update? | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|---|
| 1 | (1, 1) | 1 | 0 | 0 | yes: +(1, 1), +1 | 1 | 1 | 1 |
| 1 | (1, −1) | −1 | 1 | 1 | yes: +(−1, 1), −1 | 0 | 2 | 0 |
| 1 | (−1, 1) | −1 | 2 | 1 | yes: +(1, −1), −1 | 1 | 1 | −1 |
| 1 | (−1, −1) | −1 | −3 | −1 | no | 1 | 1 | −1 |
| 2 | all four | | 1, −1, −1, −3 | correct | no | 1 | 1 | −1 |

**Working for epoch 1 (formula: if y ≠ t, wᵢ += α t xᵢ, b += α t):**
- (1, 1), t = 1: y_in = 0 + 0 + 0 = 0 → y = 0 ≠ 1 → w = (0 + 1·1·1, 0 + 1·1·1) = (1, 1), b = 0 + 1 = 1.
- (1, −1), t = −1: y_in = 1 + 1 − 1 = 1 → y = 1 ≠ −1 → w = (1 − 1, 1 + 1) = (0, 2), b = 1 − 1 = 0.
- (−1, 1), t = −1: y_in = 0 + 0 + 2 = 2 → y = 1 ≠ −1 → w = (0 + 1, 2 − 1) = (1, 1), b = 0 − 1 = −1.
- (−1, −1), t = −1: y_in = −1 − 1 − 1 = −3 → y = −1 = t → no change.
- Epoch 2: y_in = 1, −1, −1, −3, all correct, no change, so training stops.

(For comparison: with **binary inputs** (0/1), bipolar targets, α = 1 and θ = 0.2, the same algorithm needs **10 epochs** and ends at w = (2, 3), b = −4. Bipolar inputs converge faster because a zero input never changes its weight.)

> [!success] Answer
> Converged after epoch 2: **w₁ = 1, w₂ = 1, b = −1**. Decision line **x₁ + x₂ − 1 = 0**; only (1, 1) is on the positive side.

> [!example] Draw this (Diagram 6: decision boundary)
~~~
  x₂
  +1 ┤ (−1,+1) −           (+1,+1) +      line x₁ + x₂ = 1
     │                    −1 ┤ (−1,−1) −            (+1,−1) −
     └──────────────────────────────── x₁
~~~

#### 13. Convergence theorem and characteristics
**Theorem (Rosenblatt, 1962):** if the training patterns are **linearly separable**, the perceptron rule finds correct weights in a **finite** number of updates, from any starting weights. On XOR (not separable) the weights change every epoch and never stop.

*Proof sketch:* let w* be a unit-length separating vector with margin γ (t·(w*·x) ≥ γ for every pattern) and let every ‖x‖ ≤ R. Each update increases w·w* by at least αγ, and increases ‖w‖² by at most α²R² (updates happen only when t(w·x) ≤ 0).

| Step of the proof | Result after k updates |
|---|---|
| Growth of w·w* (lower bound) | w·w* ≥ kαγ (grows like k) |
| Growth of ‖w‖ (upper bound) | ‖w‖ ≤ √k αR (grows like √k) |
| Cauchy-Schwarz: w·w* ≤ ‖w‖ | kαγ ≤ √k αR |
| Conclusion | k ≤ (R/γ)², finite |

Meaning: a wider margin γ (classes far apart) means fewer updates. **Decision boundary:** the line w₁x₁ + w₂x₂ + b = 0; the weight vector (w₁, w₂) is perpendicular to it and points to the +1 side, and each update rotates or shifts the line towards the misclassified point.

1. Supervised, error-driven: updates only on misclassification.
2. Learning rate α controls step size; θ creates an undecided band.
3. Trains for several epochs until a full epoch has no change.
4. Multi-output = independent perceptrons sharing the inputs.

| Basis | Hebb net | Perceptron | Adaline |
|---|---|---|---|
| Update | Δw = x·t, always | Δw = α t x, only if wrong | Δw = α (t − y_in) x, always |
| Error used | None | t vs y (after step) | t − y_in (before step) |
| Epochs | One | Until no change | Until error stops falling |
| Guarantee | None | Converges if separable | Least-squares best fit |

| Advantages | Limitations |
|---|---|
| Learns from errors; converges if a solution exists | Only linearly separable problems (no XOR) |
| Simple, fast updates; online learning | Never stops on non-separable data |
| Works with binary or bipolar data | Uses only right/wrong, not the size of the error |
| Extends naturally to many outputs | Final line depends on pattern order and start weights |

**Applications:** simple pattern classification (printed characters on a grid), linearly separable logic functions, and the building block of multilayer networks.

#### 14. Overall conclusion
A supervised learning network learns from labelled pairs by reducing the error d − y between its output and the teacher's target. The perceptron is its classic example: sensory, association and response units, with only the response weights trained by wᵢ += α t xᵢ when the output is wrong. It learns bipolar AND in 2 epochs (w = (1, 1), b = −1) and is guaranteed to converge on linearly separable data, but it cannot learn XOR, which leads to multilayer networks.

---
Previous: [[GU T-11680 Q1 Short Answers]] · Next: [[GU T-11680 Units III-IV (Q6-Q9)]] · [[GU T-11680 Solutions]] · [[NN - Home]]
