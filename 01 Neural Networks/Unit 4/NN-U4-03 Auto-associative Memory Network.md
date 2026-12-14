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

# Unit IV · Topic 3: Auto-associative Memory Network (exam-answer format)

*[outside prof's notes]: Sivanandam & Deepa ch. 4 (auto-associative memory network: architecture, training and testing algorithms, example; iterative auto-associative net), Fausett ch. 3 (autoassociative net, zero diagonal), Zurada ch. 6 (autoassociative memory)* · [[NN-U4 - Quick Revision]] · [[NN - Home]]

> [!danger] ⭐ PRIORITY 1: asked in the real GU university paper as a long answer, or in both papers. Study this first and write it at full length.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q9(b) Mathematical model of an auto-associative memory network [7]
> - PU Q8(a) Auto-associative net, outer product, missing and mistaken data [7]
> - PU Q1(f) Auto vs hetero [2]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list.

---

## Part A — Understand it
**Builds on:** [[NN-U4-01 Associative Memory and Its Types]] · [[NN-U4-02 Hebb Rule and Outer Product Training]]

**The problem.** We often receive a pattern that is damaged — a smudged character, a partly hidden image, a corrupted code word — and want the clean version we already know. We need a network that, given any noisy or incomplete version of a stored pattern, returns the stored pattern itself.

**The core idea.** Store each pattern **with itself**: the training pairs are s : s. Then the network's job is to reproduce its input — but because the weights hold only the stored patterns, what it reproduces is the nearest stored pattern, not the noise. This is an **auto-associative** memory; input and output have the same size n.

**How it works inside.** Training is the outer-product rule with t = s: **W = Σₚ sᵀ(p)s(p)**, an n × n symmetric matrix. Each entry wᵢⱼ = sᵢsⱼ says whether units i and j should agree (+) or disagree (−). Recall computes y_in = xW and applies a bipolar step. Each output unit j collects "votes" from every input unit i: wᵢⱼxᵢ is +1 when xᵢ agrees with the stored pattern's opinion about unit j. A missing input (0) gives no vote; a wrong input gives a wrong vote. As long as correct votes outnumber wrong ones, every unit comes out right.

**Why it works.** For a single stored pattern s with n bipolar components, sW = (s·s)s = n·s: the input gets n votes for each correct component. A test vector with a few missing or flipped entries still has more agreement than disagreement with s, so x·s stays positive and xW = (x·s)s points the same way as s. The diagonal wᵢᵢ = 1 lets a unit vote for itself; it is often set to 0 so the network is pushed by the other units, which matters when several patterns are stored.

**Where it breaks.** When half the components are wrong, the votes cancel (x·s = 0) and nothing can be decided. With several stored patterns, similar patterns add crosstalk and the net can recall a wrong or never-stored (spurious) pattern. A one-pass net may also leave some units wrong; the **iterative** version feeds the output back until it stops changing.

---

## Part B — 14-mark answer (about 7–8 pages)

> [!tip] Exam focus
> **(a) Asked in the real papers:** GU Q9(b) "Explain the mathematical model of an Auto-associative Memory Network." [7] · PU Q8(a) store S = [1, −1, 1, −1] by the outer-product rule and test missing and mistaken data [7] · PU Q1(f) auto vs hetero [2].
> **(b) Likely 14-mark variants and (c) what to write, in order:**
> 1. *"Explain the architecture, training and testing algorithms of an auto-associative network."* → the whole of Part B, §1–§12.
> 2. *"Explain the mathematical model of an auto-associative memory"* (GU Q9b asked it for 7; as a 14-marker) → §1, §2, Diagram 1, §5A in full with Diagram 4 and the model table, §6 with the margin table and Diagram 6, §7 (energy), §8. As a 7-mark half (GU Q9 is split 7 + 7): Part C of this note, and Part C of [[NN-U4-04 Hetero-associative Memory Network]] for Q9(a). Worked full answer: [[GU T-11680 Units III-IV (Q6-Q9)]].
> 3. *"Store the given pattern and test it with missing and mistaken data."* (PU Q8a) → §2, Diagram 1, §4, §5, §6 (W, testing table, margin table), §5A point 4 for the rule; Part C has the PU numbers.
> 4. *"Differentiate auto- and hetero-associative networks with an example."* → §2, Diagram 1, §6 (one test), §11 table, then §6 of [[NN-U4-04 Hetero-associative Memory Network]].

**Likely questions [predicted]:** "Explain the architecture, training and testing algorithm of an auto-associative memory network." · "Train an auto-associative network to store [1 1 1 −1] and test it with the same vector and with one missing and one mistaken entry." (The predicted ones are not from a paper.)

**Asked in the real pre-university paper:** "Explain Auto-Associative Memory Networks. Construct the weight matrix W for storing the bipolar pattern S = [1, −1, 1, −1] using the Outer Product Rule. Test the network's error-correction and recall capability with: (i) Missing data: S_test = [1, 0, 1, −1], (ii) Mistaken/corrupted data: S_test = [−1, −1, 1, −1]." [Pre-University 21-11-2026, Q8(a), 7 marks] · "Define Auto-associative memory and distinguish it from Hetero-associative memory." [Pre-University 21-11-2026, Q1(f), 2 marks].

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (architecture) with points |
| 2 | Training algorithm · Diagram 2 (training flowchart) · testing algorithm · Diagram 3 (testing flowchart) |
| 3 | Mathematical model: storage, recall, one pattern, missing and mistaken entries · Diagram 4 (signal + crosstalk) |
| 4 | Several patterns, zero diagonal, energy · model summary table |
| 5 | Worked numerical: Diagram 5 (W = sᵀs) · testing table · zero-diagonal table |
| 6 | Margin table (0–2 errors) · Diagram 6 (margin bars) · two stored patterns table |
| 7 | Iterative auto-associative net: Diagram 7 · characteristics · advantages/limitations |
| 7½–8 | Applications · auto vs hetero table · conclusion |

### 1. Introduction
An auto-associative memory is the simplest associative memory: it stores a set of patterns and recalls the complete, correct pattern when given a partial or noisy version of it. The input and output layers have the same number of units, and each pattern is associated with itself. It is a single-layer feedforward network, trained in one pass by the Hebb (outer-product) rule, and it is used mainly for **pattern completion** and **noise removal**.

### 2. Definition (draw a box around it)
> [!note] Definition
> An **auto-associative memory network** is a single-layer feedforward associative memory in which the training input and target output vectors are the **same** (s : s). Its n × n weight matrix is formed by the outer-product rule **W = Σₚ sᵀ(p) s(p)**, and recall is **y = f(xW)**. It returns the stored pattern closest to a noisy or incomplete input.

### 3. Diagram 1 — Architecture
> [!example] ✏️ Draw this in the exam
> *Label:* n input units X, n output units Y, weights wᵢⱼ (n × n, symmetric), "output = stored pattern".
~~~
      INPUT LAYER                           OUTPUT LAYER
   x₁ ──[X₁]──┬─────── w₁₁ ───────────────► [Y₁] ──► y₁
              │╲      w₁₂
              │ ╲─────────────────────────► [Y₂] ──► y₂
   x₂ ──[X₂]──┼──╲──── wᵢⱼ ────────────────► ⋮
              │   ╲
   xₙ ──[Xₙ]──┴────────── wₙₙ ─────────────► [Yₙ] ──► yₙ
   n input units, n output units, every Xᵢ connected to every Yⱼ
   W is n × n and symmetric (wᵢⱼ = wⱼᵢ); output pattern = stored input pattern
~~~
Points under the diagram: input and output layers have the same size; full connection; weights symmetric; bipolar step activation at the outputs.

### 4. Training algorithm (Hebb / outer-product rule)
- **Step 0:** initialise all weights to zero, wᵢⱼ = 0 (i, j = 1 … n).
- **Step 1:** for each vector s to be stored, do Steps 2–4.
- **Step 2:** set input activations xᵢ = sᵢ.
- **Step 3:** set output activations yⱼ = sⱼ.
- **Step 4:** update weights **wᵢⱼ(new) = wᵢⱼ(old) + xᵢyⱼ**.
Equivalent matrix form: **W = Σₚ sᵀ(p) s(p)**. Optionally set **wᵢᵢ = 0** (zero diagonal) after training.

> [!example] ✏️ Draw this — Diagram 2: training flowchart
> *Label:* W = 0, next vector s, x = s and y = s, wᵢⱼ += xᵢyⱼ, "last vector?", optional zero diagonal.
~~~
   START: wᵢⱼ = 0 (i, j = 1 … n)
                 │
                 ▼
   ┌──► take next vector s to store
   │             │
   │             ▼
   │    xᵢ = sᵢ ;  yⱼ = sⱼ   (input = target)
   │             │
   │             ▼
   │    wᵢⱼ ← wᵢⱼ + xᵢ yⱼ   (all i, j)
   │   no        ▼
   └─────── last vector?
                 │ yes
                 ▼
   (optional) set wᵢᵢ = 0  ──►  STOP: W = Σ sᵀ(p) s(p)
~~~

### 5. Testing algorithm
- **Step 0:** use the weights from training.
- **Step 1:** for each test vector x, do Steps 2–4.
- **Step 2:** set input activations to x.
- **Step 3:** compute **y_inⱼ = Σᵢ xᵢwᵢⱼ** for j = 1 … n.
- **Step 4:** apply the bipolar step **yⱼ = +1 if y_inⱼ > 0, −1 if y_inⱼ < 0**; y_inⱼ = 0 is **undecided** (no recall for that unit).
- The input is **recognised** if y equals the stored vector.

> [!example] ✏️ Draw this — Diagram 3: testing flowchart
> *Label:* test x (0 = missing, flipped sign = mistake), y_in = xW, bipolar step, "y = stored s?".
~~~
   START: W from training
                 │
                 ▼
   ┌──► take test vector x   (missing entry = 0, mistaken entry = sign flipped)
   │             │
   │             ▼
   │    y_inⱼ = Σᵢ xᵢ wᵢⱼ   (j = 1 … n)
   │             │
   │             ▼
   │    yⱼ = +1 if y_inⱼ > 0 ;  −1 if y_inⱼ < 0 ;  0 = undecided
   │             │
   │             ▼
   │    y = a stored s ?  ── yes ──► recognised ;  no ──► not recognised
   │   no        ▼
   └─────── last test vector?  ── yes ──► STOP
~~~

**Missing and mistaken components:** a missing (unknown) component is entered as **0**; a mistaken one has its **sign flipped**. The systematic test of both is in [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]].

### 5A. Mathematical model of the auto-associative net
Let the P stored patterns be bipolar row vectors s(p) ∈ {−1, +1}ⁿ, p = 1 … P.
1. **Storage:** W = Σₚ sᵀ(p) s(p), i.e. **wᵢⱼ = Σₚ sᵢ(p) sⱼ(p)**. W is n × n and **symmetric** (wᵢⱼ = wⱼᵢ). Each diagonal element is wᵢᵢ = Σₚ sᵢ(p)² = P; the zero-diagonal version is **W₀ = W − P·I**.
2. **Recall:** **y_inⱼ = Σᵢ xᵢ wᵢⱼ** (y_in = xW) and **yⱼ = f(y_inⱼ)**, f = bipolar step (+1 if > 0, −1 if < 0).
3. **One stored pattern s:** y_in = x sᵀ s = **(x · s) s**. The net input is the stored pattern scaled by the similarity x · s, so **y = s whenever x · s > 0**. For the exact key, x · s = s · s = n.
4. **Missing and mistaken entries:** each missing entry (0) removes one +1 from x · s, each mistaken (flipped) entry turns a +1 into a −1. With m missing and k mistaken, **x · s = n − m − 2k**, so **y_in = (n − m − 2k) s**, and recall is correct if and only if **m + 2k < n**.
5. **Several stored patterns, key x = s(k):** y_in = (s(k) · s(k)) s(k) + Σ_{p≠k} (s(k) · s(p)) s(p) = **n s(k) + crosstalk**. If the stored patterns are mutually **orthogonal** (s(k) · s(p) = 0), the crosstalk is zero and recall is perfect. With the zero diagonal, y_in = (n − P) s(k) + crosstalk, so at most **P = n − 1** orthogonal patterns can be stored.
6. **Iterative version:** the energy **E(x) = −½ x W₀ xᵀ** never increases when units are updated one at a time, so the state settles in a minimum; stored patterns are minima. For the single stored s = [1 1 1 −1] with zero diagonal (W₀ = W − I), E(s) = −6.

> [!example] ✏️ Draw this — Diagram 4: the mathematical model (signal + crosstalk)
> *Label:* key x, W = Σ sᵀs, y_in = xW, sign f, output y; under it the signal term and the crosstalk term.
~~~
   key x ──► [ y_in = x · W ] ──► [ f = sign ] ──► y
                   ▲
                   │  W = Σₚ sᵀ(p) s(p)    (n × n, symmetric, wᵢᵢ = P)
                   │
   y_in = (x · s(k)) s(k)   +   Σ_{p≠k} (x · s(p)) s(p)
          └──── signal ────┘     └────── crosstalk ──────┘
   recall is correct when, in every component, the signal outweighs the crosstalk
~~~

| Quantity | Formula | Meaning |
|---|---|---|
| Weight | wᵢⱼ = Σₚ sᵢ(p) sⱼ(p) | How often units i and j agree in the stored patterns |
| Net input | y_in = xW | Weighted vote of all units for each unit |
| One pattern | y_in = (x · s) s | Stored pattern scaled by similarity |
| Errors allowed | m + 2k < n | m missing (cost 1 each), k mistaken (cost 2 each) |
| Capacity (zero diagonal, orthogonal) | P ≤ n − 1 | Signal (n − P) must stay positive |

### 6. Worked numerical
**Problem.** Train an auto-associative network to store **s = [1 1 1 −1]** and test it with (a) the same vector, (b) one missing entry, (c) one mistaken entry.

**Training.** W = sᵀs:
> [!example] ✏️ Draw this — Diagram 5: W as the outer product of s with itself
> *Label:* column sᵀ, row s, the 4 × 4 result (rows 1–3 = s, row 4 = −s), symmetric.
~~~
          ┌  1 ┐                       ┌  1   1   1  −1 ┐
   W  =   │  1 │ [ 1  1  1  −1 ]  =    │  1   1   1  −1 │
          │  1 │                       │  1   1   1  −1 │
          └ −1 ┘                       └ −1  −1  −1   1 ┘
~~~
Row i is sᵢ times s: rows 1–3 equal s, row 4 equals −s.

**Testing (full W)**

| Case | Test x | y_in = xW | y = f(y_in) | Result |
|---|---|---|---|---|
| (a) same vector | [1 1 1 −1] | [4 4 4 −4] | [1 1 1 −1] | ✔ recognised |
| (b) first entry missing | [0 1 1 −1] | [3 3 3 −3] | [1 1 1 −1] | ✔ recognised |
| (b′) last entry missing | [1 1 1 0] | [3 3 3 −3] | [1 1 1 −1] | ✔ recognised |
| (c) first entry mistaken | [−1 1 1 −1] | [2 2 2 −2] | [1 1 1 −1] | ✔ recognised |

How to show one product in the exam (case c, first output): y_in₁ = (−1)(1) + (1)(1) + (1)(1) + (−1)(−1) = −1 + 1 + 1 + 1 = 2.

> [!success] Answer
> **W = sᵀs** as above. The exact vector gives [4 4 4 −4]; one missing gives [3 3 3 −3]; one mistake gives [2 2 2 −2]; all recall **[1 1 1 −1]**. Each missing entry lowers every net input by 1, each mistake by 2. (Computed and checked with Python.)

**Same tests with zero diagonal (W₀ = W with wᵢᵢ = 0)**

| Test x | y_in = xW₀ | y | Result |
|---|---|---|---|
| [1 1 1 −1] | [3 3 3 −3] | [1 1 1 −1] | ✔ |
| [0 1 1 −1] | [3 2 2 −2] | [1 1 1 −1] | ✔ |
| [−1 1 1 −1] | [3 1 1 −1] | [1 1 1 −1] | ✔ — and the wrong first unit is now corrected by the others (3) |

With a zero diagonal, a unit's output depends only on the **other** units, so a wrong unit cannot vote for its own wrong value. This is why the zero diagonal is used in iterative nets and when several patterns are stored.

**How many errors can this memory take? (n = 4, one stored pattern, computed in Python)**

| Test x | Missing m | Mistaken k | x · s = 4 − m − 2k | y_in | y | Result |
|---|---|---|---|---|---|---|
| [1 1 1 −1] | 0 | 0 | 4 | [4 4 4 −4] | [1 1 1 −1] | ✔ |
| [0 1 1 −1] | 1 | 0 | 3 | [3 3 3 −3] | [1 1 1 −1] | ✔ |
| [0 0 1 −1] | 2 | 0 | 2 | [2 2 2 −2] | [1 1 1 −1] | ✔ |
| [−1 1 1 −1] | 0 | 1 | 2 | [2 2 2 −2] | [1 1 1 −1] | ✔ |
| [0 −1 1 −1] | 1 | 1 | 1 | [1 1 1 −1] | [1 1 1 −1] | ✔ |
| [−1 −1 1 −1] | 0 | 2 | 0 | [0 0 0 0] | [0 0 0 0] | ✘ no recall |

> [!example] ✏️ Draw this — Diagram 6: recall margin x · s for each test
> *Label:* each test vector, its margin bar, the cost per missing entry (1) and per mistake (2), the failure at 0.
~~~
   test vector                        x · s   (recall needs > 0)
   exact             [ 1  1  1 −1]     4    ████████
   1 missing         [ 0  1  1 −1]     3    ██████
   2 missing         [ 0  0  1 −1]     2    ████
   1 mistake         [−1  1  1 −1]     2    ████
   1 miss + 1 mist.  [ 0 −1  1 −1]     1    ██
   2 mistakes        [−1 −1  1 −1]     0    ✘  y = [0 0 0 0]
   each missing entry costs 1, each mistake costs 2  (half the entries wrong → fails)
~~~

**Storing a second pattern costs error-correcting power.** Add s(2) = [1 −1 1 1], which is orthogonal to s(1) = [1 1 1 −1] (dot product 0). Then W = sᵀ(1)s(1) + sᵀ(2)s(2) = [ [2, 0, 2, 0], [0, 2, 0, −2], [2, 0, 2, 0], [0, −2, 0, 2]] (computed in Python).

| Test x | y_in = xW | y | Result |
|---|---|---|---|
| s(1) = [1 1 1 −1] | [4 4 4 −4] | [1 1 1 −1] | ✔ |
| s(2) = [1 −1 1 1] | [4 −4 4 4] | [1 −1 1 1] | ✔ |
| s(1), first entry missing [0 1 1 −1] | [2 4 2 −4] | [1 1 1 −1] | ✔ |
| s(1), first entry mistaken [−1 1 1 −1] | [0 4 0 −4] | [0 1 0 −1] | ✘ two units undecided |

With one pattern, a single mistake was corrected; with two orthogonal patterns in only four units, the same mistake is not (with the zero diagonal it gives the wrong vector [1 1 −1 −1]). The more patterns are stored, the smaller the error each can tolerate: this is the capacity limit in numbers.

### 7. Iterative (recurrent) auto-associative net
> [!example] ✏️ Draw this in the exam — Diagram 7: iterative auto-associative net
> *Label:* x(0), y_in = x·W₀, f, x(1), the feedback loop, "repeat until x(k+1) = x(k)".
~~~
   x(0) ──► [ y_in = x·W₀ ] ──► [ f ] ──► x(1) ──┐
                 ▲                                │
                 └────────────────────────────────┘
          repeat until x(k+1) = x(k)  (stable) or a maximum number of steps
~~~
- If one pass does not fully restore a pattern, the output is **fed back** as the next input and the process repeats until the vector stops changing.
- The diagonal is set to zero; each pass can correct units that were still wrong.
- Possible outcomes: converge to the stored pattern ✔, converge to a spurious stable pattern ✘, or (rarely) oscillate.
- This is the recurrent auto-associative memory; the Hopfield network extends it (outside this syllabus).

### 8. Characteristics / properties
1. **Same size in and out** (n → n); pairs are s : s.
2. **Symmetric weights** (wᵢⱼ = wⱼᵢ) because W = Σ sᵀs.
3. **One-pass training**; no error, no learning rate.
4. **Pattern completion:** missing entries (0) are filled in.
5. **Error correction:** a few flipped entries are corrected.
6. **Capacity limited**; best with bipolar, mutually orthogonal patterns (at most n − 1 with zero diagonal).

### 9. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Restores incomplete and noisy patterns | Fails when about half the entries are wrong |
| Very fast recall (one product) | Limited number of storable patterns |
| Simple one-shot training | Correlated patterns cause crosstalk and spurious recall |
| Fault tolerant — distributed storage | Only reproduces stored patterns; cannot map to new codes |

### 10. Applications
- **Image and character restoration** (fill in missing pixels, remove noise).
- **Error correction** of corrupted binary/bipolar code words.
- **Recognition of a known pattern** from a partial view (fingerprint, face).
- **Pre-processing** before a hetero-associative stage.

### 11. Comparison: auto- vs hetero-associative network (always include)

| Basis | Auto-associative | Hetero-associative |
|---|---|---|
| Pairs | s : s | s : t |
| Layer sizes | n → n | n → m |
| W | n × n, symmetric | n × m |
| Purpose | Complete/clean a pattern | Map to a different pattern |
| Iterative version | Iterative auto net (zero diagonal) | BAM |

### 12. Conclusion
An auto-associative network stores patterns with themselves in a symmetric weight matrix W = Σ sᵀs and recalls by y = f(xW). It restores incomplete and noisy versions of a stored pattern — in the example, the exact, one-missing and one-mistaken versions of [1 1 1 −1] all recall it. Its limits are capacity and crosstalk, and an iterative version with zero diagonal improves its correcting power.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "Explain Auto-Associative Memory Networks. Construct the weight matrix W for storing the bipolar pattern S = [1, −1, 1, −1] using the Outer Product Rule. Test the network's error-correction and recall capability with: (i) Missing data: S_test = [1, 0, 1, −1], (ii) Mistaken/corrupted data: S_test = [−1, −1, 1, −1]." [Pre-University 21-11-2026, Q8(a), 7 marks]
(The numbers below are the paper's. Part B's example, s = [1 1 1 −1], works the same way and is the one to use if the question gives no data.)

*Page plan: Page 1: introduction, definition, Diagram 1 (architecture), training and testing algorithm, Diagram 2 (mathematical model) · Page 2: weight matrix with substitution, check with S, test (i) · Page 3: test (ii), results table, Diagram 3 (vote margins) · Page 3½–4: advantages/limitations, missing vs mistaken table, conclusion.*

### C1. Introduction
An ordinary memory is read by address; an associative memory is read by **content**: give it part of a pattern, or a noisy copy, and it returns the whole stored pattern. In an **auto-associative** memory each pattern is stored with itself, so its job is to **clean up and complete** noisy inputs.

### C2. Definition
> [!note] Definition: Auto-associative memory
> An **auto-associative memory** is a single-layer network that stores patterns s : s in a symmetric n × n weight matrix **W = Σₚ sᵀ(p) s(p)** and recalls the **same** stored pattern when given an incomplete (missing) or noisy (mistaken) version of it.

### C3. Diagram 1: architecture
> [!example] ✏️ Draw this
~~~
  x₁ ─┬─────► Y₁ ──► y₁
  x₂ ─┼─ W ─► Y₂ ──► y₂        every input connected to every output
  x₃ ─┼─────► Y₃ ──► y₃        W = sᵀs (4 × 4, symmetric, wᵢⱼ = sᵢsⱼ)
  x₄ ─┴─────► Y₄ ──► y₄        output layer has the same size as the input
~~~

### C4. Training and testing algorithm
**Training (Hebb / outer product):** set W = 0; for each stored s, wᵢⱼ += sᵢsⱼ; in matrix form **W = Σ sᵀs**. One pass.
**Testing:** present x (missing component = 0, mistaken component = sign flipped); compute **y_inⱼ = Σᵢ xᵢwᵢⱼ**; set yⱼ = +1 if y_inⱼ > 0, −1 if y_inⱼ < 0. Recall succeeds if y = s.

**Mathematical model in one line each:** storage wᵢⱼ = Σₚ sᵢ(p)sⱼ(p) (W symmetric, wᵢᵢ = P); recall y_in = xW, y = sign(y_in); for one stored pattern y_in = (x · s) s, so the pattern is recalled whenever x · s > 0, i.e. when m missing and k mistaken entries satisfy m + 2k < n.

> [!example] ✏️ Draw this (Diagram 2: mathematical model)
> *Label:* x, W = Σ sᵀs, y_in = xW, sign, y; the signal and crosstalk terms.
~~~
   x ──► [ y_in = x · W ] ──► [ sign ] ──► y        W = Σₚ sᵀ(p) s(p)
   y_in = (x · s(k)) s(k)  +  Σ_{p≠k} (x · s(p)) s(p)
          signal               crosstalk (0 if patterns orthogonal)
~~~

### C5. Weight matrix
W = sᵀs, so wᵢⱼ = sᵢsⱼ. Substitutions: w₁₂ = (1)(−1) = −1; w₁₃ = (1)(1) = 1; w₂₂ = (−1)(−1) = 1.
~~~
         [ 1 −1  1 −1]
  W  =   [−1  1 −1  1]        (wᵢⱼ = sᵢ sⱼ)
         [ 1 −1  1 −1]
         [−1  1 −1  1]
~~~
**Check with S:** y_in₁ = 1(1) + (−1)(−1) + 1(1) + (−1)(−1) = 4; y_in = [4, −4, 4, −4] → y = [1, −1, 1, −1] = S ✓.

### C6. Test (i): missing data, S_test = [1, 0, 1, −1]
The unknown 2nd component is entered as 0, so it adds nothing to any sum.
- y_in₁ = 1(1) + 0(−1) + 1(1) + (−1)(−1) = **3**
- y_in₂ = 1(−1) + 0(1) + 1(−1) + (−1)(1) = **−3**
- y_in₃ = 3 (column 3 = column 1); y_in₄ = −3 (column 4 = column 2)
y_in = [3, −3, 3, −3] → y = **[1, −1, 1, −1] = S** ✓. The missing value is filled in.

### C7. Test (ii): mistaken data, S_test = [−1, −1, 1, −1]
The 1st component is flipped from 1 to −1.
- y_in₁ = (−1)(1) + (−1)(−1) + 1(1) + (−1)(−1) = −1 + 1 + 1 + 1 = **2**
- y_in₂ = (−1)(−1) + (−1)(1) + 1(−1) + (−1)(1) = 1 − 1 − 1 − 1 = **−2**
- y_in₃ = 2; y_in₄ = −2
y_in = [2, −2, 2, −2] → y = **[1, −1, 1, −1] = S** ✓. The error is corrected.

| Test | Input | y_in | Output | Recalled? |
|---|---|---|---|---|
| Stored | [1, −1, 1, −1] | [4, −4, 4, −4] | [1, −1, 1, −1] | Yes |
| (i) 1 missing | [1, 0, 1, −1] | [3, −3, 3, −3] | [1, −1, 1, −1] | Yes |
| (ii) 1 mistake | [−1, −1, 1, −1] | [2, −2, 2, −2] | [1, −1, 1, −1] | Yes |

> [!success] Answer (box this)
> W = sᵀs as above. Missing data → [1, −1, 1, −1] ✓; mistaken data → [1, −1, 1, −1] ✓.

### C8. Why it works: Diagram 2
Each output is a **vote** by all inputs. One missing input loses one vote (4 → 3); one mistaken input removes a correct vote and adds a wrong one (4 → 2).
> [!example] ✏️ Draw this (Diagram 3: signal margin)
~~~
   |y_in|  4 ████████  stored pattern
           3 ██████    1 missing    (lose 1 vote)
           2 ████      1 mistake    (lose 1, add 1 wrong)
           0           2 mistakes   → undecided, recall fails
~~~
With the same W, 2 missing ([0, 0, 1, −1]) still recalls S, but 2 mistakes ([−1, 1, 1, −1]) give y_in = [0, 0, 0, 0]: undecided.

### C9. Advantages, limitations and comparison

| Advantages | Limitations |
|---|---|
| Recalls from incomplete or noisy input | Few patterns can be stored |
| One-pass training, fast recall | Correlated patterns cause crosstalk |
| Distributed, fault-tolerant storage | −S is also stable (spurious reversed state) |

| Basis | Missing data | Mistaken data |
|---|---|---|
| Entered as | 0 | Sign flipped |
| Effect on y_in | Loses one vote (4 → 3) | Reverses one vote (4 → 2) |
| Tolerance here | 2 missing recalled | 1 mistake recalled, 2 fail |

### C10. Conclusion
The outer-product rule gives W = sᵀs; the network recalls S = [1, −1, 1, −1] from both the missing-data and the mistaken-data inputs. Recall is a majority vote, so the memory tolerates missing values better than mistakes.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker (about 200–250 words, one page): **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) What is an auto-associative memory?
*(Asked with the hetero contrast as Q1(f) [Pre-University 21-11-2026]; that full answer is in [[NN-U4-01 Associative Memory and Its Types]] Part D (b).)*

**Definition.** An **auto-associative memory** is a single-layer neural network in which each stored pattern is associated with **itself** (training pairs s : s). Given a noisy or incomplete version of a stored pattern, it recalls the clean, complete pattern.

**Explanation.** Training uses the Hebb / outer-product rule, **W = Σₚ sᵀ(p)s(p)**, an n × n symmetric matrix. Recall is y = f(xW) with the bipolar step. Each output unit adds the "votes" of all input units through the weights; for a stored pattern every vote agrees, so a few missing or wrong inputs are outvoted by the correct ones.

~~~
   noisy x (n) ──► [ W = Σ sᵀs, n × n ] ──► f ──► clean s (n)
~~~

| Feature | Value |
|---|---|
| Pairs stored | s : s |
| W | n × n, symmetric, diagonal often set to 0 |
| Job | Pattern completion, noise removal |

**Key points.**
- Input and output have the same size.
- One-pass training; one matrix product for recall.
- Tolerates missing (0) and mistaken (sign-flipped) components up to a limit.
- Iterated (output fed back), it becomes a recurrent memory such as the Hopfield net.

**Example.** s = [1 1 1 −1]: the key [−1 1 1 −1] (first entry wrong) gives xW = [2 2 2 −2] → [1 1 1 −1], the stored pattern.

**Conclusion.** An auto-associative memory gives back the stored pattern that the input most resembles.

### (b) Why is the diagonal of the auto-associative weight matrix often set to zero?
**Definition.** Setting the diagonal to zero means **wᵢᵢ = 0** for every unit: no unit feeds its own previous value back to itself. For one pattern W₀ = sᵀs − I; for P patterns W₀ = Σ sᵀs − P·I.

**Explanation.** With the full diagonal, each unit's net input includes xᵢ·wᵢᵢ = xᵢ, a vote for its own current value, which is wrong when that component is a mistake. With a zero diagonal a unit's new value depends only on the **other** units, so a wrong unit can be corrected by the rest. In iterative (Hopfield-type) nets the zero diagonal is also needed for the energy argument that guarantees convergence.

| Test x (s = [1 1 1 −1]) | Full W | Zero diagonal W₀ |
|---|---|---|
| [1 1 1 −1] | [4 4 4 −4] | [3 3 3 −3] |
| [−1 1 1 −1] (first wrong) | [2 2 2 −2] | [3 1 1 −1] |

**Key points.**
- Removes self-reinforcement of wrong values.
- Needed for the n − 1 orthogonal-pattern capacity result.
- Needed for the energy function to decrease in recurrent nets.

**Example.** In the table, the wrong first unit gets net input 3 from the others with W₀, so it is firmly corrected to +1.

**Conclusion.** A zero diagonal makes each unit listen only to the others.

### (c) Write the testing algorithm of an auto-associative network.
**Definition.** **Testing** (retrieval) presents a test vector to the trained auto-associative net and checks whether the output equals a stored vector.

**Algorithm.**
- **Step 0:** set the weights to the trained W (Hebb / outer product).
- **Step 1:** for each test vector x, do Steps 2–4.
- **Step 2:** set the input activations to x (missing component = 0; mistaken = sign flipped).
- **Step 3:** compute **y_inⱼ = Σᵢ xᵢwᵢⱼ**, j = 1 … n.
- **Step 4:** yⱼ = +1 if y_inⱼ > 0, −1 if y_inⱼ < 0; 0 is undecided.
The vector is **recognised** if y equals the stored vector.

~~~
   x ──► y_in = xW ──► bipolar step ──► y ──► y = s ? recognised : not recognised
~~~

| Test (s = [1 1 1 −1]) | xW | Result |
|---|---|---|
| exact | [4 4 4 −4] | ✔ |
| 1 missing [0 1 1 −1] | [3 3 3 −3] | ✔ |
| 2 mistakes [−1 −1 1 −1] | [0 0 0 0] | ✘ undecided |

**Key points.**
- One matrix product; no iteration in the basic net.
- Each missing entry lowers every |y_in| by 1, each mistake by 2.
- For an iterative net, feed y back and repeat until stable.

**Example.** One product in full for the mistaken input [−1 1 1 −1]: y_in₁ = (−1)(1) + (1)(1) + (1)(1) + (−1)(−1) = 2 > 0, so y₁ = +1 and the wrong first entry is corrected.

**Conclusion.** Multiply by W, threshold, and compare with the stored vector.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Architecture, both algorithms, the numerical with all test rows and the iterative net fill 7–8 pages (with the added diagrams and tables).

## Check your understanding
1. Why does each missing entry lower the net input by 1 but each mistaken entry by 2?
   *Hint:* Compare "no vote" with "a vote for the wrong side".
2. In the zero-diagonal test of [−1 1 1 −1], why is y_in₁ = 3 while with the full W it was 2?
   *Hint:* What does w₁₁ multiply?
3. Why does a test vector with two of the four entries flipped give no decision at all?
   *Hint:* For one stored pattern, xW = (x·s)s; what is x·s here?

> [!tip] Remember (last-minute)
> - Auto = s : s, n → n, **W = Σ sᵀs** (symmetric, diagonal often 0), recall **y = f(xW)**.
> - Example s = [1 1 1 −1]: exact [4 4 4 −4], 1 missing [3 3 3 −3], 1 mistake [2 2 2 −2] → all recall s.
> - Missing → 0 (costs 1), mistaken → flipped (costs 2).
> - Iterative net: feed output back until stable; zero diagonal.

---
Previous: [[NN-U4-02 Hebb Rule and Outer Product Training]] · Next: [[NN-U4-04 Hetero-associative Memory Network]] · [[NN-U4 - Quick Revision]]
