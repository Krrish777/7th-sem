---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Hebbian Learning Rule"
priority: "P1 — very high"
past_paper_count: 3
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit III · Topic 2: Hebbian Learning Rule (exam-answer format)

*[outside prof's notes]: Zurada ch. 2 (Hebbian learning rule and example), Haykin ch. 2 (Hebbian learning), Sivanandam & Deepa ch. 2–3 (Hebb rule, Hebb net)* · [[NN-U3 - Quick Revision]] · [[NN - Home]]

> [!danger] ⭐ PRIORITY 1: asked in the real GU university paper as a long answer, or in both papers. Study this first and write it at full length.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q1(d) What is Hebbian learning rule [2]
> - GU Q6 … explain Hebbian learning rule (+ delta) [14]
> - PU Q7(a) Learning-rule comparison [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list.

---

## Part A — Understand it
**Builds on:** [[NN-U3-01 Learning and Types of Learning]]

**The problem.** We want a network to pick up regularities from data without anyone telling it the answers. What is the simplest local rule a connection could follow, using only the signals at its two ends?

**The core idea.** In 1949 the psychologist Donald Hebb proposed that when one neuron repeatedly takes part in firing another, the connection between them gets stronger — "cells that fire together, wire together". Translated to an ANN: change each weight in proportion to the product of the signal entering it (x) and the output of the neuron it feeds (o). In Zurada's notation **Δw = c · o · x**, with o = f(wᵀx). The learning signal is the neuron's own output, r = o, so no teacher is involved: the rule is **unsupervised**.

**How it works inside.** For each input, the neuron first responds (net = wᵀx, o = f(net)), and then every weight is nudged by c·o·xⱼ. With a bipolar step activation, o is ±1, so the whole input vector is simply added (o = +1) or subtracted (o = −1). With a continuous sigmoid, o is a fraction, so strong responses change the weights a lot and weak responses (net near 0) hardly change them. The sign of the product does the work: if input and output agree in sign, the weight grows; if they disagree, it shrinks.

**Why it works.** After many presentations, each weight is roughly the sum of xⱼ·o over all inputs — the **correlation** between input j and the output. Inputs that frequently occur together with a strong response end up with large weights, so the neuron becomes tuned to the most frequent patterns in its data. This is also why bipolar coding is preferred: with 0/1 data, any case where x or o is 0 contributes nothing, so half the information is thrown away.

**Where it breaks.** The rule has positive feedback: a bigger weight gives a bigger output, which gives a bigger weight change, so the weights can **grow without limit**. It never checks whether the output is right, so it cannot learn a mapping you want — only reinforce what the neuron already does. And because each step depends on the current output, the final weights depend on the order of the inputs. Supervised versions (correlation, perceptron) and normalised versions fix these issues.

---

## Part B — 14-mark answer (about 7–8 pages)

> [!tip] Exam focus
> **(a) Asked in the real papers:** GU Q6 "Define Learning. And also explain Hebbian Learning Rule and Delta Learning Rule." [14] · GU Q1(d) "What is Hebbian Learning Rule." [2] · PU Q7(a) learning-rule comparison [7].
> **(b) Likely 14-mark variants and (c) what to write, in order:**
> 1. *"State and explain the Hebbian learning rule; apply it for one cycle to the given data."* → the whole of Part B, §1–§13.
> 2. *"Define learning; explain the Hebbian and delta rules."* (GU Q6) → learning half from [[NN-U3-01 Learning and Types of Learning]] (§1, §2, Diagram 1, §5 table, §7 general rule), then here §1, §2, Diagram 2, §4 with the sign table, §6 table, §9 (≈ 3 pages), then the delta half from [[NN-U3-05 Delta Learning Rule]]. Worked full answer: [[GU T-11680 Units III-IV (Q6-Q9)]].
> 3. *"Explain Hebbian learning with discrete and continuous activation functions."* → §2, Diagram 2, §4, §6, §7 with Diagram 4 and the discrete vs continuous table, §9 with the growth table, §10.
> 4. *"Compare Hebbian learning with the other learning rules."* → §2, §4, §12 table, then Part C of [[NN-U3-01 Learning and Types of Learning]].

**Likely questions [predicted]:** "State and explain the Hebbian learning rule. Apply it to the given data for one cycle." · "Explain Hebbian learning with discrete and continuous activation functions." · Part of "Explain the various learning rules" (14 marks). (The predicted ones are not from a real GU paper.) · **Asked:** "Compare and contrast different learning rules in neural networks: Hebbian Learning, Perceptron Learning, Correlation Learning, Delta Learning, and Competitive Learning (Winner-Take-All) with their mathematical weight update formulations and supervisory paradigms." [Pre-University 21-11-2026, Q7(a), 7 marks] (full answer in [[NN-U3-01 Learning and Types of Learning]] Part C)

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction (Hebb's postulate) · Diagram 1 (synapse picture) · Definition (boxed) |
| 2 | Diagram 2 (neuron with Hebbian update) · the rule in formula form · sign table |
| 3 | Why weights become correlations (short derivation) · algorithm · Diagram 3 (flowchart) |
| 4 | Worked numerical 1: discrete (sgn) activation, step by step + table |
| 5 | Worked numerical 2: continuous activation table · Diagram 4 (sgn vs sigmoid graph) · discrete vs continuous table |
| 6 | Link to the Hebb net · Diagram 5 (trained AND neuron) · characteristics |
| 7 | Weight-growth table · Diagram 6 (‖w‖ vs cycles) · advantages/limitations table |
| 7½–8 | Applications · comparison with other rules · conclusion |

### 1. Introduction
- Learning rules decide how weights change. The oldest and simplest one comes from neuroscience, not from mathematics.
- **Hebb's postulate (1949, *The Organization of Behavior*):** "When an axon of cell A is near enough to excite cell B and repeatedly or persistently takes part in firing it, some growth process or metabolic change takes place in one or both cells such that A's efficiency, as one of the cells firing B, is increased."
- In plain words: if the **input neuron** (pre-synaptic) and the **output neuron** (post-synaptic) are active together, the connection between them is strengthened.
- Translated into an ANN: the weight change is proportional to the **product** of the input signal and the output signal — a **correlation** between them.
- Because the output used is the neuron's own, not a teacher's, Hebbian learning is **unsupervised**.

> [!example] ✏️ Draw this — Diagram 1: Hebb's postulate at a synapse
> *Label:* cell A (pre-synaptic, input x), cell B (post-synaptic, output o), the synapse (weight w), "fire together → w increases".
~~~
      CELL A  (pre-synaptic)                     CELL B  (post-synaptic)
    ┌────────┐        axon                      ┌────────┐
    │  soma  │━━━━━━━━━━━━━━━━━━━━━━━► ▐ synapse ▌│  soma  │━━━► B fires
    └────────┘   A fires: input x           w    └────────┘     output o
    A and B active TOGETHER, again and again  ──►  synapse grows  ──►  w ↑
    ANN form:  Δw = c · o · x   (product of the signals at the two ends)
~~~

### 2. Definition (draw a box around it)
> [!note] Definition
> The **Hebbian learning rule** changes each weight in proportion to the product of the input it carries and the neuron's actual output: **Δwᵢ = c · oᵢ · x**, i.e. **Δwᵢⱼ = c · oᵢ · xⱼ**, with **oᵢ = f(wᵢᵀx)**. The learning signal is **r = oᵢ**. It needs no desired output, so it is an **unsupervised, feedforward** learning rule. Weights are usually started at **small random values around zero**.

### 3. Diagram 2 — Neuron trained by the Hebbian rule
> [!example] ✏️ Draw this in the exam — Diagram 2: neuron trained by the Hebbian rule
> *Label:* inputs x₁…xₙ, weights wᵢⱼ, Σ, f, output oᵢ, learning block Δw = c·o·x, "no teacher".
~~~
   x₁ ──(wᵢ₁)──┐
   x₂ ──(wᵢ₂)──┼──► [ Σ  netᵢ = wᵢᵀx ] ──► [ f ] ──► oᵢ ──┬──► output
    ⋮           │                                            │
   xₙ ──(wᵢₙ)──┘                                            │  r = oᵢ
        ▲                                                    ▼
        │                 ┌──────────────────────────────────────┐
        └─────────────────│  Δwᵢ = c · oᵢ · x   (no teacher, no d) │◄── x
                          └──────────────────────────────────────┘
~~~
Explain under it (3 lines): the output is fed back only to the learning block, not as a target; each weight changes by c × output × its own input; no desired output enters anywhere.

### 4. The rule in formula form
- Weight update for neuron i, input j: **wᵢⱼ(new) = wᵢⱼ(old) + c · oᵢ · xⱼ**
- Vector form: **wᵢ(t+1) = wᵢ(t) + c · f(wᵢᵀx) · x**
- **c** = learning constant (positive). **f** can be:
  - **Discrete (bipolar binary):** o = sgn(net) = +1 if net > 0, −1 if net < 0 — the change is then simply **± c·x**.
  - **Continuous (bipolar sigmoid):** o = 2/(1 + e^(−λ·net)) − 1 — the change is a fraction of x, larger when the neuron is sure (|net| large).
- **Simplest (activity product) form** used in Hebb nets: Δwᵢ = xᵢ · y (Sivanandam). In the supervised Hebb net of Unit II, y is set equal to the **target** t — which is really the correlation rule (Topic 4).

**What the sign of xⱼ·oᵢ means (bipolar)**

| Input xⱼ | Output oᵢ | Product | Effect on wᵢⱼ |
|---|---|---|---|
| + | + | + | increases (fire together → wire together) |
| − | − | + | increases (both "off" together also correlated) |
| + | − | − | decreases |
| − | + | − | decreases |

This table is why bipolar values are preferred: with binary (0/1) data, when either signal is 0 the weight never changes, so "both off" or "input on, output off" teach nothing.

#### 4.1 Why the weights become correlations (short derivation, for extra marks)
1. Start from w(0) ≈ 0 and show the P training patterns once with constant c. Adding up the changes gives **w = c Σₚ oₚ xₚ**, so each weight is **wⱼ = c Σₚ oₚ xₚⱼ**: the sum of (output × input j) over the data, an unnormalised **correlation** between input j and the output.
2. For a linear neuron, o = wᵀx, so Δw = c x (xᵀw) = c (x xᵀ) w. Averaged over the data, **E[Δw] = c R w**, where **R = E[x xᵀ]** is the input correlation matrix.
3. R is positive semi-definite, so the length of w changes by d‖w‖²/dt = 2c wᵀRw ≥ 0: **‖w‖ can never shrink**. This is the mathematical form of the "unbounded growth" problem.
4. The direction of w turns towards the eigenvector of R with the largest eigenvalue (the main direction of variation of the data). Oja's rule adds normalisation so that ‖w‖ stays 1 and w settles exactly on that direction (principal component analysis).

### 5. Algorithm (training)
1. **Initialise** weights to small random values (or zero for the Hebb net), choose c.
2. **Present** an input vector x.
3. **Compute** net = wᵀx and the output o = f(net).
4. **Update** every weight: w ← w + c · o · x.
5. **Repeat** steps 2–4 for each input in the training set (one pass = one cycle/epoch).
6. **Stop** after a fixed number of cycles (the rule has no error to check, so there is no natural stopping point).

> [!example] ✏️ Draw this in the exam — Diagram 3: flowchart of Hebbian training
> *Label:* start (small random w, c), present x, compute o, update w, "cycles done?" loop.
~~~
   ┌─────────────────────────────┐
   │ Start: small random w, set c │
   └──────────────┬──────────────┘
                  ▼
   ┌─────────────────────────────┐
   │ Present next input x        │◄───────────────┐
   └──────────────┬──────────────┘                │
                  ▼                               │
   ┌─────────────────────────────┐                │
   │ net = wᵀx ;  o = f(net)     │                │
   └──────────────┬──────────────┘                │
                  ▼                               │
   ┌─────────────────────────────┐                │
   │ w = w + c · o · x           │                │
   └──────────────┬──────────────┘                │
                  ▼                               │
          ┌───────────────┐   no                  │
          │ cycles done?  │───────────────────────┘
          └───────┬───────┘
                  ▼ yes
                STOP
~~~

### 6. Worked numerical 1 — discrete bipolar activation (Zurada's example)
**Given:** initial weights **w¹ = [1, −1, 0, 0.5]**, c = 1, f = sgn (bipolar binary). Inputs:
**x₁ = [1, −2, 1.5, 0]**, **x₂ = [1, −0.5, −2, −1.5]**, **x₃ = [0, 1, −1, 1.5]**. Apply one cycle.

**Step 1 — input x₁**
- net¹ = w¹ᵀx₁ = (1)(1) + (−1)(−2) + (0)(1.5) + (0.5)(0) = 1 + 2 + 0 + 0 = **3**
- o = sgn(3) = **+1**
- w² = w¹ + 1·(+1)·x₁ = [1, −1, 0, 0.5] + [1, −2, 1.5, 0] = **[2, −3, 1.5, 0.5]**

**Step 2 — input x₂**
- net² = (2)(1) + (−3)(−0.5) + (1.5)(−2) + (0.5)(−1.5) = 2 + 1.5 − 3 − 0.75 = **−0.25**
- o = sgn(−0.25) = **−1**
- w³ = w² − x₂ = [2, −3, 1.5, 0.5] − [1, −0.5, −2, −1.5] = **[1, −2.5, 3.5, 2]**

**Step 3 — input x₃**
- net³ = (1)(0) + (−2.5)(1) + (3.5)(−1) + (2)(1.5) = 0 − 2.5 − 3.5 + 3 = **−3**
- o = sgn(−3) = **−1**
- w⁴ = w³ − x₃ = [1, −2.5, 3.5, 2] − [0, 1, −1, 1.5] = **[1, −3.5, 4.5, 0.5]**

| Step | Input | net = wᵀx | o = sgn(net) | New w = w + o·x |
|---|---|---|---|---|
| 1 | x₁ | 3 | +1 | [2, −3, 1.5, 0.5] |
| 2 | x₂ | −0.25 | −1 | [1, −2.5, 3.5, 2] |
| 3 | x₃ | −3 | −1 | **[1, −3.5, 4.5, 0.5]** |

> [!success] Answer
> After one cycle, **w⁴ = [1, −3.5, 4.5, 0.5]**. Look at: with sgn activation each step just adds or subtracts the whole input vector (c = 1).

### 7. Worked numerical 2 — continuous bipolar activation (same data)
**Given:** same w¹, x₁, x₂, x₃, c = 1, f(net) = 2/(1 + e^(−net)) − 1 (λ = 1).

| Step | Input | net = wᵀx | o = f(net) | Δw = o·x | New w |
|---|---|---|---|---|---|
| 1 | x₁ | 3 | 0.9051 | [0.9051, −1.8103, 1.3577, 0] | [1.9051, −2.8103, 1.3577, 0.5] |
| 2 | x₂ | −0.1551 | −0.0774 | [−0.0774, 0.0387, 0.1548, 0.1161] | [1.8277, −2.7716, 1.5126, 0.6161] |
| 3 | x₃ | −3.3600 | −0.9329 | [0, −0.9329, 0.9329, −1.3993] | **[1.8277, −3.7044, 2.4454, −0.7832]** |

How to show step 1 in the exam: o = 2/(1 + e⁻³) − 1 = 2/1.0498 − 1 = 0.9051; Δw = 0.9051 × [1, −2, 1.5, 0].
Look at: in step 2 net is close to 0, so o is small (−0.0774) and the weights hardly change — the continuous rule changes weights a lot only when the neuron's response is strong. (All values computed and checked with Python.)

> [!example] ✏️ Draw this — Diagram 4: discrete vs continuous activation in the example
> *Label:* sgn step (dashed), bipolar sigmoid (smooth S), the three points of the continuous example with their (net, o) values.
~~~
            o
        +1 ─┤            ┌ ─ ─ ─ ─ ─ ─   sgn(net): jumps from −1 to +1 at net = 0
            │          ╱ ● (3, 0.9051)        → big step, Δw ≈ 0.9 x₁
            │        ╱
         0 ─┼──────●───────────────── net
            │    ╱  (−0.1551, −0.0774)        → tiny step, almost no learning
            │  ╱
        −1 ─┤●─ ─ ─ ┘
            (−3.36, −0.9329)                  → big step, Δw ≈ −0.93 x₃
             −3      0       3
~~~

| Basis | Discrete (sgn) Hebbian | Continuous (bipolar sigmoid) Hebbian |
|---|---|---|
| Output o | Exactly +1 or −1 | Any value between −1 and +1 |
| Size of Δw | Always the whole input, ± c·x | c·o·x: small when net ≈ 0 |
| Step 2 of the example | net = −0.25 → full step −x₂ | net = −0.1551 → o = −0.0774, tiny step |
| Weights after one cycle | [1, −3.5, 4.5, 0.5] | [1.8277, −3.7044, 2.4454, −0.7832] |
| Behaviour | Crude; every input changes w fully | Graded; learns in proportion to how sure the neuron is |

### 8. Link to the Hebb net (Unit II)
- In the **Hebb net**, the same idea is used with the **target** as the output: Δwᵢ = xᵢ·t, Δb = t, starting from zero, one pass.
- For the **bipolar AND** function this gives **(w₁, w₂, b) = (2, 2, −2)**; for **bipolar OR**, **(2, 2, 2)** (see [[NN-U2 - Quick Revision]]).
- Strictly, because t is a teacher's value, this is the **correlation rule** (Topic 4); Zurada's pure Hebbian rule uses the neuron's own output o.

> [!example] ✏️ Draw this — Diagram 5: the Hebb net trained for bipolar AND
> *Label:* inputs x₁, x₂, bias input 1, weights 2, 2, −2, Σ, step f, output y, and the four checks.
~~~
   x₁ ──( w₁ = 2 )──┐
                    ├──► Σ : y_in = 2x₁ + 2x₂ − 2 ──► f (bipolar step) ──► y
   x₂ ──( w₂ = 2 )──┤
   1  ──( b = −2 )──┘
   check: (1, 1) → y_in = 2 → +1 ; (1, −1) → −2 → −1 ; (−1, 1) → −2 → −1 ; (−1, −1) → −6 → −1
~~~

### 9. Characteristics / properties
1. **Unsupervised:** uses only input and actual output; no desired output.
2. **Local:** each weight change depends only on the two signals at its own connection.
3. **Correlational:** the weight ends up proportional to how often input and output are active together, so frequent input patterns dominate.
4. **Positive feedback:** a larger weight gives a larger output, which gives a larger change → **weights grow without bound** if the rule runs long.
5. **Order-dependent:** the final weights depend on the order in which inputs are shown (the output at each step depends on the current weights).
6. **Biologically plausible:** it matches the observed strengthening of synapses (long-term potentiation).

**Weight growth in numbers.** Running the same example for three cycles (c = 1, computed in Python) shows property 4 directly:

| After | w, discrete (sgn) | ‖w‖ | w, continuous (sigmoid) | ‖w‖ |
|---|---|---|---|---|
| Start | [1, −1, 0, 0.5] | 1.5 | [1, −1, 0, 0.5] | 1.5 |
| Cycle 1 | [1, −3.5, 4.5, 0.5] | 5.8095 | [1.8277, −3.7044, 2.4454, −0.7832] | 4.8638 |
| Cycle 2 | [1, −6, 9, 0.5] | 10.8743 | [2.3515, −6.4663, 5.8978, −1.5688] | 9.1971 |
| Cycle 3 | [1, −8.5, 13.5, 0.5] | 15.9922 | [2.3669, −8.974, 10.3669, −1.5919] | 14.0051 |

In the discrete case the outputs repeat (+1, −1, −1) every cycle, so each cycle adds the same vector x₁ − x₂ − x₃ = [0, −2.5, 4.5, 0]: the weights never settle.

> [!example] ✏️ Draw this — Diagram 6: unbounded growth of the weight vector
> *Label:* axes (‖w‖, cycles), the four plotted values, "keeps rising, never settles".
~~~
    ‖w‖
     16 ┤                                  ● 15.99  (cycle 3)
        │
     11 ┤                       ● 10.87  (cycle 2)
        │
      6 ┤            ● 5.81  (cycle 1)
        │
    1.5 ┤ ● start
        └─┬──────────┬──────────┬──────────┬─── cycles
          0          1          2          3
     discrete Hebbian: about +5 per cycle, no limit (no error to stop it)
~~~

### 10. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Very simple; one multiplication per weight | Weights can grow without limit (unstable) unless normalised or decayed |
| Needs no teacher or labelled data | No error is checked, so it cannot learn a given input–output mapping |
| Local and biologically plausible | Only learns correlations; fails for patterns that are not linearly independent |
| One-shot storage for associative memories | With binary (0/1) data many cases cause no learning — bipolar needed |
| Basis of many later rules (correlation, outer product, Oja) | Result depends on presentation order |

**Fix for unbounded growth (mention for extra marks):** add a forgetting (decay) term, Δw = c·o·x − γ·w, or normalise the weight vector after each step (Oja's rule). These are outside the syllabus; one line is enough.

### 11. Applications
- **Associative memories:** the Hebb / outer-product rule stores pattern pairs (Unit IV).
- **Hebb nets:** simple logic functions like AND and OR (Unit II).
- **Feature extraction:** Hebbian-type rules find the main direction of variation in data (principal component analysis networks).
- **Models of biological learning and memory.**

### 12. Comparison with other rules (always include a table)

| Basis | Hebbian | Correlation | Perceptron |
|---|---|---|---|
| Learning signal r | o (actual output) | d (desired output) | d − o (error) |
| Δw | c·o·x | c·d·x | c(d − o)x |
| Type | Unsupervised | Supervised | Supervised |
| Initial weights | Small random ≈ 0 | 0 | Any |
| Changes when correct? | Yes, always | Yes, always | No — only on error |
| Main use | Correlation, feature discovery | Associative memory | Linear classification |

### 13. Conclusion
- The Hebbian rule turns Hebb's biological postulate into Δw = c·o·x: strengthen the connection between signals that are active together.
- It is unsupervised, local and simple, and it underlies associative memories and the Hebb net.
- Its weakness — unbounded weight growth and no error checking — led to the supervised error-correcting rules that follow: perceptron, delta and backpropagation.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "State and explain the Hebbian learning rule. Apply it for one cycle to w¹ = [1, −1, 0, 0.5] with inputs x₁ = [1, −2, 1.5, 0], x₂ = [1, −0.5, −2, −1.5], x₃ = [0, 1, −1, 1.5] (c = 1, bipolar binary activation)." [predicted] · The Hebbian part of [Pre-University 21-11-2026, Q7(a)] (compare learning rules) is answered by §2–§4 and §8 below.

*Page plan: Page 1: introduction with Hebb's postulate, Diagram 1 (synapse), definition, Diagram 2 (neuron with Hebbian update) · Page 2: the rule in formula form, sign table, algorithm with Diagram 3 (flowchart) · Page 3: worked numerical, full working and table, boxed answer · Page 3½–4: advantages and limitations, comparison with other rules, conclusion.*

### 1. Introduction
The oldest learning rule comes from neuroscience. Hebb's postulate (1949) says that when neuron A repeatedly takes part in firing neuron B, the A→B connection becomes stronger: "fire together, wire together". In an ANN this means the weight change is proportional to the **product** of the input signal and the output signal. Because the neuron's own output is used, not a teacher's target, Hebbian learning is **unsupervised**.

> [!example] ✏️ Draw this (Diagram 1: Hebb's postulate)
> *Label:* cell A (input x), synapse (w), cell B (output o), "fire together → w ↑".
~~~
   CELL A ━━━━ axon ━━━━► ▐ synapse w ▌ CELL B ━━► fires
   (input x)                             (output o)
   A and B active together, repeatedly ──► w increases ──► Δw = c · o · x
~~~

### 2. Definition
> [!note] Definition
> The **Hebbian learning rule** changes each weight in proportion to the product of the input it carries and the neuron's actual output: **Δwᵢⱼ = c · oᵢ · xⱼ**, with **oᵢ = f(wᵢᵀx)**. The learning signal is **r = oᵢ**. It needs no desired output, so it is an **unsupervised, feedforward** rule; weights usually start at small random values near zero.

> [!example] ✏️ Draw this (Diagram 2: neuron with Hebbian update)
~~~
   x₁ ──(wᵢ₁)──┐
   x₂ ──(wᵢ₂)──┼──► [ Σ  netᵢ = wᵢᵀx ] ──► [ f ] ──► oᵢ ──┬──► output
   xₙ ──(wᵢₙ)──┘                                          │ r = oᵢ
        ▲                                                  ▼
        └──────────── Δwᵢ = c · oᵢ · x   (no teacher) ◄─── x
~~~

### 3. The rule in formula form
- **wᵢⱼ(new) = wᵢⱼ(old) + c · oᵢ · xⱼ**; vector form **wᵢ(t+1) = wᵢ(t) + c · f(wᵢᵀx) · x**.
- **Discrete** f = sgn: o = ±1, so the change is simply ±c·x.
- **Continuous** f = bipolar sigmoid 2/(1 + e^(−net)) − 1: the change is a fraction of x, large only when |net| is large.

| Input xⱼ | Output oᵢ | Product | Effect on wᵢⱼ |
|---|---|---|---|
| + | + | + | Increases (fire together, wire together) |
| − | − | + | Increases (both "off" together) |
| + | − | − | Decreases |
| − | + | − | Decreases |

With binary (0/1) data a zero signal gives no change, so bipolar values are preferred.

### 4. Algorithm
1. Initialise small random weights; choose c.
2. Present an input x; compute net = wᵀx and o = f(net).
3. Update w ← w + c · o · x.
4. Repeat for every input (one cycle); stop after a fixed number of cycles (there is no error to check).

> [!example] ✏️ Draw this (Diagram 3: flowchart)
~~~
  START: small random w, c ──► present x ──► net = wᵀx ; o = f(net)
                                  ▲                     │
                                  │                     ▼
                                  └── cycles done? no ◄── w = w + c·o·x
                                         │ yes
                                         ▼
                                        STOP
~~~

### 5. Worked numerical (discrete bipolar activation, c = 1)
**Given:** w¹ = [1, −1, 0, 0.5]; x₁ = [1, −2, 1.5, 0], x₂ = [1, −0.5, −2, −1.5], x₃ = [0, 1, −1, 1.5]; o = sgn(net).

**Step 1 (x₁):** net = (1)(1) + (−1)(−2) + (0)(1.5) + (0.5)(0) = **3** → o = +1 → w² = w¹ + x₁ = **[2, −3, 1.5, 0.5]**.
**Step 2 (x₂):** net = (2)(1) + (−3)(−0.5) + (1.5)(−2) + (0.5)(−1.5) = 2 + 1.5 − 3 − 0.75 = **−0.25** → o = −1 → w³ = w² − x₂ = **[1, −2.5, 3.5, 2]**.
**Step 3 (x₃):** net = (1)(0) + (−2.5)(1) + (3.5)(−1) + (2)(1.5) = **−3** → o = −1 → w⁴ = w³ − x₃ = **[1, −3.5, 4.5, 0.5]**.

| Step | Input | net = wᵀx | o = sgn(net) | New w = w + o·x |
|---|---|---|---|---|
| 1 | x₁ | 3 | +1 | [2, −3, 1.5, 0.5] |
| 2 | x₂ | −0.25 | −1 | [1, −2.5, 3.5, 2] |
| 3 | x₃ | −3 | −1 | [1, −3.5, 4.5, 0.5] |

> [!success] Answer
> After one cycle **w⁴ = [1, −3.5, 4.5, 0.5]**. With sgn activation each step adds or subtracts the whole input vector.

**Continuous version (same data, bipolar sigmoid):** step 1 gives o = 2/(1 + e⁻³) − 1 = 0.9051 and w = [1.9051, −2.8103, 1.3577, 0.5]; the final weights are [1.8277, −3.7044, 2.4454, −0.7832].

### 6. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Very simple: one multiplication per weight | Weights can grow without limit (positive feedback) |
| Needs no teacher or labelled data | No error check; cannot learn a given mapping |
| Local and biologically plausible | Result depends on the order of inputs |
| Basis of associative memories | Binary (0/1) data often gives no learning |

### 7. Applications
Associative memories (outer-product storage, Unit IV), the Hebb net for AND and OR (Unit II), feature extraction (principal-component networks) and models of biological learning.

### 8. Comparison with other rules

| Basis | Hebbian | Correlation | Perceptron |
|---|---|---|---|
| Learning signal r | o (actual output) | d (desired output) | d − o (error) |
| Δw | c·o·x | c·d·x | c(d − o)x |
| Type | Unsupervised | Supervised | Supervised |
| Changes when correct? | Yes | Yes | No |

### 9. Conclusion
The Hebbian rule turns Hebb's postulate into Δw = c·o·x: strengthen the connection between signals that are active together. It is unsupervised, local and simple, but its unbounded weight growth and lack of error checking led to the error-correcting perceptron and delta rules.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker: **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) State the Hebbian learning rule.
**Statement.** The **Hebbian learning rule** changes each weight in proportion to the product of its input and the neuron's actual output: **Δwᵢⱼ = c · oᵢ · xⱼ**, where oᵢ = f(wᵢᵀx) and c is a positive learning constant. In Zurada's general form the learning signal is **r = oᵢ**.

**Explanation.** It is the mathematical form of Hebb's postulate (1949): when the input (pre-synaptic) and output (post-synaptic) neurons are active together, the connection between them is strengthened. If the input and output have the same sign the product is positive and the weight grows; if they have opposite signs it shrinks. Because no desired output is used, the rule is **unsupervised**. With sgn activation the change is just ±c·x; with a sigmoid it is a fraction of x.

~~~
   x ──(w)──► Σ ──► f ──► o
         ▲                │
         └── Δw = c·o·x ◄─┘     (no target d anywhere)
~~~

**Key points.**
- Unsupervised, local and feedforward.
- Weights start at small random values near 0.
- Weight change happens on every input, right or wrong.
- Without decay, weights can grow without bound.

**Example.** w¹ = [1, −1, 0, 0.5], x₁ = [1, −2, 1.5, 0], c = 1, sgn: net = 3, o = +1, so w² = w¹ + x₁ = [2, −3, 1.5, 0.5].

**Conclusion.** Hebbian learning strengthens connections between co-active units: Δw = c·o·x.

### (b) Why are bipolar values preferred in Hebbian learning?
**Answer in one line.** Because the weight change is a **product** x·o, any zero in a binary (0/1) signal makes **Δw = 0**, so many situations teach nothing; with bipolar (+1/−1) values every combination changes the weight, either up or down.

**Explanation.** With binary data, when the input is 0 or the output is 0, the product is 0, so the cases "both off", "input on, output off" and "input off, output on" never change the weight. The network can only increase weights and never learns that two signals are anti-correlated. With bipolar data, "both off" (−1 × −1 = +1) strengthens the weight, and opposite signs (+1 × −1 = −1) weaken it, so the weight measures the true correlation.

| Input | Output | Binary product | Bipolar product |
|---|---|---|---|
| on | on | 1 × 1 = 1 (increase) | +1 × +1 = +1 (increase) |
| off | off | 0 × 0 = 0 (no change) | −1 × −1 = +1 (increase) |
| on | off | 1 × 0 = 0 (no change) | +1 × −1 = −1 (decrease) |
| off | on | 0 × 1 = 0 (no change) | −1 × +1 = −1 (decrease) |

**Key points.**
- Binary data: weights can only grow; three of four cases are ignored.
- Bipolar data: weights can grow or shrink, so they track correlation.
- The same reason makes the Hebb net (Unit II) use bipolar AND/OR.

**Example.** For binary AND the Hebb net ends at (1, 1, 1) and outputs 1 for every input (3 rows wrong); for bipolar AND it ends at (2, 2, −2) and all 4 rows are correct.

**Conclusion.** Bipolar values let every input-output pair teach the network something.

### (c) What are the limitations of the Hebbian rule?
**Context.** The Hebbian rule Δw = c·o·x is simple and biologically plausible, but because it only multiplies signals and never checks an error, it has several weaknesses.

**Explanation of the main limitations.**
1. **Unbounded weight growth:** a larger weight gives a larger output, which gives a larger change. This positive feedback makes the weights grow without limit if training continues, unless a decay term (Δw = c·o·x − γw) or normalisation (Oja's rule) is added.
2. **No error correction:** there is no desired output, so the rule cannot learn a specified input-output mapping; it only records correlations.
3. **Order dependence:** each output depends on the current weights, so the final weights depend on the order in which inputs are shown.
4. **Binary data problem:** zero signals give no change, so bipolar data is needed.
5. **Crosstalk:** when stored patterns are not orthogonal, they interfere in associative memories.

| Limitation | Cause | Remedy |
|---|---|---|
| Weights blow up | Positive feedback | Decay term or normalisation |
| Cannot learn a mapping | No target or error | Use perceptron or delta rule |
| No learning from zeros | Product with 0 | Bipolar data |

~~~
   larger w ──► larger o ──► larger Δw = c·o·x ──► larger w ...  (runaway)
~~~

**Example.** In Zurada's example the weight w₃ goes 0 → 1.5 → 3.5 → 4.5 in one cycle and would keep growing in further cycles.

**Conclusion.** The Hebbian rule is unstable and cannot correct errors, which is why error-correcting rules were developed.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Postulate + definition + diagram + formula + sign table + full numerical + characteristics + table fills 7–8 pages for a 14-marker.

## Check your understanding
1. If the Hebbian rule runs for many cycles on the same data, what happens to ‖w‖ and why?
   *Hint:* Follow the loop w ↑ → o ↑ → Δw ↑.
2. In the continuous example, step 2 changed the weights very little. What about net caused this?
   *Hint:* net = −0.1551; what is the sigmoid output there?
3. Would showing x₃ first instead of x₁ give the same final weights? Why or why not?
   *Hint:* Each o depends on the current w.

> [!tip] Remember (last-minute)
> - Hebb 1949: fire together → wire together.
> - **Δw = c · o · x**, o = f(wᵀx); r = o; **unsupervised**; start small random.
> - Discrete example: net 3, −0.25, −3 → o = +1, −1, −1 → **w = [1, −3.5, 4.5, 0.5]**.
> - Continuous: o = 2/(1 + e^−net) − 1; step 1 o = 0.9051.
> - Weakness: unbounded growth, no error check. Hebb net (target as output) = correlation rule.

---
Previous: [[NN-U3-01 Learning and Types of Learning]] · Next: [[NN-U3-03 Perceptron Learning Rule]] · [[NN-U3 - Quick Revision]]
