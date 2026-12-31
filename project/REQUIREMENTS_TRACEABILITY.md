# Requirements traceability

| Requirement | Business question | Primary evidence |
|---|---|---|
| R1 | Which baseline has lower 2025 MAE and what is the gap? | D2 clean data + D3 summary and chart 1 |
| R2 | Which method has lower MAPE and absolute bias; does bias imply systematic over/under-forecast? | D3 summary and chart 2 + relevant additional output |
| R3 | Which three months have greatest chosen-method absolute error? | D3 summary + relevant additional output and chart 3 |
| R4 | What seasonal pattern can planners observe in historical monthly volume? | D3 summary plus data_quality and D4 tests |
| R5 | Which baseline and review alert should the planning team use, and why? | D5 recommendation + D3 priority evidence |
| R6 | Actual data and provenance | D1 source manifest, T1–T2 |
| R7 | Repeatability | D2 method log, D4 T1–T5 |
| R8 | Assigned Mettelo delivery repository | D6 exact SHA/tag, file links and contributions |

Every required supporting table is listed in [deliverables](DELIVERABLES.md); every test has explicit pass conditions in [acceptance criteria](ACCEPTANCE_CRITERIA.md).