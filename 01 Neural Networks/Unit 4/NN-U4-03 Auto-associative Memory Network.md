---
type: "topic"
subject: "Neural Networks"
unit: 4
syllabus_topics:
  - "Associative Memory Networks: Auto associative and Hetero associative memory and their architecture"
  - "Training (insertion) and testing (Retrieval) algorithm using Hebb rule and Outer Product rule"
priority: "P1 — asked in both GU papers"
past_paper_count: 3
prof_notes: "Unit IV pp. 5–7"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 4 · Topic 3: Autoassociative Memory Network

> [!danger] ⭐ P1. Asked in all three papers
> **T-11771 (2025):** Q8(a) architecture, training (insertion) and testing (retrieval) with the Hebb rule [7] · Q1(g) define + one application [2]. **T-11680 Q9(b) [7]:** mathematical model of an auto-associative network. **Pre-University:** Q8(a) W for S = [1, −1, 1, −1], test missing and mistaken data [7] · Q1(f) auto vs hetero [2].
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U4 - Quick Revision]]

**Builds on:** [[NN-U4-01 Associative Memory and Its Types]] (what an associative memory is) and [[NN-U4-02 Hebb Rule and Outer Product Training]] (how W is built). **Continues in:** [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]] (testing S with missing and mistaken data; capacity).

---

## Part 1 · Understand it first

### The problem
You have stored some clean patterns (say, letters on a grid). Later you get a **smudged or half-missing** copy. You want the clean one back. An autoassociative net does this: it is trained to map every pattern **to itself** (s : s), so on recall it "pulls" a nearby input onto the stored pattern.

### How it works in two lines
- **Store:** W = Σₚ sᵀ(p) s(p) (the outer-product / Hebb rule with t = s). W is n × n and **symmetric**; entry wᵢⱼ = Σ sᵢsⱼ says "units i and j usually agree (+) or disagree (−)".
- **Recall:** y = f(xW). Each output unit j collects **votes** from every input unit: "you should be the same sign as me" (or opposite) weighted by wᵢⱼ. The majority wins.

### The key equation (why noise is tolerated)
Because W = Σ sᵀs, the net input is **xW = Σₚ (x·s(p)) s(p)**: each stored pattern comes back **scaled by its overlap with the input**. With one stored pattern, xW = (x·s)·s, so the output is s whenever **x·s > 0**: whenever the input agrees with s in more places than it disagrees. Each missing value (0) costs 1 vote; each mistaken value costs 2.

![[u4-03-recall.svg|720]]

*(Real computation for s = [1, 1, 1, −1].)*

> [!tip] In terms you already know
> It is **pattern completion / denoising** with a one-shot, closed-form weight matrix: a tiny ancestor of Hopfield networks and of the denoising-autoencoder idea, but with no training loop. Setting the **diagonal to zero** stops each unit from simply voting for its own current value, so the answer comes from the *other* units, which is what makes it correct noise. That matters most when the net is run iteratively.

### Limit
Store too many patterns, or similar ones, and the other patterns' terms (crosstalk) outvote the right one ([[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]]).

---

## Part 2 · The 14-mark answer

> [!question] Typical long form (T-11771 Q8(a) auto part + T-11680 Q9(b), expanded)
> Explain the autoassociative memory network: theory, architecture, training (insertion) and testing (retrieval) algorithms using the Hebb rule, and its mathematical model, with an example.

*Page plan (about 6 pages, 5 diagrams):* p1 §1–3 · p2 §4 · p3 §5–6 · p4 §7 · p5 §8 · p6 §9–11.

### 1. Introduction
An autoassociative memory stores each pattern with **itself**. Its job is pattern completion and noise removal: given a missing or corrupted version of a stored pattern, it returns the clean pattern. It is a single-layer net trained in one pass by the Hebb or outer products rule.

### 2. Theory and definition (professor, p. 5)
> [!note] Definition
> In an **autoassociative neural net**, the **training input and the target output vectors are the same**. The determination of weights of the association net is called **storing of vectors**.

- This type of memory net needs **suppression of the output noise** at the memory output.
- Stored vectors can be **retrieved from distorted (noisy) input** if the input is **sufficiently similar** to them. The net's performance is its **ability to reproduce a stored pattern from a noisy input**.
- The **weights on the diagonal can be set to zero**: an **autoassociative net with no self-connection**. It **improves the net's ability to generalise** (or increases biological plausibility), and is more suited to **iterative nets** and when the **delta rule** is used.

### 3. Architecture (Fig. 4-3) ✏️ Diagram 1

![[u4-03-auto-arch.svg|560]]

- **Input layer: n units; output layer: n units** (the same number), connected through **weighted interconnections** wᵢⱼ; every Xᵢ is joined to every Yⱼ.
- Training input and target output vectors are the same; the input and output vectors are **perfectly correlated component by component**.
- One layer of weights; W is n × n.

### 4. Training flowchart (Fig. 4-4) ✏️ Diagram 2

```mermaid
flowchart TD
    A(["Start"]) --> B["Initialize the weights to zero: wᵢⱼ = 0"]
    B --> C["For i = 1 to n ; for j = 1 to n (nested loops)"]
    C --> D{"For each vector"}
    D -- "Yes" --> E["Activate input units: xᵢ = sᵢ"]
    E --> F["Activate output units: yⱼ = sⱼ"]
    F --> G["Weight adjustment:<br/>wᵢⱼ(new) = wᵢⱼ(old) + xᵢ yⱼ"]
    G --> D
    D -- "No" --> H["Continue (close j loop, then i loop)"]
    H --> I(["Stop"])
```

(The professor's figure draws the i and j loops as hexagons with "Continue" boxes closing them; the inner part is the same as the Hebb flowchart of [[NN-U4-02 Hebb Rule and Outer Product Training]].)

### 5. Training (insertion) algorithm (professor, p. 7)
Similar to the Hebb rule, but with **the same number of output units as input units**.
- **Step 0:** Initialise all weights to zero: **wᵢⱼ = 0** (i = 1 to n, j = 1 to n).
- **Step 1:** For each vector to be stored, perform Steps 2–4.
- **Step 2:** Activate each input unit: **xᵢ = sᵢ** (i = 1 to n).
- **Step 3:** Activate each output unit: **yⱼ = sⱼ** (j = 1 to n).
- **Step 4:** Adjust the weights: **wᵢⱼ(new) = wᵢⱼ(old) + xᵢyⱼ**.

> [!important] Autoassociative weight matrix
> **W = Σₚ₌₁ᴾ sᵀ(p) s(p)** (n × n, symmetric). Zero-diagonal ("no self-connection") version: **W₀ = W − P·I** for bipolar patterns.

### 6. Testing (retrieval) algorithm (professor, p. 7)
The net decides whether an input vector is **"known"** or **"unknown"**: it **recognises a known vector** if it produces, on the output units, a pattern of activation **the same as one of the vectors stored** in it.
- **Step 0:** Set the weights obtained by Hebb's rule or outer products.
- **Step 1:** For each testing input vector, perform Steps 2–4.
- **Step 2:** Set the activations of the input units equal to the input vector.
- **Step 3:** Net input to each output unit, j = 1 to n: **y_inⱼ = Σᵢ₌₁ⁿ xᵢwᵢⱼ**.
- **Step 4:** Apply the activation: **yⱼ = f(y_inⱼ) = +1 if y_inⱼ > 0; −1 if y_inⱼ ≤ 0**.

**Applications (professor):** speech processing, image processing, pattern classification, etc.

### 7. Mathematical model (asked in T-11680 Q9(b)) ✏️ Diagram 3
1. **Storage:** element form **wᵢⱼ = Σₚ sᵢ(p)sⱼ(p)**; matrix form **W = Σₚ sᵀ(p)s(p)**.
2. **Properties of W:** **symmetric** (wᵢⱼ = wⱼᵢ, because sᵢsⱼ = sⱼsᵢ); **diagonal** wᵢᵢ = Σₚ sᵢ(p)² = **P** for bipolar patterns; zero-diagonal version W₀ = W − P·I.
3. **Net input:** **y_inⱼ = Σᵢ xᵢwᵢⱼ**, i.e. **y_in = xW**.
4. **Activation:** yⱼ = +1 if y_inⱼ > 0, −1 otherwise (in iterative nets, keep the previous value when y_inⱼ = 0).
5. **Recall analysis (asked in paper, not in professor's notes):** substituting (1) into (3), **xW = Σₚ (x · s(p)) s(p)**: each stored pattern returns scaled by its overlap with the input. For one stored pattern xW = (x·s)s, so recall succeeds whenever **x·s > 0**. With n components, a mistakes and b missing values, x·s = n − 2a − b.
6. **Stability test:** a stored pattern s(k) is recalled exactly if f(s(k)W) = s(k). Since s(k)W = n·s(k) + Σ_{p≠k}(s(k)·s(p))s(p) = **signal + crosstalk**, recall is exact when the stored patterns are **orthogonal**.
7. **Iterative form:** x(t + 1) = f(x(t)W₀), repeated until x(t + 1) = x(t).

Draw the model as a block: stored s(1) … s(P) → W = Σ sᵀs (W₀ = W − P·I) → test x → y_in = xW → y = sign(y_in) → stable? (no: x = y, repeat) → recalled pattern.

### 8. Worked examples ✏️ Diagrams 4–5
**(a) PU Q8(a) pattern: store S = [1, −1, 1, −1].** W = SᵀS, wᵢⱼ = sᵢsⱼ:

| W | j=1 | j=2 | j=3 | j=4 |
|---|---|---|---|---|
| i=1 | 1 | −1 | 1 | −1 |
| i=2 | −1 | 1 | −1 | 1 |
| i=3 | 1 | −1 | 1 | −1 |
| i=4 | −1 | 1 | −1 | 1 |

Symmetric, diagonal = P = 1 (zero-diagonal version: subtract I).

![[u4-03-weights.svg|600]]

Test with the stored vector: y_in = S·W = **[4, −4, 4, −4]** → **[1, −1, 1, −1] = S** ✔, a "known" vector (each y_inⱼ = (S·S)sⱼ = 4sⱼ). With the zero-diagonal W₀: S·W₀ = [3, −3, 3, −3] → S ✔. The missing [1, 0, 1, −1] and mistaken [−1, −1, 1, −1] tests are worked in [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]].

**(b) T-11680 Q9(b) pattern: store s = [1, 1, 1, −1]** and test the model's prediction xW = (x·s)s.

| Case | Test x | x·s | y_in = xW | y | Result |
|---|---|---|---|---|---|
| Stored | [1 1 1 −1] | 4 | [4 4 4 −4] | [1 1 1 −1] | ✔ |
| 1 missing | [0 1 1 −1] | 3 | [3 3 3 −3] | [1 1 1 −1] | ✔ |
| 1 mistake | [−1 1 1 −1] | 2 | [2 2 2 −2] | [1 1 1 −1] | ✔ |
| 2 mistakes | [−1 −1 1 −1] | 0 | [0 0 0 0] | undecided | ✘ |

One product written out (mistake case, unit 1): y_in₁ = (−1)(1) + (1)(1) + (1)(1) + (−1)(−1) = 2. Draw the recall figure from Part 1.

**(c) Two stored patterns (crosstalk):** adding s(2) = [1 −1 1 1] (orthogonal to s(1): dot product 0) gives W = [ [2, 0, 2, 0], [0, 2, 0, −2], [2, 0, 2, 0], [0, −2, 0, 2] ]. Both patterns are recalled exactly ([4 4 4 −4] and [4 −4 4 4]), and one missing value still works ([0 1 1 −1] → [2 4 2 −4] → s(1)). But one mistake ([−1 1 1 −1] → [0 4 0 −4]) leaves units 1 and 3 undecided: with two patterns in only four units, the memory tolerates less noise (capacity limit).

### 9. Characteristics
1. Input = target; n → n units; one layer of weights; W symmetric.
2. One-shot storage; recall by one matrix product (or a few, if iterated).
3. Recalls from noisy or incomplete inputs that are sufficiently similar to a stored pattern.
4. Diagonal may be set to zero (no self-connection) for better generalisation.
5. Bipolar data preferred; capacity limited by crosstalk.

### 10. Advantages, limitations and comparison

| Advantages | Limitations |
|---|---|
| Fills in missing values and corrects mistakes | Few patterns per n units (capacity limit) |
| One-pass storage, one product to recall | Non-orthogonal patterns cause crosstalk |
| Behaviour predicted exactly by xW = Σ (x·s(p))s(p) | The negative −s is also stable (spurious state) |

| Basis | Autoassociative | Heteroassociative |
|---|---|---|
| Storage | W = Σ sᵀs | W = Σ sᵀt |
| Shape | n × n, symmetric, diagonal = P | n × m |
| Recall | xW = Σ (x·s(p)) s(p) | xW = Σ (x·s(p)) t(p) |
| Activation (testing) | +1 if > 0, −1 if ≤ 0 | 1 / 0 / −1 |
| Can iterate? | Yes (zero diagonal) | Not directly (BAM needed) |

### 11. Conclusion
The autoassociative net stores patterns with themselves: W = Σ sᵀ(p)s(p) by the Hebb rule (wᵢⱼ += xᵢyⱼ with x = y = s), with the diagonal optionally set to zero. It recalls by y_inⱼ = Σ xᵢwᵢⱼ and yⱼ = +1 if y_inⱼ > 0, else −1, recognising a "known" vector. Since xW = Σ (x·s(p)) s(p), a stored pattern is recovered whenever its overlap with the input outweighs the crosstalk: for s = [1 1 1 −1] the net recovers from one missing value or one mistake.

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · T-11771 Q8(a): associative memory + auto-associative architecture, training and testing (Hebb rule)
Associative-memory block first ([[NN-U4-01 Associative Memory and Its Types]] Part 3), then here (≈2 pages): §2, §3 diagram, §5 (Steps 0–4 + boxed W), §4 flowchart (compact), §6 (Steps 0–4 + applications), §8(a) stored-vector check, §11.

### 7 marks · T-11680 Q9(b): mathematical model of an auto-associative network
§2 (definition), §3 diagram, **§7 in full** (equations 1–7 + block diagram), §8(b) table, §8(c) in two lines, §11.

### 7 marks · PU Q8(a): W for S = [1, −1, 1, −1]; test missing and mistaken data
§2, §3 diagram, §5–§6 (briefly), **§8(a)** (W table + stored check), then the missing and mistaken tests from [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]] Part 2.

### 2 marks · T-11771 Q1(g): Define auto-associative memory and give one application
An **autoassociative memory** is a single-layer associative net in which the **training input and target output vectors are the same** (s : s). Its weights W = Σ sᵀ(p)s(p) (Hebb / outer products rule, diagonal optionally 0) store the patterns; at recall y_inⱼ = Σ xᵢwᵢⱼ and yⱼ = +1 if y_inⱼ > 0, else −1. It **reproduces a stored pattern from a noisy or incomplete input** that is sufficiently similar. **Application:** image processing, e.g. recovering a stored character from a noisy or partly missing copy (also speech processing, pattern classification). *Draw: noisy pattern → [W = Σ sᵀs] → clean stored pattern.*

(PU Q1(f), auto vs hetero, is answered once in [[NN-U4-01 Associative Memory and Its Types]] Part 3.)

> [!tip] Remember
> - Auto: **input = target**; finding W = "storing of vectors"; recall from a noisy input; n input and n output units, fully connected.
> - Training: w = 0 → xᵢ = sᵢ → yⱼ = sⱼ → wᵢⱼ += xᵢyⱼ; **W = Σ sᵀ(p)s(p)**, symmetric, diagonal = P (or set to 0: no self-connection).
> - Testing: y_inⱼ = Σ xᵢwᵢⱼ; **+1 if > 0, −1 if ≤ 0**; "known" if the output equals a stored vector. Uses: speech, image processing, pattern classification.
> - Model: **xW = Σ (x·s(p)) s(p)**; one pattern: recall if x·s > 0 (missing −1 vote, mistake −2).
> - S = [1, −1, 1, −1] → S·W = [4, −4, 4, −4]; s = [1 1 1 −1]: 1 missing / 1 mistake recalled, 2 mistakes fail.

---
Previous: [[NN-U4-02 Hebb Rule and Outer Product Training]] · Next: [[NN-U4-04 Hetero-associative Memory Network]] · [[NN-U4 - Quick Revision]] · [[NN - Home]]
