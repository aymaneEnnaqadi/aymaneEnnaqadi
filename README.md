# Hi, I’m Aymane Ennaqadi 👋

Based in Morocco 🇲🇦 · **Seeking a final-year internship (PFE)** in **Java / Spring Boot backend development** or **data engineering on Google Cloud (GCP)**.

*Je recherche un stage de fin d’études (PFE) en développement backend Java / Spring Boot ou en ingénierie des données sur Google Cloud.*

[Email me](mailto:aymaneennaqadi20@gmail.com) · [Browse my repositories](https://github.com/aymaneEnnaqadi?tab=repositories)

## Featured projects

### KtabGo · In progress

I’m currently building **KtabGo**, a mobile app that helps readers in Morocco share books and coordinate deliveries. I’m working on the mobile app in **Flutter** and the backend in **Java with Spring Boot**.

### [PeopleFlow](https://github.com/aymaneEnnaqadi/peopleflow-gcp) · HR data pipeline on Google Cloud

I built a pipeline that moves HR data from Cloud Storage into BigQuery for analysis of payroll, overtime and leave across 12 months. Airflow calls a Python service on Cloud Run, which starts the load and reports how many rows reached BigQuery.

**12,000 rows loaded in one verified run.** The Airflow log records the source file, destination table and row count.

[Architecture and screenshots](https://github.com/aymaneEnnaqadi/peopleflow-gcp#architecture) · [Documentation en français](https://github.com/aymaneEnnaqadi/peopleflow-gcp/blob/main/README.fr.md) · [Airflow task log](https://github.com/aymaneEnnaqadi/peopleflow-gcp/blob/main/docs/images/load-log.jpg)

### [UrgenceNet](https://github.com/aymaneEnnaqadi/urgencenet-spark-pipeline) · Real-time and batch pipeline with Kafka and Spark

A university project, built in a pair: a pipeline for a fictional network of 40 hospitals, using synthetic data. Kafka and Spark Structured Streaming feed a Bronze / Silver / Gold data lake on MinIO, with Delta Lake for the KPIs. GraphFrames and GraphX analyse patient transfers.

**0 events lost or duplicated in a restart test**, checked against 19,744 distinct events in Kafka.

[Results](https://github.com/aymaneEnnaqadi/urgencenet-spark-pipeline#results) · [Documentation en français](https://github.com/aymaneEnnaqadi/urgencenet-spark-pipeline/blob/main/README.fr.md)

### [Ride Analytics](https://github.com/aymaneEnnaqadi/ride-analytics-dbt) · dbt warehouse on PostgreSQL

I built a ride-hailing analytics warehouse with a star schema, driver rating history (SCD Type 2), an incremental fact table and a driver earnings mart.

**27 data tests run on every build.** I injected a ride with an unknown driver, and the tests caught it in both the raw source and the fact table.

[Design decisions](https://github.com/aymaneEnnaqadi/ride-analytics-dbt/blob/main/docs/design_decisions.md) · [Documentation en français](https://github.com/aymaneEnnaqadi/ride-analytics-dbt/blob/main/README.fr.md)

## Tools I use

| Area | Technologies |
| --- | --- |
| Java backend | Java 17, Spring Boot, Spring Data JPA, Spring Cloud Config, Maven |
| Data engineering | Python, SQL, Apache Spark, Kafka, dbt, Delta Lake, Apache Airflow |
| Cloud and databases | BigQuery, Cloud Composer, Cloud Storage, PostgreSQL |
| Deployment | Docker, Cloud Build, Artifact Registry, Cloud Run |
| Web development | React, Laravel, MySQL |
