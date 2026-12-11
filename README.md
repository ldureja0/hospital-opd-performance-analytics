Hospital OPD Performance and Patient Experience Analytics
Author: Lakshay Dureja
Programme: MBA Healthcare Management | Chitkara Business School
Project type: Educational healthcare analytics case study
Data status: 100% synthetic — no real patient records
Repository description
A synthetic-data healthcare analytics case study analysing OPD waiting time, patient experience, operational insights and evidence-based management improvement strategies.
Project overview
This project demonstrates how 100 synthetic General Medicine OPD visit records from a hypothetical 300-bed multispecialty hospital in Punjab can be validated, analysed and translated into practical management recommendations.
The project examines registration time, doctor waiting time, total waiting time, consultation time, staff behaviour, cleanliness and patient satisfaction. It includes a data dictionary, data quality checks, exploratory analysis, management insights, strategy prioritisation and a 30–60–90 day implementation roadmap.
Files
OPD_Synthetic_Patient_Records.csv — exactly 100 synthetic visit records in CSV format.
OPD_Performance_Analytics.xlsx — Excel workbook with:
100 Patient Records
Data Dictionary
OPD_Management_Analytics_Report.docx — management report with validation, analysis, charts, insights, strategies, prioritisation and roadmap.
visuals/ — charts used in the report.
Key data rules
Unique synthetic visit IDs (OPD001–OPD100).
Appointment types: Scheduled and Walk-in.
Total_Waiting_Time_Min = Registration_Time_Min + Doctor_Wait_Time_Min.
Ratings use a 1–5 scale.
Feedback mapping: 4–5 = Positive; 3 = Neutral; 1–2 = Negative.
No missing values or duplicate visit IDs.
How to use
Open the CSV in Excel or another spreadsheet application.
Open the workbook and review the Data Dictionary before interpreting the fields.
Read the Word report for the analysis and management recommendations.
For learning, change or extend the synthetic data only if you also rerun the validation and analysis.
Repository structure
hospital-opd-performance-analytics/
├── README.md
├── OPD_Synthetic_Patient_Records.csv
├── OPD_Performance_Analytics.xlsx
├── OPD_Management_Analytics_Report.docx
└── visuals/
    ├── waiting_time_distribution.png
    ├── waiting_by_appointment.png
    ├── waiting_vs_satisfaction.png
    └── feedback_distribution.png
Important limitations
This is a hypothetical hospital and all records are synthetic. The results are for educational demonstration only. They must not be represented as actual hospital performance, used for clinical decisions or treated as proof of causation. Any real-world pilot requires appropriately governed operational data, local validation and patient-safety oversight.
Skills demonstrated
Healthcare operations analytics | Data validation | Exploratory data analysis | Patient experience measurement | Hallucination-aware evidence use | Management strategy development | KPI design | Structured prompting
Chain-of-thought prompting learning note
The project uses staged prompts that request explicit analytical steps, formulas, assumptions, validation checks and evidence. It does not request or disclose private internal reasoning. The goal is to make AI-assisted analysis transparent, reproducible and reviewable.
