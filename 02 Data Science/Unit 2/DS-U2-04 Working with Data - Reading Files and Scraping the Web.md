---
type: "topic"
subject: "Data Science"
unit: 2
syllabus_topics:
  - "working with data: Reading Files, Scraping the Web"
tags:
  - "exam"
  - "7th-sem"
  - "data-science"
---

# Working with Data - Reading Files and Scraping the Web

> [!question] Likely question [predicted, not from a paper]
> "Explain how data is read from text and delimited files in Python. What is web scraping? Explain its steps with an example."
> "Describe the methods of getting data for data science. Discuss web scraping, its tools and its ethical issues."
>
> **For 7 marks write:** sections 2 and 3 for files, or sections 2, 4 and 5 for scraping, with the matching diagram.

> [!info] Source
> Built from the syllabus textbooks and standard references [outside prof's notes]; the professor's PDFs were empty. References used: Joel Grus, *Data Science from Scratch* (O'Reilly), chapter "Getting Data"; the official Python documentation (`open`, `csv` module); the Beautiful Soup documentation.

## 1. Introduction
No analysis can begin until the data is inside the program. Some data already sits in files such as a CSV export from a college ERP; other data exists only on web pages, such as product prices on a shopping site. Reading files and scraping the web are the two basic ways to get it.

## 2. Definitions
> [!note] Definitions
> - **Reading a file** means opening a stored file, loading its contents into memory and converting them into Python objects such as strings, lists or dictionaries.
> - **Delimited file:** a text file in which fields are separated by a fixed character, such as a comma (CSV) or a tab (TSV).
> - **Web scraping** is the automatic extraction of data from web pages by downloading their HTML and parsing out the required parts.

## 3. Reading files
### 3.1 Text files
1. **Open the file with a mode.** `open(name, mode)` returns a file object. *Example:* `open("marks.txt", "r")` opens for reading.
2. **Use `with` so the file closes automatically.** *Example:* even if an error occurs while reading a log file, `with` closes it.
3. **Read line by line.** Iterating over the file gives one line at a time, which saves memory. *Example:* counting lines that start with "ERROR" in a 2 GB server log without loading it all.
4. **Strip and split.** `line.strip()` removes the newline; `split()` breaks the line into fields. *Example:* from a file of email addresses, `email.split("@")[1]` gives the domain, and a `Counter` counts how many are gmail.com.
5. **Set the encoding.** *Example:* `encoding="utf-8"` reads Hindi text correctly.

| Mode | Meaning | Example |
|---|---|---|
| `"r"` | Read only (default) | Load a dataset |
| `"w"` | Write; erases existing content | Save cleaned results |
| `"a"` | Append at the end | Add a new log entry |
| `"rb"` / `"wb"` | Binary read / write | Images, pickled models |

### 3.2 Delimited files (CSV and TSV)
- **Do not split on commas by hand.** A field may itself contain a comma. *Example:* the name "Sharma, Krish" inside quotes would break a plain `split(",")`.
- **`csv.reader`.** Returns each row as a list. *Example:* `csv.reader(f, delimiter="\t")` reads a tab-separated stock-price file.
- **`csv.DictReader`.** Uses the header row as keys, so each row becomes a dictionary. *Example:* `row["Fare"]` in the Kaggle Titanic `train.csv` (891 passengers).
- **`csv.writer`.** Writes rows back safely with correct quoting. *Example:* saving a cleaned student list.
- **Pandas `read_csv`.** One call loads a whole CSV into a DataFrame. *Example:* `pd.read_csv("train.csv")` gives an 891-row table ready for analysis.

```python
import csv
with open("train.csv", encoding="utf-8") as f:
    for row in csv.DictReader(f):
        print(row["Name"], row["Survived"])
```

**Other common formats:** JSON from web APIs (read with the `json` module), Excel (`pd.read_excel`), and standard input, which lets a script work in a Unix pipe (`cat data.txt | python count.py`).

## 4. Scraping the web
**Why scrape:** the data is on a public web page but there is no download file or API. *Example:* book titles and prices from books.toscrape.com, a site built for scraping practice.

**Tools**
- **requests.** Sends an HTTP GET request and returns the page. *Example:* `requests.get(url).text` gives the raw HTML.
- **HTML structure.** Pages are made of nested tags with attributes such as `id` and `class`. *Example:* a price inside `<p class="price_color">`.
- **Beautiful Soup (bs4).** Parses HTML into a tree and finds tags. *Example:* `soup.find_all("p", class_="price_color")` returns every price tag.
- **Selenium.** Drives a real browser for pages built by JavaScript. *Example:* product lists that load only on scroll.

> [!example] Draw this in the exam
> ```mermaid
> flowchart TD
>   A["Check robots.txt and terms of use"] --> B["Send HTTP GET with requests"]
>   B --> C["Receive HTML"]
>   C --> D["Parse with BeautifulSoup"]
>   D --> E["Find tags by name, class, id"]
>   E --> F["Extract text and attributes"]
>   F --> G["Clean and convert types"]
>   G --> H["Store in CSV or database"]
> ```

### 4.1 Steps
1. **Check permission.** Read the site's `robots.txt` and terms. *Example:* `example.com/robots.txt` lists the paths bots must not visit.
2. **Inspect the page.** Use the browser's "Inspect" tool to find the tags that hold the data. *Example:* each book on books.toscrape.com sits in an `<article class="product_pod">`.
3. **Download the HTML.** *Example:* `html = requests.get(url).text`.
4. **Parse.** *Example:* `soup = BeautifulSoup(html, "html.parser")`.
5. **Extract.** Loop over the found tags and read `.text` or attributes. *Example:* `tag.text` gives "£51.77".
6. **Clean.** Remove symbols and convert types. *Example:* "£51.77" becomes the float 51.77.
7. **Store and repeat politely.** Save to CSV; add a delay between pages. *Example:* `time.sleep(1)` between 50 catalogue pages.

## 5. Challenges and ethics
- **Legal and terms of use.** Some sites forbid scraping. *Example:* a site whose terms ban automated access should be used through its API instead.
- **Server load.** Rapid requests can slow a site. *Example:* 1,000 requests per second may get your IP blocked.
- **Layout changes break scrapers.** *Example:* a renamed `class` makes `find_all` return nothing.
- **Dynamic content.** HTML from `requests` may not contain JavaScript-loaded data. *Example:* infinite-scroll feeds need Selenium or the site's API.
- **Privacy.** Personal data must not be collected or published without a lawful basis. *Example:* scraping users' phone numbers from a forum.

## 6. Reading files vs web scraping

| Basis | Reading files | Web scraping |
|---|---|---|
| Source | Local or shared file | Live web page |
| Structure | Already structured (rows, fields) | Semi-structured HTML |
| Python tools | `open`, `csv`, `json`, Pandas | `requests`, BeautifulSoup, Selenium |
| Reliability | Stable format | Breaks when the site changes |
| Permission | Usually given with the file | Must check robots.txt and terms |
| Example | Titanic `train.csv` | Book prices from books.toscrape.com |

**Better option where it exists:** an **API** returns clean JSON directly. *Example:* the GitHub API returns a user's repositories as JSON, so no HTML parsing is needed.

## 7. Conclusion
Getting data is the first step of every data science project. Files are read with `open` and the `csv` or `json` modules, or Pandas; data available only on web pages is collected by scraping with requests and Beautiful Soup, done politely and legally. When an API exists, it is preferred over scraping.

> [!tip] Remember
> - Always open files with **`with`**; read large files line by line.
> - Use the **csv module**, never a manual comma split; `DictReader` uses headers as keys.
> - Modes: r, w (erases), a (appends), b (binary).
> - Scraping = **requests + BeautifulSoup**; Selenium for JavaScript pages.
> - Steps: permission, inspect, download, parse, extract, clean, store.
> - Check robots.txt; prefer an API when one exists.

**Links:** previous [[DS-U2-03 Visualizing Data - Bar Charts, Line Charts and Scatterplots]] · next [[DS-U3-01 Data Science Methodology - Overview, Business Understanding and Analytic Approach]] · [[DS - Home]]
