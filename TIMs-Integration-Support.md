# TIMs Integration Support in ERPNext

## Overview

This feature enhances ERPNext by adding tools to support Kenya’s Tax Invoice Management System (TIMs) requirements, making it easier to integrate with external TIMs solutions. It introduces custom fields to the **Sales Invoice** Doctype, a new **TIMs HSCode** Doctype for tax classification, and dynamic filtering for accurate tax mapping. While [CSF_KE](https://github.com/navariltd/navari_csf_ke) doesn’t directly integrate TIMs, it provides the foundation for seamless compatibility with TIMs applications, such as the [Cecypo TIMs Parser](https://docs.cecypo.tech/s/kb/doc/tims-parser-Nni9r8JcjX), through our partnership with Cecypo.

---

## What It Offers

### 1. Custom Fields in Sales Invoice
To support TIMs compliance, these fields are added to the **Sales Invoice** Doctype:  

| Field Name           | Type | Description                                   |
|----------------------|------|-----------------------------------------------|
| `etr_serial_number`  | Data | Stores the unique TIMs ETR serial number.     |
| `cu_invoice_date`    | Date | Records the invoice date as per TIMs.         |
| `etr_invoice_number` | Data | Holds the TIMs-assigned invoice number.       |
| `cu_link`            | URL  | Provides a link to verify the invoice on KRA. |

### 2. New Doctype: TIMs HSCode
The **TIMs HSCode** Doctype lets you manage tax classifications for items:  
- **Key Fields**:  
  - **Item Tax**: Links to the applicable tax template.  
  - **Description**: Adds details about the HS code (e.g., "VAT 16% - Electronics").  
- **Purpose**: Ensures items are tagged with the right tax codes for TIMs reporting.

### 3. Enhanced Item Tax Table
New fields in the **Item Tax** child table of the Item and Item Group Doctypes:  

| Field Name    | Type       | Description                                  |
|---------------|------------|----------------------------------------------|
| `tims_hscode` | Link       | Connects to the TIMs HSCode Doctype.         |

### 4. Dynamic Filtering
- **What It Does**: Filters the `tims_hscode` field to show only HS codes matching the selected **Item Tax Template**.  
- **Why It Helps**: Prevents errors by ensuring the right tax code is picked every time.

### 5. Support for TIMs Parser (via Cecypo)
- We partner with [Cecypo](https://docs.cecypo.tech/s/kb/doc/erpnext-O7U5xeE9DN) to provide a TIMs Parser that:  
  - Extracts TIMs data (e.g., serial numbers, dates).  
  - Validates invoices and generates verification links.  
  - Syncs with KRA requirements.  
- ERPNext provides the structure; Cecypo handles the integration.

---

## What You’ll Need

- **ERPNext System**: An active ERPNext instance (version 13 or higher recommended).  
- **CSF_KE App**: The [ERPNext Country Specific Functionality for Kenya (CSF_KE)](https://github.com/navariltd/navari_csf_ke) app installed.  
- **Cecypo TIMs Parser**: Contact Cecypo to set up their parser for full TIMs integration.  
- **Tax Templates**: Configured in **Accounts > Taxes and Charges Template**.  
- **Permissions**: Access to Sales Invoice, TIMs HSCode, and Item Doctypes.

---

## How to Set It Up

Here’s how to prepare ERPNext for TIMs integration.

### 1. Configure TIMs HSCode
- **Add Codes**: Go to **TIMs HSCode** (search for it in the Awesome Search Bar).  
  - Create new entries with:  
    - **Item Tax**: Link to a tax template (e.g., "VAT 16%").  
    - **Description**: Add a note (e.g., "Standard Rate Goods").  
  - Or update existing codes with correct tax mappings.  
- **Bulk Option**: Use the **Data Import** tool to upload multiple HS codes from an Excel file.  

### 2. Check Sales Invoice Fields
- **Verify Fields**: Open a **Sales Invoice** (under **Selling > Sales Invoice**).  
  - Ensure the TIMs fields (`etr_serial_number`, `cu_invoice_date`, etc.) are visible.  
  - If not, contact your admin to enable them via **Customize Form**.  

### 3. Link HS Codes to Items
- **Update Items**: Go to **Stock > Items**, select an item, and in the **Taxes** table:  
  - Pick an **Item Tax Template**.  
  - Choose a matching `tims_hscode` from the filtered list.  
- *Tip*: Test with one item first to confirm the filter works.

### 4. Partner with Cecypo for TIMs Parser
- **Get Started**: Visit [Cecypo’s TIMs Integration Guide](https://docs.cecypo.tech/s/kb/doc/erpnext-O7U5xeE9DN) for setup details.  
- **What They Do**: Cecypo’s parser connects ERPNext to TIMs, filling in the custom fields and ensuring KRA compliance.  

---

## How to Use It

### Creating a TIMs-Ready Invoice
1. **Start an Invoice**: Create a new **Sales Invoice** in ERPNext.  
2. **Add Items**: Select items with configured tax templates and HS codes.  
3. **Check TIMs Fields**: If using Cecypo’s parser, these will auto-populate after integration:  
   - `etr_serial_number`  
   - `cu_invoice_date`  
   - `etr_invoice_number`  
   - `cu_link`  
4. **Submit**: Save and submit the invoice—TIMs data will sync via the parser.  

   ![Sales Invoice](https://github.com/user-attachments/assets/sample_sales_invoice.png)  
   *Caption: A Sales Invoice with TIMs fields populated (sample placeholder—replace with actual screenshot if available).*

### Verifying an Invoice
- **Use the Link**: Click the `cu_link` field to check the invoice on the KRA portal (requires parser setup).  

---

## Benefits

- ✅ **Supports Compliance**: Prepares invoices for TIMs with KRA-required fields.  
- ✅ **Improves Accuracy**: Links HS codes to taxes for precise classification.  
- ✅ **Eases Integration**: Works with Cecypo’s parser for smooth TIMs processing.  
- ✅ **Saves Time**: Reduces manual tax mapping efforts.  

---

## Setup Tips

- **Start Small**: Add a few HS codes and test them on sample invoices first.  
- **Match Tax Templates**: Ensure every HS code aligns with an existing **Item Tax Template** in ERPNext.  
- **Coordinate with Cecypo**: Plan the parser setup early to avoid delays in live TIMs use.  
- **Keep Codes Updated**: Review HS codes periodically to reflect KRA changes.  

---

## Troubleshooting

- **TIMs Fields Empty?**  
  - Confirm Cecypo’s parser is installed and active—ERPNext only provides the fields, not the data.  
- **HS Code Not Showing?**  
  - Check the Item Tax Template matches the HS code’s tax setting.  
  - Ensure the `tims_hscode` field is enabled in the Item form.  
- **Parser Issues?**  
  - Contact [Cecypo support](mailto:support@cecypo.tech) or via their [documentation](https://docs.cecypo.tech/s/kb/doc/tims-parser-Nni9r8JcjX).  
- **Permission Problems?**  
  - Ask your admin to grant access to TIMs HSCode and Sales Invoice edits.  

For more help, see the [CSF_KE Documentation](https://github.com/navariltd/navari_csf_ke/wiki) or report issues on [GitHub](https://github.com/navariltd/navari_csf_ke/issues).

---

## Best Practices

- **Test Regularly**: Create test invoices monthly to ensure TIMs readiness.  
- **Document Setup**: Note which HS codes match which items for audits.  
- **Stay in Sync**: Work closely with Cecypo to keep the parser aligned with ERPNext updates.  

---

## How It’s Built

- **Sales Invoice Fields**: Custom fields added via CSF_KE to capture TIMs data.  
- **TIMs HSCode Doctype**: A new Doctype for storing and linking tax codes.  
- **Dynamic Filtering**: Scripted logic filters HS codes by tax template in the Item Tax table.  
- **Cecypo Partnership**: Relies on Cecypo’s external parser for TIMs connectivity—ERPNext facilitates the structure.  

---

## Additional Notes

- **Compliance**: Ensures invoices meet KRA standards when paired with a TIMs solution.  
- **Customization**: Developers can tweak fields or filters in CSF_KE—see the [GitHub repository](https://github.com/navariltd/navari_csf_ke).  

---

⏮️ [Kenya Purchase Tax Report](https://github.com/navariltd/navari_csf_ke/wiki/Kenya-Purchase-Tax-Report) ⏭️ [VAT Withholding](https://github.com/navariltd/navari_csf_ke/wiki/VAT-Withholding)
