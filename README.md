# Apollo Hospitals: Appointment No-Show and Patient Engagement Analysis

**Milestone Project 4 | Python EDA** | Author: Aryan Sharma

## Objective
Analyse 75,000 Apollo Hospitals appointments (2022-2024) to understand booking behaviour, no-show patterns, patient engagement, revenue loss, and doctor service quality.

## Files
| File | Description |
|------|-------------|
| `Apollo_Hospitals_No_Show_Analysis.ipynb` | Full analysis: code, charts, and insights for every question |
| `apollo_appointments_fact.csv` | 75,000 appointments, 52 columns |
| `apollo_doctors_dim.csv` | 320 doctors, 15 columns |

## Tools
Python, pandas, NumPy, matplotlib, seaborn

## Method notes
- No-show rate = No-Show / (Completed + No-Show + Cancelled). Scheduled rows are excluded.
- Wait time, satisfaction, duration, utilisation, and all revenue columns are analysed on Completed rows only.
- The text "None" is a valid category, so the CSV is loaded with `keep_default_na=False`.

## Key findings
- Overall no-show rate: **15.94%**, costing roughly Rs 1.5 to 2 crore over 3 years.
- **First-time patients:** 66.8% no-show vs 8.6% for repeat patients.
- **Reminders:** 30.2% no-show with none vs 11.4% with SMS + WhatsApp + Call.
- Highest-risk groups: Home Visit (26.3%), Psychiatry (24.5%), weekends (18.7%), evening slots (18.4%), bookings over 7 days ahead (19.1%).
- Members attend better (12.7% vs 16.9%). Past no-shows predict future ones.
- Gender, chronic condition, visit reason, wait time, and consultation duration show little or no effect.
- Doctor experience and fee have a strong link inside each specialty (0.86 to 0.98), hidden when all doctors are pooled (0.28).

## How to run
Place the notebook and both CSV files in the same folder, then run all cells in Jupyter.
