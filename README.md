# Loan Analysis Dashboard -- Power BI

## Project Overview

This project is a Power BI dashboard focused on loan applications, loan
amounts, and interest earned. It brings together key loan-related
measures and visual breakdowns to support an overview of lending
activity.

The report includes KPI cards, monthly application trends, comparisons
by loan type and loan sub-type, and a loan-type slicer for filtering the
report.

## Dashboard Features

-   **Total Loan Applications:** KPI showing the overall number of loan
    applications.
-   **Total Loan Amount:** KPI showing the combined loan amount.
-   **Total Interest Earned:** KPI showing the interest earned.
-   **Average Loan Amount:** KPI showing the average loan amount.
-   **Monthly Loan Applications:** Line chart showing application counts
    by month.
-   **Loan Amount by Loan Type:** Column chart comparing total loan
    amounts across loan types.
-   **Loan Amount by Loan Sub-Type:** Bar chart comparing loan amounts
    by sub-type.
-   **Interest Earned by Loan Type:** Column chart comparing interest
    earned across loan types.
-   **Loan Type Filter:** Slicer that allows the report to be filtered
    by loan type.

## Tools Used

-   Microsoft Power BI
-   Power Query (for data preparation, where applicable)
-   DAX measures
-   Data visualization and report filtering

## Report Structure

The PBIX file contains one report page named **Page 1**. It presents the
KPI cards and charts together on a single dashboard page.

## How to Use

1.  Download or clone this repository.
2.  Open the `.pbix` file using Microsoft Power BI Desktop.
3.  Wait for the report to load.
4.  Use the Loan Type slicer to filter the visuals.
5.  Select chart elements to explore how the report visuals interact.

## Key Measures and Fields

The report visuals use the following fields and measures: -
`Total Loan Applications` - `Total Loan Amount` -
`Total Interest Earned` - `Average Loan Amount` - `Loan ID` (counted for
monthly application totals) - `Loan Amount` - `Interest Earned` -
`Loan Type` - `Loan Sub-Type` - `Date` (month level)

## Notes

-   The README describes the visuals and field references identified in
    the supplied Power BI report.
-   The PBIX file's underlying data values and full data model
    definitions were not independently extracted here; therefore, this
    README does not claim specific numerical findings or loan
    performance rankings.
-   The report includes a Loan Type slicer with **Gold Loan** selected
    in the saved report state. Change the slicer selection in Power BI
    to explore other loan types, if available in the data.

## Project Purpose

This project demonstrates the use of Power BI to present loan
application activity, compare loan categories, track interest earned,
and communicate financial information through an interactive dashboard.

------------------------------------------------------------------------

**Project:** Loan Analysis Dashboard\
**File:** `Assignment PBI(Shahar Shabeen)-.pbix`

