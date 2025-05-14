### 1. Test Objectives
The objective of this usability test was to assess the ease of use, clarity, and effectiveness of InsightIQ across key functionalities, including querying datasets using natural language, generating synthetic data, using the dashboard, managing custom alerts, and interpreting visualizations. The focus was on identifying pain points, gathering user feedback, and observing user behavior to inform future improvements.

### 2. Methodology
#### 2.1 Test Setup
Before starting the test session, each participant was guided through a brief preparation process:
1. A short introduction was given about InsightIQ and its key features.
2. The purpose of the usability test was explained, emphasizing which functionalities would be evaluated.
3. Participants were assigned a role (Admin or Standard User) based on the test plan:
   - Administrator: can upload datasets, create/edit alerts, and generate synthetic data.
   - Standard User: can ask questions in natural language, view reports and dashboards, and receive alerts.
   The context of each role was clearly explained to help participants understand their actions. For example:
     - "Imagine you are a data analyst who needs to query inventory data using the chat."
     - "You are acting as an administrator responsible for uploading a dataset and setting up alerts."
4. Participants were asked to think aloud during the test to provide insights into their decision-making process.
5. Data collection methods were clarified: a facilitator took observational notes on user behavior, difficulties, and comments.

Each session lasted 10 to 15 minutes, including the briefing, task execution, and follow-up questions or a brief interview.

#### 2.2 Tasks Performed
Participants completed tasks based on the hypotheses defined in the usability testing protocol. These included:
- Asking questions in natural language
- Verifying updates on the dashboard
- Creating, reviewing, and editing alerts
- Interpreting tabular data and chart visualizations

### 3. Test Results

| **Hypothesis**                                                                                  | **Task**                                                                                     | **Evaluation Question**                                                            | **Results**               | **Participant Feedback**                                                    | **Suggestions for Improvement**                           |
| ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ------------------------- | --------------------------------------------------------------------------- | --------------------------------------------------------- |
| **H1** – Users can ask questions in natural language and understand the system’s responses.     | Ask a question about the dataset using natural language and interpret the system's response. | How confident do you feel about the accuracy and clarity of the system’s response? | 5 / 5 | "It was clear and easy to understand."                                      | Ensure more complex queries are handled better.           |
| **H2** – Users expect the system to present both query results and a written explanation.       | Ask a question about the dataset and check whether the response includes both data and a written explanation.                               | To what extent did the response meet your expectations in terms of including a clear written explanation? | 4 / 5 | "The response was understandable, but I wanted a bit more explanation."     | Add more detailed written explanations for queries.       |
| **H3** – Users perceive the dashboard as providing real-time data.                              | After updating data, check the dashboard for updated metrics.                                | Did the dashboard update as expected after the data was changed?                   | \[Yes/No] Yes              | "Yes, the dashboard updated correctly."                                     | No change needed.                                         |
| **H4** – Users understand standard deviation values in the dashboard.                           | Explain standard deviation in the context of the data.                                       | What does standard deviation mean to you in the context of data analysis?          | \[Understanding level] Medium   | "I need more context to fully understand standard deviation in the data."   | Provide tooltips or brief explanations for complex terms. |
| **H5** – Admins understand how alerts are displayed and can confirm alerts are saved correctly. | Review a created alert and confirm its accuracy.                                             | Did the summary of your alert clearly reflect what you intended to create?         | \[Yes/No] Yes | "Yes, the alert summary was clear and aligned with what I intended." - "It's missing a reference to which product it's about." | Add a clear reference to the associated product or object in the alert summary.|
| **H6** – Admins find it easy to edit alerts.                                                    | Edit an existing alert.                                                                      | How intuitive was the process of editing an existing alert?                        | 4 / 5 | "It was intuitive." - "I would add the product/object field so it can also be edited." - "There's no message indicating whether the alarm was modified or if an error occurred." |Add the option to edit the product/object - Show confirmation or error messages after editing.|
| **H7** – Users can interpret tabular data without additional explanation.                       | Ask a question that returns data in table format and explain what it represents.             | Did you feel confident in understanding the meaning of the table and its contents? | \[Yes/No] Yes                 | "Yes, I felt confident in understanding the table. The columns were labeled well, and I could immediately see what the data represented. However, the labels only appear when hovering the mouse over the bar, which can be a bit confusing. It would be more helpful if the labels were always visible, so I could easily see what is being measured without needing to interact with the bar."  | Positive experience with understanding the table. Suggestion: Make labels visible at all times rather than only on hover for better clarity.            |
| **H8** – Users find the chart type appropriate for the data.                                    | Ask a question that returns a chart and evaluate its suitability.                            | Do you think the chart type used (bar/pie) was the best choice?                    | \[Yes/No] Yes                 | "Yes, the chart type was appropriate. The bar chart worked well for comparing different categories. However, the pie chart is too large, which makes it harder to interpret in some cases. I think users should have the option to customize the chart type themselves, such as adjusting the size or choosing between different chart types like bar, pie, or line. Additionally, it would be great to customize the colors of the charts, especially since they can be downloaded. Allowing users to personalize these aspects would improve the overall experience."         | Positive experience with bar charts for comparison. Suggestion: Allow users to customize chart types, sizes, and colors for better flexibility and user control. |



