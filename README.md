<p align="right">
  🇬🇧 <b>English</b> · 🇪🇸 <a href="README.es.md">Español</a>
</p>

# Data Engineering Project: ELT Pipeline and Analytics Modernization

> **Confidentiality notice:** Because of the critical nature of the data processed in this project, no code, original datasets or dashboard deployments are included.

## Introduction and Business Problem

The Ministry's data infrastructure relied entirely on a transactional MySQL database with more than 130 tables. Since that system already handled critical day-to-day operations, using it as an analytical engine for reporting at the same time created an unsustainable load that compromised the performance of the whole operation.

In this context, I was given the responsibility of leading the design and implementation of a new cloud infrastructure. My specific mission was to build an automated solution that enabled auditing and visualizing the information in real time, while strictly guaranteeing the privacy of the Ministry's sensitive data.

To achieve this, I had to tackle three core challenges:

1. **Fragmentation and structural complexity:** Since the more than 130 tables were designed purely to record transactions, the information lived in silos. This made the logic for joining data across them extremely complex.
2. **Security and legal compliance:** There was a strict legal requirement to anonymize and mask the personal data of beneficiaries and employees before any record reached the cloud infrastructure.
3. **Reporting latency:** Metrics and reports, such as attendance control, were consolidated manually and took days to produce.

---

## Solution Architecture

I designed and implemented a Medallion ELT (Extract, Load, Transform) architecture. The flow starts with local processing to guarantee data security, followed by Google Cloud Platform (GCP) for ingestion, storage and analytical modeling.

<p align="center">
  <img src="images/arquitectura_elt_ministerio.png" alt="ELT architecture diagram: MySQL to BigQuery" width="90%">
  <br>
  <em>Architecture diagram: data flow from local extraction to visualization in Data Studio.</em>
</p>

---

## Pipeline Phases

### 1. Local Extraction and Masking (Ingestion & Masking)
* **Environment:** Linux, Python, Pandas, Docker.
* **Process:** I built a daily Python orchestration that runs off-peak. It connects over SSH to the Linux server hosting the MySQL database, starts a Docker container that acts as a staging area, and runs data transformations with Pandas before uploading anything to the cloud.
* **Security:** These transformations apply anonymization algorithms locally to mask sensitive data, ensuring that no confidential information leaves the Ministry's network.

### 2. Data Lake Landing
* **Environment:** Google Cloud Storage (GCS).
* **Process:** At this point the data moves into the Silver layer: structural cleanup, correct column typing and null handling. The processed data is converted to Parquet and then securely loaded into Google Cloud Storage buckets.

### 3. Serverless Ingestion and Transformation (ELT)
* **Environment:** Cloud Run, Eventarc, BigQuery.
* **Ingestion:** Each new Parquet file that lands in GCS triggers an event through Eventarc, which invokes a Cloud Run service that loads the data into BigQuery.
* **Modeling (Transform):** Once in BigQuery, *Scheduled Queries* transform and consolidate the information for analytics. The main technical achievement of this phase was normalizing the original structure of more than 130 transactional tables into *Gold* layer data products ready for consumption.

### 4. Serving and Analytics Layer (Serving & BI)
* **Environment:** Data Studio / Looker.
* **Process:** BigQuery serves clean, structured data directly to the monitoring dashboards.
* **Analytics products built:**
  * **Attendance control dashboard:** audits clock-in records by date range, employee, department and attendance status.
  * **Subsidies, scholarships and programs dashboard:** an interactive tool to analyze the distribution of public spending across the province, segmented by department and municipality.

---

## Results and Business Impact

This architecture represented the complete modernization of the Ministry's data flow. The operational and financial results include:

* **Data consolidation:** Reduced structural complexity, going from **130 fragmented transactional tables to analytical models ready for consumption**.
* **Full automation:** The pipeline runs **100% automated**, from local extraction to dashboard refresh, eliminating days of manual report consolidation.
* **Budget efficiency:** Advanced, scalable analytics were deployed with no impact on the public budget, keeping the monthly cloud infrastructure cost **under USD 10**.
