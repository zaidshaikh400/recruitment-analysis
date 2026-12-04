# Recruitment Pipeline Analysis

Power BI dashboard and dataset tracking overseas recruitment of skilled
trades workers, from medical screening through visa processing to flight
departure.

 
## Overview
This project analyzes a recruitment pipeline of **748 candidates** across
**15 trades** and **22 recruitment agents**. It tracks each candidate's
medical result, visa timeline, and departure status, to find bottlenecks
and compare agent performance.

## Files
| File | Description |
|------|-------------|
| `RECRUITMENT_DATASET.xlsx` | Cleaned dataset (sheet: `FINAL`) |
| `RECRUITMENT.pbix` | Power BI report (open with Power BI Desktop) |
| `dashboard.png` | Screenshot of the dashboard |

## Data Dictionary
| Column | Description |
|--------|-------------|
| SR NO | Serial number / candidate ID |
| NAME | Candidate name *(anonymized / removed)* |
| PP NO | Passport number *(anonymized / removed)* |
| TRADE | Job trade (Electrician, Plumber, Painter, Welder, etc.) |
| AGENT | Recruitment agent who sourced the candidate |
| MEDICAL | Medical result: `FIT` or `UNFIT` |
| VISA APPLIED | Date visa application was submitted |
| VISA RECD | Date visa was received |
| VISA ISSUE | Visa issue date |
| VISA EXPIRE | Visa expiry date |
| FLIGHT DATE | Departure date |
| REMARK | Status note: `UNFIT`, `VISA REJECT`, `DO NOT PROCESS`, or blank |

## Key Metrics
- Total candidates: 748
- Medical: 492 fit (66%), 256 unfit (34%)
- Visas applied: 493, received: 460
- Flights completed: 433
- Most common trades: Electrician (191), Plumber (179), Painter (77)
- Top agent by volume: NAIF (317 candidates)

## Tools Used
- Microsoft Excel (data preparation)
- Power BI Desktop (dashboard and DAX measures)

## Key Insights
*(Fill these in from your dashboard, e.g.)*
- Which agents have the highest medical fit rate?
- Average days from visa application to flight
- Visa rejection rate by trade

## How to Use
1. Clone or download this repository.
2. Open `RECRUITMENT.pbix` in Power BI Desktop.
3. If prompted, point the data source to `RECRUITMENT_DATASET.xlsx`.
 
 
