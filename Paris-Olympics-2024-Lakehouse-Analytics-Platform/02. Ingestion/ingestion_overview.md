# **Ingestion Overview (Git to Bronze Layer)**



It implements a structured data ingestion pipeline using Azure Data Factory (ADF). The main goal of this pipeline is to automatically ingest raw data files from a GitHub repository and store them safely in the Bronze layer of Azure Data Lake Storage Gen2 for further processing.





#### **Step-by-Step Ingestion Workflow:**





**Step 1: Parameter Configuration using JSON ->** The ingestion starts by reading a JSON parameter file stored in the Bronze container.

This file contains details such as:



* File name



* Target folder



* GitHub relative file URL



This approach allows the pipeline to remain flexible and avoids hardcoding file paths.



**Step 2: Lookup Activity** **->** A Lookup activity reads the JSON configuration file and retrieves a list of files to be processed.

This step acts as a control layer that tells the pipeline which files need to be ingested in the current run.



**Step 3: ForEach Loop for Multiple Files** **->** The pipeline uses a ForEach activity to loop through each file entry returned by the Lookup.

This ensures that multiple CSV files can be ingested in a single pipeline execution without manual effort.



**Step 4: Reading Data from GitHub ->** Inside the ForEach loop, the pipeline connects to GitHub using an HTTP linked service.

The CSV files are fetched dynamically based on the relative URL provided in the parameter file.



**Step 5: Copying Data to Bronze Layer ->** The fetched data is written into Azure Data Lake Storage Gen2 – Bronze container in Parquet format with compression enabled. 

This ensures:



* Efficient storage



* Faster downstream processing



* Preservation of raw data



