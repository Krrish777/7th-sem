---
type: "topic"
subject: "Neural Networks"
unit: 1
syllabus_topics:
  - "Biological Neurons and Memory"
priority: "P2 — asked in one GU paper"
past_paper_count: 2
prof_notes: "Unit I pp. 3–4, 7 (memory point); Unit II p. 7 (Hebb's statement)"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 1 · Topic 2: Biological Neurons and Memory

> [!warning] P2. Asked in one GU paper and the pre-university test
> **T-11771 (2025) Q2(b) [7]:** biological neuron and memory mechanism (+ single neuron, + equivalence). **Pre-University Q2(a) [7]:** biological neuron architecture with a neat diagram (+ mapping to the artificial neuron). **T-11680:** not asked.
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U1 - Quick Revision]]

**Builds on:** [[NN-U1-01 Need of ANN]]. **Leads to:** [[NN-U1-03 Structure and Function of a Single Neuron]] (the artificial copy) and [[NN-U1-04 Biological Neuron Equivalencies]] (part-by-part mapping).

---

## Part 1 · Understand it first

### Why an AI course starts with biology
Every artificial neuron you'll meet is a cartoon of this one cell. If you know what each part of the real neuron does, the formula **y = f(Σ xᵢwᵢ)** stops being arbitrary: each symbol is a part of the cell.

### The neuron as a pipeline
Think of a neuron as a tiny decision unit with four stages:
1. **Inputs come in** on the **dendrites**, branches that collect signals from about 10⁴ other neurons.
2. **Each input is scaled at a synapse**, the junction where the signal crosses by chemicals. A strong synapse passes a lot; an **inhibitory** synapse pushes the cell *away* from firing.
3. **The cell body (soma) adds everything up** as an electric potential.
4. **If the total reaches a threshold, the cell fires** a pulse of fixed size (the **action potential**) down its **axon** to the next neurons. If not, nothing is sent. Afterwards it must rest briefly (the **refractory period**).

That is the whole computation: *weigh, add, compare with a threshold, fire or stay silent*.

![[u1-02-firing.svg|560]]

### Where is memory?
Not in a separate "storage unit". The brain remembers by **changing synapse strengths**: some connections get stronger, some weaker. Hebb (1949) put it as: if cell A keeps helping to fire cell B, the A → B connection grows more efficient. A memory is a *pattern* of strengths spread over many synapses.

> [!tip] In terms you already know
> Synapse strength is a **weight**, and "memory stored in synapses" is exactly "knowledge stored in the parameters". Learning is weight updates. Two consequences carry straight over to ANNs:
> - **Distributed storage:** losing a few neurons doesn't erase a memory, much as pruning a few weights barely hurts a large model.
> - **Recall by content:** a partial cue (half a face) brings back the whole memory. That is the idea behind associative memory in Unit IV.

### One difference worth remembering
The brain adds a new memory by adjusting strengths **without destroying old ones**. A computer writes data into memory locations and **may overwrite** old data (the professor's "storage capacity" point). Neural nets that "forget" old tasks when retrained are the modern version of this weakness.

---

## Part 2 · The 14-mark answer

> [!question] Typical 14-mark form (T-11771 Q2(b) first half + PU Q2(a) first half, expanded)
> Describe the biological neuron with a neat diagram. Explain how it transmits signals and the memory mechanism of the brain.

*Page plan (about 6 pages, 4 diagrams):* p1 §1–3 · p2 §3 table, §4 · p3 §5 · p4 §6–7 · p5 §8–9 · p6 §10–11.

### 1. Introduction
The human brain consists of a huge number of neurons, **approximately 10¹¹**, with numerous interconnections; each neuron has **approximately 10⁴ synapses** (about 10¹⁵ interconnections in all). These neurons work in parallel and store what the brain learns in their connections. Artificial neural networks are modelled on this biological network, so we first describe the biological neuron, how it fires and how it stores memory.

### 2. Definition
> [!note] Definition
> A **biological neuron** is a nerve cell that receives signals from other neurons through its **dendrites**, adds them in its **cell body (soma)**, and, when the electric potential reaches a **threshold**, fires a **pulse (action potential)** of fixed strength and duration along its **axon** to other neurons through **synapses**.

### 3. Structure of a biological neuron (Fig. 2-4) ✏️ Diagram 1

![[u1-02-bio-neuron.svg|680]]

The professor's three main parts plus the synapse (axon hillock and myelin are standard labels added from biology texts):

| Part | Description (prof) | Job |
|---|---|---|
| **Soma (cell body)** | Where the cell nucleus is located | Adds up the incoming signals; decides to fire |
| **Dendrites** | Tree-like networks of nerve fibres connected to the cell body | Receive signals from other neurons |
| **Axon** | A single, long connection extending from the cell body, carrying the impulses of the neuron | Carries the output pulse; its end splits into fine strands |
| **Synapse** | Small bulb-like organ at the end of each strand | Passes the signal to nearby neurons; receiving ends lie on their dendrites and cell body |
| Axon hillock *(extra)* | Where the axon leaves the soma | Where the threshold is checked and the pulse starts |
| Myelin sheath *(extra)* | Insulating layer around the axon | Speeds up the pulse |

### 4. Synapses: excitatory and inhibitory ✏️ Diagram 2

![[u1-02-synapse-memory.svg|720]]

*(Draw the left half here: the synapse close-up.)*
- Electric impulses pass between the synapse and the dendrites by a **chemical process**: specific **transmitter substances** are released from the sending side of the junction.
- This **increases or decreases the electric potential** inside the receiving cell.
- **Excitatory synapse:** passing impulses **cause** the receiving cell to fire (potential goes up).
- **Inhibitory synapse:** passing impulses **hinder** the firing of the receiving cell (potential goes down).

### 5. How a biological neuron fires (prof p3–4, in order) ✏️ Diagram 3
1. Electric impulses arrive from synapses onto the dendrites (chemical transmission).
2. Transmitter substances raise or lower the electric potential inside the receiving cell.
3. The soma adds these changes.
4. If the potential **reaches a threshold**, the receiving cell **fires**.
5. A **pulse or action potential of fixed strength and duration** is sent out through the axon to the synaptic junctions of other cells.
6. After firing, the cell must wait for the **refractory period** before it can fire again.

Draw the potential-vs-time graph from Part 1: inputs add up → threshold → spike → refractory dip. *(Extra numbers if you want them: resting about −70 mV, threshold about −55 mV, peak about +30 mV, the whole spike about 1–2 ms.)*

### 6. Key properties of the neuron's function *(beyond the prof's notes)*
- **All-or-none:** if the threshold is reached, the pulse is always the same size; there is no "half spike". A stronger input shows up as more pulses per second.
- **Refractory period:** caps how often a neuron can fire.
- **Many inputs, one output:** thousands of inputs are reduced to one decision, which the branching axon sends to many neurons (fan-in and fan-out).
- **Adaptive synapses:** synapse strengths change with experience; this is learning and memory.

### 7. Memory mechanism ✏️ Diagram 4
*(Draw the right half of the synapse/memory figure: weak → strong synapse.)*
- **Memory is stored in the interconnections, that is, in synapse strength** (prof p7, "storage capacity"). There is no separate memory unit.
- **Learning changes the synapses.** Hebb (1949): in the brain, **learning is performed by a change in the synaptic gap**. His statement: *"When an axon of cell A is near enough to excite cell B, and repeatedly or permanently takes place in firing it, some growth process or metabolic change takes place in one or both the cells such that A's efficiency, as one of the cells firing B, is increased."*
- **New information is added by adjusting synapse strength without destroying old data** (prof p7).
- *(Beyond the prof's notes)* **Distributed:** one memory is spread over many synapses, and each synapse takes part in many memories, so losing a few neurons does not erase a memory (this is the brain's fault tolerance, prof p8).
- *(Beyond the prof's notes)* **Content-addressable:** the brain recalls a whole memory from a partial or noisy cue; a computer recalls by address. ANN associative memories copy this ([[NN-U4-01 Associative Memory and Its Types]]).

### 8. Brain memory vs computer memory (prof p7–8)

| Basis | Brain | Computer / ANN |
|---|---|---|
| Where information is kept | In the interconnections (synapse strength) | In contiguous memory locations |
| Adding new information | By adjusting synapse strength | Written to new locations |
| Effect on old information | Old data is not destroyed | Old data may be overwritten |
| Adaptability | Highly adaptable | Less adaptable than the brain |
| Recall *(extra)* | By content (partial cue) | By address |
| Damage to some units | Still works (fault tolerant) | Processing may be corrupted |

### 9. Short-term and long-term memory *(beyond the prof's notes)*

| | Short-term memory | Long-term memory |
|---|---|---|
| Lasts | Seconds to minutes | Days to a lifetime |
| Capacity | Small (a few items) | Very large |
| Mechanism | Temporary activity of neurons | Lasting change in synapse strength |
| How it forms | Attention | Repetition (Hebbian strengthening) |

### 10. Types of neurons by function *(beyond the prof's notes)*

| Type | Role | ANN layer it inspired |
|---|---|---|
| Sensory (afferent) | Carry signals from sense organs to the brain | Input units |
| Interneurons | Connect neurons inside the brain; do most of the computing | Hidden units |
| Motor (efferent) | Carry signals from the brain to muscles and glands | Output units |

### 11. Conclusion
A biological neuron receives signals on its dendrites through excitatory or inhibitory synapses, adds them in the soma, and fires an action potential of fixed strength along its axon when the potential reaches a threshold, then rests for a refractory period. Memory is not kept in one place: it is the pattern of synapse strengths, changed by learning as Hebb described, and new information is added without destroying the old. An ANN copies all of this: inputs, weights (synapses), summation, threshold and weight-update learning ([[NN-U1-04 Biological Neuron Equivalencies]]).

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · T-11771 Q2(b): biological neuron and memory + single neuron + equivalence
One question, three notes, about 3½ pages:
- **Biological neuron and memory (≈1½ pages):** §1, §3 (diagram + the four prof rows), §5 (steps), §7 (first three bullets + Hebb's statement), §8 (first three rows).
- **Single neuron (≈1 page):** [[NN-U1-03 Structure and Function of a Single Neuron]] §3 (Fig. 2-1), §5 (the two equations).
- **Equivalence (≈1 page):** [[NN-U1-04 Biological Neuron Equivalencies]] §4 (Table 2-1 + mapping figure).

### 7 marks · PU Q2(a): biological neuron architecture with a neat diagram + mapping, role of weights and threshold/bias
Biological half (≈1½ pages): §2, §3 (diagram + table), §4, §5. Mapping half: [[NN-U1-04 Biological Neuron Equivalencies]] Part 3.

### 2 marks · Likely: What is a synapse? Differentiate excitatory and inhibitory synapses
A **synapse** is the small bulb-like organ at the end of each fine strand of an axon. Through it a neuron passes its signal to nearby neurons; the receiving ends lie on their dendrites or cell body. A human neuron has about **10⁴ synapses**. Transmission is chemical: transmitter substances released at the junction raise or lower the potential of the receiving cell.

| | Excitatory synapse | Inhibitory synapse |
|---|---|---|
| Effect on receiving cell | Causes firing | Hinders firing |
| Potential | Increases | Decreases |
| ANN equivalent | Positive weight | Negative weight |

### 2 marks · Likely: How is memory stored in a biological neural network?
Memory is stored in the **strength of the synapses** (interconnections), not in a separate memory unit. Learning changes these strengths: by **Hebb's rule (1949)**, when neuron A repeatedly helps to fire neuron B, the synapse from A to B becomes more efficient. New information is added by adjusting synapse strengths **without destroying old data**. Storage is **distributed**, so losing some neurons does not erase a memory, and recall is **by content**, so a partial cue brings back the whole memory. In an ANN the weights play the role of synapse strengths. *Draw the weak → strong synapse (A → B) figure.*

> [!tip] Remember
> - Brain: ~10¹¹ neurons, ~10⁴ synapses per neuron, ~10¹⁵ interconnections.
> - Three main parts: soma (nucleus), dendrites (receive), axon (carries impulse); synapse at the end of each strand.
> - Firing: chemical transmitter → potential up/down → threshold → action potential (fixed strength and duration) → refractory period.
> - Excitatory helps firing, inhibitory hinders it.
> - Memory = synapse strength; Hebb: repeated joint firing strengthens the synapse; old data kept (a computer may overwrite).
> - Draw: Fig. 2-4, synapse close-up, potential graph, weak → strong synapse.

---
Previous: [[NN-U1-01 Need of ANN]] · Next: [[NN-U1-03 Structure and Function of a Single Neuron]] · [[NN-U1 - Quick Revision]]
