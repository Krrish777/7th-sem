---
type: "topic"
subject: "Neural Networks"
unit: 4
syllabus_topics:
  - "Associative Memory Networks: Auto associative and Hetero associative memory and their architecture"
priority: "P1 — very high"
past_paper_count: 2
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit IV · Topic 1: Associative Memory and Its Types (exam-answer format)

*[outside prof's notes]: Sivanandam & Deepa ch. 4 (associative memory networks: introduction, auto/hetero-associative nets, iterative nets, BAM), Zurada ch. 6 (associative memories: basic concepts, linear associator, recurrent memories), Haykin ch. 2 (memory), Kosko (BAM)* · [[NN-U4 - Quick Revision]] · [[NN - Home]]

> [!danger] ⭐ PRIORITY 1: asked in the real GU university paper as a long answer, or in both papers. Study this first and write it at full length.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q8 Explain the architecture of associative memory in detail (+ retrieval algorithm) [14]
> - PU Q1(f) Auto- vs hetero-associative memory [2]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list.

---

## Part A — Understand it
**Builds on:** [[NN-U3-04 Correlation Learning Rule]] · [[NN-U3-02 Hebbian Learning Rule]]

**The problem.** Computer memory finds data by **address**: you must know exactly where an item is, and a wrong or partial address gives the wrong item or nothing. Human memory works by **content**: two notes of a song or part of a face bring back the whole thing, even when the cue is noisy. Can a neural network store patterns so that they can be recalled from a partial or distorted version of themselves?

**The core idea.** Store pattern pairs s : t in a single weight matrix W, chosen so that multiplying a stored input by W reproduces its partner. Then recall is just y = f(xW). Because every pattern is spread across all the weights, a key that is only partly right still lands closest to the right stored pattern. Such a network is an **associative** or **content-addressable memory**.

**How it works inside.** Training is one pass of the Hebb / outer-product rule: each pair adds sᵀt (column × row) to W. During recall, xW works out how similar x is to each stored input and adds up their partners, weighted by those similarities; the threshold f then picks the side the strongest vote is on. If each pattern is stored with **itself** (t = s), the memory is **auto-associative** and repairs noisy patterns; if it is stored with a **different** pattern, it is **hetero-associative** and maps one pattern to another. If recall is one pass, the memory is **feedforward**; if the output is fed back and recall repeats until nothing changes, it is **recurrent** (e.g. BAM).

**Where it breaks.** All patterns share the same weights, so they interfere with each other. Similar patterns or too many patterns make the unwanted "votes" (crosstalk) swamp the right one, giving wrong, mixed or never-stored (spurious) outputs. That is why capacity is limited and why bipolar, nearly orthogonal patterns work best.

---

## Part B — 14-mark answer (about 7–8 pages)

> [!tip] Exam focus
> **(a) Asked in the real papers:** GU Q8 "Explain the architecture of associative memory in detail. Also discuss its retrieval algorithm." [14] · PU Q1(f) "Define Auto-associative memory and distinguish it from Hetero-associative memory." [2].
> **(b) Likely 14-mark variants and (c) what to write, in order:**
> 1. *"Explain the architecture of associative memory in detail; discuss its retrieval algorithm."* (GU Q8) → §1, §2, Diagram 1, §4 table, §5 with Diagrams 2–3 and the storage vs recall table, §6 (Diagrams 4–6), §6.3 architecture table, §7 (Diagram 7), §8, §12. For more on training and the retrieval steps with a worked trace, add §4–§6 of [[NN-U4-02 Hebb Rule and Outer Product Training]]. Worked full answer: [[GU T-11680 Units III-IV (Q6-Q9)]].
> 2. *"What is associative memory? Explain its types with architecture."* → the whole of Part B, §1–§12.
> 3. *"Differentiate auto- and hetero-associative memory (with diagrams and an example)."* → §2, Diagram 4, §6.1–§6.2 with both diagrams and the comparison table, §6.3 table, §8; for a numerical use [[NN-U4-03 Auto-associative Memory Network]] §6 and [[NN-U4-04 Hetero-associative Memory Network]] §6.
> 4. *"Compare content-addressable and address-addressable memory."* → §1, §2, Diagram 1, §4 table, §5 (why recall works), §9–§10.

**Likely questions [predicted]:** "What is associative memory? Explain its types with architecture." · "Differentiate auto-associative and hetero-associative memory." · "Compare content-addressable memory with address-addressable memory." (The predicted ones are not from a paper.)

**Asked in the real pre-university paper:** "Define Auto-associative memory and distinguish it from Hetero-associative memory." [Pre-University 21-11-2026, Q1(f), 2 marks] · The 7-mark questions on each type, Q8(a) (auto) and Q8(b) (hetero) [Pre-University 21-11-2026], are answered in the next notes.

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (address vs content access) |
| 2 | Content- vs address-addressable table · Diagram 2 (store and recall) · why recall works (signal + crosstalk) |
| 3 | Retrieval algorithm (steps) · Diagram 3 (retrieval flowchart) · storage vs recall table |
| 4 | Diagram 4 (classification tree) · auto-associative: Diagram 5 + points |
| 5 | Hetero-associative: Diagram 6 + points · auto vs hetero table |
| 6 | Architecture in detail (table: auto, hetero, BAM) · feedforward vs recurrent: Diagram 7 + table |
| 7 | Small example (recall by content) · characteristics |
| 7½–8 | Advantages/limitations table · applications · conclusion |

### 1. Introduction
- Conventional computer memory stores each item at a numbered **address**; to get the item back you must know the exact address. A wrong or partial address gives the wrong item or nothing.
- Human memory works differently: a **partial or distorted cue** (a smell, part of a face, a few words of a song) brings back the whole memory. We recall by **association**.
- **Associative memory networks** copy this: they store a set of patterns in the connection weights and retrieve the stored pattern that best matches the input.
- The patterns are not stored at separate places — they are **superimposed** in one weight matrix, so the memory is **distributed**, like knowledge in the brain.
- These networks are single-layer (or two-layer for BAM), trained in one pass with the **Hebb rule / outer-product rule**, and are the subject of the whole of Unit IV.

### 2. Definition (draw a box around it)
> [!note] Definition
> An **associative memory** is a neural network that stores a set of pattern pairs s(p) : t(p) in its weight matrix and, when presented with an input vector — which may be **incomplete or noisy** — retrieves the stored pattern **associated** with it. Access is by **content**, not by address, so it is a **content-addressable memory (CAM)**. All pairs are stored together (distributed) in one weight matrix, usually set in one pass by the **Hebb / outer-product rule** W = Σ sᵀ(p) t(p).

Two operations define it:
- **Storage (encoding / training / insertion):** compute W from the pairs.
- **Recall (decoding / testing / retrieval):** given a key x, compute y = f(xW) (repeated for recurrent nets).

### 3. Diagram 1 — Address access vs content access
> [!example] ✏️ Draw this in the exam
> *Label:* RAM with exact address and locations; associative memory with a partial key, matrix W and "nearest stored pattern".
~~~
  ADDRESS-ADDRESSABLE (RAM)                 CONTENT-ADDRESSABLE (associative)
  address 0101 ──► ┌───────────┐            partial / noisy key ──► ┌──────────────┐
                   │ 0100: A   │                  "10?1 1"           │ all patterns │
                   │ 0101: B ◄─┼─ exact       ─────────────────────► │ superimposed │
                   │ 0110: C   │  location                           │ in matrix W  │
                   └─────┬─────┘                                     └──────┬───────┘
                         ▼                                                  ▼
                   returns B (only if                              returns the stored
                   address is exact)                               pattern closest to key
~~~
Explain under it: RAM needs the exact address and returns whatever is stored there; an associative memory needs only part of the content and returns the nearest stored pattern.

### 4. Content-addressable vs address-addressable memory (always include)

| Basis | Address-addressable memory (RAM) | Content-addressable (associative) memory |
|---|---|---|
| Access by | Address (location number) | Content (part of the pattern itself) |
| Storage | Each item at its own location | All items superimposed in one weight matrix |
| Partial / wrong key | Fails or returns wrong data | Still recalls the nearest stored pattern |
| Damage to part of memory | That item is lost | Graceful degradation — all items slightly worse |
| Capacity | Exactly the number of locations | Limited by crosstalk; depends on pattern similarity |
| Speed of search | Must know or search addresses | Parallel: one matrix product |
| Analogy | Finding a page by page number | Recalling a whole song from two notes |

### 5. How an associative memory works (store and recall)
> [!example] ✏️ Draw this — Diagram 2: storage and recall
> *Label:* the pairs, W = Σ sᵀt (storage, once), key x, y_in = xW, step f, recalled pattern.
~~~
   STORAGE (once)                               RECALL (each query)
   pairs s(1):t(1) … s(P):t(P)                  key x (maybe noisy)
           │                                          │
           ▼                                          ▼
   W = Σₚ sᵀ(p) t(p)  (outer products)  ────►   y_in = x · W
                                                      │
                                                      ▼
                                              y = f(y_in)  (step function)
                                                      │
                                                      ▼
                                          stored pattern associated with x
~~~
- **Storage** is one pass, no iteration, no error — each pair adds its outer product to W.
- **Recall** multiplies the key by W and applies a threshold (bipolar: +1 if > 0, −1 if < 0).
- Recall works because x·W = (similarity of x to each stored s) × (its t), summed; the most similar stored pattern dominates (details: [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]]).

**Why recall works (three lines of algebra).** With W = Σₚ sᵀ(p) t(p) and a key x close to the stored s(k):
- y_in = x W = Σₚ (x · s(p)) t(p), where x · s(p) is the dot product (similarity) of the key with stored input p.
- = **(x · s(k)) t(k)** + **Σ_{p ≠ k} (x · s(p)) t(p)** = **signal** + **crosstalk**.
- If the stored inputs are nearly **orthogonal** (x · s(p) ≈ 0 for p ≠ k), the crosstalk is small, the signal term has the sign pattern of t(k), and the step function returns exactly t(k).

**Retrieval (recall) algorithm (Sivanandam)**
1. **Step 0:** set the weights by the Hebb / outer-product rule, W = Σ sᵀ(p) t(p).
2. **Step 1:** for each test (key) vector x, do Steps 2–4.
3. **Step 2:** set the activations of the input units equal to x.
4. **Step 3:** compute the net input of each output unit, **y_inⱼ = Σᵢ xᵢ wᵢⱼ** (y_in = xW).
5. **Step 4:** apply the activation: **yⱼ = +1 if y_inⱼ > 0, −1 if y_inⱼ < 0** (binary targets: 1 if > 0, else 0).
6. **Recurrent nets only:** feed y back as the new input and repeat Steps 3–4 until y stops changing.

> [!example] ✏️ Draw this — Diagram 3: retrieval flowchart
> *Label:* stored W, key x, y_in = xW, step function, the "changed?" loop for recurrent nets, output y.
~~~
   START: W stored by W = Σₚ sᵀ(p) t(p)
                     │
                     ▼
         present test key x  (may be noisy or partial)
                     │
                     ▼
   ┌──────► y_inⱼ = Σᵢ xᵢ wᵢⱼ      (y_in = x · W)
   │                 │
   │                 ▼
   │        yⱼ = +1 if y_inⱼ > 0 ,  −1 if y_inⱼ < 0
   │                 │
   │                 ▼
   │      recurrent net and y changed?
   └─ yes: x ← y ────┤
                     │ no  (or feedforward net)
                     ▼
         output y = recalled pattern ;  next key or STOP
~~~

| Basis | Storage (training) | Recall (retrieval / testing) |
|---|---|---|
| When | Once, before use | Every time a key is presented |
| Input | All pairs s(p) : t(p) | One key x, possibly noisy or partial |
| Computation | W = Σ sᵀ(p) t(p) (outer products) | y_in = xW, then y = f(y_in) |
| Iterations | None: one pass, no error | One pass (feedforward) or until stable (recurrent) |
| Output | Weight matrix W | Recalled pattern y |

### 6. Types — classification 1: by what is associated
Associative memories are classified in two independent ways: by **what** is associated with what, and by **how** the recall is carried out.

> [!example] ✏️ Draw this — Diagram 4: classification of associative memories
> *Label:* the two bases of classification, the four types, one example under each.
~~~
                         ASSOCIATIVE MEMORY
                                │
            ┌───────────────────┴───────────────────┐
     BY WHAT IS ASSOCIATED                  BY HOW RECALL IS DONE
            │                                       │
     ┌──────┴───────┐                     ┌─────────┴─────────┐
   AUTO           HETERO              FEEDFORWARD          RECURRENT
   s : s          s : t               one pass             iterate until stable
   n → n          n → m               y = f(xW)            output fed back
   completion     mapping             linear associator    iterative auto net, BAM
~~~
#### 6.1 Auto-associative memory
> [!example] ✏️ Draw this in the exam — Diagram 5: auto-associative net
> *Label:* n input units, n output units, weights wᵢⱼ (n × n), "s : s, same pattern out".
~~~
   AUTO-ASSOCIATIVE  (stores s : s,  n → n)
   x₁ ──[X₁]──┬───w₁₁───► [Y₁] ──► y₁
              ╲ ╱ wᵢⱼ
   x₂ ──[X₂]──┼───────► [Y₂] ──► y₂        every input unit connected
              ╱ ╲                           to every output unit
   xₙ ──[Xₙ]──┴───wₙₙ───► [Yₙ] ──► yₙ
   output vector has the SAME size and is the SAME pattern as the stored input
~~~
- **What:** each pattern is associated with **itself**; training pairs are s : s.
- **Job:** **pattern completion and noise removal** — a corrupted or partial version of a stored pattern recalls the clean, complete pattern.
- **Weights:** W = Σ sᵀ(p) s(p), an **n × n symmetric** matrix; the diagonal is often set to zero.
- **Example:** recognising a smudged fingerprint or a half-hidden character as the stored one. Detailed note: [[NN-U4-03 Auto-associative Memory Network]].

#### 6.2 Hetero-associative memory
> [!example] ✏️ Draw this in the exam — Diagram 6: hetero-associative net
> *Label:* n input units, m output units (m ≠ n), weights wᵢⱼ, "s : t".
~~~
   HETERO-ASSOCIATIVE  (stores s : t,  n → m)
   x₁ ──[X₁]──┬───w₁₁───► [Y₁] ──► y₁
              ╲ ╱ wᵢⱼ
   x₂ ──[X₂]──┼───────► [Y₂] ──► y₂
              ╱ ╲
   xₙ ──[Xₙ]──┴───wₙₘ───► [Yₘ] ──► yₘ       (m may differ from n)
   output is a DIFFERENT pattern, possibly of a different size
~~~
- **What:** each input pattern s is associated with a **different** output pattern t.
- **Job:** **pattern mapping / translation** — from one representation to another.
- **Weights:** W = Σ sᵀ(p) t(p), an **n × m** matrix (not symmetric in general).
- **Example:** face image → person's name code; image of a character → its ASCII code. Detailed note: [[NN-U4-04 Hetero-associative Memory Network]].

**Auto vs hetero (comparison table)**

| Basis | Auto-associative | Hetero-associative |
|---|---|---|
| Pairs stored | s : s | s : t |
| Input/output size | Same (n → n) | Can differ (n → m) |
| Weight matrix | n × n, symmetric | n × m |
| Job | Complete / clean a noisy pattern | Map one pattern to another |
| Output | The stored pattern itself | Its associated partner |
| Example | Restore a noisy image | Image → label |

#### 6.3 Architecture in detail (auto, hetero and BAM side by side)
All associative memories in this unit have the same simple structure: a layer of input units that only distribute the key, one layer of weights, and a layer of output units with a step activation. What differs is the size of the layers, the shape of W, and whether signals are fed back.

| Feature | Auto-associative net | Hetero-associative net | BAM |
|---|---|---|---|
| Layers | Input + output (one weight layer) | Input + output (one weight layer) | Two layers X and Y, each acts as input and output |
| Units | n inputs, n outputs | n inputs, m outputs | n X-units, m Y-units |
| Connections | Every Xᵢ to every Yⱼ, weight wᵢⱼ | Every Xᵢ to every Yⱼ | X → Y through W; Y → X through Wᵀ |
| Weight matrix | n × n, symmetric, W = Σ sᵀs (diagonal often 0) | n × m, W = Σ sᵀt | n × m, W = Σ sᵀt; backward matrix Wᵀ |
| Activation | Bipolar step | Bipolar or binary step | Bipolar step; keep the old value if the net input is 0 |
| Recall | One pass (or iterate) | One pass | Iterate X ⇄ Y until both are stable |

### 7. Types — classification 2: by how recall is done
#### 7.1 Feedforward (non-recurrent) associative memory
- Recall is a **single pass**: y = f(xW). Output is not fed back.
- Simple and fast; but if one pass does not fully clean the pattern, it stays imperfect.
- Examples: the auto- and hetero-associative nets above (also called the **linear associator** in Zurada).

#### 7.2 Recurrent (feedback / iterative) associative memory
> [!example] ✏️ Draw this in the exam — Diagram 7: recurrent associative memories
> *Label:* the feedback loop through W (auto), the two layers with W forwards and Wᵀ backwards (BAM), "repeat until stable".
~~~
   RECURRENT AUTO-ASSOCIATIVE            RECURRENT HETERO-ASSOCIATIVE (BAM)
   x(0) ──► [ W ] ──► y(1)               X-layer ──── W ────► Y-layer
             ▲          │                   ▲                     │
             └──────────┘                   └──────── Wᵀ ─────────┘
   y is fed back as the next input       signals go X → Y → X → … until
   until it stops changing               both layers stop changing (stable)
~~~
- The output is **fed back** as the next input, and recall is **repeated until the state stops changing** (a stable state).
- Each pass removes more noise, so recurrent memories can correct more errors than one pass.
- **Recurrent auto-associative:** the iterative auto-associative net (Sivanandam); the Hopfield network is the famous example but is outside this syllabus.
- **Recurrent hetero-associative:** the **Bidirectional Associative Memory (BAM)** — two layers that recall in both directions ([[NN-U4-06 Bidirectional Associative Memory]]).
- Stability is shown with an **energy function** that never increases during recall.

**Feedforward vs recurrent (comparison table)**

| Basis | Feedforward | Recurrent |
|---|---|---|
| Recall | One pass, y = f(xW) | Repeated until stable |
| Output fed back? | No | Yes |
| Noise correction | Limited | Better (cleans step by step) |
| Stability question | None | Needs proof (energy function) |
| Examples | Auto/hetero associative net | Iterative auto net, BAM |

### 8. Small example — recall by content
A hetero-associative memory stores four binary pairs: (1 0 0 0)→(1 0), (1 1 0 0)→(1 0), (0 0 0 1)→(0 1), (0 0 1 1)→(0 1). The outer-product rule gives **W = [ [2, 0], [1, 0], [0, 1], [0, 2]]**.
- A **new** key x = (0 1 0 0), never stored, shares content with (1 1 0 0): xW = (1, 0) → y = (1, 0). The memory returns the class of the pattern it resembles — recall by **content**, not by an exact address.
(Computed and checked with Python; full working in [[NN-U4-04 Hetero-associative Memory Network]].)

### 9. Characteristics / properties
1. **Content-addressable:** recall by a part or a distorted version of the pattern.
2. **Distributed storage:** every weight holds a little of every pattern.
3. **One-shot training:** weights computed directly by the outer-product rule; no iteration, no error.
4. **Fault tolerant / noise tolerant:** missing or a few wrong components still recall the right pattern.
5. **Limited capacity:** too many or too similar patterns interfere (**crosstalk**).
6. **Single-layer (or two-layer BAM), bipolar step activation** usually.

### 10. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Recalls from incomplete or noisy keys | Limited storage capacity |
| Very fast recall (one matrix product) | Similar (correlated) patterns cause wrong or mixed recall |
| Simple one-pass training | May recall a **spurious** pattern that was never stored |
| Fault tolerant (distributed storage) | Works best with bipolar, nearly orthogonal patterns |
| Natural model of human memory | Cannot learn complex non-linear mappings like BP networks |

### 11. Applications
- **Pattern completion / image restoration:** recover a full image from a partial or noisy one.
- **Character and fingerprint recognition** with noisy input.
- **Pattern translation:** image → code, word in one language → word in another (hetero).
- **Database search by content** (CAM in routers and caches uses the same idea in hardware).
- **Models of human associative recall.**

### 12. Conclusion
- An associative memory stores pattern pairs in a weight matrix and recalls by content, even from partial or noisy keys — unlike address-based computer memory.
- By what is associated it is **auto** (s : s, completion) or **hetero** (s : t, mapping); by how it recalls it is **feedforward** (one pass) or **recurrent** (iterate until stable, e.g. BAM).
- All types share one training formula, W = Σ sᵀt, and one main limit — capacity and crosstalk — studied in the following notes.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "What is associative memory? Explain its types with architecture, and compare content-addressable memory with address-addressable memory." [predicted]
(The real paper asks the 2-mark form as Q1(f) [Pre-University 21-11-2026, Q1(f)], answered in Part D (b), and the 7-mark forms per type as Q8(a)/Q8(b), answered in [[NN-U4-03 Auto-associative Memory Network]] and [[NN-U4-04 Hetero-associative Memory Network]].)

*Page plan: Page 1: introduction, definition, Diagram 1 (address vs content access), CAM vs RAM table · Page 2: how store and recall work, Diagram 2 (auto and hetero) with comparison table · Page 3: Diagram 3 (feedforward vs recurrent), small example · Page 3½–4: properties, advantages/limitations, conclusion.*

### C1. Introduction
A computer memory finds data by its **address**. Human memory works differently: a few notes recall a whole song and a partly hidden face recalls a name. An **associative memory** is a neural network that imitates this: it stores patterns in its weights and recalls a stored pattern from its **content**, even when the key is incomplete or noisy.

### C2. Definition
> [!note] Definition
> An **associative memory** is a single-layer (or two-layer recurrent) neural network that stores pattern pairs s(p) : t(p) in one weight matrix, usually **W = Σₚ sᵀ(p) t(p)** (Hebb / outer-product rule), and, given an input x that resembles a stored s(p), recalls the associated t(p) by **y = f(xW)**. Because access is by content, it is also called **content-addressable memory (CAM)**.

### C3. Diagram 1: address access vs content access
> [!example] ✏️ Draw this
~~~
   ADDRESS-ADDRESSABLE (RAM)            CONTENT-ADDRESSABLE (associative)
   address 0101 ──► [ location 5 ] ──► data     noisy key ──► [ W ] ──► f ──► stored pattern
   wrong address → wrong data                   partial key → still the nearest stored pattern
~~~

| Basis | Address-addressable (RAM) | Content-addressable (associative) |
|---|---|---|
| Access by | Address (location number) | Content (part of the pattern) |
| Storage | Each item at its own location | All items superimposed in one W |
| Partial or wrong key | Fails or returns wrong data | Recalls the nearest stored pattern |
| Damage | That item is lost | Graceful degradation |
| Capacity | Number of locations | Limited by crosstalk |

### C4. How it works
**Storage (once):** W = Σₚ sᵀ(p) t(p): every pair adds its outer product to W. One pass, no error, no learning rate.
**Recall (each query):** y_in = xW, then y = f(y_in) with the bipolar step (+1 if > 0, −1 if < 0). Recall works because xW = Σₚ (x·s(p)) t(p): the stored pattern most similar to x dominates the sum.

**Recall steps:** (1) set W by the outer-product rule; (2) apply the key x to the input units; (3) compute y_inⱼ = Σᵢ xᵢwᵢⱼ; (4) set yⱼ = +1 if y_inⱼ > 0 and −1 if y_inⱼ < 0; (5) in a recurrent net, feed y back and repeat until it stops changing. The terms Σ_{p ≠ k} (x · s(p)) t(p) from the other stored patterns are the **crosstalk**; they are small when the stored patterns are nearly orthogonal.

### C5. Types by what is associated
> [!example] ✏️ Draw this (Diagram 2)
~~~
   AUTO-ASSOCIATIVE (s : s)                 HETERO-ASSOCIATIVE (s : t)
   x₁ ──┬──► Y₁                             x₁ ──┬──► Y₁
   x₂ ──┼─ W (n × n, symmetric) ─► Y₂       x₂ ──┼─ W (n × m) ─► Y₂
   xₙ ──┴──► Yₙ   output = same pattern     xₙ ──┴──► Yₘ   output = partner pattern
~~~
- **Auto-associative:** each pattern stored with itself; job is to **complete or clean** a noisy pattern; W = Σ sᵀs is n × n and symmetric (diagonal often set to 0). Example: a smudged character recalled as the clean one.
- **Hetero-associative:** each input stored with a **different** output; job is **mapping**; W = Σ sᵀt is n × m. Example: character image → its code.

| Basis | Auto-associative | Hetero-associative |
|---|---|---|
| Pairs stored | s : s | s : t |
| Sizes | n → n | n → m |
| Weight matrix | n × n, symmetric | n × m |
| Job | Complete / clean | Map to a partner |

### C6. Types by how recall is done
> [!example] ✏️ Draw this (Diagram 3)
~~~
   FEEDFORWARD (one pass)            RECURRENT (repeat until stable)
   x ──► [ W ] ──► f ──► y           x(0) ──► [ W ] ──► f ──► x(1) ──┐
                                               ▲                    │
                                               └────────────────────┘
                                     BAM: X-layer ──W──► Y-layer ──Wᵀ──► X-layer …
~~~
- **Feedforward:** recall is one pass, y = f(xW); simple and fast, but one pass may leave some noise.
- **Recurrent:** the output is fed back until it stops changing; each pass removes more noise. Examples: the iterative auto-associative net and the **Bidirectional Associative Memory (BAM)**. Stability is proved with an energy function that never increases.

### C7. Small example: recall by content
Four binary pairs (1 0 0 0)→(1 0), (1 1 0 0)→(1 0), (0 0 0 1)→(0 1), (0 0 1 1)→(0 1) give **W = [ [2, 0], [1, 0], [0, 1], [0, 2] ]**. A key never stored, x = (0 1 0 0), gives xW = (1, 0) → y = (1, 0): the memory returns the class of the stored pattern it shares content with.

### C8. Properties, advantages and limitations
Content-addressable; distributed (every pattern spread over all weights); one-shot training; fast parallel recall; noise tolerant.

| Advantages | Limitations |
|---|---|
| Recalls from partial or noisy keys | Limited storage capacity |
| One-pass Hebb training | Correlated patterns cause crosstalk |
| Graceful degradation | Can recall spurious (unstored) patterns |
| Parallel recall (one matrix product) | Works best with bipolar, near-orthogonal patterns |

### C9. Conclusion
An associative memory stores pattern pairs in W = Σ sᵀt and recalls by content. It is auto- or hetero-associative by what it stores, and feedforward or recurrent (iterative net, BAM) by how it recalls.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker (about 200–250 words, one page): **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) What is associative memory?
**Definition.** An **associative memory** is a neural network that stores pattern pairs in its weights and, given an input (even an incomplete or noisy one), recalls the stored pattern associated with it. Access is by **content**, so it is also called content-addressable memory.

**Explanation.** The weights are computed once by the outer-product rule **W = Σ sᵀt**, and recall is **y = f(xW)**. All patterns are stored together in the same matrix, so the memory is distributed: no single weight holds one pattern. When a noisy key is presented, each stored pattern contributes to xW in proportion to its similarity to the key, so the closest stored pattern wins.

~~~
   noisy key x ──► [ W = Σ sᵀt ] ──► y_in = xW ──► f (sign) ──► stored partner t
~~~

| Feature | Meaning |
|---|---|
| Content-addressable | Key is part of the data, not an address |
| Distributed | Every pattern spread over all weights |
| One-shot training | W built in one pass |

**Key points.**
- Recall by content; tolerant of missing and wrong components.
- Types: auto/hetero (what is stored), feedforward/recurrent (how recalled).
- Capacity is limited by crosstalk between patterns.

**Example.** With s = [1 1 1 −1] stored, the key [0 1 1 −1] (first entry missing) gives xW = [3 3 3 −3] → [1 1 1 −1]: the full pattern is recalled.

**Conclusion.** Associative memory is "recall by resemblance", built from one weight matrix.

### (b) Define Auto-associative memory and distinguish it from Hetero-associative memory.
*[Pre-University 21-11-2026, Q1(f), 2 marks · CO6] (exact wording)*

**Definition.** **Auto-associative memory** stores patterns and recalls the **same** pattern from a noisy or incomplete version of it (s = t). **Hetero-associative memory** recalls a **different, associated** pattern (s ≠ t).

**Explanation.** Both are single-layer networks trained in one pass with the Hebb (outer-product) rule, and both recall by computing y_in = xW and taking the sign. The difference is what is stored against what: an auto-associative net pairs a pattern with itself (pattern completion), a hetero-associative net pairs one pattern with another (mapping).

~~~
 AUTO:   x (n) ──► [ W  n × n ] ──► y (n) ≈ x itself   (noisy "A" → clean "A")
 HETERO: x (n) ──► [ W  n × m ] ──► y (m) = partner    (name → phone number)
~~~

| Basis | Auto-associative | Hetero-associative |
|---|---|---|
| Stored pair | s : s | s : t |
| Input/output size | n = n | n ≠ m possible |
| Weight matrix | W = Σ sᵀs (n × n, symmetric) | W = Σ sᵀt (n × m) |
| Use | Completion, noise removal | Mapping one pattern to another |

**Key points.** Both are content-addressable; auto W is square and symmetric (diagonal often 0), hetero W is rectangular; both tolerate a few missing (0) or mistaken (sign-flipped) components.

**Example.** Auto: s = (1, −1, 1, −1); the mistaken input (−1, −1, 1, −1) gives y_in = (2, −2, 2, −2) → s. Hetero: (1, −1, 1) → (1, −1) and (−1, 1, −1) → (−1, 1); testing (1, −1, 1) gives y_in = (6, −6) → (1, −1).

**Conclusion.** Auto-associative memory completes a pattern; hetero-associative memory maps it to its partner.

### (c) Differentiate content-addressable and address-addressable memory.
**Definition.** In **address-addressable memory** (RAM) data are found by their location number. In **content-addressable** (associative) memory data are found by giving part of the data itself as the key.

**Explanation.** RAM keeps each item at its own location, so the address must be exactly right and a damaged location loses its item. An associative memory superimposes all items in one weight matrix, so a partial or noisy key still recalls the nearest stored item, and damage to some weights only makes every item slightly worse (graceful degradation). The price is limited capacity.

~~~
   RAM:  address ──► location ──► data        CAM:  partial data ──► W ──► full data
~~~

| Basis | Address-addressable (RAM) | Content-addressable |
|---|---|---|
| Access by | Address | Content |
| Partial key | Fails | Recalls nearest pattern |
| Damage | Item lost | Graceful degradation |
| Capacity | Exactly the locations | Limited by crosstalk |

**Key points.**
- CAM searches all stored items in parallel (one matrix product).
- CAM tolerates noise; RAM does not.
- RAM is exact and large; CAM is approximate and small.

**Example.** Remembering a whole phone number from its first few digits is content addressing; looking up page 52 of a book is address addressing.

**Conclusion.** RAM asks "where is it?"; associative memory asks "what does it look like?".

### (d) What is a recurrent associative memory?
**Definition.** A **recurrent associative memory** feeds its output back as the next input and repeats recall until the pattern stops changing (a **stable state**), instead of recalling in one pass.

**Explanation.** A single feedforward pass y = f(xW) may leave a very noisy key only partly corrected. Feeding y back lets each pass correct more components. Because the network has feedback, we must show it settles rather than oscillating; this is done with an **energy function** that never increases at any update, so the state slides down to a minimum, ideally a stored pattern.

~~~
   x(0) ──► [ W ] ──► f ──► x(1) ──┐
             ▲                      │   repeat until x(k + 1) = x(k)
             └──────────────────────┘
~~~

| Type | Example |
|---|---|
| Recurrent auto-associative | Iterative auto-associative net; Hopfield net ([[NN-U4-07 Hopfield Network Storage Capacity and Spurious States]]) |
| Recurrent hetero-associative | Bidirectional Associative Memory (BAM) |

**Key points.**
- Iterative recall; stops at a stable state.
- Corrects more noise than one pass.
- Stability is proved by an energy (Lyapunov) function.
- May settle in a spurious (unstored) state.

**Example.** BAM with the noisy input [0 1 −1 −1] recalls t(1) = [1, −1], and on the way back completes the input to s(1) = [1 1 −1 −1]; the energy falls from −6 to −8.

**Conclusion.** Recurrent memories trade a few extra passes for much better noise correction.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Definition + CAM/RAM diagram and table + store/recall diagram + auto, hetero and recurrent diagrams with two comparison tables fills 7–8 pages for a 14-marker.

## Check your understanding
1. Why does damaging a few weights in an associative memory degrade all patterns slightly instead of losing one pattern completely?
   *Hint:* Where is each pattern stored?
2. What advantage does feeding the output back (recurrent recall) give over a single pass?
   *Hint:* Think about a key that one pass only partly cleans.
3. Why would storing two very similar patterns in the same memory cause trouble?
   *Hint:* Recall = sum of partners weighted by similarity.

> [!tip] Remember (last-minute)
> - Associative memory = **content-addressable**, recall from partial/noisy key; all patterns in one W.
> - Store: **W = Σ sᵀ(p) t(p)** (one pass). Recall: **y = f(xW)**.
> - Auto: s : s, n × n symmetric, completion. Hetero: s : t, n × m, mapping.
> - Feedforward: one pass. Recurrent: feed back until stable (iterative net, BAM; energy function).
> - Limits: capacity, crosstalk, spurious states.

---
Previous: [[NN-U3-11 Recurrent Neural Networks]] · Next: [[NN-U4-02 Hebb Rule and Outer Product Training]] · [[NN-U4 - Quick Revision]]
