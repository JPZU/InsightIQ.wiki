### 1. Test Objectives
The objective of the usability test was to evaluate the ease of use, clarity, and effectiveness of InsightIQ in various tasks related to querying datasets, generating synthetic data, using the dashboard, managing custom alerts, and interpreting visualizations.

### 2. Methodology
#### 2.1 Test Setup
- Participants were introduced to the system and provided with a brief explanation of the tasks to be performed.
- Each session lasted between 30 to 45 minutes.
- Facilitator observed and took notes of user behavior, difficulties, and comments. All interactions were recorded for analysis.

#### 2.2 Tasks Performed
Each participant completed the tasks outlined in the hypothesis table, including:
- Asking questions in natural language
- Verifying updates on the dashboard
- Creating, reviewing, and editing alerts
- Interpreting tabular data and chart visualizations

### 3. Test Results

| **Hypothesis**                                                                                  | **Task**                                                                                     | **Evaluation Question**                                                            | **Results**               | **Participant Feedback**                                                    | **Suggestions for Improvement**                           |
| ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------- |
| **H1** – Users can ask questions in natural language and understand the system’s responses.     | Ask a question about the dataset using natural language and interpret the system's response. | How confident do you feel about the accuracy and clarity of the system’s response? | \[Quantitative score] / 5 | "It was clear and easy to understand."                                      | Ensure more complex queries are handled better.           |
| **H2** – Users expect the system to present both query results and a written explanation.       | Ask a question about the dataset and interpret the response.                                 | How confident do you feel about the accuracy and clarity of the system’s response? | \[Quantitative score] / 5 | "The response was understandable, but I wanted a bit more explanation."     | Add more detailed written explanations for queries.       |
| **H3** – Users perceive the dashboard as providing real-time data.                              | After updating data, check the dashboard for updated metrics.                                | Did the dashboard update as expected after the data was changed?                   | \[Yes/No]                 | "Yes, the dashboard updated correctly."                                     | No change needed.                                         |
| **H4** – Users understand standard deviation values in the dashboard.                           | Explain standard deviation in the context of the data.                                       | What does standard deviation mean to you in the context of data analysis?          | \[Understanding level]    | "I need more context to fully understand standard deviation in the data."   | Provide tooltips or brief explanations for complex terms. |
| **H5** – Admins understand how alerts are displayed and can confirm alerts are saved correctly. | Review a created alert and confirm its accuracy.                                             | Did the summary of your alert clearly reflect what you intended to create?         | \[Yes/No]                 | "Yes, the alert summary was clear and aligned with what I intended." - "It's missing a reference to which product it's about." | Add a clear reference to the associated product or object in the alert summary.|
| **H6** – Admins find it easy to edit alerts.                                                    | Edit an existing alert.                                                                      | How intuitive was the process of editing an existing alert?                        | \[Quantitative score] / 5 | "It was intuitive." - "I would add the product/object field so it can also be edited." - "There's no message indicating whether the alarm was modified or if an error occurred." |Add the option to edit the product/object - Show confirmation or error messages after editing.|
| **H7** – Users can interpret tabular data without additional explanation.                       | Ask a question that returns data in table format and explain what it represents.             | Did you feel confident in understanding the meaning of the table and its contents? | Yes                 | "Yes, I felt confident in understanding the table. The columns were labeled well, and I could immediately see what the data represented. However, the labels only appear when hovering the mouse over the bar, which can be a bit confusing. It would be more helpful if the labels were always visible, so I could easily see what is being measured without needing to interact with the bar."  | Positive experience with understanding the table. **Suggestion:** Make labels visible at all times rather than only on hover for better clarity.           |
| **H8** – Users find the chart type appropriate for the data.                                    | Ask a question that returns a chart and evaluate its suitability.                            | Do you think the chart type used (bar/pie) was the best choice?                    | \[Yes/No]                 | "Yes, the chart matched the data, but I would have preferred more options." | Consider allowing users to select the chart type.         |



