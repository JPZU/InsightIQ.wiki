# Introduction
This prototype represents the implementation of key user stories for the project, focusing on user interaction, data visualization, and dataset management. The goal is to provide an interactive and intuitive interface that allows users to ask questions in natural language, visualize data effectively, and manage datasets efficiently.

This prototype is designed with a user-centered approach, focusing on usability, innovation, technical feasibility, and aesthetic quality. The interactive version serves as a functional prototype, allowing users to explore the core features of the system. Future iterations will refine and expand the functionalities based on feedback and testing.

# User Flow

## 1. Asking Questions in Natural Language

1. Accessing the Feature: Users can access the "Asking Questions in Natural Language" functionality in two ways:
 - Via the sidebar: Clicking on the "Chat" option.
 - From the homepage: Clicking on the "Natural Language Queries" card.
![image](https://github.com/user-attachments/assets/a199a6e7-7ca4-4fc3-a52e-3a0e6f48584c)

2. Querying the Data: Once on the query page, users can input questions related to a predefined dataset. By default, the system uses the Titanic dataset, which is loaded as a table in the database.

3. Processing the Question: The user enters a query in natural language, for example: "Show me the amount of women and men". Then, the system processes the query and translates it into an SQL statement. Finally, the query is executed on the database to extract relevant information.

4. Displaying the Answer: The system returns a well-formatted response showing input, output and the query executed.
![image](https://github.com/user-attachments/assets/14f943b1-be84-4ec2-a0c3-3eb5d1c15e41)

## 2. Database Management Interface

The Database Management Interface allows users to upload datasets (CSV or Excel files) and convert them into database tables, which can later be queried using natural language.

1. Accessing the Feature: Click on File Manager in the left sidebar.

2. Select the File to Upload: Click the Upload button and choose a CSV or Excel file from your computer.

3. Assign a Table Name: After selecting the file, user will be prompted to enter a name for the table in the database, this name will be used to reference the dataset in future queries.

![image](https://github.com/user-attachments/assets/fe851fda-ba88-49a6-b1a8-11defbe664ba)

Once the file is uploaded, the system will parse its contents and create a corresponding table in the database. After the process is complete, a confirmation message will appear.

## 3. Synthetic Data Handling

The Synthetic Data Handling feature allows users to generate synthetic datasets based on existing database tables. This is useful for testing the LLM’s analytical capabilities and contextual responses without using real data.

1. Navigate to the Synthetic Data Section: the user can access to this functionality in two ways:
 - Via the sidebar: Clicking on the "Synthetic Data" option.
 - From the homepage: Clicking on the "Generate Synthetic Data" card.

2. Select a Table from the Database: A dropdown menu will display the available tables in the database. The user must select the table for which they want to generate synthetic data.

![image](https://github.com/user-attachments/assets/891f3dcf-9a7c-48e4-b0f9-94c25f67e20c)

3. Specify the Number of Records: Enter the number of rows to be generated (e.g., 10). The system ensures the exact number of rows is created as requested.

4. (Optional) Provide Additional Details: Users can input specific instructions on how they want the synthetic data to be generated.

5. Generate the Data: Click the Generate Data button. The system will retrieve the schema of the selected table and create synthetic data that adheres to it (correct column names and data types). If the requested number of rows exceeds the batch limit, data will be generated in multiple iterations.

6. Review and Add Data to the Database: The generated synthetic data is displayed in a table format for review. In a future sprint, functionality will be added to allow users to click "Add Data to ‘table_name’" to insert the generated data into the database for further analysis.
![image](https://github.com/user-attachments/assets/6d06fb04-e53c-49d7-a3d8-18ea29e00917)

Once the file is uploaded, the system will parse its contents and create a corresponding table in the database. After the process is complete, a confirmation message will appear.

## 4. Data Visualization in Charts and Tables

1. Access the Chat: Users can access the "Asking Questions in Natural Language" functionality in two ways:
 - Via the sidebar: Clicking on the "Chat" option.
 - From the homepage: Clicking on the "Natural Language Queries" card.

2. Send a Categorical Query: The user must submit a query involving categorical or comparative data. Example query: "Show me the amount of women and men"

3. View Response: The system processes the request and retrieves the relevant data. The response includes both textual information and an option for data visualization. The user is presented with two options:
 - Charts (default view)
 - Table

4. Select Visualization Format:
### Viewing as a Chart:
1. Click on the **Charts** tab.
2. A dropdown menu appears, allowing the user to select a visualization type:  
   - **Bar Chart**  
   - **Pie Chart**  
![image](https://github.com/user-attachments/assets/253d0699-ecb7-4f39-bb44-05ed670bf173)
![image](https://github.com/user-attachments/assets/fc195258-196f-4218-bb16-ac8e15521bb6)

3. The system generates the selected chart and displays it alongside the textual response.

### Viewing as a Table:
1. Click on the **Table** tab.
2. The system presents the data in a structured table format with proper labels and values.
![image](https://github.com/user-attachments/assets/b79ea5f7-e8d3-4831-83a4-56c0eac3be96)

## 5. Inventory Status Dashboard

1. Accessing the Dashboard: On the left sidebar, the user locates and clicks on the "Dashboard" section.

2. View the Dataset Schema: 
- The system loads the schema of the most recently uploaded dataset.
- A table appears displaying the column names and their data types.
![image](https://github.com/user-attachments/assets/6a896701-b701-4749-9720-95bb5d1656eb)

3. View Descriptive Statistics and Charts:
- Below the schema table, the user sees: Descriptive statistics for numerical columns (mean, standard deviation, count) and a bar chart representing the distribution of numerical values.
![image](https://github.com/user-attachments/assets/7a9a06b0-c173-4a9d-9c5f-90c7da73ee81)
