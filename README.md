📌 README.md — Automated GCS → BigQuery Data Pipeline with EDA (Python & GCP)
⭐ Project Overview

This project implements a serverless, cost-efficient data pipeline that automatically ingests CSV files from Google Cloud Storage (GCS), loads them into BigQuery, and performs Exploratory Data Analysis (EDA) using BigQuery SQL.
The pipeline is built using Python only, making it ideal for Data Engineer / Data Platform / Cloud roles.

🧱 Architecture
           ┌────────────────────┐
           │   Source Data      │
           │   (CSV / JSON)     │
           └─────────┬──────────┘
                     │ Upload
                     ▼
           ┌────────────────────┐
           │ Google Cloud       │
           │    Storage (GCS)   │
           └─────────┬──────────┘
                     │ Trigger (File Upload)
                     ▼
           ┌────────────────────┐
           │ Cloud Function     │
           │ (Python ETL)       │
           └─────────┬──────────┘
                     │ Load
                     ▼
           ┌────────────────────┐
           │ BigQuery (Raw)     │
           │ raw_sales          │
           └─────────┬──────────┘
                     │ SQL EDA
                     ▼
           ┌────────────────────┐
           │ BigQuery (View)    │
           │ eda_sales          │
           └────────────────────┘

🛠️ Tech Stack
Component	Technology
Programming Language	Python
Storage	Google Cloud Storage
Ingestion Trigger	Cloud Functions
Data Warehouse	BigQuery
EDA	BigQuery SQL (Views & Tables)
🚀 Features

✔ Automatic ingestion from GCS
✔ Python-based ETL & validation
✔ Raw + EDA data modeling
✔ Serverless & free-tier friendly
✔ Simple & production-aligned design

📂 Project Structure
gcs-to-bigquery-eda/
│
├── cloud_function/
│   ├── main.py
│   └── requirements.txt
│
├── sql/
│   └── eda_queries.sql
│
└── README.md

🔧 Setup & Deployment
1️⃣ Create GCS Bucket
gsutil mb -l asia-south1 gs://gcs-bq-eda-bucket

2️⃣ Create BigQuery Dataset
bq mk --location=asia-south1 sales_dataset

3️⃣ Deploy Cloud Function
cd cloud_function

gcloud functions deploy gcs_to_bigquery \
  --runtime python310 \
  --trigger-resource gcs-bq-eda-bucket \
  --trigger-event google.storage.object.finalize \
  --region asia-south1 \
  --entry-point gcs_to_bigquery

📥 Upload & Trigger
gsutil cp data/sales.csv gs://gcs-bq-eda-bucket/raw/


Once uploaded:

Cloud Function runs automatically

Data is appended into sales_dataset.raw_sales

📊 EDA View (BigQuery)
CREATE OR REPLACE VIEW sales_dataset.eda_sales AS
SELECT
  order_id,
  order_date,
  product,
  price,
  quantity,
  price * quantity AS total_value
FROM sales_dataset.raw_sales;

📈 Sample EDA Queries
Top revenue products
SELECT product, SUM(total_value) AS revenue
FROM sales_dataset.eda_sales
GROUP BY product
ORDER BY revenue DESC;

Dataset statistics
SELECT MIN(price), MAX(price), AVG(price)
FROM sales_dataset.eda_sales;

📌 Key Learnings
Designing serverless ingestion pipelines
Cost-efficient analytics using BigQuery SQL over Python
Schema validation & data quality basics
Event-driven ETL patterns

🎯 Resume Bullet Points
• Built a serverless data ingestion pipeline using Google Cloud Storage, Cloud Functions (Python), and BigQuery
• Automated file-based ingestion with event triggers and schema validation using Pandas
• Designed raw-to-EDA data modeling using BigQuery views, enabling low-cost analytical workflows
• Reduced compute cost by pushing EDA and transformations into BigQuery’s columnar engine

🛠 Future Enhancements
Enhancement	Adds
Airflow DAG	orchestration / scheduling
Looker dashboard	visualization
Great Expectations	data quality validation
Pub/Sub	streaming support

🧠 Author
Ashutosh — Data Engineer / Cloud Engineer
