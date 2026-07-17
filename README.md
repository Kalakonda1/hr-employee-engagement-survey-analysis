# HR Survey Analysis — Washington State Government Employees

Excel-based analysis of an employee engagement survey covering **~1,500 employees / 14,575 individual question responses** across 21 departments of a Washington State government organization.

![Average engagement score by question](images/avg_score_by_question.png)
*Preview of the pivot chart built inside the workbook — open the `.xlsx` in `data/` to interact with the live pivot table and chart.*

## Purpose

I built this project to practice and demonstrate **intermediate Excel data-analysis skills** on a realistic, messy, real-world-style dataset as part of my data analytics portfolio. The goal was to take a long, "unpivoted" survey response file and turn it into a clean, decision-ready summary that an HR or People Analytics team could actually use — without writing a single line of code.

This is a guided practice dataset from **Maven Analytics** (their HR Employee Engagement Survey challenge). The raw data and question set are provided by Maven Analytics; the pivot table, chart, and analysis in this repo are my own work.

## Skills Demonstrated

- **Pivot Tables** — summarizing 14,575 long-format survey rows into per-question response counts and score distributions
- **Aggregate formulas** — `COUNTIFS` / weighted averages to calculate an average score and the % breakdown of each response option (Strongly Disagree → Strongly Agree) per question
- **Chart building** — a horizontal bar chart ranking all 10 survey questions by average engagement score, built directly off a pivot/summary table
- **Data cleaning & structuring** — working with a normalized/long dataset (one row per response, per question, per employee) and a supporting data dictionary tab
- **Categorical & Likert-scale analysis** — converting text responses (e.g., "Strongly Agree") into a numeric scale for aggregation while retaining the labels for reporting
- **Dashboard/workbook organization** — separating raw data, pivot output, and chart source into distinct tabs for a clean, auditable file

## Repository Structure

```
HR-Survey-Analysis/
├── README.md
├── data/
│   └── HR_Employee_Survey_Responses.xlsx   # source data + pivot table + chart (4 tabs, see below)
└── images/
    └── avg_score_by_question.png           # PNG preview of the in-workbook chart (for GitHub rendering)
```

### Workbook tabs

| Tab | Contents |
|---|---|
| `HR Survey Reponses` | Raw long-format data: 14,575 rows, one per employee response per question |
| `Sheet1` | Pivot table — response count per question |
| `Chart Source` | Summary table (score distribution, average, % breakdown per question) that feeds the chart |
| `Data Dictionary` | Field-level definitions for every column in the raw data |

## Data Dictionary

| Field | Description |
|---|---|
| Response ID | Unique, sequential ID for a response to a single survey question |
| Status | Whether the response was complete or incomplete |
| Department | Respondent's job department (Human Resources, Public Works, Sheriff's Department, etc.) |
| Director / Manager / Supervisor / Staff | Binary (0/1) flags identifying the respondent's role level |
| Question | Full text of the survey question |
| Response | Numeric score (0 = Not Applicable, 1 = Strongly Disagree, 2 = Disagree, 3 = Agree, 4 = Strongly Agree) |
| Response Text | Text label for the numeric response |

## Key Insights

The survey asked 10 engagement questions. Ranked by average score (excluding "Not Applicable"):

| Rank | Question | Avg. Score |
|---|---|---|
| 1 | I know what is expected of me at work | 3.48 |
| 2 | My supervisor/someone at work cares about me as a person | 3.26 |
| 3 | I have the opportunity to do what I do best every day | 3.11 |
| 4 | The mission/purpose of the organization makes my job feel important | 3.09 |
| 5 | My department is inclusive and supports a diverse workforce | 3.05 |
| 6 | Overall, I am satisfied with my job | 3.00 |
| 7 | This last year, I've had opportunities to learn and grow | 2.96 |
| 8 | My supervisor holds employees accountable for performance | 2.87 |
| 9 | In the last 7 days, I received recognition for good work | 2.74 |
| 10 | I have a best friend at work | 2.27 |

**Takeaway:** employees have the clearest sense of role expectations (Q1) and feel cared for by supervisors (Q4), but scores drop off around recognition (Q3) and social connection at work (Q6) — both common areas where employee engagement programs tend to have room to improve.

## Tools Used

- Microsoft Excel (Pivot Tables, Charts, formulas)
- Dataset source: [Maven Analytics](https://mavenanalytics.io/) — HR Employee Engagement Survey

## About This Project

This is a practice/portfolio project — not affiliated with the surveyed organization. It's intended to show my ability to go from a raw, unpivoted dataset to a clear, well-organized Excel summary and chart suitable for stakeholder reporting.
