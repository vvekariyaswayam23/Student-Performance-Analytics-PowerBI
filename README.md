# 🎓 Student Performance & Education Analytics Dashboard

An interactive Power BI dashboard for exploring student academic performance, attendance patterns, and behavioral insights. The report brings these areas together in a single, easy-to-navigate analytics experience.

---

## 🎯 Project Objectives

- Analyze student performance across subjects, classes, and academic terms.
- Monitor attendance rates and behavioral patterns.
- Identify students who may require additional academic support.
- Explore individual student performance through interactive drillthrough.

---

## 📊 Dashboard Overview

| Metric | Overall value |
| --- | ---: |
| Total Students | 1,000 |
| Total Exam Records | 30,000 |
| Average Score | 50% |
| Pass Rate | 65.04% |
| Attendance Rate | 91.03% |



---

## 🖥️ Dashboard Pages

### 01 — Executive Overview

Provides a high-level view of academic performance and student outcomes.

- Academic KPIs and subject-wise score comparison
- Term-wise performance trends
- Behavioral distribution and attendance by gender
- Student performance details with conditional formatting

<img width="964" height="512" alt="Page 1" src="https://github.com/user-attachments/assets/1d5f0627-0612-497f-b50c-cbcb35998e70" />


### 02 — Attendance & Behavior

Explores attendance patterns and student behavior across classes and sections.

- Attendance rate, present days, and absent days
- Positive and negative behavior indicators
- Monthly attendance trends and class-wise comparisons
- Behavior distribution and class-section summary matrix

<img width="901" height="517" alt="Page 2" src="https://github.com/user-attachments/assets/d7b129a5-ff8e-4478-b945-aaadb072dacb" />


### 03 — Student Profile

Provides a more detailed view of academic results and individual student performance.

- Average and highest student score indicators
- Students below 40% and above 60%
- Attendance versus academic performance
- Subject performance by term and score distribution
- Detailed examination records and performance categories

<img width="891" height="509" alt="Page 3" src="https://github.com/user-attachments/assets/af854606-582d-47a2-aeea-727ccf50918a" />


---

## ✨ Interactive Features

- **Sidebar Navigation:** Move between the three report pages.
- **Bookmark Navigation:** Switch between academic and behavioral views.
- **Student Drillthrough:** Open detailed student insights directly from the overview table.
- **Custom Report Tooltip:** View average score, pass rate, and total exams when hovering over subject bars.
- **Dynamic Slicers:** Explore applicable visuals by class, gender, section, subject, student name, and term.
- **Conditional Formatting:** Highlight academic performance categories in student tables.

---

## 🗂️ Data Model

| Table | Purpose |
| --- | --- |
| DimStudent | Student details and class information |
| DimDate | Calendar and date-based analysis |
| FactScores | Subject-wise examination records |
| FactAttendance | Attendance records |
| FactDailyAttendance | Daily attendance analysis |
| FactBehavior | Student behavioral records |
| KPIs | Centralized DAX measures |

---

## 🛠️ Tools & Technologies

- Microsoft Power BI Desktop
- Power Query — data cleaning and transformation
- DAX — calculated measures and performance indicators
- CSV datasets — source data
- Data modeling and relationships
- Custom report design — minimal black and orange theme

---

## 🚀 How to Explore the Report

1. Download the `.pbix` file from this repository once uploaded.
2. Open the file in Microsoft Power BI Desktop.
3. Use the sidebar to navigate between report pages.
4. Apply slicers to explore the relevant data.
5. Right-click a student in the overview table and select **Drill through → Student Profile**.
6. Hover over a subject bar to view the custom academic tooltip.



---

## 💡 Key Takeaways

- The overall average score is approximately 50%, while the pass rate is 65.04%.
- Overall attendance is approximately 91.03%.
- Academic score distributions and individual student profiles help highlight areas for further investigation.
- Combining academic, attendance, and behavioral information supports a more comprehensive view of student outcomes.

---

## 👨‍💻 Author

**Swayam Vekariya**

[GitHub Profile](https://github.com/vvekariyaswayam23)

---

*Built as a Power BI education analytics portfolio project.*
