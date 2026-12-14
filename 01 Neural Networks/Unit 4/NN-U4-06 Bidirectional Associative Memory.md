---
type: "topic"
subject: "Neural Networks"
unit: 4
syllabus_topics:
  - "Bidirectional Associative memory"
priority: "P1 — very high"
past_paper_count: 3
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit IV · Topic 6: Bidirectional Associative Memory (BAM) (exam-answer format)

*[outside prof's notes]: Kosko (1988 paper; 1992 book, syllabus book 4) — BAM and its energy function, Sivanandam & Deepa ch. 4 (BAM architecture, discrete BAM, testing algorithm, energy function, example), Zurada ch. 6 (bidirectional associative memory)* · [[NN-U4 - Quick Revision]] · [[NN - Home]]

> [!danger] ⭐ PRIORITY 1: asked in the real GU university paper as a long answer, or in both papers. Study this first and write it at full length.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q1(g) What do you understand by BAM? [2]
> - PU Q1(g) BAM forward and backward recall conditions [2]
> - PU Q9(a) Discrete BAM architecture, energy function, stability proof [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list.

---

## Part A — Understand it
**Builds on:** [[NN-U4-04 Hetero-associative Memory Network]] · [[NN-U4-01 Associative Memory and Its Types]] · [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]]

**The problem.** A hetero-associative net maps s → t in one pass and one direction. If we also want t → s (name → face as well as face → name), we would need a second network. And one pass cannot repair a noisy input — whatever comes out of the first pass is final.

**The core idea.** Kosko (1988) noticed that one matrix is enough for both directions. Store the pairs with the usual outer-product rule, **W = Σ sᵀ(p) t(p)** (n × m). Going from the X-layer to the Y-layer uses W; going back from Y to X uses its transpose **Wᵀ** (m × n). Connect the two layers both ways and let the signals **bounce**: X → Y → X → Y … until neither layer changes. That is a **Bidirectional Associative Memory**, a two-layer **recurrent hetero-associative** network.

**How it works inside.** Present x (possibly noisy) on the X-layer. Compute y_in = xW and threshold it to get y. Send y back: x_in = yWᵀ, threshold to get a new x. Repeat. The bipolar threshold gives +1 for a positive input and −1 for a negative one, and **keeps the previous value when the input is exactly 0** — so an undecided unit does not destroy information. Because Wᵀ "knows" the s side of every pair, the return pass rebuilds a clean s, which then gives an even cleaner t: the pair repairs itself.

**Why it always settles.** Kosko defined an energy **E = −xWyᵀ**. When a Y unit changes, it changes to the sign of its net input, so its contribution −y_inⱼyⱼ can only go down; the same holds for X units. E never increases and has a lower limit, so the bouncing must stop at a stable pair (x, y) — a **resonant** state. Stored pairs sit at low-energy points; recall slides downhill to the nearest one.

**Where it breaks.** Capacity is small — roughly min(n, m) pairs and less for correlated patterns — and crosstalk can lead the network to a stable pair that was never stored (a spurious state). The stable point it reaches depends on the starting input.

---

## Part B — 14-mark answer (about 7–8 pages)

> [!tip] Exam focus
> **(a) Asked in the real papers:** GU Q1(g) "What do you understand by Bidirectional Associative memory?" [2] · PU Q1(g) BAM forward and backward recall conditions [2] · PU Q9(a) "Detail the architecture and energy function of a Discrete Bidirectional Associative Memory (BAM). Prove that the energy function E(X, Y) = −X W Yᵀ is monotonically non-increasing and guarantees bidirectional stability during iterative recall." [7].
> **(b) Likely 14-mark variants and (c) what to write, in order:**
> 1. *"Explain the architecture, training and testing algorithm of BAM with an example; state its energy function."* → the whole of Part B, §1–§13.
> 2. *"Explain the energy function of a discrete BAM and prove its stability"* (PU Q9a as a 14-marker) → §1, §2, Diagram 1, §5 activation rule, §7 with the sign table and Diagram 4, the energies table, §8 noisy trace with Diagram 6, §9, §13. Part C is the 7-mark version.
> 3. *"Differentiate BAM and hetero-associative memory."* → §2, Diagram 1, §6 with Diagram 3, §12 table, plus Diagram 7 and the table in §9 of [[NN-U4-04 Hetero-associative Memory Network]].
> 4. *"What is associative memory? Explain BAM."* → §1–§2 of [[NN-U4-01 Associative Memory and Its Types]] (definition, Diagram 4 classification), then here §2–§8.

**Likely questions [predicted]:** "Explain the architecture, training and testing algorithm of BAM with an example. State its energy function." · "Show that BAM is stable." · "Differentiate BAM and a hetero-associative memory." (The predicted ones are not from a paper.)

**Asked in the real pre-university paper:** "Detail the architecture and energy function of a Discrete Bidirectional Associative Memory (BAM). Prove that the energy function E(X, Y) = −X W Yᵀ is monotonically non-increasing and guarantees bidirectional stability during iterative recall." [Pre-University 21-11-2026, Q9(a), 7 marks] · "What is Bidirectional Associative Memory (BAM)? State its forward and backward recall activation conditions." [Pre-University 21-11-2026, Q1(g), 2 marks].

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (architecture) with points |
| 2 | Training · activation rule · discrete vs continuous BAM table · testing (recall) algorithm |
| 3 | Diagram 2 (recall flowchart) · Diagram 3 (signals bouncing between the layers) |
| 4 | Energy function · stability proof in five steps · ΔE sign table |
| 5 | Diagram 4 (energy landscape) · energies of every Y state for x = s(1) |
| 6 | Worked numerical: W, Diagram 5 (trained BAM), recall both ways |
| 7 | Noisy input trace · Diagram 6 (energy per step) · characteristics |
| 7½–8 | Advantages/limitations · applications · BAM vs hetero table · conclusion |

### 1. Introduction
The Bidirectional Associative Memory was introduced by Bart Kosko in 1988. It is a hetero-associative memory with two layers that are connected in both directions, so it can recall t from s and s from t using a single weight matrix. Recall is iterative: signals pass back and forth between the layers until both settle, which lets the network correct noisy or incomplete inputs. Kosko showed, using an energy function, that this back-and-forth process always reaches a stable state.

BAM sits between the two memories studied before it: it is a **hetero-associative** memory (it stores s : t pairs) made **recurrent** like the iterative auto-associative net. If both layers are the same and t = s, the matrix becomes the symmetric W = Σ sᵀs and BAM reduces to the iterative auto-associative net.

### 2. Definition (draw a box around it)
> [!note] Definition
> A **Bidirectional Associative Memory (BAM)** is a two-layer, **recurrent, hetero-associative** neural network that stores pattern pairs s(p) : t(p) in one weight matrix **W = Σₚ sᵀ(p) t(p)** and recalls in both directions — X → Y through **W** and Y → X through **Wᵀ** — passing signals back and forth until neither layer changes (a stable, resonant state). Its stability is guaranteed by the energy function **E = −xWyᵀ**.

### 3. Diagram 1 — Architecture
> [!example] ✏️ Draw this in the exam
> *Label:* X-layer (n units), Y-layer (m units), W from X to Y, Wᵀ from Y to X, "no links inside a layer".
~~~
        X-LAYER (n units)                         Y-LAYER (m units)
        ┌──────┐                                  ┌──────┐
        │  X₁  │ ═══════════ W  (X → Y) ════════► │  Y₁  │
        │  X₂  │                                  │  Y₂  │
        │  ⋮   │                                  │  ⋮   │
        │  Xₙ  │ ◄══════════ Wᵀ (Y → X) ═════════ │  Yₘ  │
        └──────┘                                  └──────┘
       every Xᵢ is linked to every Yⱼ by wᵢⱼ, used in both directions
       no links inside a layer; signals bounce X → Y → X → … until stable
~~~
Points under the diagram: two layers, either can be input or output; the same weight wᵢⱼ is used both ways (W forward, Wᵀ backward); bipolar units; recurrent because outputs are fed back.

### 4. Training (storage)
- Use bipolar pairs s(p) : t(p), p = 1 … P.
- **W = Σₚ sᵀ(p) t(p)** — the outer-product (Hebb) rule; equivalently wᵢⱼ = Σₚ sᵢ(p)tⱼ(p).
- No separate matrix for the reverse direction: it is **Wᵀ**.
- One pass, no iteration; binary pairs are first converted to bipolar (Kosko's original form).

### 5. Activation function (discrete BAM)
For a unit with net input u and previous output y_old:
- **y = +1 if u > 0**
- **y = −1 if u < 0**
- **y = y_old if u = 0** (keep the previous value)
The "keep previous" rule is what makes the energy argument work. (A **continuous BAM** uses a sigmoid instead; one line is enough.)

| Basis | Discrete BAM | Continuous BAM |
|---|---|---|
| Unit states | +1 or −1 (bipolar) | Any value in (−1, 1) or (0, 1) |
| Activation | Step; keep the old value when the net input is 0 | Sigmoid of the net input |
| Updates | In jumps, layer by layer | Gradually, described by differential equations |
| Stability | Energy E = −xWyᵀ never increases | Kosko's energy also decreases; settles to a fixed point |
| Use in this syllabus | Main form: all numericals | One line |

### 6. Testing (recall) algorithm
- **Step 0:** take the trained W.
- **Step 1:** present the input: x on the X-layer (or y on the Y-layer); set the other layer to 0 or its previous value.
- **Step 2 (X → Y):** **y_inⱼ = Σᵢ xᵢwᵢⱼ** (y_in = xW); yⱼ = f(y_inⱼ).
- **Step 3 (Y → X):** **x_inᵢ = Σⱼ wᵢⱼyⱼ** (x_in = yWᵀ); xᵢ = f(x_inᵢ).
- **Step 4:** if x and y did not change in this round, **stop** — (x, y) is the recalled pair; otherwise go to Step 2.

**Forward and backward recall conditions (the PU 2-marker).** Forward recall: **y = f(xW)**. Backward recall: **x = f(yWᵀ)**. A pair (x, y) is a **stable (resonant) state** exactly when both hold at the same time: f(xW) = y and f(yWᵀ) = x. Recall ends when the network reaches such a pair.

**Why the same W works backwards.** Since Wᵀ = Σₚ tᵀ(p) s(p), backward recall from a stored t(k) gives t(k)Wᵀ = Σₚ (t(k) · t(p)) s(p) = (t(k) · t(k)) s(k) + crosstalk. So forward recall is clean when the **s patterns** are nearly orthogonal, and backward recall is clean when the **t patterns** are nearly orthogonal. In the example below, s(1) · s(2) = 0 and t(1) · t(2) = (1)(1) + (−1)(1) = 0, so both directions are exact.

> [!example] ✏️ Draw this in the exam — Diagram 2 (recall flowchart)
> *Label:* present x, y = f(xW), x = f(yWᵀ), "x or y changed?" loop, STOP with the stable pair.
~~~
   ┌──────────────────────────────┐
   │ Present x on X-layer         │
   └──────────────┬───────────────┘
                  ▼
   ┌──────────────────────────────┐
   │ y = f(x W)        (X → Y)    │◄──────────────┐
   └──────────────┬───────────────┘               │
                  ▼                               │
   ┌──────────────────────────────┐               │
   │ x = f(y Wᵀ)       (Y → X)    │               │
   └──────────────┬───────────────┘               │
                  ▼                               │
          ┌────────────────┐   yes (changed)      │
          │ x or y changed? │─────────────────────┘
          └───────┬────────┘
                  ▼ no
        STOP: stable pair (x, y) recalled
~~~

> [!example] ✏️ Draw this — Diagram 3: signals bouncing between the layers (the noisy example of §8)
> *Label:* time running left to right; x(0), y(1), x(2), y(3); W on the forward arrows, Wᵀ on the backward ones; "no change → stable".
~~~
   X-layer:  x(0) = [0 1 −1 −1]              x(2) = [1 1 −1 −1]              x(2) again
                  │                      ▲          │                      ▲
                  │ W                    │ Wᵀ        │ W                    │ Wᵀ
                  ▼                      │          ▼                      │
   Y-layer:             y(1) = [1 −1] ───┘               y(3) = [1 −1] ───┘
   round 1: noisy x recalls t(1), and t(1) sends back the completed s(1)
   round 2: nothing changes → stable resonant pair (s(1), t(1))
~~~

### 7. Energy function and stability
**Energy (Lyapunov) function:** **E(x, y) = −x W yᵀ = −Σᵢ Σⱼ xᵢ wᵢⱼ yⱼ**

**Stability argument (write these steps):**
1. When the Y-layer updates with x fixed, E = −Σⱼ yⱼ y_inⱼ, so the change is **ΔE = −Σⱼ Δyⱼ y_inⱼ**.
2. A unit changes only to the sign of its net input: if y_inⱼ > 0, Δyⱼ ≥ 0; if y_inⱼ < 0, Δyⱼ ≤ 0; if y_inⱼ = 0, Δyⱼ = 0 (keep rule). So every term Δyⱼ y_inⱼ ≥ 0 and **ΔE ≤ 0**.
3. The same argument holds for an X-layer update: writing E = −Σᵢ xᵢ (Σⱼ wᵢⱼ yⱼ) = −Σᵢ xᵢ x_inᵢ with x_in = yWᵀ, the change is ΔE = −Σᵢ Δxᵢ x_inᵢ ≤ 0 by the same sign argument.
4. E is **bounded below**: E ≥ −Σᵢ Σⱼ |wᵢⱼ|, because all xᵢ, yⱼ are ±1.
5. A quantity that never increases, is bounded below and can take only finitely many values must stop changing ⇒ the BAM reaches a **stable state** in a finite number of steps.

**Why every term of ΔE is ≤ 0 (the heart of the proof)**

| Net input y_inⱼ | Activation rule | Change Δyⱼ | Δyⱼ · y_inⱼ | Contribution to ΔE = −Σ Δyⱼ y_inⱼ |
|---|---|---|---|---|
| > 0 | yⱼ becomes +1 | 0 or +2 | ≥ 0 | ≤ 0 |
| < 0 | yⱼ becomes −1 | 0 or −2 | ≥ 0 | ≤ 0 |
| = 0 | yⱼ keeps its old value | 0 | 0 | 0 |

Stored pairs are (ideally) **local minima** of E; recall is a slide downhill from the input to the nearest minimum.

> [!example] ✏️ Draw this — Diagram 4: the energy landscape of a BAM
> *Label:* E on the vertical axis, states on the horizontal; two stored pairs at deep minima, one spurious shallow minimum, a ball (the noisy input) rolling down.
~~~
   E
    │ ●  start: noisy input (E = −6)
    │  ╲                         ╱╲
    │   ╲          ╱╲           ╱  ╲         ╱
    │    ╲        ╱  ╲   ╭──╮  ╱    ╲       ╱
    │     ╲      ╱    ╲_╱    ╲╱      ╲     ╱
    │      ╲____╱      spurious        ╲___╱
    │   stored pair 1   minimum      stored pair 2
    │     (E = −8)      (never stored)  (E = −8)
    └──────────────────────────────────────────── network state (x, y)
   each update can only go downhill or stay level; recall stops at the bottom of a valley
~~~

**The landscape in numbers (example of §8, x fixed at s(1), computed in Python).** E(s(1), y) for all four possible y:

| y | E = −s(1) W yᵀ | Meaning |
|---|---|---|
| [1, −1] = t(1) | −8 | Stored partner: the lowest energy |
| [1, 1] | 0 | Not the partner |
| [−1, −1] | 0 | Not the partner |
| [−1, 1] | +8 | Exact opposite of t(1): the highest energy |

The lower bound of step 4 is −Σ|wᵢⱼ| = −8 for this W, so both stored pairs (E = −8) sit at the deepest possible point.

### 8. Worked numerical
**Store** s(1) = [1 1 −1 −1] ↔ t(1) = [1 −1] and s(2) = [1 −1 1 −1] ↔ t(2) = [1 1]. (s(1)·s(2) = 1 − 1 − 1 + 1 = 0: orthogonal.)

**Training:**

| Row of W | s(1)ᵢ t(1) + s(2)ᵢ t(2) | Result |
|---|---|---|
| 1 | [1 −1] + [1 1] | [2, 0] |
| 2 | [1 −1] + [−1 −1] | [0, −2] |
| 3 | [−1 1] + [1 1] | [0, 2] |
| 4 | [−1 1] + [−1 −1] | [−2, 0] |

**W = [ [2, 0], [0, −2], [0, 2], [−2, 0]]**, Wᵀ = [ [2, 0, 0, −2], [0, −2, 2, 0]].

> [!example] ✏️ Draw this — Diagram 5: the trained BAM of the example
> *Label:* X₁–X₄, Y₁–Y₂, the four non-zero weights (2, −2, 2, −2) and "used both ways".
~~~
   [X₁] ════( w₁₁ =  2 )════ [Y₁]
   [X₄] ════( w₄₁ = −2 )════ [Y₁]
   [X₂] ════( w₂₂ = −2 )════ [Y₂]
   [X₃] ════( w₃₂ =  2 )════ [Y₂]
   each link carries signals X → Y (W) and Y → X (Wᵀ); all other weights are 0
~~~

**Recall in both directions:**

| Recall | Calculation | Result |
|---|---|---|
| X → Y with s(1) | s(1)W = [4, −4] | [1, −1] = t(1) ✔ |
| X → Y with s(2) | s(2)W = [4, 4] | [1, 1] = t(2) ✔ |
| Y → X with t(1) | t(1)Wᵀ = [2, 2, −2, −2] | [1 1 −1 −1] = s(1) ✔ |
| Y → X with t(2) | t(2)Wᵀ = [2, −2, 2, −2] | [1 −1 1 −1] = s(2) ✔ |

How to show s(1)W in the exam: y_in₁ = (1)(2) + (1)(0) + (−1)(0) + (−1)(−2) = 4; y_in₂ = (1)(0) + (1)(−2) + (−1)(2) + (−1)(0) = −4.

**Noisy input:** x = [0 1 −1 −1] (first entry missing).

| Round | Step | Net input | New state | Energy E = −xWyᵀ |
|---|---|---|---|---|
| 1 | X → Y | xW = [2, −4] | y = [1, −1] | with old x: −6 |
| 1 | Y → X | yWᵀ = [2, 2, −2, −2] | x = [1 1 −1 −1] | −8 |
| 2 | X → Y | xW = [4, −4] | y = [1, −1] (no change) | −8 |
| 2 | Y → X | yWᵀ = [2, 2, −2, −2] | x unchanged → **stop** | −8 |

> [!success] Answer
> **W = [ [2, 0], [0, −2], [0, 2], [−2, 0]]**. Both pairs are recalled in both directions. The noisy input [0 1 −1 −1] recalls t(1) = [1, −1] and, on the way back, **completes itself to s(1) = [1 1 −1 −1]**. The energy falls from −6 to **−8**, the energy of the stored pair: E(s(1), t(1)) = −8 (and also E(s(2), t(2)) = −8). (All values computed and checked with Python.)

> [!example] ✏️ Draw this — Diagram 6: energy at each step of the noisy recall
> *Label:* axes (E, step), the values −6, −8, −8, −8, "never rises", "stable".
~~~
    E
    −6 ┤ ●  round 1, X → Y (old x)
       │  ╲
    −8 ┤   ●────────●────────●   stable: no further change
       └───┬────────┬────────┬────────┬── step
         1: X→Y   1: Y→X   2: X→Y   2: Y→X
~~~

### 9. Characteristics / properties
1. **Two layers, recurrent, hetero-associative.**
2. **One matrix, two directions:** W forward, Wᵀ backward.
3. **Iterative recall** until a stable (resonant) pair is reached.
4. **Guaranteed stability** by the energy function E = −xWyᵀ (any W).
5. **One-shot outer-product training.**
6. **Limited capacity**, roughly min(n, m) pairs, less for correlated patterns.
7. **Spurious states:** the energy can have minima that are not stored pairs (for example mixtures of stored patterns); an input that starts near one of them settles there and recalls a pair that was never stored. Stability is guaranteed, correctness is not.

### 10. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Recall in both directions with one W | Low storage capacity |
| Corrects noisy/incomplete inputs by iterating | Spurious stable states (pairs never stored) |
| Always converges (energy function) | Stored pairs are not always energy minima when patterns are correlated |
| Simple training, no error, no learning rate | Needs bipolar coding for good performance |

### 11. Applications
- **Two-way lookup:** face ↔ name, word ↔ translation, symbol ↔ code.
- **Pattern restoration** of either member of a pair.
- **Character recognition** with noisy images and their codes.
- **Content-addressable storage** in hardware (optical and VLSI implementations of BAM).

### 12. Comparison: BAM vs hetero-associative memory (always include)

| Basis | Hetero-associative (feedforward) | BAM |
|---|---|---|
| Direction | X → Y only | X ⇄ Y |
| Structure | Feedforward | Recurrent (two layers feed each other) |
| Recall | One pass | Iterate until stable |
| Reverse lookup | Needs a second net | Free, via Wᵀ |
| Noise correction | One pass only | Repeated, both layers clean each other |
| Stability | No question (one pass) | Guaranteed by energy function |
| Capacity | Limited by crosstalk | Roughly min(n, m) pairs; less in practice |

### 13. Conclusion
BAM, introduced by Kosko, stores pattern pairs in one outer-product matrix and recalls in both directions — forward through W and backward through Wᵀ — iterating until a stable pair is reached. Its energy function E = −xWyᵀ never increases, which guarantees convergence. In the example a noisy input recalls its partner and is itself restored, with the energy falling from −6 to −8. Its weaknesses are small capacity and spurious states.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "Detail the architecture and energy function of a Discrete Bidirectional Associative Memory (BAM). Prove that the energy function E(X, Y) = −X W Yᵀ is monotonically non-increasing and guarantees bidirectional stability during iterative recall." [Pre-University 21-11-2026, Q9(a), 7 marks]
(If a question gives pairs to store instead, replace C8 with Part B §8: W, recall table and noisy-input trace.)

*Page plan: Page 1: introduction, definition, Diagram 1 (architecture), training and recall rule · Page 2: Diagram 2 (recall cycle), energy function, proof for the Y-layer with table · Page 3: proof for the X-layer, why it guarantees stability, worked energy trace with Diagram 3 (energy per step) · Page 3½–4: advantages/limitations, comparison, conclusion.*

### C1. Introduction
A hetero-associative memory recalls in one direction only (A → B). Kosko's **Bidirectional Associative Memory** (BAM, 1988) uses one weight matrix in both directions and lets two layers pass signals back and forth until they agree. Because it is recurrent, we must prove that it settles instead of oscillating for ever; the proof uses an **energy function**.

### C2. Definition
> [!note] Definition: Discrete BAM
> A **discrete BAM** is a two-layer, **recurrent hetero-associative** network with bipolar units. It stores pairs (s, t) in **W = Σₚ sᵀ(p) t(p)**, recalls X → Y through W and Y → X through **Wᵀ**, and repeats until neither layer changes: a **stable (resonant) state**.

### C3. Diagram 1: architecture
> [!example] ✏️ Draw this
~~~
   X-layer (n units)                   Y-layer (m units)
     x₁ ●────────────── W ────────────► ● y₁
     x₂ ●◄───────────── Wᵀ ──────────── ● y₂
     xₙ ●      (full bidirectional links) ● yₘ
~~~
Two layers, fully connected, recurrent; no connections within a layer.

### C4. Training and recall
- **Training:** W = Σₚ sᵀ(p)t(p) (outer product); the reverse direction needs no new matrix, it is Wᵀ.
- **Recall:** y = f(xW), then x = f(yWᵀ), repeated until neither changes.
- **Activation f:** +1 if net > 0, −1 if net < 0, **unchanged if net = 0**.

> [!example] ✏️ Draw this (Diagram 2: recall cycle)
~~~
   x(0) ──W──► y(1) ──Wᵀ──► x(1) ──W──► y(2) ──Wᵀ──► …  until x and y stop changing
          E falls (or stays) at every step ────────────────────────────────►
~~~

### C5. Energy (Lyapunov) function
**E(X, Y) = −X W Yᵀ = −Σᵢ Σⱼ xᵢ wᵢⱼ yⱼ**. E is low when (X, Y) agrees with the weights (each xᵢwᵢⱼyⱼ positive); stored pairs sit at minima of E.

### C6. Proof that E never increases
**(a) Y-layer update (X fixed).** Let yⱼ change by Δyⱼ. Every term without yⱼ is unchanged, so
**ΔE = −Σᵢ xᵢwᵢⱼ Δyⱼ = −y_inⱼ · Δyⱼ**, where y_inⱼ = Σᵢ xᵢwᵢⱼ.

| y_inⱼ | Change in yⱼ | Δyⱼ | ΔE = −y_inⱼΔyⱼ |
|---|---|---|---|
| > 0 | −1 → +1 (or stays +1) | +2 (or 0) | negative (or 0) |
| < 0 | +1 → −1 (or stays −1) | −2 (or 0) | negative (or 0) |
| = 0 | no change | 0 | 0 |

So ΔE ≤ 0 for every Y update, and ΔE < 0 whenever some yⱼ actually changes. If several change together, ΔE = −Σⱼ y_inⱼΔyⱼ is a sum of non-positive terms.

**(b) X-layer update (Y fixed).** The same argument with x_inᵢ = Σⱼ wᵢⱼyⱼ (the Wᵀ direction): ΔE = −x_inᵢΔxᵢ ≤ 0, since xᵢ moves to the sign of x_inᵢ.

### C7. Why this guarantees bidirectional stability
1. E is **bounded below:** |xᵢ| = |yⱼ| = 1, so E ≥ −Σᵢ Σⱼ |wᵢⱼ|.
2. E is **monotonically non-increasing**, and strictly falls at every real change.
3. There are only **finitely many states** (2ⁿ⁺ᵐ).
So the network stops changing after finitely many steps, at a pair (X, Y) that is a local minimum of E: X → Y → X reproduces the same pair (**bidirectional stability**). Returning to an earlier state would need E to rise, so oscillation is impossible.

### C8. Worked energy trace
Stored s(1) = [1, 1, −1, −1] ↔ t(1) = [1, −1] and s(2) = [1, −1, 1, −1] ↔ t(2) = [1, 1], so W = [ [2, 0], [0, −2], [0, 2], [−2, 0] ]. Noisy input x(0) = [0, 1, −1, −1] (1st missing).

| Step | Computation | New state | E = −xWyᵀ |
|---|---|---|---|
| X → Y | y_in = x(0)W = [2, −4] | y = [1, −1] | −6 |
| Y → X | x_in = yWᵀ = [2, 2, −2, −2] | x = [1, 1, −1, −1] = s(1) | −8 |
| X → Y | y_in = xW = [4, −4] | y = [1, −1], no change | −8: stable |

**Check:** only x₁ changed (0 → 1) with x_in₁ = 2, so ΔE = −2 × 1 = −2, matching −6 → −8. The lower bound −Σ|wᵢⱼ| = −8 is reached at the stored pair.

> [!example] ✏️ Draw this (Diagram 3: energy per step of the trace)
> *Label:* E axis, steps, −6 then −8 three times, "never rises → stable".
~~~
    E
    −6 ┤ ●
       │  ╲
    −8 ┤   ●──────●──────●     stable pair reached (E = −8 = lowest possible, −Σ|wᵢⱼ|)
       └───┬──────┬──────┬──────┬── step
         X→Y    Y→X    X→Y    Y→X
~~~

### C9. Advantages, limitations and comparison

| Advantages | Limitations |
|---|---|
| Recall in both directions with one W | Small capacity (about min(n, m) pairs) |
| Guaranteed stability, no oscillation | Can settle in a spurious minimum |
| Repairs a noisy input on the way back | Correlated pairs may not be recalled exactly |

| Basis | Hetero-associative | BAM |
|---|---|---|
| Direction | X → Y only | X ⇄ Y |
| Structure | Feedforward | Recurrent |
| Recall | One pass | Iterate until stable |
| Stability | Not an issue | Proved with E = −XWYᵀ |

### C10. Conclusion
Each BAM update changes the energy by −y_inⱼΔyⱼ or −x_inᵢΔxᵢ, which is never positive; with E bounded below and finitely many states, recall must settle at a stable pair. In the example the energy falls from −6 to −8 as the noisy input is restored to s(1).

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker (about 200–250 words, one page): **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) What is Bidirectional Associative Memory (BAM)? State its forward and backward recall activation conditions.
*[Pre-University 21-11-2026, Q1(g), 2 marks · CO6] (exact wording)*

**Definition.** **Bidirectional Associative Memory** (Kosko, 1988) is a two-layer, **recurrent** hetero-associative network: an X-layer (n units) and a Y-layer (m units) fully connected by W (n × m). Signals go X → Y through W and back Y → X through Wᵀ until both layers stop changing. Training: **W = Σ sᵀ(p)t(p)** (bipolar).

~~~
   X-layer (n units)            Y-layer (m units)
   x₁ ○ ───────── W ─────────► ○ y₁
   x₂ ○ ◄──────── Wᵀ ───────── ○ y₂
   x₃ ○       (forward and backward until stable)
~~~

**Recall conditions.**
- **Forward (X → Y):** y_inⱼ = Σᵢ xᵢwᵢⱼ; **yⱼ = +1 if y_inⱼ > 0; yⱼ unchanged if y_inⱼ = 0; −1 if y_inⱼ < 0.**
- **Backward (Y → X):** x_inᵢ = Σⱼ wᵢⱼyⱼ (i.e. Wᵀ); **xᵢ = +1 if x_inᵢ > 0; xᵢ unchanged if x_inᵢ = 0; −1 if x_inᵢ < 0.**
- Stop when neither layer changes (a resonant pair).

**Example.** Store (1, −1, 1) ↔ (1, −1) and (−1, 1, −1) ↔ (−1, 1); present noisy x = (1, −1, −1):

| Pass | Net input | Output |
|---|---|---|
| X → Y | y_in = (2, −2) | y = (1, −1) |
| Y → X | x_in = (4, −4, 4) | x = (1, −1, 1), corrected |
| X → Y | y_in = (6, −6) | y = (1, −1): stable |

**Key points.** Same W both ways; a zero net input keeps the previous state; the energy E = −XWYᵀ never increases, so recall always settles.

**Conclusion.** BAM recalls a pair in either direction by bouncing signals between two layers until they resonate.

### (b) State the energy function of BAM and why it matters.
**Definition.** The energy (Lyapunov) function of a discrete BAM is **E(x, y) = −x W yᵀ = −Σᵢ Σⱼ xᵢ wᵢⱼ yⱼ**. It is low when the states of the two layers agree with the stored weights.

**Explanation.** BAM is recurrent, so in principle it could oscillate. When a Y unit updates, ΔE = −y_inⱼΔyⱼ; the unit moves to the sign of y_inⱼ (or keeps its value at 0), so ΔE ≤ 0. The same holds for X updates. E is bounded below (E ≥ −Σ|wᵢⱼ|) and there are finitely many states, so E must stop falling: the network reaches a stable pair.

~~~
   E │ noisy start ●
     │               ╲  each X or Y update: ΔE ≤ 0
     │                ●──●  stable pair (local minimum)
     └──────────────────────── recall steps
~~~

| Step (example) | E |
|---|---|
| Noisy x(0) with y(1) | −6 |
| After Y → X (x restored to s(1)) | −8 |
| Next X → Y (no change) | −8, stable |

**Key points.**
- Proves convergence for any W.
- Stored pairs are (ideally) local minima of E.
- Spurious minima can also exist.

**Example.** With W = [ [2, 0], [0, −2], [0, 2], [−2, 0] ], the stored pair (s(1), t(1)) has E = −8, which equals the lower bound −Σ|wᵢⱼ| = −8.

**Conclusion.** The energy function is the proof that BAM recall always stops.

### (c) Differentiate BAM and a hetero-associative memory.
**Definition.** A **hetero-associative memory** is a single-layer feedforward net that maps s → t in one pass. A **BAM** is a two-layer recurrent hetero-associative net that maps s ⇄ t, iterating between the layers until stable.

**Explanation.** Both store pairs with the same outer-product rule W = Σ sᵀt. The feedforward memory uses W once and can only go from input to output; going back would need a second network. BAM uses W forward and Wᵀ backward, so reverse lookup is free, and the back-and-forth passes clean a noisy input step by step. The price is iteration and the need to prove stability.

| Basis | Hetero-associative | BAM |
|---|---|---|
| Direction | X → Y only | X ⇄ Y |
| Structure | Feedforward | Recurrent (two layers feed each other) |
| Recall | One pass | Iterate until stable |
| Reverse lookup | Needs a second net | Free, via Wᵀ |
| Stability | Not an issue | Guaranteed by the energy function |

**Key points.**
- Same training rule; different recall.
- BAM can repair the input as well as recall the output.
- Both have limited capacity.

**Example.** BAM with the noisy x = [0 1 −1 −1] recalls t(1) = [1, −1] and returns x = [1 1 −1 −1] = s(1); a plain hetero net would only output t(1).

**Conclusion.** BAM is a hetero-associative memory that also works backwards.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Architecture, the recall algorithm with flowchart, the five-step stability proof and the numerical with the energy column fill 7–8 pages (with the added diagrams and tables).

## Check your understanding
1. Why does BAM need no separate weight matrix for the Y → X direction?
   *Hint:* What does wᵢⱼ mean when read from the Y side?
2. What could go wrong in the stability proof if a unit with net input 0 were set to −1 instead of keeping its value?
   *Hint:* Look at the sign of Δyⱼ·y_inⱼ when y_inⱼ = 0.
3. In the noisy example, why was the missing first entry restored only after the return (Y → X) pass?
   *Hint:* The X → Y pass only produces y.

> [!tip] Remember (last-minute)
> - BAM (Kosko 1988): two-layer, recurrent, hetero-associative. **W = Σ sᵀt**; forward **W**, backward **Wᵀ**.
> - Activation: +1 if > 0, −1 if < 0, **keep previous if 0**. Iterate X → Y → X until stable.
> - Energy **E = −xWyᵀ**; never increases, bounded below ⇒ always converges.
> - Example: **W = [ [2, 0], [0, −2], [0, 2], [−2, 0]]**; noisy [0 1 −1 −1] → y = [1, −1] → restores s(1); **E = −8**.

---
Previous: [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]] · Next: [[NN-U4-07 Hopfield Network Storage Capacity and Spurious States]] · [[NN-U4 - Quick Revision]]
