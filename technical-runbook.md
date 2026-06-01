# Technical Runbook: Noodles Crypto Analytics

## System Overview

Python-based ETL pipeline loading cryptocurrency and social engagement data into MySQL (`noodles_dw`), with Power BI dashboards for executive reporting and analytics.

Power BI connects using:
- MySQL Connector
OR
- ODBC connection

Main workflow:

```text
JSON Files → Python ETL → MySQL Warehouse → Aggregation Views → Power BI Dashboards
```

---

# Daily Operations

## 1. Manual ETL Execution

### Activate Python Environment

```bash
# Windows
venv\Scripts\activate

# Linux / Mac
source venv/bin/activate
```

---

### Run ETL Workflow

Re-run:
- `06_powerbi_prep.ipynb`

from Jupyter Notebook or VS Code.

Main operations performed:
- Data loading
- Validation checks
- Aggregation refresh
- Power BI view generation

---

### Expected Duration

- 5–10 minutes

---

### Success Indicators

- Notebook executes without errors
- Validation cells pass successfully
- Power BI views generated
- CSV exports created
- No errors in logs

---

# 2. Automated Execution

## Linux / Mac (Cron)

Example cron job:

```bash
# Run daily at 6 AM
0 6 * * * cd /path/to/noodles-analytics && jupyter nbconvert --execute 06_powerbi_prep.ipynb
```

---

## Windows Task Scheduler

### Steps

1. Open Task Scheduler
2. Create Basic Task:
   - Name: `Noodles ETL`
3. Trigger:
   - Daily at 6:00 AM
4. Action:
   - Start Program

### Program Path

```text
C:\path\to\venv\Scripts\python.exe
```

### Arguments

Execute:
- `06_powerbi_prep.ipynb`

### Start In

```text
C:\path\to\noodles-analytics\
```

---

# 3. Power BI Refresh

## Manual Refresh

1. Open Power BI Desktop
2. Home → Refresh
3. Wait 30–60 seconds

Expected:
- visuals update successfully
- no refresh errors

---

## Scheduled Refresh (Power BI Service)

Configured:
- Daily at 7:00 AM

Steps to verify:
1. Open Power BI Service
2. Workspace → Dataset
3. Settings → Refresh History

Check:
- successful refresh status
- no gateway failures

---

# 4. Database Configuration

## Database Name

```sql
noodles_dw
```

---

## Main Components

### Fact Tables
- FactSocialEngagement

### Dimension Tables
- DimCurrency
- DimPlatform
- DimDate

### Aggregation Views
- vw_ExecutiveDashboard
- vw_SocialAnalytics
- vw_TimeSeries
- vw_PlatformDaily

---

# 5. Power BI Reports

## Main Reports

- `NoodlesCrypto_ExecutiveDashboard.pbix`
- `NoodlesCrypto_TopPerformers.pbix`

---

## Dashboard Features

- KPI Cards
- Line Charts
- Donut Charts
- Drill-through
- Synced Slicers
- Bookmarks
- Cross-filtering

---

# 6. Validation Checks

Validation checks performed during ETL:

- Null value checks
- Duplicate detection
- Relationship validation
- Data quality verification
- Aggregation validation
- Power BI refresh testing

---

# 7. Troubleshooting

## MySQL Connection Error

Check:
- MySQL service running
- correct username/password
- correct database name
- correct port (3306)

---

## Power BI Refresh Failure

Check:
- gateway online
- dataset credentials valid
- local database accessible
- refresh history logs

---

## Missing Data in Dashboard

Check:
- active slicers
- table relationships
- latest ETL refresh
- aggregation views updated

---

## Slow Dashboard Performance

Solutions:
- reduce visuals on page
- use Import mode
- optimize DAX measures
- refresh aggregation tables

---

# 8. Performance Optimization

Implemented optimizations:

- Aggregation views
- Star schema warehouse
- Optimized DAX calculations
- Import mode in Power BI
- Reduced query complexity

Performance targets:
- Dashboard load time < 5 seconds
- Refresh duration < 10 minutes

---

# 9. Maintenance Tasks

Recommended maintenance:

- Refresh data daily
- Monitor gateway status
- Backup PBIX reports
- Validate ETL outputs
- Review refresh failures
- Check Power BI service status

---

# 10. Backup & Recovery

Recommended backups:

- PBIX files
- MySQL database dump
- notebooks/
- reports/
- docs/

Suggested frequency:
- Weekly backups
- Before major changes

---

# 11. Repository Structure

```text
noodles-analytics/
│
├── notebooks/
├── reports/
├── docs/
├── scripts/
├── data/
└── README.md
```

---

# 12. Support Information

Project Owner:
- Jencyrose Joseph

Primary Technologies:
- Python
- MySQL
- Power BI
- SQLAlchemy
- pandas

Environment:
- Local Development Setup
- Power BI Service
- On-Premises Gateway