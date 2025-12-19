# **Gold Layer PySpark Aggregations Overview**



This PySpark notebook represents the Gold layer of the project and it is the final, business-ready layer, where cleaned Silver data is aggregated and transformed into meaningful insights that can be directly used for reporting, dashboards, and decision-making.



The main objective of this notebook is to:



* Read curated datasets from the Silver layer
* Perform aggregations, joins, and calculations
* Create analysis-ready outputs focused on countries, sports, events, and coaches
* Store the final results in the Gold layer



### **Step-by-Step Transformation \& Aggregation Overview:**



**1. Environment Setup \& Imports ->** The notebook begins by importing essential PySpark SQL functions such as aggregation, grouping, and column manipulation utilities. These functions are required to perform calculations like counts and group-based summaries.



Storage paths for the Silver and Gold layers are defined to ensure clear separation between transformed data and final analytical outputs.



**2. Loading Silver Layer Tables ->** The following refined datasets are read from the Silver layer:



* **Athletes –** Cleaned athlete-level data
* **Coaches –** Structured coach information
* **Events –** Event and sport details
* **NOCs –** Country and committee information



**3. Country-wise Athlete Gender Distribution ->** This aggregation calculates how many male and female athletes each country has, along with the total number of athletes representing that country.



Steps:



* Grouped athlete data by country
* Counted male and female athletes using conditional logic
* Calculated total distinct athletes per country



**4. Events vs Sports Distribution ->** This aggregation shows how many unique sports are included under each event.



Steps: 



* Grouped event data by event name
* Counted distinct sports for each event
* Created a summary showing event-level sport diversity



**5. Country-wise Athlete \& Coach Count ->** This aggregation provides a combined view of how many athletes and coaches each country has.



Steps:



* Joined athletes and coaches data using country
* Grouped the combined data by country
* Counted distinct athletes and coaches per country



### **Final Outcome:**



By the end of this notebook, multiple Gold-level analytical tables are created, such as:



* Country-wise athlete counts
* Event-to-sport mappings
* Country-wise coach and athletes counts
