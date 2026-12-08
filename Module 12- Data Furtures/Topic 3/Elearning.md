# Evaluating the environmental impact of technology solutions

In this lesson, we’ll explore why sustainability isn’t just a buzzword - it’s a core responsibility of modern data engineering.


- Data infrastructure is energy-intensive: Data centres, cloud services, and compute-heavy processes can have high carbon emissions.
- Stakeholder pressure is growing: Customers, regulators, and shareholders increasingly expect evidence of sustainable practices.
- Sustainable solutions are cost-effective: Reducing energy usage can also lower operational costs


<br>

Environmental impact typically arises from:
- Data centres: High electricity consumption and cooling demand
- Cloud infrastructure: Depends on provider energy sourcing and workload distribution
- Storage practices: Insufficient data storage wastes energy and space
- ETL / ELT Pipelines: Poorly optimised jobs can lead to unnecessary compute usage
- Model training (e.g. ML/AI): Engery intensive, especially in large-scale training

<br>

what makes impact evaluation difficult? 
- Measure emissions at the level of code, queries, or pipelines
- Access provider-specific sustainability metrics (e.g. AWS carbon footprint per workload)
- Compare one solution’s footprint to another (e.g. batch vs streaming)

### Practical metrics and indicators 

- Compute time and utilisation: Spark UI, Airflow logs, serverless metrics
- Storage usage over time: CloudWatch, BigQuery table sizes
- Data redundancy and retention
- Manual audits, S3 lifecycle rules
- Carbon intensity (where available): Azure Sustainability Calculator, Google Cloud Carbon Footprint dashboard

<b> Some cloud providers offer region-specific carbon reporting - choosing low-carbon regions or greener defaults makes a measurable difference. </b>

<br>
<img width="1620" height="1186" alt="image" src="https://github.com/user-attachments/assets/0e9a824e-f767-4aa8-bf24-cf4d5d45d052" />

Switch to a columnar storage format (e.g., Parquet): VRS Change to incremental processing:

<br>

- You can start evaluating impact by tracking compute, storage, and data movement patterns.
- Small changes (e.g. compressing data, scheduling smarter jobs) can result in large environmental and cost savings.
- Evaluating environmental impact is the first step toward making sustainability a default part of your engineering mindset

## Designing sustainable and energy-efficient technology systems

