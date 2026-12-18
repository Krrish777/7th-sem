---
type: "topic"
subject: "Data Science"
unit: 2
syllabus_topics:
  - "Introduction to Programming Tools for Data Science"
  - "Toolkits using Python: Matplotlib, NumPy"
tags:
  - "exam"
  - "7th-sem"
  - "data-science"
---

# Python Toolkits - NumPy and Matplotlib

> [!question] Likely question [predicted, not from a paper]
> "What are the main Python toolkits for data science? Explain NumPy and Matplotlib with suitable examples."
> "Explain the features of NumPy arrays. How is Matplotlib used to visualise data? Give the steps with an example."
>
> **For 7 marks write:** sections 2, 3 and 5 with one example each, and the table in section 4.

> [!info] Source
> Built from the syllabus textbooks and standard references [outside prof's notes]; the professor's PDFs were empty. References used: Joel Grus, *Data Science from Scratch* (O'Reilly); Jake VanderPlas, *Python Data Science Handbook* (O'Reilly); the official NumPy and Matplotlib documentation.

## 1. Introduction
A data scientist who stores one million sensor readings in a plain Python list and loops over them will wait; the same work on a NumPy array finishes in a fraction of the time. Once the numbers are processed, they must be shown as a picture, and Matplotlib draws that picture. Together they form the base of the Python data science stack.

## 2. Definitions
> [!note] Definitions
> - **Programming tools for data science** are languages and libraries used to collect, clean, analyse, model and visualise data. Python is the most widely used, because its libraries cover every step.
> - **NumPy (Numerical Python)** is an open-source Python library for fast numerical computing. Its core object is the *ndarray*, a fixed-type, multi-dimensional array.
> - **Matplotlib** is an open-source Python library for creating static, animated and interactive 2-D plots. Its `pyplot` module gives simple MATLAB-like plotting commands.

**Main Python toolkits at a glance**

| Toolkit | Job | Example use |
|---|---|---|
| **NumPy** | Fast arrays and maths | Average of 1 million temperature readings |
| **Matplotlib** | Charts and plots | Line chart of monthly sales |
| **Scikit-learn** | Machine learning | Classifying iris flowers into 3 species |
| **NLTK** | Text processing | Splitting a tweet into words |

## 3. NumPy: features
1. **ndarray (N-dimensional array).** It stores elements of one data type in a continuous block of memory, with a shape such as (rows, columns). *Example:* a greyscale image of 28 x 28 pixels, as in the MNIST digits dataset, is a 2-D array of shape (28, 28).
2. **Vectorisation.** An operation is written once and applied to every element, with the loop running in compiled C code. *Example:* `prices * 1.18` adds 18% GST to every price in an array without a `for` loop.
3. **Broadcasting.** Arrays of different shapes are combined by stretching the smaller one. *Example:* subtracting a 1-D array of 3 column means from a (100, 3) marks table centres all 100 students' marks in one line.
4. **Universal functions (ufuncs).** Built-in fast functions such as `np.sqrt`, `np.exp`, `np.mean` and `np.std` work on whole arrays. *Example:* `np.mean(marks)` gives the class average.
5. **Indexing, slicing and boolean masking.** Parts of an array are selected by position or by condition. *Example:* `marks[marks < 40]` returns only the failing marks.
6. **Linear algebra and random numbers.** Sub-modules `np.linalg` and `np.random` give matrix products, inverses, eigenvalues and random samples. *Example:* `np.random.randint(1, 7, 1000)` simulates 1,000 dice throws.
7. **Base for other libraries.** Pandas, Scikit-learn and Matplotlib all accept and return NumPy arrays. *Example:* Scikit-learn's `fit(X, y)` expects X as a 2-D NumPy array.

```python
import numpy as np
marks = np.array([45, 78, 32, 90, 66])
print(marks.mean())        # 62.2
print(marks[marks >= 40])  # [45 78 90 66]
```

## 4. Python list vs NumPy array

| Basis | Python list | NumPy array |
|---|---|---|
| Data type | Mixed types allowed | One fixed type |
| Memory | Each item is a separate object | One compact block |
| Speed | Slow, Python-level loops | Fast, compiled vectorised code |
| Maths | `[1,2]*2` gives `[1,2,1,2]` | `np.array([1,2])*2` gives `[2 4]` |
| Dimensions | Nested lists, awkward | Native N-D with `shape` |
| Example | A to-do list of strings | A 1000 x 1000 matrix of pixel values |

## 5. Matplotlib: structure and working
**Key parts of a plot**
- **Figure.** The whole window or page that holds everything. *Example:* one PNG file saved for a report.
- **Axes.** One plotting area inside the figure, with its own x-axis and y-axis. *Example:* a figure with 2 Axes, sales on the left and profit on the right.
- **Axis, ticks and labels.** The number lines, their marks and their names. *Example:* x-axis labelled "Month", ticks Jan to Dec.
- **Plot elements.** Lines, bars, markers, legend and title. *Example:* a red line for 2024 and a blue line for 2025, with a legend.

**Two interfaces**
- **pyplot (state-based).** Quick commands act on the current figure. *Example:* `plt.plot(x, y); plt.show()`.
- **Object-oriented.** Create `fig, ax = plt.subplots()` and call methods on `ax`. *Example:* used when a dashboard has 4 sub-plots in a 2 x 2 grid.

> [!example] Draw this in the exam
> ```mermaid
> flowchart TD
>   A["Import numpy and matplotlib.pyplot"] --> B["Prepare data as arrays"]
>   B --> C["Create figure: plt.figure or plt.subplots"]
>   C --> D["Plot: plot, bar, scatter, hist"]
>   D --> E["Add title, axis labels, legend"]
>   E --> F["Show with plt.show or save with plt.savefig"]
> ```

```python
import matplotlib.pyplot as plt
months = ["Jan", "Feb", "Mar", "Apr"]
sales = [120, 150, 90, 180]          # sample values
plt.plot(months, sales, marker="o"); plt.title("Monthly sales")
plt.xlabel("Month"); plt.ylabel("Units"); plt.show()
```

**Common plot functions**

| Function | Chart | Example |
|---|---|---|
| `plt.plot()` | Line chart | Daily share price of a company |
| `plt.bar()` | Bar chart | Students per branch: CSE, ECE, ME |
| `plt.scatter()` | Scatterplot | Hours studied vs marks |
| `plt.hist()` | Histogram | Spread of exam marks in buckets of 10 |
| `plt.pie()` | Pie chart | Share of monthly expenses |

## 6. Advantages and limitations
**Advantages**
- **Speed and memory efficiency (NumPy).** *Example:* a 10-million-element array sums quickly where a list loop is far slower.
- **Full control over every chart detail (Matplotlib).** *Example:* fonts, colours and tick marks can be set to a journal's style.
- **Free and open source.** *Example:* a student can install both with `pip install numpy matplotlib` at no cost.

**Limitations**
- **NumPy arrays hold one data type.** *Example:* a table of names and marks is better handled in Pandas.
- **Matplotlib charts are static by default and need many lines for a polished look.** *Example:* an interactive web dashboard is easier in Plotly; Seaborn gives nicer statistical defaults on top of Matplotlib.

## 7. Applications
- **Scientific research.** *Example:* the NumPy paper in *Nature* (2020) reports its use in the first image of a black hole and in the detection of gravitational waves.
- **Image processing.** *Example:* a photo is a 3-D array (height, width, 3 colour channels).
- **Business reporting.** *Example:* a monthly revenue line chart saved as PNG for a slide.
- **Machine learning.** *Example:* plotting training loss against epochs to check whether a model is learning.

## 8. Conclusion
NumPy provides the fast array and mathematical engine of Python data science, and Matplotlib turns those arrays into charts. Almost every other library, including Pandas, Scikit-learn and Seaborn, is built on or works with these two, so they are the first tools a data scientist learns.

> [!tip] Remember
> - NumPy core object = **ndarray**: one type, fixed shape, contiguous memory.
> - Speed comes from **vectorisation** and **broadcasting**, not Python loops.
> - Matplotlib hierarchy: **Figure > Axes > Axis > elements**.
> - pyplot = quick; object-oriented (`fig, ax`) = multiple plots.
> - Steps: import, data, figure, plot, label, show or save.
> - Draw the list-vs-array table and the plotting flowchart.

**Links:** previous [[DS-U1-05 Myths of Data Science]] · next [[DS-U2-02 Python Toolkits - Scikit-learn and NLTK]] · [[DS - Home]]
