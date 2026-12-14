---
type: "paper-solution"
subject: "Neural Networks"
paper_date: 2026-11-21
section: "Section B (Unit II)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
  - "past-paper"
---

# PU 2026-11-21 · Section B (Unit II): Q4 or Q5

[[NN Pre-University 2026-11-21 Solutions]] · [[NN - Home]]

**How to use this file.** Attempt **either Q4 or Q5** (each = (a) 7 marks + (b) 7 marks). **Recommended: Q4** (two clean numericals, full marks possible). Every 7-mark answer is built to fill **3 to 3.5 pages**. In numericals, write the given data, the formulas, at least one full substitution per row type, the full table, the boxed answer and the verification, exactly as below. All numbers were computed in Python.

---

## Q4(a) M-P model for Y = (X1 AND X2) OR (NOT X3) (7 marks)

> [!question] Q4(a) · 7 marks · CO2, CO5 (exact wording from the paper)
> Design a McCulloch-Pitts (M-P) neural model to realize the logic function Y = (X1 AND X2) OR (NOT X3) using binary inputs. Determine the suitable weights, threshold (θ), and verify the truth table.

*Page plan: Page 1: introduction, definition, Diagram 1 (M-P neuron), firing rule, design method · Page 2: truth table, Method 1 (two-layer network) with Diagram 2 and gate checks · Page 3: Method 2 (single neuron) with the weight derivation · Page 3½: verification table, features, comparison, conclusion.*

### 1. Introduction
The McCulloch-Pitts (M-P) neuron (1943) was the first mathematical model of a neuron. It has no learning: the designer chooses the weights and threshold by analysing the truth table. Any logic function can be built from M-P neurons, either gate by gate or, when the function is linearly separable, with one neuron.

### 2. Definition
> [!note] Definition
> The **M-P neuron** is a binary threshold unit: inputs xᵢ ∈ {0, 1}, fixed weights (excitatory positive, inhibitory negative), net input **y_in = Σxᵢwᵢ**, and output **y = 1 if y_in ≥ θ, else 0**, where θ is the threshold.

### 3. Diagram 1: M-P neuron
> [!example] Draw this
~~~
  x₁ ──(+w)──┐   excitatory
  x₂ ──(+w)──┼──► [ y_in = Σxᵢwᵢ ] ──► [ y = 1 if y_in ≥ θ ] ──► y
  x₃ ──(−p)──┘   inhibitory              (else 0)
~~~

**M-P neuron recap.** Binary inputs, fixed weights (excitatory positive, inhibitory negative), no learning; output y = 1 if y_in = Σxᵢwᵢ ≥ θ, else 0.

### 4. Design method
1. Write the truth table of the function.
2. Split it into basic gates (AND, OR, NOT), or test whether one line separates the 1s from the 0s.
3. Choose weights and θ for each neuron so that every row gives the right output.
4. Verify all rows.

### 5. Truth table of the required function

| X1 | X2 | X3 | X1 AND X2 | NOT X3 | Y |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 1 | **1** |
| 0 | 0 | 1 | 0 | 0 | **0** |
| 0 | 1 | 0 | 0 | 1 | **1** |
| 0 | 1 | 1 | 0 | 0 | **0** |
| 1 | 0 | 0 | 0 | 1 | **1** |
| 1 | 0 | 1 | 0 | 0 | **0** |
| 1 | 1 | 0 | 1 | 1 | **1** |
| 1 | 1 | 1 | 1 | 0 | **1** |

### 6. Method 1: two-layer M-P network (the standard textbook design)
Build each part from a basic gate, then combine.
> [!example] Draw this (Diagram 2)
~~~
 X1 ──(+1)──┐
            ├──► [Z1: θ=2] ──(+1)──┐
 X2 ──(+1)──┘    (AND)             ├──► [Y: θ=1] ──► Y
                                   │     (OR)
 X3 ──(−1)─────► [Z2: θ=0] ──(+1)──┘
                 (NOT)
~~~
- **Z1 = X1 AND X2:** w = (1, 1), θ = 2 → fires only when both are 1 (net 2).
- **Z2 = NOT X3:** inhibitory weight −1, θ = 0 → net = 0 ≥ 0 when X3 = 0 (fires), net = −1 < 0 when X3 = 1 (doesn't).
- **Y = Z1 OR Z2:** w = (1, 1), θ = 1 → fires if either is 1.

**Gate checks.**

| Gate | Inputs | Net input | Output |
|---|---|---|---|
| Z1 = X1 AND X2 (w = 1, 1; θ = 2) | (0,0), (0,1), (1,0), (1,1) | 0, 1, 1, 2 | 0, 0, 0, 1 |
| Z2 = NOT X3 (w = −1; θ = 0) | X3 = 0, 1 | 0, −1 | 1, 0 |
| Y = Z1 OR Z2 (w = 1, 1; θ = 1) | (0,0), (0,1), (1,0), (1,1) | 0, 1, 1, 2 | 0, 1, 1, 1 |

### 7. Method 2: a single M-P neuron
Choose w₁ = 1, w₂ = 1, w₃ = −2, θ = 0. Why these work: when X3 = 0 the net is X1 + X2 ≥ 0, so it always fires (the NOT X3 part). When X3 = 1 the net is X1 + X2 − 2, which reaches 0 only when X1 = X2 = 1 (the AND part). Note θ must be ≤ 0 here, because input (0, 0, 0) must give Y = 1 and its net is always 0.

**How w₃ is found (write the inequalities).** Keep w₁ = w₂ = 1 and θ = 0, and read the X3 = 1 rows:
- (1, 1, 1) → Y = 1: 2 + w₃ ≥ 0, so w₃ ≥ −2.
- (0, 1, 1) and (1, 0, 1) → Y = 0: 1 + w₃ < 0, so w₃ < −1.
- (0, 0, 1) → Y = 0: w₃ < 0.
- Together: −2 ≤ w₃ < −1, so the integer choice is **w₃ = −2** (checked: −1 and −3 each fail some row).
- Margin for θ: the rows with Y = 1 have net ≥ 0 and the rows with Y = 0 have net ≤ −1, so any θ with −1 < θ ≤ 0 also works; θ = 0 is the natural choice.

> [!example] Draw this (Diagram 3)
~~~
  X1 ──(+1)──┐
  X2 ──(+1)──┼──► [ y_in = X1 + X2 − 2·X3 ] ──► [ θ = 0 ] ──► Y
  X3 ──(−2)──┘
~~~

### 8. Verification (both designs)

| X1 X2 X3 | Single neuron net = x₁ + x₂ − 2x₃ | y (θ=0) | Z1 | Z2 | Two-layer Y | Target |
|---|---|---|---|---|---|---|
| 0 0 0 | 0 | 1 | 0 | 1 | 1 | 1 ✓ |
| 0 0 1 | −2 | 0 | 0 | 0 | 0 | 0 ✓ |
| 0 1 0 | 1 | 1 | 0 | 1 | 1 | 1 ✓ |
| 0 1 1 | −1 | 0 | 0 | 0 | 0 | 0 ✓ |
| 1 0 0 | 1 | 1 | 0 | 1 | 1 | 1 ✓ |
| 1 0 1 | −1 | 0 | 0 | 0 | 0 | 0 ✓ |
| 1 1 0 | 2 | 1 | 1 | 1 | 1 | 1 ✓ |
| 1 1 1 | 0 | 1 | 1 | 0 | 1 | 1 ✓ |

> [!success] Answer
> **Single neuron:** w₁ = 1, w₂ = 1, w₃ = −2, θ = 0. **Two-layer:** Z1 = AND (1, 1; θ = 2), Z2 = NOT (−1; θ = 0), Y = OR (1, 1; θ = 1). All 8 rows match.

### 9. Features and limitations of the M-P design

| Features | Limitations |
|---|---|
| Simple threshold logic; any Boolean function can be built | Weights fixed by hand; no learning |
| Inhibitory weights give NOT | Binary inputs and outputs only |
| One neuron suffices for linearly separable functions | Non-separable functions (e.g. XOR) need two layers |

**Applications:** logic-gate design, early models of neural computation, the basis of the perceptron.

### 10. Comparison: single-neuron vs two-layer design

| Basis | Single neuron | Two-layer network |
|---|---|---|
| Neurons | 1 | 3 (Z1, Z2, Y) |
| Design effort | Must solve inequalities | Mechanical: one gate per part |
| Works for any function? | Only linearly separable | Yes (any Boolean function) |
| Speed | One step | Two steps |

### 11. Conclusion
All 8 rows match. The function is linearly separable, so one M-P neuron with an inhibitory weight on X3 suffices; the two-layer version shows the gate-by-gate design method.

---

## Q4(b) Adaline for bipolar OR, first epoch (w₁ = w₂ = b = 0.1, η = 0.2) (7 marks)

> [!question] Q4(b) · 7 marks · CO2 (exact wording from the paper)
> Design and train an Adaptive Linear Neuron (Adaline) network using the Delta rule (Least Mean Squares - LMS algorithm) to realize the bipolar OR function. Perform training for the first epoch starting with initial weights w1 = 0.1, w2 = 0.1, bias b = 0.1, and learning rate η = 0.2.

*Page plan: Page 1: introduction, definition, Diagram 1 (architecture), delta rule with derivation · Page 2: algorithm, Diagram 2 (flowchart), given data and formulas, row-by-row substitution · Page 3: epoch table, boxed answer, verification · Page 3½: error trend, characteristics, comparison, conclusion.*

### 1. Introduction
Adaline (ADAptive LINear Element, Widrow & Hoff, 1960) is a single neuron with bipolar inputs and output whose weights are trained by the delta (LMS) rule. Unlike the perceptron, it measures the error on the net input before the threshold, so every pattern moves the weights in proportion to how wrong the net input is.

### 2. Definition
> [!note] Definition
> **Adaline** is a single-layer network with one linear output unit, a bias and bipolar data. In training, its output is the net input itself, **y_in = b + Σxᵢwᵢ**, and the weights are changed by the **delta rule** to minimise the squared error **E = (t − y_in)²**. In testing, the output is **y = sign(y_in)**.

### 3. Diagram 1: architecture
> [!example] Draw this
~~~
  x₁ ──w₁──┐
  x₂ ──w₂──┼──► y_in = b + x₁w₁ + x₂w₂ ──► (training uses y_in directly; testing: y = sign(y_in))
  1  ──b───┘                 │
                             ▼
                 error (t − y_in) ──► adjusts w and b
~~~

### 4. Delta / LMS rule and where it comes from
**Delta / LMS rule:** wᵢ(new) = wᵢ(old) + η (t − y_in) xᵢ ; b(new) = b(old) + η (t − y_in). Error for a pattern E = (t − y_in)².
**Derivation (4 lines).** E = (t − y_in)² → ∂E/∂wᵢ = −2(t − y_in)xᵢ → gradient descent Δwᵢ = −η′ ∂E/∂wᵢ = 2η′(t − y_in)xᵢ → write η = 2η′: **Δwᵢ = η (t − y_in) xᵢ**. A big error gives a big correction, zero error gives none.

### 5. Training algorithm
**Algorithm:** (1) initialise small weights, set η; (2) for each pattern compute y_in; (3) update w and b by the delta rule; (4) sum E over the epoch; (5) repeat epochs until the change in weights (or E) is below a tolerance.

> [!example] Draw this (Diagram 2: flowchart)
~~~
  START → initialise w, b, η → ┌─► next pattern (x, t)
                               │      ▼
                               │   y_in = b + Σxᵢwᵢ
                               │      ▼
                               │   w += η(t − y_in)x ; b += η(t − y_in)
                               │      ▼
                               └── more patterns? ── no ──► E small / Δw small? ── yes ──► STOP
                                                                   │ no
                                                                   └──► next epoch
~~~

### 6. Given data and formulas
**Training data (bipolar OR):** (1,1)→1, (1,−1)→1, (−1,1)→1, (−1,−1)→−1.
Initial w₁ = w₂ = b = 0.1, η = 0.2.

| Quantity | Formula | Meaning |
|---|---|---|
| Net input | y_in = b + x₁w₁ + x₂w₂ | Adaline's output during training |
| Error | t − y_in | How far the net input is from the target |
| Weight change | Δwᵢ = η (t − y_in) xᵢ | Step against the error gradient |
| Bias change | Δb = η (t − y_in) | Bias input is always 1 |
| Pattern error | E = (t − y_in)² | Squared error to be minimised |

### 7. Row-by-row working
- **Pattern 1, x = (1, 1), t = 1.** Sample step (row 1): y_in = 0.1 + 1(0.1) + 1(0.1) = 0.3; Δw₁ = 0.2 × 0.7 × 1 = 0.14; w₁ = 0.1 + 0.14 = 0.24. Likewise Δw₂ = 0.14, Δb = 0.14 → w₂ = b = 0.24. E = 0.7² = 0.49.
- **Pattern 2, x = (1, −1), t = 1.** y_in = 0.24 + 0.24 − 0.24 = 0.24; t − y_in = 0.76; Δw₁ = 0.2 × 0.76 × 1 = 0.152; Δw₂ = 0.2 × 0.76 × (−1) = −0.152; Δb = 0.152 → w = (0.392, 0.088), b = 0.392. E = 0.5776. (A negative input reverses the direction of its weight change.)
- **Pattern 3, x = (−1, 1), t = 1.** y_in = 0.392 − 0.392 + 0.088 = 0.088; t − y_in = 0.912; Δw₁ = −0.1824, Δw₂ = 0.1824, Δb = 0.1824 → w = (0.2096, 0.2704), b = 0.5744. E = 0.8317.
- **Pattern 4, x = (−1, −1), t = −1.** y_in = 0.5744 − 0.2096 − 0.2704 = 0.0944; t − y_in = −1.0944; Δw₁ = 0.2 × (−1.0944) × (−1) = 0.2189 = Δw₂; Δb = −0.2189 → w = (0.4285, 0.4893), b = 0.3555. E = 1.1977.

### 8. Epoch 1 table

| x₁ | x₂ | t | y_in | t − y_in | Δw₁ | Δw₂ | Δb | w₁ | w₂ | b | E = (t − y_in)² |
|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | 0.1 | 0.1 | 0.1 | |
| 1 | 1 | 1 | 0.3000 | 0.7000 | 0.1400 | 0.1400 | 0.1400 | 0.2400 | 0.2400 | 0.2400 | 0.4900 |
| 1 | −1 | 1 | 0.2400 | 0.7600 | 0.1520 | −0.1520 | 0.1520 | 0.3920 | 0.0880 | 0.3920 | 0.5776 |
| −1 | 1 | 1 | 0.0880 | 0.9120 | −0.1824 | 0.1824 | 0.1824 | 0.2096 | 0.2704 | 0.5744 | 0.8317 |
| −1 | −1 | −1 | 0.0944 | −1.0944 | 0.2189 | 0.2189 | −0.2189 | 0.4285 | 0.4893 | 0.3555 | 1.1977 |

> [!success] Answer
> **After epoch 1:** w₁ = 0.4285, w₂ = 0.4893, b = 0.3555; **total squared error E = 3.0971** (0.4900 + 0.5776 + 0.8317 + 1.1977), i.e. mean squared error 3.0971/4 ≈ 0.7743.

### 9. Verification (test with the final weights)
**Check with sign(y_in):** (1,1): 1.2733 → 1 ✓; (1,−1): 0.2947 → 1 ✓; (−1,1): 0.4163 → 1 ✓; (−1,−1): −0.5623 → −1 ✓. All four are already classified correctly, but E is still large, so Adaline keeps training: its goal is to minimise squared error, which drives the weights towards the least-squares solution w₁ = w₂ = b = 0.5 (minimum E = 1); with η = 0.2 they settle close to it (see the note below).

**Error trend (computed).** Epoch 2 gives E = 1.9208, with w = (0.5282, 0.6012), b = 0.4504, so the error falls from 3.0971 to 1.9208.

> [!note] Fine print on η = 0.2
> Because the weights change after every pattern and η = 0.2 is fairly large, the end-of-epoch weights settle at about (0.5714, 0.6429, 0.5000) and the in-epoch E at about 2.04, close to but not exactly the least-squares point. With a small η (0.02) they reach about (0.50, 0.51, 0.50) with E ≈ 1.06. In the exam, "E decreases and approaches its minimum" is enough.

### 10. Characteristics of Adaline
1. Single linear unit with bias; bipolar inputs and targets.
2. Identity activation in training, bipolar step in testing.
3. Updates on every pattern (unless the error is exactly 0).
4. Converges near the least-squares solution when η is small, even for non-separable data.
5. Basis of backpropagation (gradient descent on squared error).

**Advantages and limitations.**

| Advantages | Limitations |
|---|---|
| Uses the size of the error → smoother learning | Still one straight line: no XOR |
| Minimises a clear cost (squared error) | η must be chosen carefully |
| Settles to a best fit even on non-separable data | Least squared error ≠ fewest misclassifications |

**Applications:** adaptive noise and echo cancellation, adaptive equalisers in modems, signal prediction.

### 11. Comparison: perceptron vs Adaline

| Basis | Perceptron | Adaline |
|---|---|---|
| Error used | t − y (after step) | **t − y_in (before step)** |
| Updates when | Only when wrong | Every pattern |
| What it minimises | Number of errors (no explicit cost) | Squared error |
| Non-separable data | Never converges | Settles at a best fit |
| Inventor | Rosenblatt, 1958 | Widrow & Hoff, 1960 |

### 12. Conclusion
After one epoch the Adaline already classifies bipolar OR correctly (w₁ = 0.4285, w₂ = 0.4893, b = 0.3555, E = 3.0971), and further epochs keep lowering the squared error towards its minimum.

---

## Q5(a) Hebb network: architecture, algorithm, bipolar AND (7 marks)

> [!question] Q5(a) · 7 marks · CO2, CO3 (exact wording from the paper)
> Explain the architecture, training, and testing algorithm of a Hebbian Neural Network. Train a Hebb network to implement a bipolar logical AND function with inputs X1, X2 ∈ {+1, −1} and target Y ∈ {+1, −1}. Show the step-by-step weight updates across all four input patterns.

*Page plan: Page 1: introduction, definition, Diagram 1 (architecture), Hebb rule · Page 2: training algorithm, Diagram 2 (flowchart), testing algorithm, why bipolar · Page 3: given data, row-by-row working, training table, boxed answer · Page 3½: testing table, Diagram 3 (decision line), characteristics, comparison, conclusion.*

### 1. Introduction
Donald Hebb (1949) proposed that learning in the brain happens by strengthening the connection between two neurons that are active at the same time. The Hebb network applies this idea to a single-layer net: it is the simplest learning network, trained in one pass with no error calculation.

### 2. Definition
> [!note] Definition
> **Hebb rule:** "when two connected neurons are active together, strengthen the connection" (Hebb, 1949): **Δwᵢ = xᵢ y**, Δb = y (with y = t during training). A **Hebb network** is a single-layer network trained with this rule.

### 3. Diagram 1: architecture
**Architecture:** single layer; n input units plus a bias unit, connected to one output unit. No hidden layer.
> [!example] Draw this
~~~
  x₁ ──w₁──┐
  x₂ ──w₂──┼──► [ y ] ──► output
  1  ──b───┘
~~~

### 4. Training algorithm
**Training algorithm.** Step 0: set all weights and bias to 0. Step 1: for each training pair s : t do steps 2-4. Step 2: set xᵢ = sᵢ. Step 3: set y = t. Step 4: wᵢ(new) = wᵢ(old) + xᵢy; b(new) = b(old) + y. (One pass through the data.)

> [!example] Draw this (Diagram 2: flowchart)
~~~
  START → w = 0, b = 0 → any pair s:t left? ── no ──► STOP
                              │ yes
                              ▼
                     xᵢ = sᵢ ; y = t
                              ▼
                 wᵢ += xᵢy ; b += y ──► back to "any pair left?"
~~~

### 5. Testing algorithm
**Testing algorithm.** For each input compute y_in = b + Σxᵢwᵢ; output y = 1 if y_in ≥ 0, else −1 (bipolar step).

### 6. Why bipolar data
**Why bipolar:** with binary data, a target of 0 gives Δw = x·0 = 0, so patterns with target 0 teach nothing. Bipolar targets of −1 do change weights. A zero input also gives Δwᵢ = 0, so binary inputs waste information too. With binary AND the net learns only from (1, 1) and ends at w = (1, 1), b = 1, which gives y_in = 1, 2, 2, 3 (all positive) for the four inputs: three rows wrong.

### 7. Given data and formulas
Bipolar AND: (1, 1) → 1; (1, −1) → −1; (−1, 1) → −1; (−1, −1) → −1. Start w₁ = w₂ = b = 0.
Formulas: Δw₁ = x₁t, Δw₂ = x₂t, Δb = t; w(new) = w(old) + Δw.

### 8. Row-by-row working
- **Pattern 1 (1, 1), t = 1:** Δw = (1·1, 1·1) = (1, 1), Δb = 1 → w = (0 + 1, 0 + 1) = (1, 1), b = 0 + 1 = 1.
- **Pattern 2 (1, −1), t = −1:** Δw = (1·(−1), (−1)·(−1)) = (−1, 1), Δb = −1 → w = (0, 2), b = 0.
- **Pattern 3 (−1, 1), t = −1:** Δw = (1, −1), Δb = −1 → w = (1, 1), b = −1.
- **Pattern 4 (−1, −1), t = −1:** Δw = (1, 1), Δb = −1 → w = (2, 2), b = −2.

**Bipolar AND training**

| x₁ | x₂ | b input | t | Δw₁ = x₁t | Δw₂ = x₂t | Δb = t | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | 0 | 0 | 0 |
| 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 1 | −1 | 1 | −1 | −1 | 1 | −1 | 0 | 2 | 0 |
| −1 | 1 | 1 | −1 | 1 | −1 | −1 | 1 | 1 | −1 |
| −1 | −1 | 1 | −1 | 1 | 1 | −1 | **2** | **2** | **−2** |

> [!success] Answer
> **Final weights:** w₁ = 2, w₂ = 2, b = −2. Decision line: 2x₁ + 2x₂ − 2 = 0, i.e. x₂ = 1 − x₁.

### 9. Testing (verification)

| x₁ | x₂ | y_in = −2 + 2x₁ + 2x₂ | y | Target |
|---|---|---|---|---|
| 1 | 1 | 2 | 1 | 1 ✓ |
| 1 | −1 | −2 | −1 | −1 ✓ |
| −1 | 1 | −2 | −1 | −1 ✓ |
| −1 | −1 | −6 | −1 | −1 ✓ |

The network implements bipolar AND.

> [!example] Draw this (Diagram 3: decision line)
~~~
  x₂
  +1 ┤ (−1,+1) −  \      (+1,+1) +
     │              \     line x₁ + x₂ = 1 (from 2x₁ + 2x₂ − 2 = 0)
  −1 ┤ (−1,−1) −      \  (+1,−1) −
     └──────────────────────────── x₁
~~~

### 10. Characteristics of the Hebb network
1. Single layer of weights; one output unit.
2. No error is computed: weights change for every pattern, right or wrong.
3. One epoch; no learning rate; weights start at zero.
4. Correlation learning: w = Σ x·t, so the order of patterns does not matter.
5. Local: each weight uses only its own input and the output.

**Advantages and limitations.**

| Advantages | Limitations |
|---|---|
| Very simple; one pass over the data | No error correction |
| Biologically motivated | Fails with binary data |
| No learning rate to tune | No convergence guarantee; XOR weights cancel to 0 |
| Basis of associative memory (Unit IV) | Weights can grow without bound |

### 11. Comparison: MP vs Hebb vs perceptron

| Basis | MP neuron | Hebb network | Perceptron |
|---|---|---|---|
| Weights | Fixed by design | Learned | Learned |
| Rule | None | Δw = x·t | Δw = η·t·x (only if wrong) |
| Uses error? | No | No | Yes |
| Data | Binary | Bipolar | Binary / bipolar |
| Epochs | None | One | Until no change |

### 12. Conclusion
In one pass the Hebb rule gives w₁ = 2, w₂ = 2, b = −2, which classifies all four bipolar AND patterns correctly. The rule is simple and local, but it needs bipolar data and cannot learn non-separable functions.

---

## Q5(b) Single-layer perceptron: architecture, convergence theorem, algorithm, decision boundary (7 marks)

> [!question] Q5(b) · 7 marks · CO2, CO3 (exact wording from the paper)
> Detail the architecture and convergence theorem of the Single-Layer Perceptron. Formulate the Perceptron weight update algorithm for linearly separable patterns and show how decision boundaries are formed in 2D space.

*Page plan: Page 1: introduction, definition, Diagram 1 (architecture), activation · Page 2: training algorithm, Diagram 2 (flowchart), convergence theorem and proof sketch · Page 3: decision boundary, Diagram 3, worked example table · Page 3½: characteristics, comparison, conclusion.*

### 1. Introduction
The perceptron (Rosenblatt, 1958) was the first neural network that could learn from examples. It adds error-correction learning to the threshold neuron: the weights change only when the output is wrong, and for linearly separable data this is guaranteed to stop at a correct solution.

### 2. Definition
> [!note] Definition
> A **single-layer perceptron** is a network with one layer of adjustable weights connecting the inputs (plus a bias) to threshold output units. Its weights are trained by the **perceptron learning rule**: if y ≠ t, wᵢ(new) = wᵢ(old) + η t xᵢ and b(new) = b(old) + η t.

### 3. Diagram 1: architecture
> [!example] Draw this
~~~
  SENSORY (input)        ASSOCIATOR           RESPONSE (output)
   x₁ ──┐                                    
   x₂ ──┼──(fixed weights)──► features ──(w, trainable)──► [Σ + b] ──► step ──► y ∈ {−1,0,+1}
   xₙ ──┘
~~~
- **Sensory (S) units:** receive the input (e.g. pixels of a retina).
- **Associator (A) units:** fixed, random connections that extract features.
- **Response (R) unit:** weighted sum of features plus bias, then a step function.
Only the weights to the output unit are trained. Activation (with threshold θ): y = 1 if y_in > θ; 0 if −θ ≤ y_in ≤ θ; −1 if y_in < −θ.

### 4. Training algorithm
1. Initialise weights and bias (0 or small), set learning rate η (0 < η ≤ 1) and θ.
2. For each training pair (x, t): compute y_in = b + Σxᵢwᵢ and y = f(y_in).
3. If y ≠ t: wᵢ(new) = wᵢ(old) + η t xᵢ ; b(new) = b(old) + η t. If y = t, no change.
4. Repeat epochs until an entire epoch produces no weight change.

> [!example] Draw this (Diagram 2: flowchart)
~~~
  START → initialise w, b, η, θ → next (x, t) → y_in = b + Σxᵢwᵢ → y = f(y_in)
                                      ▲                                  │
                                      │                     y ≠ t ? ──yes──► w += ηtx ; b += ηt
                                      │                        │ no                  │
                                      └──── more patterns ◄────┴─────────────────────┘
          end of epoch: any weight changed? ── yes ──► next epoch ;  no ──► STOP
~~~

### 5. Perceptron convergence theorem
**Statement (Rosenblatt, 1962).** If the training patterns are **linearly separable**, the perceptron learning rule finds a separating weight vector in a **finite number of updates**, from any starting weights.

*Sketch:* let w* be a unit-length separating vector with margin γ (t·(w*·x) ≥ γ for every pattern) and let every ‖x‖ ≤ R. Each update increases w·w* by at least ηγ, so after k updates w·w* ≥ kηγ. Each update increases ‖w‖² by at most η²R² (the update only happens when t(w·x) ≤ 0), so ‖w‖ ≤ √k ηR. Since w·w* ≤ ‖w‖, we get kηγ ≤ √k ηR, so **k ≤ (R/γ)²**: finite. If the data are not separable (e.g. XOR), the weights cycle forever.

| Step of the proof | Result after k updates |
|---|---|
| Growth of w·w* (lower bound) | w·w* ≥ kηγ (grows like k) |
| Growth of ‖w‖ (upper bound) | ‖w‖ ≤ √k ηR (grows like √k) |
| Cauchy-Schwarz: w·w* ≤ ‖w‖ | kηγ ≤ √k ηR |
| Conclusion | k ≤ (R/γ)², finite |

Meaning: a wider margin γ (classes far apart) means fewer updates.

### 6. Decision boundary in 2-D
The boundary is the line w₁x₁ + w₂x₂ + b = 0, i.e. x₂ = −(w₁/w₂)x₁ − b/w₂. The weight vector (w₁, w₂) is **perpendicular** to the line and points to the +1 side; the bias shifts the line from the origin. Each update rotates/shifts the line towards the misclassified point.

**Worked example (bipolar AND, η = 1, θ = 0, w = b = 0):**

| Epoch | Input (x₁, x₂) | t | y_in | y | Update? | w₁ | w₂ | b |
|---|---|---|---|---|---|---|---|---|
| 1 | (1, 1) | 1 | 0 | 0 | yes: +(1, 1), +1 | 1 | 1 | 1 |
| 1 | (1, −1) | −1 | 1 | 1 | yes: +(−1, 1), −1 | 0 | 2 | 0 |
| 1 | (−1, 1) | −1 | 2 | 1 | yes: +(1, −1), −1 | 1 | 1 | −1 |
| 1 | (−1, −1) | −1 | −3 | −1 | no | 1 | 1 | −1 |
| 2 | all four | | 1, −1, −1, −3 | correct | no | 1 | 1 | −1 |

Training converges to **w = (1, 1), b = −1** after 2 epochs, so the boundary is x₁ + x₂ − 1 = 0.

> [!example] Draw this (Diagram 3)
~~~
  x₂
  +1 ┤ (−1,+1) −      \     (+1,+1) +      line x₁ + x₂ = 1
     │                  \                   only (+1,+1) lies on the + side
  −1 ┤ (−1,−1) −          \  (+1,−1) −
     └──────────────────────────────── x₁
~~~
Check: the weight vector (1, 1) is perpendicular to the line's direction (1, −1), since 1·1 + 1·(−1) = 0, and it points towards (+1, +1), the + side.

### 7. Characteristics
1. Supervised, error-driven: updates only on misclassification.
2. Learning rate η controls the step size; θ creates an undecided band.
3. Several epochs until a full epoch has no change.
4. Guaranteed convergence for linearly separable data; never stops on XOR.
5. Multi-output perceptron = independent perceptrons sharing the inputs.

**Advantages and limitations.**

| Advantages | Limitations |
|---|---|
| Learns from errors; converges if a solution exists | Only linearly separable problems (no XOR) |
| Simple, fast updates | Never stops on non-separable data |
| Works with binary or bipolar data | Uses only right/wrong, not the size of the error |
| Extends to many outputs | Final line depends on pattern order and start weights |

**Applications:** simple pattern classification (printed characters on a grid), linearly separable logic functions, the building block of multilayer networks.

### 8. Comparison: Hebb vs perceptron vs Adaline

| Basis | Hebb | Perceptron | Adaline |
|---|---|---|---|
| Update | Δw = x t, always | Δw = η t x, only if wrong | Δw = η (t − y_in) x, always |
| Error used | None | t vs y (after step) | t − y_in (before step) |
| Epochs | One | Until no change | Until error stops falling |
| Guarantee | None | Converges if separable | Least-squares best fit |

### 9. Conclusion
The perceptron is guaranteed to learn any linearly separable problem, but it can only ever draw one line, which is why XOR needs multiple layers.

---
Previous: [[PU 2026-11-21 Section A (Unit I)]] · Next: [[PU 2026-11-21 Section C (Unit III)]] · [[NN - Home]]
