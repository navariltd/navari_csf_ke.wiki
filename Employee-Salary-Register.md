# Employee Gross Pay Comparison Report

## Overview

The **Employee Gross Pay Comparison Report** in ERPNext gives you a clear snapshot of how employee gross pay changes from one month to the next. Designed to highlight pay variations quickly, this report is perfect for HR and finance teams tracking payroll trends, spotting anomalies, or reviewing budget impacts. It’s part of the [CSF_KE](https://github.com/navariltd/navari_csf_ke) app, tailored to streamline payroll oversight for Kenyan businesses.

This guide explains what the report does, how to use it, and how to get the most out of it.

---

## What It Offers

- **Employee Breakdown**: Shows each employee’s gross pay for the current and previous months side by side.  
- **Pay Difference**: Calculates the change in gross pay, making increases or decreases easy to spot.  
- **Department Insight**: Includes the employee’s department for better context.  
- **Overall Totals**: Summarizes total gross pay for both months and the net difference.  
- **Clear Indicators**: Uses "+" for increases, "−" for decreases, and "0" for no change.  
- **Flexible Filters**: Filter by company, date range, department, employee, currency, and document status.  
- **User-Friendly Messages**: Alerts you if data is missing, keeping things straightforward.  

---

## How to Use It

Here’s how to generate and interpret the report in ERPNext.

### 1. Set Your Filters
- **Company (Required)**: Pick the company you’re analyzing payroll for.  
- **From Date (Required)**: Choose the start date of the current month (e.g., "2025-03-01"). The previous month is calculated automatically.  
- **To Date (Required)**: Select the end date of the current month (e.g., "2025-03-31").  
- **Department (Optional)**: Narrow it down to a specific department (e.g., "Sales").  
- **Employee (Optional)**: Focus on one employee by name or ID.  
- **Currency (Optional)**: Choose a currency (e.g., "KES"). If left blank, it defaults to the company’s currency.  
- **Docstatus (Optional)**: Filter by Salary Slip status (e.g., "Submitted" or "Draft").  
- *Tip*: Stick to a single month’s range (e.g., March 1–31) for a clean comparison.

### 2. View the Report
- **Run It**: After setting filters, click **"Generate"** or **"View Report"** (depending on your ERPNext version).  
- **What You’ll See**: The report displays in a table with these columns:  
  - **Employee**: The employee’s ID.  
  - **Employee Name**: Their full name.  
  - **Department**: Where they work.  
  - **Gross Pay (Previous Month)**: Last month’s gross pay (e.g., February).  
  - **Gross Pay (Current Month)**: This month’s gross pay (e.g., March).  
  - **Gross Difference Amount**: The change, shown as "+500" (increase), "−200" (decrease), or "0" (no change).  

   ![Employee Salary Register](https://github.com/user-attachments/assets/employee_salary_register.png)  
   *Caption: A sample report comparing gross pay across two months.*

- **Totals**: At the bottom, you’ll find:  
  - Total gross pay for the previous month.  
  - Total gross pay for the current month.  
  - The overall difference for all employees.

### 3. Export or Analyze
- **Export Options**: Save as PDF, Excel, or CSV for records or sharing.  
- **Next Steps**: Use the data to investigate big changes or report payroll trends.

---

## What You’ll Need

- **ERPNext System**: An active ERPNext instance (version 13 or higher recommended).  
- **CSF_KE App**: The [ERPNext Country Specific Functionality for Kenya (CSF_KE)](https://github.com/navariltd/navari_csf_ke) app installed.  
- **Payroll Data**: Approved **Salary Slips** for the current and previous months in **Payroll > Salary Slips**.  
- **Permissions**: Access to the Employee Gross Pay Comparison Report and Salary Slip data.

---

## Setup Tips

- **Prepare Salary Slips**:  
  - Ensure Salary Slips are generated and submitted for both months in the date range.  
  - Use **Payroll Entry** to create them if they’re missing.  
- **Check Dates**: Align "From Date" and "To Date" with your payroll cycle (e.g., 1st to 30th/31st).  
- **Set Default Currency**: In **Company** settings, confirm the default currency (e.g., "KES") to avoid surprises.  
- **Test First**: Run the report for a small department to verify data before company-wide use.

---

## Benefits

- ✅ **Quick Insights**: Spot pay changes at a glance for individual employees.  
- ✅ **Big Picture**: See total payroll shifts month-to-month.  
- ✅ **Easy Filtering**: Drill down by department or employee as needed.  
- ✅ **Clear Feedback**: Understands when data’s missing without confusion.  

---

## Important Notes

- **Data Dependency**: The report pulls from existing Salary Slips. If none exist for a month, it’ll say so (e.g., "No data for February").  
- **Gross Pay Focus**: It compares total gross pay only. For breakdowns (e.g., allowances), try the **Salary Comparison Report**.  
- **Filter Accuracy**: Wrong dates or filters might show incomplete results—double-check your inputs.  
- **Currency Handling**: Uses the company default if no currency is selected, ensuring consistency.

---

## Troubleshooting

- **No Data Showing?**  
  - Check that Salary Slips are submitted for both months in the range.  
  - Verify the date range matches your payroll periods.  
- **Missing Employees?**  
  - Confirm their Salary Slips exist and match the filters (e.g., company, department).  
- **Totals Don’t Add Up?**  
  - Ensure all slips are in the same currency or adjust the currency filter.  
- **Report Not Accessible?**  
  - Ask your admin to grant access to the report in **Role Permissions Manager**.  

For more help, see the [CSF_KE Documentation](https://github.com/navariltd/navari_csf_ke/wiki) or report issues on [GitHub](https://github.com/navariltd/navari_csf_ke/issues).

---

## Best Practices

- **Run Monthly**: Generate it after payroll closes to catch changes early.  
- **Validate Data**: Compare totals with payroll records to ensure accuracy.  
- **Save Exports**: Keep copies for audits or HR reviews.  
- **Combine Reports**: Pair with detailed payroll reports for deeper analysis when needed.  

---

## How It’s Built

- **Data Source**: Pulls gross pay from **Salary Slips** in ERPNext’s Payroll module.  
- **Logic**: Compares two consecutive months based on the "From Date" and "To Date" filters.  
- **Filters**: Uses ERPNext’s standard filtering system for company, department, etc.  
- **Output**: Built as a report in CSF_KE, with dynamic totals and difference calculations.

---

## Additional Notes

- **Scope**: Focuses on gross pay trends—ideal for high-level oversight, not granular details.  
- **Currency Flexibility**: Supports multi-currency setups if Salary Slips vary (rare in Kenya).  
- **Customization**: Developers can tweak columns or filters via CSF_KE—see the [GitHub repository](https://github.com/navariltd/navari_csf_ke).  

---

⏮️ [P10A Payroll Tax Report](https://github.com/navariltd/navari_csf_ke/wiki/P10A-Payroll-Tax-Report) ⏭️ [Salary Register Summary with Montly Comparison](https://github.com/navariltd/navari_csf_ke/wiki/Salary-Register-Summary-With-Montly-Comparison)
