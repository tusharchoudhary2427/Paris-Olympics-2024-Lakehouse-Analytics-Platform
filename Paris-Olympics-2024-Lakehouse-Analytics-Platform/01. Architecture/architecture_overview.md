# **Architecture Overview**



This Architecture shows a modern Azure-based Lakehouse architecture designed to efficiently ingest, process, and prepare data for analytics and reporting. The overall design is divided into Bronze, Silver, and Gold layers, ensuring clean data flow, scalability, and high data quality.



The process begins with raw files as the data source, These files are  ingested using Azure Data Factory (ADF). Azure Data Factory is responsible for orchestrating data movement and is integrated with Azure DevOps in Live Mode, enabling version control, collaboration, and CI/CD practices for pipelines.



Once ingested, the data is stored in Azure Data Lake Storage Gen2 (ADLS Gen2) under the Bronze Layer.This layer acts as a raw data storage zone where data is kept in its original format with minimal or no transformation. From the Bronze Layer, the data flows through an ETL (Extract, Transform, Load) process using Apache Spark with PySpark. Spark provides distributed processing capabilities, allowing large datasets to be processed efficiently. In this stage, data cleansing, standardization, schema enforcement, and basic transformations are applied.



The transformed data is then stored in the Silver Layer within ADLS Gen2. The Silver Layer represents cleaned and structured data, making it suitable for analytical processing.additional PySpark transformations refine the data further by performing aggregations, joins, and business-level calculations. These transformations prepare the data for direct consumption by reporting tools or downstream systems.



Finally, the processed and analytics-ready data is stored in the Gold Layer, again within ADLS Gen2. The Gold Layer contains high-quality, curated datasets optimized for reporting, dashboards, and business intelligence use cases.

