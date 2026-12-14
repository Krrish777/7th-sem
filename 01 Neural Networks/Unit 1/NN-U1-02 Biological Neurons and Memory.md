---
type: "topic"
subject: "Neural Networks"
unit: 1
syllabus_topics:
  - "Biological Neurons and Memory"
priority: "P3 — normal"
past_paper_count: 0
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit I · Topic 2: Biological Neurons and Memory (exam-answer format)

*[outside prof's notes]: Haykin ch. 1–2, Zurada ch. 1–2, Sivanandam & Deepa ch. 2, Kosko ch. 1* · [[NN-U1 - Quick Revision]] · [[NN - Home]]

> [!info] PRIORITY 3 — not asked in either paper yet; it supports other topics.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - Not asked yet. Learn it as background for [[NN-U1-03 Structure and Function of a Single Neuron]] and Unit IV memory.
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A is the idea in 2 minutes. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3–3½ pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**.

---

## Part A — Understand it
**Builds on:** [[NN-U1-01 Need of ANN]]

**The problem.** A computer keeps its data at numbered addresses in a memory chip that is separate from the processor. The brain has no such chip and no addresses, yet it stores a lifetime of faces, words and skills. So the question is: where exactly does a memory live in a network of neurons, and how does experience put it there?

**The core idea.** A memory lives in the **synapses**, the junctions between neurons. Every synapse has a **strength** — how much a spike from one neuron moves the voltage of the next. A memory is not one cell or one synapse; it is the **pattern of strengths spread across many synapses**. Learning means changing those strengths, which is called **synaptic plasticity**.

**How it works inside.** Hebb (1949) proposed the mechanism: when neuron A repeatedly helps to fire neuron B, the A→B synapse becomes stronger ("fire together, wire together"). So when an experience makes a group of neurons fire together, the connections among exactly those neurons get stronger. Later, if only part of that group is activated (a smell, a few notes of a song), the strengthened connections drive the rest of the group to fire, and the whole memory comes back. This is **content-addressable** recall: the memory is fetched by part of its content, not by an address. A fresh experience first exists only as ongoing activity and small temporary synapse changes (**short-term memory**, seconds to minutes); with repetition the change becomes structural and lasting (**long-term memory**, through **long-term potentiation (LTP)** and new synapses).

**Why it works.** Because the strengthened links join precisely the neurons that were active together, any fragment of the pattern points back to the whole. Because each memory is spread over thousands of synapses, losing a few neurons blurs it slightly instead of erasing it (**fault tolerance**). And because every synapse carries small contributions from many memories (**superposition**), a fixed number of synapses can hold a very large number of memories.

**Where it breaks.** Superposition has a cost: memories that share many neurons interfere and get mixed up (**crosstalk**). Pure Hebbian strengthening only ever increases weights, so without some forgetting or decay the strengths would grow without limit. Short-term memory is small (about 7 items) and easily disturbed. ANNs copy the useful part: **weights play the role of synapses**, the Hebb rule becomes the Hebb network (Unit II), and content-addressable recall becomes associative memory (Unit IV).

---

## Part B — 14-mark answer (about 7–8 pages)

**Likely questions [predicted]:** "Explain how memory is stored in biological neurons. State Hebb's postulate." · "Describe biological neurons and memory; compare short-term and long-term memory." · Half of a 14-marker: "Biological neurons and memory" (7 marks), usually paired with the structure of a neuron (Topic 3).

**Page plan**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (two neurons and a synapse) |
| 2 | The synapse: how a signal crosses · Diagram 2 (synapse close-up) · excitatory vs inhibitory |
| 3 | Memory in synapses · Hebb's postulate: quote and meaning |
| 4 | Hebb rule Δw = η·x·y · worked illustration table · Diagram 3 (fire together, wire together) · key features |
| 5 | Types of memory: Diagram 4 (memory stages) · STM vs LTM table · consolidation and LTP |
| 6 | Content-addressable memory · Diagram 5 (address vs content) · comparison table |
| 7 | Properties of brain memory · Advantages/limitations · Relevance to ANN |
| 7½–8 | Comparison table · Conclusion |

### 1. Introduction
- The human brain learns, remembers and recalls using about **10¹¹ nerve cells (neurons)**, each connected to thousands of others.
- A neuron receives signals at its **dendrites**, adds them in the **cell body (soma)** and, if the total crosses a **threshold**, sends a pulse (spike) down its **axon** to other neurons.
- The contact point between two neurons is the **synapse**. Its strength decides how much one neuron influences the next.
- Learning and memory in the brain come from **changes in synaptic strength**, not from storing data in a separate memory unit as a computer does.
- This single idea — "knowledge lives in the connection strengths" — is the foundation of every artificial neural network, where the synapse becomes the **weight**.

### 2. Definition (draw a box around it)
> [!note] Definition
> **Biological memory** is the ability of the nervous system to store and recall information. It is stored as the **pattern of synaptic strengths across many neurons**: learning changes these strengths (**synaptic plasticity**), and recall happens when a cue re-activates the same pattern of neurons.

Supporting definition: a **synapse** is the junction where the axon terminal of one neuron (the **pre-synaptic** neuron) meets a dendrite of another (the **post-synaptic** neuron); it passes the signal chemically, scaled by its strength.

### 3. Diagram 1 — Two neurons connected by a synapse
> [!example] ✏️ Draw this in the exam
~~~
   NEURON A (pre-synaptic)                          NEURON B (post-synaptic)

   dendrites                                         dendrites
     ╲ │ ╱                                             ╲ │ ╱
      ╲│╱                                               ╲│╱
   ( SOMA A )══════ axon A ═════════►▷|  |◁══ ( SOMA B )══════ axon B ═════► to others
     nucleus         (myelin)            ▲  ▲            nucleus
                                         │  │
                             axon terminal   dendrite of B
                                  └─ SYNAPSE ─┘
                                (strength = weight w_AB)
~~~
Explain under it (3 lines): A's spike travels down its axon to the synapse; the synapse turns it into a chemical signal that nudges B's voltage; how big that nudge is equals the synaptic strength — the biological "weight".

### 4. The synapse — how a signal crosses
> [!example] ✏️ Draw this in the exam
~~~
        PRE-SYNAPTIC TERMINAL (end of A's axon)
   ┌──────────────────────────────────────┐
   │   ○ ○ ○   vesicles full of           │
   │   ○ ○     neurotransmitter           │
   └──────────────┬───────────────────────┘
                  │ spike arrives → vesicles release chemical
        ~ ~ ~ ~ ~ ▼ ~ ~ ~ ~ ~   SYNAPTIC CLEFT (≈ 20 nm gap)
   ┌──────────────┴───────────────────────┐
   │  ▣ ▣ ▣  receptors                    │
   │  POST-SYNAPTIC MEMBRANE (B's dendrite)│
   └──────────────────────────────────────┘
       voltage of B moves up (excitatory) or down (inhibitory)
~~~
Steps (write as a numbered list):
1. A spike (action potential) reaches the axon terminal of neuron A.
2. Small sacs (**vesicles**) release a chemical **neurotransmitter** into the gap (**synaptic cleft**).
3. The chemical binds to **receptors** on neuron B's dendrite and opens ion channels.
4. B's membrane voltage shifts — **up** at an **excitatory synapse** (makes B more likely to fire) or **down** at an **inhibitory synapse** (makes B less likely to fire).
5. The size of the shift depends on how much transmitter is released and how many receptors there are — this is the **synaptic strength (efficacy)**.

| Synapse type | Effect on next neuron | ANN equivalent |
|---|---|---|
| Excitatory | Raises voltage, pushes towards firing | Positive weight (w > 0) |
| Inhibitory | Lowers voltage, holds back firing | Negative weight (w < 0) |
| Strong | Large effect | Large \|w\| |
| Weak | Small effect | Small \|w\| |

### 5. Memory is stored in the synapses
- **Not in one place:** there is no single "memory cell" for your friend's face. The memory is the pattern of strengths across thousands of synapses — a **distributed** representation.
- **Learning = changing strengths:** practising a skill or seeing a face many times makes certain synapses stronger and others weaker. This is **synaptic plasticity**.
- **Recall = re-activating the pattern:** when part of the pattern is triggered (a voice), the strengthened synapses make the rest of the pattern fire too, so the whole memory comes back.
- **Superposition:** the same synapse takes part in many memories, each adding a small change. This is why the brain stores a lot in a fixed number of synapses — and why ANNs can store several patterns in one weight matrix (Unit IV).
- **Analogy for the exam:** a computer's memory is like a library with numbered shelves (fetch by address); brain memory is like a spider's web — touch one thread and the whole web moves.

### 6. Hebb's postulate (most important part — write it fully)
**Statement (Donald Hebb, *The Organization of Behavior*, 1949):**
*"When an axon of cell A is near enough to excite a cell B and repeatedly or persistently takes part in firing it, some growth process or metabolic change takes place in one or both cells such that A's efficiency, as one of the cells firing B, is increased."*

**Meaning in plain words:** if neuron A keeps helping neuron B fire, the A→B connection gets stronger. Short form: **"cells that fire together, wire together."**

**As a learning rule (for ANNs):**
~~~
   Δw_AB = η · x_A · y_B        w_AB(new) = w_AB(old) + Δw_AB
   x_A = activity of A (input), y_B = activity of B (output), η = learning rate
~~~
**Small worked illustration** (η = 0.5, start w = 0.2, A and B both active, x = y = 1, three times):

| Repetition | Δw = 0.5 × 1 × 1 | New w |
|---|---|---|
| 1 | 0.5 | 0.7 |
| 2 | 0.5 | 1.2 |
| 3 | 0.5 | 1.7 |

If A is active but B is silent (x = 1, y = 0): Δw = 0.5 × 1 × 0 = 0 → no change. Only **joint** activity strengthens the link.

> [!example] ✏️ Draw this in the exam
~~~
   BEFORE LEARNING                    AFTER REPEATED JOINT FIRING
   (A)───── weak ─────►(B)            (A)━━━━ STRONG ━━━━►(B)
   A fires, B rarely follows          A fires → B fires reliably
           "fire together  ──►  wire together"
~~~

**Key features of Hebbian learning:**
1. **Local:** the change uses only the activity of the two connected neurons — no teacher, no global error.
2. **Correlational:** it strengthens connections between neurons whose activities are correlated.
3. **Unsupervised in the brain;** in the Hebb network (Unit II) we use it in a supervised way by setting y = target t.
4. **Limitation:** pure Hebb only increases weights for positive correlation; without a decay term weights can grow without bound. Later variants add forgetting or use bipolar (−1/+1) values so weights can also decrease.

### 7. Types of memory — short-term vs long-term
> [!example] ✏️ Draw this in the exam
~~~
   SENSORY INPUT ──► SENSORY MEMORY ──attention──► SHORT-TERM MEMORY ──rehearsal──► LONG-TERM MEMORY
   (eyes, ears)      (< 1 s, raw)                  (seconds–minutes,      (days–lifetime,
                                                    ~7 items)              very large)
                                                        ▲                       │
                                                        └──────── recall ───────┘
~~~

| Basis | Short-term memory (STM) | Long-term memory (LTM) |
|---|---|---|
| Duration | Seconds to minutes | Days to a lifetime |
| Capacity | Small (about 7 ± 2 items, Miller 1956) | Very large |
| Mechanism | Ongoing (reverberating) activity in neuron loops; temporary change in transmitter release | Lasting change in synapse strength: **long-term potentiation (LTP)**, growth of new synapses, new proteins |
| Effect of disturbance | Easily lost (distraction, interruption) | Stable; survives sleep and distraction |
| Example | Remembering an OTP long enough to type it | Your own phone number, riding a bicycle |
| ANN analogue | Current activations of the neurons | Trained weights |

- **Consolidation:** repetition and rehearsal turn short-term into long-term memory — the synapses change structurally.
- **Long-term potentiation (LTP):** a lasting increase in synaptic strength after strong, repeated joint firing of two neurons — the measured biological evidence for Hebb's idea (first reported by Bliss and Lømo, 1973). **Long-term depression (LTD)** is the opposite, a lasting decrease.

### 8. Content-addressable (associative) memory
- In a computer, you fetch data by its **address** ("give me location 4096"). If the address is wrong by one bit you get completely different data.
- The brain fetches memory by **content**: a partial or noisy cue (half a face, a few notes of a song) brings back the whole stored pattern.
- **Why it works:** the pattern was stored by strengthening synapses among the neurons that were active together, so activating some of them drives the rest.
- **ANN version:** **associative memory networks** (auto-associative, hetero-associative, BAM in Unit IV) store patterns in a weight matrix built by a Hebb-type rule and recall a full pattern from a noisy one.
- **Step by step, what happens on recall:** (1) the cue activates some of the neurons that took part in the stored pattern; (2) these send signals through the synapses that Hebbian learning strengthened; (3) the silent neurons of the same pattern receive a large net input and fire; (4) the whole pattern is active again, so the memory is "recalled". A cue that matches no stored pattern well settles on the closest one, which is why we sometimes misremember a face as someone we know.

> [!example] ✏️ Draw this (Diagram 5: address-based fetch vs content-addressable recall)
~~~
   COMPUTER (by address)                  BRAIN / ANN (by content)
   address 4096 ──► ┌──────────┐          partial cue        ┌───────────────┐
                    │ RAM cell │ ──► data  "half a face" ──► │ strengthened  │──► whole face
   address 4097 ──► │ RAM cell │ ──► other  (noisy, 50%)     │ synapses fill │    recalled
   (1 bit wrong)    └──────────┘     data                    │ in the rest   │
                                                             └───────────────┘
   wrong key = wrong data                 partial key = closest stored pattern
~~~
Label: the key (address vs partial content), the store (cells vs synapse weights) and what a wrong or partial key returns.

| Basis | Address-based (computer) | Content-addressable (brain / ANN) |
|---|---|---|
| Fetch by | Location number | Part of the content |
| Partial or noisy key | Fails | Recalls the closest stored pattern |
| Storage | One item per location | Many items superimposed on the same weights |
| Damage | Lost item | Gradual loss of quality |

### 9. Properties of brain memory (that ANNs copy)
1. **Distributed:** spread over many synapses → no single point of failure.
2. **Fault tolerant:** losing some neurons blurs memories slightly instead of erasing one completely (**graceful degradation**).
3. **Content-addressable:** recall by partial content.
4. **Learned, not programmed:** formed by experience through synaptic change.
5. **Superimposed:** many memories share the same synapses.
6. **Processing and storage in the same place:** the synapses that store also compute — no separate memory unit and no von Neumann bottleneck.

### 10. Advantages and limitations of the brain's memory model

| Advantages | Limitations |
|---|---|
| Recall from partial or noisy cues | Recall can be wrong (false or mixed memories) |
| Robust to loss of cells | STM capacity is small (about 7 items) |
| Huge capacity through superposition | Too many similar memories interfere (crosstalk) |
| Learning and storage in the same hardware | Learning is slow; needs repetition |
| Works in parallel and fast | Exact recall of numbers is poor compared to a computer |

### 11. Relevance to ANN (applications of the idea)
- **Weights = synapses:** every ANN stores its knowledge in weights, exactly like the brain stores memory in synapses.
- **Hebb rule → Hebb network** (Unit II) and **correlation-matrix associative memories** (Unit IV): W = Σ sᵀs is Hebb's rule applied to many patterns.
- **Content-addressable recall → auto-associative nets, BAM:** recognise a pattern from a noisy version (e.g., a smudged character, a corrupted sensor reading in IoT).
- **STM/LTM idea →** activations (short-lived) vs weights (lasting) in any network.

### 12. Comparison: biological memory vs computer memory (always include a table)

| Basis | Biological memory | Computer memory |
|---|---|---|
| Where stored | Synaptic strengths, distributed | Fixed address locations, localised |
| How retrieved | By content (associative) | By address |
| How formed | Learning (plasticity) | Written by a program |
| Fault tolerance | High | Low |
| Processing vs storage | Same place | Separate (CPU vs RAM) |
| Speed of one element | ~1 ms | ~1 ns |
| Exactness | Approximate | Exact |

### 13. Conclusion
- Memory in the brain is not in a single place; it is the pattern of **synaptic strengths** across many neurons.
- **Hebb's postulate** explains how it forms: connections between neurons that fire together become stronger.
- Short-term memory is temporary activity; long-term memory is lasting synaptic change (LTP).
- Recall is **content-addressable**, distributed and fault tolerant.
- ANNs copy all of this: **weights act as synapses, learning rules change them, and associative networks recall patterns by content.**

---

## Part C — The 7-mark answer (about 3.5-4 pages)

**Likely 7-mark question:** "Explain how memory is stored in biological neurons. State Hebb's postulate and distinguish short-term and long-term memory." [predicted]

*Page plan: Page 1: introduction, definition, Diagram 1 (two neurons and a synapse), how a signal crosses · Page 2: memory in synapses, Hebb's postulate with rule and worked illustration, Diagram 2 (fire together, wire together) · Page 3: STM vs LTM table, content-addressable memory with Diagram 3 (address vs content) · Page 3½–4: comparison with computer memory, conclusion.*

### 1. Introduction
The brain learns and remembers with about 10¹¹ neurons, each connected to thousands of others. A neuron receives signals at its dendrites, adds them in its soma and fires a spike down its axon when the total crosses a threshold. The contact point between two neurons is the synapse, and learning and memory come from changes in synaptic strength, not from a separate memory unit as in a computer. This idea is the foundation of every ANN, where the synapse becomes the weight.

### 2. Definition
> [!note] Definition
> **Biological memory** is the ability of the nervous system to store and recall information. It is stored as the **pattern of synaptic strengths across many neurons**: learning changes these strengths (**synaptic plasticity**), and recall happens when a cue re-activates the same pattern of neurons.

### 3. Diagram 1: two neurons connected by a synapse
> [!example] ✏️ Draw this
~~~
   NEURON A (pre-synaptic)                    NEURON B (post-synaptic)
     ╲ │ ╱ dendrites                            ╲ │ ╱ dendrites
   ( SOMA A )═══ axon A ═══►▷|  |◁══( SOMA B )═══ axon B ═══► to others
                               ▲  ▲
                   axon terminal    dendrite of B
                        └─ SYNAPSE ─┘  (strength = weight w_AB)
~~~

### 4. How a signal crosses the synapse
1. A spike reaches the axon terminal of neuron A.
2. Vesicles release a **neurotransmitter** into the synaptic cleft (about 20 nm wide).
3. The chemical binds to receptors on neuron B's dendrite and opens ion channels.
4. B's voltage moves **up** at an excitatory synapse (positive weight) or **down** at an inhibitory synapse (negative weight).
5. The size of this shift is the **synaptic strength**, the biological weight.

### 5. Memory is stored in the synapses
- **Distributed:** there is no single "memory cell" for a face; the memory is the pattern of strengths across thousands of synapses.
- **Learning = changing strengths:** repetition strengthens some synapses and weakens others (synaptic plasticity).
- **Recall = re-activating the pattern:** a partial cue fires part of the group, and the strengthened synapses fire the rest.
- **Superposition:** each synapse carries small changes from many memories, so a fixed number of synapses holds a very large number of memories.

### 6. Hebb's postulate
**Statement (Hebb, 1949):** "When an axon of cell A is near enough to excite a cell B and repeatedly or persistently takes part in firing it, some growth process or metabolic change takes place in one or both cells such that A's efficiency, as one of the cells firing B, is increased." In short: **cells that fire together, wire together.**

**As a learning rule:** Δw_AB = η · x_A · y_B and w_AB(new) = w_AB(old) + Δw_AB, where x_A is the activity of A, y_B the activity of B and η the learning rate.

**Worked illustration** (η = 0.5, start w = 0.2, x = y = 1 three times): Δw = 0.5 × 1 × 1 = 0.5 each time, so w goes 0.2 → **0.7 → 1.2 → 1.7**. If A is active but B is silent (y = 0), Δw = 0.5 × 1 × 0 = 0: only joint activity strengthens the link.

> [!example] ✏️ Draw this (Diagram 2)
~~~
   BEFORE LEARNING                    AFTER REPEATED JOINT FIRING
   (A)───── weak ─────►(B)            (A)━━━━ STRONG ━━━━►(B)
   A fires, B rarely follows          A fires → B fires reliably
           "fire together  ──►  wire together"
~~~
Hebbian learning is **local** (uses only the two connected neurons), **correlational** and, in the brain, **unsupervised**. Its limitation: pure Hebb only increases weights, so without decay they grow without bound.

### 7. Short-term vs long-term memory

| Basis | Short-term memory (STM) | Long-term memory (LTM) |
|---|---|---|
| Duration | Seconds to minutes | Days to a lifetime |
| Capacity | About 7 ± 2 items (Miller, 1956) | Very large |
| Mechanism | Reverberating activity; temporary transmitter change | Lasting synaptic change: **LTP**, new synapses |
| Disturbance | Easily lost | Stable |
| Example | An OTP held long enough to type it | Your own phone number |
| ANN analogue | Current activations | Trained weights |

**Consolidation:** repetition turns STM into LTM. **Long-term potentiation (LTP)** is a lasting increase in synaptic strength after repeated joint firing (Bliss and Lømo, 1973), the measured evidence for Hebb's idea.

### 8. Content-addressable memory
A computer fetches data by **address**; one wrong bit of the address gives completely different data. The brain fetches memory by **content**: a few notes of a song bring back the whole song, because the strengthened synapses among co-active neurons complete the pattern. ANNs copy this in associative memory networks (Unit IV). On recall, the cue activates part of the stored group of neurons, the strengthened synapses pass large net inputs to the remaining members, and they fire too, so the whole pattern returns; a cue that matches nothing exactly settles on the closest stored pattern.

> [!example] ✏️ Draw this (Diagram 3: address-based fetch vs content-addressable recall)
~~~
   COMPUTER (by address)                  BRAIN / ANN (by content)
   address 4096 ──► ┌──────────┐          partial cue        ┌───────────────┐
                    │ RAM cell │ ──► data  "half a face" ──► │ strengthened  │──► whole face
   address 4097 ──► │ RAM cell │ ──► other  (noisy, 50%)     │ synapses fill │    recalled
   (1 bit wrong)    └──────────┘     data                    │ in the rest   │
                                                             └───────────────┘
   wrong key = wrong data                 partial key = closest stored pattern
~~~
Label: the key (address vs partial content), the store (cells vs synapse weights) and what a wrong or partial key returns.

### 9. Comparison: biological memory vs computer memory

| Basis | Biological memory | Computer memory |
|---|---|---|
| Where stored | Synaptic strengths, distributed | Fixed addresses, localised |
| Retrieved by | Content (associative) | Address |
| Formed by | Learning (plasticity) | A program writing it |
| Fault tolerance | High (graceful degradation) | Low |
| Processing vs storage | Same place | Separate (CPU vs RAM) |
| Exactness | Approximate | Exact |

### 10. Conclusion
Memory in the brain is the pattern of synaptic strengths across many neurons; Hebb's postulate explains how it forms, STM is temporary activity and LTM is lasting synaptic change. ANNs copy this directly: weights act as synapses, learning rules change them, and associative networks recall by content.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker: **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) State Hebb's postulate of learning.
**Statement.** Hebb (1949): "When an axon of cell A is near enough to excite a cell B and repeatedly or persistently takes part in firing it, some growth process or metabolic change takes place in one or both cells such that A's efficiency, as one of the cells firing B, is increased." In short: **cells that fire together, wire together.**

**Explanation.** If neuron A keeps helping neuron B to fire, the synapse from A to B becomes stronger, so later A alone can make B fire more easily. The change depends only on the activity of the two neurons joined by that synapse, so the rule is **local** and needs no teacher. For an ANN the postulate becomes a weight-update rule: the weight grows in proportion to the product of input and output activity.

~~~
   Δw = η · x · y          w(new) = w(old) + Δw
   (A)── weak ──►(B)   ──repeated joint firing──►   (A)━━ STRONG ━━►(B)
~~~

**Key points.**
- Learning is **correlational**: only joint activity of A and B changes the weight.
- It is **unsupervised** in the brain; the Hebb network uses y = target to make it supervised.
- Pure Hebb only increases weights, so it needs decay or bipolar values to decrease them.
- Biological evidence: **long-term potentiation (LTP)**.

**Example.** η = 0.5, w = 0.2, x = y = 1: Δw = 0.5 × 1 × 1 = 0.5, so w becomes 0.7; after three joint firings w = 1.7. If y = 0, Δw = 0 and w stays the same.

**Conclusion.** Hebb's postulate is the first learning rule: connections strengthen with joint activity.

### (b) How is memory stored in biological neurons?
**Definition.** Memory in the brain is stored as the **pattern of synaptic strengths** across many neurons. Learning changes these strengths (**synaptic plasticity**), and recall re-activates the same pattern.

**Explanation.** There is no separate memory chip and no address. When an experience makes a group of neurons fire together, the synapses among exactly those neurons become stronger (Hebb's rule). Later, a partial cue activates some of the group, and the strengthened synapses drive the rest to fire, so the whole memory returns. A new memory first exists as ongoing activity (short-term); repetition makes the synaptic change structural and lasting (long-term, through LTP and new synapses).

~~~
   experience ──► neurons fire together ──► synapses strengthen ──► partial cue
                                                                     ──► whole pattern recalled
~~~

**Key points.**
- **Distributed:** one memory uses thousands of synapses; one synapse serves many memories (superposition).
- **Content-addressable:** recalled by part of its content, not by an address.
- **Fault tolerant:** losing a few neurons blurs a memory instead of erasing it.
- Storage and processing happen in the same synapses.

**Example.** Hearing the first few notes of a familiar song brings back the whole song and even where you first heard it.

**Conclusion.** In the brain, memory = synaptic strengths; in an ANN, memory = weights.

### (c) Differentiate short-term and long-term memory.
**Definition.** **Short-term memory (STM)** holds a small amount of information for seconds to minutes as ongoing neural activity. **Long-term memory (LTM)** holds a very large amount of information for days to a lifetime as lasting changes in synaptic strength.

**Explanation.** Information from the senses enters STM when we pay attention to it. STM is kept alive by neurons that keep firing in loops and by temporary changes in transmitter release, so a distraction wipes it out. If the information is rehearsed, **consolidation** turns it into a structural change: synapses are strengthened by long-term potentiation (LTP) and new synapses grow, which is LTM.

Draw the STM vs LTM table from §7 (first 4 rows: duration, capacity, mechanism, disturbance).

~~~
   senses ──► STM (seconds, ~7 items) ──rehearsal──► LTM (lifetime, huge)
                  ▲                                        │
                  └──────────────── recall ────────────────┘
~~~

**Key points.**
- STM capacity is about 7 ± 2 items (Miller, 1956); LTM capacity is very large.
- STM = activity; LTM = structure (synapse strength).
- ANN analogue: activations are short-term, trained weights are long-term.

**Example.** An OTP is held in STM just long enough to type it and is then forgotten; your own phone number, rehearsed for years, is in LTM.

**Conclusion.** STM is brief, small and fragile; LTM is lasting, large and stable.

### (d) What is content-addressable memory?
**Definition.** **Content-addressable (associative) memory** is memory that is retrieved by giving **part of its content** (a partial or noisy cue) instead of its storage address. It returns the stored pattern that best matches the cue.

**Explanation.** In a computer, data is fetched from a numbered location; if the address is off by one bit, completely different data comes back. In the brain, a pattern is stored by strengthening the synapses among neurons that were active together. When a cue activates some of those neurons, the strong connections activate the rest, completing the pattern. ANNs build the same behaviour with a weight matrix formed by a Hebb-type rule (auto-associative, hetero-associative and BAM networks, Unit IV).

| Basis | Address-based (computer) | Content-addressable (brain/ANN) |
|---|---|---|
| Key used | Location number | Part of the content |
| Noisy or partial key | Wrong data or failure | Closest stored pattern recalled |
| Storage | One item per location | Many items superimposed |

**Key points.**
- Retrieval by similarity, not by location.
- Tolerates noise and missing parts.
- Many patterns share the same weights, which limits capacity (crosstalk).

**Example.** Seeing half of a friend's face behind a door is enough to recall who it is; an auto-associative net recalls [1 1 1 −1] from [0 1 1 −1].

**Conclusion.** Content-addressable memory recalls a whole pattern from a fragment.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Four diagrams (two neurons, synapse, Hebb before/after, memory stages) + three tables (synapse types, STM vs LTM, brain vs computer memory) fill 4–5 pages.

## Check your understanding
1. If Hebb's rule only ever increases a weight (Δw = η·x·y with x, y ≥ 0), what happens to that weight after hundreds of joint firings, and what would you add to the rule to stop it? *Hint:* in the worked example each repetition adds 0.5 — follow that forward.
2. Storing many memories in the same synapses lets a partial cue recall a whole memory, but also causes mix-ups. Why do both come from the same property? *Hint:* think about two stored patterns that share most of their active neurons.
3. A patient remembers childhood events but forgets what they were told five minutes ago. Which memory stage is failing, and what does that suggest about the mechanism that is damaged? *Hint:* compare ongoing activity with lasting structural change.

> [!tip] Remember (last-minute)
> - Memory = pattern of **synaptic strengths**, distributed over many neurons.
> - Synapse: spike → neurotransmitter → receptor → voltage shift; excitatory = +w, inhibitory = −w.
> - **Hebb 1949:** fire together, wire together → **Δw = η·x·y**.
> - STM: seconds, ~7 items, ongoing activity. LTM: lifetime, LTP + new synapses.
> - Recall is **content-addressable** → associative memories in Unit IV.
> - Always draw: two neurons + synapse, Hebb before/after. Always add: STM vs LTM table + conclusion.

---
Previous: [[NN-U1-01 Need of ANN]] · Next: [[NN-U1-03 Structure and Function of a Single Neuron]] · [[NN-U1 - Quick Revision]]
