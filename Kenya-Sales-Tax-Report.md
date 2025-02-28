# Kenya Sales Tax Report

## Overview

The **Kenya Sales Tax Report** is a custom report within CSF_KE, tailored for Kenyan businesses to generate **VAT-compliant summaries** for sales transactions. Designed to meet Kenya Revenue Authority (KRA) requirements, this report extracts data from sales invoices, including customer details, taxable amounts, and invoice returns, and provides an automated **CSV export** for seamless tax reporting. It simplifies the process of preparing VAT returns by categorizing taxes, handling returns, and ensuring data accuracy.

Integrated into the [ERPNext Country Specific Functionality for Kenya (CSF_KE)](https://github.com/navariltd/navari_csf_ke) app, this report leverages ERPNext’s accounting and sales modules to automate VAT calculations and reporting, making it an essential tool for compliance with Kenya’s tax regulations.

---

## Features

### Filters by Date & Company
- Fetches only **approved** or **submitted** sales invoices within a user-defined date range.
- Allows filtering by company, supporting multi-entity businesses in ERPNext.

### Tax Categorization
- Groups sales invoices by **Item Tax Templates**, such as:
  - **VAT 16%**: Standard VAT rate for taxable goods and services.
  - **Exempt**: Items exempt from VAT per KRA guidelines.
  - **Zero-Rated**: Taxable at 0% (e.g., exports, certain supplies).
- Ensures accurate tax classification for reporting and auditing.

### Detailed Tax Breakdown
- Computes the following per invoice:
  - **Taxable Value**: Total amount subject to VAT before tax application.
  - **VAT Amounts**: Calculated tax for each invoice based on the applicable rate.
- Provides a granular view of tax liabilities across all sales transactions.

### Handles Returns
- Links **return invoices** (e.g., credit notes) to their original sales invoices.
- Adjusts taxable amounts and VAT calculations to reflect returns, ensuring net figures align with KRA requirements.

### Automated CSV Export
- Generates structured **CSV files** formatted for direct upload to the KRA iTax VAT Returns form.
- Simplifies tax submission by providing pre-formatted data compliant with KRA’s VAT return specifications.

---

## Prerequisites

To use the Kenya Sales Tax Report effectively, ensure the following:

- **ERPNext Instance**: A working ERPNext setup (v13 or higher recommended) on Frappe Cloud or a self-hosted server.
- **CSF_KE App**: The [ERPNext Country Specific Functionality for Kenya (CSF_KE)](https://github.com/navariltd/navari_csf_ke) app must be installed to enable this report.
- **Sales Data**: Approved or submitted **Sales Invoices** must exist for the selected company and date range.
- **Tax Configuration**: 
  - **Item Tax Templates** must be defined in ERPNext (e.g., "VAT 16%", "Exempt", "Zero Rated").
  - VAT accounts must be linked to these templates under **Accounts > Tax Accounts**.
- **User Permissions**: Ensure your role has access to sales and tax reports in ERPNext.

---

## How to Use

Follow these steps to generate and utilize the Kenya Sales Tax Report in ERPNext.

### 1. Accessing the Report
- **Via Kenya Workspace**:  
  Navigate to the **Kenya Workspace** (available after installing CSF_KE). Locate and click **"Kenya Sales Tax Report"** under the accounting or tax reports section.
- **Via Awesome Search Bar**:  
  Type `"Kenya Sales Tax Report"` into the **Awesome Search Bar** at the top of the ERPNext interface and select it from the results.
- *Tip*: If the report isn’t visible, verify the CSF_KE app is installed and your user has appropriate permissions.

### 2. Filtering
Configure the report parameters to define the data scope:
- **Company (Required)**: Select the company for which the report is generated. This ensures data is isolated to the specified entity.
- **Date Range (Required)**:  
  - **From Date**: Start date of the period (e.g., "2025-01-01").
  - **To Date**: End date of the period (e.g., "2025-01-31").  
  - *Note*: Typically aligns with monthly or quarterly VAT filing periods.
- **Is Return (Optional)**: Toggle to include or exclude return invoices (e.g., credit notes) in the report.
- **Tax Template (Optional)**: Filter by a specific tax template (e.g., "VAT 16%") to analyze a subset of transactions.
- *Best Practice*: Use a monthly range for regular VAT submissions to KRA.

### 3. Viewing the Report
- After applying filters, click **"Generate"** or **"View Report"**.
- The report displays a **detailed tax summary** in a tabular format, grouped by tax categories (e.g., VAT 16%, Exempt), with columns for:
  - Supplier details (e.g., name, PIN if applicable).
  - Taxable value and VAT amount per invoice.
  - Totals per tax category and overall summary.

  ![Kenya Sales Tax Report](../images/kenya_sales_tax_report.png)  
  *Caption: Sample Kenya Sales Tax Report showing tax breakdown by category.*

### 4. Exporting to CSV
- Click **"Export CSVs"** to generate a tax-compliant CSV file.
- The system creates a structured file ready for KRA submission, including all required fields (e.g., invoice number, taxable amount, VAT).

  ![Export Kenya Sales Tax Report](../images/kenya_sales_tax_report_export.png)  
  *Caption: Exporting the report to CSV format.*

  ![Generated Files](../images/generated_sales_files.png)  
  *Caption: Generated CSV files ready for download.*

### 5. Downloading and Uploading
- Download the generated CSV file(s) from ERPNext.
- Log in to the **KRA iTax portal**, navigate to the VAT return section, and download the **VAT3 Return** file as part of your tax submission.
- Under the relevant sections upload the generated CSV file(s) from ERPNext.
- *Note*: Verify the file contents before uploading to ensure accuracy.

---

## Configuration

### Tax Template Setup
- Ensure **Item Tax Templates** are correctly configured in ERPNext:
  - Templates must include the exact phrases: **"VAT 16%"**, **"Exempt"**, or **"Zero Rated"** in their names for proper categorization.
  - Example: Create a template named "VAT 16%" linked to a 16% tax rate and a VAT account.
- Navigate to **Accounts > Item Tax Template** to set up or verify these templates.
- Assign templates to items or invoices in the **Item** or **Sales Invoice** DocTypes.

### Additional Settings
- **VAT Accounts**: Link tax templates to appropriate VAT liability accounts in **Accounts > Chart of Accounts**.
- **Invoice Status**: Only approved or submitted invoices are included; draft invoices are excluded.
- **Returns Linking**: Ensure return invoices (credit notes) reference their original sales invoices via the **"Against Sales Invoice"** field.

---

## Troubleshooting

- **Report Shows No Data**:  
  - Verify that approved/submitted **Sales Invoices** exist for the selected company and date range.
  - Check that tax templates are assigned to invoice items.
- **Incorrect Tax Amounts**:  
  - Confirm tax rates in **Item Tax Templates** match KRA standards (e.g., 16% for VAT).
  - Ensure invoice totals and tax calculations are correct in **Sales Invoices**.
- **CSV Export Fails**:  
  - Check ERPNext server logs for errors if the export button doesn’t respond.
- **Returns Not Reflected**:  
  - Verify that return invoices are linked to original sales invoices in ERPNext.

For additional support, refer to the [CSF_KE Documentation](https://github.com/navariltd/navari_csf_ke/wiki) or raise an issue on [GitHub](https://github.com/navariltd/navari_csf_ke/issues).

---

## Best Practices

- **Regular Reporting**: Generate the report monthly or quarterly to align with KRA VAT filing deadlines (typically the 20th of the following month).
- **Data Validation**: Cross-check taxable values and VAT totals against invoice records before exporting.
- **Backup**: Store exported CSV files and report screenshots as part of your tax compliance archive.
- **Audit Readiness**: Maintain consistent tax template naming and invoice documentation for easy audits.

---

## Integration Details

- **Data Sources**: Pulls from:
  - **Sales Invoices**: Approved/submitted invoices with tax details.
  - **Item Tax Templates**: Tax rates and categories.
  - **Credit Notes**: Returns linked to original invoices.
- **Dependencies**: Requires the CSF_KE app for Kenya-specific VAT logic and ERPNext’s accounting module.
- **Customization**: Developers can modify the report’s logic or CSV format by editing the Python/JS code in the CSF_KE app (see [GitHub repository](https://github.com/navariltd/navari_csf_ke)).

---

## Compliance Notes

- The report aligns with KRA’s VAT return requirements under the **Value Added Tax Act**.
- Ensure all taxable sales (VAT 16%) and exempt/zero-rated transactions are correctly classified to avoid penalties.
- CSV exports are formatted for direct upload to the **iTax portal**, but manual review is recommended to confirm compliance.

---