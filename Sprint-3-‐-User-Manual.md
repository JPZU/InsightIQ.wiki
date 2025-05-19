# User Manual: InsightIQ

## Introduction

Welcome to the InsightIQ User Manual—your comprehensive guide to leveraging AI-powered data analytics. This document provides step-by-step instructions for using all platform features, from dataset management to natural language queries and automated reporting.

## Purpose

This manual is designed to:

- ✔ Simplify onboarding for new users with clear workflows.
- ✔ Maximize productivity through efficient data operations.
- ✔ Highlight key features like synthetic data generation, alarm triggers, and conversational analytics.

## Who Should Use This Guide?
- Data Analysts: Execute complex queries via natural language.
- Admins: Manage datasets, alarms, and user permissions.
- Business Teams: Generate visual reports without technical expertise.

## Next Steps

Begin with the Home & Account Access section to set up your account and explore the platform.

## 1. Home & Account Access

### 1.1 Home Screen
   - Displays the InsightIQ platform introduction.
   - Options to:
      - "Chat with Demo": Try a demo version.
      - "See Plans": View subscription options.
   - "My Account" (top-right): Access login/registration.

### 1.2 Registration
   - Fields: Full Name, Username, Email, Password.
   - Button: "Register" to create an account.
   - Link: "Login here" for existing users.

### 1.3 Login
   - Fields: Username & Password.
   - Button: "Login" to access the dashboard.

### Screenshots

![image](https://github.com/user-attachments/assets/294723b1-fc04-47ac-8a70-e1640e618de3)

_Figure1.1: Welcome screen with demo/plans options and My Account Section._

![image](https://github.com/user-attachments/assets/c810a5bf-85ef-4e20-a950-399de8d25fa4)

_Figure1.2: Form for new account creation._

![image](https://github.com/user-attachments/assets/5eb69aef-01c1-48f3-a63e-799263a8768b)

_Figure1.3: Simple username/password entry._

## 2. Data Management
This guide explains how to add a new dataset to the system by uploading data from Excel, CSV, or Google Sheets.

### Step 1: Access the File Manager
Navigate to the File Manager section in the application's main menu.

### Step 2: Create a New Table
Click on the "New Table" button in the File Manager interface.

### Step 3: Select Data Source Type
You will see three options for creating a new table:
   - **From Excel** - For Microsoft Excel files (.xlsx, .xls)
   - **From CSV** - For Comma-Separated Values files (.csv)
   - **From Google Sheet** - For spreadsheets hosted on Google Sheets
Choose the appropriate option based on your data source.

### Screenshots

![image](https://github.com/user-attachments/assets/b1b0712d-363f-4525-9eea-c690c678693e)

_Figure2.1: File Manager interface showing table management options, including search, existing datasets (e.g., "titanic"), and a "New Table" button._

![image](https://github.com/user-attachments/assets/54575e2b-3e8d-45d4-8b01-1f53d590aefa)

_Figure2.2: Table creation options displayed after clicking "New Table", allowing uploads from Excel, CSV, or Google Sheets._

![image](https://github.com/user-attachments/assets/3bd6066f-40cb-4180-b218-88076fd8ac5c)

_Figure2.3Google Sheets import interface where users specify a table name (e.g., "students") and paste a public/shared spreadsheet URL before confirming with "Import Sheet"._

## 3. Alarm Management
This section explains how to set up, modify, and monitor data alarms in Insight!Q. Alarms notify users when specific conditions are met in their datasets (e.g., a student’s grade falls below a threshold).

### Accessing the Alarm Manager
   - Navigate to Alarm Manager from the top menu.
   - The interface displays:
      - A search bar to filter existing alarms.
      - A "+ New Alarm" button to create alerts.
      - A list of active alarms (e.g., "titanic - Age").
### Creating a New Alarm
#### Option A: Natural Language Description (Recommended for Simple Rules)
   - Click "+ New Alarm".
   - Select "Natural Language Description".
   - Type a plain-English rule (e.g., "Notify me when a student’s grade is below 3").
   - Click "Create Alarm" to confirm.
#### Option B: Natural Language Description (Recommended for Simple Rules)
   - Click "+ New Alarm".
   - Select "Create Manually".
   - Fill in the fields:
      - Table Name: Dataset to monitor (e.g., "students").
      - Field: Column to track (e.g., "grade").
      - Condition: Rule (e.g., "less than").
      - Threshold: Value triggering the alarm (e.g., "3").
      - Description: Optional note (e.g., "Alert for failing grades").
   - Click "Save Changes".
### Monitoring Triggered Alarms
Active alarms appear in the "Triggered Alarms" section.

### Editing or Deleting Alarms
   - Search for the alarm (e.g., "students - grade").
   - Click "Edit Alarm" to modify fields (table, condition, threshold).
   - Click "Delete" to remove the alarm permanently.

### Screenshots

![image](https://github.com/user-attachments/assets/7c4bd1b9-14af-42c4-8ce3-b8521c1d516c)

_Figure3.1: Alarm Manager interface displaying existing alarms (e.g., "titanic - Age") and the "+ New Alarm" button._

![image](https://github.com/user-attachments/assets/6ce3ef89-789d-4c6e-a071-4f0eaba3045a)

Figure3.2: Example of creating an alarm by typing "Notify when a student's grade is lower than 3".

![image](https://github.com/user-attachments/assets/92059e47-0eae-47d9-ac18-39d800c5a603)

_Figure3.3: Notification panel showing triggered alerts with student data (e.g., Juan, grade: 2)._

![image](https://github.com/user-attachments/assets/8a6538e5-2738-44a4-a414-7efdc7cb1708)

_Figure3.4: Detailed alarm configuration form with fields for table, condition, and threshold settings._

## 4. Synthetic Data Generation

The synthetic data generation feature allows users to create artificial datasets based on an existing table's structure. This functionality is useful for testing, development, and analysis without exposing real production data.

### Access & Workflow
4.1 Navigation
   - Go to File Manager
   - Select an existing table (e.g., "Students")
   - Click the button located at the top left of "Add Synthetic Data"

4.2 Configuration
   - Specify the number of records to generate
   - Set additional parameters/constraints for the synthetic data:
      - Value ranges for numeric fields
      - Pattern matching for text fields
      - Date ranges for temporal fields
      - Custom distributions for categorical fields

4.3 Output & Add data
   - Generates new records that maintain the original table's schema
   - Preserves data type consistency and relationships
   - Click "Add data to [Table Name]" to permanently insert the synthetic records.

### Screenshots

![image](https://github.com/user-attachments/assets/588aa776-77fc-44e0-9610-dde13bd09483)

_Figure4.1: "students" table schema (id, student, grade) with sample data. Includes navigation menu and "Add Synthetic Data" button at top._

![image](https://github.com/user-attachments/assets/ad01b5cf-7934-42f7-9b8f-dda113b6defb)

_Figure4.2: Synthetic data setup for "students" - set record count, add rules (e.g., "grades 1-2"), and configure options._

![image](https://github.com/user-attachments/assets/d122722e-3482-4dfc-bdb9-29cd9d66e7a5)

_Figure4.3: Preview of 6 generated student records (grades 1-2) with final "Add data to students" button._

## 5. Natural Language Query & Visualization
This feature allows users to query datasets using natural language and visualize results through charts or tables.

### 5.1 Accessing the Chat Interface
   - Navigate to the Chat section from the main menu.
   - Click "New Chat" to start a session.
   - Name your chat (e.g., "Grade Analysis") for future reference.

### 5.2 Making Natural Language Queries
   - Type questions in plain English, such as: "Show me students and their grades"
   - The system responds with:
      - Data summary (e.g., "Santiago: Grade 5, Juan: Grade 2").
      - Visualizations (e.g., bar charts, tables).

### 5.3 Viewing Results
#### 5.3.1 Charts (Example: Bar Graph)
   - Grades are displayed as a bar chart (Y-axis: grades, X-axis: students).
   - Download option: Click "Download Chart" to save as PNG.
#### 5.3.1 Tabular Data
   - Switch to table view for raw data

### 5.4 Chat History & Continuation
   - Previous chats are saved for reuse.
   - Select any chat to resume analysis without losing context.

### Screenshots

![image](https://github.com/user-attachments/assets/7c77418d-da2b-4688-8cae-1497f600b77e)

_Figure5.1: Chat showing grade analysis (bar chart + data table) with download option._

![image](https://github.com/user-attachments/assets/a3a40219-e06c-4f15-b69d-ff6a17c8370a)

_Figure5.2: Natural language query results displaying student grades in graph/table formats._

## 6. AI-Generated Reports

The AI-Generated Report feature automatically analyzes your data and creates structured business insights. Reports include:
- Inventory summaries (stock levels, turnover trends)
- Actionable recommendations (restocking alerts)
- Data limitations (transparent about missing datasets)

### 6.1 How It Works
1. Accessing Reports
   - Navigate to the Report section in the main menu
   - The system automatically generates insights
2. Trigger Generation
   - Reports auto-generate when analyzing datasets (e.g., inventory tables).
   - The AI highlights data gaps (e.g., "No sales table detected").
3. Key Sections
   - Status Summary: Critical metrics (e.g., "Silla Gamer: 3 units left").
   - Turnover Analysis: Inferred trends from stock levels.
   - Recommendations: Prioritized actions (e.g., restock alerts).
4. Export
   - Click "Download Report as PDF" to save with timestamps (e.g., *4/23/2025, 10:11 AM*).

### 6.2 Use Cases
   - **Inventory management:** Identify restocking priorities.
   - **Data gaps:** Reveal missing datasets for future uploads.
   - **Share insights:** PDFs for team presentations.

![image](https://github.com/user-attachments/assets/30261762-33a6-4a76-ba83-eecda60f85ff)
_Figure6.1: Auto-generated inventory report showing stock analysis and restocking alerts in downloadable PDF format. Key features: stock status, recommendations, and export option visible in the report preview._