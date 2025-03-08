# Kenya Sales Tax Report

## Overview

The **Kenya Sales Tax Report** is a custom report designed to help Kenyan businesses create **VAT-compliant summaries** of sales transactions. It pulls data from sales invoices—capturing customer details, taxable amounts, and invoice returns—and offers an automated **CSV export** for seamless submission to the Kenya Revenue Authority (KRA). This report simplifies VAT reporting by organizing taxes, adjusting for returns, and ensuring accuracy, making it a key asset for tax compliance.

Built into ERPNext, it leverages the accounting and sales modules to streamline VAT calculations and reporting for KRA compliance.

---

## What It Offers

- **Date & Company Filters**: Targets **approved/submitted** sales invoices for a specific period and company.  
- **Tax Categories**: Groups invoices by tax types like "VAT 16%", "Exempt", and "Zero Rated".  
- **Tax Breakdown**: Shows **taxable value** and **VAT amounts** per invoice or customer.  
- **Return Adjustments**: Links returns (e.g., credit notes) to original sales for accurate net figures.  
- **CSV Export**: Produces KRA-ready CSV files for easy VAT return uploads.  

---

## What You’ll Need

- **ERPNext System**: An active ERPNext instance (version 13 or higher recommended), hosted on Frappe Cloud or your server.  
- **CSF_KE App**: The [CSF_KE](https://github.com/navariltd/navari_csf_ke) app installed.  
- **Sales Invoices**: Approved/submitted invoices in **Selling > Sales Invoices** for the reporting period.  
- **Tax Setup**:  
  - **Item Tax Templates** defined (e.g., "VAT 16%", "Exempt", "Zero Rated") in **Accounts > Item Tax Template**.  
  - VAT accounts linked in **Accounts > Tax Accounts**.  
- **Permissions**: Access to the Kenya Sales Tax Report and Sales Invoice data.

---

## How to Use It

Here’s how to generate and submit the report in ERPNext.

### 1. Access the Report
- **From Kenya Workspace**: Go to **Kenya Workspace** (available with CSF_KE), then find **"Kenya Sales Tax Report"** under accounting or tax reports.  
- **Using Search**: Type `"Kenya Sales Tax Report"` into the **Awesome Search Bar** and select it.  
- *Tip*: If it’s not showing, check CSF_KE installation and your permissions.

### 2. Set Your Filters
- **Company (Required)**: Pick the company you’re reporting for.  
- **Date Range (Required)**:  
  - **From Date**: Start of the period (e.g., "2025-01-01").  
  - **To Date**: End of the period (e.g., "2025-01-31").  
- **Is Return (Optional)**: Check to focus on return invoices only, or leave unchecked for all sales.  
- **Tax Template (Optional)**: Filter by a specific tax type (e.g., "VAT 16%").  
- *Note*: Use a monthly range (e.g., January 1–31) to match KRA’s VAT filing cycle.

   ![Kenya Sales Tax Report](https://github.com/user-attachments/assets/kenya_sales_tax_report.png)  
   *Caption: Configuring filters for the report.*

### 3. View the Summary
- **Run It**: Click **"Generate"** or **"View Report"** after filtering.  
- **What You’ll See**: A table grouped by tax categories (e.g., VAT 16%, Exempt), with:  
  - Customer details (e.g., name, PIN if available).  
  - Taxable value per invoice.  
  - VAT amounts per tax type.  
  - Returns adjusted against original sales.  
  - Totals for each category and overall.

### 4. Export to CSV
- **Generate Files**: Click **"Export CSVs"** to create KRA-compliant CSV files.  
- **Output**: Structured files ready for iTax upload, including all required fields.

   ![Export Button](https://github.com/user-attachments/assets/kenya_sales_tax_report_export.png)  
   *Caption: Exporting the report to CSV.*

   ![Generated Files](https://github.com/user-attachments/assets/generated_sales_files.png)  
   *Caption: Sample CSV files ready for download.*

### 5. Submit to KRA
- **Download**: Save the CSV files to your computer.  
- **Upload**: Log into the **KRA iTax portal**, go to the VAT return section, download the **VAT3 Return** file, and upload the generated CSV(s) under the relevant sections.  
- *Tip*: Review the file contents before uploading to ensure accuracy.

---

## Configuration Tips

- **Set Up Tax Templates**:  
  - In **Accounts > Item Tax Template**, create templates with names including:  
    - "VAT 16%" for standard taxable items.  
    - "Exempt" for non-taxable items.  
    - "Zero Rated" for 0% tax items (e.g., exports).  
  - Link each to a VAT account in **Accounts > Chart of Accounts**.  
- **Link to Invoices**: Assign these templates to items in **Stock > Items**.  
- **Handle Returns**: Ensure credit notes reference original invoices via the **"Return Against"** field.  
- **Test Setup**: Run the report for a small date range (e.g., one week) to verify tax categories.

---

## Benefits

- ✅ **KRA Compliance**: Delivers VAT summaries formatted for iTax.  
- ✅ **Clear Breakdown**: Shows tax details by customer and category.  
- ✅ **Return Accuracy**: Adjusts for returns automatically.  
- ✅ **Efficiency**: Saves time with pre-formatted CSV exports.  

---

## Troubleshooting

- **No Data in Report?**  
  - Confirm approved/submitted Sales Invoices exist for the date range and company.  
  - Check that tax templates are applied to invoice items.  
- **Tax Categories Missing?**  
  - Ensure templates include "VAT 16%", "Exempt", or "Zero Rated" in their names.  
- **CSV Not Generating?**  
  - Verify server permissions and check ERPNext logs for errors.  
- **Returns Not Showing?**  
  - Ensure credit notes are linked to original invoices in ERPNext.  

For more help, see the [CSF_KE Documentation](https://github.com/navariltd/navari_csf_ke/wiki) or report issues on [GitHub](https://github.com/navariltd/navari_csf_ke/issues).

---

## Best Practices

- **Monthly Routine**: Run the report after each month’s sales close to meet KRA deadlines (typically the 20th of the next month).  
- **Double-Check**: Compare totals with invoice records before exporting.  
- **Save Files**: Keep CSV exports and report screenshots for tax records.  
- **Standardize Naming**: Use consistent tax template names (e.g., "VAT 16% - Goods") for clarity.

---

## How It’s Built

- **Data Source**: Extracts from **Sales Invoices** and linked **Credit Notes** in ERPNext’s Selling module.  
- **Tax Logic**: Groups by **Item Tax Templates** and calculates VAT per KRA rules.  
- **CSV Output**: Custom export logic in CSF_KE formats data for iTax compatibility.  
- **Dependencies**: Relies on CSF_KE and ERPNext’s accounting features.

---

## Compliance Notes

- **VAT Act**: Aligns with KRA’s requirements under the **Value Added Tax Act**.  
- **Accuracy**: Correctly classify taxable, exempt, and zero-rated sales to avoid penalties.  
- **Submission**: CSV files are iTax-ready, but manual review ensures full compliance.

---

## Additional Notes

- **Scope**: Covers sales VAT—combine with purchase tax reports for a complete VAT return.  
- **Currency**: Uses the company’s default (e.g., "KES") unless specified.  
- **Customization**: Developers can tweak tax logic or CSV structure in CSF_KE—see the [GitHub repository](https://github.com/navariltd/navari_csf_ke).  

---

⏮️ [Kenya Sales Tax Report](https://github.com/navariltd/navari_csf_ke/wiki/Kenya-Sales-Tax-Report) ⏭️ [Kenya Purchase Tax Report](https://github.com/navariltd/navari_csf_ke/wiki/Kenya-Purchase-Tax-Report)
