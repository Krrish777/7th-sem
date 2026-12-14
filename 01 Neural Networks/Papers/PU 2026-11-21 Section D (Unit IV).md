---
type: "paper-solution"
subject: "Neural Networks"
paper_date: 2026-11-21
section: "D (Unit IV)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
  - "past-paper"
---

# PU 2026-11-21 · Section D (Unit IV): Associative memory, BAM and storage capacity

[[NN Pre-University 2026-11-21 Solutions]] · [[NN - Home]]

> [!info] How to use this section
> - **Choice:** attempt **either Q8 or Q9** (14 marks; each part 7 marks). Q8 is two short numericals and is the safer choice; Q9 is a proof plus theory.
> - Question wording is exact, copied from the paper photo. Every number below was computed and checked in Python.
> - Activation used throughout (bipolar step): output +1 if net input > 0, −1 if < 0; 0 means undecided (in BAM: keep the previous value).
> - Length guide: each 7-mark part ≈ 3-3.5 pages.

---

## Q8(a) Auto-associative memory: store S = [1, −1, 1, −1], test missing and mistaken data (7 marks)

> [!question] Q8(a) · 7 marks · CO6 (exact wording from the paper)
> Explain Auto-Associative Memory Networks. Construct the weight matrix W for storing the bipolar pattern S = [1, −1, 1, −1] using the Outer Product Rule. Test the network's error-correction and recall capability with: (i) Missing data: S_test = [1, 0, 1, −1], (ii) Mistaken/corrupted data: S_test = [−1, −1, 1, −1].

**Page plan:** Page 1: introduction, definition, Diagram 1 (architecture), training and testing algorithm · Page 2: weight matrix with substitution, check with the stored pattern, test (i) missing data · Page 3: test (ii) mistaken data, results table, Diagram 2 (vote picture), how far the tolerance goes · Page 3.5: properties, advantages/limitations, comparison, conclusion.

### 1. Introduction
An ordinary computer memory is read by **address**; an associative memory is read by **content**: give it part of a pattern, or a noisy copy, and it returns the whole stored pattern. In an **auto-associative** memory each pattern is stored with itself, so its job is to clean up and complete noisy inputs.

### 2. Definition

> [!note] Definition: Auto-associative memory
> An **auto-associative memory** is a single-layer neural network that stores patterns s : s (each pattern associated with itself) in a symmetric n × n weight matrix W = Σₚ sᵀ(p) s(p), and recalls the **same** stored pattern when given an incomplete (missing) or noisy (mistaken) version of it.

### 3. Diagram 1: architecture
> [!example] Draw this
~~~
  x₁ ─┬─────► Y₁ ──► y₁
  x₂ ─┼─ W ─► Y₂ ──► y₂        every input connected to every output
  x₃ ─┼─────► Y₃ ──► y₃        W = sᵀs  (4 × 4, symmetric, wᵢⱼ = sᵢsⱼ)
  x₄ ─┴─────► Y₄ ──► y₄        output layer has the same size as input
~~~
Single layer, n inputs fully connected to n outputs, bipolar step activation.

### 4. Training and testing algorithm
**Training (Hebb / outer-product rule):**
1. Set all weights to 0.
2. For each stored pattern s: wᵢⱼ(new) = wᵢⱼ(old) + sᵢsⱼ (Hebb rule with target t = s).
3. In matrix form this is **W = Σₚ sᵀ(p) s(p)** (outer product). One pass, no iterations.

**Testing (retrieval):**
1. Present the test vector x (missing component = 0; mistaken component = sign flipped).
2. Net input **y_inⱼ = Σᵢ xᵢwᵢⱼ** (i.e. y_in = xW).
3. yⱼ = +1 if y_inⱼ > 0, −1 if y_inⱼ < 0.
4. Recall succeeds if y = s.

### 5. Weight matrix
**Given:** S = [1, −1, 1, −1]. **Formula:** W = sᵀs, so wᵢⱼ = sᵢsⱼ.
One substitution: w₁₂ = s₁s₂ = (1)(−1) = −1; w₁₃ = (1)(1) = 1; w₂₂ = (−1)(−1) = 1.
~~~
         [ 1 −1  1 −1]
  W  =   [−1  1 −1  1]        (wᵢⱼ = sᵢ sⱼ)
         [ 1 −1  1 −1]
         [−1  1 −1  1]
~~~
Columns 1 and 3 are [1, −1, 1, −1]; columns 2 and 4 are [−1, 1, −1, 1].

**Check with the stored pattern:** x = [1, −1, 1, −1]
y_in₁ = 1(1) + (−1)(−1) + 1(1) + (−1)(−1) = 4, and similarly y_in = [4, −4, 4, −4] → y = [1, −1, 1, −1] = S ✓. The memory stores S correctly.

### 6. Test (i): missing data, S_test = [1, 0, 1, −1]
The 2nd component is unknown, so it is entered as **0** (it adds nothing to any sum).
- y_in₁ = 1(1) + 0(−1) + 1(1) + (−1)(−1) = 1 + 0 + 1 + 1 = **3**
- y_in₂ = 1(−1) + 0(1) + 1(−1) + (−1)(1) = −1 + 0 − 1 − 1 = **−3**
- y_in₃ = 3 (column 3 = column 1); y_in₄ = −3 (column 4 = column 2)

y_in = **[3, −3, 3, −3]** → y = **[1, −1, 1, −1] = S** ✓. The missing value is filled in.

### 7. Test (ii): mistaken data, S_test = [−1, −1, 1, −1]
The 1st component is wrong (flipped from 1 to −1).
- y_in₁ = (−1)(1) + (−1)(−1) + 1(1) + (−1)(−1) = −1 + 1 + 1 + 1 = **2**
- y_in₂ = (−1)(−1) + (−1)(1) + 1(−1) + (−1)(1) = 1 − 1 − 1 − 1 = **−2**
- y_in₃ = 2; y_in₄ = −2

y_in = **[2, −2, 2, −2]** → y = **[1, −1, 1, −1] = S** ✓. The error is corrected.

### 8. Results

| Test | Input | y_in | Output | Recalled? |
|---|---|---|---|---|
| Stored | [1, −1, 1, −1] | [4, −4, 4, −4] | [1, −1, 1, −1] | Yes |
| 1 missing | [1, 0, 1, −1] | [3, −3, 3, −3] | [1, −1, 1, −1] | Yes |
| 1 mistake | [−1, −1, 1, −1] | [2, −2, 2, −2] | [1, −1, 1, −1] | Yes |

> [!success] Answer (box this)
> W = sᵀs (above). Missing data [1, 0, 1, −1] → [1, −1, 1, −1] ✓; mistaken data [−1, −1, 1, −1] → [1, −1, 1, −1] ✓. The net recalls S in both cases.

(With the diagonal set to zero, which some books use, the results are [2, −3, 2, −2] and [3, −1, 1, −1]: same recall.)

### 9. Why it works (and how far it goes)
Each output is a **vote** by all inputs: for a stored pattern every input votes for the correct sign, giving |y_in| = 4.
- **One missing input loses one vote:** 4 → 3.
- **One mistaken input reverses one vote:** 4 → 2 (it removes a correct vote and adds a wrong one).

> [!example] Draw this: Diagram 2 (signal margin)
~~~
   |y_in|  4 ████████  stored pattern
           3 ██████    1 missing     (lose 1 vote)
           2 ████      1 mistake     (lose 1, add 1 wrong)
           0           2 mistakes    → undecided, recall fails
~~~

**Extending the test (same W):**

| Test | Input | y_in | Output | Result |
|---|---|---|---|---|
| 2 missing | [0, 0, 1, −1] | [2, −2, 2, −2] | [1, −1, 1, −1] | Recalled |
| 2 mistakes | [−1, 1, 1, −1] | [0, 0, 0, 0] | undecided | **Fails** |

So the net tolerates more missing values than mistakes: a mistake costs twice as much as a missing value.

### 10. Properties
1. **Content-addressable:** recall by content, not by address.
2. **One-shot training:** W is built in one pass, no error or iterations.
3. **Symmetric W** (wᵢⱼ = wⱼᵢ), size n × n.
4. **Distributed storage:** the pattern is spread over all 16 weights, so one wrong input does not destroy recall.
5. **Bipolar coding works better than binary:** a 0 in binary would act as "missing" and carry no information.

| Advantages | Limitations |
|---|---|
| Recalls from incomplete or noisy input | Few patterns can be stored (capacity limit) |
| Simple one-pass training | Correlated patterns cause crosstalk and wrong recall |
| Fast recall (one matrix product) | Too many mistakes give undecided output |
| Fault tolerant (distributed weights) | −s is also stable (spurious reversed state) |

**Applications:** restoring noisy images or characters, completing partial records, recognising a smudged fingerprint as the stored one.

| Basis | Missing data | Mistaken data |
|---|---|---|
| How entered | Component set to 0 | Component sign flipped |
| Effect on y_in | Loses one vote (4 → 3) | Reverses one vote (4 → 2) |
| Tolerance here | Up to 2 missing recalled | 1 mistake recalled, 2 fail |

### 11. Conclusion
The Hebb/outer-product rule gives W = sᵀs; the net recalls S = [1, −1, 1, −1] from both the missing-data and the mistaken-data test vectors. Recall is a majority vote, so the memory is more tolerant of missing values than of mistakes.

---

## Q8(b) Hetero-associative memory: A1 = [1, −1, 1] → B1 = [1, −1]; A2 = [−1, 1, −1] → B2 = [−1, 1] (7 marks)

> [!question] Q8(b) · 7 marks · CO6 (exact wording from the paper)
> Explain Hetero-Associative Memory. Given input-target training pairs: A1 = [1, −1, 1], B1 = [1, −1] and A2 = [−1, 1, −1], B2 = [−1, 1], compute the collective weight matrix W using the Hebbian/Outer product rule and test retrieval for input pattern A1.

**Page plan:** Page 1: introduction, definition, Diagram 1 (architecture), training and testing algorithm · Page 2: outer products and W, element table · Page 3: retrieval tests for A1 and A2 with substitution, results table, noisy-input tests · Page 3.5: properties, comparison auto vs hetero, conclusion.

### 1. Introduction
A **hetero-associative** memory links one pattern to a **different** pattern, like a face to a name or a word to its code. Given the input pattern (even a noisy one), it returns the associated output pattern. Input and output sizes can differ.

### 2. Definition

> [!note] Definition: Hetero-associative memory
> A **hetero-associative memory** is a single-layer feedforward network that stores pattern pairs s(p) : t(p) in an n × m weight matrix **W = Σₚ sᵀ(p) t(p)** (Hebb / outer-product rule) and, when given s(p) or a noisy version of it, recalls the **associated** pattern t(p).

### 3. Diagram 1: architecture
> [!example] Draw this
~~~
  a₁ ──┐
  a₂ ──┼── W (3×2) ──► b₁, b₂
  a₃ ──┘
  input layer: n = 3 units       output layer: m = 2 units
  (every input unit connected to every output unit by wᵢⱼ)
~~~

### 4. Training and testing algorithm
**Training:**
1. Set W = 0.
2. For each pair, add the outer product: wᵢⱼ += aᵢbⱼ, i.e. **W = Σₚ Aₚᵀ Bₚ**.

**Testing:**
1. Present A; compute **y_inⱼ = Σᵢ aᵢwᵢⱼ** (y_in = AW).
2. yⱼ = +1 if y_inⱼ > 0, −1 if < 0.
3. Compare y with the stored B.

### 5. Weight matrix
~~~
            [ 1]              [ 1 −1]                 [−1]               [ 1 −1]
  A1ᵀB1 =   [−1] [1 −1]  =    [−1  1]     A2ᵀB2 =     [ 1] [−1 1]   =    [−1  1]
            [ 1]              [ 1 −1]                 [−1]               [ 1 −1]

                     [ 2 −2]
  W = A1ᵀB1 + A2ᵀB2 = [−2  2]
                     [ 2 −2]
~~~
Formula per element: **wᵢⱼ = (A1)ᵢ(B1)ⱼ + (A2)ᵢ(B2)ⱼ**. One substitution per element type: w₁₁ = (1)(1) + (−1)(−1) = 2; w₁₂ = (1)(−1) + (−1)(1) = −2; w₂₁ = (−1)(1) + (1)(−1) = −2.

| wᵢⱼ | From pair 1 (aᵢbⱼ) | From pair 2 (aᵢbⱼ) | Total |
|---|---|---|---|
| w₁₁ | 1 × 1 = 1 | (−1)(−1) = 1 | 2 |
| w₁₂ | 1 × (−1) = −1 | (−1)(1) = −1 | −2 |
| w₂₁ | (−1)(1) = −1 | (1)(−1) = −1 | −2 |
| w₂₂ | (−1)(−1) = 1 | (1)(1) = 1 | 2 |
| w₃₁ | 1 × 1 = 1 | (−1)(−1) = 1 | 2 |
| w₃₂ | 1 × (−1) = −1 | (−1)(1) = −1 | −2 |

(The two outer products are equal because A2 = −A1 and B2 = −B1, so the second pair reinforces the first.)

### 6. Test retrieval for A1 = [1, −1, 1]
- y_in₁ = 1(2) + (−1)(−2) + 1(2) = 2 + 2 + 2 = **6**
- y_in₂ = 1(−2) + (−1)(2) + 1(−2) = −2 − 2 − 2 = **−6**

y_in = [6, −6] → y = [1, −1] = **B1** ✓

### 7. Test retrieval for A2 = [−1, 1, −1]
- y_in₁ = (−1)(2) + 1(−2) + (−1)(2) = −2 − 2 − 2 = **−6**
- y_in₂ = (−1)(−2) + 1(2) + (−1)(−2) = 2 + 2 + 2 = **6**

y_in = [−6, 6] → y = [−1, 1] = **B2** ✓

| Input | y_in = AW | Output | Target | Recalled? |
|---|---|---|---|---|
| A1 = [1, −1, 1] | [6, −6] | [1, −1] | B1 | Yes |
| A2 = [−1, 1, −1] | [−6, 6] | [−1, 1] | B2 | Yes |

> [!success] Answer (box this)
> W = [ [2, −2], [−2, 2], [2, −2] ] (rows = input units). A1 → [1, −1] = B1 ✓; A2 → [−1, 1] = B2 ✓. Both stored associations are retrieved exactly.

### 8. Testing with noisy input (margin check)
The margin |6| is large, so the net should survive one wrong input component. Checking every single-component error of A1 and one missing component:

| Test input | Situation | y_in | Output | Result |
|---|---|---|---|---|
| [−1, −1, 1] | 1st component wrong | [2, −2] | [1, −1] | B1 ✓ |
| [1, 1, 1] | 2nd component wrong | [2, −2] | [1, −1] | B1 ✓ |
| [1, −1, −1] | 3rd component wrong | [2, −2] | [1, −1] | B1 ✓ |
| [0, −1, 1] | 1st component missing | [4, −4] | [1, −1] | B1 ✓ |

Each mistake lowers the margin from 6 to 2, each missing value from 6 to 4, as in Q8(a).

### 9. Properties
1. **W is n × m** (3 × 2 here), not square and not symmetric.
2. **One-pass training**, one matrix product for recall, one direction only (A → B).
3. **Stored pairs here are opposite patterns** (A1·A2 = −3, A2 = −A1): they carry the same information, so there is no crosstalk; in general, recall is exact only when the input patterns are orthogonal.

| Advantages | Limitations |
|---|---|
| Maps one pattern to a different one; sizes can differ | Recall in one direction only (needs BAM for B → A) |
| Simple one-pass Hebb training | Limited capacity; correlated inputs cause crosstalk |
| Tolerates noisy or missing input | Binary (0/1) coding performs worse than bipolar |

**Applications:** face → name lookup, character image → ASCII code, symptom pattern → diagnosis code.

| Basis | Auto-associative | Hetero-associative |
|---|---|---|
| Stores | s : s | s : t |
| W size | n × n, symmetric | n × m |
| Job | Complete / clean the same pattern | Recall a different, associated pattern |
| This paper | Q8(a): 4 × 4 | Q8(b): 3 × 2 |

### 10. Conclusion
The outer-product rule gives W = [ [2, −2], [−2, 2], [2, −2] ]; A1 recalls B1 and A2 recalls B2 exactly, and the large margin (|6|) lets the net still recall B1 with any one input component wrong.

---

## Q9(a) Discrete BAM: architecture, energy function, proof of stability (7 marks)

> [!question] Q9(a) · 7 marks · CO6 (exact wording from the paper)
> Detail the architecture and energy function of a Discrete Bidirectional Associative Memory (BAM). Prove that the energy function E(X, Y) = −X W Yᵀ is monotonically non-increasing and guarantees bidirectional stability during iterative recall.

**Page plan:** Page 1: introduction, definition, Diagram 1 (architecture), training and recall · Page 2: Diagram 2 (recall cycle), energy function, proof for the Y-layer with table · Page 3: proof for the X-layer, why it guarantees stability, worked energy trace · Page 3.5: properties, comparison, conclusion.

### 1. Introduction
A hetero-associative memory recalls only in one direction (A → B). Kosko's **Bidirectional Associative Memory** (BAM, 1988) uses one weight matrix in both directions and lets the two layers pass signals back and forth until they agree. Because it is recurrent, we must prove it does not oscillate for ever; the proof uses an **energy function**.

### 2. Definition

> [!note] Definition: Discrete BAM
> A **discrete BAM** is a two-layer, **recurrent hetero-associative** network with bipolar units. It stores pairs (s, t) in W = Σₚ sᵀ(p) t(p), recalls X → Y through W and Y → X through Wᵀ, and repeats until neither layer changes: a **stable (resonant) state**.

### 3. Diagram 1: architecture
> [!example] Draw this
~~~
   X-layer (n units)                  Y-layer (m units)
     x₁ ●───────────── W ───────────► ● y₁
     x₂ ●◄──────────── Wᵀ ──────────── ● y₂
     xₙ ●     (full bidirectional links)  ● yₘ
~~~
Two layers, fully connected, **recurrent**: X → Y uses W, Y → X uses Wᵀ. No connections within a layer. Bipolar units.

### 4. Training and recall
- **Training:** W = Σₚ sᵀ(p) t(p) (outer-product rule). No separate matrix for the reverse direction: it is Wᵀ.
- **Recall:** apply x; compute **y = f(xW)**; then **x = f(yWᵀ)**; repeat until neither changes.
- **Activation f:** +1 if net > 0, −1 if net < 0, **unchanged if net = 0**.

> [!example] Draw this: Diagram 2 (recall cycle)
~~~
   x(0) ──W──► y(1) ──Wᵀ──► x(1) ──W──► y(2) ──Wᵀ──► …  until x and y stop changing
          E falls (or stays) at every step ───────────────────────────►
~~~

### 5. Energy (Lyapunov) function
**E(X, Y) = −X W Yᵀ = −Σᵢ Σⱼ xᵢ wᵢⱼ yⱼ**
*Meaning:* E is low when the pair (X, Y) agrees with the stored weights (xᵢwᵢⱼyⱼ positive); stored pairs sit at minima of E.

### 6. Proof that E never increases
**(a) Y-layer update (X fixed).** Let only yⱼ change, by Δyⱼ. Every term not containing yⱼ is unchanged, so
ΔE = −Σᵢ xᵢ wᵢⱼ Δyⱼ = −y_inⱼ · Δyⱼ, where y_inⱼ = Σᵢ xᵢwᵢⱼ.
The update rule gives three cases:

| y_inⱼ | Change in yⱼ | Δyⱼ | ΔE = −y_inⱼ Δyⱼ |
|---|---|---|---|
| > 0 | −1 → +1 (or stays +1) | +2 (or 0) | negative (or 0) |
| < 0 | +1 → −1 (or stays −1) | −2 (or 0) | negative (or 0) |
| = 0 | no change | 0 | 0 |

So ΔE ≤ 0 for every Y update, and ΔE < 0 whenever some yⱼ actually changes. If several yⱼ change at once, ΔE = −Σⱼ y_inⱼ Δyⱼ is a sum of these non-positive terms.

**(b) X-layer update (Y fixed).** Identical argument with x_inᵢ = Σⱼ wᵢⱼ yⱼ (the Wᵀ direction): ΔE = −x_inᵢ Δxᵢ ≤ 0, since xᵢ moves to the sign of x_inᵢ.

### 7. Why this guarantees stability
1. E is **bounded below:** since |xᵢ| = |yⱼ| = 1, E ≥ −Σᵢ Σⱼ |wᵢⱼ|.
2. E is **monotonically non-increasing**, and strictly decreases with every actual change of state.
3. There are only **finitely many states** (2ⁿ⁺ᵐ), so E can't decrease forever.

Therefore the network stops changing after a finite number of steps: it reaches a stable pair (X, Y) at a local minimum of E, from which X → Y → X reproduces the same pair (**bidirectional stability**). No oscillation is possible because returning to an earlier state would need E to rise.

### 8. Worked energy trace (textbook BAM)
**Given:** stored pairs s(1) = [1, 1, −1, −1] ↔ t(1) = [1, −1] and s(2) = [1, −1, 1, −1] ↔ t(2) = [1, 1], giving W = [ [2, 0], [0, −2], [0, 2], [−2, 0] ]. Noisy input x(0) = [0, 1, −1, −1] (1st component missing).

| Step | Computation | New state | Energy E = −xWyᵀ |
|---|---|---|---|
| X → Y | y_in = x(0)W = [2, −4] | y = [1, −1] | E(x(0), y) = −6 |
| Y → X | x_in = yWᵀ = [2, 2, −2, −2] | x = [1, 1, −1, −1] = s(1) | E = −8 |
| X → Y | y_in = xW = [4, −4] | y = [1, −1] (no change) | −8: stable |

**Checks:** the X update changed only x₁ (0 → 1) with x_in₁ = 2, so ΔE = −x_in₁Δx₁ = −2(1) = −2, which matches −6 → −8. The lower bound is −Σ|wᵢⱼ| = −(2 + 2 + 2 + 2) = −8, so the network has reached the lowest possible energy, at the stored pair (s(1), t(1)).

### 9. Properties
- **Bidirectional:** one W serves both directions (W and Wᵀ).
- **Always converges** (energy argument), for any W, synchronous layer updates.
- **Stored pairs are energy minima**, but so are some unwanted (spurious) pairs.
- **Capacity** about min(n, m) pairs, less for correlated pairs.

| Advantages | Limitations |
|---|---|
| Recall in both directions with one matrix | Small storage capacity |
| Guaranteed stability (no oscillation) | Can settle in a spurious minimum |
| Repairs noisy input on the way back | Correlated pairs may not be recalled exactly |

**Applications:** two-way lookup (name ↔ face, word ↔ code), pattern completion, simple content-addressable stores.

| Basis | Hetero-associative (feedforward) | BAM |
|---|---|---|
| Direction | X → Y only | X ⇄ Y |
| Structure | Feedforward | Recurrent |
| Recall | One pass | Iterate until stable |
| Stability | Not an issue | Proved with E = −XWYᵀ |

### 10. Conclusion
The BAM energy E = −XWYᵀ changes by −y_inⱼΔyⱼ (or −x_inᵢΔxᵢ) at each update, which is never positive; with E bounded below and finitely many states, the network must settle in a stable pair. In the textbook example the energy falls −6 → −8 as the noisy input is restored to s(1).

---

## Q9(b) Storage capacity of Hopfield and associative memories; spurious states and safeguards (7 marks)

> [!question] Q9(b) · 7 marks · CO6 (exact wording from the paper)
> Discuss the theoretical storage capacity limits of Hopfield and Associative Memory Networks. What are Spurious States, and what algorithmic safeguards exist to prevent network convergence into local spurious energy minima?

**Page plan:** Page 1: introduction, definitions, Diagram 1 (Hopfield net), capacity of linear associator with crosstalk · Page 2: Hopfield and BAM capacity, capacity table · Page 3: spurious states (types, Diagram 2 energy landscape), safeguards · Page 3.5: safeguards table, conclusion.

### 1. Introduction
Associative memories store all patterns superimposed in one weight matrix. This makes them robust, but it also limits how many patterns fit: past a certain load, the patterns interfere and the network recalls wrong or unstored patterns (spurious states).

### 2. Definitions

> [!note] Definitions
> **Storage capacity** is the maximum number of patterns (or pairs) an associative memory can store and still recall correctly.
> A **spurious state** is a stable state (energy minimum) that was **not** stored, in which the network can get stuck.

### 3. Diagram 1: Hopfield network
> [!example] Draw this
~~~
        ┌──────────────────────────────┐
        ▼                              │
   ┌──[ N₁ ]──┬──[ N₂ ]──┬──[ N₃ ]──┐  │  single layer, every neuron feeds
   │    ▲     │    ▲     │    ▲     │  │  back to every other neuron
   │    └─────┼────┴─────┼────┘     │  │  wᵢⱼ = wⱼᵢ (symmetric), wᵢᵢ = 0
   └──────────┴──────────┴──────────┴──┘  W = Σₚ sᵀ(p) s(p) − P·I
   update one neuron at a time: sᵢ = sgn(Σⱼ wᵢⱼ sⱼ); E = −½ Σᵢ Σⱼ wᵢⱼ sᵢ sⱼ
~~~

### 4. Storage capacity
**(a) Linear associator / auto-associative (Hebb rule).** Recalling stored s(k) gives
s(k)W = (s(k)·s(k)) t(k) + Σ₍ₚ≠ₖ₎ (s(k)·s(p)) t(p) = signal + **crosstalk**.
- If the stored patterns are **mutually orthogonal**, the crosstalk is zero and recall is perfect.
- At most **n − 1** orthogonal bipolar patterns of length n can be stored with a zero-diagonal W (adding the n-th makes W all zeros).
- Correlated patterns cause **crosstalk** (one pattern's term leaks into another's recall) and fail earlier.

**Demonstration (n = 4):** store the orthogonal patterns [1, 1, 1, 1], [1, −1, 1, −1], [1, 1, −1, −1] with zero diagonal → W = [ [0, 1, 1, −1], [1, 0, −1, 1], [1, −1, 0, 1], [−1, 1, 1, 0] ], and each pattern is recalled (sW = s). Adding the 4th orthogonal pattern [1, −1, −1, 1] makes Σ sᵀs = 4I, so the zero-diagonal W is **all zeros** and nothing can be recalled: capacity n − 1 = 3.

**(b) Hopfield network (n neurons, Hebb rule, random patterns).**
- About **P ≈ 0.138 n** patterns can be stored with small recall error (Amit, Gutfreund & Sompolinsky, 1985; Hopfield's own estimate was 0.15 n). Beyond this, recall collapses.
- For **error-free** recall of every bit, capacity drops to about **n / (2 ln n)** (McEliece et al., 1987).
- Example: n = 100 neurons → about 13 patterns, or about 10 for perfect recall.

**(c) BAM:** roughly **min(n, m)** pairs (Kosko), much less for correlated pairs.

| n (neurons) | 0.138 n (small error) | n / (2 ln n) (error-free) |
|---|---|---|
| 100 | 13.8 → about 13 | 10.9 → about 10 |
| 1000 | 138 | 72.4 → about 72 |

| Memory | Capacity | Condition |
|---|---|---|
| Linear associator / auto-associative (Hebb, zero diagonal) | n − 1 | Mutually orthogonal patterns |
| Hopfield (Hebb, random patterns) | ≈ 0.138 n | Small fraction of bit errors allowed |
| Hopfield, error-free | ≈ n / (2 ln n) | Every bit correct |
| BAM | ≈ min(n, m) | Fewer for correlated pairs |

**Why capacity is limited:** each stored pattern adds a term to every weight; with too many patterns the crosstalk noise in y_in outweighs the signal (n for bipolar), and the sign of some net inputs flips.

### 5. Spurious states
1. **Reversed states:** if s is stored, −s is automatically stable too (E(−s) = E(s)). *Check with Q8(a):* (−s)W = [−4, 4, −4, 4] → −s = [−1, 1, −1, 1] is stable although it was never stored.
2. **Mixture states:** combinations such as sign(s¹ + s² + s³) of an odd number of stored patterns.
3. **Spin-glass states:** random minima unrelated to any pattern, which appear when the load is high.

> [!example] Draw this: Diagram 2 (energy landscape)
~~~
  E │        spurious      /        stored
    │       (shallow)  _ /        pattern
    │     __/_____ _/       ____/____/
    │              (local min)       (deep min)
    └──────────────────────────────────────── state
~~~
A state that starts in the spurious valley rolls into it and stays there, so the network "recalls" a pattern it never learned.

### 6. Safeguards
1. **Keep the load low:** store well below 0.138 n patterns.
2. **Make patterns (near-)orthogonal**, or pre-process them to reduce correlation.
3. **Better learning rules:** pseudo-inverse / projection rule (W = S⁺S) removes crosstalk and stores up to n linearly independent patterns; Storkey rule.
4. **Zero diagonal and symmetric W** (wᵢᵢ = 0, wᵢⱼ = wⱼᵢ) so the energy function exists and self-reinforcement doesn't freeze states.
5. **Asynchronous updating** (one unit at a time) guarantees convergence to a minimum without oscillation.
6. **Stochastic updating / simulated annealing** (Boltzmann machine): add "temperature" noise so the network can climb out of shallow spurious minima, then cool down.
7. **Unlearning** (Hopfield, Feinstein & Palmer, 1983): repeatedly let the network settle from random states and slightly weaken the minima it reaches, which are mostly spurious.

| Safeguard | Problem it addresses | Cost |
|---|---|---|
| Low load (P ≪ 0.138 n) | Crosstalk, spin-glass states | Fewer patterns per neuron |
| Orthogonal coding | Crosstalk | Patterns must be re-coded |
| Pseudo-inverse rule | Crosstalk between correlated patterns | Matrix inverse; not one-pass Hebb |
| Symmetric W, zero diagonal | No energy function / frozen states | None |
| Asynchronous updates | Oscillation | Slower recall |
| Annealing / noise | Shallow spurious minima | Slower, probabilistic recall |
| Unlearning | Spurious minima | Extra training phase |

### 7. Conclusion
Associative memories store few patterns relative to their size (n − 1 orthogonal patterns; about 0.138 n random patterns for Hopfield; about min(n, m) pairs for BAM). Spurious minima are the price of distributed storage, and keeping the load low, orthogonal coding, better learning rules and noise during recall keep the network out of them.

---
Previous: [[PU 2026-11-21 Section C (Unit III)]] · Back to [[NN Pre-University 2026-11-21 Solutions]] · [[NN - Home]]
