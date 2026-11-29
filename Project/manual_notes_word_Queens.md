Project Planing – Help with Project WriteUp / Gateway Call KSBS 

https://skillsengland.education.gov.uk/apprenticeship-standards/st1386-v1-0
1.	Get comfortable with the AM1 and AM2 assessment criteria.
2.	Practise explaining your technical decisions confidently.


You need to demonstrate:
1.	What the existing process looked like. (Excel to Cloud)
2.	What problem or limitation you were addressing. (Raw Data being onboarded into cloud – would be redundant to keep the old process going? ) 
3.	What you built in GCP. ( Built the reporting for last branch in town which forms par of 3 data poduct use cases ) 
4.	What has improved, and how you measured it. (Upskilling to GCP, part of wider migration plan ) 
5.	What remains outstanding. (Refence table automation, more alerting and data validation – could include comparison of ODP to FDP data and cross referencing here ) 
6.	What the next steps are to achieve full automation. (Reference table, including other metrics that make up the three data product use cases ) 


Metrics/ Measures:
The project seeks to:
•	Reduce reliance on manually maintained Excel reporting processes.
•	Establish a repeatable cloud based reporting solution as part of business migration of GCP.
•	Improve accessibility and consistency of reporting data.
•	Investigate opportunities for automation, particularly around the reference table.
•	Contribute to the wider data use case, which this report supports by approximately 3%.

You can use technical, operational, quality and delivery KPIs, not so much customer satisfaction or cost savings. 




KPI	What you could measure	Evidence
Report migration	Successful recreation of the existing Excel report in GCP	Excel vs cloud report comparison 
Data accuracy	Percentage of matching figures between the original and new report	Reconciliation checks
Data completeness	Percentage of required fields populated	SQL validation
Reporting efficiency	Time taken to produce the report in Excel vs GCP	Timed comparisons
Automation	Number of manual steps removed or automated	Process documentation
Data accessibility	Ability to access the report through the cloud environment	Demonstration and access testing
Reliability	Successful execution of the reporting process	Execution logs
Reference table automation	Whether the reference table can be refreshed without manual intervention	Refresh testing

***Try to use 5/ 6 metrics from above to measure success rate 

Reporting accuracy
Target: 100% agreement on agreed reconciliation checks between the existing Excel report and the GCP report.
Evidence: Compare totals, record counts and key reporting fields.

Reporting efficiency
Target: Demonstrate a measurable reduction in report production time, if the cloud process achieves this.
Evidence: Record the time taken for the existing Excel process and the new GCP process.

Data quality
Target: All agreed mandatory fields pass validation checks.
Evidence: SQL checks for nulls, duplicates and missing records.


Cloud migration
Target: Successfully reproduce the agreed reporting outputs within GCP.
Evidence: Screenshots, queries and output comparisons.

KPI 5
Reference table automation ?  Outstanding dependency
Target: Implement or demonstrate an automated refresh mechanism, or document the outstanding dependency and an agreed implementation plan.
Evidence: Refresh testing, logs, technical documentation and stakeholder agreement.


Reference Table metrics: 
This is how I would approach the reference table:
1.	Establish how the reference table is currently populated.
2.	Identify where the reference data originates.
3.	Identify why it hasn't yet been automated.
4.	Establish whether the automation is within your control or dependent on another team/system.
5.	Agree a proposed solution with your technical stakeholder.
6.	Document the current limitation and the next steps.






Report section	What you should include
Executive summary	Why the migration was undertaken, what was delivered, key results and outstanding work
Introduction	Background to the existing Excel report and why the business wanted a cloud solution
Project scope	Aims, objectives, deliverables, exclusions and KPIs
Project plan	Phases, milestones, resources, risks, dependencies and timeline
Research outcomes	Research into existing processes, GCP capabilities, reporting approaches and automation options
Data product outcomes	The actual report produced in GCP, data transformations, validation and technical functionality
Project outcomes	What was achieved against the objectives and what remains outstanding
Discussion of findings	Comparison between Excel and GCP, benefits, limitations, challenges and lessons learned
Recommendations and conclusions	Next steps, reference table automation, improvements and overall project evaluation
References	GCP documentation, internal documentation, research papers and other sources


Research outcomes are what you discovered.
•	How the original Excel reporting process operates. – runs from receiving this external data from CACI (Maybe could explore the ODP more to find out more facts about it here too? ) 
•	What data sources feed the report. (Again, explore ODP, ask about reference data where did it originally come from and is it a case of checking ODP UK brands to see what’s new / changed?) 
•	What limitations exist in the current reporting approach – only one person knows process, no centralised storage etc.
•	What GCP technologies are suitable for recreating the report. (Bigquery , GKE Kubernetes , Git, Jenkins, airflow, dbt , terraform) 
•	What automation options exist for the reference table. (Will explore with business owner here ) 


Data product outcomes are what you actually produced.
•	A cloud-based report.
•	SQL queries and transformations.
•	Connections to the raw data in GCP.
•	Validation and reconciliation results.
•	A repeatable reporting process.
•	Any remaining manual dependencies.

PLAN

Days 1–2: Establish your baseline
•	Document the existing Excel process.
•	Record how long it takes to produce the report, if possible.
•	Identify the key report outputs and measures.
•	Establish what the new GCP version currently achieves.
•	Identify the reference table dependency.
Days 3–5: Validate your cloud report
•	Compare the Excel and GCP outputs.
•	Check record counts and totals.
•	Test data completeness.
•	Capture screenshots of your queries and report.
•	Record any discrepancies and how you addressed them.
Days 6–8: Address automation
•	Speak to your manager or technical stakeholder about the reference table.
•	Agree what can realistically be automated.
•	Investigate the proposed solution.
•	Document any blockers, dependencies and risks.
•	Try to demonstrate a refresh or automation test if feasible.
Days 9–11: Complete your report
•	Populate all nine required sections.
•	Include your KPIs and evidence.
•	Discuss the benefits and limitations.
•	Include recommendations for future development.
Days 12–14: Gateway preparation
•	Review your project against your apprenticeship requirements.
•	Prepare to explain your technical decisions.
•	Prepare examples of problem-solving.
•	Practise explaining your KPIs and project outcomes.
•	Get feedback from your manager or assessor where possible.





To help with discussion 
1. Efficiency
Has moving from Excel to GCP reduced manual intervention? Is the reporting process more repeatable?
2. Accuracy
Do the figures match the original Excel report? Were any discrepancies discovered during migration? – (Yes issues with ODP data, GCP case sensitive so duplicates caused by this, also late data, incomplete data issues ?) 
3. Accessibility
Has moving the report into the cloud improved how the data can be accessed and used?
4. Scalability
Could the cloud-based approach support additional reporting requirements in the future?
5. Automation limitations
Why is the reference table still a dependency? What would be required to achieve end-to-end automation? You can also discuss the fact that the report contributes only 3% to the wider data use case. Although its direct contribution to the overall use case is approximately 3%, it provides an opportunity to modernise an existing reporting process and establish a cloud-based reporting capability that can support future development


Reflections: 
The project has provided an opportunity to investigate cloud-based reporting, data transformation, validation and the potential for process automation.


8. What I would prepare as gateway evidence
I would create an evidence folder with the following:
•	Original Excel report.
•	Screenshot of the raw data in GCP.
•	Screenshot of your SQL queries or transformations.
•	Screenshot of the cloud-based report.
•	Excel versus GCP reconciliation.
•	Data quality checks.
•	Project plan and timeline.
•	KPI measurement table.
•	Evidence of stakeholder discussions.
•	Reference table automation investigation.
•	Risk and issue log.
•	Final recommendations.



Validation Metrics:
1.	Compare total record counts
2.	Compare key reporting totals
3.	Compare individual reporting categories
4.	Check date ranges and reporting periods
5.	Check for missing or duplicate records
6.	Validate SQL calculations and business rules
7.	Investigate and document discrepancies
8.	A: Your report is one small component of a much larger organisational data use case.

