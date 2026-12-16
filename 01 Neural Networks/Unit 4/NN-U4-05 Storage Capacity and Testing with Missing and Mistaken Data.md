---
type: "topic"
subject: "Neural Networks"
unit: 4
syllabus_topics:
  - "Storage capacity"
  - "Testing of associative memory for missing and mistaken data"
priority: "P2 — asked in one GU paper"
past_paper_count: 2
prof_notes: "Unit IV p. 10 (BAM capacity limit only)"
layout: "understand → long answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 4 · Topic 5: Storage Capacity and Testing with Missing and Mistaken Data

> [!warning] P2. Asked in two papers
> **T-11771 (2025):** Q9(a) testing for missing and mistaken data with examples [7] · Q8(b) "discuss the storage capacity of associative memory networks" [part of 7]. **Pre-University:** Q8(a) S = [1, −1, 1, −1] tested with missing and mistaken data [7] · Q9(b) storage capacity of Hopfield and associative memories [7].
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U4 - Quick Revision]]

> [!info] Source
> The professor's notes give only the BAM limit, "stored associations should not exceed the number of neurons in the smaller layer" (Unit IV p. 10). Everything else here is **asked in the papers, not in the professor's notes**, and kept compact.

**Builds on:** [[NN-U4-03 Auto-associative Memory Network]] and [[NN-U4-04 Hetero-associative Memory Network]] (the nets being tested), [[NN-U4-02 Hebb Rule and Outer Product Training]] (W = Σ sᵀt).

---

## Part 1 · Understand it first

### Two questions about any memory
1. **How much can it hold?** (storage capacity)
2. **How damaged can the cue be and still work?** (testing with missing and mistaken data)

Both have the same answer, hidden in one line of algebra.

### The one line: recall = signal + crosstalk
With W = Σₚ sᵀ(p)t(p) and a test vector x:

**xW = (x·s(k)) t(k)  +  Σ_{p≠k} (x·s(p)) t(p)**
  (signal from the right pattern)  (crosstalk from all the others)

- **Signal:** how much x still looks like the stored s(k). An undamaged bipolar x of length n gives x·s(k) = n.
- **Crosstalk:** interference from the other stored patterns. If they are **orthogonal** to x it is zero; if they are similar, it is large.

Recall succeeds while the signal beats the crosstalk.

### Damage lowers the signal: a missing entry costs 1, a mistake costs 2
- **Missing** entry → entered as **0**: that position stops voting (−1 from the signal).
- **Mistaken** entry → **sign flipped**: it stops voting for the right answer *and* votes for the wrong one (−2).

So for one stored pattern: **x·s = n − (missing) − 2 × (mistaken)**, and recall works while this stays > 0.

![[u4-05-signal-left.svg|620]]

### More patterns add crosstalk: capacity
Every extra stored pattern adds a crosstalk term. For an auto net with the diagonal set to zero and mutually orthogonal patterns, recalling a stored s gives exactly **(n − P)·s**. Recall works while n − P > 0, so at most **P = n − 1** patterns fit.

![[u4-05-capacity.svg|460]]

> [!tip] In terms you already know
> Crosstalk is interference between stored items, like hash collisions in a fuzzy lookup. Orthogonal keys don't collide; similar keys do. "Missing = 0, mistaken = flipped" is masking vs label noise: masking just removes evidence, a flip adds wrong evidence.

---

## Part 2 · The long answer

> [!question] T-11771 Q9(a) + the storage-capacity part of Q8(b), written in full
> Explain the testing of associative memory networks for missing and mistaken data with suitable examples, and discuss the storage capacity of associative memories.

*Page plan (about 4–5 pages, 4 diagrams):* p1 §1–3 · p2 §4–5 · p3 §6 · p4 §7–8 · p5 §9–10.

### 1. Introduction
An associative memory recalls a stored pattern from a key that may be incomplete or noisy. Two questions measure how good it is: how many patterns it can store and still recall (storage capacity), and how much damage in the key it can tolerate (testing with missing and mistaken data).

### 2. Definitions (asked in paper)
> [!note] Definitions
> - **Storage capacity:** the maximum number of patterns (or pattern pairs) an associative memory can store and still recall correctly.
> - **Missing data:** a component whose value is unknown; entered as **0** in a bipolar vector.
> - **Mistaken data:** a component whose value is wrong; its **sign is flipped** (+1 ↔ −1).
> - **Crosstalk:** the part of the recall signal that comes from stored patterns other than the one being recalled.

### 3. Why recall works: signal + crosstalk ✏️ Diagram 1
**xW = (x·s(k)) t(k) + Σ_{p≠k} (x·s(p)) t(p)**
- If x = s(k) (bipolar, n components), the signal is **n·t(k)**.
- If the stored inputs are **orthogonal** (s(k)·s(p) = 0 for p ≠ k), the crosstalk is **zero**: perfect recall.
- If they are **correlated**, crosstalk grows with every pattern added and eventually swamps the signal.

Draw: test x → xW = SIGNAL + CROSSTALK; few orthogonal patterns → crosstalk ≈ 0 → correct; many/similar patterns → crosstalk large → wrong or spurious recall.

### 4. Testing algorithm (auto net, Hebb weights)
- **Step 0:** Weights from the Hebb / outer-product rule: W = Σ sᵀ(p)s(p).
- **Step 1:** For each test vector, do Steps 2–4.
- **Step 2:** Set the input activations to the test vector (0 for a missing entry, flipped sign for a mistaken one).
- **Step 3:** y_inj = Σᵢ xᵢwᵢⱼ.
- **Step 4:** yⱼ = +1 if y_inj > 0, −1 if y_inj ≤ 0 (professor's auto activation); compare y with the stored pattern.

For one stored pattern, xW = (x·s)s, so the output equals s exactly when **x·s > 0**, with **x·s = n − missing − 2 × mistaken**.

### 5. Worked example (data of PU Q8(a)) ✏️ Diagram 2
Store **S = [1, −1, 1, −1]**; W = Sᵀ S (diagonal kept, as in the paper's outer-product rule):

| W | col 1 | col 2 | col 3 | col 4 |
|---|---|---|---|---|
| row 1 | 1 | −1 | 1 | −1 |
| row 2 | −1 | 1 | −1 | 1 |
| row 3 | 1 | −1 | 1 | −1 |
| row 4 | −1 | 1 | −1 | 1 |

| Test vector x | Situation | x·S | y_in = xW | y | Result |
|---|---|---|---|---|---|
| [1, −1, 1, −1] | exact | 4 | [4, −4, 4, −4] | [1, −1, 1, −1] | ✔ recognised |
| **[1, 0, 1, −1]** | **1 missing (paper)** | 3 | **[3, −3, 3, −3]** | [1, −1, 1, −1] | ✔ |
| **[−1, −1, 1, −1]** | **1 mistake (paper)** | 2 | **[2, −2, 2, −2]** | [1, −1, 1, −1] | ✔ |
| [0, 0, 1, −1] | 2 missing | 2 | [2, −2, 2, −2] | [1, −1, 1, −1] | ✔ |
| [0, 0, 0, −1] | 3 missing | 1 | [1, −1, 1, −1] | [1, −1, 1, −1] | ✔ |
| [−1, 1, 1, −1] | 2 mistakes | 0 | [0, 0, 0, 0] | [−1, −1, −1, −1] | ✘ not recognised |

**Working (missing):** y_in1 = 1(1) + 0(−1) + 1(1) + (−1)(−1) = 3; y_in2 = 1(−1) + 0(1) + 1(−1) + (−1)(1) = −3. (All rows recomputed in Python.) Draw the "signal left" bar chart from Part 1.

**Heteroassociative example** ([[NN-U4-04 Hetero-associative Memory Network]] §6): with A1 = [1, −1, 1] stored with B1, the missing input [0, −1, 1] gives [4, −4] and the mistaken input [−1, −1, 1] gives [2, −2]; both recall B1.

### 6. Missing vs mistaken

| Basis | Missing data | Mistaken data |
|---|---|---|
| Meaning | Value unknown | Value wrong |
| Entered as | 0 | Flipped sign |
| Effect on x·s | −1 per entry | −2 per entry |
| Tolerated (n = 4, one pattern) | Up to 3 entries | Only 1 entry |
| Analogy | Occluded pixel | Flipped bit / noise |

### 7. Storage capacity values ✏️ Diagram 3

| Memory | Capacity (what to write) | Source |
|---|---|---|
| Autoassociative, n bipolar units, Hebb rule, **zero diagonal** | Up to **n − 1 mutually orthogonal** vectors | Textbook (Fausett / Sivanandam) |
| Heteroassociative (n inputs) | Up to **n** pairs if the inputs s(p) are **mutually orthogonal** | Textbook |
| BAM | Stored associations **should not exceed the number of neurons in the smaller layer**, ≤ min(n, m) | **Professor, p. 10** |
| Correlated (non-orthogonal) patterns | Much lower: crosstalk makes patterns merge | Textbook |

(PU Q9(b) also asked Hopfield's limit, about **0.15 n** patterns; Hopfield nets are outside the GU syllabus: [[NN-U4-07 Hopfield Network Storage Capacity and Spurious States]].)

### 8. Why n − 1 for the auto net (short proof)
With zero diagonal, W₀ = Σₚ sᵀ(p)s(p) − P·I. For mutually orthogonal bipolar patterns, recalling s(k) gives **s(k)W₀ = (s(k)·s(k)) s(k) − P s(k) = (n − P) s(k)**. Recall is correct while n − P > 0, i.e. **P ≤ n − 1**; at P = n, W₀ is all zeros.

Check with n = 4 orthogonal vectors a = [1 1 1 1], b = [1 −1 1 −1], c = [1 1 −1 −1], d = [1 −1 −1 1]:

| Stored | Recall of each stored vector | Result |
|---|---|---|
| a (P = 1) | sW₀ = 3s | ✔ |
| a, b (P = 2) | sW₀ = 2s | ✔ |
| a, b, c (P = 3 = n − 1) | sW₀ = 1·s | ✔ capacity reached |
| a, b, c, d (P = 4 = n) | sW₀ = [0 0 0 0] | ✘ nothing recalled |

Draw the capacity bar chart from Part 1.

### 9. Factors affecting storage capacity
1. **Orthogonality** of the stored inputs (orthogonal → no crosstalk → maximum capacity).
2. **Number of units n** (capacity grows with n).
3. **Coding:** bipolar stores more reliably than binary (professor p12: bipolar vectors improve performance).
4. **Diagonal set to zero** (needed for the n − 1 result; professor p5: improves generalisation).
5. **Noise expected at test time:** more tolerance needed → fewer patterns.

### 10. Conclusion
Recall from an associative memory is signal plus crosstalk. Missing entries (0) cost one unit of signal and mistaken entries (flipped) cost two, so the net tolerates missing data better than mistaken data: in the 4-component example three missing entries are recovered but two mistakes are not. Each extra stored pattern adds crosstalk, which limits capacity: n − 1 orthogonal patterns for a zero-diagonal auto net, n orthogonal pairs for a hetero net, and for a BAM no more than the number of neurons in its smaller layer (professor).

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · T-11771 Q9(a): testing for missing and mistaken data with examples
§1, §2 (missing and mistaken), §4, the "x·s = n − missing − 2 × mistaken" line, §5 (W, the paper's two tests + the two-mistake failure, bar chart), the hetero example line, §6 table, §10.

### Storage-capacity block of T-11771 Q8(b) (≈½ page, after the hetero answer)
Define storage capacity (§2); write xW = signal + crosstalk (§3); the §7 table rows for auto, hetero and BAM (professor); one line: correlated patterns and binary coding reduce capacity.

### 7 marks · PU Q8(a): store S = [1, −1, 1, −1]; test missing and mistaken data
Auto-net definition and diagram from [[NN-U4-03 Auto-associative Memory Network]], then §4 and §5 here with full substitution for the missing and mistaken vectors.

### 7 marks · PU Q9(b): storage capacity of associative (and Hopfield) memories
§2, §3 with the diagram, §7 table, §8 proof with the n = 4 table, §9; Hopfield's 0.15 n and spurious states from the Extras note [[NN-U4-07 Hopfield Network Storage Capacity and Spurious States]].

### 2 marks · Likely: What is the storage capacity of an associative memory?
**Storage capacity** is the maximum number of patterns (or pairs) an associative memory can store and still recall correctly. Recall = signal + crosstalk from the other stored patterns, so capacity depends on how **orthogonal** the patterns are. A Hebb-rule auto net with n bipolar units and zero diagonal stores up to **n − 1 mutually orthogonal** vectors; a BAM can store no more associations than the **number of neurons in its smaller layer** (professor). Correlated patterns reduce capacity sharply.

### 2 marks · Likely: Distinguish missing and mistaken data
Missing data = an unknown component, entered as **0**; mistaken data = a wrong component, **sign flipped**. For one stored pattern, x·s = n − missing − 2 × mistaken, so a mistake hurts twice as much. Example: S = [1, −1, 1, −1]: missing [1, 0, 1, −1] → y_in [3, −3, 3, −3]; mistaken [−1, −1, 1, −1] → [2, −2, 2, −2]; both recall S.

> [!tip] Remember
> - xW = **signal + crosstalk**; orthogonal patterns → zero crosstalk.
> - Missing → **0** (−1 signal); mistaken → **flipped** (−2 signal); **x·s = n − missing − 2 × mistaken**, recall while > 0.
> - S = [1, −1, 1, −1]: missing → [3, −3, 3, −3], mistaken → [2, −2, 2, −2], both recall S; 2 mistakes → 0 → fail.
> - Capacity: auto (zero diagonal) **n − 1 orthogonal**; hetero ≤ n orthogonal inputs; **BAM ≤ smaller layer (professor)**.

---
Previous: [[NN-U4-04 Hetero-associative Memory Network]] · Next: [[NN-U4-06 Bidirectional Associative Memory]] · [[NN-U4 - Quick Revision]] · [[NN - Home]]
