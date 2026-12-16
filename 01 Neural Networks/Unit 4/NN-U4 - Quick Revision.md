---
type: "quick-revision"
subject: "Neural Networks"
unit: 4
syllabus_topics:
  - "Associative Memory Networks: Auto associative and Hetero associative memory and their architecture"
  - "Training (insertion) and testing (Retrieval) algorithm using Hebb rule and Outer Product rule"
  - "Storage capacity"
  - "Testing of associative memory for missing and mistaken data"
  - "Bidirectional Associative memory"
priority: "High"
past_paper_count: 0
prof_notes: "Unit IV pp. 1–14"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# NN Unit 4 · Quick Revision: Associative Memory Networks

Back to [[NN - Home]] · Previous: [[NN-U3 - Quick Revision]]

> [!info] What this sheet is
> One-sheet summary of the professor's Unit IV notes (pp. 1–14), in the professor's notation: pairs **s:t**, p = 1 … P, input size **n**, output size **m**, **W = Σ sᵀ(p)t(p)**, Hebb rule with **no α**. Real-paper questions on this unit: T-11771 (2025) Q1(g), Q8(a), Q8(b), Q9(a), Q9(b) · T-11680 Q1(g), Q8, Q9(a), Q9(b) · Pre-University Q1(f), Q1(g), Q8(a), Q8(b), Q9.

**Syllabus:** *"Associative Memory Networks: Auto associative and Hetero associative memory and their architecture, Training (insertion) and testing (Retrieval) algorithm using Hebb rule and Outer Product rule, Storage capacity, Testing of associative memory for missing and mistaken data, Bidirectional Associative memory."*

## Unit IV as one story (read this first)

Every net in this unit stores patterns the same way and differs only in how it recalls:

```mermaid
flowchart LR
    A["STORE (all nets)<br/>W = Σ sᵀ(p) t(p)<br/>= Hebb rule, one shot"] --> B["Auto net<br/>t = s, n → n<br/>completes / cleans a pattern"]
    A --> C["Hetero net<br/>s → t, n → m<br/>one pass, one way"]
    C -->|"bounce back and forth<br/>W forward, Wᵀ back"| D["BAM<br/>X ⇄ Y until stable<br/>energy never rises"]
```

| Idea | One line | Applied-AI equivalent |
|---|---|---|
| Associative memory | Recall by content, not by address | Fuzzy key → value lookup |
| W = Σ sᵀt | Hebb / correlation rule for all weights at once ([[NN-U3-04 Correlation Learning Rule]]) | Sum of key-value outer products |
| Recall y = sign(xW) | Dot the cue with every stored key, weight the values | Hard, untrained ancestor of attention |
| Crosstalk | Interference from other stored patterns | Collisions between similar keys |
| Missing vs mistaken | 0 costs 1 unit of signal, a flip costs 2 | Masking vs label noise |
| BAM | Iterate x → y → x until fixed | Iterative denoising with an energy that guarantees stopping |

**Which note answers which question:** each topic note's **Part 3** names the sections for every real paper question (T-11680 Q8, Q9(a), Q9(b) · T-11771 Q8(a), Q8(b), Q9(a), Q9(b) · PU Q8(a), Q8(b), Q9(a), Q9(b)). The solved-paper notes point there.

## Unit map
~~~
                              UNIT IV
     ┌──────────────┬───────────────┬───────────────┬──────────────┐
  CONCEPT (p1)   TRAINING (pp2–4)  AUTO / HETERO    CAPACITY &      BAM (pp9–14)
  CAM, data      Hebb Steps 0–4    (pp5–8)          NOISY TESTS     typed: storage,
  correlator,    outer products    arch, flowchart, (not in prof    testing, retrieval
  auto vs hetero W = Σ sᵀt         train, test      notes; asked)   textbook: discrete,
  Hamming dist.                                                     weights, activations,
  FF vs iterative                                                   testing, continuous
~~~

## 1. Associative memory → [[NN-U4-01 Associative Memory and Its Types]]
- Stores patterns; a **key pattern** recalls the stored pattern that **closely resembles or relates** to it.
- **Content-addressable memory (CAM)** vs address-addressable memory; matrix memory; **data correlator**; **parallel search**; stored patterns must be **unique** (else address ambiguous). Fig 4-1: input data bus → CAM matrix → output data, Match/No match.
- Two types, both **single-layer**, storing s:t pairs: **auto** (t = s) and **hetero** (t ≠ s).
- **Hamming distance** = number of mismatched components: Σ|xᵢ − xᵢ′| (binary), **½**Σ|xᵢ − xᵢ′| (bipolar).
- Architecture: **feed-forward** (one pass) or **iterative/recurrent** (closed loop).

## 2. Training: Hebb rule and outer products → [[NN-U4-02 Hebb Rule and Outer Product Training]]
- **Hebb rule:** Step 0 wᵢⱼ = 0 · Step 1 for each s:t · Step 2 xᵢ = sᵢ · Step 3 yⱼ = tⱼ · Step 4 **wᵢⱼ(new) = wᵢⱼ(old) + xᵢyⱼ**. Binary or bipolar. Flowchart Fig 4-2.
- **Outer products:** sᵀ (n × 1) · t (1 × m) = n × m matrix of sᵢtⱼ; **W = Σₚ sᵀ(p)t(p)**; same W as the Hebb rule. Delta rule can also be used.
- Example (Pre-University Q8(b)): A1 = [1, −1, 1] → B1 = [1, −1], A2 = [−1, 1, −1] → B2 = [−1, 1] ⇒ **W = [ [2, −2], [−2, 2], [2, −2] ]**.

## 3. Autoassociative net → [[NN-U4-03 Auto-associative Memory Network]]
- Training input = target; weights = "**storing of vectors**"; recalls from noisy input; needs output-noise suppression.
- **Diagonal can be set to 0** (no self-connection) → better generalization; suits iterative nets and delta rule.
- Fig 4-3: n input, n output units, fully connected. Flowchart Fig 4-4: nested i, j loops.
- Training: Hebb Steps 0–4 with yⱼ = sⱼ; **W = Σ sᵀ(p)s(p)**.
- Testing: y_inj = Σ xᵢwᵢⱼ; **yⱼ = +1 if y_inj > 0, −1 if ≤ 0**; "known" vector if output = a stored vector.
- Applications: speech processing, image processing, pattern classification.

## 4. Heteroassociative net → [[NN-U4-04 Hetero-associative Memory Network]]
- Input ≠ target; pairs (s(p), t(p)); s has n, t has m components; Hebb or delta rule.
- Fig 4-5: n input, m output units; layers not correlated; training = Hebb rule.
- Testing: y_inj = Σ xᵢwᵢⱼ; **yⱼ = 1 (> 0), 0 (= 0), −1 (< 0)**; binary responses: 1 if ≥ 0, else 0.
- **Not an iterative network.** Example: A1·W = [6, −6] → B1.

## 5. Storage capacity and missing/mistaken data → [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]]
*(Asked in T-11771 Q8(b), Q9(a); the prof gives only the BAM limit.)*
- Recall: **xW = signal + crosstalk**; orthogonal patterns → zero crosstalk.
- Capacity: auto (zero diagonal) **n − 1 orthogonal** patterns; hetero up to n orthogonal inputs; **BAM ≤ neurons in the smaller layer (prof)**; correlated patterns → much less.
- **Missing → 0; mistaken → sign flipped.** One stored pattern: **x·s = n − missing − 2 × mistaken**, recall while > 0.

| Test (S = [1, −1, 1, −1], W = sᵀs) | y_in | Result |
|---|---|---|
| missing [1, 0, 1, −1] | [3, −3, 3, −3] | S ✔ |
| mistaken [−1, −1, 1, −1] | [2, −2, 2, −2] | S ✔ |
| 2 mistakes [−1, 1, 1, −1] | [0, 0, 0, 0] | ✘ |

## 6. BAM → [[NN-U4-06 Bidirectional Associative Memory]]
- **Kosko 1988**; **recurrent heteroassociative**; two layers X (n), Y (m); recall **both ways**: W for X → Y, **Wᵀ** for Y → X; iterate to **equilibrium**.
- Typed notes: storage **W = Σ XₘYₘᵀ**; testing Yₘ = sign(WᵀXₘ), Xₘ = sign(WYₘ); retrieval X(0) = X, Y(p) = sign[WᵀX(p)], X(p + 1) = sign[WY(p)] until unchanged.
- Limitations: associations ≤ smaller layer; may not give the closest association.
- Weights: binary **wᵢⱼ = Σ[2sᵢ(p) − 1][2tⱼ(p) − 1]**; bipolar **wᵢⱼ = Σ sᵢ(p)tⱼ(p)**; W always bipolar; bipolar coding performs better.
- Activation (bipolar): 1 if net > θ, **unchanged** if = θ, −1 if < θ (binary: threshold 0, output 0). Signals go one way at a time.
- Testing Steps 0–6: init weights and zero activations → set X (and Y) → while not converged: update Y (y_inj = Σ xᵢwᵢⱼ), update X (x_ini = Σ yⱼwᵢⱼ) → stop at equilibrium.
- **Continuous BAM:** logistic sigmoid 1/(1 + e^(−y_inj)) or 2/(1 + e^(−y_inj)) − 1; net input y_inj = bⱼ + Σ xᵢwᵢⱼ; high gain → acts like discrete BAM.

~~~
✏️ Draw this — BAM recall loop
   X(0) ──W──► Y(0) ──Wᵀ──► X(1) ──W──► Y(1) ──Wᵀ──► … until X, Y unchanged
Label: forward with W, backward with Wᵀ, stop at equilibrium.
~~~

> [!tip] Remember
> - CAM, data correlator, parallel search; HD with ½ for bipolar.
> - Hebb: w = 0, x = s, y = t, w += xᵢyⱼ · outer products W = Σ sᵀ(p)t(p).
> - Auto test: +1 (> 0) / −1 (≤ 0) · hetero test: 1 / 0 / −1, not iterative.
> - Capacity n − 1 (auto, orthogonal), BAM ≤ smaller layer; missing = 0, mistaken = flipped; mistake costs 2.
> - BAM: Kosko 1988, W and Wᵀ, binary weights via 2s − 1, threshold tie → keep previous output.
