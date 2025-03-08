# Selling Item Price Margin

## Overview

The **Selling Item Price Margin** feature in ERPNext helps you set and update item prices based on profit margins you define, using costs from buying price lists. This tool, simplifies pricing management by automating calculations and ensuring your selling prices reflect your desired profits. Whether you’re a retailer, wholesaler, or distributor, this feature keeps your pricing consistent and profitable.

This guide explains how it works, how to set it up, and how to make the most of it in your business.

---

## What It Offers

- **Custom Profit Margins**: Base your profit on the item’s buying price (from a price list).
- **Flexible Margin Options**: Add profit as a fixed amount (e.g., KES 50) or a percentage (e.g., 20%).  
- **Price List Control**: Choose specific buying and selling price lists to calculate and apply your margins.
- **Select Items**: In the items table select items you want the margins to be applied to.  
- **Automatic Updates**: Creates new selling price entries or updates existing ones when items are purchased, keeping your prices current.  

*Note: The **selling_rate** in the item price is will only be updated if the **(buying_rate + profit_margin)** is greater than **selling_rate**.*
---

## How to Set It Up and Use It

Follow these steps to configure and apply the Selling Item Price Margin in ERPNext.

### 1. Define the Effective Period
- **Set Start and End Dates**: Decide when this pricing rule will be active (e.g., Start Date: 01-01-2024, End Date: 31-12-2024).  
- **Why It Matters**: This ensures the rule only applies during the period you specify, giving you control over seasonal or temporary pricing.  

   ![Duration Period](https://github.com/user-attachments/assets/c3531ffb-2083-4a22-a856-b441f5b60a59)  
   *Caption: Setting the active period for your pricing rule.*

### 2. Choose the Price List Action
- **Create or Update**: Decide if you want to:  
  - **Create New Prices**: Adds new entries to the selling price list for items.  
  - **Update Existing Prices**: Adjusts current prices in the selling price list.  
- **When to Use Each**: Use "Create" for new items or lists; use "Update" to tweak existing prices without cluttering your system.  

   ![Price List Action](https://github.com/user-attachments/assets/9e5ef4b7-b24b-4d88-98f4-27e309becbbf)  
   *Caption: Choosing whether to create or update prices.*

### 3. Pick Your Selling Price List
- **Select a List**: Choose the **Selling Price List** where the updated prices will appear (e.g., "Retail Price List").  
- **Purpose**: This is where your customers will see the final prices, so pick one that matches your sales channel.  

   ![Selling Price List](https://github.com/user-attachments/assets/38fca4e4-a303-46d8-b01e-55773c6bbf71)  
   *Caption: Selecting the selling price list for your margins.*

### 4. Select the Buying Price Basis
- **Choose a Source**: Pick the **Buying Price List** (e.g., "Standard Buying") as the starting cost.  
- **How It Works**: The profit margin will be added to this base cost to set the selling price.  

   ![Buying Price List](https://github.com/user-attachments/assets/b5c68dd1-924c-41ce-afe7-e1c0eca11428)  
   *Caption: Defining the cost basis for your profit margin.*

### 5. Set Your Profit Margin
- **Pick a Type**: In the **Price Margin Value** section, choose:  
  - **Amount**: A fixed sum (e.g., KES 100 per item).  
  - **Percentage**: A percentage of the base cost (e.g., 15%).  

   ![Margin Type](https://github.com/user-attachments/assets/3fb85661-5edb-4c02-ad3e-3758f426cfdb)  
   *Caption: Choosing between a fixed amount or percentage margin.*

- **Enter the Value**: Specify the exact profit amount or percentage you want.  

   ![Margin Value](https://github.com/user-attachments/assets/dfc8df28-6a28-4950-bf9f-a0793281ca24)  
   *Caption: Setting the profit margin value.*

### 6. List the Items
- **Add Items**: In the **Items** child table, select the items you want this margin to apply to.  
- **Important Rule**: An item can only be in one active Selling Item Price Margin document at a time (based on overlapping start/end dates).  
- **Details to Include**: For each item, specify the item code, the Item Name, Item Group and default/stock UOM will be fetched.  

   ![Items Table](https://github.com/user-attachments/assets/687c4aeb-6520-4d6d-b43a-8a393d2b976c)  
   *Caption: Listing items for the pricing rule.*

### 7. Activate the Rule
- **Submit the Document**: Once everything’s set, click **"Save"** then **"Submit"** to activate the rule.  
- **What Happens**: When you submit a **Purchase Receipt** or **Purchase Invoice** (with "Update Stock" enabled), ERPNext:  
  - Calculates the new selling price by adding your margin to the base cost.  
  - Updates or creates the price in your chosen selling price list.  
- *Note*: The rule only triggers when stock is updated, ensuring prices reflect your latest costs.
- *Note*: The rate is only updated if the new selling price is greater than the current one.

---

## What You’ll Need

Before using this feature, ensure:  
- **ERPNext System**: An active ERPNext instance (version 13 or higher recommended).  
- **CSF_KE App**: The [CSF_KE](https://github.com/navariltd/navari_csf_ke) app installed.  
- **Price Lists**: Existing **Buying** and **Selling Price Lists** set up in **Stock > Price Lists**.  
- **Items**: Items defined in **Stock > Items** with costs or buying prices available.  
- **Permissions**: Your user role needs access to the Selling Item Price Margin Doctype and stock transactions.

---

## Setup Tips

- **Create Price Lists**:  
  - Go to **Stock > Price Lists** and set up your buying (e.g., "Standard Buying") and selling (e.g., "Retail Prices") lists if they don’t exist.  
  - Link suppliers to the buying list for accurate cost data.  
- **Test with a Few Items**: Start with 2-3 items in the Items table to ensure the margin calculates correctly before applying it broadly.  
- **Set Clear Dates**: Use specific start and end dates to avoid overlap with other pricing rules.  

---

## Benefits

- ✅ **Easy Pricing**: Automatically adjusts selling prices based on your profit goals.  
- ✅ **Consistency**: Keeps margins uniform across items and purchases.  
- ✅ **Time-Saving**: Updates prices without manual recalculations.  
- ✅ **Flexibility**: Works with different margin types and price lists for varied needs.  

---

## Troubleshooting

- **Prices Not Updating?**  
  - Confirm the Purchase Receipt/Invoice has "Update Stock" checked.  
  - Check that the document is submitted, not just saved.  
- **Item Overlap Error?**  
  - Ensure the item isn’t in another active Selling Item Price Margin with overlapping dates.  
  - Adjust the dates or remove the item from the conflicting rule.  
- **Wrong Price Calculated?**  
  - Verify the buying price list is current.  
  - Double-check the margin type and value entered.  
- **Permission Issues?**  
  - Ask your admin to grant access to the Selling Item Price Margin Doctype.  

For more help, see the [CSF_KE Documentation](https://github.com/navariltd/navari_csf_ke/wiki) or report issues on [GitHub](https://github.com/navariltd/navari_csf_ke/issues).

---

## Best Practices

- **Plan Your Margins**: Decide on consistent margin strategies (e.g., 10% for all items) to simplify management.  
- **Review Regularly**: Check selling prices after major purchases to ensure they align with market trends.  
- **Use Multiple Rules**: Set up separate documents for different product categories or seasons.  
- **Document Changes**: Note why you chose specific margins or dates for future reference.  

---

## How It’s Built

- **Doctype Details**: A submittable Doctype with fields for:  
  - Start and End Dates  
  - Price List Action (Create/Update)  
  - Buying and Selling Price Lists  
  - Margin Type and Value  
  - Items Table (child table for item codes and quantities)  
- **Automation**: A script runs on Purchase Receipt/Invoice submission (with stock update), calculating and applying the new selling price.  
- **Integration**: Ties into ERPNext’s **Stock** and **Buying** modules for cost data and price list updates.  

---

## Additional Notes

- **Currency**: Uses the currency of the selected price lists (typically KES for Kenya). Ensure both lists match if mixing currencies.  
- **Customization**: Developers can adjust the script or add conditions (e.g., category-based margins) via the CSF_KE app—see the [GitHub repository](https://github.com/navariltd/navari_csf_ke).  

---
