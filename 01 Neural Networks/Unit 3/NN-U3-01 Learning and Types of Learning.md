---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Introduction to learning and type of learning"
priority: "P1 — very high"
past_paper_count: 4
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit III · Topic 1: Learning and Types of Learning (exam-answer format)

*[outside prof's notes]: Haykin ch. 2 (learning processes), Zurada ch. 2 (learning rules, general learning rule), Sivanandam & Deepa ch. 2 (types of learning)* · [[NN-U3 - Quick Revision]] · [[NN - Home]]

> [!danger] ⭐ PRIORITY 1: asked in the real GU university paper as a long answer, or in both papers. Study this first and write it at full length.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - GU Q1(c) Define unsupervised learning [2]
> - GU Q5 Explain the concept of supervised learning network (+ perceptron) [14]
> - GU Q6 Define learning (+ Hebbian and delta rules) [14]
> - PU Q7(a) Compare learning rules and supervisory paradigms [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list.

---

## Part A — Understand it
**Builds on:** [[NN-U1-01 Need of ANN]] · [[NN-U2-04 Adaline]]

**The problem.** A neural network is only a set of neurons joined by weighted links, and everything it "knows" sits in the numbers on those links. A freshly built network has random or zero weights, so it knows nothing. For any real task there are far too many weights to set by hand, so the network must find good values itself, from data. Changing the weights from data so that the network does its job better is what we call **learning**.

**The core idea.** To change a weight sensibly, the network needs some information about whether it is doing well. The three types of learning are simply three answers to "what information is available?". If a teacher supplies the correct output for every input, the network can compute an **error** (desired minus actual) and correct itself — **supervised** learning. If nobody supplies anything, the network can only look at the inputs themselves and group what is similar — **unsupervised** learning. If a critic only says "good" or "bad" after the fact, the network must strengthen whatever earned reward — **reinforcement** learning.

**How it works inside.** Zurada noticed that all the classical rules share one shape: **Δw = c · r · x**. The weight change is always the input vector x, scaled by a learning constant c and by a **learning signal r**. The input is there because a weight can only be blamed or credited for what flowed through it — if its input is 0, it did nothing and should not change. The learning signal is where the rules differ: Hebbian uses the neuron's own output o, correlation uses the target d, perceptron uses the error d − o, delta uses the error times the slope f′(net). Supervised rules contain d; unsupervised ones do not.

**Why it works.** Moving w in the direction of x increases wᵀx (the neuron's response to that input); moving it against x decreases it. So the sign of r decides whether the network should respond more or less strongly to this input next time, and the size of r decides how much. Every rule in this unit is a different policy for choosing that sign and size.

**Where it breaks.** Supervised learning needs labelled data, which is expensive. Unsupervised learning finds clusters, but they may not match the classes we care about. Reinforcement learning is slow because a single reward number carries little information and often arrives late. And none of the single-neuron rules can train hidden neurons — that needs backpropagation, at the end of this unit.

---

## Part B — 14-mark answer (about 7–8 pages)

> [!tip] Exam focus
> **(a) Asked in the real papers:** GU Q6 "Define Learning. And also explain Hebbian Learning Rule and Delta Learning Rule." [14] · GU Q5 "Explain the concept of Supervised Learning Network and also explain in detail Architecture of Perceptron Network." [14] · GU Q1(c) "Define unsupervised Learning." [2] · PU Q7(a) comparison of the five learning rules [7] (answered in Part C).
> **(b) Likely 14-mark variants and (c) what to write, in order:**
> 1. *"What is learning? Explain the types of learning with neat block diagrams."* → the whole of Part B in order, §1–§13.
> 2. *"Define learning. Explain the Hebbian and delta rules."* (GU Q6) → §1, §2, Diagram 1, §5 table, §7 general rule (≈ 2 pages); then the Hebbian half from [[NN-U3-02 Hebbian Learning Rule]] Part B §2–§7 and the delta half from [[NN-U3-05 Delta Learning Rule]] Part B §2–§7. Worked full answer: [[GU T-11680 Units III-IV (Q6-Q9)]].
> 3. *"Explain the concept of supervised learning network"* + perceptron architecture (GU Q5) → §1, §2, §4.1 with Diagram 2, §6 with Diagrams 5–6, §5 table (≈ 3 pages); then the architecture, algorithm and AND table from [[NN-U2-03 Perceptron Network]].
> 4. *"Explain the general learning rule and compare the learning rules."* → §2, §7 with Diagram 7 and the learning-signal table, §8 worked example, then Part C §4–§7 of this note.

**Likely questions [predicted]:** "What is learning in neural networks? Explain the different types of learning with neat block diagrams." · "Differentiate supervised, unsupervised and reinforcement learning." · "Explain the general learning rule and show how the learning rules follow from it." (the predicted ones are not from a real GU paper) · **Asked:** "Compare and contrast different learning rules in neural networks: Hebbian Learning, Perceptron Learning, Correlation Learning, Delta Learning, and Competitive Learning (Winner-Take-All) with their mathematical weight update formulations and supervisory paradigms." [Pre-University 21-11-2026, Q7(a), 7 marks]

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) with its three implications · parameter vs structure learning table |
| 2 | Diagram 1 (classification tree of learning) · supervised learning: Diagram 2 + points |
| 3 | Unsupervised learning: Diagram 3 + points · reinforcement learning: Diagram 4 + points |
| 4 | Comparison table of the three types · general training algorithm (steps) · Diagram 5 (flowchart) |
| 5 | Diagram 6 (error vs epoch graph) · general learning rule (Zurada) · Diagram 7 |
| 6 | Learning-signal table · worked example (same input, four rules) |
| 7 | Online vs batch table · Haykin's five rules · characteristics |
| 7½–8 | Advantages/limitations table · applications · conclusion |

### 1. Introduction
- An ANN is made of neurons joined by weighted links; whatever the network "knows" is stored in the **values of the weights**.
- A new network has random or zero weights, so it knows nothing. It becomes useful only after the weights are set to suitable values.
- Setting the weights by hand is impossible for large networks, so the network sets them itself from data — this is **learning** (also called **training**).
- The main property that makes ANNs different from conventional programs is exactly this: they are **trained, not programmed**.
- Learning happens in small steps: show an input, see the response, change each weight a little, repeat until the behaviour is good enough.

### 2. Definition (draw a box around it)
> [!note] Definition
> **Learning** in a neural network is the process by which the free parameters of the network (its **weights** and **biases**) are adapted, through stimulation by the environment in which the network is embedded (the training data), so that the network performs its task better. The type of learning is decided by the way the parameter changes take place. (Haykin)

Three things are implied by this definition (write them as a list):
1. The network is **stimulated** by an environment (it receives input patterns).
2. It **changes its free parameters** (weights, biases) as a result.
3. It then **responds in a new, better way** to the environment.

### 3. Parameter learning vs structure learning (Sivanandam)

| | Parameter learning | Structure learning |
|---|---|---|
| What changes | Values of the weights and biases | The network itself: number of neurons, layers, connections |
| Network shape | Fixed | Changes during learning |
| Example | Perceptron, delta rule, backpropagation | Adding hidden neurons until the error is small; pruning weak connections |
| In this syllabus | Everything in Unit III and IV | Mentioned only |

- **Parameter learning** is what every rule in this unit does: Δw is computed and added to w.
- **Structure learning** decides *how big* the network should be; in practice it is often done by trial and error (see "number of hidden units" in [[NN-U3-08 Backpropagation Numerical and Learning Factors]]).

### 4. Types of learning (the core of the answer)
The weight change needs some information about whether the network is doing well. Depending on **what information is available**, learning is of three types.

> [!example] ✏️ Draw this — Diagram 1: classification of learning
> *Label:* the two kinds (parameter, structure), the three paradigms, and two or three rules under each.
~~~
                          LEARNING IN AN ANN
                                  │
             ┌────────────────────┴────────────────────┐
     PARAMETER learning                         STRUCTURE learning
     (change w and b)                           (change neurons / links)
             │
   ┌─────────┼──────────────────────┐
SUPERVISED       UNSUPERVISED            REINFORCEMENT
(teacher, d)     (no teacher)            (critic, reward)
   │                  │                        │
 perceptron        Hebbian                 reward / penalty
 delta, LMS        competitive (WTA)       learning
 correlation
 backpropagation
~~~

#### 4.1 Supervised learning (learning with a teacher)
> [!example] ✏️ Draw this in the exam — Diagram 2: supervised learning (with a teacher)
> *Label:* network, actual output y, desired output d (teacher), comparator d − y, error signal fed back.
~~~
                         ┌───────────────┐
   input x ─────────────►│ NEURAL NETWORK │───────────► actual output y
                         │   weights W    │                  │
                         └───────▲───────┘                  ▼
                                 │                    ┌──────────┐
                                 │                    │ compare  │◄──── desired output d
                                 │                    │  d − y   │      (from the TEACHER)
                                 │                    └────┬─────┘
                                 │      error signal       │
                                 └─────────────────────────┘
                              weights changed to reduce the error
~~~
- **What:** every training input x comes with its **desired (target) output d**, supplied by a "teacher" (a labelled data set).
- **How:** the network computes its actual output y, the difference **error = d − y** is formed, and the weights are changed to make the error smaller. This repeats over all patterns, many times (epochs), until the error is acceptable.
- **Why it works:** the error tells both the **direction** and the **size** of the needed correction.
- **Rules of this type:** perceptron rule, delta rule, Widrow–Hoff (LMS) rule, correlation rule, backpropagation.
- **Example:** handwritten digit recognition — each image is labelled with its digit; a wrong answer produces an error that corrects the weights.
- **Drawback:** needs labelled data, which is costly to collect.

#### 4.2 Unsupervised learning (learning without a teacher / self-organisation)
> [!example] ✏️ Draw this in the exam — Diagram 3: unsupervised learning (no teacher)
> *Label:* network, input-only adjustment block; write "NO target, NO error" clearly.
~~~
                         ┌───────────────┐
   input x ─────────────►│ NEURAL NETWORK │───────────► output y
                         │   weights W    │             (cluster / feature)
                         └───────▲───────┘
                                 │
                 ┌───────────────┴───────────────┐
                 │ adjusts itself from the INPUT  │
                 │ only (similarity, correlation, │
                 │ statistics) — NO target, NO    │
                 │ error signal                   │
                 └────────────────────────────────┘
~~~
- **What:** only inputs are given; there is **no desired output** and therefore no error.
- **How:** the network changes its weights according to regularities in the inputs: inputs that occur together strengthen their connections (Hebbian), or neurons compete and the winner moves towards the input (competitive). Similar inputs end up producing the same output.
- **Result:** the network discovers **clusters, categories or features** on its own; the meaning of each cluster is decided by us afterwards.
- **Rules of this type:** Hebbian rule, competitive (winner-take-all) rule. (Kohonen self-organising maps also belong here but are outside this syllabus.)
- **Example:** grouping customers by buying behaviour when no labels exist.

#### 4.3 Reinforcement learning (learning with a critic)
> [!example] ✏️ Draw this in the exam — Diagram 4: reinforcement learning (critic)
> *Label:* network, action y, critic, environment, reinforcement signal fed back to the weights.
~~~
                         ┌───────────────┐
   input x ─────────────►│ NEURAL NETWORK │───────────► action / output y
                         │   weights W    │                  │
                         └───────▲───────┘                  ▼
                                 │                    ┌──────────┐
                                 │                    │  CRITIC  │◄──── environment
                                 │                    │ good/bad │
                                 │                    └────┬─────┘
                                 │  reinforcement signal    │
                                 └───── (reward / penalty) ─┘
~~~
- **What:** the network is told only **how good** its output was (a scalar reward or penalty), not what the correct output should have been.
- **How:** outputs that earn reward are made more likely (weights strengthened); outputs that earn penalty are made less likely.
- **Position between the other two:** more information than unsupervised (there *is* feedback), less than supervised (the feedback has no detail). Sivanandam calls it a form of supervised learning where only critic information is available.
- **Delayed reward:** often the reward comes only after many actions (win/lose at the end of a game), which makes learning slow.
- **Example:** a robot learning to walk — it is "rewarded" for distance covered, never told the exact joint angles.

### 5. Comparison of the three types (always include)

| Basis | Supervised | Unsupervised | Reinforcement |
|---|---|---|---|
| Teacher / target | Yes: desired output d for each input | None | Only a critic (good/bad) |
| Signal used for learning | Error d − y (direction + size) | Input statistics, similarity | Scalar reward / penalty |
| Learns | Input → output mapping | Clusters, features, structure | Actions that maximise reward |
| Training data | Labelled pairs (x, d) | Unlabelled x | x + reward from environment |
| Speed | Fast (detailed feedback) | Moderate | Slow (weak, often delayed feedback) |
| Rules in Unit III | Perceptron, correlation, delta, LMS, backprop | Hebbian, competitive | — |
| Example | Digit recognition | Customer grouping | Game playing, robot walking |

### 6. How learning proceeds: the general training algorithm
Whatever the type, training follows one loop. The weights start at zero or small random values. A training pattern is shown, the network computes its output, a **learning signal** is formed from whatever information is available (the error for supervised learning, the output or the winner for unsupervised, the reward for reinforcement) and every weight is changed a little. One pass over all patterns is an **epoch**. After each epoch a **stopping criterion** is checked: total error below a target Eₘₐₓ, a fixed number of epochs, or no weight change during a whole epoch.

1. **Initialise** the weights (0 or small random) and choose the learning constant c (and Eₘₐₓ).
2. **Present** a pattern x; compute net = wᵀx and the output o = f(net).
3. **Form the learning signal** r (it uses d only if learning is supervised).
4. **Update:** w ← w + c · r · x.
5. **End of epoch:** test the stopping criterion; if it is not met, start the next epoch.

> [!example] ✏️ Draw this — Diagram 5: flowchart of training
> *Label:* initialise, present x, compute o, learning signal r, update w, the two decision boxes (end of epoch? stop?).
~~~
   START: initialise w (0 or small random), choose c
                  │
                  ▼
   ┌─► present next training input x  ◄──────────────┐
   │              │                                   │
   │              ▼                                   │
   │   compute net = wᵀx ,  o = f(net)                │
   │              │                                   │
   │              ▼                                   │
   │   learning signal r  (uses d if supervised)      │
   │              │                                   │
   │              ▼                                   │
   │   update  w ← w + c · r · x                      │
   │              │                                   │
   │              ▼                 no                │
   │      last pattern of epoch? ─────────────────────┘
   │              │ yes
   │              ▼
   │   no   stop criterion met?  (E < Eₘₐₓ, max epochs, or no Δw)
   └──────────────┤
                  │ yes
                  ▼
                 STOP
~~~

> [!example] ✏️ Draw this — Diagram 6: error vs epoch (supervised learning curve)
> *Label:* axes (E, epochs), the target line Eₘₐₓ, and the epoch where training stops.
~~~
   E (total error)
    │ ●
    │    ●
    │       ●
    │           ●
    │- - - - - - - - ● - - - - - - - - - -  Eₘₐₓ (target error)
    │                     ●     ●     ●     ← first epoch below Eₘₐₓ: STOP
    └──────────────────────────────────────── epochs
       1   2   3   4   5    6     7     8
~~~
The error falls quickly at first (large errors give large corrections) and then flattens as the corrections shrink. If c is too large the curve oscillates instead of falling; if c is too small it falls very slowly.

### 7. The general learning rule (Zurada) — ties all the rules together
For neuron i with weight vector **wᵢ** and input vector **x**, the weight change at step t is

**Δwᵢ(t) = c · r(wᵢ, x, dᵢ) · x(t)**  so  **wᵢ(t+1) = wᵢ(t) + c · r · x(t)**

- **c** = **learning constant** (learning rate), a small positive number that sets the step size.
- **r** = **learning signal**: a function of the present weights, the input and (for supervised rules) the desired output dᵢ.
- **dᵢ** = desired output; it is present only in supervised rules (the teacher's signal).
- The rule says: **every weight moves along the direction of its own input**, by an amount set by the learning signal. A weight whose input is 0 does not change.

> [!example] ✏️ Draw this in the exam — Diagram 7 (Zurada's general learning rule)
~~~
   x₁ ──(wᵢ₁)──┐
   x₂ ──(wᵢ₂)──┼──► [ neuron i : oᵢ = f(wᵢᵀx) ] ──► oᵢ
    ⋮           │                                   │
   xₙ ──(wᵢₙ)──┘                                   ▼
        ▲                         ┌────────────────────────────────┐
        │                         │ LEARNING SIGNAL GENERATOR       │◄── dᵢ (only if
        │                         │ r = r(wᵢ, x, dᵢ)                │     supervised)
        │                         └───────────────┬────────────────┘
        │          ┌──────────┐                   │ r
        └──────────│ Δwᵢ = c·r·x │◄─────────────────┘
                   └──────────┘◄──── x, c
~~~

**The learning signal for each rule (the table that earns marks)**

| Rule | Learning signal r | Δwᵢ | Type |
|---|---|---|---|
| Hebbian | oᵢ = f(wᵢᵀx) | c · oᵢ · x | Unsupervised |
| Perceptron | dᵢ − oᵢ (oᵢ = sgn(wᵢᵀx)) | c (dᵢ − oᵢ) x | Supervised |
| Correlation | dᵢ | c · dᵢ · x | Supervised |
| Delta | (dᵢ − oᵢ) f′(netᵢ) | c (dᵢ − oᵢ) f′(netᵢ) x | Supervised |
| Widrow–Hoff (LMS) | dᵢ − wᵢᵀx | c (dᵢ − wᵢᵀx) x | Supervised |
| Competitive (WTA) | winner only | α (x − wₘ) for winner m | Unsupervised |

(The competitive rule does not fit the c·r·x pattern exactly — it moves w towards x — but it is listed with the others in Zurada.)

### 8. Small worked example — same input, four rules
One input, four learning signals, to show that only r changes. Data (used in every rule note of this unit): **w = [1, −1, 0, 0.5]**, **x₁ = [1, −2, 1.5, 0]**, so **net = wᵀx₁ = 1 + 2 + 0 + 0 = 3**; desired output d = −1.

| Rule | c | r | Calculation | Δw |
|---|---|---|---|---|
| Hebbian | 1 | o = sgn(3) = 1 | 1 × 1 × x₁ | [1, −2, 1.5, 0] |
| Perceptron | 0.1 | d − o = −1 − 1 = −2 | 0.1 × (−2) × x₁ | [−0.2, 0.4, −0.3, 0] |
| Correlation | 1 | d = −1 | 1 × (−1) × x₁ | [−1, 2, −1.5, 0] |
| Delta (bipolar sigmoid) | 0.1 | (d − o)f′ = (−1.9051)(0.0904) | 0.1 × (−0.1722) × x₁ = −0.0172 x₁ | [−0.0172, 0.0344, −0.0258, 0] |

Look at the table: every Δw is a multiple of the same x₁; the fourth component never changes because x₁ has 0 there. (All values computed and checked; full step tables are in the individual rule notes.)

### 9. Other ways learning is classified (adds depth)
- **Online (incremental, pattern) vs offline (batch) learning:** online updates the weights after every pattern; batch adds up the changes for a whole epoch and updates once.

| Basis | Online (incremental) | Batch (offline) |
|---|---|---|
| When w changes | After every pattern | Once per epoch (sum of all Δw) |
| Path to the minimum | Noisy, zig-zag | Smooth |
| Memory needed | Low | Must store the summed Δw |
| Suits | Large or changing data | Small, fixed data sets |
| Example | Perceptron and delta rules as taught | Batch gradient descent |

- **Haykin's five basic learning rules:** error-correction learning (perceptron, delta), memory-based learning (store examples, answer by nearest neighbour), Hebbian learning, competitive learning, and Boltzmann learning (a stochastic rule; outside this syllabus).
- **Learning paradigm vs learning rule:** the *paradigm* is supervised / unsupervised / reinforcement (what feedback exists); the *rule* is the formula for Δw. Do not mix the two in the exam.

### 10. Characteristics of learning in ANNs
1. **Knowledge goes into weights:** after learning, the rules of the task are stored implicitly in the weight values.
2. **Iterative and gradual:** small changes over many presentations (except one-shot Hebb/outer-product storage in Unit IV).
3. **Local:** each weight changes using only information available at that connection (its input, the neuron's output or error).
4. **Controlled by the learning rate c:** too small → slow; too large → unstable.
5. **Leads to generalisation:** a well-trained network answers correctly for inputs it never saw.
6. **Needs a stopping rule:** a target error, a fixed number of epochs, or no further weight change.

### 11. Advantages and limitations of each type

| Type | Advantages | Limitations |
|---|---|---|
| Supervised | Accurate; clear goal; error tells exactly what to fix | Needs large labelled data; can overfit |
| Unsupervised | No labels needed; finds hidden structure | Clusters may not match the classes we want; hard to evaluate |
| Reinforcement | Learns from interaction; no labelled answers needed | Slow; reward may be delayed; needs many trials |

### 12. Applications (one line each)
- **Supervised:** character and speech recognition, medical diagnosis, load and price forecasting.
- **Unsupervised:** customer segmentation, data compression, feature extraction, anomaly detection.
- **Reinforcement:** game playing, robot control, adaptive traffic-signal control.

### 13. Conclusion
- Learning is the adaptation of weights from data; it is what lets an ANN solve problems with no written algorithm.
- By the information available it is supervised (teacher, error), unsupervised (no target) or reinforcement (critic, reward).
- Zurada's general rule **Δw = c · r · x** unifies the classical rules; each rule is a different learning signal r.
- The rest of Unit III studies these rules one by one and ends with backpropagation, the supervised rule for multilayer networks.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "Compare and contrast different learning rules in neural networks: Hebbian Learning, Perceptron Learning, Correlation Learning, Delta Learning, and Competitive Learning (Winner-Take-All) with their mathematical weight update formulations and supervisory paradigms." [Pre-University 21-11-2026, Q7(a)]

*Page plan: Page 1: introduction, definition with the general rule, Diagram 1 (general learning rule), the three supervisory paradigms · Page 2: Diagram 2 (classification), the five rules one by one · Page 3: main comparison table, worked one-step table on the same data · Page 3½–4: strengths/weaknesses, conclusion.*

### 1. Introduction
A neural network learns by changing its weights. A **learning rule** is the formula that says how much each weight changes for a given input. Zurada showed that the common rules (Hebbian, perceptron, delta, correlation, competitive) are all one formula with a different **learning signal**, which makes them easy to compare. They also differ in the **supervisory paradigm**: whether a teacher supplies the correct output.

### 2. Definition
> [!note] Definition
> A **learning rule** is a procedure for updating the weights of a network from training data so that its performance improves. **General learning rule (Zurada):** **Δwᵢ = η · r · xᵢ**, where η is the learning rate, xᵢ the input on that weight, and **r the learning signal**, a function of the weights, the input and (for supervised rules) the target t.

> [!example] ✏️ Draw this (Diagram 1: general learning rule)
~~~
   x ──► [ neuron: w ] ──► y
              ▲             │
              │             ▼
     Δw = η·r·x ◄── [ learning-signal generator r(w, x, t) ] ◄── t (only if supervised)
~~~

### 3. Supervisory paradigms
- **Supervised (with a teacher):** each input comes with a target t; the error t − y guides the change (perceptron, delta, correlation).
- **Unsupervised (no teacher):** only inputs are given; weights follow regularities in the data, such as co-activity or similarity (Hebbian, competitive).
- **Reinforcement (with a critic):** only a reward or penalty says how good the output was, not what it should have been.

> [!example] ✏️ Draw this (Diagram 2: classification of the rules)
~~~
                      learning rules
          ┌────────────────┴────────────────┐
     supervised                         unsupervised
  ┌──────┼──────────┐                   ┌─────┴──────┐
 Perceptron  Delta  Correlation       Hebbian   Competitive (WTA)
~~~

### 4. The five rules
1. **Hebbian (r = y):** Δwᵢ = η y xᵢ. "Fire together, wire together": a weight grows when input and output are active together. No target, so **unsupervised**; weights can grow without bound.
2. **Perceptron (r = t − y, y = sgn(wᵀx)):** Δwᵢ = η(t − y)xᵢ. Changes weights only when the output is wrong; **converges** if the classes are linearly separable.
3. **Delta (r = (t − y)f′(y_in)):** Δwᵢ = η(t − y)f′(y_in)xᵢ. Gradient descent on the squared error; needs a continuous, differentiable f. With linear f it is the Widrow-Hoff LMS (Adaline) rule; extended to hidden layers it becomes backpropagation.
4. **Correlation (r = t):** Δwᵢ = η t xᵢ. Hebbian with the **target** in place of the output; weights start at 0; used to build associative memories.
5. **Competitive / winner-take-all:** output units compete and only the winner m (largest wₘᵀx) learns: Δwₘ = η(x − wₘ); others unchanged. **Unsupervised**; weight vectors move to cluster centres.

> [!example] ✏️ Draw this (Diagram 3: how each rule moves the weight vector)
> *Label:* w(old), x, w(new) and the direction of the step for each rule.
~~~
   Hebbian       w ← w + c·o·x       moves ALONG x if o = +1, AGAINST x if o = −1
   Perceptron    w ← w + c(d − o)x   o = −1, d = +1 → turns TOWARDS x
                                     o = +1, d = −1 → turns AWAY from x
                                     o = d          → no change
   Correlation   w ← w + c·d·x       moves along x × target (every pattern)
   Delta         w ← w + c(d − o)f′x  small step, size ∝ error × slope
   Competitive   wₘ(old) ●──────────●──────────────────● x
                                wₘ(new) = wₘ + η(x − wₘ)  (winner only)
~~~

### 5. Main comparison table

| Rule | Learning signal r | Weight update | Paradigm | Activation | Initial weights |
|---|---|---|---|---|---|
| Hebbian | y | Δwᵢ = η y xᵢ | Unsupervised | Any | Small random (or 0) |
| Perceptron | t − y | Δwᵢ = η (t − y) xᵢ | Supervised | Bipolar/binary step | Any |
| Delta | (t − y) f′(y_in) | Δwᵢ = η (t − y) f′(y_in) xᵢ | Supervised | Continuous, differentiable | Any |
| Correlation | t | Δwᵢ = η t xᵢ | Supervised | Any | 0 |
| Competitive (WTA) | winner only | Δwₘ = η (x − wₘ) | Unsupervised | Continuous | Random, normalised |

### 6. Worked comparison on the same data (Zurada)
**Given:** w¹ = [1, −1, 0, 0.5]; x₁ = [1, −2, 1.5, 0], x₂ = [1, −0.5, −2, −1.5], x₃ = [0, 1, −1, 1.5]; targets t = −1, −1, 1; sgn = bipolar step.

**One full substitution (perceptron, η = 0.1, input x₁):** net = 1(1) + (−1)(−2) + 0(1.5) + 0.5(0) = 3 → y = sgn(3) = 1; t = −1, so Δw = 0.1(−1 − 1)x₁ = −0.2x₁ = [−0.2, 0.4, −0.3, 0] → w = [0.8, −0.6, −0.3, 0.5]. The output was wrong, so the weights moved away from x₁.

| Rule | Setting | Result | What it shows |
|---|---|---|---|
| Hebbian | η = 1, full cycle x₁, x₂, x₃ | [1, −3.5, 4.5, 0.5] | Weights keep growing; no target used |
| Perceptron | η = 0.1, full cycle | [0.6, −0.5, 0.1, 0.8] | Changed at x₁ and x₂ (wrong), not at x₃ (right) |
| Delta | η = 0.1, bipolar sigmoid, one step on x₁ | [0.9828, −0.9656, −0.0258, 0.5] | Small smooth step scaled by f′ = 0.0904 |
| Correlation | η = 1, one step on x₁ (t = −1) | [0, 1, −1.5, 0.5] | Adds t·x whether or not the output is right |
| Competitive | w₁ = [0.5, 0.5], w₂ = [0.9, 0.1], x = [0.2, 0.8], η = 0.5 | winner w₁ → [0.35, 0.65] | Only the winner (net 0.5 vs 0.26) moves, halfway to x |

### 7. Strengths and weaknesses

| Rule | Strength | Weakness |
|---|---|---|
| Hebbian | Simple, biologically plausible, no teacher | Unbounded growth; no error correction |
| Perceptron | Guaranteed convergence if separable | Fails on XOR |
| Delta | Smooth error minimisation; extends to multilayer nets | Needs differentiable f; slower |
| Correlation | One-pass training; good for memories | Crosstalk between correlated patterns |
| Competitive | Finds clusters without labels | Some units never win ("dead" units) |

### 8. Conclusion
All five rules fit **Δw = η r x**; they differ in whether a teacher's target enters r and whether the output is thresholded, continuous or competitive. Supervised rules (perceptron, delta, correlation) learn mappings; unsupervised rules (Hebbian, competitive) discover structure in the data.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker: **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) What is learning in a neural network?
**Definition (Haykin).** **Learning** is the process by which the free parameters of a neural network (its **weights and biases**) are adapted, through stimulation by the environment in which it is embedded (the training data), so that the network performs its task better.

**Explanation.** Everything a network "knows" is stored in its weights. A new network has zero or random weights and knows nothing. During learning it is shown inputs, its response is checked (against a target, a critic or the data's own structure), and each weight is changed a little by a learning rule, Δw. This is repeated over many patterns and epochs until the behaviour is good enough. This is why ANNs are said to be **trained, not programmed**.

~~~
   environment (data) ──► network responds ──► learning rule computes Δw
          ▲                                           │
          └────────── w(new) = w(old) + Δw ◄──────────┘
~~~

**Key points.**
- Three steps: stimulated by input → changes its parameters → responds better.
- **Parameter learning** changes weights; **structure learning** changes the number of neurons or connections.
- Types: supervised, unsupervised, reinforcement.
- Every rule in Unit III is a form of Δw = η r x.

**Example.** A perceptron with w = b = 0 learns bipolar AND by correcting its weights on each wrong output, ending at w = (1, 1), b = −1.

**Conclusion.** Learning is automatic adjustment of weights from data.

### (b) Differentiate supervised and unsupervised learning.
**Definition.** In **supervised learning**, every training input comes with a desired (target) output from a teacher, and the error between target and actual output guides the weight changes. In **unsupervised learning**, only inputs are given; the network adjusts its weights from regularities in the data and forms its own groups.

**Explanation.** Supervised learning knows both the direction and the size of the correction, because the error d − y is available; it learns a mapping from input to a known output. Unsupervised learning has no error signal; it strengthens connections between co-active units (Hebbian) or lets neurons compete for inputs (competitive), so similar inputs end up producing the same output. We give meaning to the resulting clusters afterwards.

| Basis | Supervised | Unsupervised |
|---|---|---|
| Teacher / target | Yes (labelled data) | No |
| Error signal | d − y | None |
| Learns | Input → output mapping | Clusters, features |
| Rules | Perceptron, delta, correlation, backprop | Hebbian, competitive |
| Data cost | Labels needed (costly) | Raw data only |

~~~
 supervised:   x ──► NN ──► y ──► compare with d ──► error ──► Δw
 unsupervised: x ──► NN ──► y        (Δw from the input statistics only)
~~~

**Key points.**
- Supervised is accurate but needs labels.
- Unsupervised discovers structure but cannot name it.

**Example.** Digit recognition with labelled images is supervised; grouping customers by buying behaviour with no labels is unsupervised.

**Conclusion.** The difference is whether a target output is available.

### (c) What is reinforcement learning?
**Definition.** **Reinforcement learning** is learning with a **critic**: the network receives only a scalar **reward or penalty** telling it how good its output (action) was, not what the correct output should have been.

**Explanation.** The network produces an action; the environment's critic evaluates it and returns a reinforcement signal. Actions that earn reward are made more likely by strengthening the weights that produced them; actions that earn penalty are made less likely. It lies between the other two types: there is feedback (unlike unsupervised), but the feedback carries no detail about the correct answer (unlike supervised). Often the reward arrives only after many actions, which makes learning slow.

~~~
   x ──► [ NN ] ──► action y ──► [ CRITIC ] ◄── environment
           ▲                        │
           └── reward / penalty ────┘
~~~

| Learning type | Feedback received |
|---|---|
| Supervised | Correct output d (full detail) |
| Reinforcement | Good / bad score only |
| Unsupervised | None |

**Key points.**
- Feedback is evaluative, not instructive.
- Delayed reward makes credit assignment hard.
- Sivanandam treats it as a form of supervised learning with critic information only.
- Used in game playing and robot control, where only success or failure is known.

**Example.** A robot learning to walk is rewarded for distance covered but is never told the correct joint angles.

**Conclusion.** Reinforcement learning learns from reward, not from correct answers.

### (d) State Zurada's general learning rule.
**Statement.** Zurada's **general learning rule** says the change in a weight is proportional to the input on that weight and to a **learning signal r**: **Δwᵢ = η · r · xᵢ**, i.e. **w(new) = w(old) + η r x**, where η is the learning rate and r = r(w, x, t) depends on the weights, the input and (for supervised rules) the target t.

**Explanation.** Every common learning rule is this one formula with a different learning signal. If r uses only the output, the rule is unsupervised (Hebbian); if r uses the target, it is supervised (perceptron, delta, correlation). This makes the rules easy to remember and compare: learn the general form once and change only r.

| Rule | Learning signal r | Supervised? |
|---|---|---|
| Hebbian | y = f(wᵀx) | No |
| Perceptron | t − y, y = sgn(wᵀx) | Yes |
| Delta | (t − y) f′(y_in) | Yes |
| Correlation | t | Yes |

~~~
   x ──► [ w ] ──► y
          ▲        │
   Δw = η r x ◄── r(w, x, t) ◄── t (if supervised)
~~~

**Key points.**
- Δw is always along the input vector x, scaled by η·r.
- Competitive (WTA) learning updates only the winner: Δwₘ = η(x − wₘ).

**Example.** Perceptron, η = 0.1, w = [1, −1, 0, 0.5], x₁ = [1, −2, 1.5, 0], t = −1: net = 3, y = 1, r = −2, Δw = [−0.2, 0.4, −0.3, 0].

**Conclusion.** One formula, Δw = η r x, generates all the learning rules.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Three types × (diagram + 5 points) + the comparison table + the general rule with its diagram and signal table fills 7–8 pages for a 14-marker.

## Check your understanding
1. A network is trained only with "won/lost" at the end of each game. Why is this reinforcement and not supervised learning, even though there is feedback?
   *Hint:* Ask what the feedback says about the *correct* output.
2. In Δw = c·r·x, why does a weight whose input is 0 never change, whatever the rule?
   *Hint:* Look at what multiplies r.
3. Which of the five learning signals would still work if you had no labelled data, and why?
   *Hint:* Check which r contains d.

> [!tip] Remember (last-minute)
> - Learning = adapting weights/biases from data (Haykin). Parameter vs structure learning.
> - Supervised = teacher + error d − y · Unsupervised = no target, clusters · Reinforcement = critic + reward.
> - Draw all three block diagrams; the arrow back into the network is what differs.
> - General rule: **Δw = c · r · x**. r: Hebb o · perceptron d − o · correlation d · delta (d − o)f′ · LMS d − wᵀx.
> - Always end with the comparison table + conclusion.

---
Previous: [[NN-U2-04 Adaline]] · Next: [[NN-U3-02 Hebbian Learning Rule]] · [[NN-U3 - Quick Revision]]
