---
cssclasses:
  - "exam-notes"
type: "topic"
subject: "Data Science"
unit: 1
syllabus_topics:
  - "Traits of Big data"
tags:
  - "exam"
  - "7th-sem"
  - "data-science"
---

# Traits of Big Data

> [!question] Likely question [predicted, not from a paper]
> "What is big data? Explain the traits (V's) of big data with suitable examples."
> "Discuss the characteristics of big data. How is big data different from traditional data?"
>
> **For 7 marks write:** sections 2 and 3 (definition, the five V's with an example each).

> [!info] Source
> Built from the syllabus textbooks and standard references [outside prof's notes]; the professor's PDFs were empty. References used: Cielen, Meysman and Ali, *Introducing Data Science* (Manning, 2016); Doug Laney, "3D Data Management: Controlling Data Volume, Velocity and Variety" (META Group, 2001).

## 1. Introduction
A small shop can keep its sales in one Excel sheet. India's UPI network handles more than ten billion transactions a month, which no single spreadsheet or ordinary database can store and analyse in time. Data of this kind is called big data, and it is recognised by a set of traits called the V's.

## 2. Definition
> [!note] Definitions
> - **Big data** is data whose volume, speed of arrival or variety is so large that it cannot be stored, processed or analysed in reasonable time by traditional tools such as a single relational database.
> - **Doug Laney (META Group, 2001)** described the challenge of growing data in three dimensions: volume, velocity and variety. Later authors added veracity and value.

Big data is therefore not defined by a fixed size such as "one terabyte". It is defined relative to the tools available: data is "big" when ordinary tools fail on it.

## 3. Traits of big data (the V's)

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30}}}%%
flowchart TD
  BD["BIG DATA"]:::inp --> L["Original 3 V's<br/>Laney, 2001"]:::proc
  BD --> A["Added<br/>later"]:::proc
  L --> O
  A --> N
  subgraph O [" "]
  direction TB
  V1["Volume<br/>how much"]:::out ~~~ V2["Velocity<br/>how fast"]:::out
  V2 ~~~ V3["Variety<br/>how many forms"]:::out
  end
  subgraph N [" "]
  direction TB
  V4["Veracity<br/>how trustworthy"]:::dec ~~~ V5["Value<br/>how useful"]:::dec
  end
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: the left column is Laney's original three V's; the right column holds the two added later.

> [!example] Draw this in the exam
> Draw the five V's around "Big Data" as above, with a one-word meaning under each.

1. **Volume.** The quantity of data is very large, measured in terabytes, petabytes and more. Volume makes storage on one machine impossible and needs distributed storage. *Example:* YouTube has reported that more than 500 hours of video are uploaded every minute.
2. **Velocity.** Data arrives at high speed and often must be processed as it arrives (real time). *Example:* a card-fraud system must decide in under a second whether to approve a payment, while millions of other payments are arriving.
3. **Variety.** Data comes in many forms: structured (tables), semi-structured (JSON, XML, logs) and unstructured (text, images, audio, video). *Example:* a hospital holds billing tables, doctors' notes, X-ray images and ECG signals for the same patient.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 20}}}%%
flowchart TD
  PT["One patient's<br/>hospital data"]:::inp --> VA["Variety"]:::proc
  VA --> S1["Structured"]:::proc
  VA --> S2["Semi-<br/>structured"]:::proc
  VA --> S3["Unstructured"]:::proc
  S1 --> E1["Billing<br/>tables"]:::out
  S2 --> E2["JSON, XML,<br/>logs"]:::out
  S3 --> E3["Notes, X-rays,<br/>ECG"]:::out
  E1 --> DL["Stored together<br/>in a data lake"]:::out
  E2 --> DL
  E3 --> DL
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: variety means the same patient's data arrives in all three forms, from neat tables to images.

4. **Veracity.** The accuracy and trustworthiness of data. Big data often contains errors, duplicates, bias and noise. *Example:* Google Flu Trends, which estimated flu from search queries, badly overestimated US flu levels in the 2012-13 season because search behaviour did not track real illness.
5. **Value.** Data is useful only if it produces benefit after analysis. Storing data has a cost, so it must lead to a decision. *Example:* a retailer studies past sales before storms and stocks the items that sell more, such as torches and packaged food.

**Additional traits (mentioned by some authors)**
- **Variability.** The meaning or flow rate of data changes over time. *Example:* the word "apple" in tweets may refer to the fruit or the company; traffic on Flipkart jumps many times during a Big Billion Days sale.
- **Visualisation.** Large data must be shown in a form people can understand. *Example:* a heat map of Delhi showing pollution levels by area, instead of millions of sensor readings.
- **Validity.** Data must be correct for the purpose it is used for. *Example:* last year's prices are not valid for setting today's insurance premium.

![[big-data-visualisation-wikipedia-activity.png|420]]
*Figure: visualisation of big data: each coloured band is one Wikipedia user's edits over months, a picture of millions of records that a table could not show. Credit: Fernanda B. Viégas, CC BY 2.0, https://commons.wikimedia.org/wiki/File:Viegas-UserActivityonWikipedia.gif.*

## 4. Sources of big data

| Source | Type | Example |
|---|---|---|
| Social media | Unstructured text, images | Posts and comments on Instagram |
| Machines and sensors (IoT) | Streaming, machine-generated | Smart electricity meters sending readings every 15 minutes |
| Transactions | Structured | UPI and card payments |
| Web and app logs | Semi-structured | Click records of an e-commerce site |
| Government records | Structured | Aadhaar enrolment data of over a billion residents |

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30}}}%%
flowchart TD
  subgraph SRC ["Sources"]
  direction TB
  s1["Social media"]:::inp ~~~ s2["Sensors and IoT"]:::inp
  s2 ~~~ s3["Transactions"]:::inp
  s3 ~~~ s4["Web and app logs"]:::inp
  s4 ~~~ s5["Government records"]:::inp
  end
  SRC --> BD["Big data<br/>store"]:::proc
  BD --> AN["Analysis and<br/>decisions"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: five kinds of source pour into one big data store, which is useful only once it is analysed.

## 5. Big data vs traditional data

| Basis | Traditional data | Big data |
|---|---|---|
| Volume | Gigabytes | Terabytes to petabytes and more |
| Structure | Mostly structured | Structured, semi-structured, unstructured |
| Speed | Batch, periodic updates | Continuous, often real time |
| Storage | Single server, relational database | Distributed clusters, NoSQL, data lakes |
| Processing | SQL on one machine | Parallel tools such as Hadoop and Spark |
| Schema | Fixed before storing | Often applied when reading |
| Example | A college's student record system | Uber's live trip and location data |

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30}}}%%
flowchart TD
  T["Traditional<br/>data"]:::inp --> T1["Gigabytes"]:::proc
  T1 --> T2["Mostly<br/>structured"]:::proc
  T2 --> T3["Batch<br/>updates"]:::proc
  T3 --> T4["One server,<br/>SQL"]:::out
  B["Big<br/>data"]:::inp --> B1["Terabytes to<br/>petabytes"]:::proc
  B1 --> B2["All three<br/>forms"]:::proc
  B2 --> B3["Real-time<br/>streams"]:::proc
  B3 --> B4["Clusters,<br/>Hadoop, Spark"]:::out
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: read each row across to compare the two columns: size, structure, speed, then storage and processing.

## 6. Technologies that handle the traits
- **Distributed storage (HDFS).** Splits a huge file across many machines; handles volume. *Example:* a 10 TB log file is stored as blocks on 100 servers.
- **Parallel processing (MapReduce, Spark).** Splits the computation across machines. Hadoop's design came from Google's papers on its file system (2003) and MapReduce (2004). *Example:* counting word frequency in millions of documents at once.
- **Stream processing (Kafka, Spark Streaming).** Handles velocity. *Example:* live cricket-score updates sent to millions of phones.
- **NoSQL databases (MongoDB, Cassandra).** Handle variety by storing documents and key-value data without a fixed table design. *Example:* storing product listings with different attributes for phones and shirts.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30}}}%%
flowchart TD
  BP["Big data<br/>problems"]:::inp --> V1["Volume"]:::bad
  BP --> V2
  BP --> V3
  V1 --> H["HDFS<br/>storage"]:::out
  V2["Velocity"]:::bad --> K["Kafka, Spark<br/>Streaming"]:::out
  V3["Variety"]:::bad --> NS["NoSQL:<br/>MongoDB"]:::out
  H --> P["MapReduce,<br/>Spark"]:::proc
  P --> IN["Usable<br/>insight"]:::out
  K --> IN
  NS --> IN
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: each V is a problem (red) and the box under it is the technology that solves it (green).

> [!example] Draw this in the exam
> Draw the three V's on top and the matching technology under each; it links traits to tools in one picture.

![[hadoop-architecture.png|420]]
*Figure: Hadoop multi-node cluster: the HDFS layer (name node and data nodes) stores the blocks, and the MapReduce layer (job tracker and task trackers) runs the work on the same machines. Credit: unknown author, Public domain, https://commons.wikimedia.org/wiki/File:Hadoop_1.png.*

## 7. Challenges of big data
- **Storage and cost.** *Example:* keeping years of CCTV footage needs large paid storage.
- **Data quality.** *Example:* the same customer appears as "R. Kumar" and "Rahul Kumar".
- **Privacy and security.** *Example:* leaked health records can harm patients; laws such as India's Digital Personal Data Protection Act, 2023 control their use.
- **Shortage of skills.** *Example:* a company buys a Hadoop cluster but has no engineer to run it.

```mermaid
%%{init: {"flowchart": {"nodeSpacing": 30}}}%%
flowchart TD
  BD["Big data<br/>challenges"]:::inp --> C1["Storage<br/>and cost"]:::bad
  C1 --> C2["Data<br/>quality"]:::bad
  C2 --> C3["Privacy and<br/>security"]:::bad
  C3 --> C4["Shortage<br/>of skills"]:::bad
  classDef inp fill:#fff176,stroke:#000,color:#000
  classDef proc fill:#90caf9,stroke:#000,color:#000
  classDef out fill:#a5d6a7,stroke:#000,color:#000
  classDef bad fill:#ef9a9a,stroke:#000,color:#000
  classDef dec fill:#ffcc80,stroke:#000,color:#000
```
Read it: four challenges, one under the other, each needing one example in the answer.

![[big-data-cartoon.jpg|420]]
*Figure: cartoon on the privacy risk of big data: a border officer scores a traveller from his purchases, tweets and location history. Credit: Thierry Gregorius, CC BY 2.0, https://commons.wikimedia.org/wiki/File:Big_data_cartoon_t_gregorius.jpg.*

## 8. Conclusion
Big data is defined by its traits rather than a fixed size. Volume, velocity and variety describe the difficulty of handling it; veracity and value decide whether handling it is worthwhile. Distributed storage and parallel processing make it manageable, but quality and privacy remain the main challenges.

> [!tip] Remember
> - Big data = data that traditional tools cannot handle in reasonable time.
> - Original 3 V's (Laney, 2001): volume, velocity, variety.
> - Added later: veracity and value; some books add variability, visualisation, validity.
> - Give one named example for every V.
> - Google Flu Trends is the standard example of a veracity failure.
> - Hadoop and Spark handle volume; streaming tools handle velocity; NoSQL handles variety.

Previous: [[DS-U1-01 Concept of Data Science]] · Next: [[DS-U1-03 Statistical Modelling and Algorithm Modelling]] · [[DS - Home]]
