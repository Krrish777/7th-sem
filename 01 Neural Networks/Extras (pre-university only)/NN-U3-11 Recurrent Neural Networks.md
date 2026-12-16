---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Not in the syllabus units (asked as Q7(b) of the 21-11-2026 pre-university paper)"
priority: "P2 — high"
past_paper_count: 1
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit III · Topic 11: Recurrent Neural Networks (exam-answer format)

*[outside syllabus units — asked in the 21-11-2026 pre-university paper]: Goodfellow, Bengio & Courville "Deep Learning" (2016) ch. 10 (recurrent networks, unfolding, back-propagation through time, long-term dependencies, LSTM and GRU); Hochreiter & Schmidhuber (1997, LSTM); Haykin ch. 15 (dynamically driven recurrent networks); Cho et al. (2014, GRU) named in the text.* · [[NN-U3 - Quick Revision]] · [[NN - Home]]

> [!warning] PRIORITY 2 — asked in one of the two real papers.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - PU Q7(b) CNN and RNN workflow [7, half]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B; here it is the real paper's CNN-and-RNN question. Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list. All numbers were computed in Python.

---

## Part A — Understand it
**Builds on:** [[NN-U3-07 Backpropagation Network Architecture and Algorithm]] · [[NN-U3-09 Vanishing Gradient and ReLU]] · [[NN-U3-10 Convolutional Neural Networks]]

**The problem.** Feedforward networks (BPN, CNN) map one input to one output and forget it immediately. Many tasks are **sequences** in which order matters and earlier items change the meaning of later ones: the next word of a sentence, the next reading of a temperature sensor, the phoneme at this instant of speech. A feedforward net would need a fixed-size window of the past and a separate weight for every position in it.

**The core idea.** Give the network a **memory**: a **hidden state** hₜ that it carries from one time step to the next. At each step the network reads the current input xₜ and its own previous state hₜ₋₁, and computes a new state **hₜ = tanh(W_xh xₜ + W_hh hₜ₋₁ + b)**, from which the output yₜ is read. The loop from hₜ₋₁ to hₜ is the **recurrent connection**. The **same** weights are used at every step (weight sharing over time), so the network handles sequences of any length with a fixed number of parameters.

**How it works inside.** Draw the loop out over time and you get a deep feedforward network with one layer per time step, all layers sharing W_xh, W_hh and W_hy: this is **unrolling** (unfolding). Training runs ordinary backpropagation on this unrolled network, called **back-propagation through time (BPTT)**: the error at each output is sent back step by step, and the gradients for each shared weight are **added up** over all steps. In the small example hₜ = tanh(0.5xₜ + 0.8hₜ₋₁) with a single input 1 at t = 1, the state is 0.4621, then 0.3537, 0.2757, 0.2170: the network still "remembers" the input three steps later, though the memory fades.

**Why the gating fix works.** Going back one step multiplies the gradient by W_hh × f′. Over many steps the product shrinks (0.8¹⁰ = 0.107, 0.8²⁰ = 0.0115) or blows up (1.2¹⁰ = 6.19): the vanishing and exploding gradient problems again, now over time ([[NN-U3-09 Vanishing Gradient and ReLU]]). The **LSTM** (Hochreiter & Schmidhuber, 1997) adds a **cell state** cₜ that is carried forward by cₜ = fₜcₜ₋₁ + iₜgₜ. The gradient along the cell is multiplied only by the forget gate fₜ, which the network can keep near 1 (0.9¹⁰ = 0.349), so information and gradients survive over long gaps. Input and output gates decide what to write and what to show. The **GRU** does the same with two gates.

**Where it breaks / limits.** Training is sequential (step t needs step t − 1), so it is slow and hard to parallelise. Plain RNNs forget long-range context; even LSTMs struggle with very long sequences. Exploding gradients still need **gradient clipping**. LSTMs have four times the parameters of a plain RNN of the same size. For very long texts, modern systems use attention-based models (transformers), outside this course.

---

## Part B — 14-mark answer (about 7–8 pages)

**Likely questions [predicted]:** "Explain the architecture of a Recurrent Neural Network. How is it trained (BPTT)? What is the vanishing gradient problem in RNNs and how does LSTM solve it?" · "Explain LSTM with a neat diagram of its gates." · "Compare CNN and RNN." (The predicted ones are not from a paper.)

**Asked in the real pre-university paper:** "Explain the operational workflow and architectural principles of Deep Convolutional Neural Networks (CNN) and Recurrent Neural Networks (RNN). How do CNNs handle spatial feature extraction and RNNs process temporal sequences?" [Pre-University 21-11-2026, Q7(b), 7 marks; full answer in Part C below] · "… strategies to overcome local minima and vanishing gradient issues." [Pre-University 21-11-2026, Q6(b); LSTM/GRU gating is one of the strategies].

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (folded and unrolled RNN) · equations |
| 2 | Working step by step · worked scalar numerical (memory) · Diagram 2 (memory fading) |
| 3 | Types of RNN: Diagram 3 + table |
| 4 | BPTT: steps, gradient formula · Diagram 4 (forward and backward through time) |
| 5 | Vanishing/exploding gradients over time (numbers) · LSTM: Diagram 5, gate table |
| 6 | LSTM one-step numerical and why it works · GRU · parameter table |
| 7 | Characteristics · advantages/limitations · applications |
| 7½–8 | CNN vs RNN table · conclusion |

### 1. Introduction
- Feedforward networks have no memory: each input is processed independently.
- Sequential data (text, speech, sensor streams, stock prices) needs the past to interpret the present.
- A **Recurrent Neural Network (RNN)** has a **feedback loop**: its hidden state at time t depends on the input at time t and on its own state at time t − 1.
- Early recurrent nets: Hopfield (1982, associative memory), Jordan (1986) and Elman (1990) simple recurrent networks.
- Plain RNNs struggle with long-range dependencies; **LSTM** (1997) and **GRU** (2014) solve this with gates and power speech recognition, translation and time-series forecasting.

### 2. Definition (draw a box around it)
> [!note] Definition
> A **Recurrent Neural Network (RNN)** is a neural network with feedback connections that processes a sequence x₁, x₂, …, x_T one element at a time and maintains a **hidden state** **hₜ = f(W_xh xₜ + W_hh hₜ₋₁ + b_h)** that summarises the past; the output is **yₜ = g(W_hy hₜ + b_y)**. The same weights are used at every time step, and the network is trained by **back-propagation through time (BPTT)**.

### 3. Diagram 1 — Folded and unrolled RNN
> [!example] ✏️ Draw this in the exam
~~~
   FOLDED (compact)              UNROLLED IN TIME (same weights at every step)
        ┌──W_hh──┐
        ▼        │                  x₁           x₂           x₃           x₄
   x ──► [ h ] ──┘                   │W_xh         │W_xh         │W_xh         │W_xh
         │                           ▼             ▼             ▼             ▼
         ▼ W_hy              h₀ ──► [h₁] ──W_hh──► [h₂] ──W_hh──► [h₃] ──W_hh──► [h₄]
         y                           │W_hy         │W_hy         │W_hy         │W_hy
                                     ▼             ▼             ▼             ▼
                                     y₁            y₂            y₃            y₄
~~~
Explain under it: the loop W_hh carries the state forward; unrolling turns the loop into a chain of identical layers, one per time step, which is what BPTT trains.

**Notation**

| Symbol | Meaning |
|---|---|
| xₜ, yₜ | input and output at time t |
| hₜ | hidden state (memory) at time t; h₀ = 0 |
| W_xh | input → hidden weights |
| W_hh | hidden → hidden (recurrent) weights |
| W_hy | hidden → output weights |
| f, g | hidden activation (tanh); output activation (softmax or linear) |

### 4. Working (forward pass)
1. Set h₀ = 0.
2. For t = 1, 2, …, T: compute **hₜ = tanh(W_xh xₜ + W_hh hₜ₋₁ + b_h)**.
3. Compute the output **yₜ = g(W_hy hₜ + b_y)** (at every step, or only at the end).
4. Compare with targets and add the losses over time: **E = Σₜ Eₜ**.

W_xh carries the new input into the state, W_hh carries the old state forward (this is the memory), and W_hy reads the state out. The **same three matrices are used at every time step** (weight sharing in time), so the number of parameters does not grow with the length of the sequence.

### 5. Worked numerical — memory in a scalar RNN
**Given:** one input unit and one hidden unit, **hₜ = tanh(0.5xₜ + 0.8hₜ₋₁)**, h₀ = 0, input sequence x = 1, 0, 0, 0.

| t | xₜ | Calculation | hₜ | Meaning |
|---|---|---|---|---|
| 1 | 1 | tanh(0.5 × 1 + 0.8 × 0) = tanh(0.5) | 0.4621 | input stored in the state |
| 2 | 0 | tanh(0.8 × 0.4621) = tanh(0.3697) | 0.3537 | remembered with no new input |
| 3 | 0 | tanh(0.8 × 0.3537) | 0.2757 | fading |
| 4 | 0 | tanh(0.8 × 0.2757) | 0.2170 | fading further |

*Meaning:* a feedforward net would output the same thing for x = 0 at t = 2, 3, 4; the RNN's state still carries the earlier input. The memory fades because each step multiplies by 0.8 and squashes with tanh.

> [!example] ✏️ Draw this — Diagram 2: the hidden state remembering and fading
> *Label:* axes (hₜ, time step), the input pulse x₁ = 1 at t = 1, the four values 0.4621, 0.3537, 0.2757, 0.2170.
~~~
   hₜ
   0.46 ┤ ●  (x₁ = 1 arrives)
   0.35 ┤      ●
   0.28 ┤           ●
   0.22 ┤                ●        no new input after t = 1, yet hₜ ≠ 0: memory
        │                         (fades by about × 0.77–0.79 per step)
      0 ┼────┬────┬────┬────┬──── t
             1    2    3    4
   xₜ:       1    0    0    0
~~~

### 6. Diagram 3 — Types of RNN by input/output
> [!example] ✏️ Draw this in the exam
~~~
  ONE-TO-MANY          MANY-TO-ONE            MANY-TO-MANY (same length)   MANY-TO-MANY (encoder–decoder)
  x ─►[h]─►[h]─►[h]    x₁ x₂ x₃               x₁   x₂   x₃                 x₁ x₂ x₃
       │    │    │      ▼  ▼  ▼                ▼    ▼    ▼                  ▼  ▼  ▼
       y₁   y₂   y₃    [h]─[h]─[h]─► y        [h]─►[h]─►[h]                [h]─[h]─[h]─►[h]─[h]─[h]
  image captioning     sentiment, fault        ▼    ▼    ▼                              ▼   ▼   ▼
                       detection               y₁   y₂   y₃                             y₁  y₂  y₃
                                               tagging each step             translation
~~~

| Type | Input → output | Example |
|---|---|---|
| One-to-many | One input → a sequence | Image captioning (image → sentence) |
| Many-to-one | Sequence → one output | Sentiment of a review; machine-fault detection from a sensor series |
| Many-to-many (same length) | Each step gets an output | Part-of-speech tagging; frame labelling in video |
| Many-to-many (encoder–decoder) | Sequence → sequence of another length | Machine translation; speech to text |

### 7. Training: back-propagation through time (BPTT)
1. **Unroll** the RNN over the T steps of the sequence (Diagram 1).
2. **Forward pass** through all steps, storing every hₜ.
3. **Backward pass** from t = T down to 1: the error at step t reaches hₜ from the output yₜ **and** from the next state hₜ₊₁.
4. Because W_xh, W_hh, W_hy are shared, their gradients are **summed over all time steps**: ∂E/∂W_hh = Σₜ ∂Eₜ/∂W_hh.
5. Update the weights by gradient descent. For long sequences, **truncated BPTT** backpropagates only a fixed number of steps.

**The gradient formula behind step 4.** The loss at step T depends on W_hh through every earlier state, so
**∂E_T/∂W_hh = Σₖ (∂E_T/∂h_T) · (∂h_T/∂hₖ) · (∂hₖ/∂W_hh)**, k = 1 … T, where **∂h_T/∂hₖ = Π_{t=k+1}^{T} ∂hₜ/∂hₜ₋₁** is a product of one factor per step. The farther back the step k, the more factors are multiplied: this product is what vanishes or explodes (next section).

> [!example] ✏️ Draw this — Diagram 4: BPTT on the unrolled network
> *Label:* the unrolled states h₁ … h₄ with inputs and losses; forward arrows (solid) left to right; backward gradient arrows (dashed) right to left; "shared W_hh: gradients added".
~~~
   x₁        x₂        x₃        x₄
   │         │         │         │
   ▼  W_hh   ▼  W_hh   ▼  W_hh   ▼
   h₁ ─────► h₂ ─────► h₃ ─────► h₄        FORWARD: store every hₜ
   │ ◄ ─ ─ ─ │ ◄ ─ ─ ─ │ ◄ ─ ─ ─ │        BACKWARD: gradient flows back step by step
   ▼         ▼         ▼         ▼
   E₁        E₂        E₃        E₄        E = E₁ + E₂ + E₃ + E₄
   ∂E/∂W_hh = sum of the contributions from all four steps (one shared W_hh)
~~~

### 8. Vanishing and exploding gradients over time
Going back one step multiplies the gradient by **∂hₜ/∂hₜ₋₁ = W_hh × f′(netₜ)**, with f′ = 1 − hₜ² for tanh.

**In the numerical above:** the factors are 0.8 × (1 − 0.3537²) = 0.6999, 0.8 × (1 − 0.2757²) = 0.7392 and 0.8 × (1 − 0.2170²) = 0.7623, so **∂h₄/∂h₁ = 0.6999 × 0.7392 × 0.7623 = 0.3944**: after three steps less than 40% of the gradient remains.

| Per-step factor | After 10 steps | After 20 steps | Effect |
|---|---|---|---|
| 0.8 | 0.107 | 0.0115 | **Vanishing** — long-range context is not learned |
| 0.9 | 0.349 | — | Slower fading (e.g. LSTM forget gate 0.9) |
| 1.2 | 6.19 | — | **Exploding** — unstable updates |

**Remedies:** gradient clipping (for exploding), careful initialisation of W_hh, and above all **gated units: LSTM and GRU**.

### 9. LSTM (Long Short-Term Memory)
> [!example] ✏️ Draw this in the exam — Diagram 5 (one LSTM cell)
~~~
            cₜ₋₁ ──────────(×)────────────(+)──────────────────► cₜ  (cell state: the memory line)
                            ▲ fₜ            ▲                     │
                            │          (×)──┘                     │ tanh
                            │          ▲   ▲                      ▼
                         [forget]   [input] [g: candidate]      (×) ◄── oₜ [output]
                            ▲          ▲      ▲                   │
   hₜ₋₁ , xₜ ───────────────┴──────────┴──────┴───────────────────┴──────► hₜ
   gates use sigmoid σ (0 to 1); candidate g uses tanh (−1 to 1)
~~~

| Part | Equation | Job |
|---|---|---|
| Forget gate | fₜ = σ(W_f[hₜ₋₁, xₜ] + b_f) | How much of the old memory to keep |
| Input gate | iₜ = σ(W_i[hₜ₋₁, xₜ] + b_i) | How much new information to write |
| Candidate | gₜ = tanh(W_g[hₜ₋₁, xₜ] + b_g) | The new information |
| Cell state | **cₜ = fₜ ⊙ cₜ₋₁ + iₜ ⊙ gₜ** | Updated long-term memory |
| Output gate | oₜ = σ(W_o[hₜ₋₁, xₜ] + b_o) | How much of the memory to show |
| Hidden state | **hₜ = oₜ ⊙ tanh(cₜ)** | Output at time t |

(⊙ = element-by-element product.)

**One-step numerical (scalar):** cₜ₋₁ = 1.0, gate values fₜ = 0.9, iₜ = 0.2, gₜ = 0.5, oₜ = 0.8.
cₜ = 0.9 × 1.0 + 0.2 × 0.5 = **1.0**; hₜ = 0.8 × tanh(1.0) = **0.6093**.

**Why it solves vanishing gradients:** along the cell line, ∂cₜ/∂cₜ₋₁ = fₜ. The network can learn to keep fₜ close to 1, so the gradient survives: with fₜ = 0.9, ten steps keep 0.9¹⁰ = 0.349 of it, against 0.8¹⁰ = 0.107 for a plain recurrent weight of 0.8 (before even counting the tanh slope). The addition (+) in the cell update plays the same role as a residual connection.

### 10. GRU (Gated Recurrent Unit, Cho et al., 2014)
- Two gates: **update gate zₜ** (how much to replace the state) and **reset gate rₜ** (how much of the past to use for the candidate).
- hₜ = (1 − zₜ) ⊙ hₜ₋₁ + zₜ ⊙ h̃ₜ, where h̃ₜ = tanh(W[rₜ ⊙ hₜ₋₁, xₜ]).
- No separate cell state; fewer parameters than LSTM, often similar accuracy.

**Parameter count (input size 2, hidden size 3):**

| Unit | Formula | Parameters |
|---|---|---|
| Plain RNN | 3×2 + 3×3 + 3 | 18 |
| GRU | 3 × 18 | 54 |
| LSTM | 4 × 18 | 72 |

### 11. Characteristics / properties
1. **Memory:** the hidden state carries information across time.
2. **Weight sharing over time:** fixed number of parameters for any sequence length.
3. **Variable-length input and output** (one-to-many, many-to-one, many-to-many).
4. **Order-sensitive:** the same items in a different order give a different result.
5. **Trained by BPTT;** sequential, so slower than feedforward training.
6. **Prone to vanishing/exploding gradients** over long sequences unless gated.

### 12. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Handles sequences of any length | Vanishing/exploding gradients (plain RNN) |
| Remembers context through the hidden state | Sequential computation: slow, hard to parallelise |
| Same weights at every step: compact model | Long-range memory limited even with LSTM |
| LSTM/GRU learn long-term dependencies | LSTM has 4 times the parameters of a plain RNN |

### 13. Applications
- **Speech recognition** and **speech synthesis**.
- **Machine translation**, text generation, next-word prediction.
- **Time-series forecasting:** stock prices, electricity load, weather.
- **IoT sensor streams:** forecasting temperature or energy use from smart-meter readings; detecting abnormal vibration in a machine from its accelerometer sequence (predictive maintenance); recognising human activity from wearable sensor data.
- **Video analysis** (a CNN per frame feeding an RNN over frames), music generation, handwriting recognition.

### 14. Comparison: CNN vs RNN (always include)

| Basis | CNN | RNN |
|---|---|---|
| Data | Grid / spatial (images) | Sequential / temporal (text, speech, sensor streams) |
| Key idea | Convolution + weight sharing over space | Recurrence + weight sharing over time |
| Memory | None between inputs | Hidden state carries the past |
| Connections | Feedforward | Feedback loop |
| Input size | Fixed | Variable length |
| Training | Backpropagation | Back-propagation through time |
| Main difficulty | Data and computation | Vanishing/exploding gradients over time |
| Applications | Image classification, object detection, medical imaging | Speech, translation, time-series forecasting (e.g. IoT data) |

### 15. Conclusion
- An RNN processes a sequence step by step, carrying a hidden state hₜ = tanh(W_xh xₜ + W_hh hₜ₋₁ + b) that acts as memory, with the same weights at every step.
- It is trained by BPTT on the unrolled network; gradients multiplied by W_hh f′ at each step vanish (0.8¹⁰ = 0.107) or explode (1.2¹⁰ = 6.19).
- LSTM and GRU gates keep a memory line whose gradient is multiplied only by a forget gate near 1, making long-range learning possible; RNNs are the natural choice for speech, text and sensor time series, as CNNs are for images.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "Explain the operational workflow and architectural principles of Deep Convolutional Neural Networks (CNN) and Recurrent Neural Networks (RNN). How do CNNs handle spatial feature extraction and RNNs process temporal sequences?" [Pre-University 21-11-2026, Q7(b), 7 marks]
(The same answer, written by section, is in [[PU 2026-11-21 Section C (Unit III)]]; the numbers here match it.)

*Page plan: Page 1: introduction, definitions, Diagram 1 (CNN) · Page 2: CNN workflow, spatial feature extraction, edge example · Page 3: Diagram 2 (RNN unrolled), RNN workflow, temporal processing with the memory table · Page 3½–4: comparison and advantages tables, conclusion.*

### C1. Introduction
Plain fully connected networks ignore structure: they treat a pixel in one corner like its neighbour, and a word at the start of a sentence like one at the end. A **CNN** exploits **spatial** structure (neighbouring pixels are related); an **RNN** exploits **temporal** structure (order matters). Both are trained by backpropagation.

### C2. Definitions
> [!note] Definitions
> A **CNN** is a feedforward network in which some layers compute **convolutions**: small learnable filters slide over the input with the **same weights at every position**, producing feature maps; pooling and fully connected layers follow.
> An **RNN** is a network with a **feedback loop**: it processes a sequence one element at a time and keeps a **hidden state** hₜ that depends on the current input and the previous state, so it remembers what came before.

### C3. CNN: architecture and workflow
> [!example] ✏️ Draw this (Diagram 1)
~~~
 image ─► [CONV + ReLU] ─► [POOL] ─► [CONV + ReLU] ─► [POOL] ─► flatten ─► [FC] ─► softmax ─► class
  28×28    26×26 maps       13×13     deeper features                                ("7")
           (3×3 filters)    (2×2)
~~~
1. **Convolution:** filters (e.g. 3×3) slide over the image; each position gives a weighted sum of a local patch, forming a **feature map** (28 − 3 + 1 = 26, so 26×26).
2. **ReLU**, f(x) = max(0, x), adds non-linearity.
3. **Pooling** (2×2 max) shrinks 26×26 to 13×13, keeping the strongest responses.
4. **Repeat:** early filters find edges, deeper ones shapes and objects.
5. **Flatten + fully connected + softmax** give class probabilities.
6. **Training:** backpropagation; filters are learned, not designed.

### C4. How a CNN handles spatial features
- **Local receptive field:** each neuron sees a small patch, so it learns local patterns.
- **Weight sharing:** one filter everywhere: a 784 → 676 fully connected layer needs 784 × 676 = **529,984** weights, one 3×3 filter needs **9 + 1**; a feature is found wherever it appears.
- **Pooling:** tolerance to small shifts.
- **Hierarchy:** edges → textures → parts → objects.

**Example:** a 6×6 image, left half 0, right half 1, with the vertical-edge filter K = [ [−1, 0, 1], [−1, 0, 1], [−1, 0, 1] ]: the patch over columns 2–4 has rows [0, 0, 1], giving 1 per row and **3** in total. Every row of the 4×4 feature map is [0, 3, 3, 0] (3 on the edge, 0 on flat regions), and 2×2 max pooling gives [ [3, 3], [3, 3] ].

### C5. RNN: architecture and workflow
> [!example] ✏️ Draw this (Diagram 2)
~~~
  folded:           unrolled in time:
   ┌──┐              x₁         x₂         x₃
   ▼  │               ▼          ▼          ▼
  [h]─┘     ═►   h₀ ─►[h₁]─W_hh─►[h₂]─W_hh─►[h₃]
   ▲                  ▼          ▼          ▼
   x                  y₁         y₂         y₃
~~~
1. Start with h₀ = 0.
2. Each step: **hₜ = f(W_xh xₜ + W_hh hₜ₋₁ + b)**, output **yₜ = g(W_hy hₜ)** (f usually tanh).
3. **Shared weights across time:** any sequence length works.
4. **Training: back-propagation through time (BPTT):** unroll over the sequence and backpropagate through all steps, summing the gradients of the shared weights.
5. **Limit:** each backward step multiplies the gradient by W_hh × f′, so long-range dependencies fade; LSTM and GRU gates fix this.

### C6. How an RNN processes temporal sequences
It reads one element at a time and **carries context forward** in hₜ. Scalar example hₜ = tanh(0.5xₜ + 0.8hₜ₋₁), input 1 at t = 1 then zeros:

| t | xₜ | hₜ | Meaning |
|---|---|---|---|
| 1 | 1 | tanh(0.5) = 0.4621 | input stored in the state |
| 2 | 0 | tanh(0.8 × 0.4621) = 0.3537 | remembered with no new input |
| 3 | 0 | 0.2757 | fading |
| 4 | 0 | 0.2170 | fading further |

**Problem:** the gradient through time is multiplied by W_hh (times f′) at each step: 0.8 per step gives 0.8¹⁰ = 0.107 after 10 steps and 0.0115 after 20 (**vanishing**); 1.2 per step gives 6.19 after 10 (**exploding**). **LSTM/GRU** add gates (input, forget, output) and a cell state that control what to keep, solving this.

### C7. Comparison

| Basis | CNN | RNN |
|---|---|---|
| Data | Grid / spatial (images) | Sequential / temporal (text, speech, sensors) |
| Key idea | Convolution + sharing over space | Recurrence + sharing over time |
| Memory | None between inputs | Hidden state carries the past |
| Connections | Feedforward | Feedback loop |
| Training | Backpropagation | BPTT |
| Applications | Image classification, medical imaging | Speech, translation, IoT time series |

| Network | Advantages | Limitations |
|---|---|---|
| CNN | Few parameters; shift-tolerant; learns features | Needs much labelled data; ignores time order |
| RNN | Any sequence length; remembers context | Vanishing/exploding gradients; slow sequential training |

### C8. Conclusion
Both are trained by backpropagation, but each adds a structural assumption: locality in space (CNN) or order in time (RNN), which lets it learn far more efficiently than a plain fully connected network. Use a CNN for images and grids and an RNN (LSTM/GRU) for sequences.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker (about 200–250 words, one page): **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) What is a recurrent neural network? What is its hidden state?
**Definition.** A **recurrent neural network (RNN)** is a neural network with a feedback loop that processes a sequence one element at a time. Its **hidden state** hₜ is a vector that summarises everything the network has seen up to time t: **hₜ = tanh(W_xh xₜ + W_hh hₜ₋₁ + b)**.

**Explanation.** A feedforward network treats every input independently. An RNN feeds its previous state back into itself, so the output at time t depends on the current input and on the past. The same weights W_xh, W_hh and W_hy are used at every step, so one small network handles sequences of any length. The hidden state is the network's short-term memory.

~~~
        ┌── W_hh ──┐
        ▼          │
   xₜ ──► [ hₜ ] ───┘ ──► yₜ = g(W_hy hₜ)
~~~

| Step t | xₜ | hₜ = tanh(0.5xₜ + 0.8hₜ₋₁) |
|---|---|---|
| 1 | 1 | 0.4621 |
| 2 | 0 | 0.3537 |
| 3 | 0 | 0.2757 |

**Key points.**
- Feedback (recurrent) connection W_hh.
- Weights shared over time.
- Trained by back-propagation through time.
- Order of inputs matters.

**Example.** Predicting the next temperature reading of an IoT sensor from the last few readings: the hidden state carries the recent trend, so a rising sequence and a falling sequence that end at the same value give different forecasts.

**Conclusion.** The hidden state is what gives an RNN memory.

### (b) What is back-propagation through time (BPTT)?
**Definition.** **Back-propagation through time** is the training algorithm for RNNs: the network is **unrolled** over the time steps of a sequence into a deep feedforward network whose layers share weights, and ordinary backpropagation is applied to it, with the gradients of each shared weight **summed over all time steps**.

**Explanation.** In the unrolled network, the error at step t reaches the hidden state hₜ both from the output yₜ and from the next state hₜ₊₁. Going back one step multiplies the gradient by ∂hₜ/∂hₜ₋₁ = W_hh × f′. Long sequences make long chains of such factors, which is why gradients vanish or explode; **truncated BPTT** limits the backward pass to a fixed number of steps.

~~~
   forward:   h₀ ─► h₁ ─► h₂ ─► h₃ ─► h₄   (store every hₜ)
   backward:  ∂E/∂h₁ ◄─ ∂E/∂h₂ ◄─ ∂E/∂h₃ ◄─ ∂E/∂h₄   (× W_hh f′ each step)
~~~

| Steps back | Factor 0.8 per step |
|---|---|
| 10 | 0.107 |
| 20 | 0.0115 |

**Key points.**
- Unroll → forward through all steps → backward through all steps → sum shared gradients → update.
- Memory cost grows with sequence length (all states stored).
- Needs gradient clipping for exploding gradients.

**Example.** In hₜ = tanh(0.5xₜ + 0.8hₜ₋₁) with x = 1, 0, 0, 0, the gradient factor ∂h₄/∂h₁ = 0.6999 × 0.7392 × 0.7623 = 0.3944.

**Conclusion.** BPTT is backpropagation on the RNN drawn out over time.

### (c) What is an LSTM? Name its gates.
**Definition.** **Long Short-Term Memory** (Hochreiter & Schmidhuber, 1997) is a gated recurrent unit with a separate **cell state** cₜ and three gates, **forget, input and output**, that decide what to erase, what to write and what to show. It solves the vanishing gradient problem of plain RNNs.

**Explanation.** The cell state is updated by **cₜ = fₜcₜ₋₁ + iₜgₜ** and the output is **hₜ = oₜ tanh(cₜ)**. Each gate is a sigmoid (0 to 1) of [hₜ₋₁, xₜ]. Along the cell line the gradient is multiplied only by the forget gate fₜ; when fₜ is near 1, information and gradient pass through many steps almost unchanged.

| Gate | Formula | Role |
|---|---|---|
| Forget fₜ | σ(W_f[hₜ₋₁, xₜ] + b_f) | Keep or erase old memory |
| Input iₜ | σ(W_i[hₜ₋₁, xₜ] + b_i) | How much new information to write |
| Output oₜ | σ(W_o[hₜ₋₁, xₜ] + b_o) | How much memory to output |

**Key points.**
- Cell state = long-term memory; hidden state = output.
- Forget gate near 1: 0.9¹⁰ = 0.349 survives 10 steps, against 0.8¹⁰ = 0.107 for a plain RNN weight of 0.8.
- Four times the parameters of a plain RNN (72 vs 18 for input 2, hidden 3).
- GRU is a lighter two-gate version.

**Example.** cₜ₋₁ = 1.0, fₜ = 0.9, iₜ = 0.2, gₜ = 0.5, oₜ = 0.8: cₜ = 0.9 + 0.1 = 1.0 and hₜ = 0.8 × tanh(1.0) = 0.6093.

**Conclusion.** LSTM gates protect a memory line, so long-range context can be learned.

### (d) Differentiate CNN and RNN.
**Definition.** A **CNN** is a feedforward network that extracts **spatial** features with small shared filters (convolution) and pooling. An **RNN** is a feedback network that processes **sequences**, keeping a hidden state that carries the past forward in time.

**Explanation.** A CNN assumes that nearby inputs are related and that a pattern can appear anywhere in space, so it shares weights over **positions**. An RNN assumes that the order of inputs matters, so it shares weights over **time steps** and keeps memory. A CNN takes fixed-size inputs and has no memory between inputs; an RNN takes sequences of any length.

| Basis | CNN | RNN |
|---|---|---|
| Data | Images, grids | Text, speech, sensor streams |
| Sharing | Over space | Over time |
| Memory | None | Hidden state |
| Connections | Feedforward | Feedback loop |
| Training | Backpropagation | BPTT |
| Main problem | Data and compute hungry | Vanishing/exploding gradients |

**Key points.**
- Both learn features automatically and are trained by gradient descent.
- They can be combined: a CNN per video frame feeding an RNN over frames.
- Use a CNN for "where", an RNN for "when".

**Example.** Recognising a digit in an image: CNN. Forecasting tomorrow's energy use from a smart meter's hourly readings: RNN (LSTM).

**Conclusion.** CNNs handle spatial structure, RNNs temporal structure.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Definition + Diagram 1 (folded and unrolled) + equations + memory numerical + BPTT + vanishing/exploding table + LSTM diagram with gate table + applications + CNN vs RNN table fills 7–8 pages for a 14-marker.

## Check your understanding
1. In the scalar example, what would h₂, h₃, h₄ be if W_hh were 0 instead of 0.8, and what does that say about the network's memory?
   *Hint:* With no recurrent weight, does hₜ depend on hₜ₋₁ at all?
2. Why does making the forget gate close to 1 help the gradient, while making W_hh close to 1 in a plain RNN does not fully help?
   *Hint:* Compare ∂cₜ/∂cₜ₋₁ = fₜ with ∂hₜ/∂hₜ₋₁ = W_hh × (1 − hₜ²).
3. Why must the gradients of W_hh be added over all time steps in BPTT rather than computed once?
   *Hint:* How many times is the same W_hh used in the unrolled network?

> [!tip] Remember (last-minute)
> - **hₜ = tanh(W_xh xₜ + W_hh hₜ₋₁ + b)**, yₜ = g(W_hy hₜ); same weights every step.
> - Memory example (0.5, 0.8): 0.4621 → 0.3537 → 0.2757 → 0.2170.
> - **BPTT** = unroll + backprop + sum shared gradients; factor W_hh f′ per step → 0.8¹⁰ = 0.107 (vanish), 1.2¹⁰ = 6.19 (explode).
> - **LSTM:** cₜ = fₜcₜ₋₁ + iₜgₜ, hₜ = oₜ tanh(cₜ); forget/input/output gates; GRU = update + reset.
> - CNN = space (filters, pooling); RNN = time (state, recurrence). IoT forecasting → RNN/LSTM.

---
Previous: [[NN-U3-10 Convolutional Neural Networks]] · Next: [[NN-U4-01 Associative Memory and Its Types]] · [[NN-U3 - Quick Revision]]
