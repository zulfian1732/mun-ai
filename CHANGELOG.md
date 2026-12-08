# CHANGELOG

Release notes:

## [0.1.0] - 2026-12-08

First initial release of the current design (TypeChat and DuckDB). Personal experiment, still a prototype.

### Added
- Command-line interface: `-f FILE`, `-q QUERY`, and `-t DATASET CATEGORY` for developer tests. Reads `.parquet`, `.csv` and `.tsv` files.
- Six analysis types (`summary`, `trend`, `compare`, `filter`, `correlation`, `distribution`), chosen by keyword matching. Low-confidence questions are rejected before the LLM is called.
- Typed schemas with TypeChat. Only the column names of the loaded file are sent to the LLM, never values, data types or rows.
- Normalizers that correct recurring mistakes in the model's output.
- Queries run with DuckDB over the full file. The result is a pandas DataFrame.
- Clarifying questions for ambiguous input (filter value without a filter column, results with too many rows, time column that is not a date).
- Column-name check against the dataset.
- Data quality summary of the loaded file.
- Retry once when the model's output cannot be parsed.
- `setup_llm.py` to configure the LLM: Ollama or any OpenAI-compatible provider (tested with Ollama and Groq).
- Experimental GUI (optional, GTK 4 and libadwaita: `pip install ".[ui]"`). It opens when `mun-ai` is run without arguments. It has dataset preview and data quality summary (with right-click to copy column headers), a log view, LLM setup, and result tabs (table and chart) with Save as CSV and Save as PNG. Charts are drawn with matplotlib from the result DataFrame.
- Flatpak manifest for a local build of the GUI.
- Developer test mode with reference datasets, read from the `datasets/` folder in the repository root.
- Test suite (`pytest`).

### Known limitations
- Filters: date range, one category and one numeric condition. A second numeric condition may be dropped without a warning.
- No charts in the backend. The GUI draws them.
- GUI: one file at a time, sessions are not saved.
