Synthetic HR Data Generation

##  Overview
This repository contains the coursework for **Week 2 Lab 30**, focusing on generating synthetic HR datasets for analytics and training purposes.  
The project demonstrates how to create realistic employee, department, attendance, recruitment, and payroll records using Python libraries.

---

##  Objectives
- Generate synthetic HR datasets with realistic attributes  
- Save datasets as CSV files for HR analytics and machine learning tasks  
- Cover multiple HR domains: employees, departments, attendance, recruitment, and payroll  
- Provide structured datasets for decision support and training  

---

##  Tools & Libraries Used
- **Python 3**  
- **Pandas** – for dataset creation and handling  
- **Faker** – for generating realistic fake employee and applicant data  
- **Random & Datetime** – for simulating values and date ranges  

---

##  Repository Structure

week2-lab30/ │ ├── lab30.py # Python script with dataset generation logic ├── employees.csv # Synthetic employee dataset ├── departments.csv # Department dataset ├── attendance.csv # Attendance dataset ├── recruitment.csv # Recruitment dataset ├── payroll.csv # Payroll dataset └── README.md # Documentation for the lab

---

##  How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/week2-lab30.git

Navigate into the project folder:
 cd week2-lab30


Run the Python script:
 python lab30.py


Sample Insights
Employee Dataset: Contains IDs, names, emails, departments, job titles, joining dates, and salaries.
Department Dataset: Tracks department IDs, names, and managers.
Attendance Dataset: Records employee attendance status (Present, Absent, WFH, Leave).
Recruitment Dataset: Includes applicant details and application status.
Payroll Dataset: Provides salary, bonus, deductions, and net salary information.

 Learning Outcomes
Practical application of Pandas and Faker for synthetic data generation
Understanding HR dataset structures and relationships
Preparing datasets for analytics, reporting, and machine learning models

 Future Improvements
Expand datasets with larger employee counts
Add performance and attrition datasets for predictive modeling
Integrate visualization dashboards for HR insights

 Author
Harshita
