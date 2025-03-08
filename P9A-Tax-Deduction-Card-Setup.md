# Configuring Salary Components for the P9A Tax Deduction Card

This guide explains how to set up salary components in ERPNext for the **P9A Tax Deduction Card**, a key report required by the Kenya Revenue Authority (KRA) to summarize an employee’s annual Pay As You Earn (PAYE) tax deductions. By following these steps, you’ll ensure your payroll aligns with Kenyan tax compliance requirements using ERPNext and the Frappe HR module.

---

## Before You Start

Here’s what you’ll need to have ready:

- **ERPNext Access**:  
  You’ll need permissions to manage payroll settings on either:  
  - A [Frappe Cloud](https://frappecloud.com/) hosted ERPNext site.  
  - A self-hosted ERPNext instance on your server.  
- **Frappe HR Installed**:  
  Ensure the [Frappe HR](https://frappecloud.com/marketplace/apps/hrms) app is active on your site for payroll features.  
- **Basic Knowledge**:  
  - Familiarity with payroll terms (e.g., earnings, deductions).  
  - Understanding of the P9A Tax Deduction Card’s role in Kenyan tax reporting.  
- **System Requirements**:  
  Your ERPNext should be version 13 or higher, with user roles set up for payroll management.

---

## Step-by-Step Instructions

Follow these steps to configure salary components effectively.

### Step 1: Log Into ERPNext
1. **Sign In**:  
   Open your browser and go to your ERPNext site (e.g., `https://your-site.frappecloud.com` or `http://localhost:8000` for self-hosted). Log in with your credentials.  
   - *Note*: Confirm you have the necessary permissions to edit payroll settings. Contact your admin if needed.

---

### Step 2: Locate Salary Components
2. **Use the Search Bar**:  
   At the top of ERPNext, find the **Awesome Search Bar**. Type `"Salary Component"` and press Enter.  

   ![Search Bar](https://github.com/user-attachments/assets/7337a37d-7335-4acc-bdb9-83b3a948b843)  
   *Caption: Accessing the Salary Component search.*

3. **Open the List**:  
   Select **"Salary Component List"** from the results to view or manage existing salary components.  

   ![Salary Component List](https://github.com/user-attachments/assets/a5557c41-62fe-4910-ac3c-1e34db72d20e)  
   *Caption: Viewing the Salary Component List.*

---

### Step 3: Add a New Salary Component
4. **Create a New Entry**:  
   In the Salary Component List, click **"+ New"** (typically at the top-right) to start adding a new component.  
5. **Begin Configuration**:  
   A form will open for you to enter the component details.  

   ![Add Salary Component](https://github.com/user-attachments/assets/2c394c40-6a7a-4521-804d-e7d213ed7249)  
   *Caption: Starting a new salary component.*

---

### Step 4: Enter Component Details
6. **Name the Component**:  
   Provide a clear name (e.g., `"Basic Salary"`, `"Transport Allowance"`, `"PAYE Tax Deduction"`) that will appear on payslips and reports.  
7. **Select Type**:  
   Choose the appropriate type from the dropdown:  
   - **Earning**: For payments like salaries or allowances.  
   - **Deduction**: For amounts subtracted, such as taxes.  
   - *Example*: Select "Deduction" for PAYE.  

   ![Type Selection](https://github.com/user-attachments/assets/d24fdf7f-f715-45ae-8820-f87c194c5c50)  

8. **Map to P9A**:  
   In the **"P9A Tax Deduction Card Type"** field, pick the category it belongs to on the P9A form, such as:  
   - Basic Salary  
   - Benefits NonCash (e.g., housing benefits)  
   - Tax Charged  
   - *Purpose*: This ensures accurate placement in the P9A report.  

   ![P9A Mapping](https://github.com/user-attachments/assets/67e2e50e-c926-4be6-b971-fbe0a33a1c97)  
   *Caption: Linking the component to the P9A form.*

---

### Step 5: Adjust Additional Settings
9. **Customize Options**:  
   Tailor these settings to your payroll needs and Kenyan tax rules:  
   - **Do Not Include in Total**: Check if it shouldn’t affect net pay (e.g., for reporting only).  
   - **Exempted from Income Tax**: Enable for non-taxable items like certain allowances.  
   - **Is Income Tax Component**: Select for tax-related items like PAYE.  
   - **Amount or Formula**: Enter a fixed value or a formula (e.g., `base * 0.1` for a 10% allowance).  
   - *Example*: For PAYE, mark "Is Income Tax Component" and connect it to your tax structure.  

   ![Additional Settings](https://github.com/user-attachments/assets/e3611bf3-8b8e-4099-91c9-7ece0535355d)  
   *Caption: Adjusting settings for accuracy.*

---

### Step 6: Save the Component
10. **Review and Save**:  
    Verify all details, then click **"Save"** to add the component to your system.  
11. **Add More as Needed**:  
    Repeat steps 4–10 for other components (e.g., allowances, NSSF, NHIF).

---

### Step 7: Verify Your Work
12. **Check the List**:  
    Go back to the Salary Component List to confirm all components are listed with correct P9A mappings.  
13. **Test It**:  
    - Use the **Payroll Entry** tool to process a sample payroll.  
    - Generate a payslip and P9A report to ensure the numbers match expectations.  
    - *Suggestion*: Test with a dummy employee to keep live data safe.  

   ![Test Output](https://github.com/user-attachments/assets/2a3e0258-101c-48a8-9846-2b87409e658b)  
   *Caption: Reviewing payroll results.*

---

## Helpful Notes

- **Formulas**:  
  Use simple Frappe formulas (e.g., `base + overtime`). Test them in a safe environment first.  
- **Compliance**:  
  Ensure P9A mappings meet KRA standards to avoid reporting issues.  
- **Documentation**:  
  Record each component’s details in your system for future reference or audits.  
- **Access Control**:  
  Limit editing rights to HR or finance staff to protect payroll data.  
- **Backup**:  
  Save a copy of your database before major updates.

---

## Troubleshooting Tips

- **Missing from P9A Report?**  
  - Verify the "P9A Tax Deduction Card Type" is set.  
  - Check if it’s linked to your payroll structure.  
- **Incorrect Tax Figures?**  
  - Review tax settings and formulas.  
- **Permission Issues?**  
  - Ask your admin to confirm your access rights.  

For more help, see the [Frappe HR documentation](https://frappehr.com/docs) or contact your system administrator.

---

## Next Steps

- **Streamline Payroll**: Use these components for regular payroll processing.  
- **Produce P9A Reports**: Generate annual tax cards with the CSF_KE app.  
- **Train Your Team**: Guide your HR staff on maintaining these settings.  

---

⏮️ [Home](https://github.com/navariltd/navari_csf_ke/wiki/) ⏭️ [P9A Tax Deduction Card Report](https://github.com/navariltd/navari_csf_ke/wiki/P9A-Tax-Deduction-Card-Report)
