---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Delta Learning Rule"
priority: "P1 — asked in both GU papers"
past_paper_count: 3
prof_notes: "Unit III pp. 6–7"
layout: "understand → 14-mark answer → shorter answers (2026-12-14)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit 3 · Topic 5: Delta Learning Rule (LMS) and Perceptron vs Delta

> [!danger] ⭐ P1. Asked in all three papers
> **T-11680 Q6 [14]:** learning + Hebbian + delta rule. **T-11771 (2025):** Q6(b) perceptron and delta rules in detail + comparison (error correction, convergence, applications) [7] · Q1(f) what is the delta rule [2]. **Pre-University:** Q1(d) perceptron vs delta [2] · Q7(a) rule comparison [7].
> Paper map: [[NN - Exam Analysis and Priorities]] · Unit sheet: [[NN-U3 - Quick Revision]]

**Builds on:** [[NN-U2-04 Adaline]] (the same rule with a linear activation; read its Part 1 for the plain-words derivation). **Pairs with:** [[NN-U3-03 Perceptron Learning Rule]] (other half of T-11771 Q6(b)). **Leads to:** [[NN-U3-07 Backpropagation Network Architecture and Algorithm]] (the generalised delta rule).

---

## Part 1 · Understand it first

### The problem
The perceptron rule only knows "right" or "wrong", so its step size ignores *how* wrong the output was. The delta rule uses a **smooth (continuous, differentiable) activation**, measures the error as a real number, and moves every weight **downhill on the squared error**.

### The rule in one line, and what each factor does
**Δwᵢ = α · xᵢ · (t − y) · y′**
- **(t − y)**: how wrong, and in which direction.
- **y′ = f′(net)**: how sensitive the output is to the net input right now. On the steep middle of a sigmoid, a small weight change moves y a lot, so the update is big; on a flat end y barely responds, so the update is small.
- **xᵢ**: how much this weight was responsible. A weight on a 0 input played no part, so it doesn't change.
- **α**: the step size.

![[u3-05-delta-neuron.svg|680]]

### Where it comes from (gradient descent in three steps)
1. Error for one pattern: E = ½ (t − y)², with y = f(net) and net = Σ wᵢxᵢ.
2. Chain rule: changing wᵢ changes net by xᵢ; net changes y by f′(net); y changes E by −(t − y). Multiply: **∂E/∂wᵢ = −(t − y) f′(net) xᵢ**.
3. Step against the slope: **Δwᵢ = −α ∂E/∂wᵢ = α (t − y) y′ xᵢ**.

![[u2-04-mse-bowl.svg|420]]

> [!tip] In terms you already know
> This is exactly the gradient an autograd library computes for one neuron with MSE loss. With a **linear** f (y′ = 1, y = net) it becomes Adaline's rule α(t − y_in)xᵢ. Applied layer by layer it becomes **back-propagation**: the same δ = (t − y)y′, passed backwards.

### Same rule as Adaline, different notation
Unit II writes Δwᵢ = α(t − y_in)xᵢ ([[NN-U2-04 Adaline]]). Adaline trains with a linear activation, f(y_in) = y_in, so y = y_in and y′ = 1, and the Unit III formula reduces to exactly that.

---

## Part 2 · The 14-mark answer

> [!question] Typical 14-mark form (T-11771 Q6(b) delta half + comparison, expanded; delta half of T-11680 Q6)
> Explain the delta learning rule in detail with its derivation, and compare it with the perceptron learning rule with respect to error correction, convergence and applications.

*Page plan (about 5–6 pages, 4 diagrams):* p1 §1–3 · p2 §4–5 · p3 §6 · p4 §7–8 · p5 §9 · p6 §10–11.

### 1. Introduction
Learning rules decide how a neural network changes its weights. The delta rule, introduced by Widrow and Hoff (1960) for Adaline, is the most important **supervised** rule for neurons with a continuous activation: it corrects the weights in proportion to the size of the error, by gradient descent, and is the basis of back-propagation.

### 2. Definition and principle
> [!note] Definition
> *Principle:* the rule **minimises the error between the actual output and the desired output using gradient descent.** The delta learning rule is a **supervised** learning algorithm that uses a **continuous activation function**. It is also known as the **Least Mean Square (LMS)** method: it minimises the error over all training patterns, updating the weights iteratively by gradient descent.

### 3. Terms used (professor)
(x₁, …, xₙ) input vectors · (w₁, …, wₙ) weights · y actual output · tᵢ target · error = tᵢ − y · w₀ initial weight · w_new updated weight · δw change in weight · α learning rate.

### 4. Computation (professor's steps) ✏️ Diagram 1
1. Output: **y = f(net input) = f(Σ wᵢxᵢ)**, with f continuous and differentiable.
2. Learning signal: **eⱼ = (tᵢ − y) · y′**, where y′ is the derivative of the activation function.
3. Change in weight: **δw = α xᵢ eⱼ = α xᵢ (tᵢ − y) y′**.
4. New weight: **w_new = w₀ + δw**.

(The professor's typed notes print (tᵢ − y)·y″ and y = ∫ wᵢxᵢ; his text says y′ is the first derivative and the net input is a sum. Write **(tᵢ − y) y′** and **f(Σ wᵢxᵢ)**.)

Draw the delta-rule neuron (Part 1): inputs and weights → Σ → continuous f → y; t − y and y′ multiplied → δ; δw = α xᵢ δ fed back to the weights.

### 5. Weight update conditions (professor)
- **Case I: t = y** → no error, **no change** in weight.
- **Case II: t ≠ y** → weights updated: w_new = w₀ + δw.

Weights change only when an error is present, and the overall error falls over successive iterations.

### 6. Derivation: why it is gradient descent ✏️ Diagram 2 (asked in T-11771 Q6(b) "in detail"; not derived in the professor's notes)
Squared error for one pattern: **E = ½ (t − y)²**, with y = f(y_in) and y_in = Σ wᵢxᵢ.
- Chain rule (E → y → y_in → wᵢ): ∂E/∂y = −(t − y); ∂y/∂y_in = f′(y_in); ∂y_in/∂wᵢ = xᵢ.
- So **∂E/∂wᵢ = −(t − y) f′(y_in) xᵢ**.
- Gradient descent moves each weight a small step **against** the slope: δwᵢ = −α ∂E/∂wᵢ = **α (t − y) f′(y_in) xᵢ**, which is the delta rule with y′ = f′(y_in).
- Repeating this over all patterns drives the **mean squared error** down, hence "Least Mean Square".
- For the binary sigmoid, y′ = λy(1 − y), computed from the output itself.

Draw the error bowl: E against w, the start point, steps downhill against the slope, the minimum.

### 7. Special case: Adaline
With a linear activation f(y_in) = y_in, y′ = 1 and the rule becomes **Δwᵢ = α (t − y_in) xᵢ**, the Widrow–Hoff rule used to train Adaline ([[NN-U2-04 Adaline]]).

### 8. Features
- **Supervised**, error-correcting, uses a **continuous** activation (so y′ exists).
- The correction is **proportional to the error** (and the slope): large error, large step.
- Converges **gradually (asymptotically)** to the least-mean-square solution, also for data that are not linearly separable (with a small α).
- Basis of the **generalised delta rule** in back-propagation: δₖ = (tₖ − yₖ) f′(y_ink) is the same learning signal.

### 9. Perceptron rule vs delta rule ✏️ Diagram 3 (where the error is taken)

| Basis | Perceptron rule | Delta rule (LMS) |
|---|---|---|
| Principle | Minimise classification errors | Minimise squared error by gradient descent |
| Activation | Hard limiter (step): y = 1 if net ≥ θ, else 0 | Continuous, differentiable f |
| Learning signal | e = tᵢ − y | e = (tᵢ − y) y′ |
| Weight change | δw = α xᵢ (tᵢ − y) | δw = α xᵢ (tᵢ − y) y′ |
| **Error correction** | Only on a wrong class; error is 0 or ±1, so the step ignores how wrong the output is | Uses the size of the error and the slope: large error, large step |
| **Convergence** | Finite steps if the data are linearly separable; never settles otherwise (XOR) | Gradually to the minimum mean-square error, also for non-separable data; exact zero error not guaranteed |
| **Applications** | Linearly separable classification (AND, OR, two-class patterns) | Adaline, adaptive filters, noise cancellation, prediction; generalised to multilayer nets as back-propagation |
| Supervision | Supervised | Supervised |

Draw the two-row "where the error is taken" figure from [[NN-U2-04 Adaline]] beside the table.

### 10. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Uses the size of the error: smooth, stable learning | Needs a differentiable activation |
| Works (best fit) even when classes overlap | Converges only asymptotically; needs a tolerance or epoch limit |
| Extends to multilayer networks (back-propagation) | Choice of α matters: too large overshoots |
| Simple, local update | A single neuron still draws only one boundary |

### 11. Conclusion
The delta rule is a supervised, gradient-descent rule for continuous neurons: δw = α xᵢ (tᵢ − y) y′, derived from E = ½(t − y)². Unlike the perceptron rule, which corrects only wrong classifications by a fixed amount and converges only for linearly separable data, the delta rule scales its correction with the error and the slope and converges to the least-mean-square solution. With a linear activation it is Adaline's LMS rule; applied layer by layer it becomes back-propagation.

---

## Part 3 · Shorter answers (built from Part 2)

### 7 marks · T-11771 Q6(b): perceptron and delta rules in detail + comparison
Perceptron half (≈1½ pages) from [[NN-U3-03 Perceptron Learning Rule]] Part 3. Delta half (≈1½ pages): §2, §4 (with the diagram), §6 (three-line derivation), then the §9 table (error correction, convergence, applications rows) and §11.

### 14 marks · T-11680 Q6: learning + Hebbian + delta
Learning from [[NN-U3-01 Learning and Types of Learning]] and Hebbian from [[NN-U3-02 Hebbian Learning Rule]] (each note's Part 3 gives the sections), then this note's §2, §4, §5, §6 (both diagrams), §8. End with a Hebbian-vs-delta table: no target vs target · product xᵢy vs error × slope · unsupervised vs supervised · can grow without limit vs converges to minimum MSE.

### 7 marks · PU Q7(a): compare the learning rules
The rule-comparison table in [[NN-U3-01 Learning and Types of Learning]], plus the §9 rows here for perceptron vs delta.

### 2 marks · T-11771 Q1(f): What is the delta learning rule?
The **delta rule**, also called the **Least Mean Square (LMS)** or Widrow–Hoff rule, is a **supervised** learning rule for a neuron with a **continuous** activation function. It minimises the error between actual and desired output by **gradient descent**. Output y = f(Σ wᵢxᵢ); learning signal eⱼ = (tᵢ − y) y′; **δw = α xᵢ (tᵢ − y) y′**; w_new = w₀ + δw. If t = y there is no change. It trains Adaline and is the basis of back-propagation. *Draw: x → f(Σwx) → y → (t − y)·y′ → δw.*

### 2 marks · PU Q1(d): Difference between the perceptron and delta learning rules
Write the first six rows of the §9 table (principle, activation, learning signal, weight change, error correction, convergence). Add one line: both are supervised and use w_new = w₀ + δw; the delta rule also uses the slope y′ of the activation.

> [!tip] Remember
> - Delta = **LMS** = Widrow–Hoff = gradient descent on squared error; supervised; **continuous** activation.
> - **eⱼ = (tᵢ − y) y′**, **δw = α xᵢ (tᵢ − y) y′**, w_new = w₀ + δw; Case I t = y → no change.
> - Derivation: E = ½(t − y)² → ∂E/∂wᵢ = −(t − y) f′ xᵢ → step against it.
> - Linear f (y′ = 1) → Adaline's α(t − y_in)xᵢ. Layer by layer → back-propagation.
> - Perceptron: step, (t − y), finite steps if separable. Delta: slope, error size, minimum MSE.

---
Previous: [[NN-U3-04 Correlation Learning Rule]] · Next: [[NN-U3-06 Competitive Learning Rule]] · [[NN-U3 - Quick Revision]] · [[NN - Home]]
