# Kenya Purchase Tax Report

## Overview

The **Kenya Purchase Tax Report** is a custom report tailored for Kenyan businesses to generate **VAT-compliant summaries** of purchase transactions. It extracts data from purchase invoices—including supplier details, taxable amounts, and invoice returns—and provides an automated **CSV export** for easy submission to the Kenya Revenue Authority (KRA). This tool simplifies VAT input tax reporting by categorizing taxes, adjusting for returns, and ensuring compliance-ready data.

Built into ERPNext, it leverages the buying and accounting modules to automate VAT tracking and reporting for KRA compliance.

---

## What It Offers

- **Date & Company Filters**: Targets **approved** purchase invoices for a specific period and company.  
- **Tax Categories**: Groups invoices by tax types like "VAT 16%", "Exempt", and "Zero Rated".  
- **Tax Breakdown**: Shows **taxable value** and **VAT amounts** per supplier.  
- **Return Adjustments**: Links returns (e.g., debit notes) to original purchases for accurate net figures.  
- **CSV Export**: Produces KRA-ready CSV files for seamless VAT return uploads.  

---

## What You’ll Need

- **ERPNext System**: An active ERPNext instance (version 13 or higher recommended), hosted on Frappe Cloud or your server.  
- **CSF_KE App**: The [CSF_KE](https://github.com/navariltd/navari_csf_ke) app installed.  
- **Purchase Invoices**: Approved invoices in **Buying > Purchase Invoices** for the reporting period.  
- **Tax Setup**:  
  - **Item Tax Templates** defined (e.g., "VAT 16%", "Exempt", "Zero Rated") in **Accounts > Item Tax Template**.  
  - VAT accounts linked in **Accounts > Tax Accounts**.  
- **Permissions**: Access to the Kenya Purchase Tax Report and Purchase Invoice data.

---

## How to Use It

Here’s how to generate and submit the report in ERPNext.

### 1. Access the Report
- **From Kenya Workspace**: Go to **Kenya Workspace** (available with CSF_KE), then find **"Kenya Purchase Tax Report"** under accounting or tax reports.  
- **Using Search**: Type `"Kenya Purchase Tax Report"` into the **Awesome Search Bar** and select it.  
- *Tip*: If it’s missing, confirm CSF_KE is installed and your role has access.

### 2. Set Your Filters
- **Company (Required)**: Select the company you’re reporting for.  
- **Date Range (Required)**:  
  - **From Date**: Start of the period (e.g., "2025-01-01").  
  - **To Date**: End of the period (e.g., "2025-01-31").  
- **Is Return (Optional)**: Check to focus on return invoices only, or leave unchecked for all purchases.  
- **Tax Template (Optional)**: Filter by a specific tax type (e.g., "VAT 16%").  
- *Note*: Use a monthly range (e.g., January 1–31) to align with KRA’s VAT filing cycle.

   ![Kenya Purchase Tax Report](https://github.com/user-attachments/assets/kenya_purchase_tax_report.png)  
   *Caption: Configuring filters for the report.*

### 3. View the Summary
- **Run It**: Click **"Generate"** or **"View Report"** after filtering.  
- **What You’ll See**: A table grouped by tax categories (e.g., VAT 16%, Exempt), with:  
  - Supplier details (e.g., name, PIN if available).  
  - Taxable value per invoice.  
  - VAT amounts per tax type.  
  - Returns adjusted against original purchases.  
  - Totals for each category and overall.

### 4. Export to CSV
- **Generate Files**: Click **"Export CSVs"** to create KRA-compliant CSV files.  
- **Output**: Structured files ready for iTax upload, including all required fields.

   ![Export Button](https://github.com/user-attachments/assets/kenya_purchase_tax_report_export.png)  
   *Caption: Exporting the report to CSV.*

   ![Generated Files](https://github.com/user-attachments/assets/generated_purchase_files.png)  
   *Caption: Sample CSV files ready for download.*

### 5. Submit to KRA
- **Download**: Save the CSV files to your computer.  
- **Upload**: Log into the **KRA iTax portal**, go to the VAT return section, download the **VAT3 Return** file, and upload the generated CSV(s) under the relevant sections (e.g., input tax).  
- *Tip*: Review the file contents before uploading to ensure accuracy.

---

## Configuration Tips

- **Set Up Tax Templates**:  
  - In **Accounts > Item Tax Template**, create templates with names including:  
    - "VAT 16%" for standard taxable purchases.  
    - "Exempt" for non-taxable purchases.  
    - "Zero Rated" for 0% tax purchases.  
  - Link each to a VAT account in **Accounts > Chart of Accounts**.  
- **Link to Invoices**: Assign these templates to items or invoices in **Stock > Items** or **Purchase Invoices**.  
- **Handle Returns**: Ensure debit notes reference original invoices via the **"Against Purchase Invoice"** field.  
- **Test Setup**: Run the report for a short period (e.g., one week) to verify tax categories.

---

## Benefits

- ✅ **KRA Compliance**: Delivers VAT input summaries formatted for iTax.  
- ✅ **Clear Breakdown**: Shows tax details by supplier and category.  
- ✅ **Return Accuracy**: Adjusts for returns automatically.  
- ✅ **Efficiency**: Saves time with pre-formatted CSV exports.  

---

## Troubleshooting

- **No Data in Report?**  
  - Confirm approved Purchase Invoices exist for the date range and company.  
  - Check that tax templates are applied to invoice items.  
- **Tax Categories Missing?**  
  - Ensure templates include "VAT 16%", "Exempt", or "Zero Rated" in their names.  
- **CSV Not Generating?**  
  - Verify server permissions and check ERPNext logs for errors.  
- **Returns Not Showing?**  
  - Ensure debit notes are linked to original invoices in ERPNext.  

For more help, see the [CSF_KE Documentation](https://github.com/navariltd/navari_csf_ke/wiki) or report issues on [GitHub](https://github.com/navariltd/navari_csf_ke/issues).

---

## Best Practices

- **Monthly Routine**: Run the report after each month’s purchases close to meet KRA deadlines (typically the 20th of the next month).  
- **Double-Check**: Compare totals with invoice records before exporting.  
- **Save Files**: Keep CSV exports and report screenshots for tax records.  
- **Standardize Naming**: Use consistent tax template names (e.g., "VAT 16% - Supplies") for clarity.

---

## How It’s Built

- **Data Source**: Extracts from **Purchase Invoices** and linked **Debit Notes** in ERPNext’s Buying module.  
- **Tax Logic**: Groups by **Item Tax Templates** and calculates VAT per KRA rules.  
- **CSV Output**: Custom export logic in CSF_KE formats data for iTax compatibility.  
- **Dependencies**: Relies on CSF_KE and ERPNext’s accounting features.

---

## Compliance Notes

- **VAT Act**: Aligns with KRA’s requirements for input tax under the **Value Added Tax Act**.  
- **Accuracy**: Correctly classify taxable, exempt, and zero-rated purchases to avoid penalties.  
- **Submission**: CSV files are iTax-ready, but manual review ensures full compliance.

---

## Additional Notes

- **Scope**: Covers purchase VAT—combine with sales tax reports for a complete VAT return.  
- **Currency**: Uses the company’s default (e.g., "KES") unless specified.  
- **Customization**: Developers can tweak tax logic or CSV structure in CSF_KE—see the [GitHub repository](https://github.com/navariltd/navari_csf_ke).  

---

⏮️ [Kenya Sales Tax Report](https://github.com/navariltd/navari_csf_ke/wiki/Kenya-Sales-Tax-Report) ⏭️ [TIMs Integration Support](https://github.com/navariltd/navari_csf_ke/wiki/TIMs-Integration-Support)