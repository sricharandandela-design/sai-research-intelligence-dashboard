<div align="center">

# 📚 Sai University Research Intelligence Dashboard

### Explore publication records through live filters, charts and insights

![Python](https://img.shields.io/badge/Python-3B82F6?style=for-the-badge&logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white) ![Research](https://img.shields.io/badge/Research-7C3AED?style=for-the-badge) ![Data](https://img.shields.io/badge/Data-14B8A6?style=for-the-badge)

[Overview](#overview) · [Dashboard features](#dashboard-features) · [Run locally](#run-locally) · [Reading the metrics](#reading-the-metrics)

</div>

## Overview

An interactive Streamlit dashboard that retrieves publication records from the Sai University Publications API and helps explore them by school, author, year, indexing status and other fields.

## Dashboard features

- Filter by year, school, SaiU faculty author, document type, indexing status, SJR quartile, publisher and SDG.
- View filter-aware publication totals and KPI cards.
- Explore charts for trends, schools, document types, indexing, quartiles, faculty contribution and SDGs.
- Search and sort publication records, open publication links, and export filtered data to CSV.
- Keep records with missing metadata visible instead of silently dropping them.

## Data source

The dashboard fetches live records from the [Sai Publications API](https://sai-publications-dashboard.vercel.app/api/publications).

<details>
<summary>Run locally</summary>

Install Python 3.10 or newer, then run these commands from the project folder:

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

The dashboard opens in your browser.

</details>

<details>
<summary>Reading the metrics carefully</summary>

- Publication counts reflect API records after filters; titles are not deduplicated.
- Scopus and Web of Science totals use the API's Indexing Status field. One record may appear in both.
- Q1 counts include records explicitly marked Q1 in SJR Quartile.
- Faculty totals use SaiU Authors, not every author listed on a publication.
- SDG totals count publication-goal links; one publication may map to more than one goal.

</details>

## Built with

Python · Streamlit · Sai University Publications API

---

A research data exploration project.
