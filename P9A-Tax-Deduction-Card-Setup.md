# Salary Component Mapping for P9A

This guide explains the process of mapping salary components to the P9A Tax Deduction Card Type in a Frappe-based system. Follow these steps to configure and manage the salary components effectively.

## Prerequisites
* Access to either [Frappe Cloud](https://frappecloud.com/) or Self-hosted site.
* Site with [Frappe HR](https://frappecloud.com/marketplace/apps/hrms) Application Installed.
* Basic knowledge of salary components and tax deduction cards.

## Step-by-Step Process
#### Access the Frappe Application

1. **Log into your Frappe instance i.e., site with your credentials.**

#### Navigate to Salary Component DocType

2. **On the Awesome Search Bar,  search for "Salary Component".**
3. **Click on "Salary Component List" to view and manage the components.**

![image](https://github.com/user-attachments/assets/a5557c41-62fe-4910-ac3c-1e34db72d20e)  


#### Create New Salary Components

4. **Create a new salary component in the system.**
5. **Click on "Add Salary Component " to add a new component.**
  
![image-2](https://github.com/user-attachments/assets/22865e53-5a44-401d-9752-7617b0defb4e)

   
#### Fill in the Salary Component Details

6. **Component Name**: Fill in the component name.
7. **Type**: Choose whether it's an earning or deduction (based on your payroll structure).
8. **P9A Tax Deduction Card Type**: Set this field using the value from the "P9A Tax Deduction Card Type" column.

![component_details](https://github.com/user-attachments/assets/51b190db-4169-4b3a-bc06-88048f36c93c)

#### Configure Additional Fields

9. Set other fields like "Do Not Include in Total", "Exempted from Income Tax", "Is Income Tax Component", etc., based on your organizational requirements and the data provided.

![image-3](https://github.com/user-attachments/assets/4e0b8152-9c61-4ad6-91ef-5b0e36866d25)

#### Save the Component

10. Once all relevant fields are filled, **save the new salary component**.
11. Repeat the process for each component.

#### Verify the Components

12. After all components are created, verify that they are correctly mapped and appear as expected in the payroll process.
13. Test the payroll calculations to ensure the formulas are working correctly and the tax deductions are being applied as per the P9A card types.

![image-4](https://github.com/user-attachments/assets/2a3e0258-101c-48a8-9846-2b87409e658b)

### Notes

- Ensure that the formulas are correctly adapted to your Frappe system’s syntax.
- Double-check the P9A tax deduction card types to ensure compliance with your local tax regulations.
- Update the system documentation to reflect any changes made during this process.