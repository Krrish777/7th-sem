---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Competitive Learning Rule"
priority: "P2 — high"
past_paper_count: 1
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit III · Topic 6: Competitive Learning Rule (Winner-Take-All) (exam-answer format)

*[outside prof's notes]: Zurada ch. 2 (winner-take-all learning rule) and ch. 7 (competitive / unsupervised networks), Haykin ch. 2 (competitive learning), Sivanandam & Deepa ch. 5 (competitive nets, MAXNET)* · [[NN-U3 - Quick Revision]] · [[NN - Home]]

> [!warning] PRIORITY 2 — asked in one of the two real papers.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - PU Q7(a) Learning-rule comparison (winner-take-all) [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list.

---

## Part A — Understand it
**Builds on:** [[NN-U3-01 Learning and Types of Learning]] · [[NN-U3-02 Hebbian Learning Rule]]

**The problem.** With Hebbian learning every output neuron learns from every input, so they tend to learn the same thing. To find several different groups (clusters) in unlabelled data, the neurons must **specialise** — each one should become responsible for a different region of the input space.

**The core idea.** Make the output neurons **compete**. For each input, only one neuron — the **winner**, whose weight vector is closest to the input — is allowed to learn, and it moves its weights a fraction α of the way towards the input: **Δwₘ = α (x − wₘ)**. All the losers keep their weights. There is no target, so this is **unsupervised** learning, also called **winner-take-all**.

**How it works inside.** Each neuron's weight vector can be seen as a point in input space. For a new input, compute its distance to every weight point and pick the nearest (with normalised weights, this is the same as the largest wᵀx). The update wₘ ← (1 − α)wₘ + αx is a weighted average, so the winner slides along the straight line towards x. In a real network the competition is done by **lateral inhibition**: neurons send negative signals to each other until only the strongest is still active.

**Why it works.** A neuron that wins an input moves closer to it, so it is even more likely to win similar inputs next time. Over many inputs each weight vector ends up near the average (centre) of the group of inputs it keeps winning — the network has found the clusters without a teacher, and the output "which neuron won" is a code for the cluster.

**Where it breaks.** The number of clusters is fixed by the number of neurons chosen beforehand. A neuron whose starting weights are far from all data never wins and never learns (a **dead neuron**). Results depend on initial weights and input order, and because the winner is chosen by distance, inputs on very different scales distort the clusters.

---

## Part B — 14-mark answer (about 7–8 pages)

**Likely questions [predicted]:** "Explain the competitive (winner-take-all) learning rule with a neat diagram." · "Apply the winner-take-all rule to the given weights and input." · Part of "Explain the various learning rules" (14 marks). (The predicted ones are not from a paper.)

**Asked in the real pre-university paper:** "Compare and contrast different learning rules … Hebbian, Perceptron, Correlation, Delta, and Competitive Learning (Winner-Take-All) with their mathematical weight update formulations and supervisory paradigms." [Pre-University 21-11-2026, Q7(a), 7 marks].

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (competitive layer with lateral inhibition) |
| 2 | Three elements of competitive learning · choosing the winner (table) · how the competition is run: MAXNET |
| 3 | MAXNET iteration table · Diagram 2 (activations dying out) · update rule |
| 4 | Diagram 3 (geometric view) · why weights end at cluster centres · algorithm · Diagram 4 (flowchart) |
| 5 | Worked numerical (three inputs), step by step + table |
| 6 | Diagram 5 (weight vectors moving to the clusters) · characteristics |
| 7 | Advantages/limitations · applications · comparison · conclusion |

### 1. Introduction
- The Hebbian rule lets every output neuron learn from every input, so all of them tend to learn the same thing. To make different neurons specialise, they must **compete**.
- In competitive learning the output neurons are connected so that they inhibit one another; for each input only the most strongly responding neuron stays active.
- Only that **winner** updates its weights, moving them closer to the current input. Losers are left unchanged.
- Over time each neuron "owns" a region of the input space: similar inputs are won by the same neuron. The network has **discovered clusters** without any teacher.
- Zurada presents this as the **winner-take-all (WTA) learning rule**; Haykin lists competitive learning as one of the five basic learning rules.

### 2. Definition (draw a box around it)
> [!note] Definition
> **Competitive learning** is an **unsupervised** rule in which the output neurons compete for each input and only the **winner** m — the neuron whose weight vector wₘ is closest to x (equivalently, the largest wₘᵀx when weight vectors are normalised) — changes its weights, moving them towards the input: **Δwₘ = α (x − wₘ)**, **Δwᵢ = 0 for i ≠ m**. α is the learning constant (0 < α < 1), usually decreased during training. Weights start as small random (normalised) vectors.

### 3. Diagram 1 — Competitive (winner-take-all) layer
> [!example] ✏️ Draw this in the exam
~~~
                          input vector x
             ┌──────────────────┼──────────────────┐
             │                  │                  │      every neuron gets x
             ▼ w₁               ▼ w₂               ▼ w₃   through its own weights
          ┌──────┐   −ε     ┌──────┐   −ε     ┌──────┐
          │  Y₁  │◄────────►│  Y₂  │◄────────►│  Y₃  │   lateral inhibition:
          └──────┘          └──────┘          └──────┘   each neuron suppresses
             ▲  ╲______________________________╱  ▲      the others (−ε links)
             │               −ε                   │
             ▼                  ▼                  ▼
            0                  1                  0      only the winner stays on
                                │
                     w₂ = w₂ + α(x − w₂)   (only the winner learns)
~~~
Explain under it: all neurons compute their activation from x; the inhibitory (−ε) links reduce every neuron by the others' activity until only the strongest is non-zero (MAXNET does this iteratively); the winner alone updates its weights.

### 4. The three elements of competitive learning (Rumelhart & Zipser, as given in Haykin)
1. A set of **similar neurons** with **randomly distributed** initial weights, so they respond differently.
2. A **limit on the strength** of each neuron (weights normalised), so no neuron wins everything just by having large weights.
3. A **mechanism for competition** (lateral inhibition) so that only one neuron — the winner — is active for each input.

### 5. Choosing the winner — two equivalent tests

| Test | Winner m | When to use |
|---|---|---|
| Minimum distance | ‖x − wₘ‖ = minᵢ ‖x − wᵢ‖ | Always valid (use this in numericals) |
| Maximum net input | wₘᵀx = maxᵢ wᵢᵀx | Valid when all weight vectors have the same length (normalised) |

Why they agree: ‖x − wᵢ‖² = ‖x‖² − 2wᵢᵀx + ‖wᵢ‖². If all ‖wᵢ‖ are equal, the smallest distance is the largest wᵢᵀx.

#### 5.1 How the competition is run — MAXNET (lateral inhibition)
The "winner" must be found by the network itself. In a **MAXNET** each output unit starts with its net input as activation, aⱼ(0) = wⱼᵀx, and every unit inhibits all the others with weight −ε (0 < ε < 1/p for p units). The units update together:

**aⱼ(new) = f( aⱼ(old) − ε Σ_{k≠j} aₖ(old) )**, with f(z) = z if z > 0, else 0.

Weaker units are pushed to 0 first; the iteration stops when only one unit is still positive. Example (the first input of §8, ε = 0.2, computed in Python): a(0) = (w₁ᵀx, w₂ᵀx) = (0.5, 0.26).

| Iteration | a₁ | a₂ | Units still active |
|---|---|---|---|
| 0 | 0.5 | 0.26 | 2 |
| 1 | 0.448 | 0.16 | 2 |
| 2 | 0.416 | 0.0704 | 2 |
| 3 | 0.4019 | 0 | 1 → **Y₁ wins** |

> [!example] ✏️ Draw this — Diagram 2: MAXNET activations dying out
> *Label:* axes (activation, iteration), a₁ falling slowly, a₂ falling to 0 at iteration 3, "only the winner survives".
~~~
   activation
    0.5 ┤ ●  a₁
        │    ●
    0.4 ┤       ●     ●   a₁ = 0.4019 (winner Y₁)
        │
    0.26┤ ○  a₂
        │    ○
        │       ○
      0 ┤             ○   a₂ = 0 at iteration 3
        └─┬────┬──────┬─────┬── iteration
          0    1      2     3
~~~

### 6. Update rule and its meaning
- **Winner:** wₘ(new) = wₘ(old) + α (x − wₘ(old)) = (1 − α) wₘ(old) + α x
- **Losers:** wᵢ(new) = wᵢ(old)
- The new weight vector is a **weighted average** of the old weight and the input — it moves a fraction α of the way along the line towards x.
- α = 1 → jump onto x; α small → slow, stable averaging. α is usually reduced as training proceeds so the weights settle.

> [!example] ✏️ Draw this in the exam — Diagram 3 (geometric view)
~~~
       x₂
        │         ● x (input)
        │        ╱
        │       ◆ new w₁  = w₁ + α(x − w₁)   (moved a fraction α towards x)
        │      ╱
        │     ○ old w₁  (winner: closest to x)
        │
        │                         ○ w₂  (loser: unchanged)
        └──────────────────────────────────────── x₁
   after many inputs:  each wᵢ sits at the centre of one cluster of inputs
~~~

**Why the weights end at the cluster centres.** Training stops changing a weight vector when its average update is zero. For the winner, the average of α(x − wₘ) over the inputs it wins is zero only when **wₘ = mean of those inputs**. So each neuron's weight vector settles at the centre (mean) of the cluster it wins. In the worked example, Y₁ wins [0.2, 0.8] and [0.1, 0.9], whose mean is [0.15, 0.85]; after two wins w₁ = [0.225, 0.775] is already moving towards it.

### 7. Algorithm
1. **Initialise** the weight vectors w₁ … w_p to small random (normalised) values; choose α.
2. **Present** an input x (normalised if the dot-product test is used).
3. **Compete:** compute ‖x − wᵢ‖² (or wᵢᵀx) for every neuron; the winner m has the smallest distance (largest wᵢᵀx).
4. **Update** only the winner: wₘ ← wₘ + α (x − wₘ).
5. Repeat 2–4 for all inputs; reduce α gradually.
6. **Stop** when the weights no longer change noticeably (or after a fixed number of epochs).

> [!example] ✏️ Draw this — Diagram 4: flowchart of competitive training
> *Label:* initialise, present x, distances, winner m, update only wₘ, reduce α, loop.
~~~
   init random w ──► present x ──► distances ‖x − wᵢ‖ ──► winner m ──► wₘ += α(x − wₘ)
         ▲                                                                   │
         └──────────────────── next x (reduce α) ◄───────────────────────────┘
~~~

### 8. Worked numerical
**Given:** two output neurons, w₁ = [0.5, 0.5], w₂ = [0.9, 0.1], α = 0.5. Present x = [0.2, 0.8], then [0.8, 0.2], then [0.1, 0.9].

**Input 1: x = [0.2, 0.8]**
- ‖x − w₁‖² = (0.2 − 0.5)² + (0.8 − 0.5)² = 0.09 + 0.09 = **0.18**
- ‖x − w₂‖² = (0.2 − 0.9)² + (0.8 − 0.1)² = 0.49 + 0.49 = **0.98** → **winner Y₁**
- w₁ = [0.5, 0.5] + 0.5 × ([0.2, 0.8] − [0.5, 0.5]) = [0.5, 0.5] + 0.5 × [−0.3, 0.3] = **[0.35, 0.65]**; w₂ unchanged.

**Input 2: x = [0.8, 0.2]**
- ‖x − w₁‖² = (0.8 − 0.35)² + (0.2 − 0.65)² = 0.2025 + 0.2025 = **0.405**
- ‖x − w₂‖² = (0.8 − 0.9)² + (0.2 − 0.1)² = 0.01 + 0.01 = **0.02** → **winner Y₂**
- w₂ = [0.9, 0.1] + 0.5 × [−0.1, 0.1] = **[0.85, 0.15]**; w₁ unchanged.

**Input 3: x = [0.1, 0.9]**
- ‖x − w₁‖² = 0.0625 + 0.0625 = **0.125**; ‖x − w₂‖² = 0.5625 + 0.5625 = **1.125** → **winner Y₁**
- w₁ = [0.35, 0.65] + 0.5 × [−0.25, 0.25] = **[0.225, 0.775]**

| Input x | ‖x − w₁‖² | ‖x − w₂‖² | Winner | w₁ after | w₂ after |
|---|---|---|---|---|---|
| [0.2, 0.8] | 0.18 | 0.98 | Y₁ | [0.35, 0.65] | [0.9, 0.1] |
| [0.8, 0.2] | 0.405 | 0.02 | Y₂ | [0.35, 0.65] | [0.85, 0.15] |
| [0.1, 0.9] | 0.125 | 1.125 | Y₁ | **[0.225, 0.775]** | **[0.85, 0.15]** |

> [!success] Answer
> First input: winner Y₁, **w₁ = [0.35, 0.65]**, w₂ unchanged (the Quick Revision example). After three inputs Y₁ has moved towards the "second component large" inputs and Y₂ towards the "first component large" input: two clusters found with no teacher. (Computed and checked with Python.) For input 1 the dot-product test agrees: w₁ᵀx = 0.5 > w₂ᵀx = 0.26.

> [!example] ✏️ Draw this — Diagram 5: the two weight vectors moving to their clusters
> *Label:* the three inputs (×), w₁'s path [0.5, 0.5] → [0.35, 0.65] → [0.225, 0.775], w₂'s step [0.9, 0.1] → [0.85, 0.15], the two clusters circled.
~~~
   x₂
   1.0 ┤
       │   × [0.1, 0.9]
   0.8 ┤  × [0.2, 0.8]  ◆ w₁ = [0.225, 0.775]        cluster A (x₂ large)
       │       ╲  ◆ w₁ = [0.35, 0.65]
   0.6 ┤          ╲
       │            ○ w₁ start [0.5, 0.5]
   0.4 ┤
       │                                   × [0.8, 0.2]    cluster B (x₁ large)
   0.2 ┤                                     ◆ w₂ = [0.85, 0.15]
       │                                       ○ w₂ start [0.9, 0.1]
     0 ┼────────┬────────┬────────┬────────┬──── x₁
       0       0.25     0.5      0.75     1.0
~~~

### 9. Characteristics / properties
1. **Unsupervised** — no target; discovers structure in the inputs.
2. **Only one neuron learns per input** (the winner); losers unchanged.
3. **Weights move towards inputs**, ending at cluster centres (means).
4. **Needs normalisation** if the winner is picked by maximum wᵀx.
5. **Competition by lateral inhibition** (e.g. MAXNET), a recurrent mechanism.
6. **Output is a 1-of-p code** — exactly one neuron active, naming the cluster.
7. **Online k-means:** with α reduced over time, competitive learning is the pattern-by-pattern version of k-means clustering; the final weight vectors are the cluster means, also called **codebook vectors** (vector quantisation).
8. **Normalised form (Zurada):** when inputs and weights are kept at unit length, the winner is the largest wᵢᵀx (the smallest angle to x), and after each update the winner's vector is rescaled to unit length, so learning only rotates it towards x.

### 10. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Finds clusters without labelled data | Number of clusters (neurons) must be chosen in advance |
| Simple update, only one neuron per step | **Dead neurons:** a neuron whose initial weights are far from all inputs never wins and never learns |
| Neurons specialise — each learns a different feature | Result depends on initial weights and input order |
| Basis of vector quantisation and self-organising maps | Distance-based: sensitive to scaling of inputs |
| Compresses data: each input coded by its winner | Hard decision: one winner even for inputs between clusters |

**Remedies for dead neurons (one line each):** initialise weights from actual input samples; "leaky learning" (losers also move a little with a much smaller α); a "conscience" that handicaps neurons that win too often.

### 11. Applications
- **Clustering / data grouping** without labels (customer segmentation, document grouping).
- **Vector quantisation** for data compression (each input replaced by the index of its winner).
- **Feature detection** in the first layer of pattern classifiers.
- **Basis of** Kohonen self-organising maps and counterpropagation networks (outside this syllabus; one line only).
- **Image compression by vector quantisation:** each small block of pixels is replaced by the index of its winning neuron; only the index and the codebook (the weight vectors) are stored, so the image takes far less space.

### 12. Comparison: competitive vs Hebbian learning (always include)

| Basis | Hebbian | Competitive (WTA) |
|---|---|---|
| Type | Unsupervised | Unsupervised |
| Who learns | Every neuron, every input | Only the winner |
| Update | Δw = c·o·x | Δwₘ = α(x − wₘ) |
| Weight growth | Unbounded | Bounded (moves towards x, stays in input range) |
| Neurons learn | Similar things | Different things (specialise) |
| Result | Correlation / principal direction | Cluster centres |

### 13. Conclusion
- Competitive learning makes output neurons compete for each input; only the closest one (the winner) learns, by moving towards the input: Δwₘ = α(x − wₘ).
- It is unsupervised and turns a layer of neurons into cluster detectors, each weight vector ending at the centre of a cluster.
- Its main weaknesses — fixed number of clusters and dead neurons — are handled by careful initialisation or leaky learning; it is the basis of later self-organising networks.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "Explain the competitive (winner-take-all) learning rule with a neat diagram. Apply it to the given weights and inputs." [predicted]
(The real paper's Q7(a) [Pre-University 21-11-2026, Q7(a)] lists competitive (WTA) learning as one of five rules to compare; C2, C5 and C7 below are that part.)

*Page plan: Page 1: introduction, definition, Diagram 1 (competitive layer) · Page 2: choosing the winner, update rule, Diagram 2 (geometric view), algorithm · Page 3: worked numerical (three inputs) · Page 3½–4: advantages/limitations, comparison with Hebbian, conclusion.*

### C1. Introduction
Under the Hebbian rule every output neuron learns from every input, so all of them tend to learn the same thing. To make neurons **specialise**, they must **compete**: for each input only the most strongly responding neuron stays active, and only that **winner** learns. Over many inputs each neuron comes to represent one group of similar inputs, so the layer finds clusters without a teacher. Zurada calls this the **winner-take-all (WTA)** rule.

### C2. Definition
> [!note] Definition
> **Competitive learning** is an **unsupervised** rule in which the output neurons compete for each input x and only the **winner** m, the neuron whose weight vector is closest to x (largest wₘᵀx when weights are normalised), changes its weights: **Δwₘ = α (x − wₘ)**; **Δwᵢ = 0 for i ≠ m**. α (0 < α < 1) is the learning constant, usually reduced during training.

### C3. Diagram 1: competitive layer with lateral inhibition
> [!example] ✏️ Draw this
~~~
                     input vector x
           ┌────────────────┼────────────────┐
           ▼ w₁             ▼ w₂             ▼ w₃
        ┌─────┐  −ε      ┌─────┐  −ε      ┌─────┐
        │ Y₁  │◄────────►│ Y₂  │◄────────►│ Y₃  │   lateral inhibition
        └─────┘          └─────┘          └─────┘
           0                1                0      only the winner stays on
                            │
               w₂ ← w₂ + α(x − w₂)   (only the winner learns)
~~~
Every neuron receives x through its own weights. The inhibitory (−ε) links reduce each neuron by the others' activity until only the strongest remains active (MAXNET does this iteratively; with ε = 0.2, activations 0.6, 0.5, 0.2 become 0.2804, 0, 0 after six rounds). The output is therefore a 1-of-p code that names the cluster of the input.

### C4. Choosing the winner

| Test | Winner m | When valid |
|---|---|---|
| Minimum distance | ‖x − wₘ‖ is the smallest | Always (use in numericals) |
| Maximum net input | wₘᵀx is the largest | When all weight vectors have equal length |

They agree because ‖x − wᵢ‖² = ‖x‖² − 2wᵢᵀx + ‖wᵢ‖²: if every ‖wᵢ‖ is the same, the smallest distance belongs to the largest wᵢᵀx.

In the network the competition is run by **lateral inhibition (MAXNET)**: every unit repeatedly subtracts ε times the others' activations, aⱼ ← max(0, aⱼ − εΣ_{k≠j}aₖ), until only one unit stays positive. For the first input of the example, (0.5, 0.26) becomes (0.4019, 0) after three iterations with ε = 0.2, so Y₁ wins.

### C5. Update rule and Diagram 2
Winner: **wₘ(new) = wₘ(old) + α(x − wₘ(old)) = (1 − α)wₘ(old) + αx**. Losers: unchanged. The new weight is a weighted average of the old weight and the input, so it moves a fraction α of the way towards x.

> [!example] ✏️ Draw this (Diagram 2: geometric view)
~~~
      x₂
       │        ● x (input)
       │       ╱
       │      ◆ new w₁ = w₁ + α(x − w₁)
       │     ╱
       │    ○ old w₁ (winner, closest to x)
       │                        ○ w₂ (loser, unchanged)
       └──────────────────────────────────── x₁
   after many inputs each wᵢ sits at the centre of one cluster
~~~

**Algorithm.** (1) Initialise small random (normalised) weights, choose α. (2) Present x. (3) Find the winner by minimum distance. (4) Update only the winner. (5) Repeat for all inputs, reducing α. (6) Stop when the weights stop changing.

### C6. Worked numerical
**Given:** w₁ = [0.5, 0.5], w₂ = [0.9, 0.1], α = 0.5; inputs [0.2, 0.8], [0.8, 0.2], [0.1, 0.9] in order.
**Input 1 in full:** ‖x − w₁‖² = (0.2 − 0.5)² + (0.8 − 0.5)² = 0.09 + 0.09 = 0.18; ‖x − w₂‖² = (−0.7)² + (0.7)² = 0.98 → winner Y₁. w₁ = [0.5, 0.5] + 0.5 × [−0.3, 0.3] = **[0.35, 0.65]**.

| Input x | ‖x − w₁‖² | ‖x − w₂‖² | Winner | w₁ after | w₂ after |
|---|---|---|---|---|---|
| [0.2, 0.8] | 0.18 | 0.98 | Y₁ | [0.35, 0.65] | [0.9, 0.1] |
| [0.8, 0.2] | 0.405 | 0.02 | Y₂ | [0.35, 0.65] | [0.85, 0.15] |
| [0.1, 0.9] | 0.125 | 1.125 | Y₁ | **[0.225, 0.775]** | **[0.85, 0.15]** |

**Check:** for input 1 the dot-product test agrees: w₁ᵀx = 0.5 > w₂ᵀx = 0.26. After three inputs Y₁ has moved towards the "second component large" inputs and Y₂ towards the "first component large" input: two clusters found with no teacher.

### C7. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Finds clusters without labelled data | Number of clusters fixed in advance |
| Only one neuron updates per input (cheap) | Dead neurons: a neuron far from all inputs never wins |
| Neurons specialise on different features | Result depends on initial weights and input order |
| Basis of vector quantisation and Kohonen maps | Sensitive to scaling of inputs |

Remedy for dead neurons: initialise weights from real input samples, or let losers learn with a much smaller α ("leaky learning").

### C8. Comparison: Hebbian vs competitive

| Basis | Hebbian | Competitive (WTA) |
|---|---|---|
| Who learns | Every neuron | Only the winner |
| Update | Δw = c·o·x | Δwₘ = α(x − wₘ) |
| Weight growth | Unbounded | Bounded (moves towards x) |
| Result | Correlation direction | Cluster centres |

### C9. Conclusion
In competitive learning the neurons compete and only the closest one moves towards the input, Δwₘ = α(x − wₘ). Without any teacher, each weight vector ends at the centre of a cluster; dead neurons and the fixed number of clusters are its main limits.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker (about 200–250 words, one page): **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) What is the winner-take-all learning rule?
**Definition.** The **winner-take-all (WTA)** rule is an unsupervised competitive rule: for each input only the output neuron whose weight vector is closest to the input (the **winner** m) learns, by moving towards the input: **Δwₘ = α(x − wₘ)**; all other neurons keep their weights.

**Explanation.** Every neuron computes how well its weights match x. Lateral inhibition (or simply picking the minimum distance) leaves one neuron active. Its weight vector is pulled a fraction α of the way towards x, so it becomes an even better match for inputs like x. Repeated over many inputs, each neuron "owns" a region of the input space and its weight vector settles at that cluster's centre.

~~~
   x ──► distances ‖x − wᵢ‖ ──► smallest = winner m ──► wₘ ← wₘ + α(x − wₘ)
                                    others: no change
~~~

**Key points.**
- Unsupervised: no target is used.
- Only one neuron learns per input.
- Weights stay bounded because they move towards x.
- α is reduced during training so the weights settle.

**Example.** w₁ = [0.5, 0.5], w₂ = [0.9, 0.1], x = [0.2, 0.8], α = 0.5: distances² are 0.18 and 0.98, so Y₁ wins and w₁ = [0.35, 0.65]; w₂ is unchanged.

**Conclusion.** WTA turns a layer of neurons into cluster detectors, one cluster per neuron.

### (b) What is lateral inhibition?
**Definition.** **Lateral inhibition** is the mechanism in a competitive layer by which each neuron sends **inhibitory (negative) signals** to the other neurons of the same layer, so that the most strongly activated neuron suppresses the rest and only it stays active.

**Explanation.** Each neuron gets a positive self-connection and a small negative weight −ε to every other neuron. In each round every activation is reduced by ε times the sum of the others. Weak neurons fall to zero first; the strongest one survives. The MAXNET network repeats this until only one neuron is non-zero, which is how the winner is chosen in hardware or in a pure network form.

~~~
   Y₁ ◄──(−ε)──► Y₂ ◄──(−ε)──► Y₃
   each neuron: a(new) = f( a(old) − ε × Σ others ),  f(x) = max(0, x)
~~~

**Key points.**
- Connections lie within one layer (lateral), not between layers.
- Weights are negative (inhibitory).
- ε must be smaller than 1/(number of neurons) so the winner survives.
- It implements "winner-take-all" without a central controller.

**Example.** MAXNET with ε = 0.2 and starting activations (0.6, 0.5, 0.2): round 1 gives (0.46, 0.34, 0), round 2 (0.392, 0.248, 0), and by round 6 (0.2804, 0, 0). Only the neuron that started strongest is left active.

**Conclusion.** Lateral inhibition is the competition itself: it lets only the strongest neuron stay on.

### (c) What is a dead neuron in competitive learning?
**Definition.** A **dead neuron** is an output neuron whose initial weight vector lies far from all the input vectors, so it **never wins** a competition and therefore **never learns**; it wastes a cluster slot for the whole of training.

**Explanation.** In winner-take-all only the winner moves. If some neuron starts in an empty corner of the input space, every input is closer to some other neuron. Its weights never change, so it stays in that corner for ever. The network then has fewer useful clusters than neurons, and some real clusters may be merged into one.

~~~
   inputs: ● ● ●   ● ● ●            ○ dead neuron (far away, never closest)
          ○ w₁       ○ w₂            → never wins → never moves
~~~

| Remedy | How it helps |
|---|---|
| Initialise weights from real input samples | Every neuron starts near some data |
| Leaky learning | Losers also move a little (much smaller α) |
| Conscience mechanism | Neurons that win too often are handicapped |

**Key points.**
- Caused by poor initial weights.
- It reduces the number of clusters found.
- It is a weakness of hard winner-take-all, not of the update formula itself.

**Example.** With w₁ = [0.5, 0.5], w₂ = [0.9, 0.1] and a third neuron w₃ = [5, 5] on inputs inside the unit square, w₃ is never the closest, so it never updates.

**Conclusion.** Start the weights near the data, or let losers learn slightly, to avoid dead neurons.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Definition + architecture + three elements + winner tests + update with geometry + numerical + dead-neuron discussion fills 7–8 pages for a 14-marker.

## Check your understanding
1. Why can the "largest wᵀx" test pick the wrong winner when weight vectors have different lengths?
   *Hint:* Expand ‖x − w‖² = ‖x‖² − 2wᵀx + ‖w‖².
2. What would happen with α = 1? With α very close to 0?
   *Hint:* The new w is (1 − α)w + αx.
3. Why does a dead neuron stay dead for ever under pure winner-take-all?
   *Hint:* Who is allowed to update?

> [!tip] Remember (last-minute)
> - Neurons compete; **winner = closest wₘ to x** (or largest wᵀx if normalised).
> - **Δwₘ = α(x − wₘ)** for the winner only; losers unchanged. Unsupervised.
> - Lateral inhibition (−ε links, MAXNET) implements the competition.
> - Example: distances 0.18 vs 0.98 → Y₁ wins → **w₁ = [0.35, 0.65]**.
> - Weights end at cluster centres. Problem: dead neurons → leaky learning / sample initialisation.

---
Previous: [[NN-U3-05 Delta Learning Rule]] · Next: [[NN-U3-07 Backpropagation Network Architecture and Algorithm]] · [[NN-U3 - Quick Revision]]
