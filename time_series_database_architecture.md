# Time-Series Database & Data Storage Architecture

This document outlines the backend data storage architecture for BioSignal, specifically addressing the challenges of storing and querying high-frequency physiological data (ECG).

## 1. The Challenge: High-Frequency Medical Data
A single BioSignal patch generates 250 samples per second. 
- **Per day:** 250 * 60 * 60 * 24 = **21.6 Million data points per patient**.
- Traditional relational databases (like MySQL or PostgreSQL standard tables) cannot efficiently index, compress, or query this volume of time-series data without severe performance degradation.

## 2. The Solution: Time-Series Databases (TSDB)
We will utilize a specialized Time-Series Database, such as **TimescaleDB** (built on PostgreSQL) or **InfluxDB**.
- **Why TSDB?**
  - **High Ingest Rate:** Can handle millions of inserts per second.
  - **Automated Compression:** Compresses older ECG data by up to 90% using delta encoding, saving storage costs.
  - **Fast Queries:** Highly optimized for "range queries" (e.g., "Show me the ECG from 2 AM to 3 AM").

## 3. Data Lifecycle Management (Hot vs. Cold Storage)
To optimize costs and performance, we implement a tiered storage strategy:
- **Hot Storage (Last 7 Days):** Stored in high-performance SSD databases (TimescaleDB). This is the data the mobile app and doctor dashboard access in real-time.
- **Cold Storage (Older than 7 Days):** Compressed and moved to cheaper Object Storage (like Amazon S3 or MinIO) in Parquet format. If a doctor needs to review an old record, the system retrieves it from cold storage.

## 4. Integration with Electronic Health Records (EHR)
- While the TSDB stores the raw waveforms, the summarized metrics (Heart Rate, Alerts) are synced with the hospital's EHR system using the **HL7 FHIR** standard.
- **Data Privacy:** The raw ECG waveforms are stored in the TSDB with strict access controls. Only the FHIR summaries are shared broadly.

## 5. Conclusion
In digital health, data is both an asset and a liability. By using a specialized Time-Series Database with automated compression and tiered storage, BioSignal ensures that the backend can scale to millions of patients while keeping latency low and security high.
