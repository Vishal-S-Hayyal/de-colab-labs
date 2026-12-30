# Data & Analytics Engineering Colab Labs

Interactive visual HTML lessons + zero-setup Google Colab practice notebooks covering **SQL (DuckDB)**, **PySpark & Delta Lake**, **Python-for-DE**, and **JEE-style Cumulative Weekend DPPs**.

> **Live Interactive Lesson Hub (GitHub Pages):** [vishal-s-hayyal.github.io/de-colab-labs](https://vishal-s-hayyal.github.io/de-colab-labs/)

## How This Repo Works (Hard-First Loop)
1. **Read the Interactive HTML Lesson** (visual mental model & traps — zero lab answers spoiled).
2. **Launch the Google Colab Lab** and solve every cell against strict edge-case `assert` checks.
3. **Struggle twice** before calling `show_hint("q1", 1)` or `show_hint("q1", 2)`.
4. **Weekend Cumulative DPP:** Timed mixed drill on a brand-new unseen dataset every weekend.

## Week 1 — Foundations Pack
| Lab | Interactive Lesson | Colab Notebook |
| :--- | :--- | :--- |
| **SQL L0** — Types, `NULL` Traps, Joins, Strings & Dates | [Open Lesson](https://vishal-s-hayyal.github.io/de-colab-labs/lessons/sql-l0-foundations.html) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Vishal-S-Hayyal/de-colab-labs/blob/main/notebooks/01_sql_l0_lab.ipynb) |
| **PySpark L0** — SparkSession, DataFrames, Schemas & Lazy Eval | [Open Lesson](https://vishal-s-hayyal.github.io/de-colab-labs/lessons/pyspark-l0-foundations.html) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Vishal-S-Hayyal/de-colab-labs/blob/main/notebooks/02_pyspark_l0_lab.ipynb) |
| **Python-for-DE L0** — Containers, Comprehensions, JSON & `O(1)` Lookup | [Open Lesson](https://vishal-s-hayyal.github.io/de-colab-labs/lessons/python-de-l0-warmup.html) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Vishal-S-Hayyal/de-colab-labs/blob/main/notebooks/03_python_de_l0_lab.ipynb) |
| **Weekend DPP #1** — Cumulative Mixed Revision (45 min) | — | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Vishal-S-Hayyal/de-colab-labs/blob/main/notebooks/04_weekend_dpp_01.ipynb) |

## Folder Map
```text
de-colab-labs/
├── index.html       # GitHub Pages hub
├── lessons/         # Self-contained interactive HTML lessons (zero external CDNs)
└── notebooks/       # 1-click Google Colab notebooks (auto-graded asserts, zero spoilers)
```

All datasets are 100% synthetic educational data.
