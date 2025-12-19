# **Silver Layer PySpark Transformation Overview**



The notebook focuses on building the Silver layer, where raw Bronze data is cleaned, standardized, and structured into analytics-ready datasets. The main goal of this notebook is to:



* Read raw data from the Bronze layer (ADLS Gen2)
* Apply necessary data cleaning and transformation steps
* Store the refined data into the Silver layer in Delta format



### **Step-by-Step Transformation Workflow:**



**1. Storage Configuration \& Setup ->** The notebook begins by configuring secure access to Azure Data Lake Storage Gen2 using OAuth-based authentication. This allows PySpark to read and write data directly from ADLS. 



Required PySpark functions and data types are then imported to support transformations such as column operations, filtering, and string manipulation.



**2. Bronze Layer Data Exploration ->** The Bronze container is listed to confirm the availability of raw datasets. The following datasets are then loaded into Spark DataFrames:



* NOCs (National Olympic Committees) – CSV format
* Athletes – Parquet format
* Coaches – Parquet format
* Events – Parquet format



Each dataset is displayed after loading to visually validate schema and data content.



**3. NOCs Data Cleaning \& Standardization ->** Key transformations applied to the NOCs dataset include:



* Removing unnecessary or duplicate columns
* Renaming columns for clarity and consistency
* Cleaning the tag column by extracting meaningful values



These steps ensure country-related data is standardized and easy to join with other datasets later. The cleaned NOCs data is then written to the Silver layer in Delta format.



**4. Athletes Data Transformation ->** The athletes dataset undergoes the most extensive transformation:



* Sorting athletes by height (descending) and weight (ascending)
* Filtering out invalid or zero values
* Converting the occupation field into an array for better structure
* Dropping unused columns to reduce noise
* Renaming columns to improve readability and consistency (e.g., nationality and sport-related fields)



The transformed athletes data is then saved to the Silver layer in Delta format.



**5. Coaches Data Processing ->** For the coaches dataset:



* The raw data is validated and reviewed
* Minimal transformations are applied, as the dataset is already well-structured



The dataset is then written directly to the Silver layer as a Delta table, ensuring consistency with other Silver datasets.



**6. Events Data Processing ->** The events dataset is:



* Loaded from the Bronze layer
* Reviewed for structure and completeness
* Stored directly into the Silver layer in Delta format



This keeps event-related information clean and ready for aggregation and reporting in later stages.



### **Final Outcome:**



By the end of this notebook, the following Silver layer datasets are created:



* Cleaned and standardized NOCs data
* Curated Athletes dataset with meaningful attributes
* Structured Coaches dataset
* Refined Events dataset



These Silver datasets serve as a reliable foundation for the Gold layer, where business-level aggregations, analytics, and reporting views can be built.

