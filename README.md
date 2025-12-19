# Paris-Olympics-2024-Lakehouse-Analytics-Platform
An end-to-end Azure Data Engineering Lakehouse project built to ingest, transform, and analyze datasets using modern Azure services. The data is stored in Azure Data Lake Storage Gen2 (Bronze layer) and then cleaned, transformed, and structured using PySpark in Azure Databricks (Silver layer). Finally, meaningful aggregations and insights are created in the Gold layer, making the data ready for reporting and analytics.

Key Features

1. Ingests raw Olympics data from GitHub into ADLS Gen2 using Azure Data Factory
2. Uses a clear Bronze → Silver → Gold data lake structure
3. Performs data cleaning, validation, and transformation using PySpark
4. Creates business-level aggregations in the Gold layer
6. Stores transformed and aggregated data in optimized formats
7. Follows industry-standard Lakehouse and CI/CD practices
8. Designed to be simple, readable, and recruiter-friendly

Technologies Used

1. GitHub – Source system for raw datasets
2. Azure Data Factory – Data ingestion and orchestration
3. Azure Data Lake Storage Gen2 – Central data storage
4. Azure Databricks – Distributed data processing
5. PySpark – Data transformation and aggregation logic
6. Azure DevOps – Version control and CI/CD

Secrets like Storage Account Keys, Client IDs, and Tenant IDs must never be pushed to GitHub. That’s why I removed them from my public code. I use environment variables or linked services in Azure to store and access them securely.

If you need to see how I use those credentials, I can show you the code structure with placeholder values, but I cannot share the actual secrets for security reasons.
