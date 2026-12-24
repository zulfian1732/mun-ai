# MUN-AI
[![version](https://img.shields.io/gitlab/v/tag/zulfian1732/mun-ai?label=version&labelColor=5e5c64&color=3584e4)](https://gitlab.com/zulfian1732/mun-ai/-/tags)

> The source code is hosted here on [GitLab](https://gitlab.com/zulfian1732/mun-ai).    

Ask plain-language questions about tabular data using an LLM. Designed with data privacy in mind, only the column names of your file are sent to the LLM, as a reference for matching your question. Your actual data (values and rows) stays completely local.

> **Personal experiment, still a prototype.** It is tested on a small set of datasets and questions. Expect rough edges, and review the results yourself (see [Known limitations](#️-known-limitations)).

> **Repository Note:** This GitLab repository is the primary source of truth. A mirror is available on [GitHub](https://github.com/zulfian1732/mun-ai), though all active development and issues are managed here.

> **Related project:** [Munquet](https://gitlab.com/zulfian1732/munquet), a desktop tool (on Flathub) that converts CSV/TSV files to Parquet.

---

## 🚀 Changelog
See [CHANGELOG (GitLab)](https://gitlab.com/zulfian1732/mun-ai/-/blob/main/CHANGELOG.md) for the latest version and detailed release notes.

---

## 📸 Screenshots

<details open>
<summary><b>1. Chart Result</b> — Static chart visualization for analytical intents</summary>
<br>
<p align="center">
<img src="https://gitlab.com/zulfian1732/mun-ai/-/raw/5bb0e9deda2d941e36e1ba9ee53403843d8cf5fe/screenshots/1-chart-result.png" width="800" alt="Chart Result"/>
<br>
<em>Static chart output generated for trend, comparison, correlation, or distribution intents.</em>
</p>
</details>

<details>
<summary><b>2. Table Result</b> — Tabular output for summary and filtering</summary>
<br>
<p align="center">
<img src="https://gitlab.com/zulfian1732/mun-ai/-/raw/5bb0e9deda2d941e36e1ba9ee53403843d8cf5fe/screenshots/2-table-result.png" width="800" alt="Table Result"/>
<br>
<em>Structured data table generated for summary or filtering query intents.</em>
</p>
</details>

<details>
<summary><b>3. Dataset Preview</b> — Random 10-row sample across all columns</summary>
<br>
<p align="center">
<img src="https://gitlab.com/zulfian1732/mun-ai/-/raw/5bb0e9deda2d941e36e1ba9ee53403843d8cf5fe/screenshots/3-dataset-preview.png" width="800" alt="Dataset Preview"/>
<br>
<em>Tabular dataset preview displaying 10 random rows across all columns.</em>
</p>
</details>

<details>
<summary><b>4. Data Quality</b> — Column-level profiling and quality metrics</summary>
<br>
<p align="center">
<img src="https://gitlab.com/zulfian1732/mun-ai/-/raw/5bb0e9deda2d941e36e1ba9ee53403843d8cf5fe/screenshots/4-data-quality.png" width="800" alt="Data Quality"/>
<br>
<em>Data quality overview showing data types and completeness metrics across all columns.</em>
</p>
</details>

<details>
<summary><b>5. Execution Logs</b> — Real-time status and query execution timing</summary>
<br>
<p align="center">
<img src="https://gitlab.com/zulfian1732/mun-ai/-/blob/5bb0e9deda2d941e36e1ba9ee53403843d8cf5fe/screenshots/5-logs.png" width="800" alt="Execution Logs"/>
<br>
<em>Real-time status logs tracking file operations, query execution duration, and completion status.</em>
</p>
</details>

<details>
<summary><b>6. Setup LLM</b> — Provider configuration for Ollama and OpenAI-compatible APIs</summary>
<br>
<p align="center">
<img src="https://gitlab.com/zulfian1732/mun-ai/-/raw/5bb0e9deda2d941e36e1ba9ee53403843d8cf5fe/screenshots/6-setup-llm.png" width="800" alt="Setup LLM"/>
<br>
<em>LLM provider setup supporting local Ollama models and OpenAI-compatible endpoints.</em>
</p>
</details>

---

## ⚙️ How it works

```
question → keyword match (analysis type) → LLM fills a typed schema (TypeChat)
         → normalizers fix common mistakes → DuckDB computes on the file → pandas DataFrame
```

1. **Keyword matching** picks one of six analysis types. The LLM is not involved in this step.
2. **TypeChat** asks the LLM to fill a typed JSON schema for that analysis type, and validates the JSON.
3. **Normalizers** (plain code) correct recurring mistakes in the model's output.
4. **DuckDB** runs the query over the full file, not a sample.
5. The result is a **pandas DataFrame**. The backend does not draw charts. The optional [GUI](#️-optional-gui) draws them from the DataFrame with matplotlib.

If something is ambiguous (for example, a filter value without a filter column, or a result with too many rows), the tool asks you instead of guessing. The tool prints what the model returned, what the normalizers changed, and the SQL it ran, so you can check it. Results are verifiable, not verified.

## 🔒 Privacy

- **Sent to the LLM:** only the column names of the loaded file, as a reference for matching your question.
- **Never sent:** data types, sample values, rows.

Column names can be sensitive too, so this lowers the risk but does not remove it. With a local model through Ollama, nothing leaves your machine. With a cloud API, the column names of your file are sent to that provider.

---

## 📦 Installation

Requirements:

- A Linux terminal. (Developed and tested on Linux.)
- Python. I develop and test with Python 3.13.12. `pyproject.toml` allows 3.12 or newer, but I have not tested older versions.
- Either [Ollama](https://ollama.com) or an API key for any OpenAI-compatible LLM provider. `setup_llm.py` lets you manually configure the provider name, model, base URL/endpoint, and API key (tested primarily with Ollama and [Groq](https://groq.com))

### 1. Get the code and create a virtual environment

```bash
git clone https://gitlab.com/zulfian1732/mun-ai.git
cd mun-ai
python3 -m venv .venv
source .venv/bin/activate
```

### 2. Install

With the environment active:

```bash
pip install .
```

### 3. Set up the LLM

1. Install Ollama following the instructions on the Ollama website.
2. Pull the model used in my tests:
   ```bash
   ollama pull granite4.1:3b
   ```
3. With the environment active, run the initial setup from the repository folder:
   ```bash
   python setup_llm.py
   ```

### 4. Run

```bash
mun-ai -h
```

(`mun-ai` with no arguments opens the optional [GUI](#️-optional-gui).)

### Flatpak (local build)

The GUI can also be built as a Flatpak from the manifest in this repository. This is a local build, not a published package.

```bash
flatpak-builder --user --install --force-clean build-dir io.gitlab.zulfian1732.mun-ai.Devel.json
flatpak run io.gitlab.zulfian1732.mun-ai.Devel
```

The first build is slow, because DuckDB and other dependencies are built from source. The Flatpak includes the GUI only; the command-line tool is intended for the `pip` install above.

In my tests, `granite4.1:3b` was a good balance for a 16 GB laptop without a GPU. That is only my experience with this schema and these questions.

---

## ▶️ Usage

```bash
mun-ai -f path/to/data.parquet -q "Trend of fare amount over time grouped by payment type 2 and 4"
```

```
usage: mun-ai [-h] [-f FILE] [-q QUERY] [-t DATASET CATEGORY]

  -f, --file FILE       Dataset file path (.parquet/.csv/.tsv)
  -q, --query QUERY     Natural language query (in quotes)
  -t, --test DATASET CATEGORY
                        Developer test with reference dataset (e.g., -t gold trend)
```

Parquet is recommended. [Munquet](https://gitlab.com/zulfian1732/munquet) can convert CSV to Parquet.

### Writing questions

Questions are guided, not free-form. The analysis type is picked from keywords in your question, before the LLM is called. Matching is fuzzy per word, so small typos are tolerated (for example "averge" or "corelation"). If no keyword matches well enough, the question is rejected without calling the LLM.

| Type | Asks for | Keywords | Example (from the built-in test questions) |
|---|---|---|---|
| `summary` | an aggregate, optionally per group | total, sum, average, mean, count, records, maximum, max, minimum, min, highest, lowest | `Average Value per month in 2010` |
| `trend` | a value over time | trend, scatter, growth, increase, decrease, progression, time series | `Monthly trend of Value from 2015 to 2020` |
| `filter` | the rows that match a condition | filter, where, list | `Filter data where Value above 1000 from 2010 to 2015` |
| `compare` | groups side by side, or a ranking | compare, comparison, vs, versus, against, `top N`, `bottom N` | `Compare average fare amount between vendor 1 and 2` |
| `correlation` | the relationship between two columns | correlation, relationship, correlated, related, association | `Show correlation between trip_distance and fare_amount` |
| `distribution` | the spread of a column | distribution, boxplot, histogram, spread, variance | `Show boxplot of tip_amount by payment type` |

Some rules to know:

- **If a question contains keywords of several types, the more specific one wins:** correlation, then distribution, then trend, then compare, then filter, then summary. For example, "Trend of maximum confirmed cases" is a `trend` question, not a `summary`.
- **`top` and `bottom` need a number** (`Top 5 ...`). The word "top" alone does not count.
- **`between`, `vs`, `versus` and `against` count as `compare` only when the question has no year or month name** and no keyword of a more specific type. Starting the question with "Compare" or "Top N" always works.
- **State the aggregation explicitly** ("total", "average", "maximum", "minimum", "count"). If you do not, the model may choose one (for example `sum` or `mean`), and `sum` is used only when the model leaves it empty.
- **Time granularity is read only from your question:** "daily", "weekly", "monthly", "yearly", or "per day/week/month/year". If you do not state one, the data is used as it is, and if the result has more than 5,000 rows the tool asks you which granularity to use.
- **Column names** can be written as in the dataset (`fare_amount`). In my tests, writing them with spaces (`fare amount`) also worked.

### Developer test mode

`-t DATASET CATEGORY` runs the built-in test questions of a reference dataset.

```bash
mun-ai -t yellow_trip filter
```

- `DATASET`: `gold`, `covid`, `enthalpy`, `yellow_trip`, `bike_hour`, `rossmann_train`, `online_retail`
- `CATEGORY`: `summary`, `trend`, `compare`, `filter`, `correlation`, `distribution`, `all`, `invalid`
  - `invalid` exists only for `yellow_trip` (deliberately badly written questions).
  - `compare` and `correlation` do not exist for `gold`.

The dataset files are **not included** in this repository. Download them from their sources, convert them to Parquet, and put them in `datasets/` with the file names listed in [datasets/README.md](datasets/README.md).

Test mode reads the `datasets/` folder in the repository root, so run it from the repository folder. It works with both `pip install .` and `pip install -e .`.

---

## 🖥️ Optional GUI

A small graphical interface (GTK 4 and libadwaita) built on the same pipeline. It is experimental. Run `mun-ai` with no arguments to open it. With arguments (`-f`, `-q`, `-t`), `mun-ai` runs as a command-line tool.

What it does:
  
  - Opens a dataset and shows a preview and a data quality summary.
  - Takes a question and shows the result as a **table** or a **chart**. Each tab has **Save as CSV** or **Save as PNG**.
  - Shows the log of what the pipeline did (the same text the command-line tool prints).
  - Has a screen to set up the LLM provider. It is at the bottom left of the sidebar.
  
  Current limits:
    
  - It loads **one file at a time**. To open another file, replace the current one.
  - Sessions are **not saved** yet.
  - Charts are drawn in the GUI with matplotlib from the result DataFrame. The chart type follows the analysis type, not the model.
  - Tested on Linux only.
    
The GUI needs PyGObject and matplotlib, which are **not** installed by `pip install .`. Install them with the `ui` extra, inside the virtual environment:

```bash
pip install ".[ui]"
```

PyGObject only provides the Python bindings. GTK itself comes from your system, not from pip, so the host needs:

- GTK 4 and libadwaita, with their GObject Introspection data (typelibs)
- to build PyGObject: a C compiler, `pkg-config`, Python development headers, and the development files for GObject Introspection and Cairo

The package names depend on your distribution. On a GNOME desktop, GTK 4 and libadwaita are usually already installed, but the development packages may not be. Check your distribution's documentation for PyGObject.

The command-line tool works without any of this. If the GUI cannot be loaded, `mun-ai` without arguments prints a short "UI is not available" message with the CLI commands instead of opening a window.

---

## ⚠️ Known limitations

These come from my own tests. They are not a complete list.

- **Small models can map a field wrongly.** The valid column names are given to the model as guidance, not as a guarantee.
- **Filters are limited** to a date range, a category, and one numeric condition. If a question has two numeric conditions, one may be dropped without a warning. A category plus a numeric condition worked in one of my tests and lost a condition in another.
- **A column that does not exist may be replaced by one that does.** In one test, a question about `Age` and `Salary` on taxi data was answered with `passenger_count` and `fare_amount`. Check the columns in the printed query.
- **The aggregation depends on the model** unless the question states it explicitly (for example "total", "average", "maximum", "minimum", "count"). If the model leaves it empty, `sum` is used. On cumulative columns, such as running totals in the COVID dataset, use "maximum"; a sum is misleading.
- **The test set is not independent.** The normalizers were built from the same datasets and questions used for testing. It shows the pipeline runs, not that it generalizes.
- **The backend returns a DataFrame, not charts.** Charts exist only in the GUI, which is experimental: one file at a time, no saved sessions.

---

## 🧪 Tests

```bash
pip install ".[dev]"
pytest -v
```

Run it from the repository folder.

---

## 🎬 Demo videos

Recorded runs on several datasets are on my [YouTube channel](https://www.youtube.com/@zulfian1732) (see the MUN-AI playlist).

---

## 🎤 Talks

- **From Messy CSV to Natural-Language Insights: A Data-Sovereign Analysis Pipeline**, PyData Global 2026 (9 December 2026). [Slides](https://github.com/zulfian1732/conference-talks/tree/89fea2d2cb38581adfb8b76773c384e63685ba4f/pydata-global-2026)

---

## 💬 Feedback

This is an early prototype, and feedback helps a lot. Please open an issue: [Feedback wanted](https://gitlab.com/zulfian1732/mun-ai/-/work_items/1). Useful things to tell me:
  
  - What kind of data do you work with, and what questions do you typically ask?
  - Are there common analysis questions that MUN-AI doesn't support yet?
  - What did you try, and where did it fail or confuse you?
  
---

## 📄 License

See [LICENSE](LICENSE).

The reference datasets have their own licenses. See [datasets/README.md](datasets/README.md).

---

## 👨‍💻 Author

Zulfian
