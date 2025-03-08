# ERPNext Made Simple for Kenya (CSF_KE) 🇰🇪

_*Supercharging ERPNext with tools tailored for Kenyan businesses—think taxes, payroll, and more, all made easy!*_

---

## Welcome to CSF_KE!

Hey there! If you’re running a business in Kenya and using [ERPNext](https://erpnext.com/), this custom app is here to make your life easier. We’ve added features just for Kenya—like payroll reports, tax compliance tools, and handy extras—to help you stay on top of local rules and run your business smoothly.

Here’s what you get:
- Reports that fit Kenyan tax and payroll laws.
- Easy ways to connect with Kenya’s tax systems (like TIMs).
- Tools to tweak prices and keep your profits in check.

This guide will walk you through what CSF_KE does, how to set it up, and how to start using it. Let’s dive in!

---

## What’s Inside?

### 1. Payroll Reports for Kenya
We’ve got your back when it comes to paying your team and keeping the government happy. These reports make sure you’ve got all the paperwork you need.

- **P9A Tax Deduction Card Setup** *[Learn how](https://github.com/navariltd/navari_csf_ke/wiki/P9A-Tax-Deduction-Card-Setup)*  
  Set up your payroll so taxes are calculated just right.  
- **P9A Tax Deduction Card Report** *[See it](https://github.com/navariltd/navari_csf_ke/wiki/P9A-Tax-Deduction-Card-Report)*  
  A yearly summary of employee taxes (PAYE) for tax filing—super simple!  
- **P10 Tax Report** *[See it](https://github.com/navariltd/navari_csf_ke/wiki/P10A-Tax-Report)*  
  Your monthly tax report for the Kenya Revenue Authority (KRA).
- **Employee Salary Register Report** *[See it](https://github.com/navariltd/navari_csf_ke/wiki/Employee-Salary-Register)*   
  A simple summary of gross pay for each employee, perfect for high-level oversight.
- **Salary Register Summary Report** *[See it](https://github.com/navariltd/navari_csf_ke/wiki/Salary-Register-Summary-With-Montly-Comparison)*   
  A detailed look at how salary slips differ between the current month and the previous month.
- **NHIF Report**   
  Shows what you’re paying to the National Hospital Insurance Fund for health coverage.  
- **NSSF Report**  
  Keeps track of National Social Security Fund contributions for your team.  
- **HELB Report**  
  Tracks deductions for Higher Education Loans Board repayments.  
- **Payroll Register Report**  
  A detailed list of all payroll details for your records or audits.
- **Bank Payroll Advice Report**  
  Creates a file to send salaries straight to the bank—no hassle!  


### 2. Tax Reports Made Easy
Taxes don’t have to be a headache. These reports help you sort out sales and purchases for KRA.

- **Kenya Sales Tax Report** *[Check it out](https://github.com/navariltd/navari_csf_ke/wiki/Kenya-Sales-Tax-Report)*  
  Shows VAT and taxes from your sales in one neat summary.  
- **Kenya Purchase Tax Report** *[Check it out](https://github.com/navariltd/navari_csf_ke/wiki/Kenya-Purchase-Tax-Report)*  
  Lists VAT and taxes you’ve paid on purchases—perfect for balancing the books.

### 3. Tax Compliance Tools
Stay on KRA’s good side with these handy features.

- **Custom ETR Fields in Invoices**  
  Adds special fields to your invoices for Electronic Tax Register (ETR) compliance.  
- **TIMs Integration Support** *[Learn more](https://github.com/navariltd/navari_csf_ke/wiki/TIMs-Integration-Support)*  
  Connects your items to Harmonized System (HS) codes for spot-on tax reporting.  
- **VAT Withholding** *[Details here](https://github.com/navariltd/navari_csf_ke/wiki/VAT-Withholding)*  
  Pulls VAT withholding data from KRA’s site into ERPNext—less manual work for you!

#### TIMs Parser Integration
We team up with [Cecypo](https://docs.cecypo.tech/s/kb/doc/erpnext-O7U5xeE9DN) for TIMs integration. Reach out to them for help setting it up!

### 4. Extra Goodies
   - **Selling Item Price Margin** *[Explore it](https://github.com/navariltd/navari_csf_ke/wiki/Selling-Item-Price-Margin)*  
     - **What it does**: Lets you set prices for items you sell by adding a profit margin—like Kes 5 or 10%—based on what you paid.  
     - **Why it’s great**: Makes pricing a breeze and shows how much profit you’ll pocket.  
     - **Custom margins**: Set different margins for different items in the same price list (e.g., 5% for one, 20% for another).  
     - **Automatic updates**: The system sets or updates your selling prices once you’re done.  
     - **Item limits**: Add items to a table, but each one can only be in one active margin setup at a time—no double-dipping!  
     - **When it works**: Prices update when you submit a purchase receipt or invoice (with stock updates on).

---

## How to Get Started 🛠️

Ready to add CSF_KE to your ERPNext? You can set it up yourself or use FrappeCloud. Here’s how:

### Before You Begin
- You’ll need ERPNext (version 13 or higher works best).  
- For self-hosting, have a terminal ready with `bench` commands and Git installed.

### Option 1: Set It Up Yourself (Self-Hosting)
1. **Get Frappe Bench Ready**  
   New to this? Follow the [Frappe setup guide](https://frappeframework.com/docs/user/en/installation) to get started.  

2. **Grab the CSF_KE App**  
   In your Bench folder, type this into your terminal:  
   ```sh
   bench get-app https://github.com/navariltd/navari_csf_ke.git
   ```

3. **Install It on Your Site**
    Swap `<your.site.name.here>` with your ERPNext site name and run:
    ```sh
    bench --site <your.site.name.here> install-app csf_ke
    ```

4. **Check It Out**

    Restart your Bench, log into ERPNext, and look for **CSF_KE** in your app list--done!

---

### Option 2: FrappeCloud Installation ☁️

1. **Sign Up for FrappeCloud**
   Head to [FrappeCloud](https://frappecloud.com/) and log in or create an account.

2. Create a Bench and Site
   Follow the FrappeCloud dashboard steps to set up a new Bench and site.

3. Add the CSF_KE App
   - Go to the **Apps** tab in your Bench.
   - Hit **Add App**, search  **Navari CSF Ke**, and click **Install**.
   - Or visit the [Frappe Cloud Marketplace](https://frappecloud.com/marketplace/apps/csf_ke) and click **Install Now**.

4. Turn it On
   - Add the app to your site through the FrappeCloud interface—easy peasy!

---

## Setting Things Up

Once it’s installed, let’s tweak it for your business:

1. Sort Out Taxes
   - Set up VAT, P9A tax deductions, and withholding tax in ERPNext’s **Accounts** section.

2. Connect TIMs
   - Chat with [Cecypo](mailto:support@cecypo.tech) to hook up the TIMs Parser.

### Test It Out
- Run some payroll and tax reports to ensure data accuracy.
- Try a few transactions to check if TIMs Tax fields are working.
---

## How to Use It: Quick Examples

### Making a P9A Tax Deduction Card Report
1. Go to the **Kenya** module/workspace in ERPNext.
2. Pick **P9A Tax Deduction Card Report** from the Payroll reports.
3. Select an **employee** and **year**.
4. Download it as a **PDF** for KRA or your files—sorted!.

### Bringing in VAT Withholding Data
1. Log into the **KRA portal** and grab your VAT withholding statement.
2. In ERPNext, go to the **VAT Withholding**, click **Import**.
3. Upload the file with the **Data Import** tool and map the fields as prompted.
4. Save, Submit and reconcile the **Journal Entries** it creates.

### Selling Item Price Margins
1. Open the **Selling Item Price Margin**.
2. Choose your **Price List**, **Margin Type** (amount or percentage), **Margin Amount** and list your **Items**
3. Hit **Save** and **Submit**.
4. Watch the system figure out your profit margins when you submit a Purchase Receipt or Invoice—nice!

---

⏭️ [P9A Tax Deduction Card Setup](https://github.com/navariltd/navari_csf_ke/wiki/P9A-Tax-Deduction-Card-Setup)
