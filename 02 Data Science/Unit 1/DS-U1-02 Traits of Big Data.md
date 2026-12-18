---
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
flowchart TD
  BD["BIG DATA"] --> V1["Volume<br/>how much"]
  BD --> V2["Velocity<br/>how fast"]
  BD --> V3["Variety<br/>how many forms"]
  BD --> V4["Veracity<br/>how trustworthy"]
  BD --> V5["Value<br/>how useful"]
```

> [!example] Draw this in the exam
> Draw the five V's around "Big Data" as above, with a one-word meaning under each.

1. **Volume.** The quantity of data is very large, measured in terabytes, petabytes and more. Volume makes storage on one machine impossible and needs distributed storage. *Example:* YouTube has reported that more than 500 hours of video are uploaded every minute.
2. **Velocity.** Data arrives at high speed and often must be processed as it arrives (real time). *Example:* a card-fraud system must decide in under a second whether to approve a payment, while millions of other payments are arriving.
3. **Variety.** Data comes in many forms: structured (tables), semi-structured (JSON, XML, logs) and unstructured (text, images, audio, video). *Example:* a hospital holds billing tables, doctors' notes, X-ray images and ECG signals for the same patient.
4. **Veracity.** The accuracy and trustworthiness of data. Big data often contains errors, duplicates, bias and noise. *Example:* Google Flu Trends, which estimated flu from search queries, badly overestimated US flu levels in the 2012-13 season because search behaviour did not track real illness.
5. **Value.** Data is useful only if it produces benefit after analysis. Storing data has a cost, so it must lead to a decision. *Example:* a retailer studies past sales before storms and stocks the items that sell more, such as torches and packaged food.

**Additional traits (mentioned by some authors)**
- **Variability.** The meaning or flow rate of data changes over time. *Example:* the word "apple" in tweets may refer to the fruit or the company; traffic on Flipkart jumps many times during a Big Billion Days sale.
- **Visualisation.** Large data must be shown in a form people can understand. *Example:* a heat map of Delhi showing pollution levels by area, instead of millions of sensor readings.
- **Validity.** Data must be correct for the purpose it is used for. *Example:* last year's prices are not valid for setting today's insurance premium.

## 4. Sources of big data

| Source | Type | Example |
|---|---|---|
| Social media | Unstructured text, images | Posts and comments on Instagram |
| Machines and sensors (IoT) | Streaming, machine-generated | Smart electricity meters sending readings every 15 minutes |
| Transactions | Structured | UPI and card payments |
| Web and app logs | Semi-structured | Click records of an e-commerce site |
| Government records | Structured | Aadhaar enrolment data of over a billion residents |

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

## 6. Technologies that handle the traits
- **Distributed storage (HDFS).** Splits a huge file across many machines; handles volume. *Example:* a 10 TB log file is stored as blocks on 100 servers.
- **Parallel processing (MapReduce, Spark).** Splits the computation across machines. Hadoop's design came from Google's papers on its file system (2003) and MapReduce (2004). *Example:* counting word frequency in millions of documents at once.
- **Stream processing (Kafka, Spark Streaming).** Handles velocity. *Example:* live cricket-score updates sent to millions of phones.
- **NoSQL databases (MongoDB, Cassandra).** Handle variety by storing documents and key-value data without a fixed table design. *Example:* storing product listings with different attributes for phones and shirts.

## 7. Challenges of big data
- **Storage and cost.** *Example:* keeping years of CCTV footage needs large paid storage.
- **Data quality.** *Example:* the same customer appears as "R. Kumar" and "Rahul Kumar".
- **Privacy and security.** *Example:* leaked health records can harm patients; laws such as India's Digital Personal Data Protection Act, 2023 control their use.
- **Shortage of skills.** *Example:* a company buys a Hadoop cluster but has no engineer to run it.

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
