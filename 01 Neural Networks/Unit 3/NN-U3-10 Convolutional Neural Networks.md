---
type: "topic"
subject: "Neural Networks"
unit: 3
syllabus_topics:
  - "Not in the syllabus units (asked as Q7(b) of the 21-11-2026 pre-university paper)"
priority: "P2 — high"
past_paper_count: 1
tags:
  - "exam"
  - "7th-sem"
  - "neural-networks"
---

# Unit III · Topic 10: Convolutional Neural Networks (exam-answer format)

*[outside syllabus units — asked in the 21-11-2026 pre-university paper]: Goodfellow, Bengio & Courville "Deep Learning" (2016) ch. 9 (convolution, pooling, sparse interactions, parameter sharing); LeCun, Bottou, Bengio & Haffner (1998, LeNet-5, "Gradient-based learning applied to document recognition"); Krizhevsky, Sutskever & Hinton (2012, AlexNet); Haykin ch. 4 (convolutional networks section).* · [[NN-U3 - Quick Revision]] · [[NN - Home]]

> [!warning] PRIORITY 2 — asked in one of the two real papers.
> Asked in (GU = university paper T-11680, PU = pre-university 21-11-2026):
> - PU Q7(b) CNN and RNN workflow [7, half]
> Full analysis: [[NN - Exam Analysis and Priorities]]

**How to use this note.** Part A explains the mechanism in plain words — read it first. Part B is the **14-mark answer**, written heading by heading in the order you write it in the exam; every bullet is one point to **expand into 2–3 lines** (say what it is → why → an example). Part C is a **standalone 7-mark answer** (3½–4 pages) you can write without looking at Part B. Part D gives **2-mark answers that fill one page each**. Check your understanding before the last-minute list. All numbers were computed in Python.

---

## Part A — Understand it
**Builds on:** [[NN-U3-07 Backpropagation Network Architecture and Algorithm]] · [[NN-U3-09 Vanishing Gradient and ReLU]]

**The problem.** A fully connected backpropagation network treats an image as a long list of numbers. It ignores the fact that neighbouring pixels belong together, and it needs a separate weight for every pixel–neuron pair: a 28×28 image feeding a layer of 26×26 neurons needs 784 × 676 = **529,984** weights. A feature such as an edge must also be learned again for every position where it might appear. That is wasteful, slow and prone to overfitting.

**The core idea.** Use a small grid of weights, a **filter** (kernel) of say 3×3, and **slide** it over the whole image. At each position the neuron sees only a small patch (its **local receptive field**) and computes a weighted sum of that patch. The **same** filter weights are used at every position (**weight sharing**). The grid of results is a **feature map**: it shows where in the image the filter's pattern occurs. Producing the same 26×26 map now needs only 9 weights and 1 bias.

**How it works inside.** A CNN stacks a few kinds of layer. A **convolution layer** applies several filters, each producing one feature map. A **ReLU** after it keeps positive responses and zeroes negative ones. A **pooling** layer shrinks each map (for example keeping the maximum of every 2×2 block), so the network becomes tolerant of small shifts and the next layer works on a smaller map. Repeating convolution–ReLU–pooling builds a **hierarchy**: early filters respond to edges, later ones to corners and textures, and the deepest ones to parts of objects. Finally the maps are flattened and passed to ordinary **fully connected** layers and a **softmax** that gives class probabilities. All filter weights are learned by backpropagation; nobody designs them by hand.

**Why it works.** Images have **local** structure (useful patterns are small) and the same pattern can appear **anywhere**. Local receptive fields exploit the first fact and weight sharing the second, so the network has far fewer parameters to learn and needs less data per feature. Moving the input shifts the feature map by the same amount (**translation equivariance**), and pooling turns this into approximate **invariance**: the class does not change when the object moves a little.

**Where it breaks / limits.** CNNs need a lot of labelled data and computing power (AlexNet used GPUs). They are only partly tolerant of rotation and change of scale, which must be learned from varied examples. Pooling throws away exact positions. A plain CNN takes a fixed input size and has no memory, so it does not model order in time; sequences need recurrent networks ([[NN-U3-11 Recurrent Neural Networks]]). And like any deep network, it relies on ReLU, good initialisation and similar remedies to avoid vanishing gradients.

---

## Part B — 14-mark answer (about 7–8 pages)

**Likely questions [predicted]:** "Explain the architecture of a Convolutional Neural Network with a neat diagram. Explain the role of convolution, ReLU, pooling and fully connected layers." · "Explain local receptive fields and weight sharing in CNNs." · "Compute the feature map for the given image and filter (with stride and padding)." (The predicted ones are not from a paper.)

**Asked in the real pre-university paper:** "Explain the operational workflow and architectural principles of Deep Convolutional Neural Networks (CNN) and Recurrent Neural Networks (RNN). How do CNNs handle spatial feature extraction and RNNs process temporal sequences?" [Pre-University 21-11-2026, Q7(b), 7 marks; full CNN + RNN answer in [[NN-U3-11 Recurrent Neural Networks]] Part C].

**Page plan (7–8 pages)**

| Page | Write |
|---|---|
| 1 | Introduction · Definition (boxed) · Diagram 1 (CNN architecture) |
| 2 | Convolution operation (formula, Diagram 2 filter sliding) |
| 3 | Worked numerical 1 (5×5 image, 3×3 filter): feature map, stride, padding, bias, ReLU |
| 4 | Stride, padding, output-size formula · ReLU · pooling |
| 5 | Worked numerical 2 (edge detector) · Diagram 4 (6×6 → 4×4 → 2×2 data flow) |
| 6 | Key principles: local receptive field, weight sharing (Diagram 5, parameter count), hierarchy · FC + softmax · training |
| 7 | LeNet-5 and AlexNet · characteristics · advantages/limitations |
| 7½–8 | Applications · comparison table · conclusion |

### 1. Introduction
- Fully connected networks ignore the 2-D structure of images and need one weight per pixel per neuron.
- **Convolutional Neural Networks (CNNs)** are feedforward networks designed for grid data (images, spectrograms, video frames).
- They replace full connections by small **filters** that slide over the input and share their weights across positions.
- The idea goes back to Fukushima's Neocognitron (1980); LeCun et al. trained such networks with backpropagation for handwritten digits (**LeNet**, 1998).
- **AlexNet** (2012) won the ImageNet competition by a wide margin and started the deep-learning era in computer vision.

### 2. Definition (draw a box around it)
> [!note] Definition
> A **Convolutional Neural Network (CNN)** is a multilayer feedforward network in which at least one layer computes a **convolution**: small learnable filters slide over the input, each computing a weighted sum of a local patch, with the **same weights at every position**, producing **feature maps**. Convolution layers are followed by non-linear activations (ReLU) and **pooling** layers, and finally by **fully connected** layers and a softmax output. All weights are learned by backpropagation.

### 3. Diagram 1 — CNN architecture
> [!example] ✏️ Draw this in the exam
~~~
   INPUT          CONV 1 + ReLU      POOL 1         CONV 2 + ReLU      POOL 2       FLATTEN → FC → SOFTMAX
  ┌───────┐       ┌─────┐            ┌───┐          ┌────┐             ┌──┐          ○
  │ 28×28 │  ──►  │26×26│ × k maps ─►│13×│ × k  ──► │11× │ × k₂  ────► │5×│ × k₂ ──► ○ ──► ○ ──► P(class 0)
  │ image │ 3×3   │     │  2×2 max   │13 │  3×3     │11  │  2×2 max    │5 │          ○     ○ ──► P(class 1)
  └───────┘filters└─────┘            └───┘ filters  └────┘             └──┘          ○     ⋮      ⋮
  ◄────────────── feature extraction (convolution + pooling) ──────────────────►  ◄── classification ──►
~~~
Explain under it: the left part **extracts features** (edges → shapes → parts), the right part **classifies** them. Sizes shown are for a 28×28 input with 3×3 filters (stride 1, no padding) and 2×2 pooling.

### 4. The convolution operation
For an input X and a filter K of size f × f, the feature-map value at position (i, j) is
**y(i, j) = Σₘ Σₙ X(i + m, j + n) · K(m, n) + b**, then **a(i, j) = ReLU(y(i, j))**.
(Strictly this is cross-correlation; deep-learning books still call it convolution.)

> [!example] ✏️ Draw this in the exam — Diagram 2 (filter sliding over the input)
~~~
   input (5×5)                 filter (3×3)        feature map (3×3)
   ┌───────────┐               ┌───────┐           ┌───────┐
   │[1 1 1]0 0 │               │ 1 0 1 │           │ 4 . . │  ← patch × filter, summed
   │[0 1 1]1 0 │      ⊛        │ 0 1 0 │    =      │ . . . │
   │[0 0 1]1 1 │               │ 1 0 1 │           │ . . . │
   │ 0 0 1 1 0 │               └───────┘           └───────┘
   │ 0 1 1 0 0 │      slide one step right, compute the next value, and so on
   └───────────┘
~~~
- Each output value looks only at a 3×3 patch: **local receptive field**.
- The same 9 weights are used at every position: **weight sharing**.
- One filter → one feature map; k filters → k maps (the **depth** of the layer).

### 5. Worked numerical 1 — feature map, stride, padding, bias and ReLU
**Given:** input I (5×5) and filter K (3×3), stride 1, no padding, bias 0.
> [!example] ✏️ Draw this — Diagram 3: the input image and the filter
> *Label:* the 5×5 input I, the 3×3 filter K, and a box around the top-left 3×3 patch used for position (1, 1).
~~~
        ┌ 1 1 1 0 0 ┐            ┌ 1 0 1 ┐
        │ 0 1 1 1 0 │            │ 0 1 0 │
   I =  │ 0 0 1 1 1 │       K =  └ 1 0 1 ┘
        │ 0 0 1 1 0 │
        └ 0 1 1 0 0 ┘
~~~
**Output size:** (5 − 3)/1 + 1 = 3, so the map is 3×3.

**Position (1, 1)** (top-left patch): patch = [1 1 1 / 0 1 1 / 0 0 1].
y = 1·1 + 1·0 + 1·1 + 0·0 + 1·1 + 1·0 + 0·1 + 0·0 + 1·1 = **4**.
**Position (2, 1)** (move one row down): patch = [0 1 1 / 0 0 1 / 0 0 1] → 0 + 0 + 1 + 0 + 0 + 0 + 0 + 0 + 1 = **2**.

| Setting | Output size | Feature map |
|---|---|---|
| Stride 1, no padding | 3×3 | [ [4, 3, 4], [2, 4, 3], [2, 3, 4] ] |
| Stride 2, no padding | 2×2 | [ [4, 4], [2, 4] ] |
| Stride 1, padding 1 (zeros around) | 5×5 | rows [2, 2, 3, 1, 1], [1, 4, 3, 4, 1], [1, 2, 4, 3, 3], [1, 2, 3, 4, 1], [0, 2, 2, 1, 1] |
| Stride 1, bias −3, then ReLU | 3×3 | y − 3 = [ [1, 0, 1], [−1, 1, 0], [−1, 0, 1] ] → ReLU [ [1, 0, 1], [0, 1, 0], [0, 0, 1] ] |

*Meaning:* the filter has 1s on its two diagonals, so it responds most (4) where the image has a matching diagonal pattern. The bias −3 with ReLU keeps only the strongest matches.

### 6. Stride, padding and the output-size formula
- **Stride s:** how many pixels the filter moves each step; s = 2 roughly halves the map.
- **Padding p:** rows/columns of zeros added round the border so edge pixels are used as often as centre ones and the size can be kept ("same" padding: p = 1 for a 3×3 filter).
- **Output size:** **o = (n + 2p − f)/s + 1** for an n×n input and f×f filter.

| n | f | p | s | o | Example |
|---|---|---|---|---|---|
| 5 | 3 | 0 | 1 | 3 | Numerical 1 |
| 5 | 3 | 0 | 2 | 2 | Numerical 1, stride 2 |
| 28 | 3 | 0 | 1 | 26 | Diagram 1 |
| 28 | 3 | 1 | 1 | 28 | "same" padding |
| 32 | 5 | 0 | 1 | 28 | LeNet-5 first layer |

### 7. ReLU and pooling (with worked numerical 2)
**ReLU:** f(x) = max(0, x) after every convolution. It adds non-linearity (without it, stacked convolutions would still be one linear filter), is cheap, and its slope 1 avoids vanishing gradients ([[NN-U3-09 Vanishing Gradient and ReLU]]).

**Pooling:** replaces each small block of a feature map by one number.
- **Max pooling** keeps the largest value ("is the feature present here?").
- **Average pooling** keeps the mean.
- Usually 2×2 with stride 2, which divides the width and height by 2. It has **no weights** to learn.

**Worked numerical 2 — a vertical-edge detector.** A 6×6 image: left half dark (0), right half bright (1). Filter K = [ [−1, 0, 1], [−1, 0, 1], [−1, 0, 1] ], stride 1, no padding.
- Patch over columns 2–4 has rows [0, 0, 1]: each row gives (−1)(0) + 0(0) + 1(1) = 1, three rows give **3**.
- Patch over columns 1–3 has rows [0, 0, 0] → 0; columns 4–6 rows [1, 1, 1] → −1 + 0 + 1 = 0.

| Step | Result |
|---|---|
| Feature map (6 − 3 + 1 = 4, so 4×4), every row | [0, 3, 3, 0] |
| Meaning | 3 where the filter sits on the edge, 0 on flat regions |
| 2×2 max pooling (stride 2) | [ [3, 3], [3, 3] ]: "edge present" survives, map is 4 times smaller |
| 2×2 average pooling | [ [1.5, 1.5], [1.5, 1.5] ] |

> [!example] ✏️ Draw this — Diagram 4: the edge detector from image to pooled map
> *Label:* the 6×6 image (dark left half 0, bright right half 1), the 3×3 filter, the 4×4 feature map with rows [0 3 3 0], the 2×2 max-pooled map, sizes under each block.
~~~
   INPUT 6×6            FILTER 3×3           FEATURE MAP 4×4        MAX POOL 2×2
   0 0 0 1 1 1          −1  0  1             0 3 3 0                 3 3
   0 0 0 1 1 1          −1  0  1    ──►      0 3 3 0       ──►       3 3
   0 0 0 1 1 1   ⊛      −1  0  1             0 3 3 0
   0 0 0 1 1 1                               0 3 3 0
   0 0 0 1 1 1     (vertical-edge filter)   (+ ReLU: unchanged,    ("edge present"
   0 0 0 1 1 1                               all values ≥ 0)         kept, 4× smaller)
   dark │ bright        6 − 3 + 1 = 4                                4 / 2 = 2
~~~

### 8. Key architectural principles
1. **Local receptive field:** each neuron is connected only to a small patch, so it learns local patterns such as edges and corners. Stacking layers widens the field: two 3×3 layers see a 5×5 region of the input.
2. **Weight sharing:** one filter's weights are used at every position. A fully connected layer from a 28×28 image (784 inputs) to a 26×26 layer (676 units) needs 784 × 676 = **529,984** weights; one 3×3 filter producing the same 26×26 map needs **9 weights + 1 bias**.
> [!example] ✏️ Draw this — Diagram 5: fully connected vs local receptive field with shared weights
> *Label:* left: every input pixel joined to a hidden unit (784 × 676 weights); right: one 3×3 patch joined to one unit, the same 9 weights reused at every position (9 + 1 weights).
~~~
   FULLY CONNECTED                          CONVOLUTIONAL (local + shared)
   28×28 image                              28×28 image
   ┌──────────────┐                         ┌──────────────┐
   │ every pixel  │══► each of 676 units    │ ▓▓▓          │──► unit (1,1)   same 3×3
   │ to every     │    (784 × 676           │ ▓▓▓ ─ slide ─►│──► unit (1,2)   weights
   │ unit         │     = 529,984 weights)  │ ▓▓▓          │──► …            everywhere
   └──────────────┘                         └──────────────┘    (9 + 1 = 10 weights)
~~~
3. **Translation equivariance and invariance:** shifting the input shifts the feature map; pooling then makes the output nearly unchanged for small shifts.
4. **Hierarchy of features:** edges → textures → parts → objects, layer by layer.
5. **Several channels:** a colour image has 3 input channels, so each filter is 3×3×3; 16 such filters need 16 × (27 + 1) = **448** weights.

### 9. Fully connected layers, softmax and training
- After the last pooling layer the maps are **flattened** into one vector and fed to fully connected layers, as in a BPN.
- The output layer uses **softmax**: pᵢ = e^(zᵢ)/Σⱼ e^(zⱼ), turning scores into probabilities that sum to 1. Example: scores (2, 1, 0.1) → (0.659, 0.242, 0.099).
- **Training:** backpropagation with a cross-entropy loss. Because a filter is shared, its gradient is the **sum** of the gradients from every position where it was used. Pooling passes the gradient back only to the position that was the maximum.

### 10. Famous architectures (one line each in the exam)

| Network | Year | Structure | Facts from the paper |
|---|---|---|---|
| LeNet-5 (LeCun et al.) | 1998 | 7 layers: 3 convolution (C1, C3, C5), 2 subsampling (S2, S4), 1 fully connected (F6) and the output; 32×32 input | ~60,000 trainable parameters; first layer 6 maps of 28×28 with 156 parameters; read bank cheques and digits |
| AlexNet (Krizhevsky, Sutskever, Hinton) | 2012 | 5 conv + 3 FC layers, ReLU, max pooling, dropout, two GPUs | ~60 million parameters; ImageNet 2012 top-5 test error 15.3% vs 26.2% for the runner-up |

### 11. Characteristics / properties
1. **Sparse connections** (local receptive fields).
2. **Shared weights** — few parameters, same detector everywhere.
3. **Learns its own features** — no hand-designed edge detectors.
4. **Hierarchical** representation, from simple to complex.
5. **Feedforward**, trained by backpropagation (gradients summed over shared positions).
6. **Spatial**, not temporal: no memory between inputs.

### 12. Advantages and limitations

| Advantages | Limitations |
|---|---|
| Far fewer parameters than fully connected nets (9 + 1 vs 529,984 in §8) | Needs large labelled datasets |
| Learns features automatically from raw pixels | Heavy computation; GPUs needed for large nets |
| Tolerant of small shifts (pooling) | Only partly tolerant of rotation and scale |
| State of the art for images, video, medical scans | Pooling loses exact positions |
| Same filter detects a feature anywhere | Fixed input size; no memory of sequences |

### 13. Applications
- **Image classification and object detection:** handwritten digits, faces, traffic signs, products.
- **Medical imaging:** tumour detection in MRI/CT, diabetic retinopathy screening, X-ray analysis.
- **Industrial inspection:** spotting defects on production lines.
- **Self-driving and robotics:** lane, pedestrian and obstacle detection.
- **Non-image grids:** speech spectrograms, and 1-D convolutions over sensor signals.

### 14. Comparison: CNN vs fully connected network (always include)

| Basis | Fully connected (MLP/BPN) | CNN |
|---|---|---|
| Connections | Every input to every neuron | Local patch only |
| Weights | One per connection | Shared filters |
| Parameters (28×28 → 26×26 layer) | 529,984 | 9 + 1 per filter |
| Uses 2-D structure | No (flattens the image) | Yes |
| Shift tolerance | None | Built in (sharing + pooling) |
| Best for | Small tabular data | Images and grids |

### 15. Conclusion
- A CNN extracts spatial features with small shared filters (convolution), adds non-linearity with ReLU, shrinks maps with pooling, and classifies with fully connected layers and softmax.
- Local receptive fields and weight sharing cut the parameters from hundreds of thousands to a handful per filter and make detection shift-tolerant.
- From LeNet-5 (1998) to AlexNet (2012), these principles made CNNs the standard network for images.

---

## Part C — The 7-mark answer (about 3½–4 pages)

**Likely 7-mark question:** "Explain the architecture and working of a Convolutional Neural Network with a neat diagram. Show how a convolution layer computes a feature map." [predicted]
(The real paper's Q7(b) [Pre-University 21-11-2026, Q7(b)] asks for CNN **and** RNN together; that combined answer is in [[NN-U3-11 Recurrent Neural Networks]] Part C.)

*Page plan: Page 1: introduction, definition, Diagram 1 (architecture) · Page 2: convolution with Diagram 2, worked feature map, output-size formula · Page 3: ReLU, pooling with edge example, key principles · Page 3½–4: comparison and advantages tables, conclusion.*

### C1. Introduction
Fully connected networks treat an image as a flat list of numbers, ignore the fact that neighbouring pixels belong together, and need a weight for every pixel–neuron pair. A **Convolutional Neural Network (CNN)** uses small filters that slide over the image and share their weights, so it extracts spatial features efficiently. It is the standard network for images.

### C2. Definition
> [!note] Definition
> A **CNN** is a multilayer feedforward network in which some layers compute **convolutions**: small learnable filters slide over the input, computing a weighted sum of each local patch with the **same weights at every position**, to produce **feature maps**. ReLU, pooling, fully connected layers and a softmax output follow; all weights are learned by backpropagation.

### C3. Diagram 1: architecture
> [!example] ✏️ Draw this
~~~
 image ─► [CONV + ReLU] ─► [POOL] ─► [CONV + ReLU] ─► [POOL] ─► flatten ─► [FULLY CONNECTED] ─► softmax ─► class
  28×28    feature maps     13×13     deeper features                                              ("7")
           26×26 (3×3)      (2×2)
 ◄────────────── feature extraction ──────────────────────►◄──────────── classification ────────────►
~~~

### C4. Workflow of the layers
1. **Convolution:** each filter (e.g. 3×3) slides over the input; at each position **y(i, j) = Σₘ Σₙ X(i + m, j + n)K(m, n) + b**. One filter gives one feature map.
2. **ReLU:** f(x) = max(0, x) keeps positive responses; slope 1 avoids vanishing gradients.
3. **Pooling:** 2×2 max pooling keeps the largest value of each block, halving width and height.
4. **Repeat** convolution and pooling: edges → shapes → object parts.
5. **Flatten + fully connected + softmax:** class probabilities, pᵢ = e^(zᵢ)/Σ e^(zⱼ); scores (2, 1, 0.1) give (0.659, 0.242, 0.099).
6. **Training:** backpropagation; a shared filter's gradient is summed over all positions.
7. **Channels:** a colour image has 3 channels, so each filter is 3×3×3; a layer of 16 such filters needs only 16 × (27 + 1) = 448 weights, whatever the image size.

### C5. Worked example: computing a feature map
> [!example] ✏️ Draw this (Diagram 2)
~~~
   I (5×5)              K (3×3)        feature map (3×3)
   [1 1 1]0 0           1 0 1          4 3 4
   [0 1 1]1 0     ⊛     0 1 0    =     2 4 3
   [0 0 1]1 1           1 0 1          2 3 4
    0 0 1 1 0
    0 1 1 0 0
~~~
Top-left value: 1·1 + 1·0 + 1·1 + 0·0 + 1·1 + 1·0 + 0·1 + 0·0 + 1·1 = **4**. Output size **o = (n + 2p − f)/s + 1** = (5 − 3)/1 + 1 = 3.

| Setting | Output |
|---|---|
| Stride 1, no padding | 3×3: [ [4, 3, 4], [2, 4, 3], [2, 3, 4] ] |
| Stride 2 | 2×2: [ [4, 4], [2, 4] ] |
| Padding 1 | 5×5 (same size as input) |
| Bias −3, then ReLU | [ [1, 0, 1], [0, 1, 0], [0, 0, 1] ] |

**Pooling example (edge detector):** a 6×6 image, left half 0 and right half 1, with K = [ [−1, 0, 1], [−1, 0, 1], [−1, 0, 1] ] gives a 4×4 map whose every row is [0, 3, 3, 0] (3 on the edge, 0 on flat areas); 2×2 max pooling gives [ [3, 3], [3, 3] ]: "edge present" survives in a map 4 times smaller.

### C6. How a CNN handles spatial features
- **Local receptive field:** each neuron sees a small patch, so it learns local patterns.
- **Weight sharing:** the same filter at every position; a 28×28 → 26×26 fully connected layer needs 784 × 676 = **529,984** weights, one 3×3 filter needs **9 + 1**.
- **Translation equivariance:** shifting the input shifts the feature map by the same amount, so position does not have to be learned.
- **Pooling:** tolerance to small shifts, less computation.
- **Hierarchy:** layer by layer, from edges to objects.

| Basis | Fully connected network | CNN |
|---|---|---|
| Connections | Every input to every neuron | Local patch only |
| Weights | One per connection | Shared filters |
| Uses 2-D structure | No | Yes |
| Shift tolerance | None | Built in |

**Famous networks:** LeNet-5 (LeCun et al., 1998) read handwritten digits with about 60,000 parameters; AlexNet (2012) used ReLU, dropout and GPUs, about 60 million parameters, and cut the ImageNet top-5 error to 15.3% (runner-up 26.2%).
**Applications:** image classification, face recognition, medical scans (tumours, X-rays), defect inspection, self-driving perception.

| Advantages | Limitations |
|---|---|
| Few parameters; learns features itself | Needs much labelled data and computation |
| Shift-tolerant | Only partly rotation/scale tolerant |
| State of the art for images (LeNet-5, AlexNet) | No memory of sequences |

### C7. Conclusion
A CNN extracts spatial features with shared sliding filters, adds non-linearity with ReLU, shrinks maps by pooling, and classifies with fully connected layers and softmax. Local receptive fields and weight sharing make it accurate and economical on images.

---

## Part D — 2-mark answers (each fills one page)
Formula for every 2-marker (about 200–250 words, one page): **definition (2–3 lines) → explanation (4–6 lines) → small diagram or table → 3–4 key points → one example → one-line conclusion.**

### (a) What is a convolution layer and a feature map?
**Definition.** A **convolution layer** applies small learnable filters (kernels) that slide over its input; at each position it computes the weighted sum of the local patch plus a bias. The grid of these values for one filter is a **feature map**, which shows where in the input that filter's pattern occurs.

**Explanation.** For an input X and filter K, y(i, j) = Σₘ Σₙ X(i + m, j + n)K(m, n) + b, usually followed by ReLU. Each filter learns to detect one pattern (an edge, a corner, a texture); a layer with k filters gives k feature maps. The filter weights are the same at every position, so the pattern is detected wherever it is.

~~~
   input patch (3×3) ⊛ filter (3×3) ──► one number ──► slide ──► feature map
~~~

| Input | Filter | Stride, padding | Map |
|---|---|---|---|
| 5×5 | 3×3 | 1, 0 | 3×3 |
| 28×28 | 3×3 | 1, 0 | 26×26 |

**Key points.**
- Local receptive field and shared weights.
- Output size o = (n + 2p − f)/s + 1.
- Filters are learned by backpropagation, not designed.

**Example.** I = [ [1,1,1,0,0], [0,1,1,1,0], [0,0,1,1,1], [0,0,1,1,0], [0,1,1,0,0] ] with K = [ [1,0,1], [0,1,0], [1,0,1] ] gives the map [ [4, 3, 4], [2, 4, 3], [2, 3, 4] ]; the top-left value is 1 + 1 + 1 + 1 = 4.

**Conclusion.** A feature map is the answer to "where does this filter's pattern appear?".

### (b) What is pooling? Why is it used?
**Definition.** **Pooling** (subsampling) replaces each small block of a feature map by a single summary value: the maximum (**max pooling**) or the mean (**average pooling**). A 2×2 pool with stride 2 halves the width and height.

**Explanation.** After convolution the feature maps are large and record the exact position of every response. Pooling keeps the information "this feature is present in this region" while discarding the exact position. This makes the network tolerant of small shifts, reduces computation and memory for later layers, and helps prevent overfitting. Pooling has no weights to learn.

~~~
   ┌───┬───┐
   │0 3│3 0│        2×2 max pool       ┌───┐
   │0 3│3 0│   ───────────────────►    │3 3│
   ├───┼───┤                           │3 3│
   │0 3│3 0│                           └───┘
   │0 3│3 0│
   └───┴───┘
~~~

| Type | Keeps | Example on the map above |
|---|---|---|
| Max | Largest value | [ [3, 3], [3, 3] ] |
| Average | Mean value | [ [1.5, 1.5], [1.5, 1.5] ] |

**Key points.**
- Reduces size (4×4 → 2×2 is 4 times smaller).
- Gives translation tolerance.
- No learnable parameters; backprop sends the gradient to the max position.

**Example.** The vertical-edge map [0, 3, 3, 0] (each row) pools to all 3s: "edge present" survives. If the edge moves one pixel, the maximum usually stays inside the same 2×2 block, so the pooled map hardly changes.

**Conclusion.** Pooling summarises each region, making the CNN smaller and shift-tolerant.

### (c) What are local receptive fields and weight sharing?
**Definition.** A **local receptive field** is the small patch of the input (e.g. 3×3) that one convolution neuron is connected to. **Weight sharing** means that all neurons of one feature map use the same filter weights, at every position.

**Explanation.** Useful image patterns are small and can appear anywhere. Local receptive fields let each neuron learn a small pattern; weight sharing lets the same detector work at every position, so a feature learned in one corner is recognised in another. Together they reduce the number of parameters enormously and make the layer **translation-equivariant**. Stacking layers widens the field: two 3×3 layers together see 5×5 of the input.

| Layer (28×28 → 26×26) | Weights needed |
|---|---|
| Fully connected | 784 × 676 = 529,984 |
| One 3×3 convolution filter | 9 + 1 bias = 10 |

**Key points.**
- Sparse connections: each output depends on only f × f inputs.
- Same feature detected anywhere.
- Fewer parameters → less data needed, less overfitting.

**Example.** One vertical-edge filter [ [−1,0,1], [−1,0,1], [−1,0,1] ] finds the edge wherever it lies in the image, using just 9 weights. For a colour image a 3×3×3 filter has 27 weights; 16 such filters need 16 × (27 + 1) = 448, still tiny.

**Conclusion.** These two ideas are why CNNs need so few parameters for images.

### (d) Write the output-size formula of a convolution layer and explain stride and padding.
**Definition.** For an n × n input, an f × f filter, padding p and stride s, the feature map is **o × o** with **o = (n + 2p − f)/s + 1**.

**Explanation.** **Stride** is how many pixels the filter moves between positions; a larger stride gives a smaller map and less computation. **Padding** adds p rows and columns of zeros around the input so that border pixels are used as often as central ones and, with p = (f − 1)/2 ("same" padding), the map keeps the input's size. Without padding the map shrinks by f − 1 at each layer.

~~~
   n = 5, f = 3:   no padding → 3×3      padding 1 → 5×5      stride 2 → 2×2
~~~

| n | f | p | s | o |
|---|---|---|---|---|
| 5 | 3 | 0 | 1 | 3 |
| 5 | 3 | 0 | 2 | 2 |
| 28 | 3 | 1 | 1 | 28 |
| 32 | 5 | 0 | 1 | 28 |

**Key points.**
- The number of filters sets the depth, not the width and height.
- "Valid" (p = 0) shrinks the map; "same" keeps it.
- Stride 2 roughly halves the size, like pooling.

**Example.** LeNet-5's first layer: 32×32 input, 5×5 filters, no padding, stride 1 → (32 − 5)/1 + 1 = 28, so 6 maps of 28×28.

**Conclusion.** The formula decides every feature-map size in a CNN.

---

## How to stretch any point in the exam
For every bullet, write three things: **what it is** (1 line) → **why it happens / how it works** (1 line) → **an example** (1 line). Definition + Diagram 1 + convolution formula with Diagram 2 + the 5×5 numerical + the size formula + the edge/pooling example + principles + the comparison table fills 7–8 pages for a 14-marker.

## Check your understanding
1. If the ReLU layers were removed, why would a stack of convolution layers be no more powerful than a single convolution?
   *Hint:* What is a weighted sum of weighted sums?
2. Why does max pooling make the output tolerant of a one-pixel shift of the edge in the 6×6 example, but not of a large shift?
   *Hint:* Look at which 2×2 block the largest value falls in.
3. A 3×3 filter on a colour (3-channel) image: how many weights does it have, and why is that still tiny compared with a fully connected layer?
   *Hint:* Count 3 × 3 × 3, then compare with 784 × 676.

> [!tip] Remember (last-minute)
> - CNN = **conv + ReLU → pool → … → flatten → FC → softmax**; trained by backpropagation.
> - y(i, j) = ΣΣ X(i + m, j + n)K(m, n) + b; size **o = (n + 2p − f)/s + 1**.
> - 5×5 ⊛ 3×3 → [ [4,3,4], [2,4,3], [2,3,4] ]; edge filter → rows [0, 3, 3, 0] → max pool [ [3,3], [3,3] ].
> - **Local receptive field + weight sharing:** 529,984 weights (FC) vs 9 + 1 (one filter).
> - LeNet-5 (1998, ~60,000 parameters); AlexNet (2012, ~60 million, ReLU, GPUs).

---
Previous: [[NN-U3-09 Vanishing Gradient and ReLU]] · Next: [[NN-U3-11 Recurrent Neural Networks]] · [[NN-U3 - Quick Revision]]
