---
type: "topic"
subject: "Neural Networks"
unit: 1
syllabus_topics:
  - "Biological neuron equivalencies to artificial neuron model"
priority: "P2 — asked in one GU paper"
past_paper_count: 2
prof_notes: "Unit I pp. 4, 7–8"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 1 · Topic 4: Biological Neuron Equivalencies

> [!warning] P2. Asked in one GU paper and the pre-university test
> **T-11771 (2025):** Q1(b) two differences between a biological and an artificial neuron [2] · Q2(b) … show the equivalence between a biological neuron and an artificial neuron model [7, with U1-02, U1-03]. **Pre-University:** Q1(a) functional equivalence of soma, dendrite, axon, synapse [2] · Q2(a) map each component to the artificial neuron; role of weights and threshold/bias [7]. **T-11680:** not asked.
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U1 - Quick Revision]]

**Builds on:** [[NN-U1-02 Biological Neurons and Memory]] (the real neuron) and [[NN-U1-03 Structure and Function of a Single Neuron]] (the artificial one). **Leads to:** [[NN-U1-05 Models of Artificial Neuron]].

---

## Part 1 · Understand it first

### The mapping in one sentence
The artificial neuron keeps the **computation** of the real neuron (weigh, add, compare with a threshold, send one output) and throws away the **chemistry**.

![[u1-04-bio-to-artificial.svg|720]]

| Real neuron does… | Artificial neuron does… |
|---|---|
| Dendrites + synapses bring signals in, each scaled by synapse strength | Inputs xᵢ multiplied by weights wᵢ |
| Soma adds up the potentials | Net input y_in = Σ xᵢwᵢ |
| Fires only if the potential reaches a threshold | Activation f with threshold θ |
| Axon carries the pulse onward | Output y = f(y_in) |
| Experience changes synapse strength | Learning rule changes the weights |

### Threshold vs bias: the same knob, written two ways
"Fire if Σ xᵢwᵢ ≥ θ" is the same rule as "fire if **b** + Σ xᵢwᵢ ≥ 0" with **b = −θ**. Writing it as a bias turns the threshold into **just another weight** (on an input that is always 1), so the learning rule can adjust it like any other weight. Geometrically, the weights set the **tilt** of the decision line and the bias **slides** it. A more negative bias makes the neuron harder to excite, like a higher biological threshold.

![[u1-04-bias-shift.svg|380]]

> [!tip] In terms you already know
> This is why every `Linear` layer you use has a `bias` term: it is the learnable threshold. Weights = synapse strengths, bias = the firing threshold, activation = the firing decision.

### Brain vs computer: what the comparison is really saying
The professor's six criteria come down to one trade-off. The **artificial neuron is faster** (nanoseconds vs milliseconds), but the **brain wins on scale and robustness**: 10¹¹ neurons and 10¹⁵ connections, memory that adds without overwriting, keeps working when parts fail, and needs no central control. When an exam asks for "differences", speed and fault tolerance are the two cleanest.

---

## Part 2 · The 14-mark answer

> [!question] Typical 14-mark form (PU Q2(a) expanded; equivalence part of T-11771 Q2(b))
> Explain the biological neuron and map each component to the artificial neuron model. Highlight the role of synaptic weights and threshold/bias, and compare the biological and artificial neuron (brain vs computer).

*Page plan (about 6 pages, 4 diagrams):* p1 §1–3 · p2 §4 · p3 §5–6 · p4 §7 · p5 §8 · p6 §9–11.

### 1. Introduction
Artificial neurons were designed by copying the biological neuron (McCulloch and Pitts, 1943). Each part of the biological neuron has an artificial counterpart, and knowing this mapping explains why the model has inputs, weights, a summation, a threshold and one output, and why an ANN can learn and generalise like the brain.

### 2. Biological neuron (brief) ✏️ Diagram 1
The brain has about **10¹¹ neurons**, each with about **10⁴ synapses**. Each neuron has a **soma** (cell body with the nucleus), **dendrites** (tree-like fibres that receive signals) and an **axon** (a long fibre that carries the impulse). The axon ends in fine strands, each ending in a **synapse** that passes the signal to the next neuron by a chemical transmitter. When the potential of the cell reaches a **threshold**, it fires an action potential. *Draw Fig. 2-4 ([[NN-U1-02 Biological Neurons and Memory]] §3), or the top half of the mapping figure.*

### 3. Artificial neuron model
Inputs x₁ … xₙ arrive through weights w₁ … wₙ. The neuron computes the net input **y_in = Σ xᵢwᵢ** (or **b + Σ xᵢwᵢ** with a bias) and the output **y = f(y_in)**, where f is the activation function (for a step function, y = 1 if y_in ≥ θ, else 0).

### 4. The equivalence (Table 2-1 + extended mapping) ✏️ Diagram 2
*Draw the mapping figure from Part 1: both neurons, with an arrow from each biological part to its artificial element.*

**Table 2-1: terminology relationships (prof p4)**

| Biological neuron | Artificial neuron |
|---|---|
| Cell | Neuron |
| Dendrites | Weights or interconnections |
| Soma | Net input |
| Axon | Output |

**Extended mapping** *(asked in PU Q1(a), Q2(a); not in the professor's table)*

| Biological | Artificial | Why they match |
|---|---|---|
| Synapse (its strength) | Weight wᵢ | Decides how much a signal counts |
| Excitatory / inhibitory synapse | Positive / negative weight | Helps or hinders firing |
| Soma adds incoming potentials | Net input y_in = Σ xᵢwᵢ | Summation |
| Firing threshold (axon hillock) | Threshold θ (or bias b = −θ) | Fires only at or above it |
| Firing (action potential) | Activation function y = f(y_in) | Decides the output |
| Axon carries the pulse | Output y sent to other neurons | Transmission |
| Change in synapse strength with experience | Weight update (learning rule) | Learning |

### 5. Role of synaptic weights
Weights hold the network's knowledge. Each input is multiplied by its weight, so the weight decides how much that input contributes to the net input. Training changes only the weights, exactly as experience changes synapses.

| Weight value | Biological meaning | Effect on y_in |
|---|---|---|
| Large positive | Strong excitatory synapse | Pushes the neuron strongly towards firing |
| Small positive | Weak excitatory synapse | Small push |
| Zero | No synapse | Input is ignored |
| Negative | Inhibitory synapse | Pulls the neuron away from firing |

### 6. Role of threshold and bias ✏️ Diagram 3
- **Threshold θ** is the level the net input must reach before the neuron fires (binary step: y = 1 if y_in ≥ θ, else 0), like the firing threshold of a biological cell.
- **Bias b** is a weight on an extra input that is always 1. Firing when **b + Σ xᵢwᵢ ≥ 0** is the same as firing when **Σ xᵢwᵢ ≥ θ** with **θ = −b**. So the bias is a threshold that can be learned.
- **Geometry:** the weights set the orientation of the decision line; the bias shifts it away from the origin.

**Same weights, different bias, different function** (w = (1, 1); output 1 if b + x₁ + x₂ ≥ 0):

| x₁ | x₂ | b = −1.5 → AND | b = −0.5 → OR |
|---|---|---|---|
| 0 | 0 | −1.5 → 0 | −0.5 → 0 |
| 0 | 1 | −0.5 → 0 | 0.5 → 1 |
| 1 | 0 | −0.5 → 0 | 0.5 → 1 |
| 1 | 1 | 0.5 → 1 | 1.5 → 1 |

A more negative bias makes the neuron **harder to excite**, exactly like a higher biological threshold. *Draw the bias-shift figure from Part 1.*

### 7. Worked trace: one neuron through the biological steps
Use the worked example (b) in [[NN-U1-03 Structure and Function of a Single Neuron]] §8: x = (0.8, 0.6, 0.4), w = (0.1, 0.3, −0.2), b = 0.35, giving y_in = 0.53 and y = 1. Label its rows with the biological steps: synapse 1 and synapse 2 (excitatory, +0.08 and +0.18), synapse 3 (inhibitory, −0.08), soma sums with the threshold shift (0.53), all-or-none firing (y = 1).

### 8. Brain vs computer: biological vs artificial neuron (prof pp. 7–8, all 6 criteria) ✏️ Diagram 4 (this table)

| Criterion | Biological neuron (brain) | Artificial neuron (computer) |
|---|---|---|
| **1. Speed** | Operates in a few **milliseconds** | Cycle time of a few **nanoseconds**, so the artificial neuron is much faster |
| **2. Processing** | Massive parallel operations simultaneously | Also parallel; the network process in an ANN is faster |
| **3. Size and complexity** | About **10¹¹ neurons** and **10¹⁵ interconnections**; computation in many places (cell body, axon, synapse) | Depends on the application and design; much lower than the brain |
| **4. Storage capacity (memory)** | Stored in the **interconnections (synapse strength)**; new information added **without destroying old data** | Stored in **contiguous memory locations**; may **overwrite** old data; less adaptable |
| **5. Tolerance** | **Fault tolerant**: works even if some neurons disconnect; accepts redundancies | **No natural fault tolerance**: if interconnections fail, processing is corrupted; cannot accept redundancies |
| **6. Control mechanism** | **No central control unit**; works by chemical processes | A **control unit** transfers and controls scalar values; simpler interconnections, free of chemical actions, so control is much simpler |

Write each criterion as a heading with its two bullets for a full 14-mark answer.

### 9. Other differences *(beyond the professor's notes)*

| Basis | Biological neuron | Artificial neuron |
|---|---|---|
| Signal | Spike trains (timing matters) | Real numbers |
| Learning | Local, continuous, lifelong | Usually a separate training phase |
| Energy | About 20 W for the whole brain | Much more for comparable tasks |

### 10. Advantages and limitations of the artificial model

| Advantages | Limitations |
|---|---|
| Simple: one formula y = f(b + Σ xᵢwᵢ) | Far simpler than a real neuron |
| Keeps learning, parallelism and distributed knowledge | Ignores spike timing, delays and the refractory period |
| Weights and bias are easy to train | One number per synapse instead of many chemical transmitters |

### 11. Conclusion
Dendrites and synapses become weighted inputs, the soma becomes the summation y_in, the firing threshold becomes θ or the bias, the action potential becomes the activation function, and the axon becomes the output y = f(y_in); synaptic change becomes the learning rule. Weights store the knowledge and the bias sets how easily the neuron fires. The artificial neuron is much faster, but it is far smaller, less adaptable and less fault tolerant than its biological model, and it needs a central control unit.

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · PU Q2(a): biological neuron with a neat diagram; map each component; role of weights and threshold/bias
Biological part (≈1½ pages): [[NN-U1-02 Biological Neurons and Memory]] §2, §3 (diagram + table), §5. Then this note's **§3, §4 (figure + both tables), §5, §6 (with the AND/OR table)** and §11 (≈2 pages).

### 7 marks · T-11771 Q2(b), equivalence part
After the biological and single-neuron parts (plan in [[NN-U1-02 Biological Neurons and Memory]] Part 3), write **§4** here: the mapping figure and Table 2-1 with the extended rows (≈1 page).

### 14 marks · "Compare the brain with a computer" / "biological vs artificial neuron"
§1, §2, §3, §4, then **§8 with every criterion as its own heading**, §9, §11.

### 2 marks · T-11771 Q1(b): List any two differences between a biological neuron and an artificial neuron

| Basis | Biological neuron | Artificial neuron |
|---|---|---|
| **Speed** | Operates in a few milliseconds | Cycle time of a few nanoseconds (much faster) |
| **Fault tolerance** | Keeps working even if some neurons disconnect | No natural fault tolerance; failed links corrupt processing |

Spare rows if more are asked: **memory** (synapse strength, new data doesn't destroy old vs memory locations, may overwrite) and **control** (no central control, chemical vs control unit). A biological neuron is slower but massively parallel (about 10¹¹ neurons, 10¹⁵ interconnections) and adaptable.

### 2 marks · PU Q1(a): State the functional equivalence between soma, dendrite, axon, synapse and artificial neuron elements

| Biological | Artificial | Function |
|---|---|---|
| Dendrite | Input / weighted interconnection | Receives signals from other neurons |
| Synapse | Weight wᵢ | Strength of the connection (excitatory +, inhibitory −) |
| Soma | Net input y_in = Σ xᵢwᵢ (and threshold) | Adds the inputs; decides to fire |
| Axon | Output y = f(y_in) | Carries the output to other neurons |

(The professor's Table 2-1: cell → neuron, dendrites → weights or interconnections, soma → net input, axon → output.) *Draw: dendrites + synapses → soma → axon above inputs × weights → Σ, f → output y.*

> [!tip] Remember
> - Table 2-1: cell → neuron · dendrites → weights/interconnections · soma → net input · axon → output.
> - Add: synapse → weight (±) · threshold → θ (b = −θ) · firing → activation · synaptic change → learning.
> - Bias = learnable threshold on an input fixed at 1; weights tilt the line, bias slides it.
> - Brain vs computer, 6 criteria: speed · processing · size & complexity · storage · tolerance · control mechanism.
> - ms vs ns; 10¹¹ neurons, 10¹⁵ links; brain keeps old data, ANN may overwrite; brain fault tolerant; no central control in the brain.

---
Previous: [[NN-U1-03 Structure and Function of a Single Neuron]] · Next: [[NN-U1-05 Models of Artificial Neuron]] · [[NN-U1 - Quick Revision]]
