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

*Values reflect the overall dashboard view and change with applicable filters.*

---

## 🖥️ Dashboard Pages

### 01 — Executive Overview

Provides a high-level view of academic performance and student outcomes.

- Academic KPIs and subject-wise score comparison
- Term-wise performance trends
- Behavioral distribution and attendance by gender
- Student performance details with conditional formatting

[📷 View Executive Overview](PASTE_SCREENSHOT_1_LINK_HERE)

### 02 — Attendance & Behavior

Explores attendance patterns and student behavior across classes and sections.

- Attendance rate, present days, and absent days
- Positive and negative behavior indicators
- Monthly attendance trends and class-wise comparisons
- Behavior distribution and class-section summary matrix

[📷 View Attendance & Behavior](PASTE_SCREENSHOT_2_LINK_HERE)

### 03 — Student Profile

Provides a more detailed view of academic results and individual student performance.

- Average and highest student score indicators
- Students below 40% and above 60%
- Attendance versus academic performance
- Subject performance by term and score distribution
- Detailed examination records and performance categories

[📷 View Student Profile](PASTE_SCREENSHOT_3_LINK_HERE)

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

## 🎥 Dashboard Demonstration

[▶️ Watch the Full Dashboard Walkthrough](PASTE_VIDEO_LINK_HERE)

---

## 🚀 How to Explore the Report

1. Download the `.pbix` file from this repository once uploaded.
2. Open the file in Microsoft Power BI Desktop.
3. Use the sidebar to navigate between report pages.
4. Apply slicers to explore the relevant data.
5. Right-click a student in the overview table and select **Drill through → Student Profile**.
6. Hover over a subject bar to view the custom academic tooltip.

If refreshing the report, update the source file paths in Power Query if needed.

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
