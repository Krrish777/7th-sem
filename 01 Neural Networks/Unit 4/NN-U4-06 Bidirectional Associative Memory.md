---
type: "topic"
subject: "Neural Networks"
unit: 4
syllabus_topics:
  - "Bidirectional Associative memory"
priority: "P1 — asked in both GU papers"
past_paper_count: 3
prof_notes: "Unit IV pp. 9–14"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 4 · Topic 6: Bidirectional Associative Memory (BAM)

> [!danger] ⭐ P1. Asked in all three papers
> **T-11771 (2025) Q9(b) [7]:** BAM model, architecture, learning process and recall mechanism with a neat diagram. **T-11680 Q1(g) [2]:** what is BAM. **Pre-University:** Q9(a) discrete BAM architecture + energy function [7] · Q1(g) forward and backward recall conditions [2].
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U4 - Quick Revision]]

**Builds on:** [[NN-U4-04 Hetero-associative Memory Network]] (one-way, one-pass pair memory) and [[NN-U4-02 Hebb Rule and Outer Product Training]] (W = Σ XYᵀ). **History:** Kosko 1988 in [[NN-U1-07 Evolution of Neural Networks]].

---

## Part 1 · Understand it first

### The problem
A hetero memory recalls one way (s → t) in a single pass. Human memory works **both ways** (a face recalls a name, the name recalls the face) and **cleans up** a vague cue by going back and forth. BAM does exactly this.

### How it works
- **Store** all pairs in one matrix, by the same Hebb / outer-product rule: **W = Σₘ Xₘ Yₘᵀ**.
- **Recall by ping-pong:** put a (possibly noisy) X on the X layer. Send it forward through **W** to get Y; send Y back through **Wᵀ** to get a cleaner X; repeat until neither layer changes. The stable pair (X, Y) is the recalled association.
- Each unit outputs +1 if its net input is positive, −1 if negative, and **keeps its old value** if the net input is exactly 0 (threshold).

![[u4-06-bam-arch.svg|560]]

### Watch a noisy pattern get cleaned up
Two stored pairs: X₁ = [1, 1, 1, −1] ↔ Y₁ = [−1, 1, 1] and X₂ = [−1, −1, −1, −1] ↔ Y₂ = [1, 1, 1]. Start from X₁ with its first bit flipped:

![[u4-06-bam-recall.svg|780]]

- Forward: the noisy X still gives net [−2, 2, 2] → Y₁.
- Backward: Y₁ gives net [2, 2, 2, −4] → X₁, so **the flipped bit is fixed**.
- The next round changes nothing: stable at (X₁, Y₁).

*(This small example was built for illustration with the textbook rules; every number was computed in Python.)*

### Why it always stops: the energy picture
Define the energy **E = −X W Yᵀ**. Each layer update picks every unit's sign to agree with its net input, which can only make X W Yᵀ bigger or leave it the same, so **E never goes up**. E has a lowest possible value, and there are only finitely many ±1 patterns, so the back-and-forth must reach a pair where nothing changes. In the example E goes −6 → −10 → −10 (stable).

> [!tip] In terms you already know
> Think of BAM as an iterative denoiser for paired data: a fixed-point loop that alternates two projections (x → y via W, y → x via Wᵀ) until convergence, with an energy function that guarantees termination. It is the two-layer cousin of the Hopfield network. The cost: it may settle on a pair that isn't the closest one, and capacity is small (≤ the smaller layer).

---

## Part 2 · The 14-mark answer

> [!question] T-11771 Q9(b) / PU Q9(a), expanded to 14 marks
> Explain the BAM model: architecture, learning (storage), recall mechanism, activation functions, testing algorithm, energy function and stability, and its types and limitations, with neat diagrams.

*Page plan (about 6 pages, 4 diagrams):* p1 §1–3 · p2 §4–5 · p3 §6–7 · p4 §8–9 · p5 §10–11 · p6 §12–14.

### 1. Introduction
Human memory is associative: it uses a chain of mental associations to recover a lost memory, such as faces with names or exam questions with answers. For such associations a **recurrent** network is needed, in which a pattern on one set of neurons is the input and a related but different pattern on another set is the output. The **Bidirectional Associative Memory (BAM)**, developed by **Kosko in 1988**, is such a network.

### 2. Definition (professor)
> [!note] Definition
> **BAM** is a **supervised** learning model in ANN and a **hetero-associative memory**: for an input pattern it returns **another pattern, potentially of a different size**. It can be presented with a pattern at **either layer** and recalls the associated pattern at the other. It is a **recurrent heteroassociative pattern-matching network** that encodes **binary or bipolar** patterns using the **Hebbian learning rule**.

**Why BAM is required:** to **store hetero-associative pattern pairs** and to **retrieve a pattern given a noisy or incomplete pattern**.

### 3. Theory
- Performs **forward and backward associative searches** for stored stimulus–responses.
- Associates patterns from set A to set B **and vice versa**: an n-dimensional X from set A recalls the m-dimensional Y from set B, and Y recalls X.
- Two types: **discrete BAM** and **continuous BAM**.

### 4. Architecture (Fig. 4-6) ✏️ Diagram 1
Draw the two-layer figure (Part 1).
- **Two layers** of neurons, X layer (n units) and Y layer (m units), connected by **directed weighted path interconnections**.
- BAM **iterates by sending signals back and forth** between the two layers **until all neurons reach equilibrium**.
- Weights are **bidirectional**: the matrix for signals from X to Y is **W**; from Y to X it is **Wᵀ**.
- At a particular instant, signals are sent **only from one layer to the other**, not in both directions.

### 5. Storage (learning) and weights
- The M pairs (**fundamental memories**) are stored in the weights: **W = Σₘ₌₁ᴹ Xₘ Yₘᵀ**.
- Per weight (professor p12), with input vectors s(p) and targets t(p):
  - **Bipolar vectors:** **wᵢⱼ = Σₚ sᵢ(p) tⱼ(p)**
  - **Binary vectors:** **wᵢⱼ = Σₚ [2sᵢ(p) − 1][2tⱼ(p) − 1]**
- The weight matrix is **bipolar in both cases**; **bipolar vectors improve performance** to a large extent.

### 6. Activation functions for discrete BAM (professor)
A step function with threshold; the unit **keeps its previous output** when the net input equals the threshold.

| Layer | Binary vectors | Bipolar vectors |
|---|---|---|
| Y layer | yⱼ = 1 if y_inj > 0; **yⱼ unchanged** if = 0; 0 if < 0 | yⱼ = 1 if y_inj > θⱼ; **yⱼ unchanged** if = θⱼ; −1 if < θⱼ |
| X layer | xᵢ = 1 if x_ini > 0; **xᵢ unchanged** if = 0; 0 if < 0 | xᵢ = 1 if x_ini > θᵢ; **xᵢ unchanged** if = θᵢ; −1 if < θᵢ |

### 7. Recall mechanism (typed notes) ✏️ Diagram 2
1. **Testing:** check that each stored pair is recalled: **Yₘ = sign(Wᵀ Xₘ)** and **Xₘ = sign(W Yₘ)**, m = 1, …, M.
2. **Retrieval:** present an unknown (corrupted or incomplete) vector X. Initialise **X(0) = X, p = 0**.
3. **Forward:** **Y(p) = sign[Wᵀ X(p)]**, i.e. y_inj = Σᵢ xᵢwᵢⱼ.
4. **Backward:** **X(p + 1) = sign[W Y(p)]**, i.e. x_ini = Σⱼ yⱼwᵢⱼ.
5. **Repeat until convergence:** input and output remain unchanged.

(The typed notes use column vectors with W = Σ XYᵀ (n × m), so X → Y uses Wᵀ. The textbook pages write the same per unit as y_inj = Σᵢ xᵢwᵢⱼ. Both give the same numbers.)

Draw the forward/backward sketch: (a) forward X(p) → Y(p); (b) backward Y(p) → X(p + 1).

### 8. Testing algorithm for discrete BAM (professor's Steps 0–6) ✏️ Diagram 3
- **Step 0:** Initialise the weights to store P vectors; initialise all activations to zero.
- **Step 1:** Perform Steps 2–6 for each testing input.
- **Step 2:** Set the X-layer activations to the current input pattern x (and the Y layer to y). Since signals go from only one layer at a time, either input may be the zero vector.
- **Step 3:** Perform Steps 4–6 while the activations have not converged.
- **Step 4:** Update the **Y layer**: y_inj = Σᵢ xᵢwᵢⱼ, yⱼ = f(y_inj); send to the X layer.
- **Step 5:** Update the **X layer**: x_ini = Σⱼ yⱼwᵢⱼ, xᵢ = f(x_ini); send to the Y layer.
- **Step 6:** Test for convergence: if x and y reach **equilibrium**, stop; otherwise continue.

```mermaid
flowchart TD
    A(["Start"]) --> B["Weights W = Σ XₘYₘᵀ; activations = 0"]
    B --> C["Put test pattern on the X layer"]
    C --> D["Y layer: y_inj = Σ xᵢwᵢⱼ ; yⱼ = f(y_inj)"]
    D --> E["X layer: x_ini = Σ yⱼwᵢⱼ ; xᵢ = f(x_ini)"]
    E --> F{"x and y unchanged?"}
    F -- "No" --> D
    F -- "Yes" --> G(["Stop: (x, y) is the recalled pair"])
```

### 9. Worked recall (illustration) ✏️ Diagram 4
Stored pairs: X₁ = [1, 1, 1, −1] ↔ Y₁ = [−1, 1, 1]; X₂ = [−1, −1, −1, −1] ↔ Y₂ = [1, 1, 1]. 
**W = X₁ᵀY₁ + X₂ᵀY₂ = [ [−2, 0, 0], [−2, 0, 0], [−2, 0, 0], [0, −2, −2] ]** (4 × 3).

| Step | Net input | Activation | Note |
|---|---|---|---|
| X(0) | (noisy X₁) | [−1, 1, 1, −1] | first bit flipped |
| Y(0) | xW = [−2, 2, 2] | [−1, 1, 1] | = Y₁ |
| X(1) | yWᵀ = [2, 2, 2, −4] | [1, 1, 1, −1] | = X₁: bit fixed |
| Y(1) | xW = [−6, 2, 2] | [−1, 1, 1] | unchanged |
| X(2) | yWᵀ = [2, 2, 2, −4] | [1, 1, 1, −1] | unchanged → **stop** |

Energy E = −X W Yᵀ: −6 at (X(0), Y(0)), −10 at (X(1), Y(0)) and after: it never rises. (Computed in Python.)

### 10. Energy function and stability (asked in PU Q9(a); not in the professor's notes)
- **Energy:** **E(X, Y) = −X W Yᵀ = −Σᵢ Σⱼ xᵢ wᵢⱼ yⱼ**.
- **Y-layer update:** each yⱼ takes the sign of y_inj = Σᵢ xᵢwᵢⱼ (or keeps its value at 0), so each term yⱼ·y_inj can only stay or grow; hence E stays the same or decreases. The X-layer update has the same effect.
- E is **bounded below** (by −Σ|wᵢⱼ|), and there are finitely many bipolar states, so E cannot keep decreasing for ever: the network reaches a **stable pair** where neither layer changes. This is why BAM always converges (it is "unconditionally stable").

### 11. Continuous BAM (professor p14)
- Transforms the input **smoothly and continuously** in the range **0–1**, using **logistic sigmoid** activations for all units.
- With a **bipolar sigmoid of high gain**, it may converge to vectors near the **vertices of the cube** and then behaves like a **discrete BAM**.
- Binary inputs: wᵢⱼ = Σₚ [2sᵢ(p) − 1][2tⱼ(p) − 1] (bipolar weights).
- Activations: binary logistic f(y_inj) = 1/(1 + e^(−y_inj)); bipolar logistic f(y_inj) = 2/(1 + e^(−y_inj)) − 1.
- Net input with bias: **y_inj = bⱼ + Σᵢ xᵢwᵢⱼ** (and x_ini = bᵢ + Σⱼ yⱼwᵢⱼ).

| Basis | Discrete BAM | Continuous BAM |
|---|---|---|
| Activation | Step with threshold | Logistic sigmoid |
| Output | Binary / bipolar values | Continuous range |
| Weights | Outer products of bipolar forms | Same |
| Net input | Σ xᵢwᵢⱼ | bⱼ + Σ xᵢwᵢⱼ |

### 12. Limitations (professor p10)
1. **Storage capacity:** the number of stored associations should **not exceed the number of neurons in the smaller layer**.
2. **Incorrect convergence:** BAM **may not always produce the closest association**.

### 13. Hetero memory vs BAM

| Basis | Heteroassociative net | BAM |
|---|---|---|
| Direction | One way (s → t) | Both ways (X ↔ Y) |
| Passes | One (not iterative) | Iterates until stable |
| Weights used | W | W forward, Wᵀ backward |
| Noise handling | One-shot correction | Repeated clean-up |
| Stability | Not an issue | Guaranteed by the energy function |

### 14. Conclusion
BAM (Kosko 1988) is a recurrent heteroassociative memory with two fully connected layers. It stores pattern pairs in one matrix, W = Σ XₘYₘᵀ (bipolar form), and recalls in both directions by sending signals forward through W and backward through Wᵀ until the layers stop changing. The energy E = −XWYᵀ never increases, so it always settles. It completes noisy or partial patterns from either side, but it stores at most as many pairs as the smaller layer has neurons and may not always settle on the closest pair.

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · T-11771 Q9(b): BAM model, architecture, learning, recall, with a neat diagram
§1 (two lines), §2, §4 diagram + bullets, §5, §7 (retrieval steps + forward/backward sketch), §6 bipolar row, §12, §14.

### 7 marks · PU Q9(a): discrete BAM architecture + energy function (stability)
§2, §4 diagram, §5, §6 table, §8 (Steps 0–6), §10 (energy and the stability argument).

### 2 marks · T-11680 Q1(g): What do you understand by BAM?
**BAM** (Kosko, 1988) is a **recurrent heteroassociative** memory with **two layers** (X: n units, Y: m units) joined by bidirectional weights. It stores pattern pairs by the Hebb rule, **W = Σ XₘYₘᵀ** (bipolar form), and recalls in **both directions**: X gives Y through W (forward), Y gives X through Wᵀ (backward). Signals bounce between the layers until they reach **equilibrium**, so a noisy or incomplete pattern still recalls its stored pair. Limitations: stored pairs ≤ neurons in the smaller layer; it may not always converge to the closest association. *Draw: X ⇄ Y with W forward, Wᵀ backward, "repeat until stable".*

### 2 marks · PU Q1(g): BAM and its forward and backward recall conditions
Definition as above. **Forward recall** (X → Y): y_inj = Σᵢ xᵢwᵢⱼ; for bipolar vectors yⱼ = 1 if y_inj > θⱼ, unchanged if = θⱼ, −1 if < θⱼ. **Backward recall** (Y → X): x_ini = Σⱼ yⱼwᵢⱼ; xᵢ = 1 if x_ini > θᵢ, unchanged if = θᵢ, −1 if < θᵢ. (Binary vectors: threshold 0 and output 0 instead of −1.) Recall stops when x and y no longer change.

> [!tip] Remember
> - BAM: Kosko 1988; **recurrent hetero**-associative; two layers; recall **both ways**.
> - Storage **W = Σ XₘYₘᵀ**; bipolar wᵢⱼ = Σ sᵢtⱼ; binary wᵢⱼ = Σ[2sᵢ − 1][2tⱼ − 1]; W always bipolar.
> - Forward y = sign(xW); backward x = sign(yWᵀ); 1 / **unchanged** / −1 around θ; iterate to equilibrium.
> - Energy E = −XWYᵀ never rises → always stable (paper, not professor).
> - Limits: pairs ≤ smaller layer; may not give the closest association. Continuous BAM: logistic sigmoid + bias.

---
Previous: [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]] · Next: [[NN - Home]] · [[NN-U4 - Quick Revision]]
