# Noodles Crypto Analytics Platform

!\[Dashboard Screenshot](docs/screenshots/executive-dashboard.png)

## Project Overview

Cryptocurrency analytics project built using Python, MySQL, and Power BI to process and analyze large-scale market and social engagement data.

The project covers the full analytics workflow, including data collection, ETL processing, data warehousing, aggregation tables, and interactive reporting dashboards.

It helps track cryptocurrency trends, social engagement, and performance insights through automated reporting and dashboard analysis.

\---

## Key Features

* Automated Python ETL pipeline
* Star schema data warehouse design
* Interactive Power BI dashboards
* Daily scheduled refresh pipeline
* Data quality validation checks
* Time-series trend analysis
* Drill-through analytics
* Cross-filtering and bookmarks
* Pre-aggregated Power BI optimized views
* Dashboard load time < 5 seconds

\---

## Architecture

```text
JSON Files
    ↓
Python ETL Pipeline (pandas, SQLAlchemy)
    ↓
MySQL Data Warehouse (noodles\_dw)
    ↓
Star Schema (Dimensions + Facts)
    ↓
Aggregation Tables \& Views
    ↓
Power BI Dashboards
```

See:
`docs/architecture-diagram.png`

\---

## Technology Stack

|Layer|Technology|
|-|-|
|ETL|Python 3.9, pandas, NumPy|
|Database|MySQL 8.x|
|ORM / Connectivity|SQLAlchemy, PyMySQL|
|Visualization|Power BI Desktop, DAX|
|Notebooks|Jupyter Notebook|
|Version Control|Git \& GitHub|

\---

## Project Structure

```text
noodles-analytics/
│
├── reports/
│   ├── NoodlesCrypto\_ExecutiveDashboard.pbix
│   ├── NoodlesCrypto\_TopPerformers.pbix
│   ├── dax-measures-reference.md
│   ├── powerbi-service-url.txt
│   └── screenshots/
│
├── docs/
│   ├── architecture-diagram.png
│   ├── technical-runbook.md
│   ├── user-guide.md
│   ├── final-checklist.md
│   ├── data-dictionary.xlsx
│   └── demo-presentation.pptx
│
└── README.md
```

\---

## Quick Start

### Prerequisites

* Python 3.9+
* MySQL 8.x
* Power BI Desktop
* Jupyter Notebook

### Installation

```bash
git clone https://github.com/yourusername/noodles-analytics.git

cd noodles-analytics

python -m venv venv

# Windows
venv\\Scripts\\activate

# Mac/Linux
source venv/bin/activate

pip install pandas sqlalchemy pymysql python-dotenv matplotlib seaborn
```

### Database Setup

```sql
CREATE DATABASE noodles\_dw;
```

Run:

* `05\_data\_warehouse\_design.ipynb`
* `06\_powerbi\_prep.ipynb`

to load warehouse tables and Power BI views.

\---

## Power BI Dashboards

### Executive Dashboard

* KPI cards
* Token engagement trends
* Top engagement tokens
* Platform engagement analysis
* Cross-filtering interactions

### Platform Performance Analysis

* Twitter vs Reddit engagement comparison
* Daily engagement trends
* Platform metrics analysis

### Token Drill-through

* Token-specific engagement analysis
* Platform split
* Social interaction metrics

### Executive Storytelling

* Bookmark navigation
* Executive presentation views
* Interactive storytelling dashboard

\---

## Key Insights

* Bitcoin dominance contributes major market engagement share
* Social engagement patterns influence market movement
* Platform engagement varies significantly across tokens
* Pre-aggregated views improved dashboard performance significantly

\---

## Data Quality Validation

Implemented validations include:

* Null checks
* Duplicate detection
* Referential integrity checks
* Schema normalization
* Token symbol standardization
* Error logging and rejects handling

Achieved:

* 99%+ data quality score
* 100% referential integrity

\---

## ETL \& Refresh Process

Daily workflow:

1. Load raw JSON files
2. Execute Python ETL pipeline
3. Populate staging tables
4. Load star schema warehouse
5. Build aggregation views
6. Refresh Power BI datasets

Scheduled refresh configured through:

* Power BI Service
* On-premises Data Gateway

\---

## Documentation

|File|Purpose|
|-|-|
|technical-runbook.md|Technical maintenance guide|
|user-guide.md|Dashboard usage instructions|
|final-checklist.md|Final submission checklist|
|data-dictionary.xlsx|Table and field reference|
|dax-measures-reference.md|Complete DAX documentation|

\---

## Screenshots

Dashboard screenshots available in:

```text
reports/screenshots/
```

\---

## Achievements

* Built end-to-end analytics pipeline
* Processed 1M+ rows of data
* Designed star schema warehouse
* Created optimized aggregation views
* Delivered interactive Power BI dashboards
* Implemented drill-through and bookmarks
* Configured scheduled refresh
* Produced complete technical documentation

\---

## Contact

**Jencyrose Joseph**
email - josephjencyrose29@gmail.com

* GitHub: https://github.com/josephjencyrose29
* LinkedIn: https://www.linkedin.com/in/jencyrose-joseph-70b5b934b/

\---

## License

This project is intended for educational, internship, and portfolio purposes.

