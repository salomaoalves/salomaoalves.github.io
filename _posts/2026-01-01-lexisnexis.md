---
layout: post
title: "Work at LexisNexis Risk Solutions"
subtitle: "4+ years building ETL pipelines and real-time data products on HPCC Systems"
date: 2026-01-01
header-style: text   # img/hpcc-architecture.png does not exist in the repo; add the image and switch back to `header-img` if wanted
tags: [DataEngineering, ETL, DataQuality, APIs]
---

> For 4+ years (June 2021 to January 2026) I worked remotely for **LexisNexis Risk Solutions** (Barueri, Brazil), a company whose products in credit risk, fraud prevention and identity verification depend on processing billions of public and proprietary records. I spent 1 year and 10 months as a **Data Engineer I** on a Thor ETL pipeline, then 2 years and 10 months as a **Software Engineer I** on the **Roxie** team, delivering real-time data APIs.

## The platform: HPCC Systems and ECL

LexisNexis built its own big data platform, **HPCC Systems** (High-Performance Computing Cluster), and open-sourced it in 2011. It predates Spark and solves the same problem in its own way. It has two main components:

- **Thor**: the batch engine. It runs massive ETL/Linking jobs (ingestion, cleaning, transformation, entity linking) across a cluster. It plays a role similar to Hadoop/Spark.
- **Roxie**: the real-time query engine. It is designed to serve pre-built, indexed data with sub-second latency to thousands of concurrent requests. It's what customer-facing products query.

Both are programmed in **ECL** (Enterprise Control Language), a **declarative dataflow language**: you describe *what* transformation you want (joins, projections, deduplication, aggregations), and the compiler optimizes and parallelizes it into C++ across the cluster. The mindset is close to SQL or Spark DataFrames, and the platform is built for datasets with billions of rows.

```ecl
// Example: deduplicate people by ID, keeping the most recent record
people_sorted := SORT(people, person_id, -last_seen_date);
latest        := DEDUP(people_sorted, person_id);
OUTPUT(latest);
```

## Phase 1 — Data Engineer I, Thor ETL pipeline (Jun 2021 – Mar 2023)

I worked on an ETL pipeline running on Thor that ingests, cleans and standardizes raw data so it can be used by downstream products.

- **Extended the pipeline**, which processes millions of records, by onboarding ~7 data sources and building ~20 tables and ~10 keys used by Roxie
- **Diagnosed and fixed production data issues** (broken transformations, data-quality problems, failures caused by upstream data changes)
- **Implemented new features with automated tests**, tested at three levels to make sure changes didn't break the data consumed by other teams, and **wrote Python scripts for CI/CD**
- **Co-built a test data tool** that generates realistic test data by anonymizing production data

## Phase 2 — Software Engineer I, real-time data APIs, Roxie team (Apr 2023 – Jan 2026)

On the Roxie team I worked at the point where all the data work becomes a product: the queries customers call in real time.

- **Delivered ~5 real-time Roxie queries end-to-end** for identity verification, fraud and credit risk. Each one combined multiple data sources, entity-linking results and analytics scores into a single API response, from ECL implementation through testing to production
- **Acted as the technical bridge** between the teams involved in integrating a new product: *Data* (the pipelines feeding the indexes), *Linking* (entity resolution, which determines that different records refer to the same person), *Analytics* (models and scores) and *Web/API* (the service layer exposing queries as APIs)
- **Built data quality dashboards**: wrote custom Roxie queries to monitor data quality, identify missing data patterns and support data analysis, and turned the results into dashboards used by other teams
- **Automated HTML email reports** on data quality and analysis, with charts generated in Python
- **Fixed production bugs** across this multi-team chain, which meant tracing a problem through data, linking, query and API layers
- **Wrote tests** for queries and integrations using anonymized/masked data

## What I took from it

- Thinking in **datasets, not rows**: declarative, distributed transformations
- **Data quality** matters most in domains like credit and identity, where a bad record means a wrong decision about a real person
- **Batch vs real-time** trade-offs: what to precompute in Thor, what to serve from Roxie
- **Working across teams**: most production issues lived *between* systems, not inside one

## Stack

HPCC Systems (Thor/Roxie) · ECL · ETL · Data quality · Entity linking · REST APIs · SQL · Python · Git