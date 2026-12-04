<h1 align="center">EL HAFDAOUI Khaoula – Portfolio</h1>
<p align="center">
  <img src="img/nny.png" alt="Khaoula El Hafdaoui" width="200" style="border-radius:50%;">
</p>

# Welcome to my portfolio.

I'm Khaoula El Hafdaoui, Junior Data Engineer & PhD researcher in AI and multi-sensor fusion

I like the moment when messy data becomes something people can trust and use. I design pipelines that move data from its source to clean, well-organized platforms, ready for analysis, dashboards and AI.
I've worked on Big Data and digitalization projects in industrial companies, and I'm now a PhD researcher in Artificial Intelligence. This mix helps me build data solutions that are both practical and forward-looking.

# What I do

- Build ETL/ELT pipelines that ingest, transform and integrate data from source to reporting
- Orchestrate data flows with Azure Data Factory and Apache NiFi
- Design Lakehouse platforms on Databricks with the Medallion architecture (Bronze, Silver, Gold)
- Set up data governance and access control with Unity Catalog, Key Vault and RBAC
- Process large volumes of data with Spark, PySpark and the Hadoop ecosystem
- Provision cloud environments as code with Terraform
- Turn clean data into Power BI dashboards and machine learning models that support decisions

# Key experience

## Forvia – Digitalization Engineering 
- Improved operational digital performance rate through monitoring and adoption of digital tools
- Deployed a digital MES tool and trained operational teams on its adoption across production lines
- Collected, cleaned, and integrated production data from ERP, MES, Excel files, and databases
<img src="img/digitalization.png" alt="Digitalization of industrial production: data integration, MES deployment and digital performance" width="100%">

## OCP Group / Teal Technology – Big Data Intern
I designed a Big Data platform for industrial data with two pipelines. The structured pipeline collects sensor data from an OPC UA server with Apache NiFi, stores it in HDFS on Cloudera, processes it with Hue and visualizes it in Power BI. The unstructured pipeline ingests camera images, prepares them with PySpark and classifies them with a CNN model that detects fire with 97% accuracy, with predictions shown in a Streamlit app.
<video src="img/pfe-bigdata-demo.mp4" controls muted autoplay loop playsinline width="100%"></video>
Stack: OPC UA · Apache NiFi · Cloudera Hadoop (HDFS) · Kafka · Hue · PySpark · CNN · Power BI · Streamlit

## Al Akhawayn University – Software Development Intern
I developed an online quiz platform in Python with Django. Administrators manage students, courses and questions, while students log in, take exams and see their marks right away.
<video src="img/online-quiz-demo (1).mp4" controls muted autoplay loop playsinline width="100%"></video>
Stack: Python · Django · HTML/CSS · UML (use case and sequence diagrams) · MySQL

## JESA SA – SAP Intern
I worked on the purchasing process in SAP MM: creating supplier records as Business Partners, creating purchase requisitions (ME51N) approved through a release strategy, and converting them into purchase orders (ME21N). Sensitive company data is blurred in the demo.
<video src="img/sap-mm-demo.mp4" controls muted autoplay loop playsinline width="100%"></video>
Stack: SAP ERP · SAP MM · SAP Ariba

# Projects

## TechMaterials Sales: sales and cancelled orders report (Power BI)
A two-page report on the 2023 sales of a tech products company. The first page follows 2.4M€ in sales from 500 orders by month and region. The second focuses on the 123 cancelled orders, worth 550K€, and shows that the East region has the highest cancellation rate (28.8%).
<video src="img/techmaterials-sales-demo.mp4" controls muted autoplay loop playsinline width="100%"></video>
Stack: Power BI · DAX

## E-Commerce Store Analytics: sales and profit dashboard (Power BI)
An interactive sales dashboard for an Indian online store, with 438K in sales and 37K in profit. Quarter and state filters show that Q1 is the strongest quarter, clothing makes up 63% of items sold, cash on delivery is the main payment mode, and some months run at a loss.
<video src="img/ecommerce-sales-demo.mp4" controls muted autoplay loop playsinline width="100%"></video>
Stack: Power BI · Power Query · DAX

## IBM HR Attrition: attrition drivers and retention recommendations (Power BI)
An HR dashboard on 1,470 employees and a 16.1% attrition rate. It shows who leaves, when and why, by department, gender, age, education, salary and job level. A second page turns the findings into retention recommendations for HR teams.
<video src="img/hr-attrition-demo.mp4" controls muted autoplay loop playsinline width="100%"></video>
Stack: Power BI · Power Query · DAX

## TikTok Video Engagement: exploratory analysis of engagement and moderation patterns (Python)
An exploratory analysis of 19,382 TikTok videos. It studies the distribution of views, likes, comments, shares and downloads, and compares claim and opinion videos. Claim videos attract most of the views and are more often posted by authors under review or banned.
<video src="img/tiktok-eda-demo.mp4" controls muted autoplay loop playsinline width="100%"></video>
Stack: Python · Pandas · Matplotlib · Seaborn

## Waze User Retention: comparison of retained and churned users (Python)
An exploratory analysis of 14,999 Waze users to understand churn. Less than 18% of users churned, and churn is the same on iPhone and Android. It rises with the distance driven per day and falls sharply for users who drive often.
<video src="img/waze-eda-demo.mp4" controls muted autoplay loop playsinline width="100%"></video>
Stack: Python · Pandas · NumPy · Matplotlib · Seaborn

## Tokyo Olympics Data Pipeline on Azure
An end-to-end Azure pipeline on the Tokyo 2021 Olympics dataset. Azure Data Factory copies five datasets (athletes, coaches, entries by gender, medals and teams) into ADLS Gen2. Databricks and PySpark clean and transform the data, Synapse Analytics queries it with SQL, and the results are visualized in dashboards.
<video src="img/tokyo-pipeline-demo.mp4" controls muted autoplay loop playsinline width="100%"></video>
Stack: Azure Data Factory · ADLS Gen2 · Databricks · PySpark · Synapse Analytics · SQL

# Machine Learning & AI Projects

## Heart Disease Classification: comparison of classification models (scikit-learn)
Predicts whether a patient has heart disease from health indicators such as age, chest pain type, blood pressure and cholesterol, by training and comparing several classification models.
<video src="img/heart-disease-demo.mp4" controls muted autoplay loop playsinline width="100%"></video>
Stack: Python · scikit-learn

## Emotion AI – Facial Keypoints: CNN with residual blocks detecting 15 facial key points (TensorFlow / Keras)
A deep learning model with convolutional layers and residual blocks that locates 15 facial key points on 96×96 grayscale images, a building block for emotion detection.
<video src="img/facial-keypoints-demo.mp4" controls muted autoplay loop playsinline width="100%"></video>
Stack: Python · TensorFlow / Keras

## FiltreSnap – Real-time Face Filters
A real-time Snapchat-style filter app. OpenCV detects faces from the webcam with a Haar cascade classifier, then overlays sunglasses, a hat and a mustache, resized and positioned to fit each face. Press 1, 2 or 3 to switch between sunglasses styles.
<video src="img/filtresnap-demo.mp4" controls muted autoplay loop playsinline width="100%"></video>
**Stack:** Python · OpenCV · Haar cascades · NumPy

## Tech stack

- **Languages & Data Analysis:** Python (Pandas, NumPy, PySpark), SQL, Power Query
- **Data Engineering:** ETL/ELT pipelines, data modeling, batch and real-time ingestion, data transformation
- **Big Data & Orchestration:** Apache Spark, Apache Kafka, Apache NiFi, Hadoop (HDFS, Hive), Azure Data Factory
- **Cloud:** Azure (ADLS Gen2, Databricks, Synapse Analytics, Key Vault, RBAC), AWS (S3, Glue, Athena)
- **Visualization & Reporting:** Power BI, Excel, Matplotlib, Streamlit
- **Web Development:** HTML, CSS, PHP (Laravel), Python (Django), WordPress
- **ERP:** SAP MM (purchasing, supplier management), SAP PP (production flows), Odoo

**Also familiar with:** Airflow, Terraform, Docker, CI/CD (GitHub Actions), Unity Catalog, Lakehouse Federation (Snowflake), SAP Ariba

## Thank you for visiting
For business inquiries and collaborations, feel free to contact me:

- **LinkedIn:** [linkedin.com/in/khaoulaelhafdaoui](https://www.linkedin.com/in/khaoulaelhafdaoui/)
- **Email:** [elhafdaouikhaoula7@gmail.com](mailto:elhafdaouikhaoula7@gmail.com)
