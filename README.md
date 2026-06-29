# HealthCare-Analysis-POWER-BI
Healthcare Operations & Patient Analysis Dashboard – Case Study

**PROJECT OBJECTIVE:** The primary objective of this project is to design and deliver an interactive operational dashboard in Power BI to monitor patient demographics, clinical outcomes, and hospital financial performance. The dashboard focuses on identifying patient volume trends, the prevalence of medical conditions, and billing dynamics across a network of major healthcare providers.

**FILES:** HealthCare Dashboard.pbix

**TOOLS USED:**
- Power BI
- Power Query
- DAX
- Microsoft Excel

**Data Overview:** The dataset comprises comprehensive clinical and administrative records, including:
		- Patient Demographics: Patient ID, Age, Gender, and Blood Type.
		- Clinical Details: Medical Conditions (e.g., Hypertension, Cancer, Diabetes, Asthma), Medications prescribed, and Test Results (Normal, Abnormal, Inconclusive).
		- Operational Metrics: Admission Type (Elective, Emergency, Urgent), Hospital location, and Room Number.
		- Financial & Timeline Data: Billing Amount, Date of Admission, and Discharge Date.


**Key KPIs and Why They Matter:**

•	Total Billing Amount (Formula: SUM(Data[Billing Amount])): Measures the total revenue generated from patient services, allowing stakeholders to track financial growth and evaluate the economic impact of different medical conditions.
•	Average Patient Age (Formula: AVERAGE(Data[Age])): Provides a demographic baseline, helping administrators tailor care protocols and facilities to the dominant age groups served.
•	Average Length of Stay (Formula: AVERAGE(Stay Duration = DATEDIFF(Data[Date of Admission], Data[Discharge Date], DAY))): Tracks the average duration of hospitalization. This is a critical indicator of hospital efficiency and bed turnover rates.
•	Emergency Admission Rate (Formula: DIVIDE(CALCULATE(COUNT(Data[Patient ID]), Data[Admission Type] = "Emergency"), COUNT(Data[Patient ID]))): Measures the proportion of high-acuity cases, assisting in resource and staffing allocation for emergency departments.

**Other DAX Formulae Used:**

•	Stay Duration = DATEDIFF(Data[Date of Admission], Data[Discharge Date], DAY)


**Key Insights from the Dashboard:**

a. Medical Condition Distribution: The dashboard identifies Hypertension, Cancer, and Diabetes as high-prevalence conditions across the facility network. For instance, Houston Methodist Hospital manages significant volumes of Hypertension cases.
b. Hospital Financial Performance: Analysis of Billing Amount by hospital shows that major centers like UCLA and Johns Hopkins handle high-value billing profiles often exceeding $40,000 per patient stay.
c. Admission Acuity: A significant portion of admissions are classified as "Emergency" or "Urgent", particularly in clinical segments related to Cancer and Obesity, requiring prioritize-based clinical intervention.
d. Doctor Performance Tracking: By applying the Top 5 Doctors measure, administrators can see which doctors (such as Dr. Jessica Garcia or Dr. Aaron Morris) are managing the highest clinical load or generating the most revenue.


**Conclusion:**
The healthcare operational dashboard provides a consolidated, interactive view of the network's clinical and financial health.
•	It enables healthcare administrators to track performance trends and monitor the financial impact of specific medical conditions.
•	It supports data-driven decision-making regarding staffing and resource allocation by highlighting the ratio of Elective vs. Emergency admissions.
By monitoring patient outcomes alongside billing data, the dashboard assists in identifying potential risk areas and optimizing the efficiency of patient care pathways
