# AWS ETL Pipeline: S3 → Glue (PySpark) → Redshift

This project demonstrates a simple data pipeline that:
- Loads NYC Taxi data from S3
- Cleans and processes it using PySpark (AWS Glue)
- Writes the output into Amazon Redshift

## 📦 Tech Stack

- AWS S3 (Raw data source)
- AWS Glue (ETL with PySpark)
- Amazon Redshift (Data warehouse target)
- PySpark
- IAM (Security and access control)

---

## 🔧 Setup

### 1. Upload Sample Data to S3

Upload `data_sample/yellow_tripdata_sample.csv` to:

