# **Azure Data Lake Storage (ADLS) Overview**



It is designed using a clean and industry-standard Medallion Architecture, which clearly separates data based on its processing stage. The structure demonstrates a strong understanding of scalable data lake design and best practices.



Container Breakdown:



**bronze –** Stores raw data exactly as received from source systems. This layer ensures data traceability and acts as a reliable backup of original datasets.



**silver –** Contains cleaned, validated, and transformed data. Data here is structured and ready for analytics or further business processing.



**gold –** Holds curated, business-ready datasets optimized for reporting, dashboards, and downstream consumption by tools like Synapse or BI platforms.



**$logs –** System-generated container used by Azure for logging and monitoring storage operations.

