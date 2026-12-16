---
type: "topic"
subject: "Neural Networks"
unit: 1
syllabus_topics:
  - "Evolution of neural network"
priority: "P1 — asked in both GU papers"
past_paper_count: 3
prof_notes: "Unit I p. 9"
layout: "understand → long answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 1 · Topic 7: Evolution of Neural Networks

> [!danger] ⭐ P1. Asked in all three papers
> **T-11680 Q2 [14]:** explain in detail the evolution of neural networks + applications. **T-11771 (2025) Q2(a) [7]:** need for ANNs + evolution, major milestones. **Pre-University Q3(a) [7]:** evolution from early models to deep networks + applications.
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U1 - Quick Revision]]

**Pairs with:** [[NN-U1-08 Applications of ANN]] (the other half of T-11680 Q2) and [[NN-U1-01 Need of ANN]] (the other half of T-11771 Q2(a)). **Explained in depth:** the first four milestones *are* Unit II: [[NN-U2 - Quick Revision]].

---

## Part 1 · Understand it first

### Don't memorise a list. Remember a chain of "fixes"
Each network in the professor's table exists because the one before it **could not do something**. If you know the limit, you can rebuild the order without memorising it:

| Model | What it added | What it still couldn't do → next model |
|---|---|---|
| M–P neuron (1943) | Neurons can compute logic with a **threshold** | No learning; weights set by hand → Hebb |
| Hebb (1949) | First **learning rule**: co-firing strengthens a connection | No error check → perceptron |
| Perceptron (1958–62) | Weights **adjusted from errors**; convergence theorem | Only one straight line (no XOR) → field stalls in 1969 |
| Adaline (1960) | Learns from the **size of the error** (mean squared error) | Still one layer |
| Kohonen (1972) | Learns **without a teacher** (clustering, winner-take-all) | A different job (grouping, not mapping inputs to targets) |
| Hopfield (1982) | Fixed weights as **associative memory**; revived interest | Memory, not general learning |
| Back-propagation (1986) | Trains **hidden layers** → XOR solved | Specialised nets follow |
| ART, CPN, RBF, Neocognitron (1987–90) | Stable learning, Gaussian units, character recognition | (the professor's table ends here) |

The first four rows are exactly Unit II, in the same order. So Unit II is literally "the evolution, explained".

### The shape of the history: boom, bust, revival
Interest rose with the perceptron, then collapsed in **1969** when Minsky and Papert proved that a single-layer perceptron cannot learn XOR and nobody knew how to train hidden layers. It came back in the **1980s** with Hopfield's networks and back-propagation, which does train hidden layers. After 2006, large datasets and GPUs made deep networks practical.

![[u1-07-phases.svg|720]]

*(The curve is a schematic of research interest, not measured data.)*

### The one picture behind the 1969 crash
A single layer draws one straight line; XOR needs two. See the XOR panel of the separability figure in [[NN-U2-01 McCulloch-Pitts Model and Logic Gates]]. Back-propagation's whole contribution was to make the second line (the hidden layer) **learnable**.

---

## Part 2 · The long answer (first half of T-11680 Q2)

> [!question] T-11680 Q2 · 14 marks
> Explain in detail Evolution of neural network. Also explain application of Artificial Neural Network.
> Write this Part 2 (about 3½–4 pages), then Part 2 of [[NN-U1-08 Applications of ANN]] (about 3 pages).

*Page plan for this half:* p1 §1–3 · p2 §4 (table) · p3 §5 · p4 §6–8.

### 1. Introduction
Neural networks did not appear at once. Starting from a simple threshold logic neuron in 1943, researchers added learning rules, trainable layers, self-organisation, associative memory and multilayer training. Each milestone solved a limitation of the one before. The history also has phases of enthusiasm, decline and revival.

### 2. Definition
> [!note] Definition
> The **evolution of neural networks** is the historical development of ANN models, from the McCulloch–Pitts neuron (1943) to the multilayer, self-organising and specialised networks of the late 1980s (and the deep networks of today), through phases of enthusiasm, decline and revival, each triggered by a key result.

### 3. Timeline ✏️ Diagram 1

![[u1-07-timeline.svg|820]]

Draw a horizontal line with a dot per milestone: year above, network and designer below. Mark 1969 (Minsky–Papert, XOR) with a cross.

### 4. The professor's evolution table (all 11 rows)

| Year | Neural network | Designer | Description |
|---|---|---|---|
| 1943 | McCulloch and Pitts neuron | McCulloch and Pitts | Arrangement of neurons is a combination of logic functions; unique feature: the concept of **threshold** |
| 1949 | Hebb network | Hebb | If two neurons are **active simultaneously**, the strength of the connection between them should be **increased** |
| 1958, 1959, 1962, 1988 | Perceptron | Frank Rosenblatt, Block, Minsky and Papert | The **weights on the connection path can be adjusted** |
| 1960 | Adaline | Widrow and Hoff | Weights adjusted to reduce the difference between the **net input** to the output unit and the **desired output**; negligible error; **mean squared error** |
| 1972 | Kohonen self-organising feature map | Kohonen | Inputs **clustered** to obtain a fired output neuron; clustering by **winner-take-all** |
| 1982, 1984, 1985, 1986, 1987 | Hopfield network | John Hopfield and Tank | Based on **fixed weights**; can also act as **associative memory** nets |
| 1986 | Back-propagation network | Rumelhart, Hinton and Williams | **Multilayer**; error propagated **backwards** from output units to hidden units |
| 1988 | Counter-propagation network | Grossberg | Similar to Kohonen; learning occurs for **all units in a layer**, with **no competition** |
| 1987–1990 | Adaptive Resonance Theory (ART) | Carpenter and Grossberg | For both **binary and analog** inputs; input patterns can be presented in **any order** |
| 1988 | Radial basis function network | Broomhead and Lowe | Resembles a BP network, but the activation function is a **Gaussian** |
| 1988 | Neocognitron | Fukushima | Essential for **character recognition**; corrected the deficiency of the **cognitron** (1975) |

### 5. Major milestones explained (what each added)
- **1943, McCulloch–Pitts:** first model of a neuron as a combination of logic functions; introduced the **threshold**; weights fixed by analysis, no learning. Showed that networks of simple neurons can compute AND, OR, NOT.
- **1949, Hebb:** if two neurons are active together, the connection between them is strengthened. The **first learning rule**, taken from the biology of synapses; still the basis of associative memories (Unit IV).
- **1958–1962, Perceptron (Rosenblatt, Block):** weights on the connection paths are **adjusted** by training; the perceptron convergence theorem guarantees a solution in finite steps if one exists.
- **1960, Adaline (Widrow and Hoff):** weights adjusted to minimise the **mean squared error** between net input and target (delta / LMS rule); its gradient idea is the root of back-propagation.
- **1969, the decline** *(asked in papers, not in the professor's table)*: Minsky and Papert showed that a single-layer perceptron cannot solve **XOR** (not linearly separable), and no method to train hidden layers was known. Research funding fell for over a decade.
- **1972, Kohonen self-organising map:** inputs clustered by **winner-take-all** without a teacher; networks can find structure in unlabelled data.
- **1982 onwards, Hopfield (Hopfield and Tank):** **fixed weights**; acts as an **associative memory** that recalls a stored pattern from a partial or noisy one. It brought researchers back to the field.
- **1986, Back-propagation (Rumelhart, Hinton, Williams):** a multilayer network trained by propagating the error **backwards** from output to hidden units; it solved XOR-type problems and revived the field.
- **1987–1990:** **ART** (Carpenter, Grossberg; binary and analog inputs, any order), **counter-propagation** (Grossberg), **RBF** (Broomhead, Lowe; Gaussian activation), **Neocognitron** (Fukushima; character recognition, improving the 1975 cognitron).

### 6. Phases of evolution ✏️ Diagram 2
Draw the five-phase strip (or the interest curve in Part 1): **Birth** 1943–58 (M–P, Hebb) → **Early success** 1958–69 (perceptron, Adaline) → **Decline** 1969–82 (XOR limit) → **Revival** 1982–86 (Hopfield, back-propagation) → **Growth** 1986 onwards (ART, RBF, CPN, Neocognitron; later deep learning).

| Decline (1969) | Revival (1982–86) |
|---|---|
| Single layer cannot solve XOR | Hidden layers solve XOR |
| No method to train hidden layers | Back-propagation trains them |
| Slow computers | Faster computers |
| Over-promising | Clear theory (Hopfield's energy, back-prop maths) |

### 7. After 1988 (asked in PU Q3(a), not in the professor's notes)
The professor's table ends in 1988. If "modern" or "deep" networks are asked, add: from about **2006**, **deep learning** (networks with many hidden layers) became practical; in **2012** a deep convolutional network trained on GPUs (AlexNet) won the ImageNet competition and started the modern boom in image, speech and language systems. Three enablers: **big data, GPU computing, better training methods**.

### 8. Trends and conclusion

| Trend | From | To |
|---|---|---|
| Weights | Fixed by the designer (M–P) | Learned (Hebb, perceptron, Adaline, BP) |
| Layers | Single layer | Multilayer (back-propagation) |
| Supervision | Supervised (perceptron, Adaline) | Also unsupervised (Kohonen, ART) |
| Purpose | Logic and classification | Memory (Hopfield) and recognition (Neocognitron) |

**Conclusion.** The evolution of neural networks runs from the 1943 threshold neuron, through Hebbian learning, the perceptron and Adaline, to the Kohonen and Hopfield networks and finally back-propagation, ART, RBF and the Neocognitron in the late 1980s. The field fell when the XOR limit of single layers was shown and rose again when back-propagation trained hidden layers. Each step added learning power, and together they are the basis of today's deep learning.

---

## Part 3 · Shorter answers (built from Part 2)

### 14 marks · T-11680 Q2: evolution + applications
This Part 2 in full, then Part 2 of [[NN-U1-08 Applications of ANN]]. End with one combined line: "The same learning, generalisation and noise tolerance that drove this evolution explain the applications."

### 7 marks · T-11771 Q2(a): need for ANNs + evolution
Need half from [[NN-U1-01 Need of ANN]] Part 3, then here: §2, §3 timeline, §4 table (year / network / designer columns, one phrase each), §8 conclusion.

### 7 marks · PU Q3(a): evolution from early models to deep networks + applications
§3 timeline, §5 (one line per milestone), §6 phases strip, §7 deep learning, then the short applications list from [[NN-U1-08 Applications of ANN]] Part 3.

### 2 marks · Likely: Contributions of McCulloch–Pitts (1943) and Hebb (1949)
**McCulloch–Pitts (1943)** gave the first artificial neuron: neurons as a combination of logic functions, firing when the net input reaches a **threshold**, with fixed weights found by analysis. It showed neurons can compute AND, OR and NOT. **Hebb (1949)** gave the first learning rule: if two connected neurons are **active simultaneously**, the connection strength is **increased** (wᵢ(new) = wᵢ(old) + xᵢy). *Draw: 1943 fixed weights + threshold → 1949 weights that learn.*

### 2 marks · Likely: Designers and key idea of Adaline and the back-propagation network
**Adaline (1960), Widrow and Hoff:** a single linear unit whose weights are adjusted to reduce the difference between the **net input** and the **desired output**, minimising the **mean squared error** (delta / LMS rule). **Back-propagation network (1986), Rumelhart, Hinton and Williams:** a **multilayer** network in which the error is **propagated backwards** from the output units to the hidden units to update all weights. It removed the single-layer (XOR) limit.

> [!tip] Remember
> - 1943 M–P (threshold) · 1949 Hebb · 1958–62 perceptron · 1960 Adaline · 1972 Kohonen.
> - 1969 Minsky–Papert: no XOR → decline · 1982 Hopfield · 1986 BPN (Rumelhart, Hinton, Williams) → revival.
> - 1987–90 ART (Carpenter, Grossberg) · 1988 CPN (Grossberg), RBF (Broomhead, Lowe; Gaussian), Neocognitron (Fukushima).
> - Each model fixes the previous one's limit: no learning → no error check → one line → hidden layers.
> - Always draw the timeline and write the year / network / designer table.

---
Previous: [[NN-U1-06 Activation Functions]] · Next: [[NN-U1-08 Applications of ANN]] · [[NN-U1 - Quick Revision]]
