# 💳 FinTech Transaction Analytics Pipeline

[![dbt](https://img.shields.io/badge/dbt-Cloud-orange)](https://www.getdbt.com/)
[![Snowflake](https://img.shields.io/badge/Snowflake-Data%20Warehouse-blue)](https://www.snowflake.com/)
[![Azure](https://img.shields.io/badge/Azure-Blob%20Storage-0078D4)](https://azure.microsoft.com/)
[![Power BI](https://img.shields.io/badge/Power%20BI-Dashboards-yellow)](https://powerbi.microsoft.com/)

An end-to-end analytics pipeline for credit card transaction data processing, featuring fraud detection, customer segmentation, and real-time dashboards.

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Dataset](#dataset)
- [Data Models](#data-models)
- [Installation & Setup](#installation--setup)
- [Running the Project](#running-the-project)
- [Dashboards](#dashboards)
- [Key Features](#key-features)
- [Project Structure](#project-structure)
- [Testing](#testing)
- [Performance](#performance)
- [Future Enhancements](#future-enhancements)
- [Contributing](#contributing)
- [License](#license)

---

## 🎯 Project Overview

This project demonstrates a production-grade data pipeline for analyzing credit card transactions, with focus on:

- **Fraud Detection:** Multi-dimensional fraud analysis by category, geography, and time
- **Customer Analytics:** Segmentation into VIP, High, Medium, and Low value tiers
- **Merchant Intelligence:** Performance tracking and risk profiling
- **Geographic Insights:** State and regional transaction patterns
- **Real-time Monitoring:** Executive KPI dashboards

### Business Impact

- ✅ Process **1.3M+ transactions** efficiently
- ✅ Identify **8,500+ fraud cases** with pattern analysis
- ✅ Track **1,000+ customer accounts** with lifetime metrics
- ✅ Monitor **100+ merchants** across multiple categories
- ✅ Analyze transactions across **50 US states**

---

## 🏗️ Architecture

```
┌─────────────────┐
│  Kaggle Dataset │
│   (CSV, 120MB)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Azure Blob     │
│  Storage        │ ◄─── Raw Data Landing Zone
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Snowflake     │
│  (Raw Schema)   │ ◄─── Data Warehouse
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   dbt Cloud     │ ◄─── Transformation Layer
│                 │
│  ┌──────────┐   │
│  │ Staging  │   │      Data Cleaning
│  └────┬─────┘   │
│       │         │
│  ┌────▼────────┐│
│  │Intermediate ││      Business Logic
│  └────┬────────┘│
│       │         │
│  ┌────▼────┐   │
│  │ Marts   │   │      Analytics Layer
│  └────┬────┘   │
│       │         │
│  ┌────▼────────┐│
│  │ Snapshots   ││      Historical Tracking
│  └─────────────┘│
└─────────────────┘
         │
         ▼
┌─────────────────┐
│   Power BI      │ ◄─── Visualization
│   Dashboards    │
└─────────────────┘
```

### Data Flow

1. **Ingestion:** Credit card transactions uploaded to Azure Blob Storage
2. **Loading:** Snowflake loads raw data via external stage
3. **Transformation:** dbt processes data through staging → intermediate → marts layers
4. **Historical Tracking:** SCD Type 2 snapshots preserve account history
5. **Visualization:** Power BI connects to Snowflake marts for dashboards

---

## 🛠️ Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Data Lake** | Azure Blob Storage | Raw data storage |
| **Data Warehouse** | Snowflake | Cloud data warehouse |
| **Transformation** | dbt Cloud | SQL-based transformations |
| **Version Control** | Git/GitHub | Code management |
| **Visualization** | Power BI | Interactive dashboards |
| **Testing** | dbt tests | Data quality validation |
| **Documentation** | dbt docs | Auto-generated lineage |

---

## 📊 Dataset

**Source:** Kaggle - Credit Card Transactions Dataset  
**Records:** 1,296,675 transactions  
**Time Period:** 2019-2020  
**Size:** ~120 MB

### Key Attributes

- **Transaction Details:** Date, time, amount, merchant, category
- **Customer Info:** Demographics, location, job
- **Merchant Data:** Name, category, location
- **Fraud Labels:** Binary classification (legitimate vs fraud)
- **Geographic Data:** State, city, ZIP code, lat/long coordinates

---

## 📐 Data Models

### Staging Layer

**Purpose:** Clean and standardize raw data

- `stg_transactions` - Cleaned transaction records
- `stg_accounts` - Customer account master data

### Intermediate Layer

**Purpose:** Apply business logic and enrichment

- `int_transactions_enriched` - Transactions with derived features
  - Time-based categories (hour, day, weekend)
  - Geographic distance from home
  - Transaction value tiers
- `int_account_aggregates` - Account-level metrics
  - Lifetime spend and transaction counts
  - Fraud rates and behavioral patterns

### Marts Layer

**Purpose:** Analytics-ready models for BI tools

- `fct_transactions` - **Fact table** with all transaction attributes
- `dim_accounts` - **Dimension table** with customer details and segments
- `mart_daily_summary` - Daily KPIs for executive dashboards
- `mart_fraud_analysis` - Multi-dimensional fraud patterns
- `mart_merchant_performance` - Merchant revenue and risk metrics
- `mart_geographic_analysis` - State/city transaction analysis
- `mart_regional_analysis` - US region aggregations

### Snapshots

- `accounts_snapshot` - SCD Type 2 historical account tracking

### Seeds

- `merchant_category_mapping` - Category metadata (13 categories)
- `state_codes` - US state reference data (50 states)

---

## 🚀 Installation & Setup

### Prerequisites

- Snowflake account (free trial available)
- Azure account with Blob Storage
- dbt Cloud account (free developer plan)
- Power BI Desktop (Windows)
- Git installed locally

### Step 1: Clone Repository

```bash
git clone https://github.com/yourusername/fintech-analytics-pipeline.git
cd fintech-analytics-pipeline
```

### Step 2: Azure Blob Storage Setup

1. Create Azure Storage Account
2. Create container: `raw-data`
3. Upload `credit_card_transactions.csv`
4. Generate SAS token with Read/List permissions

### Step 3: Snowflake Configuration

```sql
-- Create database and schemas
CREATE DATABASE FINTECH_PROJECT;
CREATE SCHEMA FINTECH_PROJECT.RAW;
CREATE SCHEMA FINTECH_PROJECT.STAGING;
CREATE SCHEMA FINTECH_PROJECT.INTERMEDIATE;
CREATE SCHEMA FINTECH_PROJECT.MARTS;
CREATE SCHEMA FINTECH_PROJECT.SNAPSHOTS;

-- Create warehouse
CREATE WAREHOUSE FINTECH_WH
  WAREHOUSE_SIZE = 'XSMALL'
  AUTO_SUSPEND = 300
  AUTO_RESUME = TRUE;

-- Create external stage
CREATE STAGE RAW.AZURE_FINTECH_STAGE
  URL='azure://yourstorageaccount.blob.core.windows.net/raw-data'
  CREDENTIALS=(AZURE_SAS_TOKEN='your_sas_token');
```

### Step 4: Load Raw Data

```sql
-- Load transactions
COPY INTO RAW.RAW_TRANSACTIONS
FROM @RAW.AZURE_FINTECH_STAGE/credit_card_transactions.csv
FILE_FORMAT = (TYPE = 'CSV' SKIP_HEADER = 1);
```

### Step 5: Configure dbt

1. Connect dbt Cloud to Snowflake
2. Set up GitHub integration
3. Install packages: `dbt deps`
4. Load seeds: `dbt seed`

---

## ▶️ Running the Project

### Full Build

```bash
# Run everything in correct order
dbt build
```

### Selective Runs

```bash
# Run specific layer
dbt run --select staging
dbt run --select intermediate
dbt run --select marts

# Run with dependencies
dbt run --select +fct_transactions

# Run specific model
dbt run --select mart_daily_summary
```

### Snapshots

```bash
# Create/update snapshots
dbt snapshot
```

### Testing

```bash
# Run all tests
dbt test

# Test specific model
dbt test --select stg_transactions
```

### Documentation

```bash
# Generate documentation
dbt docs generate

# Serve locally
dbt docs serve
```

---

## 📊 Dashboards

### 1. Executive Summary Dashboard

**KPIs:**
- Total Transactions: 1.3M+
- Total Volume: $XXM
- Active Accounts: 1,000+
- Fraud Rate: X.XX%

**Visuals:**
- Daily transaction trend (line chart)
- Daily fraud rate (line chart)
- Top states by spend (bar chart)
- Customer segment distribution (pie chart)

### 2. Fraud Monitoring Dashboard

**Focus:** Real-time fraud detection and patterns

**Visuals:**
- Fraud by merchant category
- Fraud by state/region
- Fraud patterns by time of day
- High-risk categories table

### 3. Merchant Analytics Dashboard

**Focus:** Merchant performance and risk

**Visuals:**
- Top merchants by revenue
- Revenue by category
- Merchant risk vs revenue scatter plot
- Merchant performance table

### 4. Geographic Analysis Dashboard

**Focus:** Geographic transaction patterns

**Visuals:**
- US map - transaction volume by state
- US map - fraud hotspots
- State performance table
- Regional comparison

---

## ✨ Key Features

### Data Quality

- ✅ **40+ automated tests** covering:
  - Primary key uniqueness
  - NOT NULL constraints
  - Referential integrity
  - Business logic validation
  - Data range checks

### Performance Optimization

- ✅ **Incremental models** for large fact tables
- ✅ **Materialized tables** for marts (fast query performance)
- ✅ **Views** for staging (flexible, up-to-date data)
- ✅ **Warehouse auto-suspend** for cost efficiency

### Historical Tracking

- ✅ **SCD Type 2 snapshots** preserve account history
- ✅ Track changes in account status, customer segments, risk profiles

### Customer Segmentation

- **VIP:** Lifetime spend ≥ $10,000
- **High Value:** Lifetime spend ≥ $5,000
- **Medium Value:** Lifetime spend ≥ $1,000
- **Low Value:** Lifetime spend < $1,000

### Risk Profiling

- **High Risk:** Fraud rate ≥ 10%
- **Medium Risk:** Fraud rate 5-10%
- **Low Risk:** Fraud rate < 5%

---

## 📁 Project Structure

```
fintech-analytics-pipeline/
├── dbt_project.yml              # dbt project configuration
├── packages.yml                 # dbt package dependencies
├── README.md                    # This file
│
├── models/
│   ├── staging/
│   │   ├── sources.yml          # Source definitions
│   │   ├── schema.yml           # Model tests and docs
│   │   ├── stg_transactions.sql
│   │   └── stg_accounts.sql
│   │
│   ├── intermediate/
│   │   ├── schema.yml
│   │   ├── int_transactions_enriched.sql
│   │   └── int_account_aggregates.sql
│   │
│   └── marts/
│       ├── schema.yml
│       ├── fct_transactions.sql
│       ├── dim_accounts.sql
│       ├── mart_daily_summary.sql
│       ├── mart_fraud_analysis.sql
│       ├── mart_merchant_performance.sql
│       ├── mart_geographic_analysis.sql
│       └── mart_regional_analysis.sql
│
├── snapshots/
│   └── accounts_snapshot.sql     # SCD Type 2 tracking
│
├── seeds/
│   ├── merchant_category_mapping.csv
│   ├── state_codes.csv
│   └── schema.yml
│
├── macros/
│   ├── generate_schema_name.sql
│   ├── calculate_fraud_score.sql
│   ├── test_transaction_date_range.sql
│   └── get_merchant_categories.sql
│
├── tests/
│   ├── assert_positive_amounts.sql
│   ├── assert_valid_dates.sql
│   └── assert_fraud_rate_reasonable.sql
│
├── analysis/                     # Ad-hoc analysis queries
├── docs/                         # Additional documentation
└── target/                       # Compiled SQL (gitignored)
```

---

## 🧪 Testing

### Test Coverage

- **Schema Tests:** 25+ tests
  - Uniqueness
  - NOT NULL
  - Referential integrity
  - Accepted values
  
- **Custom Tests:** 3 tests
  - Positive amounts validation
  - Date range validation
  - Fraud rate reasonableness

- **Relationship Tests:** 5+ tests
  - Account-Transaction relationships
  - Seed-Mart relationships

### Running Tests

```bash
# All tests
dbt test

# Specific model
dbt test --select stg_transactions

# Store failures for debugging
dbt test --store-failures
```

---

## ⚡ Performance

### Query Performance

- **Fact table queries:** < 2 seconds (1.3M rows)
- **Aggregated marts:** < 1 second
- **Dashboard refresh:** < 5 seconds

### Cost Optimization

- **Auto-suspend:** Warehouse stops after 5 minutes idle
- **X-Small warehouse:** $2/hour (only when running)
- **Estimated monthly cost:** < $50 for development

### Scalability

- ✅ Incremental models handle millions of new records daily
- ✅ Partitioned by date for efficient querying
- ✅ Can scale warehouse size for production workloads

---

## 🔮 Future Enhancements

### Phase 2 (Planned)

- [ ] Real-time streaming ingestion (Azure Event Hubs)
- [ ] Machine learning fraud detection model
- [ ] Airflow orchestration for scheduling
- [ ] dbt Cloud CI/CD pipelines
- [ ] Automated alerting for fraud spikes

### Phase 3 (Ideas)

- [ ] Customer churn prediction
- [ ] Recommendation engine for merchants
- [ ] Natural language querying (GPT integration)
- [ ] Mobile dashboard app

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Standards

- Use dbt style guide
- Add tests for new models
- Update documentation
- Keep commits atomic and descriptive

---

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Christina Peace**
- GitHub: [@yourusername](https://github.com/Chrisstinaa7)
- LinkedIn: [Your LinkedIn](https://linkedin.com/in/christina-peace)
- Email: peacechristina32@gmail.com

---

## 🙏 Acknowledgments

- **Dataset:** [Kaggle Credit Card Transactions Dataset](https://www.kaggle.com/datasets/priyamchoksi/credit-card-transactions-dataset)
- **dbt Community:** For excellent documentation and support
- **Snowflake:** For free trial access
- **Azure:** For cloud storage infrastructure

---

## 📸 Screenshots

### dbt Lineage Graph
![dbt Lineage](docs/images/dbt_lineage.png)

### Executive Dashboard
![Executive Dashboard](docs/images/executive_dashboard.png)

### Fraud Monitoring
![Fraud Dashboard](docs/images/fraud_dashboard.png)

---

## 📚 Additional Resources

- [dbt Documentation](https://docs.getdbt.com/)
- [Snowflake Docs](https://docs.snowflake.com/)
- [Power BI Learning](https://docs.microsoft.com/en-us/power-bi/)
- [Project Blog Post](your-blog-link)

---

**⭐ If you find this project useful, please star the repository!**

---

*Last Updated: December 2025*
