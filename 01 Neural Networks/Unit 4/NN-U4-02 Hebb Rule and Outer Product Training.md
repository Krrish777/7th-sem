---
type: "topic"
subject: "Neural Networks"
unit: 4
syllabus_topics:
  - "Training (insertion) and testing (Retrieval) algorithm using Hebb rule and Outer Product rule"
priority: "P1 — very high"
past_paper_count: 2
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit IV · Topic 2: Hebb Rule and Outer Product Training (exam-answer format)

*[outside prof's notes]: Sivanandam & Deepa ch. 4 (training algorithms for pattern association: Hebb rule, outer products rule; hetero-associative example), Zurada ch. 6 (linear associator, correlation/outer-product storage), Fausett ch. 3 (Hebb rule and outer products)* · [[NN-U4 - Quick Revision]] · [[NN - Home]]

> [!danger] ⭐ PRIORITY 1: asked in the real GU university paper as a long answer, or in both papers. Study this first and write it at full length.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q8 … also discuss its retrieval algorithm [14]
> - PU Q8(a)/(b) Outer product rule used in both numericals [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list.

---

## Part A — Understand it
**Builds on:** [[NN-U4-01 Associative Memory and Its Types]] · [[NN-U3-04 Correlation Learning Rule]]

**The problem.** An associative memory must hold several pattern pairs s : t in one weight matrix W so that presenting s gives back t. We need a training (insertion) rule that computes W directly from the pairs — ideally in one pass, without iterations or error checks — and a testing (retrieval) rule that gets t back from W.

**The core idea.** Use the Hebb idea with the teacher's values: a connection between input unit i and output unit j should be strengthened whenever sᵢ and tⱼ are active together with the same sign. So for every pair, add sᵢ·tⱼ to wᵢⱼ. This is the **Hebb rule** for pattern association: **wᵢⱼ(new) = wᵢⱼ(old) + sᵢ(p) tⱼ(p)**, starting from W = 0.

**How it works inside.** Do this for all i and j at once and you are filling an n × m table whose (i, j) entry is sᵢ·tⱼ — that table is exactly the matrix product of s written as a column (sᵀ, n × 1) with t written as a row (1 × m), called the **outer product** sᵀt. Each pair contributes one outer product, and W is their sum: **W = Σₚ sᵀ(p) t(p)**. So the **outer-product rule is not a different rule** — it is the Hebb rule written as matrices. Retrieval then computes **y_in = xW** and applies a threshold to each component.

**Why it works.** For a stored input s(k), s(k)W = Σₚ (s(k)·s(p)) t(p): every stored target, weighted by how similar its input is to s(k). The k-th term has the largest weight (s(k)·s(k)), so after the threshold the correct target usually wins. Training needs no error because it is not searching for weights — it is writing down the correlations directly.

**Where it breaks.** If stored inputs are similar, other targets get large weights too (crosstalk), and recall can fail or mix patterns. Binary 0/1 data waste information (a 0 adds nothing), so bipolar ±1 coding stores more reliably. And the one-pass rule never corrects its own mistakes.

---

## Part B — 14-mark answer (about 7–8 pages)

> [!tip] Exam focus
> **(a) Asked in the real papers:** GU Q8 "Explain the architecture of associative memory in detail. Also discuss its retrieval algorithm." [14] · PU Q8(a) outer-product weight matrix for S = [1, −1, 1, −1] [7] · PU Q8(b) hetero-associative W by the Hebbian/outer-product rule and retrieval of A1 [7].
> **(b) Likely 14-mark variants and (c) what to write, in order:**
> 1. *"Explain the architecture of associative memory; discuss its retrieval algorithm."* (GU Q8) → the architecture half from [[NN-U4-01 Associative Memory and Its Types]] (§2, Diagram 1, §5, §6 with Diagrams 4–6 and the §6.3 architecture table), then here §4 with Diagram 2, §6 with Diagram 4, §7 with Diagram 6 and the testing table. Worked full answer: [[GU T-11680 Units III-IV (Q6-Q9)]].
> 2. *"Explain the training and testing algorithms of an associative memory using the Hebb rule and the outer-product rule, with an example."* → the whole of Part B, §1–§11.
> 3. *"Show that the Hebb rule and the outer-product rule give the same W; find W for the given pairs."* → §2, notation, §5 with Diagram 3 and the proof, §7 (both methods, Diagram 5), §7A, §9 table.
> 4. *"Store the given bipolar patterns by the outer-product rule and test recall."* (PU Q8 style) → §2, §5, §6, §7A, then the full numericals in [[NN-U4-03 Auto-associative Memory Network]] and [[NN-U4-04 Hetero-associative Memory Network]].

**Likely questions [predicted]:** "Explain the training (insertion) and testing (retrieval) algorithms of an associative memory using the Hebb rule and the outer-product rule, with an example." · "Show that the Hebb rule and the outer-product rule give the same weight matrix." (The predicted ones are not from a paper.)

**Asked in the real pre-university paper:** "Explain Hetero-Associative Memory. Given input-target training pairs: A1 = [1, −1, 1], B1 = [1, −1] and A2 = [−1, 1, −1], B2 = [−1, 1], compute the collective weight matrix W using the Hebbian/Outer product rule and test retrieval for input pattern A1." [Pre-University 21-11-2026, Q8(b), 7 marks; full answer in [[NN-U4-04 Hetero-associative Memory Network]] Part C] · "Construct the weight matrix W for storing the bipolar pattern S = [1, −1, 1, −1] using the Outer Product Rule …" [Pre-University 21-11-2026, Q8(a), 7 marks; full answer in [[NN-U4-03 Auto-associative Memory Network]] Part C].

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · notation table · Diagram 1 (storage and recall) |
| 2 | Training (insertion) algorithm, Hebb rule · Diagram 2 (training flowchart) |
| 3 | Outer-product rule · Diagram 3 (outer product of one pair) · 3-line proof that Hebb = outer product |
| 4 | Testing (retrieval) algorithm · activation functions · Diagram 4 (retrieval flowchart) |
| 5 | Worked numerical 1 (binary): pairs table · Hebb rule weight by weight · Diagram 5 (sum of outer products) |
| 6 | Answer W · testing table · Diagram 6 (trained network) · the similarity check |
| 7 | Worked numerical 2: same pairs in bipolar form, W and testing table · characteristics |
| 7½–8 | Hebb vs outer-product table · advantages/limitations table · applications · conclusion |

### 1. Introduction
An associative memory is useful only if we can put patterns into it (training or **insertion**) and get them back (testing or **retrieval**). The two standard ways of computing the weights are the **Hebb rule**, which updates one weight at a time, and the **outer-product rule**, which adds whole matrices. Both come from Hebb's idea that a connection between two units that are active together should be strengthened, here used with the target values supplied by the teacher (the correlation rule of Unit III). Training is done once, in a single pass, and retrieval is a single matrix product followed by a threshold.

### 2. Definition (draw a box around it)
> [!note] Definition
> **Hebb rule (for association):** starting from W = 0, for each training pair s(p) : t(p), every weight is updated as **wᵢⱼ(new) = wᵢⱼ(old) + sᵢ(p) tⱼ(p)**.
> **Outer-product rule:** the weight matrix is the sum of the outer products of the pairs, **W = Σₚ sᵀ(p) t(p)** (or W = SᵀT with the patterns as rows of S and T).
> The two rules give the **same W**. **Retrieval:** y = f(xW).

**Notation**

| Symbol | Meaning |
|---|---|
| s(p) = (s₁ … sₙ) | p-th input (key) pattern, written as a row; p = 1 … P |
| t(p) = (t₁ … tₘ) | p-th target pattern |
| W = [wᵢⱼ] | n × m weight matrix; wᵢⱼ joins input unit i to output unit j |
| sᵀ(p) t(p) | outer product: n × 1 column times 1 × m row = n × m matrix |
| x | test vector presented during retrieval |

### 3. Diagram 1 — Storage and recall
> [!example] ✏️ Draw this in the exam
> *Label:* each pair, its outer product, the sum Σ giving W (training, once); test x, y_in = xW, f, compare with t (testing).
~~~
   TRAINING (insertion, once)                    TESTING (retrieval, each query)
   s(1):t(1) ──► sᵀ(1)t(1) ─┐                     test x
   s(2):t(2) ──► sᵀ(2)t(2) ─┼──► Σ ──► W  ────┐      │
      ⋮              ⋮       │                 │      ▼
   s(P):t(P) ──► sᵀ(P)t(P) ─┘                 └──► y_in = x·W
                                                      │
                                                      ▼
                                               y = f(y_in) ──► compare with t
~~~

### 4. Training (insertion) algorithm — Hebb rule
- **Step 0:** initialise all weights to zero: wᵢⱼ = 0 (i = 1 … n, j = 1 … m).
- **Step 1:** for each training pair s : t, do Steps 2–4.
- **Step 2:** set the input activations xᵢ = sᵢ (i = 1 … n).
- **Step 3:** set the output activations yⱼ = tⱼ (j = 1 … m).
- **Step 4:** adjust the weights: **wᵢⱼ(new) = wᵢⱼ(old) + xᵢ yⱼ**.

After the last pair, training is over: **one pass, no iteration, no error computed, no learning rate.**

> [!example] ✏️ Draw this — Diagram 2: flowchart of Hebb-rule training (insertion)
> *Label:* W = 0, take pair s : t, set x = s and y = t, update every wᵢⱼ, "last pair?", STOP with W = Σ sᵀt.
~~~
   START: wᵢⱼ = 0 for all i, j
                │
                ▼
   ┌──► take next training pair  s : t
   │            │
   │            ▼
   │    xᵢ = sᵢ (input units) ;  yⱼ = tⱼ (output units)
   │            │
   │            ▼
   │    wᵢⱼ ← wᵢⱼ + xᵢ · yⱼ    for every i and j
   │            │
   │   no       ▼
   └────── last pair?
                │ yes
                ▼
   STOP: W = Σₚ sᵀ(p) t(p)    (one pass, no error, no learning rate)
~~~

### 5. Outer-product rule and proof of equivalence
**Outer product of one pair:** for s = (s₁ … sₙ) and t = (t₁ … tₘ),
> [!example] ✏️ Draw this — Diagram 3: outer product of one pair
> *Label:* column sᵀ (n × 1), row t (1 × m), the n × m result with element sᵢtⱼ.
~~~
            ┌ s₁ ┐                 ┌ s₁t₁  s₁t₂ … s₁tₘ ┐
   sᵀt  =   │ s₂ │ [t₁ t₂ … tₘ]  = │ s₂t₁  s₂t₂ … s₂tₘ │
            │ ⋮  │                 │  ⋮              ⋮ │
            └ sₙ ┘                 └ sₙt₁  sₙt₂ … sₙtₘ ┘
~~~
**Rule:** W = sᵀ(1)t(1) + sᵀ(2)t(2) + … + sᵀ(P)t(P) = **Σₚ sᵀ(p) t(p)**.

**Proof that Hebb = sum of outer products (write these 3 lines):**
1. Hebb starts at 0 and adds sᵢ(p)tⱼ(p) for every pair, so after all pairs **wᵢⱼ = Σₚ sᵢ(p) tⱼ(p)**.
2. The (i, j) element of the outer product sᵀ(p)t(p) is **sᵢ(p) tⱼ(p)**, so the (i, j) element of Σₚ sᵀ(p)t(p) is **Σₚ sᵢ(p) tⱼ(p)**.
3. The two are equal for every i, j ⇒ **W(Hebb) = Σₚ sᵀ(p) t(p)**. ∎

The Hebb rule is the element-by-element (incremental) form; the outer-product rule is the matrix (batch) form. For **auto-associative** memory, t = s, so W = Σ sᵀ(p)s(p), which is symmetric.

### 6. Testing (retrieval) algorithm
- **Step 0:** take the weights W found in training.
- **Step 1:** for each test vector x, do Steps 2–4.
- **Step 2:** set the input activations to x.
- **Step 3:** compute the net input of each output unit: **y_inⱼ = Σᵢ xᵢ wᵢⱼ** (i.e. y_in = xW).
- **Step 4:** apply the activation:
  - binary targets: yⱼ = 1 if y_inⱼ > 0, else 0;
  - bipolar targets: yⱼ = 1 if y_inⱼ > 0, −1 if y_inⱼ < 0 (0 → undecided, or keep the previous value in iterative nets).
- If y equals a stored target, the input is **recognised** (associated with that target).

> [!example] ✏️ Draw this — Diagram 4: flowchart of retrieval (testing)
> *Label:* W from training, test vector x, y_in = xW, activation f, the "stored target?" check, loop over test vectors.
~~~
   START: W from training
                │
                ▼
   ┌──► take next test vector x
   │            │
   │            ▼
   │    y_inⱼ = Σᵢ xᵢ wᵢⱼ        (y_in = x · W)
   │            │
   │            ▼
   │    yⱼ = f(y_inⱼ)   binary: 1 if > 0 else 0 ;  bipolar: +1 / −1
   │            │
   │            ▼
   │    y equal to a stored t ?  ── yes ──► "recognised: x ↔ t"
   │            │ no ──► "not recognised (or spurious output)"
   │   no       ▼
   └────── last test vector?
                │ yes
                ▼
              STOP
~~~

**Activation functions used in retrieval**

| Type of memory | Activation on y_inⱼ | Value when y_inⱼ = 0 |
|---|---|---|
| Binary targets | 1 if y_inⱼ > 0, else 0 | 0 |
| Bipolar targets (one pass) | +1 if > 0, −1 if < 0 | 0 (undecided) |
| Iterative nets and BAM | +1 if > 0, −1 if < 0 | Keep the previous value |

**Why retrieval works.** Because W = Σₚ sᵀ(p)t(p), the net input splits into one term per stored pair: **y_in = xW = Σₚ (x · s(p)) t(p)**. Each stored target is weighted by how similar its input s(p) is to the test vector (the dot product x · s(p)). The pair most similar to x contributes the most and decides the sign of every output; the other pairs add **crosstalk**. Recall is perfect when the crosstalk never flips a sign, which is guaranteed when the stored inputs are mutually orthogonal (x · s(p) = 0 for the others).

### 7. Worked numerical — hetero-associative, binary (Sivanandam's example)
**Problem.** Find W for the pairs below using (a) the Hebb rule, (b) the outer-product rule, and test the net.

| Pair | s = (s₁ s₂ s₃ s₄) | t = (t₁ t₂) |
|---|---|---|
| 1 | (1 0 0 0) | (1 0) |
| 2 | (1 1 0 0) | (1 0) |
| 3 | (0 0 0 1) | (0 1) |
| 4 | (0 0 1 1) | (0 1) |

**(a) Hebb rule, weight by weight.** Only products where both sᵢ = 1 and tⱼ = 1 add anything.

| Pair | Non-zero increments sᵢtⱼ | W after this pair (rows i = 1 … 4) |
|---|---|---|
| 1 | w₁₁ += 1 | [1 0], [0 0], [0 0], [0 0] |
| 2 | w₁₁ += 1, w₂₁ += 1 | [2 0], [1 0], [0 0], [0 0] |
| 3 | w₄₂ += 1 | [2 0], [1 0], [0 0], [0 1] |
| 4 | w₃₂ += 1, w₄₂ += 1 | **[2 0], [1 0], [0 1], [0 2]** |

**(b) Outer-product rule.**
> [!example] ✏️ Draw this — Diagram 5: W as the sum of four outer products
> *Label:* the four 4 × 2 outer products, the plus signs, and the result W.
~~~
   sᵀ(1)t(1)      sᵀ(2)t(2)      sᵀ(3)t(3)      sᵀ(4)t(4)           W
   [1 0]          [1 0]          [0 0]          [0 0]            [2 0]
   [0 0]    +     [1 0]    +     [0 0]    +     [0 0]     =      [1 0]
   [0 0]          [0 0]          [0 0]          [0 1]            [0 1]
   [0 0]          [0 0]          [0 1]          [0 1]            [0 2]
~~~
> [!success] Answer
> **W = [ [2, 0], [1, 0], [0, 1], [0, 2]]** by both methods — the Hebb rule and the outer-product rule agree. (Computed and checked with Python; also W = SᵀT.)

**Testing with the training inputs and two new inputs**

| Test x | y_in = xW | y (1 if > 0) | Stored target | Result |
|---|---|---|---|---|
| (1 0 0 0) | (2, 0) | (1, 0) | (1, 0) | ✔ |
| (1 1 0 0) | (3, 0) | (1, 0) | (1, 0) | ✔ |
| (0 0 0 1) | (0, 2) | (0, 1) | (0, 1) | ✔ |
| (0 0 1 1) | (0, 3) | (0, 1) | (0, 1) | ✔ |
| (0 1 0 0) — new | (1, 0) | (1, 0) | — | associated with class (1, 0) |
| (1 0 1 0) — new, mixes both groups | (2, 1) | (1, 1) | — | ✘ (1, 1) is not a stored target: a mixed (spurious) output |

The last row shows the limit: an input that resembles both groups switches on both outputs.

**The same results by the similarity formula** (checks the testing table):
- x = (1 1 0 0): dot products with s(1) … s(4) are 1, 2, 0, 0, so y_in = 1·(1, 0) + 2·(1, 0) + 0 + 0 = **(3, 0)**. Only class-1 pairs contribute: no crosstalk.
- x = (1 0 1 0): dot products are 1, 1, 0, 1, so y_in = (1, 0) + (1, 0) + (0, 1) = **(2, 1)**. Pair 4 adds crosstalk to the second output, and both outputs switch on.

> [!example] ✏️ Draw this — Diagram 6: the trained network
> *Label:* input units X₁–X₄, output units Y₁ and Y₂, the four non-zero weights 2, 1, 1, 2, and the output rules.
~~~
   x₁ ──[X₁]──( w₁₁ = 2 )──┐
                           ├──► [Y₁] ──► y₁ = 1 if 2x₁ + x₂ > 0
   x₂ ──[X₂]──( w₂₁ = 1 )──┘
   x₃ ──[X₃]──( w₃₂ = 1 )──┐
                           ├──► [Y₂] ──► y₂ = 1 if x₃ + 2x₄ > 0
   x₄ ──[X₄]──( w₄₂ = 2 )──┘
   w₁₂ = w₂₂ = w₃₁ = w₄₁ = 0, so those links are not drawn
~~~

### 7A. Worked numerical 2 — the same pairs in bipolar form
Replace every 0 by −1: s(1) = (1 −1 −1 −1), s(2) = (1 1 −1 −1), s(3) = (−1 −1 −1 1), s(4) = (−1 −1 1 1); t(1) = t(2) = (1 −1), t(3) = t(4) = (−1 1). Now every product sᵢtⱼ is ±1, so every pair changes every weight. The outer-product rule gives (computed and checked with Python):

**W = [ [4, −4], [2, −2], [−2, 2], [−4, 4]]**

| Test x (bipolar) | y_in = xW | y (bipolar step) | Result |
|---|---|---|---|
| (1 −1 −1 −1) | (8, −8) | (1, −1) | ✔ t(1) |
| (1 1 −1 −1) | (12, −12) | (1, −1) | ✔ t(2) |
| (−1 −1 −1 1) | (−8, 8) | (−1, 1) | ✔ t(3) |
| (−1 −1 1 1) | (−12, 12) | (−1, 1) | ✔ t(4) |
| (−1 1 −1 −1), new | (4, −4) | (1, −1) | class 1 |
| (1 −1 1 −1), new, mixes both groups | (4, −4) | (1, −1) | class 1, a stored target |

Compare with the binary table: every stored pattern is recalled with a larger margin (8 or 12 instead of 2 or 3), and the mixed input that gave the spurious output (1, 1) in binary form now gives a stored target. This is property 6 below in numbers. The same rule solves the pre-university question: A1 = [1, −1, 1], B1 = [1, −1], A2 = [−1, 1, −1], B2 = [−1, 1] give W = [ [2, −2], [−2, 2], [2, −2]], and A1·W = [6, −6] → B1.

### 8. Characteristics / properties
1. **One-shot training:** W is computed in a single pass; no epochs, no learning rate.
2. **No error term:** weights do not depend on how well the net is doing.
3. **Order-independent:** W is a sum, so the order of pairs does not matter.
4. **Additive:** a new pair is stored by adding its outer product; it can be "forgotten" by subtracting it.
5. **Auto case is symmetric:** W = Σ sᵀs, often with the diagonal set to 0.
6. **Bipolar coding is better:** with binary data a 0 contributes nothing to W, so less information is stored.

### 9. Comparison: Hebb rule vs outer-product rule (always include)

| Basis | Hebb rule | Outer-product rule |
|---|---|---|
| Form | Element by element: wᵢⱼ += sᵢtⱼ | Matrix: W = Σ sᵀt |
| Computation | Incremental, pair by pair | All pairs at once (W = SᵀT) |
| Result | Same W | Same W |
| Convenient for | Hand calculation, adding one pair | Proofs, analysis of crosstalk, computers |

### 10. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Very simple and fast; one pass | Crosstalk between correlated inputs |
| No parameters to tune | Limited storage capacity |
| Easy to add or delete a pair | Never corrects recall errors |
| Works for auto, hetero and BAM alike | Binary data store poorly; can give spurious outputs |

### 11. Applications
- **Storing pattern pairs in associative memories:** the auto-associative net (t = s), the hetero-associative net and the BAM all compute their weights by this rule.
- **Pattern completion and noise removal:** a stored image or character is recalled from a partial or noisy version.
- **Pattern mapping:** image → code, word → translation, symptom pattern → diagnosis code.
- **Fast "memorising" without iterative training,** for example as the one-shot storage stage before a recurrent memory is run.

### 12. Conclusion
The Hebb rule stores each pair by adding sᵢtⱼ to every weight; collecting these products for all i, j is exactly the outer product sᵀt, so the outer-product rule W = Σ sᵀ(p)t(p) is the same rule in matrix form. Retrieval is y = f(xW). Training is a single pass with no error, which makes these rules ideal for associative memories, with the price of crosstalk and limited capacity.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "Explain the training (insertion) and testing (retrieval) algorithms of an associative memory using the Hebb rule and the outer-product rule. Show that both give the same weight matrix with an example." [predicted]
(The real paper's Q8(b) [Pre-University 21-11-2026, Q8(b)] asks for "the collective weight matrix W using the Hebbian/Outer product rule"; C4 and C5 below are the method it expects.)

*Page plan: Page 1: introduction, definition, Diagram 1 (storage and recall) · Page 2: Hebb training algorithm, Diagram 2 (training flowchart), outer-product rule with Diagram 3 and the 3-line proof · Page 3: testing algorithm, worked numerical by both methods · Page 3½–4: test table, comparison table, conclusion.*

### C1. Introduction
An associative memory must first **store** (insert) its pattern pairs in the weights and later **retrieve** them from a key. Both steps are very simple: storage uses Hebb's idea that a connection grows when the units at its two ends are active together, and retrieval is one matrix product followed by a threshold. Written for all pairs at once, the Hebb rule becomes the **outer-product rule**.

### C2. Definition
> [!note] Definition
> The **Hebb rule** for associative memory sets each weight to the sum, over all stored pairs, of the product of the input and output activities: **wᵢⱼ = Σₚ sᵢ(p) tⱼ(p)**. The **outer-product rule** writes the same thing in matrix form: **W = Σₚ sᵀ(p) t(p)**. Retrieval computes **y_in = xW** and applies the activation function.

### C3. Diagram 1: storage and recall
> [!example] ✏️ Draw this
~~~
   STORAGE (once)                         RECALL (each key)
   pairs s(p) : t(p)                      key x (may be noisy)
        │                                      │
        ▼                                      ▼
   W = Σ sᵀ(p) t(p)  ───────────────────►  y_in = x W ──► y = f(y_in) ──► associated t
   (one pass, no error, no learning rate)
~~~

### C4. Training (insertion) algorithm: Hebb rule
- **Step 0:** set all weights wᵢⱼ = 0.
- **Step 1:** for each training pair s : t do Steps 2–4.
- **Step 2:** set input activations xᵢ = sᵢ.
- **Step 3:** set output activations yⱼ = tⱼ.
- **Step 4:** **wᵢⱼ(new) = wᵢⱼ(old) + xᵢyⱼ**.
Training ends after one pass: no iterations, no error, no learning rate.

> [!example] ✏️ Draw this (Diagram 2: training flowchart)
> *Label:* W = 0, next pair, wᵢⱼ += sᵢtⱼ, "last pair?", STOP.
~~~
   START: W = 0 ──► next pair s : t ──► wᵢⱼ ← wᵢⱼ + sᵢ tⱼ (all i, j)
                        ▲                          │
                        └──────── no ── last pair? ┘
                                            │ yes
                                            ▼
                                 STOP: W = Σ sᵀ(p) t(p)
~~~

### C5. Outer-product rule and proof of equivalence
> [!example] ✏️ Draw this (Diagram 3: outer product of one pair)
~~~
           ┌ s₁ ┐                  ┌ s₁t₁  s₁t₂ … s₁tₘ ┐
   sᵀt  =  │ s₂ │ [t₁ t₂ … tₘ]  =  │ s₂t₁  s₂t₂ … s₂tₘ │
           │ ⋮  │                  │  ⋮              ⋮ │
           └ sₙ ┘                  └ sₙt₁  sₙt₂ … sₙtₘ ┘
~~~
**Proof (3 lines).** (1) Hebb starts at 0 and adds sᵢ(p)tⱼ(p) for each pair, so wᵢⱼ = Σₚ sᵢ(p)tⱼ(p). (2) The (i, j) element of sᵀ(p)t(p) is sᵢ(p)tⱼ(p), so the (i, j) element of Σₚ sᵀ(p)t(p) is Σₚ sᵢ(p)tⱼ(p). (3) They are equal for every i, j, so **W(Hebb) = Σₚ sᵀ(p)t(p)**. For auto-associative memory t = s, so W = Σ sᵀs is symmetric.

### C6. Testing (retrieval) algorithm
- **Step 0:** take W from training.
- **Step 1:** for each test vector x do Steps 2–4.
- **Step 2:** set the input activations to x.
- **Step 3:** **y_inⱼ = Σᵢ xᵢwᵢⱼ** (y_in = xW).
- **Step 4:** binary targets: yⱼ = 1 if y_inⱼ > 0, else 0; bipolar: +1 if > 0, −1 if < 0.
The key is recognised if y equals a stored target.

### C7. Worked numerical (Sivanandam's pairs)
**Given:** (1 0 0 0)→(1 0), (1 1 0 0)→(1 0), (0 0 0 1)→(0 1), (0 0 1 1)→(0 1).

**(a) Hebb rule:** only products with sᵢ = 1 and tⱼ = 1 add anything.

| Pair | Non-zero increments | W after this pair (rows 1–4) |
|---|---|---|
| 1 | w₁₁ += 1 | [1 0], [0 0], [0 0], [0 0] |
| 2 | w₁₁ += 1, w₂₁ += 1 | [2 0], [1 0], [0 0], [0 0] |
| 3 | w₄₂ += 1 | [2 0], [1 0], [0 0], [0 1] |
| 4 | w₃₂ += 1, w₄₂ += 1 | [2 0], [1 0], [0 1], [0 2] |

**(b) Outer-product rule:** sᵀ(1)t(1) + sᵀ(2)t(2) + sᵀ(3)t(3) + sᵀ(4)t(4) = **W = [ [2, 0], [1, 0], [0, 1], [0, 2] ]**, the same matrix.

**Testing:**

| Test x | y_in = xW | y | Result |
|---|---|---|---|
| (1 0 0 0) | (2, 0) | (1, 0) | ✔ |
| (1 1 0 0) | (3, 0) | (1, 0) | ✔ |
| (0 0 0 1) | (0, 2) | (0, 1) | ✔ |
| (0 0 1 1) | (0, 3) | (0, 1) | ✔ |
| (1 0 1 0) new | (2, 1) | (1, 1) | ✘ mixed output, not a stored target |

One product shown in full: (1 1 0 0)W = (1·2 + 1·1 + 0 + 0, 0 + 0 + 0 + 0) = (3, 0).

### C8. Comparison: Hebb rule vs outer-product rule

| Basis | Hebb rule | Outer-product rule |
|---|---|---|
| Form | Element by element, wᵢⱼ += sᵢtⱼ | Matrix, W = Σ sᵀt |
| Order | Incremental, one pair at a time | Batch, all pairs at once |
| Result | Same W | Same W |
| Best for | Hand working, adding pairs later | Compact derivation and proofs |

### C9. Conclusion
The Hebb rule and the outer-product rule give the same weight matrix, W = Σ sᵀt, in one pass. Retrieval is y = f(xW). The example stores four binary pairs as W = [ [2, 0], [1, 0], [0, 1], [0, 2] ] and recalls all of them; an input that resembles both groups gives a mixed output.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker (about 200–250 words, one page): **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) State the outer-product rule.
**Definition.** The **outer-product rule** builds the weight matrix of an associative memory by adding the outer product of each stored input-output pair: **W = Σₚ sᵀ(p) t(p)**, where s(p) is a row input vector (length n) and t(p) a row target vector (length m).

**Explanation.** The outer product sᵀt of a column n-vector and a row m-vector is an n × m matrix whose (i, j) element is sᵢtⱼ. Each pair therefore strengthens the connection from input unit i to output unit j when sᵢ and tⱼ have the same sign, and weakens it when they differ. Summing over pairs superimposes all memories in one matrix.

~~~
          ┌  1 ┐                 ┌  1  −1 ┐
   sᵀt =  │ −1 │ [ 1  −1 ]   =   │ −1   1 │
          └  1 ┘                 └  1  −1 ┘
~~~

**Key points.**
- One pass, no iteration, no learning rate.
- It is the matrix form of the Hebb rule.
- Auto-associative case: t = s, so W = Σ sᵀs (symmetric).
- Recall: y = f(xW).

**Example.** A1 = [1, −1, 1] → B1 = [1, −1] and A2 = [−1, 1, −1] → B2 = [−1, 1]: both outer products equal [ [1, −1], [−1, 1], [1, −1] ], so W = [ [2, −2], [−2, 2], [2, −2] ], and A1W = [6, −6] → B1.

**Conclusion.** Store a pair by adding its outer product to W.

### (b) Show that the Hebb rule and the outer-product rule are the same.
**Definition.** The **Hebb rule** updates each weight as wᵢⱼ(new) = wᵢⱼ(old) + sᵢtⱼ for each pair; the **outer-product rule** computes W = Σₚ sᵀ(p)t(p) in one step.

**Proof.**
1. Starting from zero, after all P pairs the Hebb rule gives **wᵢⱼ = Σₚ sᵢ(p) tⱼ(p)**.
2. The (i, j) element of one outer product sᵀ(p)t(p) is sᵢ(p)tⱼ(p); summing over p gives **Σₚ sᵢ(p) tⱼ(p)**.
3. The two expressions are equal for every i and j, so **W(Hebb) = Σₚ sᵀ(p)t(p)**. ∎

| Basis | Hebb rule | Outer-product rule |
|---|---|---|
| Form | Element by element | Whole matrix |
| Order | One pair at a time | All pairs at once |
| Result | Same W | Same W |

**Why it matters.** The Hebb form is easier for hand working (only non-zero products need writing), while the outer-product form gives compact proofs, such as the signal-and-crosstalk equation xW = Σₚ (x·s(p)) t(p).

**Key points.**
- Hebb is the incremental form; outer product is the batch form.
- Addition is order-independent, so the order of pairs does not matter.
- New pairs can be added later by adding their outer products.

**Example.** Sivanandam's four binary pairs give W = [ [2, 0], [1, 0], [0, 1], [0, 2] ] both weight by weight (Hebb) and as the sum of four outer products.

**Conclusion.** The two rules are the same calculation written two ways.

### (c) Write the retrieval (testing) algorithm of an associative memory.
**Definition.** **Retrieval** (testing) is the process of presenting a key vector x to a trained associative memory and computing the stored pattern associated with it, using the weights W found in training.

**Algorithm.**
- **Step 0:** initialise the weights to the trained W.
- **Step 1:** for each test vector x, do Steps 2–4.
- **Step 2:** set the input-unit activations to x.
- **Step 3:** compute each output's net input **y_inⱼ = Σᵢ xᵢwᵢⱼ** (y_in = xW).
- **Step 4:** apply the activation: binary yⱼ = 1 if y_inⱼ > 0, else 0; bipolar yⱼ = +1 if y_inⱼ > 0, −1 if < 0 (0 is undecided, or keep the previous value in iterative nets).

~~~
   x ──► y_in = xW ──► f ──► y ──► compare with stored targets ──► recognised / not
~~~

**Key points.**
- One matrix product, so recall is fast and parallel.
- A missing input component is entered as 0; a mistaken one has its sign flipped.
- In recurrent nets, y is fed back and Steps 2–4 repeat until stable.

**Example.** W = [ [2, 0], [1, 0], [0, 1], [0, 2] ], x = (1 1 0 0): y_in = (3, 0) → y = (1, 0), the stored target, so x is recognised.

**Conclusion.** Retrieval is multiply by W, then threshold.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). The two algorithms, the 3-line proof and the numerical worked both ways fill 7–8 pages (with the added diagrams and tables).

## Check your understanding
1. Why does the Hebb rule need no learning rate and no stopping condition, unlike the perceptron?
   *Hint:* Is it searching for weights or writing them down?
2. Why did the input (1 0 1 0) switch on both outputs?
   *Hint:* Compute its similarity (dot product) with each stored s.
3. How would you remove pair 3 from a trained memory without retraining?
   *Hint:* W is a sum.

> [!tip] Remember (last-minute)
> - Hebb: W = 0, then **wᵢⱼ += sᵢtⱼ** for each pair. Outer product: **W = Σ sᵀ(p)t(p)** = SᵀT. **Same W** (3-line proof).
> - Training: one pass, no error, no α. Testing: **y_in = xW → step**.
> - Example: **W = [ [2, 0], [1, 0], [0, 1], [0, 2]]**; all four pairs recalled; (0 1 0 0) → (1, 0); (1 0 1 0) → (1, 1) spurious.
> - Auto: t = s, W symmetric, diagonal often 0. Bipolar better than binary.

---
Previous: [[NN-U4-01 Associative Memory and Its Types]] · Next: [[NN-U4-03 Auto-associative Memory Network]] · [[NN-U4 - Quick Revision]]
