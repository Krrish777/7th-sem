---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Introduction to learning and type of learning"
priority: "P1 — asked in both GU papers"
past_paper_count: 3
prof_notes: "Unit III pp. 1–3"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 3 · Topic 1: Learning and Types of Learning

> [!danger] ⭐ P1. Asked in all three papers
> **T-11680:** Q6 [14] define learning + Hebbian + delta · Q5 [14] supervised learning network + perceptron · Q1(c) [2] unsupervised learning. **T-11771 (2025):** Q6(a) [7] learning, types, Hebbian, correlation, competitive · Q1(e) [2]. **Pre-University Q7(a) [7]:** compare the learning rules with their formulas and supervisory paradigms.
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U3 - Quick Revision]]

**Builds on:** [[NN-U1-05 Models of Artificial Neuron]] (an ANN model = connections + learning rule + activation). **Leads to:** the five rule notes: [[NN-U3-02 Hebbian Learning Rule]] · [[NN-U3-03 Perceptron Learning Rule]] · [[NN-U3-04 Correlation Learning Rule]] · [[NN-U3-05 Delta Learning Rule]] · [[NN-U3-06 Competitive Learning Rule]].

---

## Part 1 · Understand it first

### The problem
A network's knowledge lives in its weights. A new network has zero or random weights, so it knows nothing. **Learning** is the process that sets the weights from data. The professor's definition says exactly that: the network **adapts itself to a stimulus by making proper parameter adjustments**, so it produces the desired response.

### What separates the three types: what feedback does the network get?
The three types differ only in **what information comes back after the network answers**:

![[u3-01-learning-types.svg|860]]

- **Supervised (a teacher):** the exact right answer D comes with every input. The network computes the error D − Y and corrects itself. This is ordinary labelled training: loss against a label, then an update.
- **Unsupervised (no teacher):** only the inputs. The network groups similar inputs into clusters by itself (self-organising). This is clustering and feature discovery without labels.
- **Reinforcement (a critic):** only a grade, e.g. "your answer is 50% correct", never the right answer. The feedback is **evaluative, not instructive**. This is reward-based learning.

> [!tip] In terms you already know
> | Professor's type | What you'd call it | Signal that drives the update |
> |---|---|---|
> | Supervised | Training on labelled data | Error D − Y (both direction and size) |
> | Unsupervised | Clustering / self-supervised feature learning | Structure in the inputs alone |
> | Reinforcement | Learning from a reward | A scalar score, no correct answer |

### Every learning rule has the same shape
Look at the rule notes side by side and one pattern appears: **change in weight = α × (a learning signal) × the input on that weight**. The rules differ only in the learning signal:

![[u3-01-rules-map.svg|860]]

| Rule | Learning signal | So the rule is… |
|---|---|---|
| Hebbian | the neuron's own output y | unsupervised (no target) |
| Correlation | the target t | supervised, but no error |
| Perceptron | the error t − y (output 0/1) | supervised, learns only from mistakes |
| Delta | the error × slope, (t − y) y′ | supervised, gradient descent |
| Competitive | only the winning neuron learns | unsupervised |

If the target appears in the signal, the rule is supervised. Two consequences: a weight whose input is 0 never changes, and you can rebuild every formula from this one shape.

> [!info] Links to Unit II
> Unit II's networks are these rules wired into nets: the Hebb **net** clamps y = t, which makes it the correlation rule ([[NN-U2-02 Hebb Network with AND and OR]]); the perceptron net uses the perceptron rule ([[NN-U2-03 Perceptron Network]]); Adaline uses the delta rule with a linear output ([[NN-U2-04 Adaline]]).

---

## Part 2 · The 14-mark answer

> [!question] "Define learning. Explain the types of learning with block diagrams and the learning rules" (first half of T-11680 Q6 [14]; T-11771 Q6(a) opening; PU Q7(a))
> This Part 2 is ≈ 4 pages. For T-11680 Q6 add the Hebbian and delta halves (see Part 3).

*Page plan (about 4 pages, 4 diagrams):* p1 §1–3 · p2 §4–5 · p3 §6–7 · p4 §8–9.

### 1. Introduction
The main property of an ANN is its capability to learn. A network stores what it knows in its connection weights, so learning means finding suitable weights from the training data instead of setting them by hand. The type of learning depends on what feedback the network receives, and the learning rule decides exactly how each weight changes.

### 2. Definition
> [!note] Definition: learning (professor)
> **Learning or training is a process by means of which a neural network adapts itself to a stimulus by making proper parameter adjustments, resulting in the production of desired response.**

*(Optional, from the GU solutions:)* Haykin: learning is the process by which the free parameters of a network (weights, biases) are adapted through stimulation by the environment, so that the network performs better.

### 3. Kinds of learning
1. **Parameter learning:** updates the connecting **weights** in a neural net.
2. **Structure learning:** changes the **network structure**: the number of processing elements and their connection types.

The two can be performed **simultaneously or separately**. Apart from these, learning is classified into **three categories**: supervised, unsupervised and reinforcement.

### 4. Supervised learning (Fig 2-12) ✏️ Diagram 1
> [!note] Definition
> Learning performed **with the help of a teacher**: each input vector requires a corresponding **target vector** (the desired output); input + target = a **training pair**.

- **Professor's example:** a small child learning to read and write is taught by parents at home and the teacher at school; every action is supervised, and the child works on the basis of the output it has to produce.
- **Working:** the input vector is presented and gives the **actual output** Y. Y is compared with the **desired output** D. If they differ, an **error signal (D − Y)** is generated and used to **adjust the weights** until the actual output matches the target.
- A supervisor is required for **error minimisation**; the correct target is assumed known for every input pattern.

Draw the first panel of the learning-types figure: X → Neural network W → Y; Y and D into the error signal generator; error (D − Y) back to W.

### 5. Unsupervised learning (Fig 2-13) ✏️ Diagram 2
> [!note] Definition
> Learning performed **without the help of a teacher**: input vectors of similar type are **grouped into clusters** without training data that says how a member of each group looks or to which group it belongs.

- **Professor's example:** a **tadpole** learns to swim by itself; it is not taught by its mother.
- **Working:** the network receives the input patterns and organises them into **clusters**. A new input gets the class it belongs to; if no class fits, **a new class is generated**.
- There is **no feedback** from the environment about what the output should be or whether it is correct. The network discovers patterns, regularities, features or categories itself, changing its parameters as it does: **self-organising**.

Draw the middle panel: X → ANN W → Y, with only a self-loop and no D.

### 6. Reinforcement learning (Fig 2-14) ✏️ Diagram 3
> [!note] Definition
> Learning based on **critic information** only: the network is told, e.g., that its output is "only **50% correct**", not what the exact output should be. The feedback is the **reinforcement signal**.

- Similar to supervised learning, but **less information** is available.
- A **form of supervised learning**, since the network gets feedback from its environment, but the feedback is **evaluative, not instructive**.
- The external reinforcement signal is processed in the **critic signal generator**, and the critic signals adjust the weights so as to get **better critic feedback in future**.
- Called **learning with a critic**, as opposed to supervised learning, **learning with a teacher**.

Draw the last panel: like Fig 2-12, but R (a grade) replaces D (the exact answer).

### 7. Comparison of the three types

| Basis | Supervised | Unsupervised | Reinforcement |
|---|---|---|---|
| Help from | Teacher | Nobody | Critic |
| Extra input | Target D (exact) | None | Reinforcement signal R (a grade) |
| Feedback | Instructive: error D − Y | None (self-organising) | Evaluative only |
| Learns | Input → output mapping | Clusters, features | Behaviour that earns better feedback |
| Professor's example | Child taught at school | Tadpole learns to swim | Told "50% correct" |
| Rules (Unit III) | Perceptron, delta, correlation | Hebbian, competitive | — |

### 8. Learning rules ✏️ Diagram 4
A learning rule **enhances the network's performance**: learning means adjusting the **weights** of connections between neurons, and the rule defines **how weights are updated from the input data, the output and the error**. The professor's mind-map shows six rules around "Neural Network Rule": **Hebbian, perceptron, delta, correlation, out-star, competitive** (out-star is only named).

Draw the rules tree (Part 1). All rules share one form: **δw = α · (learning signal) · xᵢ**, with w_new = w₀ + δw.

| Rule | Weight change | Learning signal | Supervision | Activation | Key point |
|---|---|---|---|---|---|
| Hebbian | δw = α xᵢ y | own output y | Unsupervised | Any | Strengthens co-active links; weights can grow without bound |
| Perceptron | δw = α xᵢ (tᵢ − y) | error t − y | Supervised | Step (0/1) | Changes only on error; converges if linearly separable |
| Delta (LMS) | δw = α xᵢ (tᵢ − y) y′ | error × slope | Supervised | Continuous, differentiable | Gradient descent on squared error; basis of back-propagation |
| Correlation | δw = α xᵢ tⱼ | target t | Supervised | Any | Hebbian with the target in place of the output; no error term |
| Competitive | only the winner's weights change | winner-take-all | Unsupervised | Continuous | Winner's weights move towards the input; forms clusters |
| Out-star | — | — | — | — | Named only in the professor's notes |

**Same data, five rules** *(asked in PU Q7(a), not in prof notes; Zurada's data, all values recomputed)*: w¹ = [1, −1, 0, 0.5]; x₁ = [1, −2, 1.5, 0], x₂ = [1, −0.5, −2, −1.5], x₃ = [0, 1, −1, 1.5]; targets −1, −1, 1; bipolar sgn output.

| Rule | Setting | Result | What it shows |
|---|---|---|---|
| Hebbian | α = 1, full cycle | [1, −3.5, 4.5, 0.5] | Weights keep growing; no target used |
| Perceptron | α = 0.1, full cycle | [0.6, −0.5, 0.1, 0.8] | Changed at x₁, x₂ (wrong), not at x₃ (right) |
| Delta | α = 0.1, bipolar sigmoid, one step on x₁ | [0.9828, −0.9656, −0.0258, 0.5] | Small smooth step, scaled by f′ = 0.0904 |
| Correlation | α = 1, one step on x₁ (t = −1) | [0, 1, −1.5, 0.5] | Adds t·x whether or not the output is right |
| Competitive | w₁ = [0.5, 0.5], w₂ = [0.9, 0.1], x = [0.2, 0.8], α = 0.5 | winner w₁ → [0.35, 0.65] | Only the winner moves, halfway to x |

**One substitution (perceptron, x₁):** net = 1(1) + (−1)(−2) + 0(1.5) + 0.5(0) = 3 → y = 1; t = −1 → δw = 0.1(−1 − 1)x₁ = [−0.2, 0.4, −0.3, 0] → w = [0.8, −0.6, −0.3, 0.5].

### 9. Advantages, limitations and conclusion

| Type | Advantage | Limitation |
|---|---|---|
| Supervised | Fast, accurate; error gives direction and size of the correction | Needs labelled data |
| Unsupervised | No labels needed; discovers structure | Clusters must be interpreted afterwards |
| Reinforcement | Needs only a grade | Little information, so learning is slow |

**Conclusion.** Learning is the adjustment of a network's parameters (weights, and sometimes structure) so that it produces the desired response. Supervised learning uses a teacher's target and the error D − Y; unsupervised learning has no teacher and self-organises into clusters; reinforcement learning has only a critic's grade. Each learning rule is one recipe for δw = α · (signal) · xᵢ: rules whose signal contains the target are supervised (perceptron, delta, correlation), the others unsupervised (Hebbian, competitive).

---

## Part 3 · Shorter answers (built from Part 2)

### 14 marks · T-11680 Q6: define learning; Hebbian and delta rules
This Part 2 §1–§7 (≈ 3 pages, three block diagrams), then Part 2 of [[NN-U3-02 Hebbian Learning Rule]] (≈ 2 pages) and Part 2 of [[NN-U3-05 Delta Learning Rule]] (≈ 2 pages). Close with the Hebbian-vs-delta table from [[NN-U3-02 Hebbian Learning Rule]].

### 14 marks · T-11680 Q5: concept of a supervised learning network + perceptron architecture
First half (2½ pages): §1, §2, §4 written in full with Diagram 1, and the supervised column of §7. Second half: the list in [[NN-U2-03 Perceptron Network]] Part 3.

### 7 marks · T-11771 Q6(a): learning, types, Hebbian, correlation, competitive with examples
Page 1–1½ here: §2, §3 (two lines), §4–§6 (three lines and a small diagram each), §7 table rows "help from", "feedback", "example". Then the short blocks in Part 3 of [[NN-U3-02 Hebbian Learning Rule]] and [[NN-U3-04 Correlation Learning Rule]], then the competitive rule from [[NN-U3-06 Competitive Learning Rule]] Part 2. Close with the first, fourth and fifth rows of the §8 table.

### 7 marks · PU Q7(a): compare Hebbian, perceptron, correlation, delta and competitive rules (formulas, supervisory paradigms)
§8 in full: the general form, the rules tree, the comparison table, the same-data table with one substitution. Add the advantages/limitations rows from each rule note and a two-line conclusion.

### 2 marks · T-11771 Q1(e): Define learning in neural networks and mention any two types
**Learning** (training) is the process by which a neural network adapts itself to a stimulus by making proper parameter (weight) adjustments, so that it produces the desired response; it can be parameter learning (weights) or structure learning (structure). Two types: (1) **supervised learning**, with a teacher: every input has a target, and the error D − Y is fed back to adjust the weights (a child taught at school); (2) **unsupervised learning**, without a teacher: similar inputs are grouped into clusters by the network itself (a tadpole learning to swim). The third type is reinforcement learning (learning with a critic). *Draw the supervised block diagram.*

### 2 marks · T-11680 Q1(c): Define unsupervised learning
Learning **without a teacher**: input vectors of similar type are grouped without training data that says how each group looks. During training the network organises the input patterns into **clusters**; a new input is assigned to its class, or **a new class is generated** if none fits. There is **no feedback** about what the output should be, so the network discovers patterns and features itself, changing its parameters: **self-organising**. Example: a tadpole learns to swim by itself. Rules: Hebbian, competitive. *Draw X → ANN W → Y with only a self-loop.*

### 2 marks · Likely: Differentiate supervised and reinforcement learning
Supervised learning has a **teacher** that gives the exact target D, so the feedback D − Y is **instructive** (child taught at school). Reinforcement learning has only a **critic** that grades the output, e.g. "50% correct", so the feedback (reinforcement signal R) is **evaluative**; its critic signal generator adjusts the weights to get better feedback in future. Reinforcement is called a form of supervised learning because some feedback exists, but it says only how good the output is, not what it should be. *Write the two-row version of the §7 table.*

> [!tip] Remember
> - Learning = adapting by **proper parameter adjustments** to give the desired response.
> - Parameter learning (weights) vs structure learning (units, connections); together or separately.
> - Supervised = teacher, training pair, error D − Y (child at school) · Unsupervised = no teacher, clusters, new class, self-organising (tadpole) · Reinforcement = critic, "50% correct", evaluative.
> - Six rules: Hebbian, perceptron, delta, correlation, out-star, competitive.
> - Every rule: δw = α · signal · xᵢ. Target in the signal ⇒ supervised.

---
Previous: [[NN-U2-04 Adaline]] · Next: [[NN-U3-02 Hebbian Learning Rule]] · [[NN-U3 - Quick Revision]] · [[NN - Home]]
