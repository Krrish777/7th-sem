---
type: "topic"
subject: "Neural Networks"
unit: 1
syllabus_topics:
  - "Structure & Function of a single Neuron"
priority: "P1 — very high"
past_paper_count: 2
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit I · Topic 3: Structure and Function of a Single Neuron (exam-answer format)

*[outside prof's notes]: Sivanandam & Deepa ch. 2, Zurada ch. 2, Haykin ch. 1, Fausett ch. 1* · [[NN-U1 - Quick Revision]] · [[NN - Home]]

> [!danger] ⭐ PRIORITY 1: asked in the real GU university paper as a long answer, or in both papers. Study this first and write it at full length.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q3 … Also explain function of a single neuron [14]
> - PU Q2(a) Biological neuron architecture with neat diagram [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A is the idea in 2 minutes. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3–3½ pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**.

---

## Part A — Understand it
**Builds on:** [[NN-U1-02 Biological Neurons and Memory]]

**The problem.** A neuron receives signals from thousands of other neurons at once, some pushing it to act and some holding it back. It has to turn all of that into a single decision that it can pass on: fire, or stay quiet. How does one cell do that, and what does each of its parts contribute?

**The core idea.** The neuron is a one-way **collect → add → decide → transmit** machine. **Dendrites** collect incoming signals, the **soma** (cell body) adds them up, the **axon hillock** compares the total with a **threshold**, and if the threshold is crossed the **axon** carries a pulse to the **synapses**, which pass it to the next neurons.

**How it works inside.** At rest the inside of the cell sits at about **−70 mV**. Each incoming signal shifts this voltage a little: an **excitatory** synapse raises it, an **inhibitory** synapse lowers it. The soma adds these shifts — from different synapses at the same moment (**spatial summation**) and from the same synapse in quick succession (**temporal summation**). If the voltage at the axon hillock reaches about **−55 mV**, sodium channels open and the cell fires an **action potential**: the voltage shoots to about +30 mV and falls back within about 1–2 ms. The spike travels down the axon without shrinking (myelin makes it jump between gaps, which is faster) and releases neurotransmitter at the synapses.

**Why it works.** The threshold turns a messy sum of many small inputs into one clean, **all-or-none** answer that can travel long distances without fading. Because every spike is the same size, the neuron signals "how strongly" by **how often** it fires (firing rate); a **refractory period** after each spike sets an upper limit on that rate. Weighted summation plus a threshold is exactly a decision rule — which is why the artificial neuron copies it as y = f(Σ wᵢxᵢ + b).

**Where it breaks.** A single neuron is slow (about 1 ms per operation, against about 1 ns for a transistor) and noisy, so the brain's power comes from billions of neurons working in parallel, not from any one of them. Real neurons also use spike timing, many different chemicals and delays — details the simple artificial neuron throws away.

---

## Part B — 14-mark answer (about 7–8 pages)

> [!tip] Exam focus
> **(a) Real questions on this topic:** GU Q3 "What is ANN? Why need of ANN? Also explain function of a single neuron." [14] · PU Q2(a) "Explain the biological neuron architecture with a neat diagram and map each anatomical component to the mathematical model of an Artificial Neuron (ANN). Highlight the role of synaptic weights and threshold/bias." [7].
> **(b) How it can be asked as a 14-marker, and (c) what to write in which order:**
> 1. **The GU Q3 form (joined with Need of ANN).** First half (about 4 pages) from [[NN-U1-01 Need of ANN]] Part B: definition of ANN, Diagram 1, limitations of conventional computers, need points. Second half (about 3-4 pages) from here: Definition → Diagram 1 (neuron) → parts table → Function steps with Diagram 2 (flow) → Diagram 5 (action potential) → Diagram 6 (bio → artificial mapping) → comparison table.
> 2. **"Explain the structure and function of a biological neuron with a neat diagram."** Write this whole Part B in order.
> 3. **"Explain the biological neuron and map it to the artificial neuron; role of weights and threshold/bias"** (the PU form at 14 marks). Introduction → Definition → Diagram 1 → parts table (its ANN column) → synapse (Diagram 3) → summation (Diagram 4) → worked illustration → Diagram 6 → comparison table; add the weights/bias points from [[NN-U1-04 Biological Neuron Equivalencies]].
> 4. **"What is a biological neuron? Explain how it fires (action potential), with spatial and temporal summation."** Introduction → Definition → Diagram 1 → Function steps (Diagram 2) → synapse (Diagram 3) → summation table and Diagram 4 → action potential (Diagram 5) → worked illustration → characteristics → conclusion.


**Likely questions [predicted]:** "Explain the structure and function of a biological neuron with a neat diagram." · "Describe the parts of a neuron and explain how a neuron fires (action potential)." · Often combined with memory (Topic 2) or with the biological–artificial mapping (Topic 4). · **Asked:** "Explain the biological neuron architecture with a neat diagram and map each anatomical component to the mathematical model of an Artificial Neuron (ANN). Highlight the role of synaptic weights and threshold/bias." [Pre-University 21-11-2026, Q2(a), 7 marks]

**Page plan**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (labelled neuron) |
| 2 | Parts of the neuron — structure and function of each (table + points) |
| 3 | Function: how the neuron fires — resting potential, summation, threshold · Diagram 2 (flow) |
| 4 | Synaptic transmission · Diagram 3 (synapse close-up) · excitatory vs inhibitory table |
| 5 | Spatial vs temporal summation table · Diagram 4 (summation to threshold) · Action potential, Diagram 5 (spike graph) |
| 6 | Refractory period and rate coding · Worked illustration · Types of neurons |
| 7 | Characteristics · Advantages/limitations · Applications |
| 7½–8 | Diagram 6 (bio → artificial mapping) · Comparison table · Conclusion |

### 1. Introduction
- The **neuron** is the basic structural and functional unit of the nervous system, just as the transistor is for a computer chip.
- The human brain contains about **10¹¹ neurons**, each connected to **10³–10⁴** others, giving about **10¹⁴–10¹⁵** connections.
- Each neuron is slow (about **1 ms** per operation) but the brain is powerful because billions of them work **in parallel**.
- A single neuron behaves like a tiny decision unit: it **adds** the signals it receives and **fires** only if the sum crosses a threshold.
- Understanding this unit is the first step in designing an artificial neuron.

### 2. Definition (draw a box around it)
> [!note] Definition
> A **biological neuron** is a nerve cell that receives electrical and chemical signals from other neurons through its **dendrites**, integrates (sums) them in its **cell body (soma)**, and, if the combined signal exceeds a **threshold** at the **axon hillock**, generates an all-or-none electrical pulse (**action potential**) that travels along its **axon** to other neurons through **synapses**.

### 3. Diagram 1 — Structure of a biological neuron
> [!example] ✏️ Draw this in the exam
~~~
                 DENDRITES (receive inputs)
              ╲   ╲  │  ╱   ╱
               ╲   ╲ │ ╱   ╱
                ┌───────────┐
   dendrites ───│   SOMA    │───  dendrites
                │ (nucleus) │
                └─────┬─────┘
                      ▼  AXON HILLOCK (threshold, spike starts here)
                      ║
                   ┌──╨──┐  MYELIN SHEATH (insulation, speeds signal)
                   └──╥──┘
                      ║   ← node of Ranvier (gap in myelin)
                   ┌──╨──┐
                   └──╥──┘
                      ║   AXON (carries output spike)
                ╱─────╨─────╲
               ╱      │      ╲     AXON TERMINALS (branched ends)
              ▷|     ▷|      ▷|    SYNAPSES (connect to next neurons)
~~~
Explain under it (3 lines): signals flow **one way** — dendrites → soma → axon hillock → axon → terminals → synapses; the soma adds, the hillock decides, the axon transmits; this one-way flow is what an artificial neuron copies.

### 4. Parts of the neuron — structure and function

| Part | Structure | Function | ANN equivalent |
|---|---|---|---|
| **Dendrites** | Thin, tree-like branching fibres around the soma | Receive signals from other neurons (thousands of inputs) | Inputs x₁ … xₙ |
| **Soma (cell body)** | Contains the nucleus and cell machinery; 10–80 μm | Keeps the cell alive; **sums** incoming signals over space and time | Summing junction Σ |
| **Nucleus** | Inside the soma | Holds genetic material, controls cell activity | — |
| **Axon hillock** | Cone-shaped region where the axon leaves the soma | **Compares** the summed voltage with the threshold; starts the spike | Threshold θ / activation |
| **Axon** | Single long fibre (from under 1 mm to over 1 m) | **Carries** the output spike away from the soma | Output line y |
| **Myelin sheath** | Fatty insulating layer around the axon, with gaps (nodes of Ranvier) | **Speeds up** conduction (signal jumps node to node) | — (speed) |
| **Axon terminals** | Branched endings of the axon | **Distribute** the output to many neurons (fan-out) | Output sent to many neurons |
| **Synapse** | Tiny gap (≈ 20 nm) between terminal and next dendrite | **Passes** the signal chemically; its **strength** sets the influence | Weight wᵢ |

Write each part as a sub-point with 2 lines in the exam: what it looks like → what it does → its ANN equivalent.

### 5. Function — how a neuron processes signals
> [!example] ✏️ Draw this in the exam
~~~
   signals from other neurons
            │
            ▼
   ┌────────────────────┐
   │ DENDRITES receive  │  each synapse adds a small + or − voltage
   └─────────┬──────────┘
             ▼
   ┌────────────────────┐
   │ SOMA sums them     │  spatial + temporal summation
   └─────────┬──────────┘
             ▼
   ┌────────────────────┐     no (below −55 mV)
   │ AXON HILLOCK:      │──────────────────────► stays at rest (−70 mV)
   │ sum ≥ threshold?   │
   └─────────┬──────────┘
             │ yes
             ▼
   ┌────────────────────┐
   │ ACTION POTENTIAL   │  all-or-none spike, ~+30 mV, ~1 ms
   └─────────┬──────────┘
             ▼
   ┌────────────────────┐
   │ AXON → SYNAPSES    │  neurotransmitter released to next neurons
   └────────────────────┘
~~~
**Step by step (write as numbered points):**
1. **Resting potential:** with no input, the inside of the neuron is about **−70 mV** compared to the outside. Ion pumps keep sodium (Na⁺) outside and potassium (K⁺) inside.
2. **Receiving input:** at each synapse, neurotransmitter from the previous neuron opens ion channels on the dendrite. An **excitatory** input raises the voltage slightly (depolarisation); an **inhibitory** input lowers it (hyperpolarisation).
3. **Summation:** the soma adds all these small changes.
   - **Spatial summation:** inputs arriving at the **same time** from **different** synapses are added.
   - **Temporal summation:** inputs arriving **quickly one after another** at the **same** synapse are added before they fade.
4. **Threshold check:** if the voltage at the axon hillock reaches about **−55 mV**, the neuron fires; otherwise it stays quiet.
5. **Action potential:** Na⁺ channels open, Na⁺ rushes in and the voltage shoots to about **+30 mV**; then K⁺ flows out and the voltage falls back, briefly dipping below −70 mV.
6. **Propagation:** the spike travels down the axon without losing size; myelin makes it jump from node to node (**saltatory conduction**).
7. **Transmission:** at the terminals the spike releases neurotransmitter into the synapses, and the cycle starts in the next neurons.

### 6. Synaptic transmission — how one neuron talks to the next
The axon of one neuron does not touch the next neuron. Between them is a gap of about 20 nm, the **synaptic cleft**, and the electrical spike cannot jump it. The signal crosses chemically, in four steps:
1. The spike arrives at the **presynaptic terminal** (the end of the sending axon).
2. It makes small sacs (**vesicles**) release a chemical messenger, the **neurotransmitter**, into the cleft.
3. The neurotransmitter crosses the cleft and binds to **receptors** on the dendrite of the receiving (**postsynaptic**) neuron.
4. The receptors open ion channels, which push the receiving neuron's voltage up (excitatory) or down (inhibitory) by a small amount.

How much the voltage moves depends on how much transmitter is released and how many receptors there are. This amount is the **synaptic strength**, and it is the quantity that the artificial neuron calls the **weight**. Learning in the brain changes these strengths.

> [!example] ✏️ Draw this (Diagram 3: a synapse, close-up)
~~~
        PRESYNAPTIC TERMINAL (end of sending axon)
        ┌───────────────────────────┐
        │   spike arrives  ▼        │
        │   ○ ○ ○  vesicles full    │
        │    ○ ○   of transmitter   │
        └──────┬──────┬──────┬──────┘
               ·  ·   ·  ·   ·  ·      ← neurotransmitter crosses
          ═════════════════════════     SYNAPTIC CLEFT (≈ 20 nm)
        ┌──▼▼──────▼▼──────▼▼───────┐
        │  receptors open channels  │
        │  voltage ↑ (excitatory)   │
        │  or ↓ (inhibitory)        │
        └───────────────────────────┘
        POSTSYNAPTIC DENDRITE (receiving neuron)
~~~
Label the terminal, vesicles, cleft, receptors and the receiving dendrite; write "strength = weight" beside the cleft.

| Basis | Excitatory synapse | Inhibitory synapse |
|---|---|---|
| Effect on receiving neuron | Raises voltage (depolarises) | Lowers voltage (hyperpolarises) |
| Moves neuron | Towards threshold, helps it fire | Away from threshold, blocks firing |
| Typical transmitter | Glutamate | GABA |
| ANN equivalent | Positive weight (+w) | Negative weight (−w) |

### 7. Spatial and temporal summation (how the soma adds)
Each synaptic input moves the voltage by only a few millivolts, while the neuron needs a rise of about 15 mV (−70 mV to −55 mV) to fire. So a single input almost never fires a neuron; inputs must be **added**. The soma adds them in two ways:

| Basis | Spatial summation | Temporal summation |
|---|---|---|
| What is added | Inputs from **different** synapses | Repeated inputs at the **same** synapse |
| Timing | Arriving at the **same time** | Arriving **quickly one after another** |
| Worked example | Two excitatory inputs of +8 mV and one inhibitory of −5 mV: −70 + 16 − 5 = −59 mV → silent; three excitatory + one inhibitory: −70 + 24 − 5 = −51 mV → fires | One input of +6 mV three times: −64, −58, −52 mV → fires on the third |
| ANN equivalent | Σ over inputs, Σ xᵢwᵢ | Rate coding / real-valued input strength |

> [!example] ✏️ Draw this (Diagram 4: temporal summation reaching threshold)
~~~
  voltage (mV)
   −52 ┤                         ●  ← 3rd input: crosses threshold → SPIKE
   −55 ┤- - - - - - - - - - - - -│- - - - - -  THRESHOLD
   −58 ┤                 ●───────┘
   −64 ┤         ●───────┘
   −70 ┤━━━━━━━━━┘  RESTING
       └─────────┼───────┼───────┼──────────► time
              input 1  input 2  input 3   (each +6 mV)
~~~
Label resting (−70 mV), threshold (−55 mV) and each input's step of +6 mV; mark where the spike starts.

### 8. Diagram 5 — The action potential (spike)
> [!example] ✏️ Draw this in the exam
~~~
  voltage (mV)
   +30 ┤              ●  peak
       │             ╱ ╲
       │            ╱   ╲        ② repolarisation (K⁺ flows out)
     0 ┤           ╱     ╲
       │  ① depolarisation ╲
       │  (Na⁺ rushes in)    ╲
   −55 ┤- - - - - ●- - - - - -╲- - - - - - - -  THRESHOLD
       │         ╱             ╲
   −70 ┤━━━━━━━━╱               ╲         ╱━━━━━  RESTING
       │                         ╲_______╱  ③ hyperpolarisation
       │                        (refractory period)
       └──────────────────────────────────────────► time (≈ 1–2 ms)
~~~
**Key properties of the spike:**
- **All-or-none:** if threshold is reached, the spike is always the same size; if not, nothing happens. There is no "half spike".
- **Refractory period** (a few ms after each spike): the neuron cannot fire again at once (absolute) or needs a stronger input (relative). This limits the maximum firing rate.
- **Rate coding:** because spike size is fixed, a stronger input is signalled by **more spikes per second**. This is why artificial neurons use a real-valued output (like a sigmoid) — it represents the firing rate.

### 9. Worked illustration — the neuron as a threshold unit
Treat each active input as 1, give each synapse a strength (excitatory +, inhibitory −) and let the neuron fire if the sum ≥ 0.5. Synapse strengths: w₁ = +0.5, w₂ = +0.4 (excitatory), w₃ = −0.3 (inhibitory).

| Active inputs (x₁, x₂, x₃) | Sum = 0.5x₁ + 0.4x₂ − 0.3x₃ | Sum ≥ 0.5? | Neuron |
|---|---|---|---|
| (1, 1, 0) | 0.9 | yes | fires |
| (1, 1, 1) | 0.6 | yes | fires (inhibition not strong enough) |
| (1, 0, 1) | 0.2 | no | silent |
| (0, 1, 0) | 0.4 | no | silent |

Temporal summation in numbers: if one excitatory input raises the voltage by 6 mV each time and the neuron starts at −70 mV with threshold −55 mV, it needs 3 quick inputs (−70 + 3 × 6 = −52 mV ≥ −55 mV) before it fires.
Lesson: the neuron's decision depends on **which** inputs are active and **how strong** their synapses are — exactly a weighted sum with a threshold.

### 10. Types of neurons (classification)

| Basis | Type | Role / shape |
|---|---|---|
| Function | **Sensory (afferent)** | Carry signals from sense organs to the brain |
| Function | **Motor (efferent)** | Carry signals from the brain to muscles and glands |
| Function | **Interneurons** | Connect neurons inside the brain and spinal cord; do most of the "computing" |
| Structure | **Multipolar** | One axon, many dendrites (most brain neurons) |
| Structure | **Bipolar** | One axon, one dendrite (retina, smell) |
| Structure | **Unipolar** | One process that splits in two (sensory neurons) |

ANN link: input units ≈ sensory neurons, hidden units ≈ interneurons, output units ≈ motor neurons.

### 11. Characteristics of a biological neuron
1. **Many inputs, one output:** thousands of dendritic inputs, one axon (which then branches).
2. **Integration:** adds excitatory and inhibitory inputs over space and time.
3. **Threshold behaviour:** fires only above a threshold — a non-linear decision.
4. **All-or-none spikes, rate-coded strength.**
5. **Slow but parallel:** about 1 ms per operation, but billions operate together.
6. **Adaptive synapses:** strengths change with experience (learning and memory, Topic 2).
7. **Low power:** the whole brain uses about 20 W.

### 12. Advantages and limitations of the neuron as a computing unit

| Advantages | Limitations |
|---|---|
| Simple operation (sum + threshold) that is easy to copy | Very slow: ~1 ms per step vs ~1 ns for a transistor |
| Massive fan-in and fan-out → huge connectivity | Fires only a few hundred times per second at most |
| Learns by changing synapses | Real neurons are far more complex (timing, chemistry) than any model |
| Fault tolerant in large numbers | Individual neurons are noisy and unreliable |
| Very energy-efficient | Cannot be "re-programmed" directly |

### 13. Applications of this knowledge (why engineers study it)
- **Design of the artificial neuron:** the McCulloch–Pitts and perceptron models copy dendrites, sum, threshold and axon.
- **Activation functions:** step functions copy all-or-none firing; sigmoids copy the firing **rate**.
- **Spiking neural networks and neuromorphic chips** (e.g., event-driven hardware) copy spikes for low-power IoT and edge devices.
- **Medicine:** understanding firing helps in brain–computer interfaces and in diagnosing disorders from EEG.

### 14. Comparison: biological neuron vs artificial neuron

| Basis | Biological neuron | Artificial neuron |
|---|---|---|
| Inputs | Dendrites (thousands) | Input lines x₁ … xₙ |
| Connection strength | Synaptic strength | Weight wᵢ |
| Processing | Soma sums potentials | Σ wᵢxᵢ + b |
| Decision | Threshold at axon hillock (~−55 mV) | Activation function f with threshold θ |
| Output | Spike train on axon (rate-coded) | A number y |
| Speed | ~1 ms | ~1 ns |
| Learning | Synaptic plasticity | Weight update rule |

> [!example] ✏️ Draw this (Diagram 6: biological neuron mapped to the artificial neuron)
~~~
   BIOLOGICAL NEURON                         ARTIFICIAL NEURON
   dendrites ─────────────────────────────►  inputs x₁ … xₙ
   synapse strengths (+ excit., − inhib.) ►  weights w₁ … wₙ (+ / −)
   soma (adds potentials) ────────────────►  Σ : y_in = Σ xᵢwᵢ + b
   axon hillock (fires at −55 mV) ────────►  activation f with threshold θ
   axon (spike train) ────────────────────►  output y = f(y_in)
   synaptic change with experience ───────►  learning rule (Δw)

        x₁ ──w₁──┐
        x₂ ──w₂──┼──► [ Σ + b ] ──► [ f ] ──► y
        xₙ ──wₙ──┘
~~~
Label each arrow with the pair it maps; the small neuron below shows where each part sits in the model.

**Role of weights and threshold/bias.** The weight copies the synaptic strength: a large positive weight is a strong excitatory synapse, a negative weight an inhibitory one, and learning changes weights just as experience changes synapses. The threshold θ copies the firing level of the axon hillock; writing it as a **bias** b = −θ moves it into the weighted sum, so the neuron fires when y_in = Σxᵢwᵢ + b ≥ 0. Changing b shifts how easily the neuron fires, like a neuron that is already close to (or far from) its threshold.

### 15. Conclusion
- The neuron is the basic unit of the brain: **dendrites receive, soma sums, axon hillock decides, axon transmits, synapses pass on.**
- It fires an all-or-none action potential when the summed input crosses a threshold, and codes strength by firing rate.
- Its strength comes not from speed but from **massive parallelism and adaptive synapses**.
- This simple "weighted sum + threshold" behaviour is the blueprint of the artificial neuron studied in the next topics.

---

## Part C — The 7-mark answer (about 3.5-4 pages)

**Likely 7-mark question:** "Explain the structure and function of a biological neuron with a neat diagram. How does a neuron fire?" [predicted] · The first half of [Pre-University 21-11-2026, Q2(a)] asks the same ("Explain the biological neuron architecture with a neat diagram…"); for its mapping half, see [[NN-U1-04 Biological Neuron Equivalencies]] Part C.

*Page plan: Page 1: introduction, definition, Diagram 1 (labelled neuron) · Page 2: parts table, how the neuron processes signals (7 steps) · Page 3: Diagram 2 (action potential), properties of the spike, worked illustration · Page 3½–4: advantages and limitations, Diagram 3 (mapping to the artificial neuron), conclusion.*

### 1. Introduction
The neuron is the basic structural and functional unit of the nervous system. The human brain has about 10¹¹ neurons, each connected to 10³–10⁴ others, giving about 10¹⁴–10¹⁵ connections. Each neuron is slow (about 1 ms per operation), but billions work in parallel. A single neuron acts as a small decision unit: it adds the signals it receives and fires only if the sum crosses a threshold.

### 2. Definition
> [!note] Definition
> A **biological neuron** is a nerve cell that receives signals from other neurons through its **dendrites**, sums them in its **cell body (soma)**, and, if the total exceeds a **threshold** at the **axon hillock**, generates an all-or-none pulse (**action potential**) that travels along its **axon** to other neurons through **synapses**.

### 3. Diagram 1: structure of a biological neuron
> [!example] ✏️ Draw this
~~~
              DENDRITES (receive inputs)
            ╲   ╲  │  ╱   ╱
             ┌───────────┐
             │   SOMA    │   sums the inputs
             │ (nucleus) │
             └─────┬─────┘
                   ▼  AXON HILLOCK (threshold; spike starts here)
                ┌──╨──┐  MYELIN SHEATH (insulation, speeds signal)
                └──╥──┘
                   ║   ← node of Ranvier
                   ║   AXON (carries the output spike)
             ╱─────╨─────╲
            ▷|     ▷|     ▷|   AXON TERMINALS → SYNAPSES (to next neurons)
~~~
Signals flow one way: dendrites → soma → axon hillock → axon → terminals → synapses.

### 4. Parts of the neuron and their functions

| Part | Structure | Function |
|---|---|---|
| **Dendrites** | Tree-like fibres around the soma | Receive signals from thousands of neurons |
| **Soma** | Cell body with the nucleus, 10–80 μm | Keeps the cell alive; sums incoming signals |
| **Axon hillock** | Cone where the axon leaves the soma | Compares the sum with the threshold; starts the spike |
| **Axon** | One long fibre (under 1 mm to over 1 m) | Carries the spike away from the soma |
| **Myelin sheath** | Fatty layer with gaps (nodes of Ranvier) | Speeds conduction (signal jumps node to node) |
| **Axon terminals** | Branched endings | Send the output to many neurons |
| **Synapse** | Gap of about 20 nm | Passes the signal chemically; its strength sets the influence |

### 5. Function: how a neuron fires
1. **Resting potential:** with no input the inside is about **−70 mV**; ion pumps keep Na⁺ outside and K⁺ inside.
2. **Input:** at each synapse, neurotransmitter opens ion channels; an **excitatory** input raises the voltage, an **inhibitory** input lowers it.
3. **Summation:** the soma adds the changes. **Spatial summation** adds inputs arriving at the same time at different synapses; **temporal summation** adds inputs arriving quickly one after another at the same synapse.
4. **Threshold check:** if the axon hillock reaches about **−55 mV**, the neuron fires; otherwise it stays at rest.
5. **Action potential:** Na⁺ rushes in and the voltage rises to about **+30 mV**; K⁺ then flows out and the voltage falls, briefly dipping below −70 mV.
6. **Propagation:** the spike travels down the axon without losing size, jumping between nodes (saltatory conduction).
7. **Transmission:** at the terminals it releases neurotransmitter into the next synapses.

### 6. Diagram 2: the action potential
> [!example] ✏️ Draw this
~~~
  voltage (mV)
   +30 ┤              ● peak
       │             ╱ ╲        ② repolarisation (K⁺ out)
     0 ┤            ╱   ╲
       │ ① depolarisation ╲
   −55 ┤- - - - - -●- - - -╲- - - - - - -  THRESHOLD
   −70 ┤━━━━━━━━━━╱         ╲      ╱━━━━━  RESTING
       │                     ╲____╱  ③ hyperpolarisation (refractory)
       └──────────────────────────────────► time (≈ 1–2 ms)
~~~
- **All-or-none:** once the threshold is reached the spike always has the same size; below it, nothing is sent.
- **Refractory period:** for a few ms after a spike the neuron cannot fire again (absolute) or needs a stronger input (relative); this limits the firing rate.
- **Rate coding:** a stronger input gives more spikes per second, not bigger spikes, which is why artificial neurons use a real-valued (sigmoid) output.

### 7. Worked illustration: the neuron as a threshold unit
Synapse strengths w₁ = +0.5, w₂ = +0.4 (excitatory), w₃ = −0.3 (inhibitory); active input = 1; the neuron fires if the sum ≥ 0.5.

| Active inputs (x₁, x₂, x₃) | Sum = 0.5x₁ + 0.4x₂ − 0.3x₃ | ≥ 0.5? | Neuron |
|---|---|---|---|
| (1, 1, 0) | 0.9 | yes | fires |
| (1, 1, 1) | 0.6 | yes | fires (inhibition too weak) |
| (1, 0, 1) | 0.2 | no | silent |
| (0, 1, 0) | 0.4 | no | silent |

**Temporal summation:** if one excitatory input adds 6 mV each time, starting at −70 mV with threshold −55 mV, three quick inputs give −70 + 3 × 6 = −52 mV ≥ −55 mV, so the neuron fires. The decision depends on which inputs are active and how strong their synapses are: exactly a weighted sum with a threshold.

### 8. Advantages and limitations of the neuron as a computing unit

| Advantages | Limitations |
|---|---|
| Simple operation (sum + threshold), easy to copy | Slow: ~1 ms per step vs ~1 ns for a transistor |
| Huge fan-in and fan-out | Fires only a few hundred times per second |
| Learns by changing synapses | Real neurons are far more complex than any model |
| Very energy-efficient (brain ≈ 20 W) | Individual neurons are noisy |

### 9. Link to the artificial neuron
Dendrites become inputs xᵢ, synaptic strengths become weights wᵢ, the soma becomes the summing junction Σwᵢxᵢ + b, the axon hillock threshold becomes the activation function f with threshold θ, and the axon becomes the output y. The all-or-none spike is modelled by a step function and the firing rate by a sigmoid.

> [!example] ✏️ Draw this (Diagram 3: biological neuron mapped to the artificial neuron)
~~~
   BIOLOGICAL NEURON                         ARTIFICIAL NEURON
   dendrites ─────────────────────────────►  inputs x₁ … xₙ
   synapse strengths (+ excit., − inhib.) ►  weights w₁ … wₙ (+ / −)
   soma (adds potentials) ────────────────►  Σ : y_in = Σ xᵢwᵢ + b
   axon hillock (fires at −55 mV) ────────►  activation f with threshold θ
   axon (spike train) ────────────────────►  output y = f(y_in)
   synaptic change with experience ───────►  learning rule (Δw)

        x₁ ──w₁──┐
        x₂ ──w₂──┼──► [ Σ + b ] ──► [ f ] ──► y
        xₙ ──wₙ──┘
~~~
Label each arrow with the pair it maps; the small neuron below shows where each part sits in the model.

### 10. Conclusion
Dendrites receive, the soma sums, the axon hillock decides, the axon transmits and synapses pass the signal on. The neuron fires an all-or-none spike when the summed input crosses the threshold and codes strength by firing rate. This "weighted sum + threshold" behaviour is the blueprint of the artificial neuron.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker: **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) Draw and label a biological neuron.
**Definition.** A **biological neuron** is a nerve cell that receives signals at its dendrites, sums them in its soma and, if the sum crosses a threshold, sends an all-or-none spike along its axon to other neurons.

~~~
        dendrites
      ╲  ╲ │ ╱  ╱
       ┌────────┐
       │  SOMA  │ ← nucleus
       └───┬────┘
           ▼ axon hillock (threshold)
          ┌╨┐ myelin sheath
          └╥┘
           ║  axon   ← node of Ranvier between myelin segments
       ╱───╨───╲
      ▷|  ▷|   ▷|  axon terminals → synapses
~~~

**Labels and functions (write one line each).**
- **Dendrites:** branched fibres that receive signals from thousands of other neurons.
- **Soma (cell body):** contains the nucleus; adds up all incoming signals.
- **Axon hillock:** the point where the summed voltage is compared with the threshold (about −55 mV) and the spike starts.
- **Axon:** a single long fibre that carries the spike away from the soma.
- **Myelin sheath and nodes of Ranvier:** insulation with gaps; the spike jumps from node to node, which makes it fast.
- **Axon terminals and synapses:** pass the signal chemically to the next neurons; synaptic strength sets how much influence it has.

**Explanation.** The signal always flows one way: dendrites → soma → axon hillock → axon → terminals → synapses. This one-way flow of "receive, add, decide, send" is what the artificial neuron copies: inputs, summing junction, activation function and output.

**Example.** A motor neuron receives inputs from the spinal cord at its dendrites and sends spikes down an axon about a metre long to a muscle in the foot.

**Conclusion.** The neuron's parts map to receive → sum → threshold → transmit.

### (b) What is an action potential?
**Definition.** An **action potential** is a brief, all-or-none electrical pulse (spike) of fixed size that a neuron generates when the voltage at its axon hillock reaches the threshold (about −55 mV). It lasts about 1–2 ms and travels down the axon without losing strength.

**Explanation.** At rest the inside of the neuron is about −70 mV. When the summed input pushes the voltage to −55 mV, sodium channels open, Na⁺ rushes in and the voltage rises to about +30 mV (depolarisation). Potassium channels then open, K⁺ flows out and the voltage falls (repolarisation), briefly dipping below −70 mV (hyperpolarisation) before returning to rest.

~~~
 +30 ┤      ●
     │     ╱ ╲
 −55 ┤- - ●- -╲- - - threshold
 −70 ┤━━━╱     ╲__╱━━ rest
     └───────────────► time (~1–2 ms)
~~~

**Key points.**
- **All-or-none:** below threshold nothing is sent; above it the spike is always the same size.
- **Refractory period:** for a few ms after a spike the neuron cannot fire again, which limits the firing rate.
- **Rate coding:** a stronger stimulus is signalled by more spikes per second, not by bigger spikes.
- **Saltatory conduction:** in myelinated axons the spike jumps from node to node.

**Example.** Touching a hot surface makes sensory neurons fire many action potentials per second; a light touch gives only a few.

**Conclusion.** The action potential is the neuron's binary output; ANNs model it with a step function and its rate with a sigmoid.

### (c) Differentiate spatial and temporal summation.
**Definition.** **Summation** is the way the soma adds the small voltage changes produced by incoming signals. **Spatial summation** adds inputs that arrive **at the same time at different synapses**; **temporal summation** adds inputs that arrive **quickly one after another at the same synapse**.

**Explanation.** One input alone usually raises the voltage by only a few millivolts, far short of the 15 mV needed to go from −70 mV to the −55 mV threshold. The neuron reaches the threshold either because many synapses are active together (spatial) or because one synapse fires repeatedly before the earlier changes fade (temporal). Both are a form of weighted addition.

| Basis | Spatial summation | Temporal summation |
|---|---|---|
| Inputs come from | Many different synapses | One synapse, repeatedly |
| Timing | At the same time | In quick succession |
| What is added | Contributions across space | Contributions across time |
| ANN equivalent | Σwᵢxᵢ over inputs | Not modelled in basic ANNs |

~~~
 spatial:  x₁ ─┐            temporal:  x₁ ─│─│─│─►  (3 quick pulses)
           x₂ ─┼─► Σ                         └─┴─┴─► Σ
           x₃ ─┘
~~~

**Key points.**
- Both decide whether the threshold is crossed.
- Spatial summation is what the ANN's weighted sum copies.
- Temporal summation needs inputs faster than the decay time.

**Example.** If one input adds 6 mV, three quick pulses give −70 + 18 = −52 mV ≥ −55 mV, so the neuron fires (temporal summation).

**Conclusion.** Spatial adds across synapses; temporal adds across time.

### (d) What is the function of a synapse?
**Definition.** A **synapse** is the junction (a gap of about 20 nm) between the axon terminal of one neuron and a dendrite of the next. It passes the signal chemically, and its **strength** decides how much one neuron influences the other.

**Explanation.** When a spike reaches the axon terminal, vesicles release a neurotransmitter into the gap. The chemical binds to receptors on the next neuron and opens ion channels, shifting its voltage. At an **excitatory** synapse the voltage rises (more likely to fire); at an **inhibitory** synapse it falls (less likely to fire). The amount released and the number of receptors set the synaptic strength, which changes with experience.

~~~
  axon terminal ▷ ○○○ vesicles ──► ~ ~ cleft ~ ~ ──► ▣▣ receptors (next dendrite)
                    neurotransmitter            voltage up (+) or down (−)
~~~

**Functions (key points).**
- **Transmission:** carries the signal from one neuron to the next, in one direction.
- **Weighting:** strong synapses pass more signal; in an ANN this is the weight wᵢ.
- **Excitation or inhibition:** the sign of the effect, i.e. a positive or negative weight.
- **Learning and memory:** synaptic strength changes with use (Hebb's rule, LTP).

**Example.** Practising a piano piece strengthens the synapses along the circuit that plays it, so the movement becomes easier.

**Conclusion.** The synapse is the biological weight: it transmits, scales and stores.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Three diagrams (neuron, firing flow, spike) + the parts table + the comparison table fill 4–5 pages.

## Check your understanding
1. If inhibitory synapses did not exist, what would happen to a neuron that receives many excitatory inputs, and why would that make it less useful as a decision unit? *Hint:* in the §9 table, look at what the −0.3 input changes.
2. Every spike is the same size. How, then, can a neuron tell the next neuron that its input is "very strong" rather than "just strong"? *Hint:* the refractory period sets a maximum rate.
3. Why does a neuron need temporal summation if spatial summation already adds all of its inputs? *Hint:* think of a single input that fires three times quickly, as in the §9 example.

> [!tip] Remember (last-minute)
> - Dendrites (in) → soma (sum) → axon hillock (threshold) → axon (out) → synapse (weight).
> - Rest −70 mV, threshold −55 mV, peak +30 mV, ~1 ms; **all-or-none**; strength = **firing rate**.
> - Spatial (many synapses at once) + temporal (one synapse, quickly) summation.
> - Excitatory = up = +w; inhibitory = down = −w.
> - ~10¹¹ neurons, 10³–10⁴ connections each, ~1 ms per step, ~20 W.
> - Always draw: labelled neuron + spike graph. Always add: parts table + bio vs artificial table.

---
Previous: [[NN-U1-02 Biological Neurons and Memory]] · Next: [[NN-U1-04 Biological Neuron Equivalencies]] · [[NN-U1 - Quick Revision]]
