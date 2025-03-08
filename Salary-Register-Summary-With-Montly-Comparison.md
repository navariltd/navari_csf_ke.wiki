# Salary Register Summary Report

## Overview

The **Salary Register Summary** in ERPNext provides a detailed look at how salary slips differ between the current month and the previous month. It breaks down changes in salary components—such as Basic Pay, Allowances, and Deductions—along with gross and net pay, giving HR and finance teams valuable insights. Part of the [CSF_KE](https://github.com/navariltd/navari_csf_ke) app, this report is ideal for tracking payroll trends and ensuring accuracy in Kenyan businesses.

This guide explains its purpose, features, and how to use it effectively.

---

## What It Offers

- **Side-by-Side View**: Compares salary details for the current and previous months.  
- **Component Breakdown**: Details changes in Basic Pay, Allowances, and Deductions.  
- **Employee Count**: Shows shifts in the number of employees between months.  
- **Gross and Net Pay**: Highlights differences in total earnings and take-home pay.  
- **Department Filter**: Lets you focus on specific departments.  
- **Currency Support**: Uses the company’s default currency or a selected one.  
- **Readable Format**: Presents data clearly in a table with totals.  
- **Helpful Messages**: Alerts you if data is missing, keeping it simple to understand.  

---

## How to Use It

Here’s how to generate and analyze the report in ERPNext.

### 1. Access the Report
- **From Kenya Workspace**: Go to **Kenya Workspace** (available with CSF_KE installed), then find **"Salary Register Summary"** under the payroll or reports section.  
- **Using Search**: Type `"Salary Register Summary With"` into the **Awesome Search Bar** at the top and select it.  
- *Tip*: Bookmark it for quick access if you run it often.

### 2. Set Your Filters
- **Company (Required)**: Choose the company to analyze payroll for.  
- **From Date (Required)**: Pick the start date of the current month (e.g., "2025-03-01"). The previous month is calculated automatically.  
- **To Date (Required)**: Select the end date of the current month (e.g., "2025-03-31").  
- **Department (Optional)**: Filter by a specific department (e.g., "Finance").  
- **Employee (Optional)**: Focus on one employee by name or ID.  
- **Currency (Optional)**: Set a currency (e.g., "KES"); defaults to the company’s currency if blank.  
- **Docstatus (Optional)**: Filter by Salary Slip status (e.g., "Submitted" or "Draft").  
- *Note*: Use a one-month range (e.g., March 1–31) for accurate comparisons.

### 3. Review the Report
- **Generate It**: Click **"Generate"** or **"View Report"** after setting filters.  
- **What You’ll See**: A table with these columns:  
  - **Department**: The employee’s department.  
  - **Salary Component**: The type of pay (e.g., "Basic", "Housing Allowance", "PAYE").  
  - **Previous Month (Month Year)**: Total amount for that component last month (e.g., "February 2025").  
  - **Current Month (Month Year)**: Total amount for this month (e.g., "March 2025").  
  - **Difference Amount**: Change between months, shown as "+500" (increase), "−200" (decrease), or "0" (no change).  

   ![Salary Register Summary](https://github.com/user-attachments/assets/salary_register_summary_with_monthly_comparison.png)  
   *Caption: A sample report showing salary component changes.*

- **Totals**: At the bottom:  
  - Totals for Basic, Allowances, Deductions, Gross Pay, and Net Pay per month.  
  - Overall differences for each category.  
  - Employee count for each month and the change (e.g., "+2" if two new hires).

### 4. Export or Act
- **Export**: Save as PDF, Excel, or CSV for records or sharing.  
- **Analyze**: Use the data to spot trends, verify payroll, or address discrepancies.

---

## What You’ll Need

- **ERPNext System**: An active ERPNext instance (version 13 or higher recommended).  
- **CSF_KE App**: The [CSF_KE](https://github.com/navariltd/navari_csf_ke) app installed.  
- **Payroll Data**: Submitted **Salary Slips** for the current and previous months in **Payroll > Salary Slips**.  
- **Permissions**: Access to the Salary Register Summary and Salary Slip data.

---

## Setup Tips

- **Ensure Salary Slips**:  
  - Generate slips for both months using **Payroll Entry** if they’re missing.  
  - Submit them to include in the report (drafts won’t count unless filtered).  
- **Align Dates**: Match "From Date" and "To Date" to your payroll cycle (e.g., 1st to 30th/31st).  
- **Verify Currency**: Check the **Company** settings for the default currency (e.g., "KES").  
- **Start Small**: Test with one department or employee to confirm the output.

---

## Benefits

- ✅ **Detailed Insights**: Tracks changes in every salary component.  
- ✅ **Employee Trends**: Shows staffing changes alongside pay shifts.  
- ✅ **Flexible Analysis**: Filters help focus on what matters.  
- ✅ **Clear Results**: Makes payroll review straightforward and actionable.  

---

## Important Notes

- **Data Reliance**: Needs Salary Slips for both months—missing slips trigger a "No Salary Found" message.  
- **Focus**: Compares components, gross, and net pay; for simpler gross pay trends, use the **Employee Gross Pay Comparison Report**.  
- **Filter Precision**: Incorrect dates or filters may skew results—review your selections.  
- **Employee Count**: Reflects active Salary Slips, so new hires or leavers affect the totals.

---

## Troubleshooting

- **No Data Appears?**  
  - Confirm Salary Slips exist and are submitted for both months.  
  - Check the date range aligns with slip periods.  
- **Missing Components?**  
  - Ensure all slips include the components (e.g., Basic, Deductions) you expect.  
- **Totals Off?**  
  - Verify currency consistency across slips or adjust the currency filter.  
- **Can’t Access Report?**  
  - Ask your admin to enable it in **Role Permissions Manager**.  

For more help, see the [CSF_KE Documentation](https://github.com/navariltd/navari_csf_ke/wiki) or report issues on [GitHub](https://github.com/navariltd/navari_csf_ke/issues).

---

## Best Practices

- **Run Monthly**: Generate after payroll closes to catch changes early.  
- **Cross-Check**: Match totals with raw Salary Slip data for accuracy.  
- **Archive Reports**: Save exports for audits or payroll reviews.  
- **Pair with Others**: Use alongside the Gross Pay Comparison Report for a full picture.  

---

## How It’s Built

- **Data Source**: Pulls from **Salary Slips** in ERPNext’s Payroll module.  
- **Comparison Logic**: Analyzes two months based on "From Date" and "To Date" filters.  
- **Filters**: Leverages ERPNext’s filtering for company, department, etc.  
- **Output**: A custom report in CSF_KE, with breakdowns and dynamic totals.

---

## Additional Notes

- **Scope**: Offers a detailed payroll analysis—great for digging into component-level changes.  
- **Currency Flexibility**: Adapts to multi-currency setups if needed (uncommon in Kenya).  
- **Customization**: Developers can adjust columns or add metrics via CSF_KE—see the [GitHub repository](https://github.com/navariltd/navari_csf_ke).  

---

⏮️ [Employee Salary Register](https://github.com/navariltd/navari_csf_ke/wiki/Employee-Salary-Register) ⏭️ [Kenya Sales Tax Report](https://github.com/navariltd/navari_csf_ke/wiki/Kenya-Sales-Tax-Report)