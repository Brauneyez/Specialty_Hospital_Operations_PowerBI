# SPECIALTY HOSPITAL OPERATIONS - POWER BI DASHBOARD
Power BI analysis of doctor-patient dynamics and operational details.



**Specialty Hospital** is a specialist hospital covering six major medical specialties (including Cardiology, Neurology, Dermatology, Orthopaedics, Ophthalmology and Paediatrics) and have carried out several medical procedures over the years across two main locations.

I worked on a 3-year dataset including the doctor-patient dynamics and operational details to uncover insights into improving efficiencies and better decision-making.


<img width="402" height="62" alt="image" src="https://github.com/user-attachments/assets/e09a34d4-1b94-4eed-b54f-0a2411a74564" />



**Loading and Transforming into a Star Schema Model (Power Query).**

-	Imported the CSV into Power BI.
-	Investigated data quality and addressed based on consultation with relevant stakeholder or agreed estimated mean values.
-	I identified and corrected inconsistencies to the appropriate data format.
-	Filtered and replaced missing/null values while removing duplicates within the data set.


**Creating Dimension Tables from columns in the main dataset**

I created main (Fact) data table and the other lookup (Dimension) tables which were connect to the data model.

-	Dim_Doctors: DoctorID, Doctors_FirstName, Doctors_LastName, Doctor_Gender, Specialty, Doctor_DateOfBirth, etc. Removed duplicates based on DoctorID.

-	Dim_Patients: PatientID and patient-related demographic columns. Removed duplicates based on PatientID.

-	Dim_Procedures: ProcedureID, ProcedureName, Category, Description. Removed duplicates based on ProcedureID.

-	Dim_Locations: LocationID, Country, City, State, PostalCode. Removed duplicates based on LocationID.

-	Fact_Table: measurable data- RevenueAmount, ExpensesAmount, Date and foreign keys including TransactionID, Date,DoctorID, PatientID, ProcedureID, LocationID.

-	Dim_Date: I used DAX formula - CALENDAR(DATE(2021,01,01), DATE(2023,08,31)) - to generate a calendar table spanning the dates in the dataset.


**Creating the Star Schema Data Model**

Dim_Doctors[DoctorID] → Fact_Table[DoctorID]

Dim_Patients[PatientID] → Fact_Table[PatientID]

Dim_Procedures[ProcedureID] → Fact_Table[ProcedureID]

Dim_Locations[LocationID] → Fact_Table[LocationID]

Dim_Date[Date] → Fact_Table[Date] (marked as a date table)


**Essential DAX Measures**

I created a dedicated "Calculated Measures" to enter DAX formulas for essential metrics:

Total Revenue = SUM(Fact_Table[RevenueAmount])

Total Expenses = SUM(Fact_Table[ExpensesAmount])

Total Profit = [Total Revenue] - [Total Expenses]

Profit Margin = [Total Profit]/[Total Revenue]

Total Procedures Count = DISTINCTCOUNT(Fact_Table[TransactionID])


<img width="1257" height="807" alt="image" src="https://github.com/user-attachments/assets/e0dce387-f740-41a7-a916-b04bbbc02d06" />





**Key Insights.**

•	There is a positive correlation between the transactions’ frequency and revenue generation, and after a steadily increasing revenues trend in the first two years, transactions collapsed by 68% from late 2022 into 2023, a sustained decline which suggests a structural contraction in operational capacity or patient referral pipelines.

•	Revenue generations were especially high in Dermatology, Cardiology and Neurology, driving a combined 68% contributions, but they also consumed most of the hospital resources and expenses.

•	Although Paediatrics and Orthopaedics had low contributions to revenue, they were profitable up to the 31% average margin.

•	Heart Bypass procedure (Cardiology) was the most profitable with 32% margin which is above the average 31%. Skin Biopsy, appendectomy, knee replacement and paediatric vaccination maintained the average 31% while other procedure though still profitable fell below the average to 30% margin.

•	The doctor-to-patient coverage was lower in the top three specialty than in the other three.


**Recommendations.**

•	To improve all-around efficiency, the hospital must optimise the supply chain and operating room scheduling for high-revenue categories to widen the profit margin.

•	The hospital should allocate more resources toward high-volume, high-margin specialties to balance the financial risk of complex surgeries.

•	Reallocate specialists to underperforming locations, where patient demand outpaces hospital capacity, based on doctors’ schedule.

•	The hospital must push more efforts toward patient referral pipelines.

•	The hospital should consider offering more treatment procedures especially in areas not currently covered but viable.
