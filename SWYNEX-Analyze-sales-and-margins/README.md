SWYNEX DATA ANALYST INTERNSHIP — TASK 02
ANALYZE SALES AND MARGINS

1. Overall, 483 valid transactions produced net sales of 699,180.00 and gross profit of 244,662.88; overall gross margin was 34.99%.
2. 2026-03 had the highest monthly net sales at 150,400.00.
3. Home generated the highest category gross profit at 68,606.18.
4. West recorded the highest regional net sales at 195,320.00.
5. 2026-03 had the lowest monthly gross margin at 33.13%; investigate its product/category mix and costs.
6. 39 of 483 valid transactions were returned, giving an overall return rate of 8.07%. Returned transactions are excluded from net sales and cost as required.

DATA QUALITY AND CLEANING
- Source rows: 525
- Exact duplicate rows removed: 25
- Rows remaining after deduplication: 500
- Invalid dates after deduplication: 10
- Missing unit_price values after deduplication: 8
- Valid rows retained: 483
- Category labels were trimmed and standardized to title case (for example, "home " to "Home").

METHOD AND ASSUMPTIONS
- Net sales = quantity × unit_price for non-returned rows; returned rows contribute zero.
- Cost = quantity × unit_cost for the same non-returned rows.
- Gross profit = net sales − cost.
- Gross margin % = gross profit / net sales; N/A when net sales is zero.
- Return rate = returned valid transactions / all valid transactions.
- The practice guide says returned=1 is excluded from net sales and cost. Returned valid transactions remain in the return-rate denominator.
- Duplicate removal is based on exact full-row duplicates, not order_id alone.
- Invalid dates and missing unit_price rows are excluded because monthly analysis or sales calculations cannot be reliably completed.
- No imputation was performed.

LIMITATIONS
- The input is a fictional practice dataset, not real client data.
- The provided upload contains the raw Task 02 input; a separate Task 01 cleaned output was not supplied. Therefore, cleaning was performed here and documented as an explicit reproducible preprocessing step.
- Findings describe only the supplied records and the period January–May 2026.

FILES
- SWYNEX_Task02_Analysis_Workbook.xlsx: KPI summary, monthly/category/region analysis, cleaned data, validation and original raw data.
- SWYNEX_Task02_Cleaned_Data.csv: cleaned transaction-level data.
- SWYNEX_Task02_Validation_Results.csv: three validation cases.
- SWYNEX_Task02_Findings_and_README.txt: findings, formulas, assumptions, limitations and workflow.
