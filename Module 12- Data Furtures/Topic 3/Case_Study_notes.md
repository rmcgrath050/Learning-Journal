
### Part A – Evaluating Environmental ImpactInstructions: Review GreenStack’s current data platform (see case study).
Identify at least three risks to environmental sustainability.

<br>

Key questions:
• Where might energy usage be unnecessarily high?
• Is storage growing in a sustainable way?
• Are there any redundant or poorly optimised processes?
• Are any compute jobs or resources likely to be wasteful?

<br>
Answers:
<br>
Risks include:
<br>

- Compute and storage use not currently tracked for emissions, compute waste and night batch runs, no autoscaling!?
- Storage is growing rapidly: storage therefore not growing in a sustainable way 
- There’s no agreed approach for data retention or archival: redundant!
- Workloads are not region aware in terms of carbon intensity: energy use may be unnecessarily high!


<br>
### Part B – Applying Sustainable Design Practices
Instructions:
<br>
Based on what you found in Part A, suggest three specific changes to the system’s design or configuration to reduce its environmental impact.
Refer to either the AWS Sustainability Pillar or the Green Software Foundation principles.

<br>
Key questions:
<br>
• Could you switch to serverless compute or scheduled batch jobs?
• Can compression, partitioning or data pruning help?
• Would changing the location or timing of compute reduce emissions?

** Serverless computing is event driven arch, would save energy rather than running EC2 clusters (Virtual machines) 
trade off here is cold start latency - as used infrequently  

https://www.red-gate.com/simple-talk/devops/containers-and-virtualization/kubernetes-vs-serverless-when-to-choose-which/?googsrc=ai-uk

Answers: 
- Grafana and Prometheus are useful monitoring tools, but GreenStack should also capture or estimate actual energy use and emissions
- Compression and data pruning , including cold storage 
- Automated data retention approach which include rules for when data is deleted, archived or reviewed
* Low carbon regions should be selected while considering client data residency, reguratory requirements and performance.
* nightly Spark jobs running on EC2 clusters could also consume unnecessary energy if resources are underused or oversized.
* Data rendition policies 
* Using the grid more effecielty - explore that question more!




Part C – Planning Sustainable Data Management
Instructions:
Create a basic data management plan for GreenStack’s platform, covering:
• Data lifecycle rules (e.g. delete after 90 days?)
• Storage practices (e.g. cold tiering, archival?)
• Data governance (e.g. who owns and reviews what?)
Key questions:
• What can be deleted, archived, or compressed?
• How will you avoid data hoarding or over-retention?

 Data lifecycle rules (e.g. delete after 90 days?)
• Storage practices (e.g. cold tiering, archival?)
• Data governance (e.g. who owns and reviews what?)

1. Data lifecycle rules
* Set automated data retention policies, for example, deleting temporary or unnecessary data after 90 days.
* Regularly review stored data to identify outdated or duplicate information.
* Keep important client data only for as long as required by business and legal requirements.  
2. Storage practices
* Use cold storage for historical data that is rarely accessed.
* Apply data compression to reduce storage space and energy consumption.
* Delete duplicate, redundant and unnecessary data to prevent storage from growing excessively  
3. Data governance
* Assign responsibility to the Data Engineering Lead for managing data storage and creating data retention policies.
* Carry out regular audits to ensure data is not being kept longer than necessary
* Review data management policies regularly to ensure they follow sustainability goals and regulatory requirements
* Assign data owners for owners of data  

## Activity 2: Technology, Responsibility and Society

Think about how GreenStack’s analytics platform can support wider CSR goals.
Identify two to three features or design decisions that could:
• Promote ethical, transparent reporting
• Improve accessibility or digital inclusion
• Help clients meet ESG targets

1. Promote ethical, transparent reporting
* Introduce environmental dashboards showing energy consumption, carbon emissions and resource usage - more awareness = more accountability! 
* Make sure clients can clearly see how their data is being used and how environmental figures are calculated.
* Ensure reporting is accurate, honest and transparent.
* AI basis, automation is verfied and checked for basis! 


2. Improve accessibility or digital inclusion
* Design the platform so it is easy to use for people with different abilities.
* Include accessibility features such as screen-reader compatibility, clear fonts, good colour contrast and keyboard navigation. 

3. Help clients meet ESG targets
* Provide sustainability reports showing clients their carbon footprint, energy usage and storage consumption.
* Help clients identify areas where they can reduce energy usage and improve efficiency  
Part B – Aligning with Sustainability Strategy:
Imagine you work at GreenStack. Propose two to three internal actions the company
could take to embed sustainability into daily practice.
Think beyond the platform itself - consider training, procurement, reporting, or
partnerships.
Key questions:
• What sustainability practices should be built into onboarding or team
processes?
• Should GreenStack have preferred vendors or tools with strong ESG
credentials?
• How could teams measure their own carbon impact?


Practises include:
1. Agreements with partnerships to work together to share principals on creating a sustainable future, including vendors with strong ESG credentials 
2. Understanding via training on how to monitor dashboards and efficient programming for data developers 
* Teams monitor via dashboards and review of guidelines regarding sustainability practices 
* Training and CPD  - always aware of new ideas,
* Procurement policy could be adapted - dealing with vendors who have a sustainable consciousness 
* Visible to employees to 


Case study 
Google 

Strategy/ initiative 
Emissions Dashboards 

Why it Worked:
Aligned with Customer ESG needs

Could this work for GreenStack
Maybe - Needs AI Capability and grid data 


Case study 
Serverless

Strategy/ initiative 
Apache Kafka, Api calls Google Cloud storage etc 

Why it Worked:
Could avoid wasting computing power

Could this work for GreenStack
Maybe - However Greenstack could become totally dependant on AWS services and server less usage costs can become expensive 


1. Optimise data storage: Apply compression, partitioning, and lifecycle policies

Case study 
Cold storage 

Strategy/ initiative 
AWS S3 Glacier Storage 

Why it Worked:
Reduce storage costs , minimise unneeded resource usage and improve the sustainability of its data management 

Could this work for GreenStack
Yes - Greenstack currently has no archival strategy. 

* Need to think of investment , resources training and priositation of heavy tasks - what can be done in short tearm and what in long term 









