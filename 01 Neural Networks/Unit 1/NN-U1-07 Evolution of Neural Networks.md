---
type: "topic"
subject: "Neural Networks"
unit: 1
syllabus_topics:
  - "Evolution of neural network"
priority: "P1 — very high"
past_paper_count: 2
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit I · Topic 7: Evolution of Neural Networks (exam-answer format)

*[outside prof's notes]: Sivanandam & Deepa ch. 2, Haykin ch. 1 (historical notes), Zurada ch. 1, Fausett ch. 1* · [[NN-U1 - Quick Revision]] · [[NN - Home]]

> [!danger] ⭐ PRIORITY 1: asked in the real GU university paper as a long answer, or in both papers. Study this first and write it at full length.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q2 Explain in detail evolution of neural network (+ applications) [14]
> - PU Q3(a) Historical evolution, cybernetics to deep networks (+ applications) [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A is the idea in 2 minutes. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3–3½ pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**.

---

## Part A — Understand it
**Builds on:** [[NN-U1-05 Models of Artificial Neuron]] · [[NN-U1-06 Activation Functions]]

**The problem.** Neural networks are about 80 years old, yet they became central to computing only after about 2012. Why did it take so long, and why do the models in this syllabus — MP neuron, Hebb, perceptron, Adaline, backpropagation, associative memories — come in the order they do?

**The core idea.** The field moved in **waves**. Each wave began with a new model, grew on excitement, hit a hard **limitation** and declined; it rose again only when someone found a **fix** for that limitation. The syllabus follows the same order because each model was invented to fix the weakness of the one before it.

**How it unfolded.** McCulloch and Pitts (1943) showed that threshold neurons can compute logic, but their weights were fixed by hand. Hebb (1949) proposed the first learning rule. Rosenblatt's **perceptron** (1958) learned its weights from errors, and Widrow and Hoff's **Adaline** (1960) learned from the size of the error and was used in real telephone echo cancellers. Then in 1969 Minsky and Papert proved that a **single-layer** perceptron cannot compute **XOR**, and nobody knew how to train hidden layers; funding collapsed. Quiet work went on (associative memories in 1972, Werbos's backpropagation thesis in 1974) until Hopfield's recurrent network (1982) and the popularisation of **backpropagation** (Rumelhart, Hinton and Williams, 1986) made multilayer networks trainable. After a further lull, **deep learning** took off with deep belief nets (2006) and AlexNet (2012).

**Why each revival worked.** Each revival answered the exact objection behind the decline before it. XOR needs two straight lines, so it needs a hidden layer, and backpropagation finally gave hidden layers a training method. Deep networks needed huge amounts of data and computing power, and these arrived with the internet, sensors and GPUs.

**Where it can mislead you.** History is not a straight line of progress: early optimism overpromised and caused the decline. Dates and credit are also messy — backpropagation was described in 1974, twelve years before it became widely known — so in the exam give the date of the work that mattered and name the person.

---

## Part B — 14-mark answer (about 7–8 pages)

> [!tip] Exam focus
> **(a) Real questions on this topic:** GU Q2 "Explain in detail Evolution of neural network. Also explain application of Artificial Neural Network." [14] · PU Q3(a) "Trace the historical evolution of Artificial Neural Networks from early cybernetic models to modern deep networks. Explain the major industrial, medical, and control applications of ANNs." [7].
> **(b) How it can be asked as a 14-marker, and (c) what to write in which order:**
> 1. **The GU Q2 form: evolution + applications (asked twice, most likely again).** First half (about 4 pages) from here: Introduction → Definition → Diagram 1 (phases) → Phases 1-6 in 3-4 lines each → Diagram 2 (XOR) → Diagram 5 (rise and fall) → timeline table → reasons for decline and revival. Second half (about 3-4 pages) from [[NN-U1-08 Applications of ANN]] Part B: task-type diagram, applications in detail, IoT table, pipeline diagram, advantages/limitations. Ready-made version: [[GU T-11680 Units I-II (Q2-Q5)]] Q2.
> 2. **"Trace the evolution (history) of neural networks in detail."** Write this whole Part B in order.
> 3. **"Explain the contributions of McCulloch-Pitts, Hebb, Rosenblatt, Widrow-Hoff and Minsky-Papert" or "Why did NN research decline after 1969 and how was it revived?"** Introduction → Definition → Phases 1-4 in full → Diagram 2 (XOR) → Diagram 3 (XOR solved by a hidden layer) → Diagram 4 (backpropagation) → reasons table → Diagram 5 → conclusion.
> 4. **"From cybernetic models to deep networks" (PU form at 14 marks).** Phases 1-6 with Diagram 1, the deep-learning enablers table, Diagram 6 (family tree of models), timeline and early vs modern comparison; add the industrial/medical/control table from Part C of this note.


**Likely questions [predicted]:** "Trace the evolution (history) of neural networks." · "Write a short note on the history of ANN; what was the contribution of Minsky and Papert?" · Often paired with applications (Topic 8): "Trace the evolution of NNs and discuss their applications." · **Asked:** "Trace the historical evolution of Artificial Neural Networks from early cybernetic models to modern deep networks. Explain the major industrial, medical, and control applications of ANNs." [Pre-University 21-11-2026, Q3(a), 7 marks]

**Page plan**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (phases of evolution) |
| 2 | Phase 1 Birth and Phase 2 Early success — explained, 3 lines per milestone |
| 3 | Phase 3 Decline (XOR) · Diagram 2 (XOR graph) · work that continued |
| 4 | Phase 4 Revival · Diagram 3 (XOR solved by a hidden layer) · Diagram 4 (backpropagation idea) |
| 5 | Phase 5 Growth and Phase 6 Deep learning · enablers table · Diagram 5 (rise and fall of interest) |
| 6 | Timeline table (≥ 10 rows) · Diagram 6 (family tree of models) |
| 7 | Characteristics · Reasons for decline and revival (table) · Advantages/limitations of each generation |
| 7½–8 | Comparison: early vs modern networks · Conclusion |

### 1. Introduction
- The idea of building machines that learn like the brain is about 80 years old.
- Its history is not a straight line: periods of high hopes were followed by periods of disappointment when limits were discovered.
- Each decline was caused by a **limitation** (e.g., XOR), and each revival by a **solution** to that limitation (e.g., training hidden layers).
- Knowing this history explains why the syllabus studies MP, Hebb, perceptron, Adaline, backprop and associative memories in that order — it is the order in which they were invented.

### 2. Definition (draw a box around it)
> [!note] Definition
> The **evolution of neural networks** is the sequence of models and learning methods from the McCulloch–Pitts neuron (1943) to deep learning, through phases of enthusiasm, decline ("AI winter") and revival, each triggered by a key result.

### 3. Diagram 1 — Phases of evolution
> [!example] ✏️ Draw this (Diagram 1: phases of evolution)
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
Look at: the decline was caused by a limitation (XOR), and the revival by its fix (training hidden layers).

### 4. Phase 1 — Birth (1943–1958)
1. **1943 — McCulloch & Pitts:** neurophysiologist Warren McCulloch and logician Walter Pitts proposed the first mathematical neuron: binary inputs, fixed weights, a threshold. They showed networks of such neurons can compute any logical function. *(Unit II, MP model.)*
2. **1949 — Donald Hebb:** in *The Organization of Behavior* he proposed that a connection strengthens when the two neurons fire together — the first **learning rule**, Δw = x·y. *(Unit II Hebb net; Unit III Hebbian learning.)*
3. **1950s:** early computer simulations of neural networks test these ideas; the field of artificial intelligence is named (Dartmouth conference, 1956).

### 5. Phase 2 — Early success (1958–1969)
1. **1958 — Frank Rosenblatt, the perceptron:** a network with **adjustable weights** that learns from its errors. Built in hardware (the Mark I Perceptron) to recognise simple visual patterns. In 1962 he proved the **perceptron convergence theorem**: if a solution exists, the rule finds it in finite steps.
2. **1960 — Bernard Widrow & Marcian Hoff, Adaline:** a linear neuron trained with the **LMS (least mean squares) / delta rule** that minimises squared error. **Madaline** (many Adalines) followed. Adaptive filters based on it were used to cancel echo on telephone lines — one of the first commercial uses of neural networks.
3. **Mood:** great optimism; perceptrons were expected to soon recognise speech and translate languages.

### 6. Phase 3 — Decline (1969–1982)
1. **1969 — Marvin Minsky & Seymour Papert, *Perceptrons*:** proved mathematically that a **single-layer** perceptron can only solve **linearly separable** problems. The simple **XOR** function cannot be computed.
2. They also doubted that multilayer networks could be trained — no training method for hidden layers was known.
3. **Result:** research funding moved away from neural networks for over a decade (the "dark age" or AI winter for NNs).
4. **Work that continued quietly:**
   - **1972 — Teuvo Kohonen and James Anderson** (independently): correlation-matrix **associative memories** (basis of Unit IV).
   - **1974 — Paul Werbos:** described **backpropagation** in his PhD thesis — unnoticed at the time.
   - **1976 onwards — Stephen Grossberg:** adaptive resonance ideas (ART).

> [!example] ✏️ Draw this (Diagram 2: why XOR stopped the field)
~~~
   x₂
   1 ┤ ●(0,1)=1   ○(1,1)=0     AND, OR: one straight line separates  ✔
     │                         XOR    : 1s on one diagonal, 0s on the
   0 ┤ ○(0,0)=0   ●(1,0)=1              other → no single line works ✘
     └──┼──────────┼── x₁
        0          1
~~~

**Why one result could stop a whole field.** A single-layer perceptron draws one straight line through its input space. Minsky and Papert showed that many simple-looking tasks (XOR, and "is this figure connected?") are not linearly separable, so no amount of training can make a single layer learn them. A two-layer network could represent XOR, but in 1969 nobody knew how to *train* its hidden layer: the perceptron rule needs a target for every neuron, and hidden neurons have none. Without a training method, multilayer networks were only a theory, and funding agencies moved their money to symbolic AI.

### 7. Phase 4 — Revival (1982–1986)
1. **1982 — John Hopfield:** a **recurrent** network with an **energy function**; patterns are stored as energy minima and recalled from noisy versions. A respected physicist's work made the field credible again. (Same year: Kohonen's self-organising map — beyond this syllabus.)
2. **1985 — Ackley, Hinton & Sejnowski:** the Boltzmann machine, a stochastic network that could learn with hidden units.
3. **1986 — Rumelhart, Hinton & Williams:** popularised **backpropagation** (book *Parallel Distributed Processing*). It trains **hidden layers** by sending the error backwards using the chain rule — solving exactly the problem Minsky and Papert had raised. XOR becomes easy for a two-layer network. *(Unit III.)*

**How the hidden layer removes the XOR objection.** Two hidden neurons each draw one line; the output neuron combines them. With McCulloch-Pitts units: Z₁ = x₁ AND NOT x₂ (weights +1, −1; θ = 1), Z₂ = x₂ AND NOT x₁ (weights −1, +1; θ = 1), Y = Z₁ OR Z₂ (weights +1, +1; θ = 1). The full truth-table check is in [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]].

> [!example] ✏️ Draw this (Diagram 3: XOR solved by a hidden layer)
~~~
   x₁ ──(+1)──► Z₁ ◄──(−1)── x₂        Z₁ = x₁ AND NOT x₂   (θ = 1)
   x₁ ──(−1)──► Z₂ ◄──(+1)── x₂        Z₂ = x₂ AND NOT x₁   (θ = 1)
                │         │
              (+1)      (+1)
                └──► Y ◄──┘            Y  = Z₁ OR Z₂        (θ = 1)
   input layer   hidden layer   output layer
~~~
Label the two hidden neurons as "one line each" and the output as "combines the lines".

**How backpropagation trains that hidden layer.** The 1986 method runs in two passes. In the **forward pass** the input flows through the hidden layer to the output and the error (target − output) is measured. In the **backward pass** this error is sent back through the same weights, so each hidden neuron receives its share of the blame, computed with the chain rule of calculus. Every weight is then changed in the direction that reduces the error. Hidden neurons no longer need their own targets, which was exactly the missing piece in 1969.

> [!example] ✏️ Draw this (Diagram 4: the backpropagation idea)
~~~
            FORWARD PASS: signals ───────────────────────────►
   ( x ) ──── v ────► ( Z hidden ) ──── w ────► ( Y output ) ──► y
                                                     │
                                       error = t − y ◄┘
            ◄─────────────────────────── BACKWARD PASS: errors
   update v using the                update w using the
   error share of Z  ◄──────────────  output error
~~~
Label the forward arrow (signals), the backward arrow (errors) and the two weight layers v and w.

### 8. Phase 5 — Growth (1986–2006)
1. **1988 — Bart Kosko:** **Bidirectional Associative Memory (BAM)** — two-layer hetero-associative recall in both directions. *(Unit IV.)*
2. **1989–1998 — Yann LeCun et al.:** convolutional networks (LeNet) read handwritten digits on bank cheques and postal codes.
3. **1997 — Hochreiter & Schmidhuber:** **LSTM**, a recurrent network that remembers over long sequences.
4. **1990s:** other methods (support vector machines) often performed better on small data; neural networks became less fashionable again.

### 9. Phase 6 — Deep learning (2006–now)
1. **2006 — Hinton et al.:** deep belief networks trained layer by layer — the term **deep learning** spreads.
2. **2012 — Krizhevsky, Sutskever & Hinton (AlexNet):** a deep convolutional network trained on GPUs wins the ImageNet image-recognition competition by a large margin, starting the modern boom.
3. **Since then:** speech recognition, machine translation, self-driving perception, large language models — all neural networks.
**Why "deep" made the difference.** In older systems engineers designed the features by hand (edges, corners, word counts) and the network only learned the last step. A deep network learns the features as well: in an image network the first layers learn edges, the middle layers combine edges into shapes and parts, and the last layers combine parts into whole objects. Each layer builds on the one below, which is why depth, once it could be trained, beat hand-made features in vision, speech and language.
4. **Three enablers:** **big data** (internet, sensors, IoT), **GPU computing power**, and **better methods** (ReLU, dropout, better initialisation).

| Enabler | Before 2006 | After 2006/2012 | Why it mattered |
|---|---|---|---|
| Data | Thousands of hand-labelled examples | Millions of labelled images, speech, text (ImageNet, web, IoT sensors) | Deep networks have millions of weights and need that much data to generalise |
| Compute | CPUs, days to weeks per model | GPUs doing thousands of multiply-adds in parallel | Training time fell from weeks to hours |
| Methods | Sigmoid units, random start | ReLU, dropout, better initialisation, layer-wise pre-training | Gradients reach deep layers; less overfitting |

> [!example] ✏️ Draw this (Diagram 5: rise and fall of interest in neural networks)
~~~
  interest and funding in neural networks
 HIGH ┤               ━━━━━━━━━┃              ━━━━━━━┃              ━━━━━━━━
 MED  ┤  ━━━━━━━━━━━━━┃        ┃          ━━━━┃      ━━━━━━━━━━━━━━━┃
 LOW  ┤                        ━━━━━━━━━━━┃
      └──┼────────────┼────────┼──────────┼───┼──────┼─────────┼────┼─────────► year
        1943         1958     1969       1982       1995           2012
                                             1986             2006
   1958–69 perceptron hype · 1969–82 "AI winter" after XOR · 1986 backprop revival
   1995–2012 SVMs preferred, steady work · 2012 AlexNet: deep-learning boom
~~~
Label each rise and fall with its cause; the pattern "limitation → decline, solution → revival" is the main point of the answer.

### 10. Timeline table (always include — at least 10 rows)

| Year | Who | Contribution | Why it mattered |
|---|---|---|---|
| 1943 | McCulloch & Pitts | MP neuron | Threshold units compute logic |
| 1949 | Hebb | Hebbian learning | First learning rule |
| 1958 | Rosenblatt | Perceptron (convergence proof 1962) | First trainable net |
| 1960 | Widrow & Hoff | Adaline/Madaline, LMS rule | Adaptive filters (phone echo) |
| 1969 | Minsky & Papert | *Perceptrons*: no XOR | Funding collapsed |
| 1972 | Kohonen; Anderson | Correlation-matrix associative memory | Unit IV basis |
| 1974 | Werbos | Backprop in PhD thesis | Unnoticed then |
| 1982 | Hopfield | Recurrent net with energy function | Revival |
| 1986 | Rumelhart, Hinton & Williams | Backprop popularised | Multilayer nets trainable |
| 1988 | Kosko | BAM | Unit IV |
| 1989–98 | LeCun et al. | CNN (LeNet) | Digit recognition |
| 1997 | Hochreiter & Schmidhuber | LSTM | Sequences |
| 2006 | Hinton et al. | Deep belief nets | "Deep learning" |
| 2012 | Krizhevsky, Sutskever & Hinton | AlexNet on GPUs | Deep-learning boom |

> [!example] ✏️ Draw this (Diagram 6: family tree of the models in this syllabus)
~~~
                    McCulloch-Pitts neuron (1943)  ← Unit II
                                │
            ┌───────────────────┴───────────────────┐
            ▼                                       ▼
   LEARNING FROM ERRORS                    LEARNING BY CORRELATION
   Perceptron (1958), Adaline (1960)       Hebb rule (1949)  ← Units II, III
   ← Unit II                                        │
            │                                       ▼
            ▼                              Associative memories (1972)
   MLP + backpropagation (1986)            Hopfield (1982), BAM (1988)
   ← Unit III                              ← Unit IV
            │
            ▼
   CNN (1989), LSTM (1997), deep learning (2006–2012)
~~~
Label each box with its year and the syllabus unit; it shows why the units are taught in this order.

### 11. Characteristics of the evolution (points to write)
1. **Cyclic:** hype → limitation → decline → fix → revival.
2. **Driven by limitations:** XOR led to hidden layers; slow training led to better algorithms.
3. **Driven by hardware and data:** GPUs and big data made deep networks practical.
4. **Interdisciplinary:** neuroscience (McCulloch, Hebb), psychology (Rosenblatt, Rumelhart), engineering (Widrow), physics (Hopfield), computer science.
5. **From fixed to learned:** fixed weights (MP) → learned single layer (perceptron) → learned multilayer (backprop) → learned deep features.
6. **From hand-made features to learned features:** early systems needed an engineer to choose what to measure; deep networks learn their own features from raw data (pixels, audio samples).

### 12. Reasons for decline and revival

| Decline (1969) | Revival (1982–86) |
|---|---|
| Single layer cannot solve XOR | Hidden layers solve XOR |
| No method to train hidden layers | Backpropagation trains them |
| Slow computers | Faster computers |
| Overpromising | Clear theory (Hopfield energy, backprop maths) |

### 13. Advantages and limitations of each generation

| Generation | Strength | Limitation |
|---|---|---|
| MP neuron | Showed neurons compute logic | No learning |
| Perceptron / Adaline | Learn from data | Linearly separable only |
| MLP + backprop | Any non-linear mapping | Slow, local minima, needs data |
| Deep learning | Learns features automatically, very accurate | Huge data and compute; black box |

### 14. Comparison: early networks vs modern networks

| Basis | Early (1943–1969) | Modern (2006–now) |
|---|---|---|
| Layers | One | Many (deep) |
| Learning | None / perceptron rule | Backprop with variants |
| Data | Tiny, hand-made | Millions of examples |
| Hardware | Custom circuits, slow computers | GPUs, TPUs |
| Problems | Logic, simple patterns | Vision, speech, language |

### 15. Conclusion
- Neural networks evolved from the 1943 MP neuron, through the perceptron and Adaline, to multilayer and deep networks.
- The field fell after Minsky and Papert showed single-layer limits (XOR) and rose again with Hopfield nets and backpropagation.
- Data, computing power and better methods drove the deep-learning era from 2006/2012.
- The syllabus follows this history: Unit II (1943–60), Unit III (Hebb 1949 and backprop 1986), Unit IV (associative memories 1972–88).

---

## Part C — The 7-mark answer (about 3.5-4 pages)

**Likely 7-mark question:** "Trace the historical evolution of Artificial Neural Networks from early cybernetic models to modern deep networks. Explain the major industrial, medical, and control applications of ANNs." [Pre-University 21-11-2026, Q3(a)]

*Page plan: Page 1: introduction, definition, Diagram 1 (phases) · Page 2: the six phases explained, timeline table · Page 3: reasons for decline and revival, Diagram 2 (rise and fall of interest), Diagram 3 (application pipeline) · Page 3½–4: industrial, medical and control applications table, conclusion.*

### 1. Introduction
The idea of machines that learn like the brain is about 80 years old. It began in the 1940s with **cybernetics**, the study of control and feedback in animals and machines, and with the first mathematical neuron. Its history is cyclic: each decline was caused by a limitation (XOR) and each revival by a solution (training hidden layers), ending in today's deep learning.

### 2. Definition
> [!note] Definition
> The **evolution of neural networks** is the sequence of models and learning methods from the McCulloch-Pitts neuron (1943) to deep learning, through phases of enthusiasm, decline ("AI winter") and revival, each triggered by a key result.

### 3. Diagram 1: phases of evolution
> [!example] ✏️ Draw this
~~~
 1943–1958 BIRTH ──► 1958–1969 EARLY SUCCESS ──► 1969–1982 DECLINE
 (MP neuron, Hebb,    (perceptron, Adaline)        (XOR: single layer fails)
  cybernetics)                                             │
                                                           ▼
 2006–now DEEP LEARNING ◄── 1986–2006 GROWTH ◄── 1982–1986 REVIVAL
 (GPUs, big data,           (CNN, LSTM, BAM)       (Hopfield, backprop)
  AlexNet)
~~~

### 4. The phases
1. **Birth (1943–1958), the cybernetic era.** McCulloch and Pitts (1943) showed that binary threshold neurons can compute any logic function. Wiener's *Cybernetics* (1948) framed the brain and machines as feedback-control systems. Hebb (1949) gave the first learning rule: a connection strengthens when two neurons fire together.
2. **Early success (1958–1969).** Rosenblatt's perceptron (1958) had adjustable weights and learned from errors; its convergence theorem (1962) guaranteed a solution when one exists. Widrow and Hoff's Adaline (1960) used the LMS rule in adaptive filters that cancelled echo on telephone lines.
3. **Decline (1969–1982).** Minsky and Papert's *Perceptrons* (1969) proved that a single layer cannot solve XOR, and no method to train hidden layers was known, so funding collapsed. Work continued quietly: associative memories (Kohonen, Anderson, 1972) and backpropagation in Werbos's thesis (1974).
4. **Revival (1982–1986).** Hopfield's recurrent energy-based network (1982) made the field credible again; Rumelhart, Hinton and Williams popularised **backpropagation** (1986), which trains hidden layers and solves XOR.
5. **Growth (1986–2006).** Kosko's BAM (1988), LeCun's convolutional networks for handwritten digits (1989–98), and LSTM for long sequences (1997).
6. **Deep learning (2006–now).** Layer-wise training of deep belief nets (2006), then AlexNet (2012) on GPUs won ImageNet; enabled by big data, GPU power and better methods (ReLU, dropout).

### 5. Timeline

| Year | Who | Contribution |
|---|---|---|
| 1943 | McCulloch & Pitts | First mathematical neuron (threshold logic) |
| 1948 | Wiener | Cybernetics: feedback and control |
| 1949 | Hebb | First learning rule |
| 1958 | Rosenblatt | Perceptron (convergence proof 1962) |
| 1960 | Widrow & Hoff | Adaline, LMS rule; adaptive filters |
| 1969 | Minsky & Papert | Single layer cannot solve XOR → decline |
| 1982 | Hopfield | Recurrent net with energy function → revival |
| 1986 | Rumelhart, Hinton & Williams | Backpropagation for multilayer nets |
| 1988 | Kosko | Bidirectional associative memory |
| 1989–98 | LeCun et al. | CNN (LeNet) for digits |
| 1997 | Hochreiter & Schmidhuber | LSTM |
| 2012 | Krizhevsky, Sutskever & Hinton | AlexNet on GPUs → deep-learning boom |

### 6. Reasons for decline and revival

| Decline (1969) | Revival (1982 onwards) |
|---|---|
| Single layer cannot solve XOR | Hidden layers solve XOR |
| No method to train hidden layers | Backpropagation (1986) |
| Slow computers, little data | Faster hardware, GPUs, large datasets |
| Overpromising | Clear theory (Hopfield energy, backprop maths) |

The pattern is the same each time: a limitation stops progress, and a solution to that limitation restarts it. XOR stopped single-layer networks in 1969; backpropagation, which trains hidden layers by sending the error backwards, restarted the field in 1986; GPUs and big data turned multilayer networks into deep learning after 2012.

> [!example] ✏️ Draw this (Diagram 2: rise and fall of interest in neural networks)
~~~
  interest and funding in neural networks
 HIGH ┤               ━━━━━━━━━┃              ━━━━━━━┃              ━━━━━━━━
 MED  ┤  ━━━━━━━━━━━━━┃        ┃          ━━━━┃      ━━━━━━━━━━━━━━━┃
 LOW  ┤                        ━━━━━━━━━━━┃
      └──┼────────────┼────────┼──────────┼───┼──────┼─────────┼────┼─────────► year
        1943         1958     1969       1982       1995           2012
                                             1986             2006
   1958–69 perceptron hype · 1969–82 "AI winter" after XOR · 1986 backprop revival
   1995–2012 SVMs preferred, steady work · 2012 AlexNet: deep-learning boom
~~~
Label each rise and fall with its cause.

### 7. Diagram 3: how an ANN application works
> [!example] ✏️ Draw this
~~~
 sensors / images / records ──► pre-processing ──► trained ANN ──► decision / action
 (camera, ECG, vibration)       (scale, filter)    (weights from    (defect? disease?
                                                    past examples)   steering angle)
~~~

### 8. Industrial, medical and control applications

| Field | Applications | Why an ANN |
|---|---|---|
| **Industrial** | Visual quality inspection, predictive maintenance from vibration/IoT data, process modelling in chemical plants, power-load forecasting | Defect and wear patterns are learned from examples; no hand-written rules |
| **Medical** | Diagnosis from X-ray/MRI/CT, ECG/EEG classification, cancer-cell detection, patient-risk prediction | Learns subtle patterns from thousands of labelled cases; tolerates noisy signals |
| **Control** | Robot-arm control, autonomous vehicles (ALVINN, 1989, steered a van from camera images), autopilots, inverted-pendulum balancing | Learns the plant's behaviour without its exact equations; adapts as conditions change |

- **Industrial example:** camera images of products → "good / defective"; vibration readings → "failure likely soon".
- **Medical example:** an ECG signal → "normal / arrhythmia", used as a second opinion for the doctor.
- **Control example:** sensor readings → motor commands, retrained when the load changes.

**Limits in practice:** large labelled datasets are needed, decisions are hard to explain (a problem for medical approval), and errors are costly in safety-critical control.

### 9. Conclusion
The core idea, a weighted sum plus a threshold (1943), never changed; what changed were the learning algorithms (perceptron → backpropagation), the architectures (CNN, LSTM) and the computing power. Today ANNs are standard tools in industry, medicine and control.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker: **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) What was the contribution of Minsky and Papert?
**Answer in one line.** In their 1969 book *Perceptrons*, Marvin Minsky and Seymour Papert proved mathematically that a **single-layer perceptron can solve only linearly separable problems**, so it cannot compute even the simple XOR function.

**Explanation.** A single-layer perceptron draws one straight line (hyperplane) between the two classes. For XOR, the points with output 1, (0,1) and (1,0), lie on one diagonal of the square and the points with output 0, (0,0) and (1,1), lie on the other, so no single line can separate them. Minsky and Papert also doubted that multilayer networks could be trained, because no training method for hidden layers was known in 1969.

~~~
   x₂
   1 ┤ ●(0,1)=1   ○(1,1)=0
   0 ┤ ○(0,0)=0   ●(1,0)=1      no single straight line separates ● from ○
     └──┼──────────┼── x₁
~~~

**Key points.**
- They gave a rigorous analysis of what perceptrons can and cannot compute.
- Their result shifted funding to symbolic AI: the "AI winter" for neural networks (1969–1982).
- The fix came later: hidden layers trained by backpropagation (1986) solve XOR.
- Their work forced the field to develop multilayer networks and better theory.

**Example.** AND and OR can be learned by one perceptron (one line separates the classes), but XOR cannot; a 2-2-1 network can.

**Conclusion.** Minsky and Papert exposed the linear-separability limit that multilayer networks later overcame.

### (b) Write a short note on the perceptron's place in history.
**Definition.** The **perceptron**, proposed by Frank Rosenblatt in 1958, was the **first neural network that learned its weights from examples**. It is a single layer of threshold neurons whose weights change only when the output is wrong.

**Explanation.** Before the perceptron, the McCulloch-Pitts neuron (1943) had fixed, hand-set weights. Rosenblatt added a learning rule and built the Mark I Perceptron in hardware to recognise simple visual patterns. In 1962 he proved the **perceptron convergence theorem**: if the classes are linearly separable, the rule finds a separating line in a finite number of steps. This caused great optimism, until Minsky and Papert (1969) showed its limit on XOR.

~~~
 1943 MP neuron ──► 1958 PERCEPTRON ──► 1969 XOR limit ──► 1986 multilayer + backprop
 (fixed weights)    (learns weights)    (decline)           (perceptron generalised)
~~~

**Key points.**
- First trainable network: error-driven learning, Δw = α t x when the output is wrong.
- Came with a convergence proof.
- Limited to linearly separable problems.
- Its multilayer descendant (MLP) is the basis of modern deep learning.

**Example.** A perceptron learns bipolar AND (α = 1, θ = 0) and ends with w = (1, 1), b = −1 after two epochs.

**Conclusion.** The perceptron turned neural networks from fixed logic into learning machines.

### (c) Why did neural networks revive in the 1980s?
**Answer in one line.** Neural networks revived because new results removed the limitation that had stopped the field: **Hopfield networks (1982)** gave a solid theory, and **backpropagation (1986)** made it possible to train hidden layers, which solves XOR.

**Explanation.** In 1969 the field declined because single-layer perceptrons could not solve non-linearly-separable problems and nobody knew how to train multilayer networks. In 1982 the physicist John Hopfield showed that a recurrent network with an energy function stores patterns as energy minima, which made the field credible again. In 1986 Rumelhart, Hinton and Williams popularised backpropagation, which sends the error backwards through the layers using the chain rule. Faster computers made the experiments practical.

| Cause of decline (1969) | Fix in the 1980s |
|---|---|
| Single layer cannot solve XOR | Hidden layers |
| No way to train hidden layers | Backpropagation (1986) |
| Weak theory | Hopfield's energy function (1982) |
| Slow computers | Faster computers |

**Key points.**
- The revival was driven by solutions to specific limitations.
- The *Parallel Distributed Processing* books (1986) spread the ideas widely.
- Associative memories (Kohonen, Anderson) had kept the field alive.

**Example.** A two-layer network trained by backpropagation learns XOR, the exact problem Minsky and Papert had used to show the limit.

**Conclusion.** Better algorithms and theory, not hype, brought neural networks back.

### (d) What led to the deep-learning era?
**Definition.** The **deep-learning era** (from about 2006, booming after 2012) is the period in which networks with many hidden layers became trainable and began to beat all other methods on vision, speech and language tasks.

**Explanation.** Deep networks existed in principle after 1986, but they were hard to train: gradients shrank through many sigmoid layers, data sets were small and computers slow. In 2006 Hinton and colleagues trained deep belief nets layer by layer, showing that depth could work. In 2012 AlexNet, a deep convolutional network trained on GPUs, won the ImageNet competition by a large margin, and the field exploded. Since then each year has brought deeper networks and larger data sets, and accuracy has kept improving with scale.

~~~
   big data  +  GPU computing  +  better methods (ReLU, dropout, initialisation)
        └──────────────┬──────────────┘
                       ▼
             deep networks train well ──► 2012 AlexNet ──► deep-learning boom
~~~

**Key points (three enablers).**
- **Big data:** the internet, phones, sensors and IoT gave millions of labelled examples.
- **Computing power:** GPUs made training hundreds of times faster.
- **Better methods:** ReLU (no vanishing gradient for positive inputs), dropout, better weight initialisation.

**Example.** Speech recognition, machine translation and large language models all rely on deep networks trained on huge data with GPUs.

**Conclusion.** Data, hardware and better methods together made deep networks practical.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). The phase diagram + XOR graph + a 14-row timeline + two comparison tables fill 4–5 pages.

## Check your understanding
1. Minsky and Papert proved a fact about **single-layer** perceptrons. Why did that fact damage the whole field rather than just one model? *Hint:* what was missing in 1969 for multilayer networks?
2. Backpropagation was described in 1974 but changed the field only after 1986. What does this suggest about what a method needs in order to be adopted, besides being correct? *Hint:* think about computing power and who published it.
3. If GPUs had existed in 1970, would deep learning have started then? What else was missing? *Hint:* the 2006–2012 section names three enablers.

> [!tip] Remember (last-minute)
> - 1943 MP → 1949 Hebb → 1958 Perceptron → 1960 Adaline → **1969 XOR decline** → 1982 Hopfield → **1986 backprop revival** → 1988 BAM → 2006/2012 deep learning.
> - Decline cause = single layer can't do XOR + no way to train hidden layers.
> - Revival cause = backprop trains hidden layers (Werbos 1974 first, popular 1986).
> - Deep learning = big data + GPUs + better methods.
> - Unit II ≈ 1943–60, Unit III ≈ 1949 & 1986, Unit IV ≈ 1972–88.

---
Previous: [[NN-U1-06 Activation Functions]] · Next: [[NN-U1-08 Applications of ANN]] · [[NN-U1 - Quick Revision]]
