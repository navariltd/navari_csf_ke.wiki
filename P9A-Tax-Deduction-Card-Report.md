# P9A Tax Deduction Card Report

## Overview

The **P9A Tax Deduction Card Report** is a vital payroll report for businesses in Kenya, required by the Kenya Revenue Authority (KRA). It summarizes an employee’s income, deductions, and tax obligations for a fiscal year under the Pay As You Earn (PAYE) system, making annual tax filing straightforward. This report pulls data from your payroll records in ERPNext, calculates key figures like retirement contributions and taxable income, and organizes everything into a clear, KRA-compliant format for each employee.

Designed for Kenyan businesses using ERPNext, this tool automates the process, ensuring accuracy and saving you time by reducing manual work.

---

## What It Offers

### All the Details You Need
The report includes everything KRA requires for the P9A Tax Deduction Card, such as:  
- ✅ **Basic Salary**: The employee’s core pay before extras or deductions.  
- ✅ **Benefits (Cash and Non-Cash)**: Covers allowances (like transport) and perks (like a company car).  
- ✅ **Value of Quarters**: The value of housing provided by the employer, if applicable.  
- ✅ **Total Gross Pay**: Adds up salary, benefits, and quarters.  
- ✅ **Retirement Contributions**:  
  - **E1**: Employee contributions to schemes like NSSF.  
  - **E2**: Employer contributions to the same scheme.  
  - **E3**: Total allowed contributions (capped by KRA rules).  
- ✅ **Owner Occupied Interest**: Mortgage interest for employee-owned homes, deductible within KRA limits.  
- ✅ **Retirement and Interest Relief**: Combined relief amount for tax calculations.  
- ✅ **Chargeable Pay**: Income subject to tax after reliefs.  
- ✅ **Tax Charged**: Total tax before reliefs.  
- ✅ **Personal Relief**: Standard relief for all employees (e.g., KES 28,800 per year as of 2025).  
- ✅ **Insurance Relief**: Relief for qualifying insurance premiums.  
- ✅ **PAYE Tax**: Final tax deducted after all reliefs.

### Flexible Filtering
- Pick any fiscal year (e.g., 2024 or 2025) to generate the report.  
- Access past data easily for audits or late filings.

### Company-Specific Reports
- Works with multi-company setups in ERPNext.  
- Filter by a specific company—perfect if you manage multiple entities in Kenya.

### Currency Options
- Defaults to Kenyan Shillings (KES), but supports other currencies if needed.  
- Converts amounts automatically using exchange rates set in ERPNext.  
- Great for international staff or multi-currency payrolls.

### Month-by-Month View
- Breaks down earnings, deductions, and taxes for each month of the year.  
- Makes it easy to check and audit the totals.

### Built for ERPNext
- Ties seamlessly into ERPNext’s **Payroll Module**.  
- Pulls data from **Salary Slips** and **Salary Components** for consistency.  
- Uses your existing tax and relief settings for automatic calculations.

---

## What You’ll Need

Before generating the report, ensure these are set up:  
- **ERPNext System**: A working ERPNext instance (version 13 or higher recommended), hosted on Frappe Cloud or your own server.  
- **Frappe HR App**: The [Frappe HR app](https://frappecloud.com/marketplace/apps/hrms) must be installed for payroll features.  
- **CSF_KE App**: The [ERPNext Country Specific Functionality for Kenya (CSF_KE)](https://github.com/navariltd/navari_csf_ke) app must be active to enable this report.  
- **Payroll Records**: Approved Salary Slips for the employees and year you’re reporting on.  
- **Tax Settings**: PAYE tax rates, personal relief, and other statutory rules configured in **Payroll Settings**.

---

## How to Generate the Report

Here’s how to create and use the P9A Tax Deduction Card Report in ERPNext.

### 1. Find the Report
- **From the Kenya Workspace**:  
  After installing CSF_KE, go to the **Kenya Workspace** in ERPNext. Look for **"P9A Tax Deduction Card Report"** under payroll or reports and click it.  

   ![Kenya Workspace](https://github.com/user-attachments/assets/3a1bd7fc-09ea-40a6-bf57-520edcbef712)  

- **Using the Search Bar**:  
  Type `"P9A Tax Deduction Card Report"` into the Awesome Search Bar at the top and select it.  
- *Tip*: Save it as a favorite for quick access if you use it often.

### 2. Set Your Filters
Adjust these options to get the right data:  
- **Fiscal Year (Required)**: Choose the year (e.g., "2024-2025")—it follows Kenya’s January-to-December tax calendar.  
- **Company (Required)**: Select the company you’re reporting for, especially useful in multi-company setups.  
- **Employee (Required)**: Pick the employee by name or ID for an individual report.  
- **Currency (Optional)**: Defaults to KES; change it if needed and update exchange rates in **Accounts > Currency Exchange**.  
- *Note*: Fill in all required fields to generate the report.  

   ![Filter Options](https://github.com/user-attachments/assets/9d716dd5-762e-49da-83dc-baa54a116163)  

### 3. View and Export
- Click **"Generate"** or **"View Report"** after setting filters.  
- The report appears as a table with:  
  - Monthly columns (January to December).  
  - Rows for P9A categories (e.g., Basic Salary, PAYE Tax).  
  - Yearly totals at the end.  
- Export it as a PDF or Excel file for KRA submission or employee records.  

   ![P9A Report Sample](https://github.com/user-attachments/assets/2a3e0258-101c-48a8-9846-2b87409e658b)  
   *Caption: A sample P9A report showing monthly and annual figures.*

---

## Setup Tips

- **Map Salary Components**:  
  Link your salary components (e.g., Basic Salary, PAYE) to the right **P9A Tax Deduction Card Type** in the Salary Component settings. See the [Salary Component Mapping Guide](https://github.com/navariltd/navari_csf_ke/wiki/P9A-Tax-Deduction-Card-Setup) for help.  
- **Check Reliefs**:  
  Ensure personal and insurance relief amounts in **Payroll Settings** match current KRA rules.  
- **Update Currencies**:  
  If using a currency other than KES, keep exchange rates current in **Accounts > Currency Exchange**.

---

## Troubleshooting

- **No Data Showing?**  
  - Confirm Salary Slips exist for the employee and year.  
  - Check if components are mapped to P9A fields correctly.  
- **Tax Numbers Off?**  
  - Recalculate Salary Slips if settings changed after they were made.  
- **Currency Problems?**  
  - Verify the currency’s exchange rate is set for the year.  
- **Can’t Access the Report?**  
  - Ensure CSF_KE is installed and your user has payroll report permissions.  

Need more help? Check the [CSF_KE Documentation](https://github.com/navariltd/navari_csf_ke/wiki) or report issues on [GitHub](https://github.com/navariltd/navari_csf_ke/issues).

---

## Best Practices

- **Stay Current**: Update payroll settings yearly to reflect KRA changes.  
- **Verify Data**: Match report totals with Salary Slips before submitting.  
- **Save Copies**: Keep exported P9A reports for your tax records.  
- **Support Employees**: Share P9A forms with staff promptly for their tax filings.

---

## How It Works With ERPNext

- **Data Pulled From**:  
  - **Salary Slips**: Monthly payroll details.  
  - **Salary Components**: Your earnings and deductions setup.  
  - **Employee Records**: Personal and tax info.  
- **Requires**: CSF_KE for Kenya-specific features and Frappe HR for payroll basics.  
- **Customization**: Developers can tweak the report’s code in the CSF_KE app—see the [GitHub repository](https://github.com/navariltd/navari_csf_ke).

---

⏮️ [P9A Tax Deduction Card Setup](https://github.com/navariltd/navari_csf_ke/wiki/P9A-Tax-Deduction-Card-Setup) ⏭️ [P10A Payroll Tax Report](https://github.com/navariltd/navari_csf_ke/wiki/P10A-Payroll-Tax-Report)
