---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Data Science"
unit: 2
syllabus_topics:
  - "Visualizing Data: Bar Charts, Line Charts, Scatterplots"
tags:
  - "exam"
  - "7th-sem"
  - "data-science"
---

# Visualizing Data - Bar Charts, Line Charts and Scatterplots

> [!question] Likely question [predicted, not from a paper]
> "What is data visualisation? Explain bar charts, line charts and scatterplots with suitable examples and Python code."
> "Explain how to choose the right chart for given data. Compare bar chart, line chart and scatterplot."
>
> **For 7 marks write:** section 2, one point each from sections 4, 5 and 6 with its example, and the comparison table in section 7.

> [!info] Source
> Built from the syllabus textbooks and standard references [outside prof's notes]; the professor's PDFs were empty. References used: Joel Grus, *Data Science from Scratch* (O'Reilly), chapter "Visualizing Data"; the official Matplotlib documentation.

## 1. Introduction
A table of 365 daily sales figures hides the story; a single line chart shows at once that sales jump every Diwali. Visualisation turns numbers into shapes the eye reads in seconds, and three charts, bar, line and scatter, cover most everyday needs.

## 2. Definitions
> [!note] Definitions
> - **Data visualisation** is the graphical representation of data to explore it, find patterns and communicate results.
> - **Bar chart:** rectangular bars whose lengths show values of separate categories.
> - **Line chart:** points joined by lines to show how a value changes over an ordered variable, usually time.
> - **Scatterplot:** dots placed by two numeric variables to show the relationship between them.

## 3. Purposes of visualisation
Grus gives two uses: **exploring** data and **communicating** data.
1. **Exploration.** Charts reveal patterns, outliers and errors before modelling. *Example:* a scatterplot of age vs salary shows one employee aged 250, a data-entry error.
2. **Communication.** Charts explain findings to people who will not read tables. *Example:* a bar chart of branch-wise placements in a college brochure.
3. **Comparison.** *Example:* revenue of four product lines side by side.
4. **Trend detection.** *Example:* rising monthly active users after an app update.
5. **Relationship detection.** *Example:* advertising spend against sales.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  V["Data<br/>visualisation"]:::inp --> E["Explore:<br/>for the analyst"]:::proc
  V --> C["Communicate:<br/>for the reader"]:::proc
  E --> E1["Outliers and<br/>errors"]:::out
  E1 --> E2["Trends and<br/>relationships"]:::out
  C --> C1["Comparisons"]:::out
  C1 --> C2["Findings in<br/>reports"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: Grus's two purposes, each with the uses listed under it.

## 4. Bar chart
**When to use:** comparing a quantity across discrete categories, or showing a distribution of bucketed values.

**Key points**
- **Categories on one axis, values on the other.** *Example:* branches CSE, ECE, ME, CE on the x-axis; number of students on the y-axis.
- **Histogram as a bar chart.** Grouping numeric values into buckets and plotting the count per bucket shows a distribution. *Example:* exam marks grouped into 0-9, 10-19 … 90-100 with the count of students in each.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  R["Raw marks of<br/>all students"]:::inp --> B["Group into buckets:<br/>0-9, 10-19 ... 90-100"]:::proc
  B --> C["Count students<br/>per bucket"]:::proc
  C --> D["One bar<br/>per bucket"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: a histogram is just a bar chart drawn on bucket counts.

- **Horizontal and grouped bars.** `plt.barh` suits long labels; grouped bars compare two series. *Example:* male vs female enrolment per branch.
- **Start the y-axis at zero.** Grus warns that a y-axis starting above zero exaggerates small differences. *Example:* bars of 500 and 505 starting from 499 look like a 6-fold gap.

*In code:* `plt.bar(branches, students)` with branches CSE, ECE, ME, CE and students 120, 60, 45, 30 (sample values), then `plt.ylabel("Students")`, `plt.title("Students per branch")` and `plt.show()`.

![[matplotlib-bar-chart.png|420]]
*Figure: a Matplotlib bar chart from the official gallery: four categories on the x-axis, one bar each, y-axis starting at zero, with a title, axis label and legend. Credit: The Matplotlib development team, Matplotlib licence (BSD-style), https://matplotlib.org/stable/gallery/lines_bars_and_markers/bar_colors.html.*

## 5. Line chart
**When to use:** showing trends or change over a continuous, ordered variable.

**Key points**
- **X-axis is ordered.** Usually time: days, months, years. *Example:* a city's daily AQI for one month.
- **Multiple lines compare trends.** Each series gets a colour, line style and a legend entry. *Example:* Grus plots variance, bias-squared and total error against model complexity on one chart.
- **Markers show actual data points.** `marker="o"` marks each reading. *Example:* quarterly results where only 4 points are real.
- **Do not use for unordered categories.** Joining CSE to ECE with a line suggests a trend that does not exist. *Example:* branch-wise counts belong in a bar chart.

![[matplotlib-line-chart.png|420]]
*Figure: a Matplotlib line chart from the official gallery: an ordered x-axis (time in seconds), one value per point joined by a line, labelled axes with units and a title. Credit: The Matplotlib development team, Matplotlib licence (BSD-style), https://matplotlib.org/stable/gallery/lines_bars_and_markers/simple_plot.html.*

## 6. Scatterplot
**When to use:** showing the relationship between two numeric variables for many individuals.

**Key points**
- **Each dot is one record.** *Example:* Grus plots each user's number of friends against minutes spent on the site per day.
- **Pattern shows correlation.** Upward = positive, downward = negative, cloud = none. *Example:* hours studied vs marks slopes upward.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  S["Scatterplot<br/>shape"]:::inp --> SG
  subgraph SG ["Read the dots"]
  direction TB
  P["Slopes up: positive<br/>hours studied vs marks"]:::out ~~~ N["Slopes down:<br/>negative"]:::out
  N ~~~ Z["Round cloud:<br/>no correlation"]:::bad
  end
  SG --> W2["Even a strong pattern<br/>is not causation"]:::dec
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: read the overall direction of the dots to name the correlation.

![[correlation-scatterplot-patterns.png|420]]
*Figure: scatterplots with their correlation coefficient: top row from +1 to -1, middle row perfect lines, bottom row strong non-linear patterns that still have correlation 0. Credit: DenisBoigelot, original uploader was Imagecreator, CC0, https://commons.wikimedia.org/wiki/File:Correlation_examples2.svg.*

- **Labels and annotation.** `plt.annotate` names individual dots. *Example:* labelling the outlier student who studied least but scored highest.
- **Comparable axes.** When both axes measure the same thing, set equal scales with `plt.axis("equal")`, otherwise Matplotlib's automatic scales mislead. *Example:* Grus's test 1 vs test 2 grades.
- **Colour or size encodes a third variable.** *Example:* in the iris dataset, petal length vs petal width coloured by species shows three clear clusters.

![[matplotlib-scatterplot.png|420]]
*Figure: a Matplotlib scatterplot from the official gallery where marker size and colour encode two extra variables. Credit: The Matplotlib development team, Matplotlib licence (BSD-style), https://matplotlib.org/stable/gallery/lines_bars_and_markers/scatter_demo2.html.*

> [!example] Draw this in the exam
> Draw the chart-choice flowchart below.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  A{"Compare<br/>categories?"}:::dec -->|"Yes"| B["Bar chart"]:::out
  A -->|"No"| C{"Change<br/>over time?"}:::dec
  C -->|"Yes"| L["Line chart"]:::out
  C -->|"No"| D{"Two numbers<br/>related?"}:::dec
  D -->|"Yes"| S["Scatterplot"]:::out
  D -->|"No"| H["Histogram:<br/>bar chart of buckets"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: ask the three questions in order; the first "Yes" names the chart.

## 7. Comparison

| Basis | Bar chart | Line chart | Scatterplot |
|---|---|---|---|
| Data on x-axis | Categories | Ordered, usually time | Numeric variable |
| Data on y-axis | Value or count | Value | Numeric variable |
| Shows | Comparison | Trend | Relationship, correlation, clusters |
| Matplotlib | `plt.bar`, `plt.barh` | `plt.plot` | `plt.scatter` |
| Common error | Y-axis not from zero | Used for unordered categories | Unequal scales for comparable axes |
| Example | Phone sales by brand | Monthly rainfall | Height vs weight |

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  ER["Common chart<br/>errors"]:::inp --> B["Bar: y-axis<br/>not from zero"]:::bad
  B --> L["Line: joins<br/>unordered categories"]:::bad
  L --> S["Scatter: unequal<br/>scales"]:::bad
  S --> F["Fix: honest axes,<br/>right chart"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: one typical mistake per chart type, and the single rule that fixes them all.

## 8. Steps to make a good chart
1. **Choose the chart from the question.** *Example:* "Has revenue grown?" needs a line chart.
2. **Prepare clean data.** *Example:* remove a missing month instead of plotting it as zero.
3. **Label everything.** Title, axis labels with units, legend. *Example:* "Revenue (Rs crore)", not "y".
4. **Keep it honest.** Fair axis ranges and equal scales. *Example:* bar axes from zero.
5. **Keep it simple.** No 3-D effects or extra colours. *Example:* one highlight colour for the bar that matters.
6. **Show or save.** `plt.show()` or `plt.savefig("chart.png")`.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30, "rankSpacing": 35}}}%%
flowchart TD
  S1["1 Choose chart<br/>from the question"]:::inp --> S2["2 Prepare<br/>clean data"]:::proc
  S2 --> S3["3 Label title,<br/>axes, legend"]:::proc
  S3 --> S4["4 Keep it<br/>honest"]:::proc
  S4 --> S5["5 Keep it<br/>simple"]:::proc
  S5 --> S6["6 Show or<br/>save"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: the six steps in order; write them as a numbered list in the exam.

## 9. Limitations
- **Too many categories clutter a bar chart.** *Example:* 200 countries are unreadable; show the top 10.
- **Overlapping dots hide density in a scatterplot.** *Example:* 1 million users form a solid blob; use transparency (`alpha`) or a sample.
- **Correlation in a scatterplot is not causation.** *Example:* ice-cream sales and drowning both rise in summer.

## 10. Conclusion
Bar charts compare categories, line charts show trends, and scatterplots reveal relationships. Choosing the right chart, labelling it fully and keeping axes honest make data both explorable for the analyst and understandable for the reader. Matplotlib's `bar`, `plot` and `scatter` functions produce all three in a few lines.

> [!tip] Remember
> - Two purposes: **explore** and **communicate**.
> - Bar = compare categories; line = trend over time; scatter = relationship.
> - Histogram = bar chart of bucketed counts.
> - Bar y-axis starts at zero; equal axes for comparable scatter variables.
> - Never join unordered categories with a line.
> - Correlation is not causation.

**Links:** previous [[DS-U2-02 Python Toolkits - Scikit-learn and NLTK]] · next [[DS-U2-04 Working with Data - Reading Files and Scraping the Web]] · [[DS - Home]]
