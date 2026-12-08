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

Design decisions in data systems have long-term environmental consequences. Inefficient pipelines, excessive storage, and poor scheduling can lead to:
- High energy use and carbon emissions
- Increased cloud costs and infrastructure strain
- Reputational and compliance risks as ESG standards rise



#### Core Principles:

1. Understand your impact: Track carbon and energy usage (e.g., with dashboards or usage estimates)
2. Set sustainability goals: Align workload decisions with ESG or organisational targets
3. Maximise utilisation: Use auto-scaling, serverless, and spot instances to avoid overprovisioning
4. Optimise data storage: Apply compression, partitioning, and lifecycle policies
5. Use energy-efficient regions: Choose cloud regions powered by renewables
6. Optimise over time: Continuously monitor and improve workloads based on usage and emissions
7. Reduce downstream impact: Avoid passing inefficiency to consumers or downstream systems



### Data Eng Scenario 
1. Understand your impact: Review estimated data volumes, storage size, and expected compute cycles. Use Amazon Web Services (AWS) Cost Explorer or Green House Gas (GHG) proxies to estimate emissions
2. Set sustainability goals: Agree upfront that storage will be limited to 90 days and compute tasks should remain under a fixed carbon threshold
3. Maximise utilisation: Use AWS Lambda or Glue with auto-scaling for ingestion and aggregation to avoid running idle VMs.
4. Optimise storage and transfer: Store data in compressed, partitioned Parquet format. Set up Amazon Simple Storage Service (S3) lifecycle rules to move old data to Glacier.
5. Use energy-efficient regions Choose a region with high renewable energy usage (e.g. AWS Ireland) unless latency is critical.
6. Optimise over time: Implement weekly monitoring of compute and storage usage. Set review milestones to improve job logic or eliminate redundancies!!!!!
7. Reduce downstream impact: Avoid generating bloated reports or unnecessary intermediate files. Deliver only what is needed to end users


<br>
<img width="1606" height="1066" alt="image" src="https://github.com/user-attachments/assets/5ed5442f-d2d1-4668-90c3-ae90eb90faba" />
