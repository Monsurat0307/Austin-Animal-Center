# Austin-Animal-Center
# Austin Animal Centers - Data Analysis Project

## Project Overview
This project performs a comprehensive data-based analysis of animal shelter processes using **Power BI**. The primary goal is to identify patterns and trends in animal intakes, adoptions, and outcome processes to improve the strategic and operational effectiveness of the Austin Animal Center.

## Key Objectives
***Efficiency Analysis:** Evaluate mediation efficiency and identify bottlenecks.
* **Risk Identification:** Determine risk factors associated with euthanasia.
* **Trend Analysis:** Investigate length of stay (LOS) and seasonal intake patterns.
* **Strategic Recommendations:** Develop data-driven recommendations to optimize shelter operations.

## Data Pipeline & Methodology
### 1. Data Cleaning (Power Query)
The dataset was cleaned and reduced from 79,672 to 71,961 records to ensure quality and remove duplicates.
*Handled missing values (e.g., categorizing unknown "outcome subtypes").
*Transformed complex datetime fields for time-intelligence analysis.
* Standardized age data into decimal years.

### 2. Data Modeling (Star Schema)
The project utilizes a **Star Schema** for high performance and scalability:
* **Fact Table:** `aac_intakes_outcomes`.
* **Dimension Tables:** `dim_date` (Time) and `dim_animal` (Attributes like breed and species).

### 3. DAX Metrics
Central KPIs were developed using DAX to measure performance:
* **Total Intakes & Adoptions:** Overall volume tracking.
* **Adoption Rate:** Percentage of animals successfully rehomed.
* **Euthanasia Rate:** Monitoring critical outcome risks.
* **Average Length of Stay (LOS):** Average days between intake and outcom.

## Key Findings
***Seasonality:** Significant spikes in intake occur during summer months (May–August), specifically during "Kitten Season".
***Age Impact:** Younger animals have significantly higher adoption rates, while seniors face higher risks and longer stays.
* **Efficiency:** Discrepancies between intake and adoption volumes in certain periods indicate opportunities for improved efficiency.

## Recommendations
* Implement targeted marketing campaigns for senior animals and long-term residents.
*Increase marketing efforts during months with historically low adoption rates.
*Utilize data-based matching strategies (e.g., pairing young animals with popular breeds).
*Early intervention for animals with increasing lengths of stay.

---
**Tools Used:** Power BI, Power Query, DAX
**Author:** Monsurat Olayinka Onashokun 
