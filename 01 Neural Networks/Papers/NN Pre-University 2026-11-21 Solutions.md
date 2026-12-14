---
type: "paper-solution"
subject: "Neural Networks"
exam: "Pre-University Examination (Aug-Dec 2026), Gurugram University pattern"
paper_date: 2026-11-21
course: "PCC-CSIT-701 / PEC-IV-RA-701 Neural Network and Deep Learning"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
  - "past-paper"
---

# Neural Networks: Pre-University Paper (21-11-2026): Index and Answer Key

*Source: photographed question paper, Pre-University Examination, Dept. of CSIT/IOT, Dronacharya College of Engineering (Gurugram University), 21-11-2026, 70 marks, 3 h. Numericals computed and checked in Python.* · [[NN - Home]]

> [!important] What this paper tells us about the real exam
> - **Pattern:** Q1 = 7 × 2 marks (compulsory). Then 4 sections (one per unit), each "Qx OR Qy", and **every long question is split into (a) + (b) of 7 marks** (once 8 + 6). So the **7-mark answer (Part C of each topic note) is the format you'll actually write most**.
> - **Beyond the notes' scope (asked here):** ReLU (Q2b), vanishing gradient (Q6b), **CNN and RNN** (Q7b, CO4), **Hopfield storage capacity and spurious states** (Q9b), BAM energy *proof* (Q9a). The course title on the paper is "Neural Network and **Deep Learning**". These are now answered below.

## Paper at a glance

| Q | Unit | Topic | Type |
|---|---|---|---|
| Q1 a-g | All | 2-markers | Theory |
| Q2 / Q3 | I | Bio neuron mapping, activation functions / evolution & applications, general neuron model | Theory |
| Q4 / Q5 | II | MP design (numerical), Adaline (numerical) / Hebb AND (numerical), perceptron convergence | Numerical-heavy |
| Q6 / Q7 | III | BP derivation, BPN & momentum / learning-rule comparison, CNN & RNN | Derivation + theory |
| Q8 / Q9 | IV | Auto-associative (numerical), hetero-associative (numerical) / BAM energy proof, Hopfield capacity | Numerical + proof |

## Full answers (exam length)

| Part | Note | Length |
|---|---|---|
| Q1 (7 × 2 marks) | [[PU 2026-11-21 Q1 Short Answers]] | ~1 page each |
| Section A (Unit I) | [[PU 2026-11-21 Section A (Unit I)]] | Q2a, Q2b, Q3a, Q3b · ~3-3.5 pages each |
| Section B (Unit II) | [[PU 2026-11-21 Section B (Unit II)]] | Q4a, Q4b, Q5a, Q5b |
| Section C (Unit III) | [[PU 2026-11-21 Section C (Unit III)]] | Q6a (8), Q6b (6), Q7a, Q7b |
| Section D (Unit IV) | [[PU 2026-11-21 Section D (Unit IV)]] | Q8a, Q8b, Q9a, Q9b |

## Answer key (numericals)

| Q | Result |
|---|---|
| Q4(a) | Single M-P neuron w = (1, 1, −2), θ = 0; or two-layer: AND (θ = 2), NOT (w = −1, θ = 0), OR (θ = 1). All 8 rows verified |
| Q4(b) | After epoch 1: w₁ = 0.4285, w₂ = 0.4893, b = 0.3555, total E = 3.0971; all 4 patterns already correct |
| Q5(a) | (1,1,1) → (0,2,0) → (1,1,−1) → **(2, 2, −2)** |
| Q8(a) | W = sᵀs; missing → y_in [3,−3,3,−3], mistaken → [2,−2,2,−2]; both recall S |
| Q8(b) | W = [ [2,−2], [−2,2], [2,−2] ]; A1 → [6, −6] → B1 |
| Q9(a) | ΔE = −(net)·Δ(state) ≤ 0; E bounded below and states finite, so the network settles |

**Recommended choices if this repeats:** Section A either; **Section B: Q4** (two clean numericals, full marks possible); **Section C: Q6** if you can write the derivation, otherwise Q7 needs CNN/RNN; **Section D: Q8** (two short numericals).

---

