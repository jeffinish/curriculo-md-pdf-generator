---
title: "Jefferson Barbosa Amorim Silva – Technical Resume"
author: "Jefferson Barbosa Amorim Silva"
date: "01/12/2026"
geometry: margin=1.8cm
fontsize: 11pt
colorlinks: true
header-includes:
  - \usepackage{enumitem}
  - \setlist{itemsep=1pt, topsep=2pt}
---

# **Jefferson Barbosa Amorim Silva**
Data Engineer · Cloud Pipelines | Healthcare and Payments  
Phone : (+55)31 98819-0639  
E-mail: jeffauh@gmail.com  
LinkedIn: [Jefferson Silva](https://www.linkedin.com/in/jefferson-silva-78621197/)  
GitHub: [jeffinish](https://github.com/jeffinish)  
Website: [JS Consultoria](https://d31jocqdxa4h65.cloudfront.net/)  
Betim · Minas Gerais — Brazil

---

## **Professional Summary**
Data engineer building and operating cloud pipelines in supplementary health and payment methods. Experience with AWS and Azure, data lakes, and production datasets for decision-support, regulatory reporting, and production AI models.

Mathematics background applied to turning operational and clinical data into reliable information.

---

## **Key Skills**
- Python (Pandas, PySpark, SQLAlchemy, Streamlit)
- SQL (Oracle, PostgreSQL, MySQL, AWS Athena, Redshift)
- Cloud: AWS (Glue, Lambda, S3, Athena, DynamoDB, Redshift, Aurora, Textract) and Azure (pipelines, data warehouse, data lake)
- Pipelines, dbt, observability, data quality, Docker, versioning, and testing
- Tableau, Power BI, Metabase, Qlik Sense
- scikit-learn for production model operation

---

## **Professional Experience**

### **Data Business Analyst – Customertimes**

*Sep/2026 – Present · Remote*

- Business Analyst allocated to Oscar Health Insurance, on the Network and Filings team.

#### Key achievements:

- Support understanding and data generation for CMS and state-regulator submissions on health insurance plans.

### **Data Scientist – Cemig Saúde**

*Sep/2026 – Present · Belo Horizonte/Minas Gerais*

- Responsible for maintaining data pipelines on Azure and operating production AI models.

#### Key achievements:

- Maintain data load and processing pipelines on Azure for ingestion into the data warehouse and data lake.
- Keep production models running for member risk classification, oncology prediction, and text extraction from exam results, tracking outcomes and proposing structural and algorithmic improvements.

### **Analytics Engineer – Banco Inter**

*Jan/2026 – Sep/2026 · Belo Horizonte/Minas Gerais*

- Worked in payment methods (credit cards), on the Open Finance data pipeline and on analyses and dashboards for operational and strategic decisions.

#### Key achievements:

- Ensured availability of credit card data for the Open Finance platform, adjusting the AWS pipeline (DynamoDB for unstructured data served through an API, and Lambda) and monitoring its observability and performance.
- Processed data with Spark jobs on AWS Glue and with Redshift stored procedures, wrote the results to Redshift and S3, and queried Redshift tables on the order of billions of records.
- Analyzed credit card usage and activation profiles, supporting the area's data scientists.
- Developed analyses and Tableau dashboards to monitor indicators and credit card portfolio behavior.
- Worked with data in an AWS environment, supporting queries, integrations, and information consumption for business areas.
- Produced analytical studies and reports on payment methods, translating area demands into actionable deliverables.

### **Commercial Performance Supervisor – Unimed-BH**

*May/2025 – November/2025 · Belo Horizonte/Minas Gerais*

- Technical leadership and support for the Analysis and Performance team, ensuring generation, consistency, and delivery of strategic information to the cooperative's commercial area.

#### Key achievements:

- Led the team (6 analysts) in producing analyses and studies for prospecting and maintaining the client portfolio, using Python, SQL and Excel as technical tools.
- Developed queries and analytical models integrating different data sources, accelerating commercial decision-making.
- Produced strategic studies for the superintendency, identifying financial patterns, revenue opportunities, and portfolio behaviors.
- Structured advanced analyses using Python connected to multiple sources, improving result accuracy and depth.

### **Clinical Data Engineer – Unimed-BH**

*June/2023 – May/2025 · Belo Horizonte/Minas Gerais*

- Responsible for analytical structures for electronic health records, hospital monitoring, appointment availability, and medical-claims auditing.

#### Key achievements:

- Built a pipeline from raw electronic health record data to an analytical structure, using SQL, Python, and Oracle, with tables optimized for near-real-time dashboard reads.
- Built an analytical structure for a hospital monitoring center, covering clinical, operational, and efficiency indicators.
- Built an analytical structure for appointment availability, used to set strategy for physicians and clients.
- Developed an end-to-end Python ETL to recommend medical claims with potential improper billing, increasing audit precision and outperforming previous, more complex approaches.
- Identified billing gaps by providers, reviewed system parameterizations, and highlighted relevant financial risks.
- Built a pipeline that used AWS Textract to extract data from documents attached to exam orders and flag unwarranted requests.
- Acted as a technical partner to clinical areas, delivering clear, actionable, business-oriented analyses.

### **Data Engineer – Unimed-BH**

*April/2022 – June/2023 · Belo Horizonte/Minas Gerais*

- Technical reference in modernizing indicators, automating pipelines, AI governance, and cost management in AWS.

#### Key achievements:

- Led the migration of critical indicators from Stata to Python running on AWS, orchestrated with Lambda, cutting computation time from 2 weeks to 30 minutes and improving operational reliability.
- Made the migrated indicators available in a data lake with Glue and Athena, partitioned by month to optimize reads.
- Documented and standardized model deployment processes for AI, ensuring traceability and governance.
- Reduced Data Lake costs by decommissioning idle servers, implementing storage policies, and creating preventive monitoring routines.
- Developed monitoring metrics for AI models with automatic alerts, ensuring operational continuity.
- Contributed to the AWS Security and Quality team by reviewing access, adjusting structures, and maintaining environment integrity.
- Mentored internal teams in Python and SQL, strengthening the organization's data culture.

### **Junior Business Intelligence Analyst – Hyperlocal**

*November/2021 – April/2022 · São Paulo/São Paulo*

- Responsible for exploratory analyses, data modeling, automations, and dashboard development.

#### Key achievements:

- Structured ETL processes to transform raw sources into organized datasets, accelerating internal teams' workflows.
- Improved SQL queries for efficient data extraction from the data lake, optimizing performance and execution cost.
- Built dashboards in Tableau and Metabase focused on clarity and visual impact.
- Identified patterns, trends, and anomalies through exploratory analysis, providing valuable inputs for strategic decisions.

---

## **Relevant Projects**

### **Data Lake for Digital Health – FELUMA (Fundação Lucas Machado)**

Data structuring for the creation of a Data Lake focused on FELUMA's digital health initiatives, organizing sources, modeling, and analytical layers for business area consumption and operational monitoring.

**Technologies**: AWS (Aurora Serverless, Lambda, S3, ECS), dbt, Docker, GitHub Actions, Power BI.

### **Data Lakehouse with DataSUS – Personal Project**

Developed a complete data lakehouse using public DataSUS datasets. The pipeline includes automatic FTP ingestion, validation with Soda Core, optimized storage in PostgreSQL, visualization in Metabase, and containerized execution with Docker.

**Technologies**: Python, Soda Core, PostgreSQL, Docker, Metabase.

### **Analysis of Attached Documents in Transcription Requests – Unimed-BH**

Implemented a solution to analyze documents attached to exam orders to identify possible fraud for auditing and clinical safety purposes. The solution evaluated documents attached to transcribed requests using OCR techniques (AWS Textract) to better direct the team in document review.

**Technologies**: Python, AWS Textract, AWS S3, SQL.

### **Medical Claims Audit Project – Unimed-BH**

Developed dashboards and automations for end-to-end monitoring of the hospital claims audit workflow. The project involved data modeling, creation of key indicators, validation routines, and standardization of information, as well as delivering real-time monitoring panels.

**Technologies**: Python (Streamlit), SQL, Data Quality practices.

### **Hospital Monitoring Center – Unimed-BH**

Designed a hospital command center for real-time monitoring of clinical, operational and efficiency indicators. This included KPI definition, thematic categorization, data architecture, executive presentations, and workflow design for rapid decision-making.

**Technologies**: SQL, Python, indicator modeling methodology, data architecture.

### **Commercial Monitoring Center – Unimed-BH**

Built a centralized environment to monitor commercial metrics such as company results, customer usage profiles, and other business indicators. The project included designing analytical views, integrating internal sources, standardizing metrics, and building real-time dashboards for the commercial area.

**Technologies**: SQL, Python, Metabase, commercial analysis techniques.

---

## **Education**

### PhD in Mathematics (On hold)
**Universidade Federal de Minas Gerais (UFMG)**  
*Mar/2020 – Dec/2021*

### Master's in Mathematics
**Universidade Federal de Viçosa (UFV)**  
*Aug/2018 – Feb/2020*  
**Dissertation:** Residue formulas for logarithmic foliations and applications  
**Advisor:** Prof. Dr. Diogo da Silva Machado

### Bachelor's Degree in Mathematics
**Universidade Federal de Ouro Preto (UFOP)**  
*Mar/2014 – Aug/2018*  
**Thesis:** Hybrid PSO algorithm with descent directions for many-objective problems  
**Advisor:** Prof. Dr. Thiago Fontes Santos  
**Co-advisor:** Prof. Dr. Sebastião Martins Xavier  
**Activities and programs:**
- Science Without Borders (CSF) — Western Illinois University (WIU), 2015–2016: undergraduate and graduate coursework and an introductory Real Analysis workshop taught in English.  
- Undergraduate Research (3 years)
- Tutorial Education Program (PET)
- Institutional Teaching Incentive Scholarship Program (PIBID)

---

## **Languages**
- Portuguese – Native
- English – Advanced

---

## **Interests**
Triathlon, road running, health technology, data engineering, automation, dashboards, and sports performance.
