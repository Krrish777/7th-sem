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

> [!success] Write it from
> [[NN-U4-03 Auto-associative Memory Network]] Part 3 "PU Q8(a)" (definition, Fig 4-3, W = SᵀS), then the missing and mistaken tests in [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]] §4–§5.
>
> **Check:** W = SᵀS; missing [1, 0, 1, −1] → [3, −3, 3, −3]; mistaken [−1, −1, 1, −1] → [2, −2, 2, −2]; both recall S.

---

## Q8(b) Hetero-associative memory: A1 = [1, −1, 1] → B1 = [1, −1]; A2 = [−1, 1, −1] → B2 = [−1, 1] (7 marks)

> [!question] Q8(b) · 7 marks · CO6 (exact wording from the paper)
> Explain Hetero-Associative Memory. Given input-target training pairs: A1 = [1, −1, 1], B1 = [1, −1] and A2 = [−1, 1, −1], B2 = [−1, 1], compute the collective weight matrix W using the Hebbian/Outer product rule and test retrieval for input pattern A1.

> [!success] Write it from
> [[NN-U4-04 Hetero-associative Memory Network]] Part 3 "PU Q8(b)": definition, Fig 4-5, the outer-product formula, then §6 (both outer products, W, full substitution for A1).
>
> **Check:** W = [ [2, −2], [−2, 2], [2, −2] ]; A1·W = [6, −6] → [1, −1] = B1.

---

## Q9(a) Discrete BAM: architecture, energy function, proof of stability (7 marks)

> [!question] Q9(a) · 7 marks · CO6 (exact wording from the paper)
> Detail the architecture and energy function of a Discrete Bidirectional Associative Memory (BAM). Prove that the energy function E(X, Y) = −X W Yᵀ is monotonically non-increasing and guarantees bidirectional stability during iterative recall.

> [!success] Write it from
> [[NN-U4-06 Bidirectional Associative Memory]] Part 3 "PU Q9(a)": definition, Fig 4-6, storage, activation table, testing Steps 0–6, and §10 (energy E = −XWYᵀ and the stability argument).

---

## Q9(b) Storage capacity of Hopfield and associative memories; spurious states and safeguards (7 marks)

> [!question] Q9(b) · 7 marks · CO6 (exact wording from the paper)
> Discuss the theoretical storage capacity limits of Hopfield and Associative Memory Networks. What are Spurious States, and what algorithmic safeguards exist to prevent network convergence into local spurious energy minima?

> [!success] Write it from
> [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]] Part 3 "PU Q9(b)" (signal + crosstalk, capacity table, n − 1 proof), plus Hopfield's 0.15 n and spurious states from the Extras note [[NN-U4-07 Hopfield Network Storage Capacity and Spurious States]].

---
Previous: [[PU 2026-11-21 Section C (Unit III)]] · Back to [[NN Pre-University 2026-11-21 Solutions]] · [[NN - Home]]
