# InsightIQ Administrator Guide

## Getting Started & Data Management

### 1. Uploading Your Initial Dataset

As an administrator, your first task is to upload a CSV or Excel file to populate the database. Follow these steps:

1. Access "File Manager": From the main menu, click File Manager.
2. Select Your File: Click Choose File and locate your CSV/Excel file.
3. Name Your Database Table: In the Table Name field, enter a clear identifier for the table.
4. Complete the Upload: Press Upload File to finalize.
![image](https://github.com/user-attachments/assets/3f1a7395-abe3-4b02-8d2e-1bb55ebad58b)

### 2. Generating Synthetic Data

Admins can generate synthetic datasets based on uploaded files to simulate real-world scenarios. Follow these steps:

1. Navigate to "Synthetic Data": Click Synthetic Data in the main menu.
2. Select Your Source Table: Choose the table (e.g., inventario) from the dropdown.
3. Set Record Quantity: Enter the Number of Records (e.g., 10) to generate.
4. (Optional) Add Custom Rules: Describe specific requirements in the Details box (500-character limit). Example: "Prioritize products with stock levels below 10 units."
5. Generate Data: Click Generate Data to create the synthetic dataset.
![image](https://github.com/user-attachments/assets/b9688d38-3772-4299-bbcb-f63c08920860)

### 3. Creating Alarms with Natural Language

Create custom alarms using natural language or specific time settings. Follow these steps:

1. Access Alarm Section: Navigate to the Create Alarm interface in your dashboard.
2. Describe Your Alarm: Enter a natural language request (any language). Examples:
   - "Alert me when product stock falls below 10 units."
   - "Notify if warehouse temperature exceeds 30°C."
   - "Warn when expiration dates are within 7 days."
3. System Processing: The AI will:
   - Identify the relevant database table (e.g., inventario).
   - Extract fields (stock, temperature), conditions (<, >), and thresholds.
4. Automatic Activation: The alarm is saved to the database and activated immediately.

#### Current limitations

- Supported Conditions: Only less than, greater than, and equal to.
- Field Types: Works with numeric thresholds (text values require exact matches).
- No Recurrence: Alarms trigger only when data meets the condition (no time-based repeats).
- Single Table: Each alarm monitors one table at a time.

![image](https://github.com/user-attachments/assets/5b3a4582-5420-4bd8-8539-1e3507913178)

### 4. Editing Alarms

Admins can modify existing alarms to adjust monitoring conditions. Follow these steps:
1. Access Alarm List
   - Navigate to the Alarm Manager Section.
   - Search for the alarm (e.g., filter by table name like Inventario).
2. Select Alarm to Edit
   - Click the alarm entry (e.g., *"Inventario - Stock actual less than 4"*).
   - The Edit Alarm screen will open with current settings.
3. Edit Alarm Fields: Update any of the following parameters:
   - Table Name: Dropdown to select a different table (e.g., Inventario).
   - Field: Column to monitor (e.g., "Stock actual").
   - Condition: less than / greater than / equal to.
   - Threshold: New numeric value (e.g., change from 4 to 5).
   - Description: *Human-readable alert purpose (e.g., "Notify when stock < 5 units").*
4. Save Changes
   - Click Update Alarm to confirm.
   - The system will: validate the new logic (e.g., check if the field/threshold exists), apply changes to the database and reactivate the alarm if it was paused.


![image](https://github.com/user-attachments/assets/38a51726-f199-42e9-ab18-2b5b786801f7)

