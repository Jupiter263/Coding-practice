# Framing Shifts in Chinese State Media Coverage of Taiwan

Evidence from *People's Daily* (1950–2025).

## Overview

This project extracts People's Daily articles that mention Taiwan-related keywords and measures how the framing of Taiwan changes over time. Articles are scored with a dictionary-based approach across six frames, and the trends are compared around key historical events.

## Data

- **Source:** Hugging Face dataset [`Papersnake/people_daily_news`](https://huggingface.co/datasets/Papersnake/people_daily_news), one `.jsonl.gz` file per year.
- **Filtering:** an article is kept if its text contains any of: 台湾, 台独, 台北, 台湾问题, 台海, 解放台湾.
- Raw data is not committed to this repository (see `.gitignore`). The notebook reads the files from the local Hugging Face cache.

## Method

1. Filter articles by keyword for each year from 1950 to 2025.
2. Count the dictionary words of each frame in every article and normalize by text length (frequency per 1000 characters).
3. Aggregate by year and by month (mean across articles).
4. Plot trends and mark key events.
5. Compare the Military_Hostile frame before and after 1979 with an independent two-sample t-test.

### Frames

| Frame | Focus |
|---|---|
| Military_Hostile | Military confrontation and hostile rhetoric |
| United_Front | Kinship appeals and peaceful reunification |
| Sovereignty_Warning | Anti-independence and territorial integrity |
| Economic_Social | Trade, tourism and exchange |
| International_Diplomacy | US relations, arms sales, diplomatic recognition |
| System_Governance | Taiwan political figures, parties and cross-strait institutions |

## Repository Structure

```text
pd-taiwan-attitude/
├── README.md
├── notebooks/
│   ├── analysis.ipynb      # main analysis
│   └── llm_test.ipynb      # LLM-based text analysis tests
├── data/
│   ├── raw/                # not committed
│   └── sample/             # small sample, committed
├── dictionaries/           # frame dictionaries (planned)
├── code/                   # reusable scripts (planned)
├── output/                 # figures and tables, not committed
└── notes/
    └── coding_notes.md
```

## How to Run

1. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib scipy huggingface_hub
   ```
2. Download the dataset to the local Hugging Face cache:
   ```bash
   huggingface-cli download Papersnake/people_daily_news --repo-type dataset
   ```
3. Open `notebooks/analysis.ipynb` and run all cells. If your cache is not at `~/.cache/huggingface`, edit `HF_DIR` in the data loading cell.

## Status

Work in progress. Planned next steps:

- Move frame dictionaries into `dictionaries/` as csv files.
- Refactor repeated code into `code/`.
- Finish the LLM-based analysis in `llm_test.ipynb`.