# P10A Payroll Tax Report

## Overview

The **P10A Payroll Tax Report** is a critical payroll report for employers in Kenya, designed to generate structured payroll tax data for submission to the Kenya Revenue Authority (KRA). This monthly report extracts key salary components—such as Basic Salary, Allowances, Overtime, and PAYE—from employee **Salary Slips** within a specified date range and aggregates the data per employee in a clear, tabular format. It is essential for tracking payroll taxes, ensuring compliance with Kenyan tax regulations, and fulfilling employer obligations under the Income Tax Act.

Integrated into ERPNext via the [ERPNext Country Specific Functionality for Kenya (CSF_KE)](https://github.com/navariltd/navari_csf_ke) app, this report simplifies tax reporting by automating data retrieval and calculations, reducing manual effort, and ensuring accuracy for monthly PAYE submissions.

---

## Features

### Comprehensive Data
The P10 Payroll Tax Report captures all mandatory payroll tax-related information required by KRA, including:

- ✅ **PIN of Employee**: The employee’s KRA Personal Identification Number (PIN), a unique identifier for tax purposes.
- ✅ **Employee Name**: Full name of the employee for identification in the report.
- ✅ **Basic Salary**: The fixed monthly pay before any allowances or deductions.
- ✅ **Housing Allowance**: Cash allowance provided for housing, if applicable.
- ✅ **Transport Allowance**: Allowance for commuting expenses, taxable as per KRA rules.
- ✅ **Leave Pay**: Payments for accrued or unused leave, included in taxable income.
- ✅ **Overtime**: Additional earnings for hours worked beyond regular schedules.
- ✅ **Lump Sum Payment**: One-time payments (e.g., bonuses, gratuity) subject to tax.
- ✅ **PAYE**: Pay As You Earn tax deducted from the employee’s total taxable income.

### Company Filtering
- Supports multi-company environments in ERPNext.
- Allows users to generate reports for a specific company, ideal for organizations managing payroll across multiple entities.

### Date Range Filtering
- Enables selection of a custom date range (e.g., "2025-01-01" to "2025-01-31") to cover a specific payroll period, typically a month.
- Ensures flexibility for generating reports aligned with KRA’s monthly submission deadlines.

### Employee Filtering
- Optionally filter the report to include data for a single employee.
- Useful for troubleshooting individual records or providing employee-specific tax breakdowns.

### Aggregation of Data
- Data is aggregated per employee, summarizing earnings and deductions across the selected date range.
- Provides totals for each component (e.g., total PAYE deducted) to streamline tax reconciliation and reporting.

---

## Prerequisites

To use the P10 Payroll Tax Report effectively, ensure the following are in place:

- **ERPNext Instance**: A functional ERPNext setup (v13 or higher recommended) hosted on Frappe Cloud or a self-hosted server.
- **Frappe HR Installed**: The [Frappe HR app](https://frappecloud.com/marketplace/apps/hrms) must be installed to manage payroll data.
- **CSF_KE App**: The [ERPNext Country Specific Functionality for Kenya (CSF_KE)](https://github.com/navariltd/navari_csf_ke) app must be installed to enable this Kenya-specific report.
- **Payroll Data**: Approved **Salary Slips** must exist for the selected date range and employees, containing accurate earnings and deduction details.
- **Tax Configuration**: PAYE salary component mappings must be correctly set up in ERPNext’s **Payroll Settings**.

---

## How to Use

Follow these detailed steps to generate and utilize the P10 Payroll Tax Report in ERPNext.

### 1. Accessing the Report
- **Via Kenya Workspace**:  
  After installing the CSF_KE app, navigate to the **Kenya Workspace** in ERPNext. Under the payroll or reports section, click **"P10A Tax Report"** (note: this may be labeled as "P10 Tax Report" depending on app updates).

   ![image](https://github.com/user-attachments/assets/c676e968-f85d-446e-9b04-8418ddcbf213)

- **Via Awesome Search Bar**:  
  Type `"P10A Tax Report"` or `"P10 Tax Report"` into the **Awesome Search Bar** at the top of the ERPNext interface and select it from the results.
- *Tip*: If the report doesn’t appear, ensure the CSF_KE app is installed and your user role has payroll report permissions.

### 2. Filtering
Configure the report parameters to define the scope of the data:
- **Company (Required)**: Select the company for which the report is generated from the dropdown. This ensures data is pulled only from the specified entity.
- **Date Range (Required)**:  
  - **From Date**: Enter the start date (e.g., "2025-01-01").
  - **To Date**: Enter the end date (e.g., "2025-01-31").  
  - *Note*: Typically aligns with a calendar month to match KRA’s monthly PAYE filing requirement.
- **Employee (Optional)**: Select a specific employee by name or ID to generate a report for an individual, or leave blank to include all employees in the company.

   ![image](https://github.com/user-attachments/assets/a0fe9590-6320-40ab-956e-451923ab9937)

- *Best Practice*: Use a narrow date range (e.g., one month) for monthly submissions to KRA.

### 3. Viewing the Report
- After setting filters, click **"Generate"** or **"View Report"** (depending on the interface).
- The report displays in a tabular format with:
  - **Columns**: Employee PIN, Name, and each salary component (e.g., Basic Salary, PAYE).
  - **Rows**: One row per employee, showing aggregated totals for the date range.
  - **Grand Totals**: Summary of all employees’ PAYE and earnings for company-wide reporting.
- Export options (e.g., PDF, Excel, CSV) are available for submission to KRA or internal records.

  ![P10 Tax Report](https://github.com/user-attachments/assets/abb49519-320a-4e2e-b533-73acf007696d)
  *Caption: Sample P10 Payroll Tax Report showing employee-level payroll tax data.*

---

## Configuration Tips

- **Salary Component Mapping**:  
  Ensure all relevant salary components (e.g., Basic Salary, PAYE) are correctly configured in the **Salary Component DocType** and linked to payroll calculations. Refer to the [Salary Component Mapping Guide](https://github.com/navariltd/navari_csf_ke/wiki/P9A-Tax-Deduction-Card-Setup) for setup instructions.
- **Employee PINs**:  
  Verify that each employee’s KRA PIN is entered in their **Employee** record in ERPNext to populate the report accurately.
- **Payroll Processing**:  
  Generate and approve Salary Slips for the selected date range before running the report to ensure all data is included.

---

## Troubleshooting

- **Employee Data Missing**:  
  - Check that Salary Slips exist and are approved for the date range.
  - Confirm the employee’s PIN and name are entered in their ERPNext profile.
- **Incorrect PAYE Totals**:  
  - Verify salary component formulas in **Payroll Settings**.
  - Recalculate Salary Slips if payroll data was updated post-generation.
- **Report Fails to Generate**:  
  - Ensure all required filters (Company, Date Range) are completed.
  - Check that the CSF_KE app is installed and up-to-date.
- **Permission Issues**:  
  - Confirm your user role has access to payroll reports in **Role Permissions Manager**.

For further assistance, refer to the [CSF_KE Documentation](https://github.com/navariltd/navari_csf_ke/wiki) or submit an issue on [GitHub](https://github.com/navariltd/navari_csf_ke/issues).

---

## Best Practices

- **Monthly Reconciliation**: Run the report at the end of each month to align with KRA’s PAYE submission deadlines (typically the 9th of the following month).
- **Data Validation**: Cross-check totals against Salary Slips and previous submissions to ensure consistency.
- **Retention**: Export and archive P10 reports as part of your tax compliance records, per KRA requirements.
- **Automation**: Schedule the report generation using ERPNext’s **Scheduler** to streamline monthly workflows.

---

## Integration Details

- **Data Sources**: Extracts from:
  - **Salary Slips**: Monthly payroll entries containing earnings and deductions.
  - **Employee Records**: PIN and personal details.
  - **Salary Components**: Configured payroll elements (e.g., Overtime, PAYE).
- **Dependencies**: Requires the CSF_KE app for Kenya-specific logic and Frappe HR for payroll functionality.
- **Customization**: Developers can modify the report’s logic or layout by editing the Python/JS files in the CSF_KE app (see [GitHub repository](https://github.com/navariltd/navari_csf_ke)).

---

## Compliance Notes

- The P10 report is submitted monthly to KRA via the iTax portal, typically as part of the employer’s PAYE return.
- Ensure all taxable components (e.g., Lump Sum Payments) comply with KRA’s tax rules to avoid penalties.
- Verify that deductions like PAYE align with the employee’s P9A data for annual consistency.

---