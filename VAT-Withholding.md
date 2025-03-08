# Importing Customer VAT Withholding from KRA to ERPNext

## Overview

The **VAT Withholding** document in ERPNext lets you bring VAT withholding data straight from the Kenya Revenue Authority (KRA) iTax portal into your system using the built-in Data Import tool. This simplifies tax reconciliation, keeps you compliant with Kenyan tax rules, and automates your financial entries—no more tedious manual work! Once imported, the data is stored as VAT Withholding records, and submitting them triggers automatic Journal Entries to keep your books in sync.

This feature, part of the [CSF_KE](https://github.com/navariltd/navari_csf_ke) app, is designed to save time, reduce errors, and make managing withheld VAT a breeze for your finance team.

---

## What It Does

This tool streamlines the process of handling VAT withheld from customers by:  
- Pulling data from iTax into ERPNext effortlessly.  
- Creating VAT Withholding records for review.  
- Automatically generating Journal Entries to update your accounts.  
- Linking everything together for easy tracking and reconciliation.

---

## How It Works: Step-by-Step

Here’s how to import and manage VAT Withholding data in ERPNext.

### 1. Get Your Data from iTax
- **Log In**: Sign into the KRA iTax portal with your credentials.  
- **Find the Certificate**: Go to the VAT Withholding section and locate your latest certificate.  
- **Export It**: Download the VAT Withholding Certificate as an Excel file.  
  - *Tip*: Save it somewhere easy to find, like your desktop, and name it clearly (e.g., `VAT_Withholding_Jan2025.xlsx`).  

### 2. Import the Data into ERPNext
- **Go to Data Import**: In ERPNext, navigate to the **Data Import** tool (search for it in the Awesome Search Bar at the top).  
- **Select the Doctype**: Choose **"VAT Withholding"** from the list of available Doctypes.  
- **Upload Your File**:  
  - Click **"Upload"** and select your Excel file from iTax, or  
  - Paste a link to a publicly accessible Google Sheet with the same data.  
- **Map the Columns**:  
  - ERPNext will show a preview of your file. Match the columns (e.g., "Customer Name", "Withheld Amount") to the VAT Withholding fields.  
  - If the column names match exactly, it’ll map automatically—otherwise, adjust them manually.  
- **Start the Import**: Hit **"Import"** to bring the data into ERPNext.  
  - *Note*: You’ll see a progress bar; wait until it finishes before moving on.  

   ![Data Import Tool](https://github.com/user-attachments/assets/vat_withholding_import.png)  
   *Caption: Importing VAT Withholding data using the Data Import tool.*

### 3. Review VAT Withholding Records
- **Check the Entries**: After importing, each row from your file becomes a new **VAT Withholding** record. Find them by searching for "VAT Withholding" in the Awesome Search Bar.  
- **Verify Details**: Open a record to review fields like:  
  - **Customer Name**: Who the VAT was withheld from.  
  - **KRA PIN**: The customer’s tax ID.  
  - **Withheld Amount**: The VAT amount withheld.  
  - **Date of Transaction**: When it happened.  
  - *Tip*: Double-check these against your iTax certificate to ensure accuracy.  

   ![VAT Withholding Record](https://github.com/user-attachments/assets/vat_withholding.png)  
   *Caption: A sample VAT Withholding record ready for review.*

### 4. Submit and Automate Journal Entries
- **Submit the Record**: Once you’re happy with a VAT Withholding entry, click **"Submit"**.  
- **What Happens Next**:  
    - A **Journal Entry** is created automatically.  
    - The withheld amount is credited to your company’s **Withholding VAT Payable Account**.  
    - The customer’s account is debited to reflect the transaction.  
    - The Journal Entry links back to the VAT Withholding record for reference.  
- **Review the Entry**: Search for "Journal Entry" in ERPNext to see the new posting and ensure it balances.
- **Note**: If the Withholding Amount is equal to the Invoice Outstanding amount then the payment is automatically allocated.

   ![Journal Entry](https://github.com/user-attachments/assets/journal_entry.png)  
   *Caption: An automated Journal Entry linked to a VAT Withholding record.*

---

## What You’ll Need

Before you start, make sure these are in place:  
- **ERPNext System**: An active ERPNext instance (version 13 or higher recommended), hosted on Frappe Cloud or your server.  
- **CSF_KE App**: The [CSF_KE](https://github.com/navariltd/navari_csf_ke) app installed to enable this feature.  
- **Company Setup**: A default **Withholding VAT Payable Account** defined in your **Company** settings (see below).  
- **iTax Access**: Your KRA iTax login details to download the certificate.  
- **Permissions**: Your ERPNext user role needs access to Data Import, VAT Withholding, and Journal Entry Doctypes.

---

## Setup Tips

- **Set Up Your Company**:  
  - Go to the **Company** settings in ERPNext.  
  - Add a default **Withholding VAT Payable Account** under the tax section (e.g., "VAT Payable - Withholding").  
  - This ensures the Journal Entry posts to the right place.  

   ![Company Settings](https://github.com/user-attachments/assets/vat_withholding_default_accounts.png)  
   *Caption: Setting the default VAT Withholding account in Company settings.*

- **Prepare Your Excel File**:  
  - Ensure the iTax Excel file has clear column headers (e.g., "PIN", "Amount").  
  - Remove extra rows or notes that might confuse the import.  
- **Test First**: Import a small batch (e.g., 2-3 rows) to confirm the mapping works before doing a full import.

---

## Benefits

- ✅ **Saves Time**: Automates VAT withholding entries, cutting down manual bookkeeping.  
- ✅ **Reduces Mistakes**: Imports data directly, avoiding errors from retyping.  
- ✅ **Keeps You Organized**: Links VAT records to Journal Entries for easy tracking.  
- ✅ **Simplifies Tax Work**: Matches ERPNext with iTax for smoother reconciliation.

---

## Troubleshooting

- **Import Fails?**  
  - Check the Excel file format—ensure it’s not corrupted or password-protected.  
  - Verify column mappings match the VAT Withholding fields.  
- **No Journal Entry Created?**  
  - Confirm the record was submitted (not just saved).  
  - Ensure the **Withholding VAT Payable Account** is set in your Company settings.  
- **Customer Not Found?**  
  - Make sure the customer exists in ERPNext with a PIN.  
  - Add missing customers via the **Customer** Doctype before importing.  
- **Permission Issues?**  
  - Ask your admin to grant access to the Data Import and VAT Withholding Doctypes.  

For more help, check the [CSF_KE Documentation](https://github.com/navariltd/navari_csf_ke/wiki) or report issues on [GitHub](https://github.com/navariltd/navari_csf_ke/issues).

---

## Best Practices

- **Regular Imports**: Import VAT data monthly after downloading from iTax to stay current.  
- **Validate Data**: Cross-check imported amounts with your iTax certificate before submitting.  
- **Keep Records**: Save both the original Excel file and exported Journal Entries for audits.  
- **Train Your Team**: Show your finance staff how to use this feature for consistency.  

---

## How It’s Built

- **Company Enhancements**: Added a field for the default **Withholding VAT Payable Account** to streamline postings.  
- **VAT Withholding Doctype**: A new, submittable record type with fields like:  
  - Customer Name  
  - KRA PIN  
  - Withheld Amount  
  - Date of Transaction  
  - Journal Entry Link  
- **Automation Script**: A custom `on_submit` script triggers the Journal Entry, crediting the VAT payable account and debiting the customer account.  
- **Integration**: Ties into ERPNext’s **Data Import** tool and **Accounts** module for seamless operation.

---

## Additional Notes

- **File Formats**: Supports Excel (.xlsx) and Google Sheets (public links). CSV isn’t directly supported by iTax exports but can be converted if needed.  
- **Compliance**: Ensures VAT withholding aligns with KRA requirements, but always verify totals against iTax for submission.  
- **Customization**: Developers can tweak the import logic or Journal Entry rules by editing the CSF_KE app—see the [GitHub repository](https://github.com/navariltd/navari_csf_ke).  

---

⏮️ [TIMs Integration Support](https://github.com/navariltd/navari_csf_ke/wiki/TIMs-Integration-Support) ⏭️ [Home](https://github.com/navariltd/navari_csf_ke/wiki/)