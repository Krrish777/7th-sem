---
type: "topic"
subject: "Neural Networks"
unit: 4
syllabus_topics:
  - "Associative Memory Networks: Auto associative and Hetero associative memory and their architecture"
priority: "P1 — asked in both GU papers"
past_paper_count: 3
prof_notes: "Unit IV p. 1"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 4 · Topic 1: Associative Memory and Its Types

> [!danger] ⭐ P1. Asked in all three papers
> **T-11680 Q8 [14]:** architecture of associative memory in detail + its retrieval algorithm. **T-11771 (2025) Q8(a) [7]:** "Explain associative memory networks" + the auto-associative net. **Pre-University Q1(f) [2]:** auto vs hetero.
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U4 - Quick Revision]]

**Builds on:** [[NN-U2-02 Hebb Network with AND and OR]] and [[NN-U3-04 Correlation Learning Rule]] (the same Hebb / correlation rule stores the memories). **Details:** training in [[NN-U4-02 Hebb Rule and Outer Product Training]] · auto net in [[NN-U4-03 Auto-associative Memory Network]] · hetero net in [[NN-U4-04 Hetero-associative Memory Network]] · noisy keys and capacity in [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]] · BAM in [[NN-U4-06 Bidirectional Associative Memory]].

---

## Part 1 · Understand it first

### The problem
A computer's memory finds data by **address**: give the exact location, get the data; give a slightly wrong address, get the wrong data. Human memory works by **content**: half a face, a smell or two notes of a song bring back the whole memory. Unit IV builds networks that remember the second way.

![[u4-01-address-vs-content.svg|760]]

### The idea in one line
Store pattern pairs **s : t** in **one weight matrix W**. To recall, multiply the key by W and threshold: **y = f(xW)**. The output is the stored pattern that best matches the key, even if the key is incomplete or noisy.

> [!tip] In terms you already know
> - It is a **key → value store with fuzzy keys**: a lookup that still works when the key is partly wrong.
> - **Storing** is the Hebb / correlation rule from Units II–III written as a matrix: W = Σₚ sᵀ(p) t(p), a sum of **outer products**. There is no training loop, no loss and no learning rate: one pass.
> - **Recall** is one matrix–vector product plus a sign function.
> - All memories are **superimposed** in the same W. If two stored keys are similar (not orthogonal), they **interfere** (crosstalk). That is why capacity is limited ([[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]]).

### Why one matrix can recall from a partial key (tiny example)
Store four binary pairs: (1 0 0 0)→(1 0), (1 1 0 0)→(1 0), (0 0 0 1)→(0 1), (0 0 1 1)→(0 1). The Hebb rule gives W = [ [2, 0], [1, 0], [0, 1], [0, 2] ]: each row collects the targets of the inputs where that component was on. Present only the key (0 1 0 0), a fragment of (1 1 0 0): y_in = xW = [1, 0] → y = (1, 0), the right target.

![[u4-01-binary-recall.svg|620]]

### Two ways to classify associative memories

![[u4-01-types.svg|720]]

- **Auto** (s : s): the memory returns the **same** pattern, cleaned. Think denoising / pattern completion.
- **Hetero** (s : t): the memory returns a **different, associated** pattern (name → face).
- **Feed-forward:** one pass. **Iterative (recurrent):** the output is fed back until it stops changing; BAM does this in both directions.

---

## Part 2 · The 14-mark answer

> [!question] T-11680 Q8 · 14 marks
> Explain the architecture of associative memory in detail. Also discuss its retrieval algorithm.

*Page plan (about 6–7 pages, 6 diagrams):* p1 §1–3 · p2 §4–5 · p3 §6 · p4 §7–8 · p5 §9 · p6 §10–11 · p7 §12–13.

### 1. Introduction
Computer memory stores each item at a numbered address; human memory works by association, where a partial or distorted cue brings back the whole memory. **Associative memory networks** copy this: they store pattern pairs in one weight matrix and recall the stored pattern that best matches the input, even when the input is incomplete or noisy.

### 2. Definition (professor)
> [!note] Definition
> An **associative memory network** can store a set of patterns as memories. When it is presented with a **key pattern**, it responds by producing **one of the stored patterns which closely resembles or relates to the key pattern**. The recall is through **association of the key pattern** with the help of the information memorised. Such memories are called **content-addressable memories (CAM)**.

### 3. Address-addressable vs content-addressable memory ✏️ Diagram 1
- In traditional **address-addressable** memory (RAM/ROM), a stored pattern (in bytes) is recalled by its **address**; a CAM recalls by **content**.
- CAM is also a **matrix memory**, as in RAM/ROM. It can be viewed as **associating data to address** (for every data there is a unique address) and as a **data correlator**: the input data are correlated with the stored data.
- The **stored patterns must be unique**. If the same pattern exists in more than one location, the correlation is correct but the **address is ambiguous**.
- Associative memory makes a **parallel search** within a stored data file: it outputs any one or all stored items that match the search argument and retrieves the stored data **completely or partially**.

| Basis | Address-addressable (RAM) | Content-addressable (associative) |
|---|---|---|
| Access by | Address (location number) | Content (key pattern) |
| Search | One location at a time | Parallel search of all stored items |
| Storage | Each item in its own location | All items superimposed in one W |
| Partial / noisy key | Fails or returns wrong data | Returns the closest stored pattern |
| Damage to part of memory | That item is lost | Graceful degradation |

Draw the address-vs-content figure (Part 1).

### 4. CAM architecture (Fig. 4-1) ✏️ Diagram 2

![[u4-01-cam.svg|480]]

Input data bus on the left, the **CAM matrix** in the middle, output data on the right; the top output signals **Match / No match**.

### 5. General architecture of an associative net ✏️ Diagram 3
Both auto- and heteroassociative memories are **single-layer nets** in which the weights are determined so that the net **stores a set of pattern associations**; each association is an input–output pair **s : t**.
1. **Input layer (n units):** receives the key x = (x₁ … xₙ); no computation.
2. **Weight matrix W = [wᵢⱼ]:** wᵢⱼ joins input unit i to output unit j; every input unit is connected to every output unit. W is the **whole memory**: every weight holds a little of every stored pair (distributed storage).
3. **Output layer:** each unit forms **y_inⱼ = Σᵢ xᵢwᵢⱼ** and applies a step activation.
4. **Storage rule:** Hebb rule or outer products rule, **W = Σₚ sᵀ(p) t(p)** (details in [[NN-U4-02 Hebb Rule and Outer Product Training]]).

Draw n input units fully connected to the output units (the auto net, Fig 4-3, is in [[NN-U4-03 Auto-associative Memory Network]]; the hetero net, Fig 4-5, in [[NN-U4-04 Hetero-associative Memory Network]]).

### 6. Types of associative memory ✏️ Diagram 4
**(a) By what is associated (professor):**
- **Autoassociative memory:** each output vector is the **same** as the input vector it is associated with (s : s).
- **Heteroassociative memory:** the output vectors are **different** from the input vectors (s : t).

| Basis | Autoassociative | Heteroassociative |
|---|---|---|
| Pair stored | s : s | s : t, t ≠ s |
| Units | n input, n output | n input, m output |
| Weight matrix | n × n, symmetric (diagonal may be 0) | n × m |
| Recalls | The same pattern, cleaned | The associated (different) pattern |
| Use | Noise removal, pattern completion | Mapping one pattern to another |

**(b) By how recall is done (professor):** the architecture may be **feed-forward** (information flows from the input units to the output units in one pass) or **iterative / recurrent** (connections among the units form a **closed loop**; the output is fed back until it settles, e.g. BAM).

Draw the types tree (Part 1).

### 7. Hamming distance (professor)
> [!note] Definition
> The **Hamming distance (HD)** between x = (x₁, …, xₙ) and x′ = (x₁′, …, xₙ′) is the **number of mismatched components**.

**HD(x, x′) = Σᵢ |xᵢ − xᵢ′|** if xᵢ, xᵢ′ ∈ [0, 1] (binary); **HD(x, x′) = ½ Σᵢ |xᵢ − xᵢ′|** if xᵢ, xᵢ′ ∈ [−1, 1] (bipolar; a bipolar mismatch differs by 2).

Example: binary [1 0 1 1] vs [1 1 0 1] → 0 + 1 + 1 + 0 = **2**; bipolar [1 −1 1 1] vs [1 1 −1 1] → ½(0 + 2 + 2 + 0) = **2**. A good memory returns the stored pattern with the **smallest HD** to the key.

### 8. Storage (training) in brief
Start from W = 0; for every pair add sᵢtⱼ to wᵢⱼ (Hebb rule), i.e. **W = Σₚ sᵀ(p) t(p)** (outer products rule). One pass, no error, no learning rate. Binary or bipolar patterns may be used; bipolar works better because a 0 contributes nothing to W.

**Storage example (binary):** pairs (1 0 0 0)→(1 0), (1 1 0 0)→(1 0), (0 0 0 1)→(0 1), (0 0 1 1)→(0 1) give **W = [ [2, 0], [1, 0], [0, 1], [0, 2] ]**.

### 9. Retrieval (testing) algorithm: feed-forward net (asked in T-11680 Q8)
- **Step 0:** Take the weight matrix W from training (Hebb rule or outer products).
- **Step 1:** For each key (test) vector, perform Steps 2–4.
- **Step 2:** Set the input activations to the key x. (A **missing** component is entered as 0; a **mistaken** one has its sign flipped.)
- **Step 3:** Net input of every output unit: **y_inⱼ = Σᵢ xᵢwᵢⱼ**, i.e. y_in = xW.
- **Step 4:** Apply the step activation: binary yⱼ = 1 if y_inⱼ > 0, else 0; bipolar yⱼ = +1 if y_inⱼ > 0, −1 if y_inⱼ < 0. (The auto net maps 0 to −1; the hetero net gives 0 for y_inⱼ = 0; see their notes.)
- **Step 5:** If y equals a stored pattern, the key is **recognised** ("known").

**Retrieval with the binary example of §8 (Diagram 5):**

| Key x | Situation | y_in = xW | y | Recalled |
|---|---|---|---|---|
| (1 0 0 0) | stored input 1 | [2, 0] | (1, 0) | ✔ |
| (0 1 0 0) | part of stored input 2 | [1, 0] | (1, 0) | ✔ |
| (0 0 1 0) | part of stored input 4 | [0, 1] | (0, 1) | ✔ |
| (0 0 0 1) | stored input 3 | [0, 2] | (0, 1) | ✔ |

### 10. Retrieval algorithm: iterative (recurrent) net
1. Set the initial state x(0) = key; use W with **zero diagonal** (no self-connection).
2. Compute y_in = x(k)W and x(k+1) = f(y_in); a unit with y_in = 0 keeps its previous value.
3. If x(k+1) = x(k), the net has reached a **stable state**: stop and output it; otherwise repeat (up to a maximum number of iterations).
4. **BAM (two layers):** present the key on the X layer; y = f(xW); x = f(yWᵀ); repeat until neither layer changes ([[NN-U4-06 Bidirectional Associative Memory]]).

```mermaid
flowchart TD
    A(["Start"]) --> B["Load trained W"]
    B --> C["Present key x<br/>(missing = 0, mistaken = sign flipped)"]
    C --> D["Net input: y_inⱼ = Σ xᵢ wᵢⱼ"]
    D --> E["Activation: yⱼ = f(y_inⱼ)"]
    E --> F{"Iterative net?"}
    F -- "No" --> H["Compare y with stored patterns"]
    F -- "Yes" --> G{"y same as previous state?"}
    G -- "No" --> I["x = y (feed back)"]
    I --> D
    G -- "Yes" --> H
    H --> J(["Stop: recognised / not recognised"])
```

### 11. Feed-forward vs iterative retrieval

| Basis | Feed-forward | Iterative (recurrent) |
|---|---|---|
| Passes | One: y = f(xW) | Repeated until the state is stable |
| Output fed back? | No | Yes (BAM: X → Y → X …) |
| Noise correction | One pass only | Better: cleans step by step |
| Diagonal of W | Full W allowed | Zero diagonal |
| Risk | Undecided units (y_in = 0) | May settle in a spurious stable state |

### 12. Characteristics, advantages and limitations
1. **Content-addressable:** recall from a part or a distorted version of the pattern.
2. **Distributed storage:** every weight holds a little of every pattern; damage to a few weights only slightly degrades recall.
3. **One-shot training:** W is computed directly; adding a pair = adding its outer product.
4. **Bipolar coding preferred**; **limited capacity** (crosstalk between similar patterns).

| Advantages | Limitations |
|---|---|
| Recalls from incomplete or noisy keys | Limited storage capacity |
| Very fast recall (one matrix product) | Similar patterns interfere (crosstalk) |
| One-pass training, no parameters | May recall a spurious pattern never stored |
| Fault tolerant (distributed weights) | Works best with bipolar, nearly orthogonal patterns |

**Applications:** pattern completion and image restoration, character and fingerprint recognition from noisy input, speech and image processing, pattern classification (professor), content search (hardware CAM in routers and caches).

### 13. Conclusion
An associative memory is a content-addressable, single-layer network whose weight matrix W = Σ sᵀt stores all pattern pairs at once. It is autoassociative or heteroassociative by what it associates, and feed-forward or iterative by how it recalls. Its retrieval algorithm is a matrix product y_in = xW followed by a step function (repeated until stable in iterative nets), which recalls the stored pattern nearest in Hamming distance to the key, even from missing or mistaken data, within the limits of capacity.

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · T-11771 Q8(a): associative memory networks + auto-associative architecture, training, testing (Hebb rule)
This note first (≈1–1¼ pages): §2, §3 (bullets + table), §6 (types table). Then the auto-associative block from [[NN-U4-03 Auto-associative Memory Network]] Part 3.

### 14 marks · T-11680 Q8: architecture + retrieval algorithm
Part 2 in full. If short of time, drop §7 and §12's table.

### 2 marks · PU Q1(f): Define auto-associative memory and distinguish it from hetero-associative memory
An **autoassociative memory** is a single-layer associative net in which the **training input and target output vectors are the same** (s : s); it recalls the **same stored pattern** from a noisy or incomplete version. A **heteroassociative memory** stores pairs with **different** input and output (s : t) and recalls the associated pattern. Auto: n → n units, W = Σ sᵀs (n × n, symmetric), e.g. noisy image → clean image. Hetero: n → m units, W = Σ sᵀt (n × m), e.g. name → face. *Draw the two small nets side by side.*

### 2 marks · Likely: What is content-addressable memory?
A **content-addressable memory (CAM)** recalls stored data by **content** instead of by address: given a key pattern it searches all stored items **in parallel** and returns the one that matches or most closely resembles it, completely or partially. It acts as a **data correlator**. Stored patterns must be unique; if one pattern sits in two locations, the address is ambiguous. Associative memory networks are CAMs. *Draw Fig 4-1.*

### 2 marks · Likely: Define Hamming distance
The number of mismatched components of two vectors: HD = Σ|xᵢ − xᵢ′| for binary, ½ Σ|xᵢ − xᵢ′| for bipolar vectors. Example: [1 0 1 1] vs [1 1 0 1] → HD = 2. An associative memory returns the stored pattern with the smallest HD to the key.

> [!tip] Remember
> - Associative memory = **CAM**: key pattern → closest stored pattern; data correlator; parallel search; stored patterns must be unique.
> - Auto: s = t, n → n. Hetero: s ≠ t, n → m. Both single-layer, s : t pairs. Feed-forward (one pass) or iterative (closed loop).
> - HD = mismatched components: Σ|xᵢ − xᵢ′| binary, **½**Σ|xᵢ − xᵢ′| bipolar.
> - Store W = Σ sᵀ(p) t(p); retrieve y_inⱼ = Σ xᵢwᵢⱼ, then a step; iterate until stable in recurrent nets.
> - Binary example: W = [[2,0],[1,0],[0,1],[0,2]]; key (0 1 0 0) → (1, 0).

---
Previous: [[NN-U3-08 Backpropagation Learning Factors and Testing]] · Next: [[NN-U4-02 Hebb Rule and Outer Product Training]] · [[NN-U4 - Quick Revision]] · [[NN - Home]]
