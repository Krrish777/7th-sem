---
type: "paper-solution"
subject: "Neural Networks"
paper_date: 2026-11-21
section: "C (Unit III)"
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
  - "past-paper"
---

# PU 2026-11-21 · Section C (Unit III): Backpropagation, learning rules, CNN and RNN

[[NN Pre-University 2026-11-21 Solutions]] · [[NN - Home]]

> [!info] How to use this section
> - **Choice:** attempt **either Q6 or Q7** (14 marks). Q6 = 6(a) 8 marks + 6(b) 6 marks. Q7 = 7(a) 7 marks + 7(b) 7 marks.
> - **Notation follows the paper:** **η = learning rate, α = momentum**. The Unit III topic notes follow Sivanandam, where α = learning rate and μ = momentum. The formulas are the same, only the letters differ; write one line at the top of your answer saying which letters you use.
> - Question wording is exact, copied from the paper photo. Every number below was computed and checked in Python.
> - Length guide: 8 marks ≈ 3.5-4 pages, 7 marks ≈ 3-3.5 pages, 6 marks ≈ 3 pages.

---

## Q6(a) Derivation of the backpropagation weight-update equations (8 marks)

> [!question] Q6(a) · 8 marks · CO3, CO5 (exact wording from the paper)
> Derive the weight update equations for the Backpropagation (BP) Learning Algorithm in a Multi-Layer Feedforward Network with one hidden layer using the generalized Delta rule and gradient descent on Mean Squared Error (MSE).

**Page plan:** Page 1: introduction, definition, Diagram 1 (network) + notation table · Page 2: error function, gradient descent (Diagram 2), Step 1 output-layer weights · Page 3: Step 2 hidden-layer weights (Diagram 3), sigmoid derivative · Page 4: summary table of update equations, algorithm, worked check, comparison, conclusion.

### 1. Introduction
A single-layer network (perceptron, Adaline) can only draw a straight-line decision boundary, so it cannot solve XOR. Adding a hidden layer solves this, but creates the **credit-assignment problem**: the error is seen only at the output, and hidden neurons have no target of their own, so how much should each hidden weight change? Backpropagation answers this with the **chain rule of calculus**: the output error is sent backwards through the same weights to give every hidden neuron its own error term. Werbos (1974) described it; Rumelhart, Hinton and Williams (1986) made it popular.

### 2. Definition

> [!note] Definition: Backpropagation (generalised delta rule)
> **Backpropagation** is a supervised learning algorithm for multilayer feedforward networks with differentiable activation functions. It computes the output for an input (forward pass), measures the squared error against the target, propagates error terms **δ** backwards from the output layer to the hidden layers, and changes every weight by **gradient descent**: **Δw = −η ∂E/∂w = η × δ × (input carried by that weight)**.

### 3. Diagram 1: network and notation
> [!example] Draw this
~~~
  INPUT xᵢ (i = 1..n)     HIDDEN zⱼ (j = 1..p)       OUTPUT yₖ (k = 1..m)
                       1 ─(v₀ⱼ)                   1 ─(w₀ₖ)
   x₁ ──┐   vᵢⱼ, v₀ⱼ    ┌──► z₁ ──┐   wⱼₖ, w₀ₖ    ┌──► y₁ ──► compare with t₁
   x₂ ──┼──────────────┤          ├──────────────┤
   xₙ ──┘               └──► zₚ ──┘               └──► yₘ ──► compare with tₘ
            ◄──────── δⱼ ◄──────────────── δₖ ◄──────── errors flow backward
   ════════► forward: signals x → z → y        ◄════════ backward: error terms δ
~~~

| Symbol | Meaning |
|---|---|
| xᵢ, tₖ | input i; target of output unit k |
| vᵢⱼ, v₀ⱼ | weight input i → hidden j; bias of hidden j |
| wⱼₖ, w₀ₖ | weight hidden j → output k; bias of output k |
| z_inⱼ = v₀ⱼ + Σᵢ xᵢvᵢⱼ ; zⱼ = f(z_inⱼ) | net input and output of hidden unit j |
| y_inₖ = w₀ₖ + Σⱼ zⱼwⱼₖ ; yₖ = f(y_inₖ) | net input and output of output unit k |
| δₖ, δⱼ | error terms of output unit k and hidden unit j |
| η, α | learning rate (0 < η ≤ 1); momentum (0 < α < 1) |

**Assumptions:** f is continuous and differentiable (binary sigmoid f(x) = 1/(1 + e⁻ˣ)); weights are updated after each pattern; the bias input is always 1.

### 4. Error function and gradient descent
**Error for one pattern (mean squared error form):**
**E = ½ Σₖ (tₖ − yₖ)²**
- Squaring makes every error positive and punishes large errors more.
- The ½ is only for convenience: it cancels the 2 that appears when we differentiate.

**Gradient descent:** the gradient ∂E/∂w points in the direction in which E *increases*, so we move each weight the opposite way:
**Δw = −η ∂E/∂w**

> [!example] Draw this: Diagram 2 (gradient descent on the error curve)
~~~
   E │╲                         ╱
     │ ╲   slope ∂E/∂w > 0     ╱
     │  ╲   so Δw < 0 (move   ╱
     │   ╲   left, downhill) ╱
     │    ╲       ●────►    ╱      ● current weight
     │     ╲     ◄────     ╱       arrow = step −η ∂E/∂w
     │      ╲___________╱
     │         minimum (∂E/∂w = 0)
     └────────────────────────────── w
~~~
So the whole derivation reduces to one job: **find ∂E/∂w for every weight**.

### 5. Step 1: output-layer weights wⱼₖ
wⱼₖ affects E only through one path: wⱼₖ → y_inₖ → yₖ → E. By the chain rule:
**∂E/∂wⱼₖ = (∂E/∂yₖ) · (∂yₖ/∂y_inₖ) · (∂y_inₖ/∂wⱼₖ)**

| Factor | Value | Why (one line) |
|---|---|---|
| ∂E/∂yₖ | −(tₖ − yₖ) | differentiate ½(tₖ − yₖ)²; only the k-th term contains yₖ |
| ∂yₖ/∂y_inₖ | f′(y_inₖ) | slope of the activation function |
| ∂y_inₖ/∂wⱼₖ | zⱼ | y_inₖ = w₀ₖ + Σⱼ zⱼwⱼₖ; only the term zⱼwⱼₖ contains wⱼₖ |

Multiply: ∂E/∂wⱼₖ = −(tₖ − yₖ) f′(y_inₖ) zⱼ.
Define the **output error term**:
**δₖ = (tₖ − yₖ) f′(y_inₖ)**
Then ∂E/∂wⱼₖ = −δₖzⱼ, and Δwⱼₖ = −η(−δₖzⱼ):
**Δwⱼₖ = η δₖ zⱼ**  and, since the bias input is 1, **Δw₀ₖ = η δₖ**.
*Meaning:* this is exactly the single-layer delta rule; the output layer is trained as if it were a single-layer net with inputs zⱼ.

### 6. Step 2: hidden-layer weights vᵢⱼ
vᵢⱼ changes z_inⱼ, which changes zⱼ, and zⱼ feeds **every** output unit. So there are m paths from vᵢⱼ to E, and the chain rule adds them.

> [!example] Draw this: Diagram 3 (paths from a hidden weight to the error)
~~~
                                   ┌──► y_in₁ → y₁ ──┐
   vᵢⱼ ──► z_inⱼ ──► zⱼ ───────────┼──► y_in₂ → y₂ ──┼──► E = ½ Σₖ (tₖ − yₖ)²
        (× xᵢ)   (f′(z_inⱼ))       └──► y_inₘ → yₘ ──┘
                                 (each path through weight wⱼₖ)
   backward: δⱼ = f′(z_inⱼ) · [ δ₁wⱼ₁ + δ₂wⱼ₂ + … + δₘwⱼₘ ]
~~~

**Derivation:**
∂E/∂vᵢⱼ = Σₖ (∂E/∂yₖ)(∂yₖ/∂y_inₖ)(∂y_inₖ/∂zⱼ) · (∂zⱼ/∂z_inⱼ)(∂z_inⱼ/∂vᵢⱼ)

The new factors are:
- ∂y_inₖ/∂zⱼ = **wⱼₖ** (zⱼ enters y_inₖ multiplied by wⱼₖ)
- ∂zⱼ/∂z_inⱼ = **f′(z_inⱼ)**
- ∂z_inⱼ/∂vᵢⱼ = **xᵢ**

Substituting:
∂E/∂vᵢⱼ = Σₖ [−(tₖ − yₖ) f′(y_inₖ)] wⱼₖ · f′(z_inⱼ) · xᵢ
= −[Σₖ δₖ wⱼₖ] f′(z_inⱼ) xᵢ  (using the definition of δₖ)

Define the **hidden error term**:
**δⱼ = f′(z_inⱼ) Σₖ δₖ wⱼₖ**
(the output errors sent back through the same weights: this is the "back-propagation"). Then ∂E/∂vᵢⱼ = −δⱼxᵢ, so
**Δvᵢⱼ = η δⱼ xᵢ**  and  **Δv₀ⱼ = η δⱼ**.

*Meaning:* a hidden unit is blamed in proportion to how strongly it is connected (wⱼₖ) to output units that made errors (δₖ), times how sensitive it was (f′). For more hidden layers, repeat Step 2 layer by layer.

### 7. Step 3: derivative of the binary sigmoid (needed for numericals)
f(x) = 1/(1 + e⁻ˣ)
f′(x) = e⁻ˣ/(1 + e⁻ˣ)² = [1/(1 + e⁻ˣ)] · [e⁻ˣ/(1 + e⁻ˣ)] = **f(x)[1 − f(x)]**
So the slope comes from outputs already computed in the forward pass:
**δₖ = (tₖ − yₖ) yₖ(1 − yₖ)**, **δⱼ = zⱼ(1 − zⱼ) Σₖ δₖwⱼₖ**.
(For the bipolar sigmoid, f′(x) = ½[1 + f(x)][1 − f(x)].)

### 8. Final update equations (box this)

| Layer | Error term | Weight change | Bias change | New value |
|---|---|---|---|---|
| Output (hidden → output) | δₖ = (tₖ − yₖ) f′(y_inₖ) | Δwⱼₖ = η δₖ zⱼ | Δw₀ₖ = η δₖ | wⱼₖ(new) = wⱼₖ(old) + Δwⱼₖ |
| Hidden (input → hidden) | δⱼ = f′(z_inⱼ) Σₖ δₖwⱼₖ | Δvᵢⱼ = η δⱼ xᵢ | Δv₀ⱼ = η δⱼ | vᵢⱼ(new) = vᵢⱼ(old) + Δvᵢⱼ |
| With momentum α | same | Δw(t+1) = η δₖ zⱼ + α Δw(t) | same form | adds a fraction of the last change |

> [!success] Result: the generalised delta rule
> For every weight: **Δw = η × δ (of the unit the weight feeds) × input carried by the weight**. It has the same form as the delta rule; the only new idea is that a hidden unit's δ is built from the δ's of the layer above. δⱼ must use the **old** wⱼₖ, so compute all δ's before updating any weight.

### 9. Algorithm in brief
1. Initialise all weights to small random values (e.g. −0.5 to 0.5).
2. **Feed-forward:** compute zⱼ, then yₖ.
3. **Back-propagate the error:** compute δₖ, then δⱼ.
4. **Update** all weights and biases with the equations above.
5. Repeat for every pattern and epoch until E is below a tolerance.

### 10. Worked check (Sivanandam's 2-2-1 example, one iteration)
**Given:** x = [0, 1], t = 1, η = 0.25, binary sigmoid; v₁₁ = 0.6, v₂₁ = −0.1, v₀₁ = 0.3; v₁₂ = −0.3, v₂₂ = 0.4, v₀₂ = 0.5; w₁ = 0.4, w₂ = 0.1, w₀ = −0.2.

| Quantity | Formula with substitution | Value |
|---|---|---|
| z₁, z₂ | f(0.3 + 1(−0.1)) = f(0.2); f(0.5 + 1(0.4)) = f(0.9) | 0.5498, 0.7109 |
| y | f(−0.2 + 0.5498(0.4) + 0.7109(0.1)) = f(0.0910) | 0.5227 |
| δₖ | (1 − 0.5227) × 0.5227 × 0.4773 | 0.1191 |
| δ₁ | 0.5498 × 0.4502 × (0.1191 × 0.4) | 0.0118 |
| δ₂ | 0.7109 × 0.2891 × (0.1191 × 0.1) | 0.0024 |
| w₁ | 0.4 + 0.25 × 0.1191 × 0.5498 = 0.4 + 0.0164 | **0.4164** |
| v₂₁ | −0.1 + 0.25 × 0.0118 × 1 = −0.1 + 0.0029 | **−0.0971** |

All new weights: w₁ = 0.4164, w₂ = 0.1212, w₀ = −0.1702; v₁₁ = 0.6, v₁₂ = −0.3 (unchanged, x₁ = 0); v₂₁ = −0.0971, v₂₂ = 0.4006, v₀₁ = 0.3029, v₀₂ = 0.5006.
**Verification:** a forward pass with the new weights gives **y = 0.5363** (was 0.5227), moving towards t = 1; the error E = ½(t − y)² falls from 0.1139 to 0.1075. The derived equations reduce the error, as gradient descent should.

### 11. Properties of the derived rule
1. **Local:** each weight needs only its own input, the δ of the unit it feeds, and (for hidden units) the outgoing weights.
2. **Same form at every layer:** η × δ × input, so it extends to any number of layers.
3. **Errors shrink backwards:** each layer multiplies δ by f′ ≤ 0.25 (sigmoid), as seen above (0.1191 at the output, 0.0118 at the hidden layer).
4. **A weight learns only when its input is active:** v₁₁, v₁₂ did not change because x₁ = 0.

| Advantages | Limitations |
|---|---|
| Trains hidden layers, so solves non-linear problems (XOR) | Gradient descent can stop in a local minimum |
| Systematic and general (any number of layers) | Slow convergence; many epochs |
| Simple local computations, easy to implement | Needs a differentiable activation |
| Basis of all modern deep-learning training | Sensitive to η, α and initial weights |

### 12. Comparison: delta rule vs generalised delta rule

| Basis | Delta rule (single layer) | Generalised delta rule (backpropagation) |
|---|---|---|
| Layers trained | Output only | Output and all hidden layers |
| Error term | δ = (t − y) f′(y_in) | δₖ the same; δⱼ = f′(z_inⱼ) Σₖ δₖwⱼₖ |
| Chain rule depth | One path | Sum over all paths through the next layer |
| Decision boundary | Linear | Non-linear |
| Error surface | One minimum (linear unit) | Many local minima |

### 13. Conclusion
Applying the chain rule to E = ½ Σ(tₖ − yₖ)² gives **Δwⱼₖ = η δₖ zⱼ** for output weights and **Δvᵢⱼ = η δⱼ xᵢ** for hidden weights, with δⱼ obtained by sending the output errors back through the weights. This is the generalised delta rule; it made multilayer networks trainable, at the cost of slow training and possible local minima.

---

## Q6(b) BPN configuration, data flow, η, α, local minima and vanishing gradients (6 marks)

> [!question] Q6(b) · 6 marks · CO3 (exact wording from the paper)
> Explain the architectural configuration and data flow of a standard Backpropagation Network (BPN). Discuss the role of learning rate (η), momentum factor (α), and strategies to overcome local minima and vanishing gradient issues.

**Page plan:** Page 1: introduction, definition, Diagram 1 (configuration), layer table, data flow (Diagram 2) · Page 2: learning rate η, momentum α with numbers · Page 3: local minima (Diagram 3, strategies), vanishing gradient (tables, remedies), conclusion.

### 1. Introduction
A backpropagation network (BPN) is the standard multilayer feedforward network. How well it trains depends on its configuration and on two settings, the learning rate and the momentum, while two problems limit it: getting stuck in local minima and gradients that vanish in deep networks.

### 2. Definition

> [!note] Definition: Backpropagation network
> A **BPN** is a fully connected **multilayer feedforward** network (input layer, one or more hidden layers, output layer) with differentiable activations, trained by the **generalised delta rule**: forward pass, backward pass of error terms δ, and gradient-descent weight update.

### 3. BPN configuration
> [!example] Draw this: Diagram 1
~~~
     INPUT LAYER          HIDDEN LAYER(S)          OUTPUT LAYER
     (no computation)     (sigmoid units)          (sigmoid units)
                          1 ─ bias v₀ⱼ             1 ─ bias w₀ₖ
      x₁ ──[X₁]──┬─ vᵢⱼ ─► [Z₁] ──┬── wⱼₖ ──────► [Y₁] ──► y₁
                 ╲ ╱              ╲ ╱
                 ╱ ╲              ╱ ╲
      xₙ ──[Xₙ]──┴─────► [Zₚ] ────┴────────────► [Yₘ] ──► yₘ
      fully connected, feedforward; no links within a layer
~~~

| Layer | Job | Computation |
|---|---|---|
| Input | Distributes the inputs | None |
| Hidden | Extracts features that make the problem separable | z_inⱼ = v₀ⱼ + Σ xᵢvᵢⱼ, zⱼ = f(z_inⱼ) |
| Output | Gives the answer | y_inₖ = w₀ₖ + Σ zⱼwⱼₖ, yₖ = f(y_inₖ) |
| Bias units | Shift each unit's threshold | Constant input 1, learned weight |

The activation must be continuous and differentiable (binary sigmoid, f′ = f(1 − f)).

### 4. Data flow (one training step)
1. **Forward pass:** inputs → hidden → output, giving yₖ.
2. **Error:** compare with the target: E = ½ Σ(tₖ − yₖ)².
3. **Backward pass:** δₖ = (tₖ − yₖ)f′(y_inₖ) at the output, then δⱼ = f′(z_inⱼ) Σ δₖwⱼₖ at the hidden layer.
4. **Weight update** in every layer: Δw = η δ × input.

> [!example] Draw this: Diagram 2
~~~
  forward:   x ──► z ──► y ──► E = ½Σ(t − y)²
  backward:  Δv ◄── δⱼ ◄── δₖ ◄──┘
  then:      update v and w, take the next pattern
~~~

### 5. Learning rate η (0 < η ≤ 1)
η is the **step size** in Δw = η δ x: how far each weight moves along the negative gradient.

| η | Effect on training |
|---|---|
| Too small (e.g. 0.01) | Very slow; thousands of epochs |
| Suitable (typically 0.1-0.5) | Steady fall of the error |
| Too large (near 1) | Steps overshoot the minimum: oscillation or divergence |
| Adaptive | Increase η while E keeps falling, decrease it when E rises |

### 6. Momentum α (0 < α < 1, typically 0.9)
**Δw(t+1) = η δ z + α Δw(t)**
- A fraction α of the previous change is added to the current one.
- Where the gradient keeps the same direction, the changes add up and training **accelerates**: on a long uniform slope the step grows to η/(1 − α) × gradient, i.e. **10 times** the plain step for α = 0.9.
- Where the gradient flips sign (zig-zag across a narrow valley), the terms cancel and **oscillation is damped**.
- The built-up speed can carry the weights **through shallow local minima**.

**Effect in numbers** (same 2-2-1 network, η = 0.25, second iteration on the same pattern):

| Weight w₁ | Without momentum | With α = 0.9 |
|---|---|---|
| Gradient term ηδₖz₁ | 0.0159 | 0.0159 |
| + α × previous Δw₁ (0.9 × 0.0164) | — | + 0.0147 |
| Δw₁ | 0.0159 | **0.0306** |
| Output y after iteration 2 | 0.5494 | **0.5615** |

Momentum nearly doubled the step because the gradient pointed the same way twice.

### 7. Local minima: what they are and strategies
> [!example] Draw this: Diagram 3
~~~
   E
   │╲          ╱╲
   │ ╲   ●    ╱  ╲                 ╱
   │  ╲ ╱ ╲  ╱    ╲               ╱
   │   ╲   ╲╱      ╲             ╱
   │    local        ╲     ●     ╱
   │    minimum       ╲___╱ ╲___╱
   │  (gradient = 0,       global minimum
   │   but E not lowest)   (lowest E)
   └───────────────────────────────────── w
~~~
A **local minimum** is a point where the gradient is zero but E is not the lowest possible; every small step goes uphill, so gradient descent stops there. Hidden layers and sigmoids make the error surface full of such valleys and flat plateaus.

**Strategies:**
1. **Momentum:** built-up speed rolls through shallow minima.
2. **Several runs from different random initial weights;** keep the best network.
3. **Small random initial weights** (e.g. ±0.5, or Nguyen-Widrow initialisation) so sigmoids do not saturate.
4. **Adaptive η:** larger steps on flat regions.
5. **Pattern-by-pattern updating in random order** (stochastic updating adds helpful noise).
6. **Adding small noise to the weights / simulated annealing.**
7. **Changing the number of hidden units.**

### 8. Vanishing gradient
**Problem:** the δ of a layer is the δ of the layer above multiplied by f′. The binary sigmoid's slope is at most 0.25, and much smaller when the unit saturates:

| Net input z | f(z) | f′(z) = f(1 − f) |
|---|---|---|
| 0 | 0.5 | 0.25 (maximum) |
| 2 | 0.8808 | 0.105 |
| 5 | 0.9933 | 0.0066 |
| 10 | ≈ 1.0 | 0.000045 |

So after L layers the error signal is scaled by at most 0.25ᴸ (ignoring weights):

| Layers back | Upper bound on the f′ factor |
|---|---|
| 1 | 0.25 |
| 3 | 0.0156 |
| 5 | 0.00098 |

**Seen in our own numerical:** δₖ = 0.1191 at the output became δ₁ = 0.0118 one layer back, about 10 times smaller. In a deep network the early layers get almost no error signal and barely learn, while the last layers learn normally.

**Remedies:**
- **ReLU** activations (f′ = 1 for x > 0, so the signal is not shrunk).
- **Careful initialisation** (Xavier/He) so signals keep their size from layer to layer.
- **Batch normalisation** keeps net inputs out of the saturated region.
- **Residual (skip) connections** give the gradient a short path back.
- **Fewer layers**, or layer-wise pre-training.
- **LSTM/GRU gating** for recurrent networks.

| Problem | Cause | Main fix |
|---|---|---|
| Slow training | η too small, flat regions | Momentum, adaptive η |
| Oscillation | η too large | Smaller η, momentum damping |
| Local minimum | Non-convex error surface | Momentum, restarts, noise |
| Vanishing gradient | Repeated multiplication by f′ ≤ 0.25 | ReLU, good initialisation, skip connections |

### 9. Conclusion
A BPN is a fully connected feedforward net trained in a forward-backward-update cycle. η sets the step size and α smooths and speeds it; local minima are handled by momentum, restarts and noise, and vanishing gradients by ReLU, good initialisation and skip connections.

---

## Q7(a) Comparison of learning rules (7 marks)

> [!question] Q7(a) · 7 marks · CO3 (exact wording from the paper)
> Compare and contrast different learning rules in neural networks: Hebbian Learning, Perceptron Learning, Correlation Learning, Delta Learning, and Competitive Learning (Winner-Take-All) with their mathematical weight update formulations and supervisory paradigms.

**Page plan:** Page 1: introduction, definition, Diagram 1 (general learning rule), Diagram 2 (classification) · Page 2: the five rules, one short heading each · Page 3: main comparison table, worked one-step table · Page 4 (half): strengths/weaknesses table, applications, conclusion.

### 1. Introduction
A neural network learns by changing its weights. A **learning rule** is the formula that says how much each weight changes for a given input. Zurada showed that the common rules (Hebbian, perceptron, delta, correlation, competitive) are all one formula with a different **learning signal**, which makes them easy to compare.

### 2. Definition

> [!note] Definition: Learning rule and the general learning rule
> A **learning rule** is a procedure for updating the weights of a neural network from training data so that its performance improves. **General rule (Zurada):** **Δwᵢ = η · r · xᵢ**, where η is the learning rate, xᵢ the input on that weight, and **r the learning signal**, a function of the weights, the input and (for supervised rules) the target t.

### 3. Diagram 1: general learning rule
> [!example] Draw this
~~~
   x ──► [ neuron: w ] ──► y
              ▲             │
              │             ▼
     Δw = η·r·x ◄── [ learning-signal generator r(w, x, t) ] ◄── t (only if supervised)
~~~

### 4. Diagram 2: classification of the rules
> [!example] Draw this
~~~
                      learning rules
          ┌────────────────┴────────────────┐
     supervised                         unsupervised
  ┌──────┼──────────┐                   ┌─────┴──────┐
 Perceptron  Delta  Correlation       Hebbian   Competitive (WTA)
~~~

### 5. The five rules in brief
1. **Hebbian (r = y):** Δwᵢ = η y xᵢ. "Neurons that fire together wire together": a connection is strengthened when input and output are active together. No target, so **unsupervised**; weights can grow without bound.
2. **Perceptron (r = t − y, y = sgn(wᵀx)):** Δwᵢ = η(t − y)xᵢ. Changes weights only when the output is wrong; **converges** if the classes are linearly separable.
3. **Delta (r = (t − y)f′(y_in)):** Δwᵢ = η(t − y)f′(y_in)xᵢ. Gradient descent on squared error; needs a continuous, differentiable f; with linear f it becomes the **Widrow-Hoff LMS** (Adaline) rule; extended to hidden layers it becomes backpropagation.
4. **Correlation (r = t):** Δwᵢ = η t xᵢ. Hebbian rule with the **target** in place of the output; initial weights 0; used to build associative memories (Unit IV).
5. **Competitive / winner-take-all:** output units compete; only the winner m (largest wₘᵀx) learns: Δwₘ = η(x − wₘ), others unchanged. **Unsupervised**; weight vectors move to cluster centres.

### 6. Main comparison table

| Rule | Learning signal r | Weight update | Supervision | Activation | Initial weights | Key point |
|---|---|---|---|---|---|---|
| **Hebbian** | r = f(wᵀx) = y | Δwᵢ = η y xᵢ | **Unsupervised** | Any | Small random (or 0) | Strengthens co-active connections; weights can grow without bound |
| **Perceptron** | r = t − y (y = sgn(wᵀx)) | Δwᵢ = η (t − y) xᵢ | Supervised | Binary/bipolar step | Any | Changes only on error; converges if linearly separable |
| **Delta** | r = (t − y) f′(y_in) | Δwᵢ = η (t − y) f′(y_in) xᵢ | Supervised | Continuous, differentiable | Any | Gradient descent on squared error; basis of backprop. (Linear f gives Widrow-Hoff LMS) |
| **Correlation** | r = t | Δwᵢ = η t xᵢ | Supervised | Any | **0** | Hebbian with the target in place of the output; used in associative memories |
| **Competitive (Winner-Take-All)** | Only the winner m (largest wₘᵀx) learns | Δwₘ = η (x − wₘ); others unchanged | **Unsupervised** | Continuous | Random, normalised | Weight vector of the winner moves towards the input; forms clusters |

### 7. Worked comparison on the same data (Zurada)
**Given:** initial weights w¹ = [1, −1, 0, 0.5]; inputs x₁ = [1, −2, 1.5, 0], x₂ = [1, −0.5, −2, −1.5], x₃ = [0, 1, −1, 1.5]; targets t = −1, −1, 1; sgn = bipolar step.

**One full substitution (perceptron, η = 0.1, input x₁):** net = w¹·x₁ = 1(1) + (−1)(−2) + 0(1.5) + 0.5(0) = 3 → y = sgn(3) = 1; t = −1, so Δw = 0.1(−1 − 1)x₁ = −0.2x₁ = [−0.2, 0.4, −0.3, 0] → w = [0.8, −0.6, −0.3, 0.5]. *Meaning:* the output was wrong, so the weights moved away from x₁.

| Rule | Setting | Result | What it shows |
|---|---|---|---|
| Hebbian | η = 1, full cycle x₁, x₂, x₃ | [1, −3.5, 4.5, 0.5] | Weights keep growing; no target used |
| Perceptron | η = 0.1, full cycle | [0.6, −0.5, 0.1, 0.8] | Changed at x₁ and x₂ (wrong), not at x₃ (correct) |
| Delta | η = 0.1, bipolar sigmoid, one step on x₁ | [0.9828, −0.9656, −0.0258, 0.5] | Small, smooth step scaled by f′ = 0.0904 |
| Correlation | η = 1, one step on x₁ (t = −1) | [0, 1, −1.5, 0.5] | Adds t·x whether or not the output is right |
| Competitive | w₁ = [0.5, 0.5], w₂ = [0.9, 0.1], x = [0.2, 0.8], η = 0.5 | winner w₁ → [0.35, 0.65] | Only the winner moves, halfway to x |

**Verification:** after the perceptron cycle, a second pass gives net = 1.75, −0.55, 0.6 → outputs 1, −1, 1; x₂ and x₃ are now correct, x₁ still needs another cycle, as expected of an error-driven rule.

### 8. Strengths and weaknesses

| Rule | Strength | Weakness |
|---|---|---|
| Hebbian | Simple, biologically plausible, no teacher | Unbounded weight growth; no error correction |
| Perceptron | Guaranteed convergence for separable data | Fails on non-separable data (XOR) |
| Delta | Minimises error smoothly; extends to multilayer nets | Needs differentiable f; slower; local minima in multilayer nets |
| Correlation | One-pass training; good for memories | No error correction; crosstalk with correlated patterns |
| Competitive | Finds clusters without labels | Some units may never win ("dead" units); number of clusters fixed |

### 9. Applications
- **Hebbian / correlation:** associative memories, BAM, Hopfield networks.
- **Perceptron:** linear classifiers (e.g. AND/OR, simple pattern classes).
- **Delta / LMS:** Adaline, adaptive filters, noise cancellation; backpropagation networks.
- **Competitive:** clustering, vector quantisation, Kohonen self-organising maps.

### 10. Conclusion
All five rules fit **Δw = η r x**; they differ in whether a teacher's target t enters r, and whether the output is thresholded, continuous or competitive. Supervised rules (perceptron, delta, correlation) learn mappings; unsupervised rules (Hebbian, competitive) discover structure.

---

## Q7(b) CNN and RNN: workflow and principles (7 marks)

> [!question] Q7(b) · 7 marks · CO4 (exact wording from the paper)
> Explain the operational workflow and architectural principles of Deep Convolutional Neural Networks (CNN) and Recurrent Neural Networks (RNN). How do CNNs handle spatial feature extraction and RNNs process temporal sequences?

**Page plan:** Page 1: introduction, definitions, Diagram 1 (CNN) · Page 2: CNN workflow, how it handles spatial features, convolution example · Page 3: Diagram 2 (RNN), RNN workflow, how it handles temporal sequences, memory example · Page 4 (half): comparison table, advantages/limitations, conclusion.

### 1. Introduction
Plain fully connected networks ignore the structure in data: they treat a pixel in one corner the same as its neighbour, and a word at the start of a sentence the same as one at the end. A **CNN** exploits **spatial** structure (neighbouring pixels are related); an **RNN** exploits **temporal** structure (the order of a sequence matters). Both are trained by backpropagation.

### 2. Definitions

> [!note] Definitions
> A **Convolutional Neural Network (CNN)** is a feedforward network in which some layers compute **convolutions**: small learnable filters slide over the input and the same filter weights are used at every position, producing feature maps; pooling and fully connected layers follow.
> A **Recurrent Neural Network (RNN)** is a network with a **feedback loop**: it processes a sequence one element at a time and keeps a **hidden state** hₜ that depends on the current input and the previous state, so it remembers what came before.

### 3. CNN: architecture and workflow
> [!example] Draw this: Diagram 1
~~~
 image ─► [CONV + ReLU] ─► [POOL] ─► [CONV + ReLU] ─► [POOL] ─► flatten ─► [FULLY CONNECTED] ─► softmax ─► class
  28×28     feature maps     downsample   deeper features                                       ("7")
            26×26 (3×3)      13×13 (2×2)
~~~
**Workflow:**
1. **Convolution layer:** small learnable filters (kernels, e.g. 3×3) slide over the image; each position computes a weighted sum of a local patch, producing a **feature map**. A 3×3 filter on a 28×28 image gives a 26×26 map (28 − 3 + 1).
2. **ReLU** after each convolution adds non-linearity (f(x) = max(0, x)).
3. **Pooling (max/average):** shrinks the feature map (e.g. 2×2 max: 26×26 → 13×13), keeping the strongest responses.
4. **Repeat** conv + pool: early filters detect edges; deeper ones detect shapes and objects.
5. **Flatten + fully connected + softmax:** combine the features into class probabilities.
6. **Training:** backpropagation; the filter weights are learned, not hand-designed.

### 4. How a CNN handles spatial features
- **Local receptive field:** each neuron sees only a small patch, so it learns local patterns (edges, corners).
- **Weight sharing:** the same filter is used at every position, so parameters are few and a feature is detected wherever it appears (**translation invariance**).
- **Pooling:** gives tolerance to small shifts and reduces computation.
- **Hierarchy:** edges → textures → parts → objects, layer by layer.

**Mini example: a vertical-edge filter.** A 6×6 image, left half dark (0), right half bright (1); filter K = [ [−1, 0, 1], [−1, 0, 1], [−1, 0, 1] ] (stride 1, no padding).
One position: the patch over columns 2-4 (counting from 1) has rows [0, 0, 1], so each row gives (−1)(0) + 0(0) + 1(1) = 1, and three rows give **3**.

| Step | Result |
|---|---|
| Feature map (6 − 3 + 1 = 4 × 4), every row | [0, 3, 3, 0] |
| Meaning | 3 where the filter sits on the edge, 0 on flat regions |
| 2×2 max pooling | [ [3, 3], [3, 3] ]: "edge present" survives, map is 4 times smaller |

**Why weight sharing matters:** a fully connected layer from a 28×28 image (784 inputs) to a 26×26 layer (676 units) needs 784 × 676 = **529,984** weights; one 3×3 convolution filter producing the same 26×26 map needs **9 weights + 1 bias**.

### 5. RNN: architecture and workflow
> [!example] Draw this: Diagram 2
~~~
  folded:          unrolled in time:
   ┌──┐             x₁        x₂        x₃
   ▼  │              ▼         ▼         ▼
  [h]─┘    ═►   h₀─►[h₁]─W_hh─►[h₂]─W_hh─►[h₃]
   ▲                 ▼         ▼         ▼
   x                 y₁        y₂        y₃
~~~
**Workflow:**
1. Start with h₀ = 0.
2. At each time step: **hₜ = f(W_xh xₜ + W_hh hₜ₋₁ + b)**, output **yₜ = g(W_hy hₜ)** (f usually tanh).
3. **Shared weights across time:** the same W_xh, W_hh, W_hy at every step, so any sequence length works.
4. **Training: backpropagation through time (BPTT):** unroll the network over the sequence and backpropagate through all time steps.

### 6. How an RNN handles temporal sequences
- It processes one element at a time and **carries context forward** in hₜ, a summary of everything seen so far (e.g. the next word depends on the earlier words).
- **Memory example** (scalar RNN, hₜ = tanh(0.5xₜ + 0.8hₜ₋₁), input 1 at t = 1 and then zeros):

| t | xₜ | hₜ | Meaning |
|---|---|---|---|
| 1 | 1 | tanh(0.5) = 0.4621 | input stored in the state |
| 2 | 0 | tanh(0.8 × 0.4621) = 0.3537 | still remembered with no new input |
| 3 | 0 | 0.2757 | fading |
| 4 | 0 | 0.2170 | fading further |

- **Problem:** the gradient through time is multiplied by W_hh (times f′) at every step. With 0.8 per step, 10 steps give 0.8¹⁰ = 0.107 and 20 steps give 0.0115 (**vanishing**); with 1.2 per step, 10 steps give 6.19 (**exploding**). So plain RNNs forget long-range context.
- **LSTM/GRU** add gates (input, forget, output) and a cell state that control what to keep, solving this.

### 7. Comparison

| Basis | CNN | RNN |
|---|---|---|
| Data | Grid / spatial (images) | Sequential / temporal (text, speech, sensor streams) |
| Key idea | Convolution + weight sharing over space | Recurrence + weight sharing over time |
| Memory | None between inputs | Hidden state carries the past |
| Connections | Feedforward | Feedback loop |
| Training | Backpropagation | Backpropagation through time |
| Applications | Image classification, object detection, medical imaging | Speech recognition, translation, time-series forecasting (e.g. IoT sensor data) |

| Network | Advantages | Limitations |
|---|---|---|
| CNN | Few parameters; shift-tolerant; learns features automatically | Needs much labelled data; fixed-size input; ignores order in time |
| RNN | Any sequence length; remembers context | Vanishing/exploding gradients; slow sequential training |

### 8. Conclusion
CNNs and RNNs are both trained with backpropagation; they add structural assumptions (locality in space, order in time) that let them learn far more efficiently than plain fully connected networks. Use a CNN for images and grids, an RNN (or LSTM/GRU) for sequences.

---
Previous: [[PU 2026-11-21 Section B (Unit II)]] · Next: [[PU 2026-11-21 Section D (Unit IV)]] · Back to [[NN Pre-University 2026-11-21 Solutions]]
