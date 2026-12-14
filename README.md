# valezasalihu-data-engineering-capstones

# Data Engineering Capstones

Building data pipelines using **PySpark** and the **Medallion Architecture**.

This repository contains my Data Engineering capstone projects, developed as part of my Data Engineering learning journey.

## Projects

### Capstone A — Wavely Podcasts

A podcast analytics pipeline that processes shows, episodes, and listening data.

**Main objectives:**

- Calculate listening hours.
- Analyze episode completion rates.
- Explore listening patterns by country, device, and day.

**Technologies:** Python, PySpark, Parquet.

### Capstone B — Wavely Live

A concert ticket analytics pipeline that processes venue, concert, and ticket sales data.

**Main objectives:**

- Calculate revenue per concert and artist.
- Measure venue sell-through.
- Analyze sales by ticket type.
- Explore ticket purchase timing.
- Compare artist revenue with Deezer fan counts.

**Technologies:** Python, PySpark, SQL, Parquet, Deezer API.

## Architecture

Both projects follow the Medallion Architecture:

| Layer  | Description                               |
| ------ | ----------------------------------------- |
| Bronze | Ingest and store raw data.                |
| Silver | Clean, transform, and validate data.      |
| Gold   | Create analytical datasets for reporting. |

## Data Quality

The pipelines include:

- Data validation.
- Duplicate handling.
- Invalid record quarantine.
- Data quality checks.
- Reconciliation between pipeline layers.

## Technologies Used

- Python
- PySpark
- Pandas
- Parquet
- REST APIs
- Git and GitHub

## Repository Structure

```text
data-engineering-capstones/
│
├── capstone-a-wavely-podcasts/
│
├── capstone-b-wavely-live/
│
└── README.md
```
