---
type: "topic"
subject: "Neural Networks"
unit: 4
syllabus_topics:
  - "Not in the syllabus units (asked as Q9(b) of the 21-11-2026 pre-university paper; extends Storage capacity)"
priority: "P2 — high"
past_paper_count: 1
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit IV · Topic 7: Hopfield Network Storage Capacity and Spurious States (exam-answer format)

*[outside syllabus units — asked in the 21-11-2026 pre-university paper]: Hopfield (1982, "Neural networks and physical systems with emergent collective computational abilities"); Amit, Gutfreund & Sompolinsky (1985, capacity 0.138 n and spurious states); McEliece, Posner, Rodemich & Venkatesh (1987, capacity n/(2 ln n)); Haykin ch. 13 (neurodynamics, Hopfield model); Hopfield, Feinstein & Palmer (1983, unlearning) named in the text.* · [[NN-U4 - Quick Revision]] · [[NN - Home]]

> [!warning] PRIORITY 2 — asked in one of the two real papers.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - PU Q9(b) Hopfield storage capacity, spurious states, safeguards [7]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B; here it is the real paper's Q9(b). Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list. All numbers were computed in Python.

---

## Part A — Understand it
**Builds on:** [[NN-U4-03 Auto-associative Memory Network]] · [[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]] · [[NN-U4-06 Bidirectional Associative Memory]]

**The problem.** The iterative auto-associative net feeds its output back until it stops changing. John Hopfield (1982) turned this into a precise model: **n bipolar neurons, each connected to every other**, with symmetric weights and no self-connections. Stored patterns should be stable states that the network falls into from a noisy start. Two questions follow: **how many patterns fit** before recall breaks down, and **what else is stable** besides the patterns we stored?

**The core idea.** Hopfield gave the network an **energy** E = −½ Σᵢ Σⱼ wᵢⱼ sᵢ sⱼ. When neurons are updated one at a time (asynchronously) to the sign of their net input, E can only stay the same or fall, so the state rolls downhill to a local minimum, like a ball in a landscape of valleys. Training with the Hebb rule, W = Σ sᵀs with a zero diagonal, digs a valley at each stored pattern. Recall = start near a pattern and roll into its valley.

**How capacity is limited.** When pattern k is presented, each neuron's net input is a **signal** (about n − 1, pointing the right way) plus **crosstalk** from all the other stored patterns. For random patterns the crosstalk behaves like noise whose size grows like √(P·n), so the signal-to-noise ratio is about √(n/P). As the load α = P/n grows, more bits are pushed the wrong way; the one-step estimate gives 0.36% wrong bits at α = 0.138. The full analysis (Amit, Gutfreund & Sompolinsky, 1985) shows that above **α ≈ 0.138** these errors avalanche and recall collapses: about **0.138 n** patterns can be stored. If every bit must be recalled exactly, the limit is much lower, about **n/(2 ln n)** (McEliece et al., 1987).

**Why spurious states appear.** The Hebb rule digs valleys at the stored patterns but also creates unwanted ones. Because E(−s) = E(s), every **reversed** pattern is a valley too. Combining an odd number of patterns (sign of s¹ + s² + s³) gives **mixture** valleys, shallower than the true ones. At high load, many random **spin-glass** valleys appear that resemble no pattern at all. A noisy start can roll into any of these and the network "recalls" something it never stored.

**Safeguards and limits.** Keep the load low (well under 0.138 n); make the patterns near-orthogonal or use a better rule (pseudo-inverse) to cancel crosstalk; keep W symmetric with a zero diagonal and update asynchronously so the energy argument holds; add controlled noise (**simulated annealing**, as in the Boltzmann machine) so the state can climb out of the shallow spurious valleys before settling in a deep one; or "unlearn" spurious minima. None of these makes capacity grow faster than n with the simple Hebb rule; the memory remains small for its size.

---

## Part B — 14-mark answer (about 7–8 pages)

**Likely questions [predicted]:** "Explain the discrete Hopfield network: architecture, energy function and recall algorithm." · "What is the storage capacity of a Hopfield network? What are spurious states?" · "Why is asynchronous updating used in the Hopfield net?" (The predicted ones are not from a paper.)

**Asked in the real pre-university paper:** "Discuss the theoretical storage capacity limits of Hopfield and Associative Memory Networks. What are Spurious States, and what algorithmic safeguards exist to prevent network convergence into local spurious energy minima?" [Pre-University 21-11-2026, Q9(b), 7 marks; full answer in Part C below].

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (Hopfield network) · training rule |
| 2 | Asynchronous recall algorithm · Diagram 2 (recall flowchart) · Diagram 3 (synchronous vs asynchronous) |
| 3 | Energy function and convergence · worked numerical (store, recall, energy) |
| 4 | Storage capacity: crosstalk analysis, 0.138 n, n/(2 ln n), tables |
| 5 | Spurious states: reversed, mixture (numerical), spin-glass · Diagram 4 (energy landscape) |
| 6 | Safeguards with table |
| 7 | Characteristics · advantages/limitations · applications |
| 7½ | Comparison table · conclusion |

### 1. Introduction
- An associative memory that feeds its output back until it settles can clean very noisy inputs, but it must be shown to settle.
- **Hopfield (1982)** proposed a single-layer recurrent network of bipolar neurons with **symmetric** weights and an **energy function**, borrowing ideas from physics (spin glasses).
- Stored patterns are **minima of the energy**; recall is a descent to the nearest minimum.
- Two limits define its usefulness: its **storage capacity** (how many patterns) and its **spurious states** (unwanted minima).
- The same ideas underlie BAM (Kosko), the Boltzmann machine and modern associative memories.

### 2. Definition (draw a box around it)
> [!note] Definition
> A **discrete Hopfield network** is a single-layer, fully connected **recurrent** network of n bipolar neurons (sᵢ = ±1) with **symmetric weights wᵢⱼ = wⱼᵢ** and **no self-connections (wᵢᵢ = 0)**. Patterns are stored by the Hebb rule **W = Σₚ sᵀ(p)s(p) − P·I**. Recall updates one neuron at a time, **sᵢ = sgn(Σⱼ wᵢⱼ sⱼ)** (unchanged if the sum is 0), until no neuron changes. The energy **E = −½ Σᵢ Σⱼ wᵢⱼ sᵢ sⱼ** never increases during recall.

### 3. Diagram 1 — Hopfield network
> [!example] ✏️ Draw this in the exam
~~~
              ┌───────────── w₁₃ ─────────────┐
              │                               │
           ┌──┴──┐   w₁₂ = w₂₁   ┌─────┐      ┌┴────┐
   x₁ ───► │ N₁  │◄─────────────►│ N₂  │◄────►│ N₃  │ ◄─── x₃
           └──┬──┘               └──┬──┘      └──┬──┘
              │        w₂₄          │   w₃₄      │
              └──────────────► ┌────┴┐ ◄─────────┘
                               │ N₄  │ ◄─── x₄
                               └─────┘
   every neuron connected to every other; wᵢⱼ = wⱼᵢ; no self-loop (wᵢᵢ = 0)
   input sets the initial state; output = the stable state reached
~~~
- **Single layer:** the neurons are both input and output units.
- **Symmetric weights** and **zero diagonal** are needed for the energy argument.
- The initial state is the (noisy) input; the network evolves on its own.

### 4. Training (storage)
- **Hebb / outer-product rule:** wᵢⱼ = Σₚ sᵢ(p)sⱼ(p) for i ≠ j, wᵢᵢ = 0, i.e. **W = Σₚ sᵀ(p)s(p) − P·I**.
- One pass, no iteration (sometimes scaled by 1/n, which does not change any sign).

### 5. Recall algorithm (asynchronous)
1. Set the initial state s = x (the test vector).
2. Pick a neuron i (in random or fixed order).
3. Compute its net input **hᵢ = Σⱼ wᵢⱼ sⱼ** (plus external input if used).
4. Set **sᵢ = +1 if hᵢ > 0, −1 if hᵢ < 0, unchanged if hᵢ = 0**.
5. Repeat for all neurons; stop when a full sweep changes nothing.

**Why asynchronous?** With all neurons updated at once (synchronous), the net can oscillate. Example: store [1, −1] (w₁₂ = w₂₁ = −1) and start at [1, 1]. Synchronous: [1, 1] → [−1, −1] → [1, 1] → … a 2-cycle, energy stuck at 1. Asynchronous: update neuron 1 (h₁ = −1) → [−1, 1], energy −1; neuron 2 then has h₂ = 1 and stays: stable.

> [!example] ✏️ Draw this — Diagram 2: asynchronous recall flowchart
> *Label:* initial state s = x, pick neuron i, hᵢ = Σ wᵢⱼsⱼ, the three-way sign rule, "any change in a full sweep?", STOP.
~~~
   START: s = x (test vector)
                │
                ▼
   ┌──► pick next neuron i (random or fixed order)
   │            │
   │            ▼
   │    hᵢ = Σⱼ wᵢⱼ sⱼ
   │            │
   │            ▼
   │    sᵢ = +1 if hᵢ > 0 ;  −1 if hᵢ < 0 ;  unchanged if hᵢ = 0
   │            │
   │   no       ▼
   └─── full sweep done?
                │ yes
                ▼
        any neuron changed in this sweep? ── yes ──► start a new sweep
                │ no
                ▼
        STOP: stable state = recalled pattern
~~~

> [!example] ✏️ Draw this — Diagram 3: synchronous vs asynchronous update (store [1, −1], start [1, 1])
> *Label:* the states as boxes, the arrows of each update, the energies, "2-cycle" vs "stable".
~~~
   SYNCHRONOUS (both at once)               ASYNCHRONOUS (one at a time)
   [1, 1] ──────► [−1, −1]                  [1, 1] ──(neuron 1, h₁ = −1)──► [−1, 1]
     ▲   E = 1       │  E = 1                E = 1                           E = −1
     └───────────────┘                                                      neuron 2: h₂ = 1,
   oscillates for ever (2-cycle)                                            stays → STABLE
~~~

### 6. Energy function and convergence
**E = −½ Σᵢ Σⱼ wᵢⱼ sᵢ sⱼ** (with thresholds θᵢ: + Σᵢ θᵢ sᵢ).
- When only neuron i changes, by Δsᵢ, symmetry gives **ΔE = −Δsᵢ hᵢ**.
- The update rule makes Δsᵢ have the sign of hᵢ (or be 0), so **ΔE ≤ 0**, and ΔE < 0 at every real change.
- E is bounded below and there are 2ⁿ states, so the network must reach a stable state (a **local minimum of E**) in a finite number of steps.

### 7. Worked numerical — store, recall and the reversed state
**Store** s = [1, −1, 1, −1] (the pattern of the paper's Q8(a)): W = sᵀs − I.
~~~
          [ 0 −1  1 −1]
   W  =   [−1  0 −1  1]        (wᵢⱼ = sᵢsⱼ for i ≠ j; wᵢᵢ = 0)
          [ 1 −1  0 −1]
          [−1  1 −1  0]
~~~
**Recall from the mistaken input x = [−1, −1, 1, −1]** (first bit wrong), asynchronous order 1, 2, 3, 4:

| Neuron | Net input hᵢ (current state) | New sᵢ | State after | Energy |
|---|---|---|---|---|
| start | — | — | [−1, −1, 1, −1] | 0 |
| 1 | 0(−1) + (−1)(−1) + 1(1) + (−1)(−1) = 3 | +1 (changed) | [1, −1, 1, −1] | −6 |
| 2 | −3 | −1 (same) | [1, −1, 1, −1] | −6 |
| 3 | 3 | +1 (same) | [1, −1, 1, −1] | −6 |
| 4 | −3 | −1 (same) | [1, −1, 1, −1] | −6 |

The wrong bit is corrected in one update and the energy falls from 0 to −6, the energy of the stored pattern: E(s) = −½ sWsᵀ = −6.
**Reversed state:** for −s = [−1, 1, −1, 1], the net inputs are [−3, 3, −3, 3], all agreeing with −s, so **−s is also stable**, with E(−s) = −6, although it was never stored.

### 8. Storage capacity
**(a) Signal and crosstalk.** Present stored pattern k. The net input of neuron i is
**hᵢ = (n − 1)sᵢ(k) + Σₚ≠ₖ sᵢ(p) Σⱼ≠ᵢ sⱼ(p)sⱼ(k)** = signal + crosstalk.
- If the patterns are **orthogonal**, the crosstalk is small; with zero diagonal, at most **n − 1** orthogonal patterns can be stored ([[NN-U4-05 Storage Capacity and Testing with Missing and Mistaken Data]]).
- For **random** patterns the crosstalk is a sum of about P·n random ±1 terms, so its typical size is √(P·n) against a signal of about n: signal-to-noise ≈ √(n/P).

**(b) One-step error estimate.** The fraction of bits pushed the wrong way on the first update is about Φ(−√(n/P)) (Φ = standard normal distribution):

| Load α = P/n | Wrong bits on first update |
|---|---|
| 0.05 | 0.0004% |
| 0.10 | 0.078% |
| 0.138 | 0.36% |
| 0.15 | 0.49% |
| 0.20 | 1.27% |

**(c) The 0.138 n limit (Amit, Gutfreund & Sompolinsky, 1985).** The first-step errors feed back and create more errors. Below **α_c ≈ 0.138** recall settles close to the stored pattern; above it the errors avalanche and the network ends far from every pattern. Hence **P_max ≈ 0.138 n** (Hopfield's own simulations gave about 0.15 n).

**Simulation check (our own run in Python, n = 1000, 3 random trials per load, start at a stored pattern; overlap 1 = perfect recall):**

| α = P/n | 0.05 | 0.10 | 0.12 | 0.16 | 0.20 |
|---|---|---|---|---|---|
| Overlap after settling | 1.000 | 0.999 | 0.995 | 0.962 | 0.273 |

Recall holds at low load and collapses at α = 0.2; in a finite network of 1000 neurons the collapse is spread a little beyond 0.138, which is the value for very large n.

**(d) Error-free recall (McEliece et al., 1987).** If every bit of a pattern must be correct with high probability, the capacity is only **n/(2 ln n)**; if all patterns must be perfect at once, **n/(4 ln n)**.

| n | 0.138 n | n/(2 ln n) | n/(4 ln n) |
|---|---|---|---|
| 100 | 13.8 → about 13 | 10.9 → about 10 | 5.4 → about 5 |
| 1000 | 138 | 72.4 → about 72 | 36.2 → about 36 |

**(e) Other associative memories.**

| Memory | Capacity | Condition |
|---|---|---|
| Linear associator / auto-associative (Hebb, zero diagonal) | n − 1 | Mutually orthogonal patterns |
| Hopfield (Hebb, random patterns) | ≈ 0.138 n | Small fraction of bit errors allowed |
| Hopfield, error-free | ≈ n/(2 ln n) | Every bit correct |
| Hopfield, pseudo-inverse rule | up to n | Linearly independent patterns |
| BAM | ≈ min(n, m) pairs | Fewer for correlated pairs |

### 9. Spurious states
A **spurious state** is a stable state (energy minimum) that is **not** one of the stored patterns.
1. **Reversed states:** if s is stored, −s is stable too, because E(−s) = E(s). Shown in §7.
2. **Mixture states:** the sign of the sum of an odd number of stored patterns, e.g. m = sgn(s¹ + s² + s³). They are stable but **shallower** than the stored minima.
3. **Spin-glass states:** random minima unrelated to any pattern; they multiply as the load approaches 0.138 n.

**Worked mixture example (computed, n = 8, zero-diagonal Hebb W):** store
s¹ = [−1, −1, 1, −1, 1, 1, 1, −1], s² = [1, −1, −1, −1, −1, 1, 1, 1], s³ = [−1, 1, −1, −1, −1, −1, 1, −1] (mutually orthogonal).

| State | Net inputs Wx | Stable? | Energy | Cheapest single-bit flip |
|---|---|---|---|---|
| Stored s¹ (s², s³ alike) | all ±5, same signs as s¹ | Yes | −20 | raises E to −10 (+10) |
| Mixture m = sgn(s¹ + s² + s³) = [−1, −1, −1, −1, −1, 1, 1, −1] | [−1, −1, −1, −9, −1, 1, 9, −1] | **Yes** (all signs agree) | −12 | raises E to −10 (only +2) |

*Meaning:* the mixture was never stored, yet it is a stable state with overlap 4 out of 8 with each pattern; its valley is much shallower (+2 to escape versus +10), which is why a little noise removes it.

### 10. Diagram 4 — Energy landscape
> [!example] ✏️ Draw this in the exam
~~~
   E │
     │╲        ╱╲           ╱╲                ╱
     │ ╲  ●   ╱  ╲   ●     ╱  ╲      ●       ╱
     │  ╲___╱    ╲_____╱    ╲________╱
     │  spurious    stored     stored (deep)
     │  (shallow:   pattern    pattern  −s has the same depth (reversed)
     │  mixture /   (−20)
     │  spin-glass, −12)
     └────────────────────────────────────────── state
   recall = rolling downhill from the input to the nearest valley
~~~

### 11. Safeguards against spurious minima
1. **Keep the load low:** store well below 0.138 n (below n/(2 ln n) for exact recall).
2. **Near-orthogonal patterns** or recoding to reduce correlation, which reduces crosstalk.
3. **Better learning rules:** pseudo-inverse / projection rule W = S⁺S removes crosstalk and stores up to n linearly independent patterns; the Storkey rule raises capacity while staying local.
4. **Symmetric W with zero diagonal:** needed for the energy function; self-connections would let wrong states freeze.
5. **Asynchronous updating:** guarantees descent to a minimum without oscillation (§5).
6. **Stochastic updating / simulated annealing** (Boltzmann machine): a neuron takes +1 with probability given by a sigmoid of hᵢ/T; a high "temperature" T lets the state climb out of shallow spurious valleys, then T is lowered slowly so it settles in a deep one.
7. **Unlearning** (Hopfield, Feinstein & Palmer, 1983): let the network settle from random states and slightly weaken the minima it reaches (mostly spurious): Δwᵢⱼ = −ε sᵢsⱼ.
8. **Check the result:** compare the final state with the stored list and reject or retry if it is not one of them.

| Safeguard | Problem it addresses | Cost |
|---|---|---|
| Low load (P ≪ 0.138 n) | Crosstalk, spin-glass states | Fewer patterns per neuron |
| Orthogonal coding | Crosstalk | Patterns must be recoded |
| Pseudo-inverse rule | Crosstalk between correlated patterns | Matrix inverse; not one-pass Hebb |
| Symmetric W, zero diagonal | No energy function / frozen states | None |
| Asynchronous updates | Oscillation | Slower recall |
| Annealing / noise | Shallow spurious minima | Slower, probabilistic recall |
| Unlearning | Spurious minima | Extra training phase |

### 12. Characteristics / properties
1. **Content-addressable, recurrent, auto-associative** memory.
2. **Guaranteed convergence** (asynchronous, symmetric, zero diagonal).
3. **Distributed storage:** each pattern is spread over all n(n − 1)/2 weights.
4. **Capacity linear in n** but small: about 0.138 n.
5. **Spurious minima** always exist alongside the stored ones.

### 13. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Recalls whole patterns from noisy or partial input | Small capacity (≈ 0.138 n) |
| Guaranteed to settle (energy function) | Reversed, mixture and spin-glass spurious states |
| Simple one-pass Hebb training | Correlated patterns interfere strongly |
| Can also solve optimisation problems (energy minimisation) | Recall is iterative (slower than one pass) |

### 14. Applications
- **Pattern restoration:** cleaning noisy images, characters or fingerprints.
- **Content-addressable look-up** of stored records from partial keys.
- **Optimisation:** the travelling-salesman problem and scheduling, by designing W so that the energy equals the cost (Hopfield & Tank, 1985).
- **Models of human memory** in neuroscience.

### 15. Comparison: auto-associative net vs Hopfield network vs BAM (always include)

| Basis | Auto-associative (one pass) | Hopfield network | BAM |
|---|---|---|---|
| Layers | One, feedforward | One, recurrent | Two, recurrent |
| Stores | s : s | s : s | s : t pairs |
| Recall | y = f(xW) once | Asynchronous until stable | X ⇄ Y until stable |
| Energy | Not needed | E = −½ ΣΣ wᵢⱼsᵢsⱼ | E = −XWYᵀ |
| Capacity | n − 1 (orthogonal) | ≈ 0.138 n (random) | ≈ min(n, m) |

### 16. Conclusion
- A discrete Hopfield network stores patterns as minima of E = −½ ΣΣ wᵢⱼsᵢsⱼ and recalls by asynchronous descent; symmetry and a zero diagonal guarantee convergence.
- Crosstalk limits it to about 0.138 n random patterns, and to about n/(2 ln n) for error-free recall.
- Reversed, mixture and spin-glass states are spurious minima; low load, orthogonal coding, the pseudo-inverse rule, asynchronous updates, annealing and unlearning keep the network out of them.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "Discuss the theoretical storage capacity limits of Hopfield and Associative Memory Networks. What are Spurious States, and what algorithmic safeguards exist to prevent network convergence into local spurious energy minima?" [Pre-University 21-11-2026, Q9(b), 7 marks]
(The same answer, written by section, is in [[PU 2026-11-21 Section D (Unit IV)]]; the numbers here match it.)

*Page plan: Page 1: introduction, definitions, Diagram 1 (Hopfield net), capacity of the linear associator with crosstalk · Page 2: Hopfield and BAM capacity, capacity tables · Page 3: spurious states (types, Diagram 2) · Page 3½–4: safeguards with table, conclusion.*

### C1. Introduction
Associative memories store all their patterns superimposed in one weight matrix. This makes them robust, but it also limits how many patterns fit: past a certain load the patterns interfere, and the network recalls wrong or unstored patterns (spurious states). The **Hopfield network**, a recurrent auto-associative memory with an energy function, is where these limits are best understood.

### C2. Definitions
> [!note] Definitions
> **Storage capacity** is the maximum number of patterns (or pairs) an associative memory can store and still recall correctly.
> A **spurious state** is a stable state (energy minimum) that was **not** stored, in which the network can get stuck.
> The **Hopfield network** is a single-layer recurrent net of n bipolar neurons with symmetric weights, zero diagonal, W = Σ sᵀs − P·I, asynchronous updates sᵢ = sgn(Σⱼ wᵢⱼsⱼ) and energy E = −½ ΣΣ wᵢⱼsᵢsⱼ, which never increases.

### C3. Diagram 1: Hopfield network
> [!example] ✏️ Draw this
~~~
        ┌──────────────────────────────┐
        ▼                              │
   ┌──[ N₁ ]──┬──[ N₂ ]──┬──[ N₃ ]──┐  │   single layer; every neuron feeds
   │    ▲     │    ▲     │    ▲     │  │   back to every other neuron
   │    └─────┼────┴─────┼────┘     │  │   wᵢⱼ = wⱼᵢ (symmetric), wᵢᵢ = 0
   └──────────┴──────────┴──────────┴──┘   W = Σₚ sᵀ(p) s(p) − P·I
   update one neuron at a time: sᵢ = sgn(Σⱼ wᵢⱼ sⱼ);  E = −½ Σᵢ Σⱼ wᵢⱼ sᵢ sⱼ
~~~

### C4. Storage capacity
**(a) Linear associator / auto-associative memory.** Recalling stored s(k) gives
s(k)W = (s(k)·s(k)) t(k) + Σₚ≠ₖ (s(k)·s(p)) t(p) = signal + **crosstalk**.
- Mutually **orthogonal** patterns give zero crosstalk; at most **n − 1** of them can be stored with a zero-diagonal W (with n of them, W becomes all zeros).
- Demonstration (n = 4): storing [1, 1, 1, 1], [1, −1, 1, −1], [1, 1, −1, −1] gives W = [ [0, 1, 1, −1], [1, 0, −1, 1], [1, −1, 0, 1], [−1, 1, 1, 0] ] and each is recalled; adding [1, −1, −1, 1] makes W all zeros: capacity 3 = n − 1.

**(b) Hopfield network (Hebb rule, random patterns).**
- About **P ≈ 0.138 n** patterns with a small fraction of bit errors (Amit, Gutfreund & Sompolinsky, 1985; Hopfield estimated 0.15 n). Beyond this, errors avalanche and recall collapses.
- **Error-free** recall of every bit: about **n/(2 ln n)** (McEliece et al., 1987).
- Why: the crosstalk grows like √(P·n) against a signal of about n, so the signal-to-noise ratio is about √(n/P).

**(c) BAM:** roughly **min(n, m)** pairs (Kosko), fewer for correlated pairs.

| n (neurons) | 0.138 n (small error) | n/(2 ln n) (error-free) |
|---|---|---|
| 100 | 13.8 → about 13 | 10.9 → about 10 |
| 1000 | 138 | 72.4 → about 72 |

| Memory | Capacity | Condition |
|---|---|---|
| Linear associator / auto-associative (zero diagonal) | n − 1 | Orthogonal patterns |
| Hopfield (Hebb, random) | ≈ 0.138 n | Small bit-error fraction |
| Hopfield, error-free | ≈ n/(2 ln n) | Every bit correct |
| BAM | ≈ min(n, m) | Fewer for correlated pairs |

### C5. Spurious states
1. **Reversed states:** if s is stored, −s is also stable (E(−s) = E(s)). Check with the paper's Q8(a) pattern S = [1, −1, 1, −1]: (−S)W = [−4, 4, −4, 4], so −S = [−1, 1, −1, 1] is stable although never stored.
2. **Mixture states:** sgn(s¹ + s² + s³) of an odd number of stored patterns; stable but shallower (in an 8-neuron example: energy −12 against −20 for the stored patterns).
3. **Spin-glass states:** random minima unrelated to any pattern, appearing at high load.

> [!example] ✏️ Draw this (Diagram 2: energy landscape)
~~~
  E │╲        ╱╲            ╱╲             ╱
    │ ╲  ●   ╱  ╲    ●     ╱  ╲     ●     ╱
    │  ╲___╱     ╲______╱      ╲_______╱
    │  spurious     stored        stored
    │  (shallow)    pattern       pattern (deep)
    └──────────────────────────────────────── state
~~~
A state that starts in a spurious valley rolls into it and stays there, so the network "recalls" a pattern it never learned.

### C6. Safeguards
1. **Low load:** store well below 0.138 n.
2. **(Near-)orthogonal patterns**, or recode them to reduce correlation.
3. **Better learning rules:** pseudo-inverse (W = S⁺S) removes crosstalk and stores up to n linearly independent patterns; Storkey rule.
4. **Symmetric W, zero diagonal**, so the energy function exists.
5. **Asynchronous updating**, which guarantees convergence without oscillation.
6. **Simulated annealing / stochastic updates** (Boltzmann machine): noise lets the state climb out of shallow spurious valleys, then cools.
7. **Unlearning** (Hopfield, Feinstein & Palmer, 1983): weaken the minima reached from random starts.

| Safeguard | Problem it addresses | Cost |
|---|---|---|
| Low load | Crosstalk, spin-glass states | Fewer patterns |
| Pseudo-inverse rule | Crosstalk of correlated patterns | Matrix inverse |
| Asynchronous updates | Oscillation | Slower recall |
| Annealing / noise | Shallow spurious minima | Slower, probabilistic |
| Unlearning | Spurious minima | Extra training phase |

### C7. Conclusion
Associative memories hold few patterns for their size: n − 1 orthogonal patterns, about 0.138 n random patterns in a Hopfield net (n/(2 ln n) error-free) and about min(n, m) pairs in BAM. Spurious minima are the price of distributed storage; low load, orthogonal coding, better rules and controlled noise keep the network out of them.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker (about 200–250 words, one page): **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) What is a Hopfield network?
**Definition.** A **Hopfield network** (Hopfield, 1982) is a single-layer, fully connected **recurrent** auto-associative memory of n bipolar neurons with symmetric weights (wᵢⱼ = wⱼᵢ) and no self-connections (wᵢᵢ = 0). Stored patterns are stable states that the network reaches from noisy inputs.

**Explanation.** Patterns are stored by the Hebb rule, W = Σ sᵀs − P·I. The input sets the initial state; then neurons are updated one at a time to the sign of their net input. The energy E = −½ ΣΣ wᵢⱼsᵢsⱼ never increases, so the state slides to a local minimum, ideally the stored pattern nearest to the input.

~~~
   N₁ ◄──► N₂
   ▲ ╲    ╱ ▲      all pairs connected, wᵢⱼ = wⱼᵢ, wᵢᵢ = 0
   ▼  ╲  ╱  ▼      sᵢ ← sgn(Σⱼ wᵢⱼ sⱼ), one neuron at a time
   N₃ ◄──► N₄
~~~

**Key points.**
- Recurrent, content-addressable, auto-associative.
- Asynchronous update + symmetry → guaranteed convergence.
- Capacity about 0.138 n patterns.
- Has spurious stable states.

**Example.** Store s = [1, −1, 1, −1]; from the mistaken input [−1, −1, 1, −1], neuron 1 has net input 3 and flips to +1, giving s in one step; the energy falls from 0 to −6.

Its weakness: the reversed pattern [−1, 1, −1, 1] is stable too, with the same energy −6.

**Conclusion.** A Hopfield net is an associative memory that recalls by rolling downhill in energy.

### (b) State the storage capacity of a Hopfield network.
**Definition.** The **storage capacity** of a Hopfield network is the largest number of patterns P it can store with the Hebb rule and still recall. For random bipolar patterns, **P ≈ 0.138 n** with a small fraction of bit errors (Amit, Gutfreund & Sompolinsky, 1985), and **P ≈ n/(2 ln n)** if every bit must be recalled exactly (McEliece et al., 1987).

**Explanation.** When a stored pattern is presented, each neuron's net input is a signal (about n) plus crosstalk from the other patterns, whose size grows like √(P·n). As P/n rises, more bits are pushed the wrong way; above about 0.138 these errors avalanche and recall collapses.

| n | 0.138 n | n/(2 ln n) |
|---|---|---|
| 100 | about 13 | about 10 |
| 1000 | 138 | about 72 |

**Key points.**
- Capacity grows only linearly in n, and is small (13 patterns for 100 neurons).
- Orthogonal patterns: up to n − 1 with zero diagonal.
- Pseudo-inverse rule: up to n linearly independent patterns.
- Correlated patterns reduce capacity sharply.

**Example.** A 100-neuron net can hold about 13 random patterns with small errors, but only about 10 if every bit must be perfect.

**Conclusion.** Hopfield capacity ≈ 0.138 n (small errors) or ≈ n/(2 ln n) (error-free).

### (c) What are spurious states? Give their types.
**Definition.** **Spurious states** are stable states (local energy minima) of an associative memory that do **not** correspond to any stored pattern. A noisy input that falls into one is "recalled" as a pattern that was never learned.

**Explanation.** The Hebb rule digs an energy valley at every stored pattern, but the sum of many valleys also produces unwanted ones. Their number grows with the load P/n, which is one reason the capacity is limited.

| Type | What it is | Example |
|---|---|---|
| Reversed | −s for every stored s; E(−s) = E(s) | S = [1, −1, 1, −1] stored → −S stable, (−S)W = [−4, 4, −4, 4] |
| Mixture | sgn of an odd number of stored patterns | n = 8, three patterns: mixture stable with E = −12 vs −20 |
| Spin-glass | Random minima unlike any pattern | Multiply as the load P/n grows |

**Key points.**
- Reversed states always exist with the Hebb rule.
- Mixture states are shallower than stored ones, so noise removes them.
- Spin-glass states dominate at high load.

**Example.** In the 8-neuron example, the mixture of three stored patterns needs only +2 energy to leave by flipping one bit, against +10 for a stored pattern.

**Conclusion.** Spurious states are unwanted valleys created as a side effect of storing patterns.

### (d) What safeguards keep a Hopfield network out of spurious minima?
**Definition.** **Safeguards** are design and recall choices that reduce the number or depth of spurious minima, or help the state escape from them, so that recall ends at a stored pattern.

**Explanation.** Spurious minima come from crosstalk and from the shape of the energy landscape. Reducing crosstalk (lower load, orthogonal patterns, better rules) removes many of them; adding controlled noise during recall lets the state climb out of the shallow ones before it settles.

| Safeguard | How it helps |
|---|---|
| Low load (P well below 0.138 n) | Less crosstalk, fewer spin-glass states |
| Orthogonal / recoded patterns | Crosstalk near zero |
| Pseudo-inverse rule (W = S⁺S) | Removes crosstalk; up to n patterns |
| Asynchronous updates, symmetric W, wᵢᵢ = 0 | Guaranteed descent, no oscillation |
| Simulated annealing (noise, then cooling) | Escapes shallow spurious valleys |
| Unlearning | Weakens minima reached from random starts |

**Key points.**
- Prevention: keep crosstalk small.
- Escape: noise at a suitable temperature, then cool slowly.
- Check: compare the final state with the stored list.

**Example.** The 8-neuron mixture state is 2 energy units deep against 10 for stored states, so modest noise knocks the network out of it while the stored patterns survive.

**Conclusion.** Low load and good coding prevent spurious minima; annealing helps escape them.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Definition + Diagram 1 + recall algorithm + energy argument + the 4-neuron numerical + capacity derivation and tables + spurious types with the mixture example + Diagram 2 + safeguards table fills 7–8 pages for a 14-marker.

## Check your understanding
1. Why does the Hebb rule automatically make −s stable whenever s is stored?
   *Hint:* Replace every sⱼ by −sⱼ in hᵢ = Σⱼ wᵢⱼsⱼ and in E.
2. Why can a mixture of two stored patterns not be a clean spurious state, while a mixture of three can?
   *Hint:* What is sgn(s¹ᵢ + s²ᵢ) when the two patterns disagree at bit i?
3. Synchronous updating of [1, 1] in the 2-neuron net oscillated with the energy stuck at 1. Which step of the energy proof fails when two neurons change at once?
   *Hint:* ΔE = −Δsᵢhᵢ assumes only one neuron changes; what term appears when two change together?

> [!tip] Remember (last-minute)
> - Hopfield: one layer, recurrent, **wᵢⱼ = wⱼᵢ, wᵢᵢ = 0**, W = Σ sᵀs − P·I, **asynchronous** sᵢ = sgn(Σ wᵢⱼsⱼ), **E = −½ ΣΣ wᵢⱼsᵢsⱼ** never rises.
> - Capacity: **0.138 n** (Amit et al. 1985), **n/(2 ln n)** error-free (McEliece 1987); n = 100 → about 13 / about 10. Orthogonal: n − 1. BAM: min(n, m).
> - Spurious: **reversed** (−s), **mixture** (odd sums; 8-neuron example −12 vs −20), **spin-glass**.
> - Safeguards: low load, orthogonal coding, pseudo-inverse, symmetric + zero diagonal, async, **annealing**, unlearning.

---
Previous: [[NN-U4-06 Bidirectional Associative Memory]] · Next: [[NN - Home]] · [[NN-U4 - Quick Revision]]
