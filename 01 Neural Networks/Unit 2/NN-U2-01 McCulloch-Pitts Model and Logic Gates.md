---
type: "topic"
subject: "Neural Networks"
unit: 2
syllabus_topics:
  - "McCulloch and Pitts Neural Network (MCP Model): Architecture"
  - "Solution of AND, OR, XOR function using MCP model"
priority: "P1 — very high"
past_paper_count: 2
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit II · Topic 1: McCulloch–Pitts Model and Logic Gates (AND, OR, XOR) (exam-answer format)

*[outside prof's notes]: Sivanandam & Deepa ch. 2, Fausett ch. 1, Zurada ch. 2, Haykin ch. 1* · [[NN-U2 - Quick Revision]] · [[NN - Home]]

> [!danger] ⭐ PRIORITY 1: asked in the real GU university paper as a long answer, or in both papers. Study this first and write it at full length.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q4 MCP model in detail; architecture; AND, OR, XOR [14]
> - PU Q4(a) Design M-P model for Y = (X1 AND X2) OR (NOT X3) [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A is the idea in 2 minutes. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3–3½ pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**.

---

## Part A — Understand it
**Builds on:** [[NN-U1-05 Models of Artificial Neuron]] · [[NN-U1-06 Activation Functions]]

**The problem.** In 1943 nobody had a precise account of how a network of nerve cells could compute anything. McCulloch and Pitts wanted the simplest neuron model that still captured the essentials — many inputs, some exciting and some inhibiting, and an all-or-none output — and to find out what such units could compute.

**The core idea.** The **McCulloch–Pitts (MP or MCP) neuron** takes **binary inputs** (0 or 1), each arriving on a connection with a **fixed** weight: **excitatory** (+w) or **inhibitory** (−p). It adds them, y_in = Σ xᵢwᵢ, and **fires (y = 1) if y_in ≥ θ**, otherwise y = 0. Nothing is learned: the designer picks the weights and the threshold θ by studying the truth table of the function wanted.

**How it works inside.** To build a gate, write the truth table, choose weights (+1 for an input that should help, −1 for one that should block), compute y_in for every row, and place θ in the gap between the y_in values of the rows that must output 0 and the rows that must output 1. **AND** uses weights (1, 1) and θ = 2, because only (1, 1) reaches 2. **OR** uses (1, 1) and θ = 1. **AND-NOT** uses (1, −1) and θ = 1. Inhibition can be made **absolute** — any active inhibitory input vetoes firing — by choosing **θ > n·w − p**, where n is the number of excitatory inputs.

**Why it works.** With two inputs, the firing condition x₁w₁ + x₂w₂ ≥ θ splits the input plane with a **straight line**. A gate can be built from one neuron exactly when one straight line separates its 1-rows from its 0-rows (it is **linearly separable**) — true for AND, OR and AND-NOT.

**Where it breaks.** **XOR** outputs 1 for (0,1) and (1,0) and 0 for (0,0) and (1,1): the 1s sit on one diagonal and the 0s on the other, so no single line separates them, and the four conditions on w₁, w₂ and θ contradict each other. The fix is a **hidden layer**: XOR = (x₁ AND NOT x₂) OR (x₂ AND NOT x₁) — two AND-NOT neurons feeding an OR neuron. Beyond XOR, the MP neuron cannot learn, handles only binary data, and has to be designed by hand.

---

## Part B — 14-mark answer (about 7–8 pages)

> [!tip] Exam focus
> **(a) Real questions on this topic:** GU Q4 "Explain the McCulloch and Pitts (MCP) model of the artificial neuron in detail. Discuss its architecture and solution of AND, OR, XOR function using MCP model." [14] · PU Q4(a) "Design a McCulloch-Pitts (M-P) neural model to realize the logic function Y = (X1 AND X2) OR (NOT X3) using binary inputs. Determine the suitable weights, threshold (θ), and verify the truth table." [7].
> **(b) How it can be asked as a 14-marker, and (c) what to write in which order:**
> 1. **The GU Q4 form: MCP model, architecture, AND, OR, XOR (asked twice, rank 1 in the study order).** Write this whole Part B in order. Ready-made version: [[GU T-11680 Units I-II (Q2-Q5)]] Q4.
> 2. **"Why can't a single MP neuron implement XOR? Design a network that can."** Introduction → Definition → Diagram 1 → firing rule → design method with Diagram 3 (flowchart) → AND/OR table → Diagram 5 (linear separability) → XOR proof → Diagram 6 (XOR network) + table → Diagram 7 (hidden space) → timing table → conclusion.
> 3. **"Design an M-P network for a given function and verify the truth table"** (the PU question at 14 marks). Introduction → Definition → Diagram 1 → design method and Diagram 3 → absolute inhibition table → then Part C of this note (truth table, two-layer and single-neuron designs, verification) → features → comparison.
> 4. **"Explain excitatory and inhibitory inputs, threshold and absolute inhibition in the MP model; implement AND-NOT and NOT."** Introduction → Definition → Diagram 1 → components → firing rule (Diagram 2) → absolute inhibition derivation + 8-row table → AND-NOT/NOT (Diagram 4, NOT rule) → features → advantages/limitations.


**Likely questions [predicted]:** "Explain the McCulloch–Pitts neuron model and realise AND, OR and XOR functions." · "Why can't a single MP neuron implement XOR? Design a network that can." · "Explain excitatory and inhibitory inputs and the threshold in the MP model; implement ANDNOT." · **Asked:** "Design a McCulloch-Pitts (M-P) neural model to realize the logic function Y = (X1 AND X2) OR (NOT X3) using binary inputs. Determine the suitable weights, threshold (θ), and verify the truth table." [Pre-University 21-11-2026, Q4(a), 7 marks]

**Page plan**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (MP architecture) · components |
| 2 | Firing rule + Diagram 2 (step graph) · Threshold and absolute inhibition (derivation + 8-row table) |
| 3 | Working steps · Gate design method with Diagram 3 (flowchart) |
| 4 | AND, OR, AND-NOT: Diagram 4 and combined truth table · how θ is chosen · NOT |
| 5 | Linear separability (Diagram 5) · XOR impossibility proof |
| 6 | XOR two-layer network (Diagram 6) + table · how it works · Diagram 7 (hidden space) · timing table |
| 7 | Features · limitations · advantages/limitations table · applications |
| 7½–8 | Comparison tables · Conclusion |

### 1. Introduction
In 1943 neurophysiologist **Warren McCulloch** and logician **Walter Pitts** published the first mathematical model of a neuron. They reduced the biological neuron to its essentials — inputs, connection strengths, summation and a threshold that decides "fire" or "not fire".

They showed that networks of these units can carry out any **logical (Boolean) computation**, linking the brain to computing. Logic gates are therefore the natural first use of the model, and also where its main limit (XOR) shows up. The perceptron, Adaline and modern networks are all extensions of this neuron.

### 2. Definition (draw a box around it)
> [!note] Definition
> The **McCulloch–Pitts neuron** (1943) is the first mathematical model of a neuron. It takes **binary inputs**, connected by **fixed** excitatory (positive) or inhibitory (negative) weights, and outputs **1 if the net input reaches a threshold θ, else 0**. Its weights and threshold are set by analysis, not learned.

### 3. Diagram 1 — Architecture of the MP neuron
> [!example] ✏️ Draw this (Diagram 1: architecture of the MP neuron)
~~~
   x₁ ──(+w)──┐   excitatory inputs (weight w > 0)
   x₂ ──(+w)──┤
    ⋮         ├──► [ Σ : y_in ] ──► [ y = 1 if y_in ≥ θ else 0 ] ──► y
   xₙ ──(+w)──┤
   xₙ₊₁ ─(−p)─┤   inhibitory inputs (weight −p, p > 0)
    ⋮         │
   xₙ₊ₘ ─(−p)─┘
~~~
Explain under it (3 lines): n excitatory inputs carry weight +w and m inhibitory inputs carry weight −p; the neuron sums them into y_in and compares the sum with θ; the binary output can feed other MP neurons.

### 4. Components of the model
1. **Inputs (x₁ … xₙ₊ₘ):** binary signals, 0 (off) or 1 (on).
2. **Excitatory connections (+w):** push the neuron towards firing; in the strict model all excitatory weights into a neuron are **equal**.
3. **Inhibitory connections (−p):** push it away from firing; with absolute inhibition one active inhibitory input **vetoes** firing.
4. **Net input:** y_in = Σ xᵢwᵢ = w·(active excitatory inputs) − p·(active inhibitory inputs).
5. **Threshold θ:** a fixed number; fire only if y_in ≥ θ.
6. **Output y:** 1 (fires) or 0 (does not fire).

### 5. Firing rule (activation function)
~~~
          ┌ 1   if y_in ≥ θ        (neuron fires)
   y  =   ┤
          └ 0   if y_in < θ        (neuron does not fire)
~~~
> [!example] ✏️ Draw this (Diagram 2: binary step with threshold θ)
~~~
   y
   1 ┤          ●━━━━━━━━━
     │          ┃
   0 ┤━━━━━━━━━━○
     └──────────┼─────────► y_in
                θ
~~~
This is the **binary step function** with threshold θ — the all-or-none firing of a real neuron.

### 6. Threshold and absolute inhibition
**Absolute inhibition** means the neuron must not fire if any inhibitory input is active, whatever the excitatory inputs do. The largest net input with one inhibitory input on is when all n excitatory inputs are on: y_in = n·w − p. For the neuron to stay off, this must be below θ:

**θ > n·w − p**  (and θ ≤ n·w, so that the neuron can fire at all).

**Worked example:** n = 2 excitatory inputs (w = 1), 1 inhibitory input (p = 1). Condition θ > 2(1) − 1 = 1 → choose **θ = 2**. Net input y_in = x₁ + x₂ − x₃.

| x₁ | x₂ | x₃ (inhibitory) | y_in = x₁ + x₂ − x₃ | y (θ = 2) |
|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 |
| 0 | 0 | 1 | −1 | 0 |
| 0 | 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 1 | 0 | 0 | 1 | 0 |
| 1 | 0 | 1 | 0 | 0 |
| 1 | 1 | 0 | 2 | **1** |
| 1 | 1 | 1 | 1 | 0 |

The neuron fires only for (1, 1, 0) — it computes x₁ AND x₂ AND NOT x₃ — and whenever x₃ = 1 the output is 0.

### 7. Working of the MP neuron (steps)
1. **Receive** the binary inputs at time t.
2. **Weight** each input: +w for excitatory, −p for inhibitory.
3. **Sum:** y_in = Σ xᵢwᵢ.
4. **Compare** with θ: y = 1 if y_in ≥ θ, else 0.
5. **Transmit** y at time t + 1 — one time step (**synaptic delay**) per connection.

### 8. Designing logic gates — the method
1. Write the truth table of the function.
2. Choose weights: +1 for inputs that should help, −1 for inputs that should block.
3. Compute y_in for every row.
4. Choose θ so that every 1-row has y_in ≥ θ and every 0-row has y_in < θ.
5. If no θ works, the function is not linearly separable → use more neurons in layers.

> [!example] ✏️ Draw this (Diagram 3: flowchart for designing an MP gate)
~~~
        ┌──────────────────────────────┐
        │ 1. Write the truth table     │
        └──────────────┬───────────────┘
                       ▼
        ┌──────────────────────────────┐
        │ 2. Choose weights: +1 helps, │
        │    −1 blocks (inhibitory)    │
        └──────────────┬───────────────┘
                       ▼
        ┌──────────────────────────────┐
        │ 3. Compute y_in for each row │
        └──────────────┬───────────────┘
                       ▼
        ◇ Is there a θ with every 1-row ≥ θ ◇
        ◇ and every 0-row < θ ?             ◇
              yes │                │ no
                  ▼                ▼
   ┌────────────────────┐  ┌──────────────────────────┐
   │ 4. One neuron with │  │ 5. Not linearly separable│
   │ that θ; verify all │  │ split into gates, add a  │
   │ rows               │  │ hidden layer, verify     │
   └────────────────────┘  └──────────────────────────┘
~~~
Label the decision diamond: it is the linear-separability test.

**Why the method works.** The neuron's output depends only on whether y_in is above or below θ, so the design reduces to an ordering question: every row that must give 1 needs a larger y_in than every row that must give 0. If the largest "0-row" value is below the smallest "1-row" value, any θ in between works; if they overlap, no single neuron can do it. *Three-input example (the PU question):* Y = (X1 AND X2) OR (NOT X3) with weights (1, 1, −2) gives 1-rows with y_in ∈ {0, 1, 2} and 0-rows with y_in ∈ {−2, −1}, so θ = 0 works with a single neuron (full table in Part C).

### 9. AND, OR and AND-NOT
> [!example] ✏️ Draw this (Diagram 4: AND, OR and AND-NOT neurons)
~~~
   AND                          OR                           AND-NOT (x₁ AND NOT x₂)
   x₁ ─(1)─┐                    x₁ ─(1)─┐                    x₁ ─(+1)─┐
           ├─► Σ ─► [≥ 2] ─► y          ├─► Σ ─► [≥ 1] ─► y           ├─► Σ ─► [≥ 1] ─► y
   x₂ ─(1)─┘                    x₂ ─(1)─┘                    x₂ ─(−1)─┘
~~~
**Combined truth table (all three gates):**

| x₁ | x₂ | y_in = x₁ + x₂ | **AND** (θ = 2) | **OR** (θ = 1) | y_in = x₁ − x₂ | **x₁ AND NOT x₂** (θ = 1) |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 0 | 1 | −1 | 0 |
| 1 | 0 | 1 | 0 | 1 | 1 | 1 |
| 1 | 1 | 2 | 1 | 1 | 0 | 0 |

**How θ is chosen:**
- **AND:** only (1,1) gives y_in = 2; the others give at most 1 → θ = 2 (any 1 < θ ≤ 2 works).
- **OR:** every row with an active input gives y_in ≥ 1; only (0,0) gives 0 → θ = 1 (any 0 < θ ≤ 1 works).
- **AND-NOT:** only (1,0) gives y_in = 1; the others give 0 or −1 → θ = 1. (Another valid textbook design: weights (2, −1), θ = 2.)
- **NOT** (one input): w = −1, θ = 0 → x = 0 gives y_in = 0 ≥ 0 → 1; x = 1 gives −1 → 0.

### 10. Linear separability — why one neuron works for these gates
The neuron fires when x₁w₁ + x₂w₂ ≥ θ, so the boundary **x₁w₁ + x₂w₂ = θ** is a **straight line**. A function is **linearly separable** if one straight line separates its 1-points from its 0-points.
> [!example] ✏️ Draw this (Diagram 5: linear separability)
~~~
   AND                           OR                            XOR
   x₂                            x₂                            x₂
   1 ┤ ○      ●                  1 ┤ ●      ●                  1 ┤ ●      ○
     │   ╲                         │ ╲                           │
     │     ╲ x₁+x₂=2               │   ╲ x₁+x₂=1                 │   no single
   0 ┤ ○     ○                   0 ┤ ○  ╲   ●                  0 ┤ ○      ●  line works
     └──┼──────┼── x₁              └──┼──────┼── x₁              └──┼──────┼── x₁
        0      1                      0      1                      0      1
   ● = output 1, ○ = output 0
~~~

### 11. XOR — why a single MP neuron cannot do it (proof — write this)
XOR gives 1 for (0,1) and (1,0), and 0 for (0,0) and (1,1). Suppose one neuron with weights w₁, w₂ and threshold θ computes it:
1. (0,0) → 0 ⇒ 0 < θ, so **θ > 0**.
2. (1,0) → 1 ⇒ **w₁ ≥ θ**.  (0,1) → 1 ⇒ **w₂ ≥ θ**.
3. Adding: w₁ + w₂ ≥ 2θ > θ (since θ > 0).
4. But (1,1) → 0 needs **w₁ + w₂ < θ**. Contradiction ⇒ **impossible**.

Geometrically, XOR's 1s are on one diagonal and its 0s on the other (graph in §10), so it needs **two lines** — two neurons in a hidden layer.

### 12. XOR with a two-layer MCP network
**Idea:** XOR = **(x₁ AND NOT x₂) OR (x₂ AND NOT x₁)**.
- Hidden **Z₁ = x₁ AND NOT x₂**: weights (+1, −1), θ = 1.
- Hidden **Z₂ = x₂ AND NOT x₁**: weights (−1, +1), θ = 1.
- Output **Y = Z₁ OR Z₂**: weights (+1, +1), θ = 1.

> [!example] ✏️ Draw this (Diagram 6: XOR network)
~~~
   x₁ ──(+1)──► Z₁ ◄──(−1)── x₂        Z₁ = x₁ AND NOT x₂   (θ = 1)
   x₁ ──(−1)──► Z₂ ◄──(+1)── x₂        Z₂ = x₂ AND NOT x₁   (θ = 1)
                │         │
              (+1)      (+1)
                └──► Y ◄──┘            Y  = Z₁ OR Z₂        (θ = 1)
~~~

| x₁ | x₂ | z₁_in = x₁ − x₂ | z₁ | z₂_in = −x₁ + x₂ | z₂ | y_in = z₁ + z₂ | **y** | XOR |
|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | **0** | 0 ✔ |
| 0 | 1 | −1 | 0 | 1 | 1 | 1 | **1** | 1 ✔ |
| 1 | 0 | 1 | 1 | −1 | 0 | 1 | **1** | 1 ✔ |
| 1 | 1 | 0 | 0 | 0 | 0 | 0 | **0** | 0 ✔ |

> [!success] Answer
> XOR is solved by hidden units Z₁, Z₂ (each one straight line) and an OR output that combines the two regions. **Hidden layers make non-linearly separable problems solvable.** Because each connection costs one time step, the output appears two steps after the input.

**How the XOR network works (mechanism).** Each hidden neuron draws one straight line: Z₁ fires only at the corner (1, 0) and Z₂ only at the corner (0, 1). The hidden layer therefore **re-codes** each input into a new pair (z₁, z₂):

| Input (x₁, x₂) | Hidden code (z₁, z₂) | Output y = z₁ OR z₂ |
|---|---|---|
| (0, 0) | (0, 0) | 0 |
| (0, 1) | (0, 1) | 1 |
| (1, 0) | (1, 0) | 1 |
| (1, 1) | (0, 0) | 0 |

Both 0-rows of XOR land on the same point (0, 0) in hidden space, while the 1-rows land on (0, 1) and (1, 0). In this new space a single OR line z₁ + z₂ = 1 separates them. The hidden layer has turned a non-separable problem into a separable one.

> [!example] ✏️ Draw this (Diagram 7: XOR in input space and in hidden space)
~~~
   INPUT SPACE (x₁, x₂)                 HIDDEN SPACE (z₁, z₂)
   x₂                                   z₂
   1 ┤ ●(0,1)     ○(1,1)                1 ┤ ●  ← from (0,1)
     │                                    │  ╲   OR line z₁ + z₂ = 1
   0 ┤ ○(0,0)     ●(1,0)                0 ┤ ○  ╲ ●  ← from (1,0)
     └──┼──────────┼── x₁                 └──┼────┼──── z₁
        0          1                         0    1
   no single line separates ● from ○    ○ at (0,0) holds BOTH (0,0) and (1,1)
~~~
Label the two spaces, the points and the OR line; write "hidden layer re-codes the inputs" between them.

**Timing (synaptic delay).** Each connection costs one time step:

| Time | What happens |
|---|---|
| t | Inputs x₁, x₂ arrive |
| t + 1 | Hidden neurons Z₁, Z₂ compute and fire |
| t + 2 | Output neuron Y computes Z₁ OR Z₂; XOR is available |


### 13. Features of the MP model
1. **All-or-none** binary output, like a spike.
2. **Fixed threshold** per neuron.
3. **Equal excitatory weights** into a neuron.
4. **Absolute inhibition:** θ > nw − p.
5. **Synaptic delay:** one time step per connection.
6. **No learning:** weights and structure are fixed.
7. **Logic power:** AND, OR and NOT neurons can build any Boolean function.

### 14. Limitations, advantages and applications
**Limitations:** no learning (weights designed by hand) · binary data only · one neuron = one straight line, so XOR needs layers · equal excitatory weights cannot express that one input matters more · biologically too simple · design effort grows fast with problem size.

| Advantages | Limitations |
|---|---|
| Very simple; easy to analyse and verify by truth table | No learning |
| First model linking neurons to logic | Binary inputs and outputs only |
| Any Boolean function possible with layers | Single neuron fails on XOR |
| Fast: one sum and one comparison | Not biologically realistic |

**Applications:** threshold-logic circuits (gates built from neuron-like units) · the theory of computation (neural nets are as powerful as logic circuits) · simple on/off rules, e.g., alarm = door open AND armed AND NOT owner present · teaching linear separability and the need for hidden layers.

### 15. Comparison tables (always include)

| Basis | MP neuron (1943) | Perceptron (1958) |
|---|---|---|
| Weights | Fixed, set by designer | Adjustable, learned |
| Learning | None | Perceptron learning rule |
| Inputs | Binary | Binary, bipolar or real |
| Bias | Not used (threshold only) | Learnable bias |
| Inhibition | Absolute (veto) | Negative weights, no veto |
| Purpose | Logic computation | Pattern classification |

| Gate | w₁ | w₂ | θ | Linearly separable? | Neurons needed |
|---|---|---|---|---|---|
| AND | 1 | 1 | 2 | Yes | 1 |
| OR | 1 | 1 | 1 | Yes | 1 |
| AND-NOT | 1 | −1 | 1 | Yes | 1 |
| NOT (1 input) | −1 | — | 0 | Yes | 1 |
| XOR | — | — | — | **No** | 3 (2 hidden + 1 output) |

### 16. Conclusion
- The MP neuron is the first neuron model: binary inputs, fixed excitatory/inhibitory weights, a threshold and a binary output; absolute inhibition needs θ > nw − p.
- AND (θ = 2), OR (θ = 1) and AND-NOT ((1, −1), θ = 1) each need one neuron because they are linearly separable.
- XOR is not linearly separable — the four inequalities contradict — but a two-layer MP network solves it.
- The model cannot learn; adding learnable weights gives the Hebb net, perceptron and Adaline, the rest of this unit.

---

## Part C — The 7-mark answer (about 3.5-4 pages)

**Likely 7-mark question:** "Design a McCulloch-Pitts (M-P) neural model to realize the logic function Y = (X1 AND X2) OR (NOT X3) using binary inputs. Determine the suitable weights, threshold (θ), and verify the truth table." [Pre-University 21-11-2026, Q4(a)]

*Page plan: Page 1: introduction, definition, Diagram 1 (M-P neuron), design method and why it works · Page 2: truth table, Method 1 (two-layer network) with Diagram 2 and gate checks · Page 3: Method 2 (single neuron) with the weight inequalities · Page 3½: verification table, boxed answer, comparison, conclusion.*

### 1. Introduction
The McCulloch-Pitts (M-P) neuron (1943) was the first mathematical model of a neuron. It has no learning: the designer chooses the weights and threshold by analysing the truth table. Any logic function can be built from M-P neurons gate by gate, and a linearly separable function can be built with a single neuron.

### 2. Definition
> [!note] Definition
> The **M-P neuron** is a binary threshold unit: inputs xᵢ ∈ {0, 1}, fixed weights (excitatory positive, inhibitory negative), net input **y_in = Σ xᵢwᵢ**, and output **y = 1 if y_in ≥ θ, else 0**, where θ is the threshold.

### 3. Diagram 1: M-P neuron
> [!example] ✏️ Draw this
~~~
  x₁ ──(+w)──┐   excitatory
  x₂ ──(+w)──┼──► [ y_in = Σxᵢwᵢ ] ──► [ y = 1 if y_in ≥ θ, else 0 ] ──► y
  x₃ ──(−p)──┘   inhibitory
~~~

### 4. Design method
1. Write the truth table of the function.
2. Split it into basic gates (AND, OR, NOT), or test whether one straight line separates the 1s from the 0s.
3. Choose weights and θ for each neuron so that every row gives the right output.
4. Verify all rows.

**Why it works:** the output depends only on whether y_in reaches θ, so every row that must give 1 needs a larger net input than every row that must give 0. If the smallest "1-row" value is above the largest "0-row" value, any θ between them works and one neuron is enough; if they overlap, the function must be built from several neurons in layers.

### 5. Truth table of Y = (X1 AND X2) OR (NOT X3)

| X1 | X2 | X3 | X1 AND X2 | NOT X3 | Y |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | **1** |
| 0 | 0 | 1 | 0 | 0 | **0** |
| 0 | 1 | 0 | 0 | 1 | **1** |
| 0 | 1 | 1 | 0 | 0 | **0** |
| 1 | 0 | 0 | 0 | 1 | **1** |
| 1 | 0 | 1 | 0 | 0 | **0** |
| 1 | 1 | 0 | 1 | 1 | **1** |
| 1 | 1 | 1 | 1 | 0 | **1** |

### 6. Method 1: two-layer M-P network (gate by gate)
> [!example] ✏️ Draw this (Diagram 2)
~~~
 X1 ──(+1)──┐
            ├──► [Z1: θ = 2] ──(+1)──┐
 X2 ──(+1)──┘     (AND)              ├──► [Y: θ = 1] ──► Y
                                     │      (OR)
 X3 ──(−1)──────► [Z2: θ = 0] ──(+1)─┘
                   (NOT)
~~~
- **Z1 = X1 AND X2:** w = (1, 1), θ = 2; net = 0, 1, 1, 2, so it fires only for (1, 1).
- **Z2 = NOT X3:** inhibitory weight −1, θ = 0; X3 = 0 gives net 0 ≥ 0 (fires), X3 = 1 gives −1 < 0 (does not).
- **Y = Z1 OR Z2:** w = (1, 1), θ = 1; fires if either is 1.

### 7. Method 2: a single M-P neuron
Keep w₁ = w₂ = 1 and θ = 0, and find w₃ from the X3 = 1 rows:
- (1, 1, 1) → Y = 1: 2 + w₃ ≥ 0, so **w₃ ≥ −2**.
- (0, 1, 1) and (1, 0, 1) → Y = 0: 1 + w₃ < 0, so **w₃ < −1**.
- (0, 0, 1) → Y = 0: w₃ < 0.
- Together −2 ≤ w₃ < −1, so the integer choice is **w₃ = −2**.

Why θ = 0: input (0, 0, 0) must give Y = 1 and its net is always 0, so θ ≤ 0. The 1-rows have net ≥ 0 and the 0-rows have net ≤ −1, so any −1 < θ ≤ 0 works; θ = 0 is natural. When X3 = 0 the net X1 + X2 ≥ 0 always fires (the NOT X3 part); when X3 = 1 the net X1 + X2 − 2 reaches 0 only for X1 = X2 = 1 (the AND part).

> [!example] ✏️ Draw this (Diagram 3)
~~~
  X1 ──(+1)──┐
  X2 ──(+1)──┼──► [ y_in = X1 + X2 − 2·X3 ] ──► [ θ = 0 ] ──► Y
  X3 ──(−2)──┘
~~~

### 8. Verification (both designs)

| X1 X2 X3 | net = X1 + X2 − 2X3 | y (θ = 0) | Z1 | Z2 | Two-layer Y | Target |
|---|---|---|---|---|---|---|
| 0 0 0 | 0 | 1 | 0 | 1 | 1 | 1 ✓ |
| 0 0 1 | −2 | 0 | 0 | 0 | 0 | 0 ✓ |
| 0 1 0 | 1 | 1 | 0 | 1 | 1 | 1 ✓ |
| 0 1 1 | −1 | 0 | 0 | 0 | 0 | 0 ✓ |
| 1 0 0 | 1 | 1 | 0 | 1 | 1 | 1 ✓ |
| 1 0 1 | −1 | 0 | 0 | 0 | 0 | 0 ✓ |
| 1 1 0 | 2 | 1 | 1 | 1 | 1 | 1 ✓ |
| 1 1 1 | 0 | 1 | 1 | 0 | 1 | 1 ✓ |

> [!success] Answer
> **Single neuron:** w₁ = 1, w₂ = 1, w₃ = −2, θ = 0. **Two-layer:** Z1 = AND (1, 1; θ = 2), Z2 = NOT (−1; θ = 0), Y = OR (1, 1; θ = 1). All 8 rows match.

### 9. Comparison: single-neuron vs two-layer design

| Basis | Single neuron | Two-layer network |
|---|---|---|
| Neurons | 1 | 3 (Z1, Z2, Y) |
| Design effort | Solve inequalities | Mechanical: one gate per part |
| Works for any function? | Only linearly separable | Yes (any Boolean function) |
| Time steps | One | Two (one synaptic delay per layer) |

**Limitation of the M-P approach:** weights are fixed by hand, with no learning, and a non-separable function such as XOR always needs layers.

### 10. Conclusion
All 8 rows match. The function is linearly separable, so one M-P neuron with an inhibitory weight on X3 (w = 1, 1, −2; θ = 0) is enough; the two-layer AND-NOT-OR network shows the general gate-by-gate design method. The single neuron answers in one time step; the two-layer network needs two (one synaptic delay per layer) but can be built for any Boolean function, including XOR.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker: **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) What is the McCulloch–Pitts neuron?
**Definition.** The **McCulloch–Pitts (MP) neuron**, proposed in 1943 by Warren McCulloch and Walter Pitts, is the first mathematical model of a neuron. It has binary inputs, fixed excitatory (+w) or inhibitory (−p) weights, and outputs **1 if the net input reaches a threshold θ, otherwise 0**.

**Explanation.** The model keeps only the essentials of a biological neuron: inputs, connection strengths, summation and an all-or-none decision. It computes y_in = Σ xᵢwᵢ and applies the binary step y = 1 if y_in ≥ θ. Its weights and threshold are chosen by the designer from the truth table; nothing is learned. McCulloch and Pitts showed that networks of these units can compute any Boolean function, which linked the brain to logic and computing.

~~~
   x₁ ──(+w)──┐
   x₂ ──(+w)──┼──► Σ ──► [ y = 1 if y_in ≥ θ ] ──► y
   x₃ ──(−p)──┘
~~~

**Key points.**
- Binary inputs and output (0/1).
- Fixed weights; all excitatory weights into a neuron are equal.
- Absolute inhibition: θ > nw − p, so one active inhibitory input vetoes firing.
- One synaptic delay (time step) per connection.

**Example.** AND: w = (1, 1), θ = 2 fires only for (1, 1). OR: w = (1, 1), θ = 1 fires for any active input.

**Conclusion.** The MP neuron is the fixed-weight ancestor of the perceptron and every later model.

### (b) State the condition for absolute inhibition.
**Statement.** In an MP neuron with n excitatory inputs of weight w and inhibitory inputs of weight −p, **absolute inhibition** (the neuron never fires when any inhibitory input is active) requires

**θ > n·w − p**  (and θ ≤ n·w so that the neuron can fire at all).

**Explanation.** The worst case for inhibition is when all n excitatory inputs are on and one inhibitory input is on: then y_in = n·w − p. If even this largest net input stays below θ, then every other combination with an inhibitory input on is smaller still, so the neuron can never fire. The second condition makes sure that with no inhibition and all excitatory inputs on, y_in = n·w reaches θ.

**Worked example.** n = 2, w = 1, p = 1: θ > 2(1) − 1 = 1, so choose **θ = 2**. Net input y_in = x₁ + x₂ − x₃.

| x₁ | x₂ | x₃ (inhibitory) | y_in | y (θ = 2) |
|---|---|---|---|---|
| 1 | 1 | 0 | 2 | **1** |
| 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 0 |

**Key points.**
- The neuron fires only for (1, 1, 0): it computes x₁ AND x₂ AND NOT x₃.
- Whenever x₃ = 1 the output is 0, whatever x₁ and x₂ are.
- This is how the MP model builds NOT and "AND NOT" logic.

**Conclusion.** θ > nw − p gives an inhibitory input a veto over firing.

### (c) Why can't one MP neuron compute XOR?
**Answer in one line.** One MP neuron fires when w₁x₁ + w₂x₂ ≥ θ, so its boundary is a **single straight line**; XOR is **not linearly separable**, so no weights and threshold can work.

**Explanation.** XOR gives 1 for (0,1) and (1,0) and 0 for (0,0) and (1,1). The 1s lie on one diagonal of the square and the 0s on the other, so any straight line leaves at least one point on the wrong side.

**Proof by contradiction.** Suppose weights w₁, w₂ and threshold θ compute XOR.
1. (0,0) → 0: 0 < θ, so **θ > 0**.
2. (1,0) → 1: **w₁ ≥ θ**; (0,1) → 1: **w₂ ≥ θ**.
3. Adding: w₁ + w₂ ≥ 2θ > θ (because θ > 0).
4. But (1,1) → 0 needs **w₁ + w₂ < θ**. Contradiction, so no such neuron exists.

~~~
   x₂
   1 ┤ ●(0,1)=1   ○(1,1)=0
   0 ┤ ○(0,0)=0   ●(1,0)=1     ● and ○ on opposite diagonals: no single line
     └──┼──────────┼── x₁
~~~

**Key points.**
- One neuron = one line; XOR needs two lines.
- AND, OR and AND-NOT are linearly separable and need one neuron each.
- The fix is a hidden layer: XOR = (x₁ AND NOT x₂) OR (x₂ AND NOT x₁).

**Example.** Minsky and Papert (1969) used this same limit of single-layer networks, which led to the decline of neural-network research.

**Conclusion.** XOR needs at least two layers of MP neurons.

### (d) Design an MP network for XOR.
**Idea.** XOR is not linearly separable, so split it into separable parts: **XOR = (x₁ AND NOT x₂) OR (x₂ AND NOT x₁)**. Each part is one MP neuron in a hidden layer, and an OR neuron combines them.

**Design.**
- Hidden **Z₁ = x₁ AND NOT x₂:** weights (+1, −1), θ = 1.
- Hidden **Z₂ = x₂ AND NOT x₁:** weights (−1, +1), θ = 1.
- Output **Y = Z₁ OR Z₂:** weights (+1, +1), θ = 1.

~~~
   x₁ ──(+1)──► Z₁ ◄──(−1)── x₂      Z₁ = x₁ AND NOT x₂ (θ = 1)
   x₁ ──(−1)──► Z₂ ◄──(+1)── x₂      Z₂ = x₂ AND NOT x₁ (θ = 1)
                │          │
              (+1)       (+1)
                └──► Y ◄───┘          Y = Z₁ OR Z₂ (θ = 1)
~~~

**Verification.**

| x₁ | x₂ | z₁_in = x₁ − x₂ | z₁ | z₂_in = x₂ − x₁ | z₂ | y_in = z₁ + z₂ | y |
|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 ✓ |
| 0 | 1 | −1 | 0 | 1 | 1 | 1 | 1 ✓ |
| 1 | 0 | 1 | 1 | −1 | 0 | 1 | 1 ✓ |
| 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 ✓ |

**Key points.**
- Each hidden neuron draws one line; the output combines the two regions.
- Inhibitory weights (−1) make the "AND NOT" parts.
- The output appears two time steps after the input (one per layer).

**Conclusion.** Three MP neurons in two layers compute XOR, showing why hidden layers are needed.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Architecture + step graph + inhibition table + three gate diagrams + combined truth table + separability graph + XOR proof + XOR network fill 4–5 pages.

## Check your understanding
1. In the §6 example, why would θ = 1 break absolute inhibition even though it still lets (1, 1, 0) fire? *Hint:* compute y_in for (1, 1, 1) and (1, 0, 0).
2. AND and OR use the same weights (1, 1). What does changing θ do to the decision line, and why can no value of θ turn this neuron into XOR? *Hint:* the line x₁ + x₂ = θ only slides; it never bends.
3. Could XOR be built with only one hidden neuron plus the output neuron (if the output neuron also sees x₁ and x₂ directly)? What would that hidden neuron have to detect? *Hint:* XOR is OR except for one row.

> [!tip] Remember (last-minute)
> - MP 1943: binary in/out, **fixed** weights, fire if y_in ≥ θ, **no learning**.
> - Excitatory +w (all equal), inhibitory −p; **absolute inhibition θ > nw − p**.
> - AND (1, 1) θ = 2 · OR (1, 1) θ = 1 · AND-NOT (1, −1) θ = 1 · NOT −1, θ = 0.
> - XOR proof: θ > 0, w₁ ≥ θ, w₂ ≥ θ ⇒ w₁ + w₂ > θ, but (1,1) needs < θ.
> - XOR = (x₁ ANDNOT x₂) OR (x₂ ANDNOT x₁): 2 hidden + 1 output, all θ = 1.

---
Previous: [[NN-U1-08 Applications of ANN]] · Next: [[NN-U2-02 Hebb Network with AND and OR]] · [[NN-U2 - Quick Revision]]
