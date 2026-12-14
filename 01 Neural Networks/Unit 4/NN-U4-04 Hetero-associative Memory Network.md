---
type: "topic"
subject: "Neural Networks"
unit: 4
syllabus_topics:
  - "Associative Memory Networks: Auto associative and Hetero associative memory and their architecture"
  - "Training (insertion) and testing (Retrieval) algorithm using Hebb rule and Outer Product rule"
priority: "P1 — very high"
past_paper_count: 3
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit IV · Topic 4: Hetero-associative Memory Network (exam-answer format)

*[outside prof's notes]: Sivanandam & Deepa ch. 4 (hetero-associative memory network: architecture, training and testing algorithms, example), Fausett ch. 3 (heteroassociative net, binary and bipolar examples), Zurada ch. 6 (linear associator)* · [[NN-U4 - Quick Revision]] · [[NN - Home]]

> [!danger] ⭐ PRIORITY 1: asked in the real GU university paper as a long answer, or in both papers. Study this first and write it at full length.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q9(a) Working of a hetero-associative memory network with an example [7]
> - PU Q8(b) Hetero-associative weight matrix and retrieval [7]
> - PU Q1(f) Auto vs hetero [2]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list.

---

## Part A — Understand it
**Builds on:** [[NN-U4-02 Hebb Rule and Outer Product Training]] · [[NN-U4-03 Auto-associative Memory Network]]

**The problem.** Often we don't want the same pattern back — we want a **different** pattern that belongs with it: an image and its label, a word and its translation, a symptom pattern and a diagnosis code. The two patterns may even have different lengths. We need a memory that maps an input pattern s to its partner t, and still does so when s is noisy.

**The core idea.** Store pairs of different patterns, s : t, with the same outer-product rule as before: **W = Σₚ sᵀ(p) t(p)**. Now W is n × m: rows correspond to input units, columns to output units. Recall is still y = f(xW). This is a **hetero-associative** memory ("hetero" = other).

**How it works inside.** Each output unit j receives y_inⱼ = Σᵢ xᵢwᵢⱼ. The weight wᵢⱼ counts how strongly input unit i co-occurred with output unit j over the stored pairs. So xW adds up, for each stored pair, (similarity of x to s(p)) × t(p). If x is most similar to the inputs of one class, that class's target gets the biggest push and survives the threshold.

**Why it works.** For a stored input s(k), s(k)W = (s(k)·s(k))t(k) + Σ_{p≠k}(s(k)·s(p))t(p). The first term is the right answer scaled by the pattern's own "length"; the rest is crosstalk. When different-class inputs do not overlap (dot product 0), crosstalk only comes from same-class pairs and helps rather than hurts — which is what happens in the standard example.

**Where it breaks.** If an input overlaps inputs of two different classes, both targets get votes and the output can be a mixture that was never stored. Binary data store less than bipolar data. And recall is one-directional: the net maps s → t, but recovering s from t needs another net — the motivation for BAM.

---

## Part B — 14-mark answer (about 7–8 pages)

> [!tip] Exam focus
> **(a) Asked in the real papers:** GU Q9(a) "Explain the working of a Hetero-associative Memory Network with an example." [7] · PU Q8(b) hetero-associative W by the Hebbian/outer-product rule for A1 = [1, −1, 1] → B1 = [1, −1], A2 = [−1, 1, −1] → B2 = [−1, 1], and retrieval of A1 [7] · PU Q1(f) auto vs hetero [2].
> **(b) Likely 14-mark variants and (c) what to write, in order:**
> 1. *"Explain the architecture, training and testing algorithms of a hetero-associative network with an example."* → the whole of Part B, §1–§13.
> 2. *"Explain the working of a hetero-associative memory network with an example"* (GU Q9a, asked for 7; as a 14-marker) → §1, §2, Diagram 1, §4–§5 with Diagram 2, §5A with Diagram 3 and the trace table, §6, §7 with Diagrams 4–5, §8, §13. As the 7-mark half of GU Q9 (split 7 + 7): Part C of this note, plus Part C of [[NN-U4-03 Auto-associative Memory Network]] for Q9(b). Worked full answer: [[GU T-11680 Units III-IV (Q6-Q9)]].
> 3. *"Compute W for the given pairs and test retrieval."* (PU Q8b) → §2, Diagram 1, §4, §5, §8A in full (or Part C), then §7 or §8 as a second example if time allows.
> 4. *"Compare hetero-associative memory with auto-associative memory and BAM."* → §2, Diagram 1, §9 with Diagram 7, §12 tables, one test row from §7.

**Likely questions [predicted]:** "Explain the architecture, training and testing algorithms of a hetero-associative memory network with an example." · "Train a hetero-associative network for the given pairs and test it." (The predicted ones are not from a paper.)

**Asked in the real pre-university paper:** "Explain Hetero-Associative Memory. Given input-target training pairs: A1 = [1, −1, 1], B1 = [1, −1] and A2 = [−1, 1, −1], B2 = [−1, 1], compute the collective weight matrix W using the Hebbian/Outer product rule and test retrieval for input pattern A1." [Pre-University 21-11-2026, Q8(b), 7 marks] · "Define Auto-associative memory and distinguish it from Hetero-associative memory." [Pre-University 21-11-2026, Q1(f), 2 marks; answered in [[NN-U4-01 Associative Memory and Its Types]] Part D (b)].

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (architecture) with points |
| 2 | Training and testing algorithms · Diagram 2 (training and testing flowcharts) |
| 3 | How the network works (step by step) · Diagram 3 (one recall traced through the net) · trace table |
| 4 | Why recall works (signal + crosstalk) · worked numerical 1 (binary): Diagram 4 (W), testing table |
| 5 | Diagram 5 (association map, incl. the spurious mixed input) · signal/crosstalk check · answer box |
| 6 | Worked numerical 2 (bipolar, noisy tests): Diagram 6 (W) and table · worked numerical 3 (PU pairs) |
| 7 | Characteristics · Diagram 7 (hetero vs BAM) · advantages/limitations table |
| 7½–8 | Applications · comparison tables · conclusion |

### 1. Introduction
A hetero-associative memory network stores associations between pairs of **different** patterns. When an input pattern is presented, it produces the output pattern associated with it, even when the input is somewhat noisy. Input and output layers may have different numbers of units. Like the auto-associative net, it is a single-layer feedforward network whose weights are found in one pass by the Hebb or outer-product rule.

The everyday picture is recalling a person's name when you see their face: the cue (a face) and the recalled item (a name) are different kinds of pattern, and a slightly different view of the face still brings back the same name. An auto-associative memory would instead return the cleaned-up face itself.

### 2. Definition (draw a box around it)
> [!note] Definition
> A **hetero-associative memory network** is a single-layer feedforward associative memory that stores P pairs s(p) : t(p) of **different** patterns, s with n components and t with m. Its n × m weight matrix is **W = Σₚ sᵀ(p) t(p)** (Hebb / outer-product rule), and for a test input x it recalls **y = f(xW)**, the target associated with the stored input most similar to x.

### 3. Diagram 1 — Architecture
> [!example] ✏️ Draw this in the exam
> *Label:* n input units X, m output units Y (n ≠ m allowed), weights wᵢⱼ (n × m), "s : t".
~~~
      INPUT LAYER (n units)                    OUTPUT LAYER (m units)
   x₁ ──[X₁]──┬──────── w₁₁ ──────────────────► [Y₁] ──► y₁
              │╲─────── w₁ₘ ──────╲
   x₂ ──[X₂]──┼─╲───── wᵢⱼ ────────╲──────────► [Y₂] ──► y₂
    ⋮          │  ╲                  ╲            ⋮
   xₙ ──[Xₙ]──┴──────── wₙₘ ──────────────────► [Yₘ] ──► yₘ
   every input unit is connected to every output unit; n and m can differ
~~~
Points under the diagram: single layer of weights; n inputs, m outputs; W is n × m (not symmetric); step activation at the outputs; no feedback.

### 4. Training algorithm
- **Step 0:** initialise weights to zero, wᵢⱼ = 0 (i = 1 … n, j = 1 … m).
- **Step 1:** for each pair s : t, do Steps 2–4.
- **Step 2:** set input activations xᵢ = sᵢ.
- **Step 3:** set output activations yⱼ = tⱼ.
- **Step 4:** **wᵢⱼ(new) = wᵢⱼ(old) + xᵢyⱼ**. (Matrix form: W = Σ sᵀt.)

### 5. Testing algorithm
- **Step 0:** take the trained W.
- **Step 1:** for each test vector x, do Steps 2–4.
- **Step 2:** set the input activations to x.
- **Step 3:** compute **y_inⱼ = Σᵢ xᵢwᵢⱼ** (j = 1 … m).
- **Step 4:** activation — binary: yⱼ = 1 if y_inⱼ > 0, else 0; bipolar: yⱼ = 1 if y_inⱼ > 0, −1 if < 0 (0 = undecided).

> [!example] ✏️ Draw this — Diagram 2: training and testing flowcharts
> *Label:* left: W = 0, wᵢⱼ += sᵢtⱼ for each pair, W = Σ sᵀt; right: test x, y_in = xW, f, loop over tests.
~~~
   TRAINING                                     TESTING
   W = 0                                        W from training
     │                                            │
     ▼                                            ▼
   next pair s : t  ◄───┐                       next test x  ◄───────┐
     │                  │                         │                   │
     ▼                  │                         ▼                   │
   wᵢⱼ += sᵢ · tⱼ       │                       y_inⱼ = Σᵢ xᵢ wᵢⱼ     │
     │                  │                         │                   │
     ▼          no      │                         ▼                   │
   last pair? ──────────┘                       yⱼ = f(y_inⱼ)          │
     │ yes                                        │           no      │
     ▼                                            ▼                   │
   W = Σ sᵀ(p) t(p) ───────────────────────►   last x? ──────────────┘
                                                  │ yes → STOP
~~~

### 5A. How the network works, step by step
The working has two stages. In the **storage stage**, every pair writes into the weights: weight wᵢⱼ grows by sᵢtⱼ, so after all pairs **wᵢⱼ counts how often input component i was on when output component j was on** (with bipolar data: how often they agreed minus how often they disagreed). In the **recall stage**, each output unit Yⱼ takes a **weighted vote** of the input: every active input xᵢ votes with the weight wᵢⱼ. Inputs that belonged to pairs whose target had tⱼ = 1 vote for "on"; inputs that belonged to other pairs vote nothing (binary) or vote "off" (bipolar). The unit switches on if the vote y_inⱼ is positive. Because all output units vote at the same time, one matrix product xW gives the whole recalled pattern.

> [!example] ✏️ Draw this — Diagram 3: one recall traced through the trained net
> *Label:* inputs x = (1 1 0 0), the weights 2, 1, 1, 2, the products on each link, y_in₁ = 3, y_in₂ = 0, the output (1 0).
~~~
   x = (1 1 0 0)
   x₁ = 1 ──[X₁]──( w₁₁ = 2 )──┐  1 × 2 = 2
                               ├──► Y₁ : y_in₁ = 2 + 1 = 3 > 0 ──► y₁ = 1
   x₂ = 1 ──[X₂]──( w₂₁ = 1 )──┘  1 × 1 = 1
   x₃ = 0 ──[X₃]──( w₃₂ = 1 )──┐  0 × 1 = 0
                               ├──► Y₂ : y_in₂ = 0 + 0 = 0   ──► y₂ = 0
   x₄ = 0 ──[X₄]──( w₄₂ = 2 )──┘  0 × 2 = 0
   output (1 0) = the target stored with s(2) = (1 1 0 0)   (other weights are 0)
~~~

| Output unit | x₁w₁ⱼ + x₂w₂ⱼ + x₃w₃ⱼ + x₄w₄ⱼ | y_inⱼ | yⱼ (1 if > 0) |
|---|---|---|---|
| Y₁ | (1)(2) + (1)(1) + (0)(0) + (0)(0) | 3 | 1 |
| Y₂ | (1)(0) + (1)(0) + (0)(1) + (0)(2) | 0 | 0 |

### 6. Why recall works — signal and crosstalk
For a stored input s(k):
**s(k)W = (s(k)·s(k)) t(k) + Σ_{p≠k} (s(k)·s(p)) t(p)**
- First term: the **signal** — the correct target, multiplied by a positive number.
- Second term: **crosstalk** — other targets, weighted by how much their inputs overlap with s(k).
- Recall is correct when the signal (plus crosstalk from pairs with the same target) outweighs the crosstalk from pairs with other targets.

**Where the formula comes from (three lines):** s(k)W = s(k) Σₚ sᵀ(p) t(p) = Σₚ (s(k) sᵀ(p)) t(p) = Σₚ (s(k) · s(p)) t(p), because s(k) sᵀ(p) is a 1 × 1 number, the dot product of the two inputs. Separating the term p = k gives the signal and the rest gives the crosstalk. If all stored inputs are mutually **orthogonal**, every crosstalk term is 0 and recall is perfect. With **binary** data the dot products are never negative, so every other pair adds its target with a non-negative weight and crosstalk can only switch extra outputs on; with **bipolar** data dissimilar inputs have negative dot products and push the output away from their targets, which is another reason bipolar coding works better.

### 7. Worked numerical 1 — binary pairs (Sivanandam)
**Pairs:** s(1) = (1 0 0 0) → (1 0) · s(2) = (1 1 0 0) → (1 0) · s(3) = (0 0 0 1) → (0 1) · s(4) = (0 0 1 1) → (0 1).

**Training** (each pair's outer product, then the sum — weight-by-weight working is in [[NN-U4-02 Hebb Rule and Outer Product Training]]):
> [!example] ✏️ Draw this — Diagram 4: the trained weight matrix (binary)
> *Label:* the 4 × 2 matrix and, beside each row, which pairs added to it.
~~~
           ┌ 2  0 ┐   row 1: pairs 1, 2 each add (1, 0)
   W  =    │ 1  0 │   row 2: pair 2 adds (1, 0)
           │ 0  1 │   row 3: pair 4 adds (0, 1)
           └ 0  2 ┘   row 4: pairs 3, 4 each add (0, 1)
~~~
**Testing**

| Test x | y_in = xW | y | Target | |
|---|---|---|---|---|
| (1 0 0 0) | (2, 0) | (1, 0) | (1, 0) | ✔ |
| (1 1 0 0) | (3, 0) | (1, 0) | (1, 0) | ✔ |
| (0 0 0 1) | (0, 2) | (0, 1) | (0, 1) | ✔ |
| (0 0 1 1) | (0, 3) | (0, 1) | (0, 1) | ✔ |
| (0 1 0 0) — new | (1, 0) | (1, 0) | — | associated with (1, 0) |
| (0 0 1 0) — new | (0, 1) | (0, 1) | — | associated with (0, 1) |

> [!example] ✏️ Draw this — Diagram 5: what the memory associates
> *Label:* the four stored inputs and two new ones with arrows to their codes; the mixed input (1 0 1 0) with a dashed arrow to the spurious code (1 1).
~~~
   INPUT PATTERNS (4 bits)                        OUTPUT CODES (2 bits)
   s(1)  (1 0 0 0) ─────────┐
   s(2)  (1 1 0 0) ─────────┼───────────────────►  (1 0)   class A
   new   (0 1 0 0) ─────────┘
   s(3)  (0 0 0 1) ─────────┐
   s(4)  (0 0 1 1) ─────────┼───────────────────►  (0 1)   class B
   new   (0 0 1 0) ─────────┘
   mixed (1 0 1 0)  ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─►  (1 1)   spurious: xW = (2, 1)
~~~
The mixed input shares a component with each class, so both output units receive a positive vote: (1 0 1 0)W = (2, 1) → (1, 1), a code that was never stored.

**Signal and crosstalk for s(2):** s(2)·s(1) = 1, s(2)·s(2) = 2, s(2)·s(3) = s(2)·s(4) = 0, so s(2)W = 1·(1, 0) + 2·(1, 0) + 0 + 0 = (3, 0). The only crosstalk comes from s(1), whose target is the same, so it helps.

> [!success] Answer
> **W = [ [2, 0], [1, 0], [0, 1], [0, 2]]**; all four training inputs recall their targets, and the unseen inputs (0 1 0 0) and (0 0 1 0) are associated with the class whose inputs they share. (Computed and checked with Python.)

### 8. Worked numerical 2 — the same pairs in bipolar form, with noisy tests
Convert 0 → −1: s(1) = (1 −1 −1 −1) → (1 −1) · s(2) = (1 1 −1 −1) → (1 −1) · s(3) = (−1 −1 −1 1) → (−1 1) · s(4) = (−1 −1 1 1) → (−1 1).
> [!example] ✏️ Draw this — Diagram 6: the bipolar weight matrix
> *Label:* the 4 × 2 matrix; note that column 2 = −column 1 because every target is (1, −1) or (−1, 1).
~~~
           ┌  4  −4 ┐
   W  =    │  2  −2 │        (W = Σ sᵀt with bipolar vectors)
           │ −2   2 │
           └ −4   4 ┘
~~~

| Test x | Situation | y_in = xW | y | |
|---|---|---|---|---|
| (1 −1 −1 −1) | s(1) | (8, −8) | (1, −1) | ✔ |
| (1 1 −1 −1) | s(2) | (12, −12) | (1, −1) | ✔ |
| (−1 −1 −1 1) | s(3) | (−8, 8) | (−1, 1) | ✔ |
| (−1 −1 1 1) | s(4) | (−12, 12) | (−1, 1) | ✔ |
| (−1 1 −1 −1) | s(2) with first entry wrong | (4, −4) | (1, −1) | ✔ |
| (0 1 0 −1) | s(2) with two entries missing | (6, −6) | (1, −1) | ✔ |

Bipolar coding gives larger margins (±8, ±12 instead of 2 or 3), and the net still recalls correctly with a mistaken or two missing entries. (Computed and checked with Python.) In the last row, the two remaining components (x₂ = 1, x₄ = −1) still carry votes of 2 and 4 for the first output, enough to decide it, because every weight in W is non-zero.

### 8A. Worked numerical 3 — the pre-university pairs (bipolar, n = 3, m = 2)
**Pairs:** A1 = [1, −1, 1] → B1 = [1, −1]; A2 = [−1, 1, −1] → B2 = [−1, 1]. **W = A1ᵀB1 + A2ᵀB2 = [ [2, −2], [−2, 2], [2, −2]]** (both outer products are equal here, because A2 = −A1 and B2 = −B1).

| Test | y_in = xW | y | Result |
|---|---|---|---|
| A1 = [1, −1, 1] | [6, −6] (Y₁: 2 + 2 + 2; Y₂: −2 − 2 − 2) | [1, −1] | ✔ B1 |
| A2 = [−1, 1, −1] | [−6, 6] | [−1, 1] | ✔ B2 |

(Computed and checked with Python; full 7-mark working in Part C.)

### 9. Characteristics / properties
1. **Maps s → t** with different patterns, possibly different sizes (n → m).
2. **Single layer, feedforward,** one pass of recall.
3. **W is n × m** and generally not symmetric.
4. **One-shot training** (Hebb / outer product); no error, no learning rate.
5. **Noise tolerance** — tolerates some missing and mistaken input entries.
6. **One direction only:** to go from t back to s a second net (or BAM) is needed.
7. **Capacity:** with bipolar inputs of length n, at most n inputs can be mutually orthogonal, so at most n pairs can be stored with zero crosstalk; correlated inputs reduce this further.

> [!example] ✏️ Draw this — Diagram 7: hetero-associative net vs BAM
> *Label:* left: x → W → y, one pass, no way back; right: X-layer and Y-layer joined by W (forward) and Wᵀ (backward), "repeat until stable".
~~~
   HETERO-ASSOCIATIVE (one way, one pass)        BAM (both ways, iterates)
   x ──► [ W ] ──► y     STOP                    X-layer ───── W ─────► Y-layer
   y cannot recall x                                ▲                       │
                                                    └──────── Wᵀ ───────────┘
                                                 repeat until X and Y stop changing
~~~

### 10. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Maps between different representations | Inputs overlapping two classes give mixed (spurious) outputs |
| One-pass training, instant recall | Limited capacity; crosstalk with correlated inputs |
| Generalises to similar unseen inputs | One-directional; no iterative clean-up |
| Tolerant to small noise | Binary coding weak — bipolar preferred |

### 11. Applications
- **Pattern-to-code mapping:** character image → ASCII/class code.
- **Translation-type lookup:** word pattern in one language → word pattern in another.
- **Classification by association:** input pattern → class label vector.
- **Sensor pattern → control or diagnosis code.**

### 12. Comparison: hetero-associative vs auto-associative (always include)

| Basis | Hetero-associative | Auto-associative |
|---|---|---|
| Pairs stored | s : t | s : s |
| Sizes | n → m | n → n |
| W | n × m, not symmetric | n × n, symmetric |
| Output | Partner pattern | The pattern itself, cleaned |
| Recurrent version | BAM (two-way) | Iterative auto net |

**Hetero-associative net vs BAM**

| Basis | Hetero-associative net | BAM |
|---|---|---|
| Direction of recall | s → t only | s → t and t → s |
| Passes | One feedforward pass | Iterates X ⇄ Y until stable |
| Weights used | W | W forwards, Wᵀ backwards |
| Noise clean-up | Only what one pass gives | Improves with each round trip |
| Stability proof | Not needed | Energy function E = −x W yᵀ |

### 13. Conclusion
A hetero-associative network stores pairs of different patterns in an n × m matrix W = Σ sᵀt and recalls the partner of an input by y = f(xW). In the standard example W = [ [2, 0], [1, 0], [0, 1], [0, 2]] recalls all four pairs and associates unseen inputs with the class they resemble; the bipolar version gives larger margins and tolerates noise. Its limits — crosstalk, capacity and one-way recall — lead to BAM.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "Explain Hetero-Associative Memory. Given input-target training pairs: A1 = [1, −1, 1], B1 = [1, −1] and A2 = [−1, 1, −1], B2 = [−1, 1], compute the collective weight matrix W using the Hebbian/Outer product rule and test retrieval for input pattern A1." [Pre-University 21-11-2026, Q8(b), 7 marks]
(The numbers below are the paper's. If no data are given, use Part B's binary pairs, W = [ [2, 0], [1, 0], [0, 1], [0, 2] ].)

*Page plan: Page 1: introduction, definition, Diagram 1 (architecture), training and testing algorithm · Page 2: Diagram 2 (outer products), W with element table · Page 3: retrieval of A1 and A2 with Diagram 3 (trace), results table, noisy-input checks · Page 3½–4: advantages/limitations, auto vs hetero table, conclusion.*

### C1. Introduction
A **hetero-associative** memory links one pattern to a **different** pattern, like a face to a name or a character image to its code. Given the input pattern, even a noisy one, it returns the associated output pattern. Input and output sizes can differ.

### C2. Definition
> [!note] Definition: Hetero-associative memory
> A **hetero-associative memory** is a single-layer feedforward network that stores pattern pairs s(p) : t(p) in an n × m weight matrix **W = Σₚ sᵀ(p) t(p)** (Hebb / outer-product rule) and, when given s(p) or a noisy version of it, recalls the **associated** pattern t(p) by y = f(xW).

### C3. Diagram 1: architecture
> [!example] ✏️ Draw this
~~~
   a₁ ──┐
   a₂ ──┼── W (3 × 2) ──► b₁, b₂
   a₃ ──┘
   input layer: n = 3 units      output layer: m = 2 units
   (every input unit connected to every output unit by wᵢⱼ)
~~~

### C4. Training and testing algorithm
**Training:** set W = 0; for each pair add the outer product, wᵢⱼ += aᵢbⱼ, i.e. **W = Σₚ Aₚᵀ Bₚ**. One pass.
**Testing:** take the trained W; present A (a missing component is entered as 0, a mistaken one with its sign flipped); compute **y_inⱼ = Σᵢ aᵢwᵢⱼ** (y_in = AW); yⱼ = +1 if y_inⱼ > 0, −1 if < 0; compare y with the stored B.

### C5. Weight matrix
> [!example] ✏️ Draw this (Diagram 2: the two outer products)
~~~
            [ 1]              [ 1 −1]                [−1]              [ 1 −1]
  A1ᵀB1 =   [−1] [1 −1]  =    [−1  1]    A2ᵀB2 =     [ 1] [−1 1]  =    [−1  1]
            [ 1]              [ 1 −1]                [−1]              [ 1 −1]

                       [ 2 −2]
  W = A1ᵀB1 + A2ᵀB2 =  [−2  2]
                       [ 2 −2]
~~~
Formula per element: **wᵢⱼ = (A1)ᵢ(B1)ⱼ + (A2)ᵢ(B2)ⱼ**.

| wᵢⱼ | From pair 1 | From pair 2 | Total |
|---|---|---|---|
| w₁₁ | 1 × 1 = 1 | (−1)(−1) = 1 | 2 |
| w₁₂ | 1 × (−1) = −1 | (−1)(1) = −1 | −2 |
| w₂₁ | (−1)(1) = −1 | (1)(−1) = −1 | −2 |
| w₂₂ | (−1)(−1) = 1 | (1)(1) = 1 | 2 |
| w₃₁ | 1 × 1 = 1 | (−1)(−1) = 1 | 2 |
| w₃₂ | 1 × (−1) = −1 | (−1)(1) = −1 | −2 |

The two outer products are equal because A2 = −A1 and B2 = −B1, so the second pair reinforces the first.

### C6. Retrieval for A1 = [1, −1, 1]
- y_in₁ = 1(2) + (−1)(−2) + 1(2) = 2 + 2 + 2 = **6**
- y_in₂ = 1(−2) + (−1)(2) + 1(−2) = −2 − 2 − 2 = **−6**
y_in = [6, −6] → y = [1, −1] = **B1** ✓

**Also A2 = [−1, 1, −1]:** y_in = [−6, 6] → y = [−1, 1] = **B2** ✓

| Input | y_in = AW | Output | Target | Recalled? |
|---|---|---|---|---|
| A1 = [1, −1, 1] | [6, −6] | [1, −1] | B1 | Yes |
| A2 = [−1, 1, −1] | [−6, 6] | [−1, 1] | B2 | Yes |
| [−1, −1, 1] (A1, 1st wrong) | [2, −2] | [1, −1] | B1 | Yes |
| [0, −1, 1] (A1, 1st missing) | [4, −4] | [1, −1] | B1 | Yes |

> [!success] Answer (box this)
> W = [ [2, −2], [−2, 2], [2, −2] ] (rows = input units). A1 → [1, −1] = B1 ✓; A2 → [−1, 1] = B2 ✓.

Each mistake lowers the margin from 6 to 2 and each missing value from 6 to 4, so any single wrong component of A1 still recalls B1.

> [!example] ✏️ Draw this (Diagram 3: retrieval of A1 traced through the net)
> *Label:* inputs 1, −1, 1; the weights into Y₁ (2, −2, 2) and Y₂ (−2, 2, −2); the products; y_in = 6 and −6; output B1.
~~~
   x₁ =  1 ──( 2 )──┐  +2                      x₁ =  1 ──( −2 )──┐  −2
   x₂ = −1 ──(−2 )──┼─ +2 ──► Y₁: 6 > 0 → 1    x₂ = −1 ──(  2 )──┼─ −2 ──► Y₂: −6 < 0 → −1
   x₃ =  1 ──( 2 )──┘  +2                      x₃ =  1 ──( −2 )──┘  −2
   output [1, −1] = B1 ✔
~~~

### C7. Properties
1. **W is n × m** (3 × 2 here), not square and not symmetric.
2. **One-pass training**, one matrix product for recall, one direction only (A → B).
3. **Signal and crosstalk:** AₖW = (Aₖ·Aₖ)Bₖ + Σₚ≠ₖ (Aₖ·Aₚ)Bₚ. Here A1·A2 = −3 and B2 = −B1, so the "crosstalk" term (−3)(−B1) = 3B1 actually adds to the signal.

| Advantages | Limitations |
|---|---|
| Maps one pattern to a different one; sizes can differ | Recall in one direction only (BAM needed for B → A) |
| Simple one-pass Hebb training | Limited capacity; correlated inputs cause crosstalk |
| Tolerates noisy or missing input | Binary (0/1) coding performs worse than bipolar |

**Applications:** face → name lookup, character image → ASCII code, symptom pattern → diagnosis code, and any table look-up that must still work when the key is slightly wrong.

### C8. Comparison: auto vs hetero

| Basis | Auto-associative | Hetero-associative |
|---|---|---|
| Stores | s : s | s : t |
| W size | n × n, symmetric | n × m |
| Job | Complete / clean the same pattern | Recall a different, associated pattern |
| This paper | Q8(a): 4 × 4 | Q8(b): 3 × 2 |

### C9. Conclusion
The outer-product rule gives W = [ [2, −2], [−2, 2], [2, −2] ]; A1 recalls B1 and A2 recalls B2 exactly, and the large margin (|6|) lets the net still recall B1 with any one input component wrong.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker (about 200–250 words, one page): **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) What is a hetero-associative memory?
**Definition.** A **hetero-associative memory** is a single-layer feedforward neural network that stores pairs of **different** patterns s(p) : t(p) and, when given an input s (or a noisy version of it), recalls the associated output pattern t.

**Explanation.** Training adds the outer product of each pair, **W = Σₚ sᵀ(p)t(p)**, giving an n × m matrix (n inputs, m outputs). Recall is one pass: y_in = xW, then the step function. Because xW = Σₚ (x·s(p)) t(p), the target whose input is most similar to x gets the largest weight in the sum and decides the output sign.

~~~
   x₁ ──┐
   x₂ ──┼── W (n × m) ──► y₁ … yₘ        input s ──► partner t
   xₙ ──┘
~~~

| Feature | Value |
|---|---|
| Pairs stored | s : t (different patterns) |
| W | n × m, generally not symmetric |
| Recall direction | s → t only |

**Key points.**
- Input and output sizes can differ.
- One-shot training, one-pass recall.
- Tolerates a few missing or mistaken input entries.
- For recall in both directions, use BAM.

**Example.** A1 = [1, −1, 1] → B1 = [1, −1], A2 = [−1, 1, −1] → B2 = [−1, 1]: W = [ [2, −2], [−2, 2], [2, −2] ] and A1W = [6, −6] → [1, −1] = B1.

A noisy key [−1, −1, 1] (first entry wrong) still gives [2, −2] → B1.

**Conclusion.** A hetero-associative memory maps each stored input to its own partner pattern.

### (b) What is crosstalk in a hetero-associative memory?
**Definition.** **Crosstalk** is the interference from the other stored pairs when one pair is recalled: the part of xW that comes from targets other than the correct one.

**Explanation.** Since W = Σₚ sᵀ(p)t(p), presenting a stored input s(k) gives
**s(k)W = (s(k)·s(k)) t(k) + Σₚ≠ₖ (s(k)·s(p)) t(p)** = signal + crosstalk.
If the stored inputs are **orthogonal** (dot products 0), the crosstalk is zero and recall is perfect. If they overlap, other targets leak into the output; when the leak outweighs the signal, the output is wrong or mixed.

~~~
   s(k)W  =  [ n · t(k) ]  +  [ Σ overlap × other targets ]
               signal            crosstalk (zero if orthogonal)
~~~

| Inputs | Crosstalk | Recall |
|---|---|---|
| Orthogonal | 0 | Perfect |
| Slightly correlated | Small | Usually correct |
| Strongly correlated | Large | Wrong or mixed |

**Key points.** Crosstalk grows as more pairs are stored, which is why capacity is limited; it is reduced by bipolar coding and near-orthogonal patterns; crosstalk from pairs with the **same** target helps rather than hurts.

**Example.** Binary pairs: s(2)W = 1·(1, 0) + 2·(1, 0) = (3, 0); the only crosstalk comes from s(1), whose target is the same, so it helps.

**Example 2 (paper data).** A1·A2 = −3 and B2 = −B1, so A1W = 3B1 + (−3)(−B1) = 6B1 = [6, −6]: here the crosstalk term adds to the signal.

**Conclusion.** Crosstalk is the price of storing all pairs in one matrix.

### (c) Why is bipolar coding preferred to binary for associative memories?
**Definition.** **Binary** coding uses {0, 1}; **bipolar** coding uses {−1, +1}. Associative memories store and recall far better with bipolar vectors.

**Explanation.** In the Hebb rule wᵢⱼ += sᵢtⱼ, a 0 in binary contributes nothing, so "off" components carry no information and never weaken a wrong connection. With bipolar coding every component votes: agreement adds +1, disagreement −1. This makes the margins of the net inputs larger and lets a missing value (0) be told apart from an "off" value (−1).

| Version of the same 4 pairs | Net inputs of stored inputs | Noise tolerance |
|---|---|---|
| Binary (0/1), W = [ [2, 0], [1, 0], [0, 1], [0, 2] ] | 2 or 3 | Low |
| Bipolar (±1), W = [ [4, −4], [2, −2], [−2, 2], [−4, 4] ] | ±8 or ±12 | Recalls with 1 mistake or 2 missing |

**Key points.**
- Bipolar vectors of length n have dot product n with themselves, giving a strong signal.
- Random bipolar vectors are nearly orthogonal, so crosstalk is small.
- A missing entry (0) is then distinct from an "off" entry (−1).

**Example.** Bipolar s(2) with first entry wrong, (−1 1 −1 −1), still gives (4, −4) → (1, −1), the correct target.

**Conclusion.** Bipolar coding lets every component vote, so recall is stronger and more noise tolerant.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Architecture, both algorithms, the signal-plus-crosstalk formula and the numerical with test table fill 7–8 pages (with the added diagrams and tables).

## Check your understanding
1. Why is the hetero-associative W not symmetric, while the auto-associative W is?
   *Hint:* Compare sᵀt with sᵀs.
2. Which new binary input would give the output (1, 1), and why is that output a problem?
   *Hint:* Find an input that shares units with both classes.
3. In the bipolar version, how many entries of s(2) could be missing before recall becomes undecided?
   *Hint:* Each row of W adds a fixed amount to y_in₁.

> [!tip] Remember (last-minute)
> - Hetero = s : t, n → m, **W = Σ sᵀt** (n × m), recall **y = f(xW)**.
> - Binary example: **W = [ [2, 0], [1, 0], [0, 1], [0, 2]]**; nets (2,0), (3,0), (0,2), (0,3) → all correct.
> - Bipolar version: W = [ [4, −4], [2, −2], [−2, 2], [−4, 4]]; noisy inputs still recalled.
> - Recall = signal + crosstalk. One direction only → BAM for two-way.

---
Previous: [[NN-U4-03 Auto-associative Memory Network]] · Next: [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]] · [[NN-U4 - Quick Revision]]
