# P9A Tax Deduction Card Report

## Overview

The **P9A Tax Deduction Card Report** is an essential payroll report for businesses operating in Kenya, mandated by the Kenya Revenue Authority (KRA). It provides a detailed summary of an employee’s income, deductions, and tax obligations over a fiscal year, as required for annual tax filing under the Pay As You Earn (PAYE) system. This report retrieves payroll data from salary components, calculates retirement contributions and taxable income, and presents the results in a structured, KRA-compliant table for each employee.

This implementation is designed to streamline tax reporting for Kenyan businesses using ERPNext, ensuring accuracy, compliance, and ease of use. It leverages ERPNext’s payroll infrastructure to automate data collection and computation, reducing manual errors and saving time.

---

## Features

### Comprehensive Data
The report captures all mandatory fields for the P9A Tax Deduction Card, as specified by KRA guidelines, including:

- ✅ **Basic Salary**: The employee’s base pay before allowances or deductions.
- ✅ **Benefits (Cash and Non-Cash)**: Includes monetary allowances (e.g., transport) and non-monetary benefits (e.g., company car usage).
- ✅ **Value of Quarters**: Monetary value of employer-provided housing, if applicable.
- ✅ **Total Gross Pay**: Sum of basic salary, benefits, and quarters value.
- ✅ **Defined Contribution Retirement Scheme Contributions**:
  - **E1**: Employee contributions to registered schemes (e.g., NSSF).
  - **E2**: Employer contributions to the scheme.
  - **E3**: Total allowable retirement contributions (capped per KRA rules).
- ✅ **Owner Occupied Interest**: Interest paid on a mortgage for owner-occupied property, deductible up to KRA limits.
- ✅ **Retirement Contribution and Owner Occupied Interest**: Combined allowable relief for tax computation.
- ✅ **Chargeable Pay**: Taxable income after applying reliefs and exemptions.
- ✅ **Tax Charged**: Total tax liability before reliefs.
- ✅ **Personal Relief**: Statutory relief granted to all employees (e.g., KES 28,800 annually as of 2025).
- ✅ **Insurance Relief**: Relief for premiums paid on qualifying insurance policies.
- ✅ **PAYE Tax**: Final tax deducted after applying all reliefs.

### Fiscal Year Filtering
- Allows users to generate reports for any fiscal year (e.g., 2024, 2025).
- Ensures historical data retrieval for audits or late filings.

### Company Filtering
- Supports multi-company setups in ERPNext.
- Generate reports specific to a selected company, ideal for organizations with multiple legal entities in Kenya.

### Currency Handling
- Respects the company’s base currency (typically KES for Kenyan businesses).
- Supports reporting in alternative currencies with automatic conversion based on exchange rates defined in ERPNext.
- Ensures accurate representation of amounts for international employees or multi-currency payrolls.

### Monthly Breakdown
- Displays a detailed month-by-month breakdown of earnings, deductions, and taxes for the selected fiscal year.
- Facilitates verification and auditing by showing how totals are derived.

### ERPNext Integration
- Seamlessly integrates with ERPNext’s **Payroll Module**.
- Pulls data directly from **Salary Slips** and **Salary Components**, ensuring consistency with payroll records.
- Leverages existing configurations (e.g., tax slabs, relief settings) for automated calculations.

---

## Prerequisites

Before using the P9A Tax Deduction Card Report, ensure the following:

- **ERPNext Instance**: A working ERPNext setup (v13 or higher recommended) on Frappe Cloud or a self-hosted server.
- **Frappe HR Installed**: The [Frappe HR app](https://frappecloud.com/marketplace/apps/hrms) must be active to provide payroll functionality.
- **CSF_KE App**: The [ERPNext Country Specific Functionality for Kenya (CSF_KE)](https://github.com/navariltd/navari_csf_ke) app must be installed to enable this report.
- **Payroll Data**: Salary Slips must be generated and approved for the relevant fiscal year and employees.
- **Tax Configuration**: PAYE tax slabs, personal relief, and other statutory settings must be configured in ERPNext’s **Payroll Settings**.

---

## How to Use

Follow these steps to generate and utilize the P9A Tax Deduction Card Report in ERPNext.

### 1. Accessing the Report
- **Via Kenya Workspace**:  
  Navigate to the **Kenya Workspace** in ERPNext (available after installing CSF_KE). Locate and click **"P9A Tax Deduction Card Report"** under the payroll or reports section.

   ![image](https://github.com/user-attachments/assets/3a1bd7fc-09ea-40a6-bf57-520edcbef712)

- **Via Awesome Search Bar**:  
  Type `"P9A Tax Deduction Card Report"` in the Awesome Search Bar at the top of the ERPNext interface and select it from the results.
- *Tip*: Bookmark the report link for quick access if you generate it frequently.

### 2. Filtering
Configure the report parameters to narrow down the data:
- **Fiscal Year (Required)**: Select the fiscal year (e.g., "2024-2025") from the dropdown. This aligns with the Kenyan tax calendar (January–December).
- **Company (Required)**: Choose the company for which the report is generated. This is critical in multi-company setups.
- **Employee (Required)**: Select a specific employee by name or ID to generate an individual report.
- **Currency (Optional)**: Defaults to "KES" (Kenyan Shilling). Specify another currency if needed, and ensure exchange rates are updated in ERPNext under **Accounts > Currency Exchange**.
- *Note*: All fields must be completed for the report to generate successfully.

   ![image](https://github.com/user-attachments/assets/9d716dd5-762e-49da-83dc-baa54a116163)


### 3. Viewing the Report
- Once filters are applied, click **"Generate"** or **"View Report"** (depending on the interface).
- The report displays in a tabular format with:
  - Columns for each month (January–December).
  - Rows corresponding to P9A fields (e.g., Basic Salary, PAYE Tax).
  - Annual totals summarizing the year’s data.
- Export options (e.g., PDF, Excel) are available for submission to KRA or employee records.

  ![P9A Tax Report](https://github.com/user-attachments/assets/2a3e0258-101c-48a8-9846-2b87409e658b)  
  *Caption: Sample P9A Tax Deduction Card Report output showing monthly and annual data.*

---

## Configuration Tips

- **Salary Component Mapping**:  
  Ensure salary components (e.g., Basic Salary, PAYE Tax) are mapped to the correct **P9A Tax Deduction Card Type** in the Salary Component DocType. Refer to the [Salary Component Mapping Guide](https://github.com/navariltd/navari_csf_ke/wiki/P9A-Tax-Deduction-Card-Setup) for details.
- **Reliefs**:  
  Verify personal relief and insurance relief amounts in **Payroll Settings** match current statutory limits.
- **Currency Conversion**:  
  If reporting in a non-KES currency, maintain up-to-date exchange rates in **Accounts > Currency Exchange**.

---

## Troubleshooting

- **Missing Data in Report**:  
  - Verify Salary Slips exist for the selected employee and fiscal year.
  - Check that salary components are correctly mapped to P9A fields.
- **Incorrect Tax Calculations**:  
  - Recalculate Salary Slips if changes were made after generation.
- **Currency Errors**:  
  - Confirm the selected currency has a valid exchange rate for the fiscal year.
- **Report Not Accessible**:  
  - Ensure the CSF_KE app is installed and the user has permissions for payroll reports.

For additional help, consult the [CSF_KE Documentation](https://github.com/navariltd/navari_csf_ke/wiki) or file an issue on [GitHub](https://github.com/navariltd/navari_csf_ke/issues).

---

## Best Practices

- **Regular Updates**: Review and update payroll configurations at the start of each fiscal year to comply with KRA changes.
- **Data Validation**: Cross-check report totals against Salary Slips before submission.
- **Backup**: Export and store P9A reports as part of your annual tax records.
- **Employee Communication**: Provide employees with their P9A forms promptly after generation for their tax filing needs.

---

## Integration Details

- **Data Sources**: Pulls from:
  - **Salary Slips**: Monthly payroll records.
  - **Salary Components**: Configured earnings and deductions.
  - **Employee Records**: Personal and tax-related details.
- **Dependencies**: Requires CSF_KE app for Kenya-specific logic and Frappe HR for payroll data.
- **Customization**: Developers can extend the report by modifying the underlying Python/JS code in the CSF_KE app (see [GitHub repository](https://github.com/navariltd/navari_csf_ke)).

---
