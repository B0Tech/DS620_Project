# When the Storms Hit 311 — Chicago, 2025

**DS-620 Data Visualization · Final Project** · Abdulaziz Al-Badawi · Student ID G250001291 · CRN 11656 ·
Master of Science in Data Science

**GitHub repository:** https://github.com/B0Tech/DS620_Project

A storytelling dashboard, built as a Jupyter notebook with Plotly, that shows how Chicago's three 2025 storms strained
its 311 service-request system: **when** demand spiked, **where** it landed, and **how fast** the city recovered.

- **Audience:** Chicago's Office of Emergency Management & Communications (OEMC), the Department of Water Management
  and the Department of Streets & Sanitation.
- **Decision:** where to stage crews and invest in flood protection before the 2026 storm season.

## Key findings

| | |
|---|---|
| **3.0×** | a normal day's demand on 16 May 2025: 6,347 requests, the busiest day of the year (windstorm) |
| **81×** | the usual number of tree emergencies, filed that one day (2,739) |
| **88%** | of August's 9,684 flood complaints came from 10 of the 50 wards; wards 8, 13–18 and 23 were top-10 in both the July and August floods |
| **42 days** | to clear the tree backlog after it peaked at 6,220 open requests; tree emergencies waited about 3× longer |

## What's included

**Two notebooks, numbered in the order they run:**
1. **`notebook/1_data_preparation_and_analysis.ipynb`** prepares the 311 data and produces the results in `data/clean/`.
2. **`dashboard/2_storytelling_dashboard.ipynb`** reads those results and tells the story with interactive charts.
   This is the dashboard.

| Path | What it is |
|---|---|
| `dashboard/2_storytelling_dashboard.ipynb` | **The dashboard.** All the chart code, the overview, the story chapters, an Explore view, and the cell that exports the PNG figures. Saved with every output. |
| `notebook/1_data_preparation_and_analysis.ipynb` | **The analysis notebook.** Download, validation, cleaning and analysis of the 311 data. Saved with every output. |
| `data/clean/` | **The results:** cleaned weather requests, daily counts, ward counts per storm, the tree backlog, waiting times, the cleaning log, the data dictionary, ward boundaries, and `metrics.json` (every number quoted in the report) |
| `report/figures/` | PNG images of every dashboard view, used in the report and the presentation |
| `report/DS620_Project_Chicago311_Storms_Report.pdf` / `.docx` | The project report |
| `presentation/DS620_Project_Chicago311_Storms_Presentation.pptx` | The presentation (14 slides, with speaker notes) |
| `requirements.txt` | The Python packages needed to run the notebooks |

## How to run

### 1. Set up (once)

```bash
pip install -r requirements.txt
jupyter lab
```

Requires Python 3.10 or newer. The notebooks also open in Jupyter Notebook or VS Code. GitHub's own notebook preview
does not draw interactive Plotly charts, so download the notebook and open it in one of these instead.

### 2. View the dashboard

Open `dashboard/2_storytelling_dashboard.ipynb`. Every chart is saved in it, so the whole story shows straight away,
with no code to run. The code cells are folded; click the "…" bar to expand one.

- **Storm buttons:** switch the timeline and the map between the three storms.
- **Hover:** shows exact values; drag to zoom and double-click to reset.
- **Explore view (at the end):** pick any weather request type from the menu.
- **Re-running:** *Run → Run All Cells* redraws everything in a few seconds from `data/clean/`. The last code cell
  saves fresh copies of the PNGs in `report/figures/`.

### 3. The analysis notebook

Open `notebook/1_data_preparation_and_analysis.ipynb` to read every step with its saved output.

- *Run → Run All Cells* repeats the analysis from the source. It needs an internet connection and takes a few
  minutes, because it downloads the 2025 data (about 260 MB) from the Chicago Data Portal and checks each month's
  row count.
- It then rewrites `data/clean/`, so re-run the dashboard notebook afterwards.

## Data source, licence and scope

- **Dataset:** City of Chicago (2025). *311 Service Requests* [Data set]. Chicago Data Portal, dataset `v6vf-nfxy`.
  https://data.cityofchicago.org/Service-Requests/311-Service-Requests/v6vf-nfxy
  - Licence: City of Chicago Data Portal Terms of Use. The data are attributed to the City of Chicago.
- **Ward boundaries:** City of Chicago, *Boundaries – Wards (2023–)*, dataset `p293-wvbd`.
- **Scope:** requests created 1 January – 31 December 2025, retrieved on 25 November 2026.
- **Cleaning** (counts in `data/clean/cleaning_log.csv`):
  - 1,269,293 rows downloaded.
  - 1,196,237 after removing linked duplicates.
  - 768,076 after removing three request types that are not field work (Aircraft Noise, the discontinued Tree Trim
    programme, and Finance parking reviews).
- **Privacy:** the views aggregate requests to ward level and display no addresses.

## Contribution statement

This project was completed individually by **Abdulaziz Al-Badawi (Student ID G250001291)**: problem selection, data
preparation, analysis, visualisation, the dashboard, the report, the presentation and the review.
