# P10A Payroll Tax Report

## Overview

The **P10A Payroll Tax Report** is an essential tool for employers in Kenya, helping you prepare monthly payroll tax data for the Kenya Revenue Authority (KRA). This report pulls key details—like Basic Salary, Allowances, Overtime, and PAYE—from your employees’ **Salary Slips** over a specific period and organizes it into a neat, employee-by-employee table. It’s a must for tracking payroll taxes, staying compliant with Kenyan tax laws, and meeting your obligations under the Income Tax Act.

Built into ERPNext through the [CSF_KE](https://github.com/navariltd/navari_csf_ke) app, this report automates the process, making tax reporting accurate and efficient with less manual work.

---

## What It Offers

### Key Payroll Data
The report includes all the payroll tax details KRA requires, such as:  
- ✅ **PIN of Employee**: The employee’s KRA Personal Identification Number (PIN) for tax tracking.  
- ✅ **Employee Name**: Full name for easy identification.  
- ✅ **Basic Salary**: Monthly pay before extras or deductions.  
- ✅ **Housing Allowance**: Cash provided for housing, if applicable.  
- ✅ **Transport Allowance**: Commuting allowance, taxable per KRA rules.  
- ✅ **Leave Pay**: Earnings for unused or accrued leave.  
- ✅ **Overtime**: Extra pay for additional work hours.  
- ✅ **Lump Sum Payment**: One-off payments like bonuses or gratuity, taxed accordingly.  
- ✅ **PAYE**: The Pay As You Earn tax deducted from taxable income.

### Company Filtering
- Works with multiple companies in ERPNext.  
- Lets you focus the report on a single company—great if you manage payroll for different entities.

### Date Range Options
- Choose a custom period (e.g., "2025-01-01" to "2025-01-31") to match your payroll cycle, usually a month.  
- Aligns with KRA’s monthly filing deadlines for flexibility.

### Employee-Specific View
- Optionally zoom in on one employee’s data.  
- Handy for checking individual records or sharing specific breakdowns.

### Summarized Totals
- Adds up earnings and deductions per employee over the chosen period.  
- Provides company-wide totals (e.g., total PAYE) for quick tax reporting.

---

## What You’ll Need

Before running the report, ensure these are ready:  
- **ERPNext System**: An active ERPNext setup (version 13 or higher recommended), hosted on Frappe Cloud or your server.  
- **Frappe HR App**: The [Frappe HR app](https://frappecloud.com/marketplace/apps/hrms) must be installed for payroll features.  
- **CSF_KE App**: The [ERPNext Country Specific Functionality for Kenya (CSF_KE)](https://github.com/navariltd/navari_csf_ke) app must be active to enable this report.  
- **Payroll Records**: Approved **Salary Slips** for the period and employees you’re reporting on.  
- **Tax Setup**: PAYE and salary components properly configured in **Payroll Settings**.

---

## How to Generate the Report

Here’s how to create and use the P10A Payroll Tax Report in ERPNext.

### 1. Locate the Report
- **From the Kenya Workspace**:  
  With CSF_KE installed, go to the **Kenya Workspace** in ERPNext. Find **"P10A Tax Report"** (or "P10 Tax Report" depending on updates) under payroll or reports and click it.  

   ![Kenya Workspace](https://github.com/user-attachments/assets/c676e968-f85d-446e-9b04-8418ddcbf213)  

- **Using the Search Bar**:  
  Type `"P10A Tax Report"` or `"P10 Tax Report"` into the **Awesome Search Bar** at the top and select it.  
- *Tip*: If you don’t see it, check that CSF_KE is installed and your role has payroll report access.

### 2. Set Your Filters
Adjust these settings to get the data you need:  
- **Company (Required)**: Pick the company from the dropdown to focus the report.  
- **Date Range (Required)**:  
  - **From Date**: Enter the start (e.g., "2025-01-01").  
  - **To Date**: Enter the end (e.g., "2025-01-31").  
  - *Note*: Usually a month to match KRA’s PAYE filing schedule.  
- **Employee (Optional)**: Select an employee by name or ID for a single report, or leave blank for all employees.  

   ![Filter Options](https://github.com/user-attachments/assets/a0fe9590-6320-40ab-956e-451923ab9937)  

- *Suggestion*: Stick to a one-month range for monthly KRA submissions.

### 3. View and Export
- Click **"Generate"** or **"View Report"** after setting filters.  
- The report shows up as a table with:  
  - **Columns**: Employee PIN, Name, and payroll components (e.g., Basic Salary, PAYE).  
  - **Rows**: One per employee, with totals for the period.  
  - **Grand Totals**: Overall sums for the company.  
- Export it as PDF, Excel, or CSV for KRA or your records.  

   ![P10 Report Sample](https://github.com/user-attachments/assets/abb49519-320a-4e2e-b533-73acf007696d)  
   *Caption: A sample P10 report showing payroll tax data per employee.*

---

## Setup Tips

- **Map Salary Components**:  
  Ensure components like Basic Salary and PAYE are set up in the **Salary Component DocType** and linked to payroll. See the [Salary Component Mapping Guide](https://github.com/navariltd/navari_csf_ke/wiki/P9A-Tax-Deduction-Card-Setup) for details.  
- **Check Employee PINs**:  
  Confirm each employee’s KRA PIN is in their **Employee** record in ERPNext.  
- **Prepare Payroll**:  
  Generate and approve Salary Slips for the period before running the report.

---

## Troubleshooting

- **Missing Employee Data?**  
  - Verify Salary Slips are approved for the period.  
  - Ensure the employee’s PIN and name are in their profile.  
- **PAYE Totals Wrong?**  
  - Check component formulas in **Payroll Settings**.  
  - Recalculate Salary Slips if data changed after creation.  
- **Report Won’t Run?**  
  - Make sure Company and Date Range filters are filled.  
  - Confirm CSF_KE is installed and current.  
- **Access Denied?**  
  - Check your permissions in **Role Permissions Manager**.  

For more help, visit the [CSF_KE Documentation](https://github.com/navariltd/navari_csf_ke/wiki) or report issues on [GitHub](https://github.com/navariltd/navari_csf_ke/issues).

---

## Best Practices

- **Monthly Routine**: Run the report each month to meet KRA’s PAYE deadline (usually the 9th of the next month).  
- **Double-Check**: Compare totals with Salary Slips and past reports for accuracy.  
- **Keep Records**: Save exported P10 reports for tax compliance files.  
- **Automate It**: Use ERPNext’s **Scheduler** to set up monthly report runs.

---

## How It Works With ERPNext

- **Data Comes From**:  
  - **Salary Slips**: Monthly payroll records.  
  - **Employee Records**: PIN and personal info.  
  - **Salary Components**: Your payroll setup (e.g., Overtime, PAYE).  
- **Needs**: CSF_KE for Kenya-specific features and Frappe HR for payroll basics.  
- **Customization**: Developers can adjust the report in the CSF_KE app—check the [GitHub repository](https://github.com/navariltd/navari_csf_ke).

---

## Compliance Notes

- Submit the P10 report monthly to KRA via the iTax portal as part of your PAYE return.  
- Ensure taxable items like Lump Sum Payments follow KRA rules to avoid issues.  
- Match PAYE deductions with P9A data for year-end consistency.

---

⏮️ [P9A Tax Deduction Card Report](https://github.com/navariltd/navari_csf_ke/wiki/P9A-Tax-Deduction-Card-Report) ⏭️ [Employee Salary Register](https://github.com/navariltd/navari_csf_ke/wiki/Employee-Salary-Register)
