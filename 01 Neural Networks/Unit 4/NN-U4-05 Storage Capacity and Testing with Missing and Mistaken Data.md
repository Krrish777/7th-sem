---
type: "topic"
subject: "Neural Networks"
unit: 4
syllabus_topics:
  - "Storage capacity"
  - "Testing of associative memory for missing and mistaken data"
priority: "P2 — high"
past_paper_count: 2
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit IV · Topic 5: Storage Capacity and Testing with Missing and Mistaken Data (exam-answer format)

*[outside prof's notes]: Fausett ch. 3 (storage capacity of the autoassociative net; testing with missing and mistaken data), Sivanandam & Deepa ch. 4 (testing auto-associative nets with noisy inputs, storage capacity), Zurada ch. 6 (crosstalk, capacity of linear associators)* · [[NN-U4 - Quick Revision]] · [[NN - Home]]

> [!warning] PRIORITY 2 — asked in one of the two real papers.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - PU Q8(a) Testing with missing and mistaken data [7, part]
> - PU Q9(b) Storage capacity limits [7, part]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list.

---

## Part A — Understand it
**Builds on:** [[NN-U4-03 Auto-associative Memory Network]] · [[NN-U4-04 Hetero-associative Memory Network]]

**The problem.** An associative memory keeps all its patterns in one weight matrix. Two questions follow. How many patterns can it hold before they spoil each other (**storage capacity**)? And how much damage can a test input have — entries unknown (**missing**) or entries wrong (**mistaken**) — before recall fails?

**The core idea.** Recall is a vote. For a test vector x, xW = Σₚ (x·s(p)) t(p): every stored target gets a vote equal to how similar x is to its input. The target we want gets the **signal**; all the others make **crosstalk**. Recall succeeds when the signal beats the crosstalk for every output unit.

**How it works inside.** With bipolar values, each correct entry of x adds +1 to the similarity with the right pattern, a **missing** entry (set to 0) adds nothing, and a **mistaken** entry (sign flipped) adds −1. So a missing entry costs 1 vote, but a mistake costs 2: it removes a correct vote and adds a wrong one. For one stored pattern of length n, recall works as long as **(number missing) + 2 × (number mistaken) < n**. Capacity works the same way: if the stored inputs are **orthogonal** (dot product 0), the crosstalk terms vanish exactly; if they are similar, crosstalk grows with every extra pattern.

**Why the capacity limit is n − 1.** For an auto-associative net with zero diagonal, storing P mutually orthogonal bipolar vectors gives recall s(k)W₀ = (n − P)s(k). This is a positive multiple of s(k) as long as P < n, so up to **n − 1** orthogonal patterns are recalled perfectly. At P = n the weight matrix becomes all zeros and nothing can be recalled.

**Where it breaks.** Real patterns are rarely orthogonal. Correlated patterns create crosstalk long before n − 1, and the net can then collapse several stored patterns into one, or settle on a pattern that was never stored (a **spurious** state).

---

## Part B — 14-mark answer (about 7–8 pages)

**Likely questions [predicted]:** "What is the storage capacity of an associative memory? How does it depend on orthogonality?" · "Train an auto-associative net for [1 1 1 −1] and test it with missing and mistaken data." · "Explain crosstalk." (The predicted ones are not from a paper.)

**Asked in the real pre-university paper:** "Discuss the theoretical storage capacity limits of Hopfield and Associative Memory Networks. What are Spurious States, and what algorithmic safeguards exist to prevent network convergence into local spurious energy minima?" [Pre-University 21-11-2026, Q9(b), 7 marks; full answer in [[NN-U4-07 Hopfield Network Storage Capacity and Spurious States]] Part C] · "… Test the network's error-correction and recall capability with: (i) Missing data: S_test = [1, 0, 1, −1], (ii) Mistaken/corrupted data: S_test = [−1, −1, 1, −1]." [Pre-University 21-11-2026, Q8(a), 7 marks; full answer in [[NN-U4-03 Auto-associative Memory Network]] Part C].

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction · Definitions (boxed): storage capacity, missing, mistaken, crosstalk · Diagram 1 |
| 2 | Why recall works: signal + crosstalk · capacity n − 1 with proof |
| 3 | Capacity numerical: orthogonal set table · Diagram 2 (recall factor n − P) |
| 4 | Correlated patterns table · Diagram 3 (f and g collapse into e) |
| 5 | Missing vs mistaken: rule, Diagram 4 (W), test table, key result |
| 6 | Diagram 5 (margin bars) · zero-diagonal note · factors affecting capacity |
| 7 | Characteristics · advantages/limitations table · applications |
| 7½ | Missing vs mistaken comparison table · conclusion |

### 1. Introduction
Every associative memory superimposes its patterns in one weight matrix. This makes recall from noisy inputs possible, but it also means the stored patterns interfere. Two practical measures describe a memory: its **storage capacity** — how many patterns it can store and still recall — and its **noise tolerance** — how many missing or mistaken components a test input may have. Both are explained by one formula: recall = signal + crosstalk.

### 2. Definitions (draw a box around it)
> [!note] Definitions
> - **Storage capacity:** the maximum number of patterns (or pattern pairs) an associative memory can store and still recall correctly. For a Hebb-rule auto-associative net with n bipolar units and **zero diagonal**, it can store up to **n − 1 mutually orthogonal** vectors (Fausett). Correlated patterns reduce it sharply.
> - **Missing data:** a component whose value is unknown; it is entered as **0** (no information).
> - **Mistaken data:** a component whose value is wrong; its **sign is flipped** (+1 ↔ −1).
> - **Crosstalk:** the part of the recall signal xW that comes from stored patterns other than the one being recalled.

### 3. Diagram 1 — Signal versus crosstalk
> [!example] ✏️ Draw this in the exam
> *Label:* the test input, the signal term, the crosstalk term, and the two outcomes (few orthogonal patterns vs many similar ones).
~~~
   test x ──► x·W = (x·s(k)) t(k)        +   Σ_{p≠k} (x·s(p)) t(p)
                    └── SIGNAL ──┘             └──── CROSSTALK ────┘
                         │                              │
   few, orthogonal patterns ─► crosstalk ≈ 0 ─► correct recall
   many / similar patterns  ─► crosstalk large ─► wrong or spurious recall
~~~

### 4. Why recall works — the signal and crosstalk equation
For W = Σₚ sᵀ(p)t(p) and a test vector x:
**xW = Σₚ (x·s(p)) t(p) = (x·s(k)) t(k) + Σ_{p≠k} (x·s(p)) t(p)**
- If x = s(k) and patterns are bipolar, the signal term is n·t(k).
- **Orthogonal** patterns (s(k)·s(p) = 0 for p ≠ k) give **zero crosstalk** ⇒ perfect recall.
- **Correlated** patterns give non-zero crosstalk; with enough of them it outweighs the signal.

### 5. Storage capacity of the auto-associative net (n − 1 orthogonal patterns)
Each outer product sᵀs has diagonal entries sᵢ² = 1, so P stored patterns put P on every diagonal entry; zeroing the diagonal gives **W₀ = Σₚ sᵀ(p)s(p) − P·I**. For mutually orthogonal patterns, recall of s(k) gives:
- s(k)·Σₚ sᵀ(p)s(p) = (s(k)·s(k)) s(k) = n·s(k)
- s(k)·(P·I) = P·s(k)
- ⇒ **s(k)W₀ = (n − P) s(k)**
So recall is correct while **P < n**, i.e. up to **n − 1** patterns. At P = n the matrix W₀ is zero.

### 6. Capacity numerical (n = 4, zero diagonal)
Mutually orthogonal bipolar vectors of length 4: a = [1 1 1 1], b = [1 −1 1 −1], c = [1 1 −1 −1], d = [1 −1 −1 1] (every pair has dot product 0).

| Stored | W₀ | Recall of each stored vector | Result |
|---|---|---|---|
| a, b (P = 2) | [ [0 0 2 0], [0 0 0 2], [2 0 0 0], [0 2 0 0]] | aW₀ = [2 2 2 2], bW₀ = [2 −2 2 −2] = 2 × itself | ✔ both |
| a, b, c (P = 3) | [ [0 1 1 −1], [1 0 −1 1], [1 −1 0 1], [−1 1 1 0]] | each sW₀ = 1 × itself (e.g. cW₀ = [1 1 −1 −1]) | ✔ all three |
| a, b, c, d (P = 4 = n) | all zeros | every sW₀ = [0 0 0 0] | ✘ nothing recalled |

This matches s(k)W₀ = (n − P)s(k): factor 2, then 1, then 0. **Capacity here = 3 = n − 1.**

> [!example] ✏️ Draw this — Diagram 2: recall strength as patterns are added (n = 4, orthogonal, zero diagonal)
> *Label:* axes (recall factor n − P, number of stored patterns P), the bars 3, 2, 1, 0, the capacity line at P = n − 1 = 3.
~~~
   recall factor (n − P)
     3 ┤ ███                       s W₀ = (n − P) s
     2 ┤ ███   ███
     1 ┤ ███   ███   ███           ← P = 3 = n − 1: still recalled (capacity)
     0 ┤ ███   ███   ███   ───     ← P = 4 = n: W₀ = 0, nothing recalled
       └──┬─────┬─────┬─────┬──── P (patterns stored)
          1     2     3     4
   each extra pattern lowers every recall signal by 1
~~~
(For P = 1 the recall is s W₀ = 3s, computed in Python like the rest of the table.)

**Correlated patterns fail much earlier.** Store e = [1 1 1 1], f = [1 1 1 −1], g = [1 1 −1 1] (dot products e·f = 2, e·g = 2, f·g = 0), zero diagonal:

| Test | xW₀ | y | Result |
|---|---|---|---|
| e | [5 5 1 1] | [1 1 1 1] | ✔ |
| f | [3 3 3 1] | [1 1 1 1] | ✘ recalls e |
| g | [3 3 1 3] | [1 1 1 1] | ✘ recalls e |

Three patterns — the same number that worked when orthogonal — but crosstalk makes f and g collapse into e. (All values computed and checked with Python.)

> [!example] ✏️ Draw this — Diagram 3: correlated patterns collapse into one
> *Label:* the three stored patterns, their dot products, and the recall arrows: e → e ✔, f → e ✘, g → e ✘.
~~~
   STORED (correlated)            dot products            RECALLED
   e = [1  1  1  1] ──────────────────────────────────►  [1 1 1 1] = e  ✔
   f = [1  1  1 −1] ── e·f = 2 ───────────────────────►  [1 1 1 1] = e  ✘
   g = [1  1 −1  1] ── e·g = 2 ───────────────────────►  [1 1 1 1] = e  ✘
                       (f·g = 0)
   e overlaps both others, so its crosstalk dominates: one "attractor" swallows the rest
~~~

### 7. Testing with missing and mistaken data
**How the input is formed (bipolar):**
- **Missing** component → **0**: it gives no vote, neither right nor wrong.
- **Mistaken** component → **sign flipped**: it removes a correct vote **and** adds a wrong one.

**Worked numerical.** Store s = [1 1 1 −1] with W = sᵀs (full diagonal, as in [[NN-U4-03 Auto-associative Memory Network]]):
> [!example] ✏️ Draw this — Diagram 4: the weight matrix W = sᵀs
> *Label:* the 4 × 4 matrix; rows 1–3 equal s, row 4 equals −s; symmetric.
~~~
        [  1   1   1  −1 ]
   W =  [  1   1   1  −1 ]
        [  1   1   1  −1 ]
        [ −1  −1  −1   1 ]
~~~

| Test vector | Situation | x·s | xW | f(xW) | Result |
|---|---|---|---|---|---|
| [1 1 1 −1] | exact | 4 | [4 4 4 −4] | [1 1 1 −1] | ✔ recognised |
| [0 1 1 −1] | 1 missing | 3 | [3 3 3 −3] | [1 1 1 −1] | ✔ |
| [−1 1 1 −1] | 1 mistake | 2 | [2 2 2 −2] | [1 1 1 −1] | ✔ |
| [0 0 1 −1] | 2 missing | 2 | [2 2 2 −2] | [1 1 1 −1] | ✔ |
| [−1 −1 1 −1] | 2 mistakes | 0 | [0 0 0 0] | undecided | ✘ not recognised |
| [0 0 0 −1] | 3 missing | 1 | [1 1 1 −1] | [1 1 1 −1] | ✔ |

> [!success] Key result
> For one stored pattern, xW = (x·s)s and **x·s = n − (missing) − 2 × (mistakes)**. Recall works while this is positive. Here n = 4: even **3 missing** entries are recovered, but **2 mistakes** give x·s = 0 and recall fails. **A mistake hurts twice as much as a missing entry.** (Computed and checked with Python.)

> [!example] ✏️ Draw this — Diagram 5: how much signal is left after damage (n = 4)
> *Label:* each test vector with its x·s bar, "missing costs 1, mistake costs 2", the failure at 0.
~~~
   test                          x · s     (recall needs > 0)
   exact        [ 1  1  1 −1]      4      ████████
   1 missing    [ 0  1  1 −1]      3      ██████
   1 mistake    [−1  1  1 −1]      2      ████
   2 missing    [ 0  0  1 −1]      2      ████
   3 missing    [ 0  0  0 −1]      1      ██
   2 mistakes   [−1 −1  1 −1]      0      ✘ undecided
~~~

With a zero diagonal the 2-mistake input [−1 −1 1 −1] gives xW₀ = [1 1 −1 1] → [1 1 −1 1], a vector that was never stored — a **spurious** output instead of "undecided".

### 8. Factors affecting storage capacity
1. **Orthogonality of stored inputs:** orthogonal → zero crosstalk → maximum capacity; correlated → capacity falls.
2. **Number of units n:** capacity grows with n (n − 1 orthogonal patterns for the auto net).
3. **Coding:** bipolar stores more reliably than binary (zeros carry no information in binary).
4. **Diagonal:** zero diagonal is required for the n − 1 result; it removes the self-copying term.
5. **Amount of noise expected at test time:** a memory that must tolerate more mistakes can hold fewer patterns.
6. **Network type:** iterative (recurrent) recall can clean inputs a one-pass net cannot; BAM capacity is roughly min(n, m) pairs.

### 9. Characteristics of storage and noisy recall
1. **Graceful degradation:** each extra stored pattern lowers every recall signal a little (n − P for orthogonal patterns); the memory does not fail suddenly until the signal reaches 0.
2. **Capacity depends on the patterns, not only on n:** three orthogonal patterns in four units all work; three correlated ones do not.
3. **Noise tolerance and capacity trade off:** the signal left over after storing more patterns is the margin that noise can use up.
4. **Missing is cheaper than mistaken:** a 0 removes one vote; a flipped sign removes one vote and adds a wrong one.
5. **Failures are of two kinds:** undecided outputs (net input exactly 0) or **spurious** outputs (a vector that was never stored).

### 10. Advantages and limitations of Hebb-rule associative memories (capacity and noise)

| Advantages | Limitations |
|---|---|
| Recall survives several missing entries (3 of 4 in the example) | Capacity is small: at most n − 1 orthogonal patterns in n units |
| Capacity and noise tolerance can be predicted from dot products | Real patterns are rarely orthogonal, so the practical capacity is lower |
| Degrades gradually as patterns are added | Two or more mistakes in a short vector can destroy recall |
| Testing needs only one matrix product | Wrong recall may be a spurious pattern, which looks valid |

### 11. Applications
- **Choosing codes for a memory:** designers pick nearly orthogonal bipolar codes (for example rows of a Hadamard matrix, like a, b, c, d above) to get the full n − 1 capacity.
- **Checking a stored set before use:** compute all dot products; large overlaps warn that patterns will merge.
- **Robust recognition from damaged inputs:** occluded images (missing pixels) and noisy channels (flipped bits) are exactly the "missing" and "mistaken" cases.

### 12. Comparison: missing vs mistaken data (always include)

| Basis | Missing data | Mistaken data |
|---|---|---|
| Meaning | Value unknown | Value wrong |
| Entered as | 0 | Flipped sign |
| Effect on x·s | −1 per entry | −2 per entry |
| Effect on recall | Weakens the signal | Weakens the signal and adds a wrong vote |
| Tolerance (n = 4, one pattern) | Up to 3 entries | Only 1 entry |

### 13. Conclusion
An associative memory's recall is the signal from the matching pattern plus crosstalk from the others. Orthogonal patterns remove crosstalk, giving the capacity of n − 1 patterns for a zero-diagonal auto-associative net; correlated patterns cut this sharply. When testing with noise, a missing entry costs one unit of signal and a mistaken entry costs two, so a memory tolerates more missing data than mistaken data — in the example, three missing entries are recovered but two mistakes are not.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "What is the storage capacity of an associative memory, and how does it depend on orthogonality? Explain how the network is tested with missing and mistaken data, with an example." [predicted]
(Real related questions: Q8(a) [Pre-University 21-11-2026, Q8(a)] tests missing and mistaken data on S = [1, −1, 1, −1], answered in [[NN-U4-03 Auto-associative Memory Network]] Part C; Q9(b) [Pre-University 21-11-2026, Q9(b)] asks for Hopfield capacity and spurious states, answered in [[NN-U4-07 Hopfield Network Storage Capacity and Spurious States]] Part C.)

*Page plan: Page 1: introduction, definitions, Diagram 1 (signal vs crosstalk), signal-crosstalk equation · Page 2: n − 1 capacity proof, capacity table (orthogonal and correlated) · Page 3: testing with missing and mistaken data, Diagram 2, test table · Page 3½–4: missing vs mistaken table, conclusion.*

### C1. Introduction
An associative memory stores all its patterns superimposed in one weight matrix. This makes it fault tolerant, but each new pattern adds interference to every other one, so only a limited number can be stored. Once stored, the memory is judged by how well it recalls a pattern from an input with **missing** or **mistaken** components.

### C2. Definitions
> [!note] Definitions
> **Storage capacity** is the maximum number of patterns (or pairs) an associative memory can store and still recall correctly. **Missing data:** an unknown component, entered as **0**. **Mistaken data:** a wrong component, entered with its **sign flipped**.

### C3. Diagram 1: signal versus crosstalk
> [!example] ✏️ Draw this
~~~
   x ──► [ W = Σ sᵀ(p) t(p) ] ──► xW = (x·s(k)) t(k)  +  Σ (x·s(p)) t(p)
                                     └─ signal ─┘        └─ crosstalk ─┘
   orthogonal patterns: crosstalk = 0 → perfect recall
   correlated patterns: crosstalk ≠ 0 → may outweigh the signal
~~~

### C4. Why recall works and when it fails
For W = Σₚ sᵀ(p)t(p): **xW = (x·s(k)) t(k) + Σₚ≠ₖ (x·s(p)) t(p)**. For x = s(k) in bipolar form, the signal is n·t(k). If the stored patterns are **orthogonal** (s(k)·s(p) = 0), the crosstalk vanishes. Correlated patterns leak into each other's recall.

### C5. Capacity of the auto-associative net: n − 1 orthogonal patterns
With the diagonal zeroed, **W₀ = Σₚ sᵀ(p)s(p) − P·I**. For mutually orthogonal patterns:
- s(k)Σₚ sᵀ(p)s(p) = (s(k)·s(k)) s(k) = n·s(k)
- s(k)(P·I) = P·s(k)
- ⇒ **s(k)W₀ = (n − P) s(k)**
Recall is correct while P < n, so the capacity is **n − 1** orthogonal patterns.

**Numerical (n = 4):** a = [1 1 1 1], b = [1 −1 1 −1], c = [1 1 −1 −1], d = [1 −1 −1 1] (all pairwise orthogonal).

| Stored | W₀ | Recall | Result |
|---|---|---|---|
| a, b (P = 2) | [ [0 0 2 0], [0 0 0 2], [2 0 0 0], [0 2 0 0] ] | each sW₀ = 2s | ✔ both |
| a, b, c (P = 3) | [ [0 1 1 −1], [1 0 −1 1], [1 −1 0 1], [−1 1 1 0] ] | each sW₀ = 1s | ✔ all three |
| a, b, c, d (P = 4) | all zeros | every sW₀ = 0 | ✘ nothing |

The factor goes 2, 1, 0, exactly n − P: **capacity = 3 = n − 1**.
**Correlated patterns fail earlier:** storing e = [1 1 1 1], f = [1 1 1 −1], g = [1 1 −1 1] (e·f = e·g = 2) gives fW₀ = [3 3 3 1] and gW₀ = [3 3 1 3], both → [1 1 1 1] = e. Three patterns, but two collapse into e.

### C6. Testing with missing and mistaken data
A missing entry gives no vote; a mistaken entry removes a correct vote **and** adds a wrong one. For one stored pattern, xW = (x·s)s with
**x·s = n − (missing) − 2 × (mistakes)**; recall works while this is positive.

**Example:** s = [1 1 1 −1], W = sᵀs (n = 4).

| Test vector | Situation | x·s | xW | Result |
|---|---|---|---|---|
| [1 1 1 −1] | exact | 4 | [4 4 4 −4] | ✔ |
| [0 1 1 −1] | 1 missing | 3 | [3 3 3 −3] | ✔ |
| [−1 1 1 −1] | 1 mistake | 2 | [2 2 2 −2] | ✔ |
| [0 0 1 −1] | 2 missing | 2 | [2 2 2 −2] | ✔ |
| [−1 −1 1 −1] | 2 mistakes | 0 | [0 0 0 0] | ✘ undecided |
| [0 0 0 −1] | 3 missing | 1 | [1 1 1 −1] | ✔ |

One product: for [−1 1 1 −1], y_in₁ = (−1)(1) + (1)(1) + (1)(1) + (−1)(−1) = 2.

> [!example] ✏️ Draw this (Diagram 2: margin left after damage, n = 4)
~~~
   x·s  4 ████████  exact
        3 ██████    1 missing
        2 ████      1 mistake  = 2 missing
        1 ██        3 missing
        0           2 mistakes → recall fails
~~~

### C7. Factors affecting capacity
Orthogonality of the stored patterns; number of units n; bipolar rather than binary coding; zero diagonal; the noise expected at test time; and the network type (BAM holds roughly min(n, m) pairs).

| Basis | Missing data | Mistaken data |
|---|---|---|
| Entered as | 0 | Flipped sign |
| Effect on x·s | −1 per entry | −2 per entry |
| Tolerance (n = 4, one pattern) | Up to 3 entries | Only 1 entry |

### C8. Conclusion
The auto-associative net stores at most n − 1 orthogonal patterns, and correlated patterns fail much sooner because of crosstalk. In testing, x·s = n − missing − 2 × mistakes, so a mistake costs twice as much as a missing value.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker (about 200–250 words, one page): **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) What is the storage capacity of an associative memory?
**Definition.** The **storage capacity** of an associative memory is the maximum number of patterns (or pattern pairs) it can store in its weight matrix and still recall each one correctly.

**Explanation.** All patterns share one matrix W = Σ sᵀt, so recalling one pattern also brings in a crosstalk term from every other stored pattern. While the stored inputs are orthogonal the crosstalk is zero; as more (or more similar) patterns are added, the crosstalk grows until it outweighs the signal and recall fails. For an auto-associative net with zero diagonal, s(k)W₀ = (n − P)s(k) for orthogonal patterns, so at most **n − 1** can be stored.

| Memory | Capacity |
|---|---|
| Auto-associative (zero diagonal), orthogonal patterns | n − 1 |
| Hopfield net, random patterns | about 0.138 n |
| BAM | about min(n, m) pairs |

**Key points.**
- Capacity grows with the number of units n.
- Orthogonal patterns give maximum capacity; correlated ones reduce it.
- Bipolar coding stores more reliably than binary.
- Tolerating more noise at test time means storing fewer patterns.

**Example.** n = 4 with orthogonal a, b, c: each is recalled (sW₀ = s). Adding the fourth orthogonal vector d makes W₀ all zeros, and nothing is recalled: capacity 3.

**Conclusion.** Capacity is limited by crosstalk; orthogonal patterns reach n − 1.

### (b) What is crosstalk?
**Definition.** **Crosstalk** is the interference from other stored patterns when one pattern is recalled from an associative memory: the extra terms in the net input that come from patterns other than the correct one.

**Explanation.** With W = Σₚ sᵀ(p)t(p), a test vector x gives **xW = (x·s(k))t(k) + Σₚ≠ₖ (x·s(p))t(p)**. The first term is the **signal**, the second the **crosstalk**. Each crosstalk term is weighted by how much x overlaps the other stored inputs. Orthogonal inputs give zero crosstalk; overlapping inputs give crosstalk that can flip the sign of some outputs.

~~~
   xW = signal (correct target × n) + crosstalk (other targets × overlap)
          ▲ wanted                        ▲ unwanted; 0 if orthogonal
~~~

| Stored inputs | Crosstalk | Effect |
|---|---|---|
| Orthogonal | 0 | Perfect recall |
| Correlated (e·f = 2) | Large | f is recalled as e |

**Key points.**
- Main cause of limited capacity.
- Reduced by orthogonal or near-orthogonal coding.
- Removed exactly by the pseudo-inverse learning rule (at extra cost).

**Example.** Storing e = [1 1 1 1], f = [1 1 1 −1], g = [1 1 −1 1] (zero diagonal): fW₀ = [3 3 3 1] → [1 1 1 1] = e, so f is lost to crosstalk.

In the same memory g is also recalled as e (gW₀ = [3 3 1 3] → [1 1 1 1]), while e itself is recalled correctly: the most "central" pattern swallows its neighbours.

**Conclusion.** Crosstalk is what one stored pattern does to another's recall.

### (c) Why does a mistaken entry hurt recall more than a missing one?
**Definition.** A **missing** entry is an unknown component, entered as 0; a **mistaken** entry is a wrong component, entered with its sign flipped.

**Explanation.** Each output's net input is a vote by all input components. A missing component simply does not vote, so the margin drops by 1. A mistaken component does two things: it removes a correct vote **and** casts a wrong one, so the margin drops by 2. For one stored pattern, **x·s = n − (missing) − 2 × (mistakes)**, and recall works only while this is positive.

| Input (s = [1 1 1 −1]) | x·s | Recall |
|---|---|---|
| exact | 4 | ✔ |
| 1 missing | 3 | ✔ |
| 1 mistake | 2 | ✔ |
| 3 missing | 1 | ✔ |
| 2 mistakes | 0 | ✘ |

**Key points.**
- One mistake costs as much as two missing entries.
- With n = 4, up to 3 missing entries are tolerated but only 1 mistake.
- Bipolar coding is needed for "missing = 0" to mean "no information".

**Example.** [0 0 0 −1] (3 missing) gives xW = [1 1 1 −1] → recalled; [−1 −1 1 −1] (2 mistakes) gives [0 0 0 0] → undecided.

With several stored patterns the same rule holds per vote, so the tolerance falls further as crosstalk eats into the margin.

**Conclusion.** A wrong value misleads; a missing value only stays silent.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Signal + crosstalk, the n − 1 derivation, the capacity tables and the missing/mistaken table fill 7–8 pages (with the added diagrams and tables).

## Check your understanding
1. Using x·s = n − missing − 2·mistakes, how many mistakes could a single stored pattern of length 10 survive?
   *Hint:* Find the largest number that keeps x·s positive.
2. Why does storing the fourth orthogonal vector of length 4 wipe out all memories rather than just failing for the new one?
   *Hint:* Add the four outer products and look at the result.
3. Why can two patterns with a small number of differing entries never both be stored reliably?
   *Hint:* Their dot product is close to n.

> [!tip] Remember (last-minute)
> - Recall = **signal (x·s(k)) t(k) + crosstalk Σ(x·s(p)) t(p)**; orthogonal ⇒ no crosstalk.
> - Capacity (auto, Hebb, zero diagonal): **n − 1 orthogonal** patterns; s W₀ = (n − P)s.
> - Missing → 0 (costs 1); mistaken → flipped (costs 2). x·s = n − missing − 2·mistakes.
> - s = [1 1 1 −1]: exact, 1 missing, 1 mistake, 2 missing ✔; **2 mistakes → [0 0 0 0] ✘**; 3 missing ✔.

---
Previous: [[NN-U4-04 Hetero-associative Memory Network]] · Next: [[NN-U4-06 Bidirectional Associative Memory]] · [[NN-U4 - Quick Revision]]
