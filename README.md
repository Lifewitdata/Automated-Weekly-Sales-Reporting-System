<div align="center">

# 📊 Automated Weekly Sales Reporting System

**Generate, visualize, and email weekly sales reports — without lifting a finger.**

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-1.5%2B-150458?logo=pandas&logoColor=white)
![Status](https://img.shields.io/badge/Status-Active-success)
![License](https://img.shields.io/badge/License-MIT-yellow)

[Features](#-features) • [Demo](#-demo) • [Installation](#-installation) • [Usage](#-usage) • [Documentation](#-documentation)

</div>

---

## 🎯 Overview

Manual weekly sales reports are slow, repetitive, and error-prone. This system replaces that entire workflow with one script that:

- 📈 Pulls raw sales data and calculates **15+ KPIs**
- 📊 Builds **6 professional visualizations**
- 📧 Emails a polished, mobile-friendly HTML report to stakeholders
- ⏰ Runs itself on a schedule — every Monday at 9 AM, or whenever you choose

> **Impact:** Cuts manual reporting time by **~85%**, saving an estimated **12–16 hours/month**.

---

## ✨ Features

| Category | What it does |
|---|---|
| 🤖 **Automation** | Runs on a configurable schedule via the `schedule` library — zero manual steps from data pull to inbox |
| 📊 **Analytics** | 15+ KPIs across revenue, transactions, and trends, broken down by product, region, and rep |
| 📧 **Reporting** | Responsive HTML emails with embedded charts, sent to a configurable recipient list |
| 🛡️ **Reliability** | Try/catch error handling, detailed logs, and automatic failure alerts to the admin |

---

## 🎥 Demo

<details>
<summary><b>📸 Click to view sample output</b></summary>

**Dashboard layout:**

```
┌─────────────────────────────────────────────────────┐
│  Daily Revenue Trend   │   Revenue by Product        │
│ ───────────────────────┼──────────────────────────── │
│  Revenue by Region     │   Top 5 Sales Reps          │
│ ───────────────────────┼──────────────────────────── │
│  Day-of-Week Analysis  │   Transaction Distribution  │
└─────────────────────────────────────────────────────┘
```

**Email report preview:**

```
┌───────────────────────────────────────┐
│     📊 Weekly Sales Report            │
│  June 24, 2024 – June 30, 2024        │
├───────────────────────────────────────┤
│  Total Revenue:    $125,430.50  ▲5.2% │
│  Transactions:      284         ▲3.8% │
│  Avg Order Value:  $441.65            │
│  Top Product:      Laptop ($32,450)   │
└───────────────────────────────────────┘
```

</details>

---

## 🚀 Installation

**Prerequisites:** Python 3.8+, pip, and a Gmail (or other SMTP) account.

```bash
# Clone the repository
git clone https://github.com/yourusername/automated-sales-reporting.git
cd automated-sales-reporting

# Create a virtual environment (recommended)
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

**Dependencies** (`requirements.txt`):

```
pandas>=1.5.0
numpy>=1.23.0
matplotlib>=3.6.0
seaborn>=0.12.0
schedule>=1.1.0
```

---

## ⚙️ Configuration

Create `config/report_config.json`:

```json
{
  "email": {
    "smtp_server": "smtp.gmail.com",
    "smtp_port": 587,
    "sender_email": "your_email@gmail.com",
    "recipients": ["manager@company.com", "team@company.com"]
  },
  "schedule": {
    "day_of_week": "monday",
    "time": "09:00",
    "timezone": "UTC"
  }
}
```

**Gmail users:** enable 2-Factor Authentication, then generate an [App-Specific Password](https://myaccount.google.com/apppasswords) — use that instead of your regular password.

> ⚠️ **Security note:** Never commit credentials to version control. Use environment variables in production.

---

## 💻 Usage

**In a Jupyter notebook:**

```python
from automated_reporting import AutomatedReportingSystem

system = AutomatedReportingSystem()

system.test_run()                                          # quick sanity check
report = system.generate_report(weeks_ago=0, send_email=False)  # generate without sending
system.run()                                                # start the scheduler (runs indefinitely)
```

**As a standalone script** (`run_report.py`):

```python
from automated_reporting import AutomatedReportingSystem

if __name__ == "__main__":
    system = AutomatedReportingSystem()
    system.generate_report(weeks_ago=1, send_email=True)
```

```bash
python run_report.py
```

**Scheduling with cron** (Linux/Mac):

```bash
crontab -e
# Runs every Monday at 9 AM
0 9 * * 1 /path/to/venv/bin/python /path/to/run_report.py
```

**Scheduling on Windows:** Task Scheduler → Create Basic Task → Trigger: Weekly, Monday, 9:00 AM → Action: run `python.exe run_report.py`.

---

## 📁 Project Structure

```
automated-sales-reporting/
├── automated_reporting.ipynb     # Main notebook
├── requirements.txt
├── README.md
├── config/
│   └── report_config.json
├── sales_data/
│   └── sales_database.csv
├── reports/                      # Auto-generated
│   ├── weekly_report_2024-06-24.html
│   └── weekly_report_2024-06-24.png
├── logs/                         # Auto-generated
│   ├── report_automation_20240624.log
│   └── performance_metrics.json
└── docs/
    └── PROJECT_DOCUMENTATION.txt
```

---

## 📊 Data Schema

The system expects a CSV with the following columns:

| Column | Type | Description |
|---|---|---|
| `Date` | datetime | Transaction date |
| `Product` | string | Product name |
| `Region` | string | Sales region |
| `Sales_Rep` | string | Sales representative name |
| `Quantity` | integer | Units sold |
| `Unit_Price` | float | Price per unit |
| `Discount` | float | Discount percentage (0–1) |

---

## 📈 Metrics Tracked

**Revenue:** Total Revenue · Gross Amount · Net Amount (post-discount) · Total Discounts Given · WoW Revenue Change (%)

**Transactions:** Total Transactions · Average Transaction Value · Total Units Sold · WoW Transaction Change (%)

**Performance:** Top Product / Region / Rep by Revenue · Daily Revenue Trends · Revenue Distribution by Day of Week

---

## 🎨 Customization

**Change the schedule** — edit `config/report_config.json`:

```json
{
  "schedule": { "day_of_week": "friday", "time": "17:00", "timezone": "UTC" }
}
```

**Add a custom KPI** — extend `calculate_weekly_metrics()`:

```python
def calculate_weekly_metrics(weekly_data, previous_week_data=None):
    metrics = {}
    metrics['custom_kpi'] = weekly_data['Column'].custom_calculation()
    return metrics
```

**Restyle the email** — edit `generate_html_report()` to adjust colors, layout, or sections.

---

## 🔍 Troubleshooting

| Issue | Fix |
|---|---|
| `SMTPAuthenticationError` | Use a Gmail app-specific password; verify SMTP settings; confirm port 587 isn't blocked by a firewall |
| `ModuleNotFoundError: No module named 'schedule'` | `pip install schedule` |
| `UnicodeEncodeError` (Windows) | Ensure all file operations use `encoding='utf-8'` |
| `Weekly data is empty` | Check the date range covered in `sales_database.csv` |

**Verbose logging:**

```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

---

## 📚 Key Functions

| Function | Purpose |
|---|---|
| `load_sales_data(file_path)` | Loads CSV data with date parsing |
| `get_weekly_data(df, weeks_ago=0)` | Extracts a specific week's records |
| `calculate_weekly_metrics(weekly_data, previous_week_data)` | Computes KPIs and WoW comparisons |
| `create_weekly_visualizations(weekly_data, start_date, end_date)` | Generates and saves the 6 charts |
| `generate_html_report(metrics, weekly_data, start_date, end_date)` | Builds the HTML email body |
| `send_email_report(html_content, chart_filename, config, start_date, end_date)` | Sends the report via SMTP |

---

## 🚦 Testing

```python
# Data loading
df = load_sales_data()
assert df is not None and len(df) > 0

# Metric calculation
weekly_data, _, _ = get_weekly_data(df, weeks_ago=0)
metrics = calculate_weekly_metrics(weekly_data)
assert metrics['total_revenue'] > 0

# End-to-end
system.test_run()
```

---

## 🛣️ Roadmap

- [x] Scheduled automation with `schedule`
- [x] Email delivery with embedded charts
- [x] 6 core visualizations
- [x] Error handling & logging
- [ ] Database connectivity (PostgreSQL/MySQL)
- [ ] Slack / Teams integration
- [ ] Real-time dashboard (Streamlit)
- [ ] Forecasting & predictive analytics
- [ ] Web UI for configuration
- [ ] Cloud deployment (AWS Lambda)

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/AmazingFeature`
3. Commit your changes: `git commit -m 'Add AmazingFeature'`
4. Push the branch: `git push origin feature/AmazingFeature`
5. Open a Pull Request

---

## 📄 License

Licensed under the [MIT License](LICENSE).

---

<div align="center">

**⭐ If this saved you reporting time, consider starring the repo!**

Built with Python 🐍 and a lot of love for not doing manual reports.

</div>
