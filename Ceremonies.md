# Sprint 0
## Weekly 1 - Team
- **Date:** 05/02/2025
- **Type:** Planning
- **Evidence:** Since the meeting took place at the university, no evidence is available.

### Overview
In our recent team meeting, we focused on laying the groundwork for our LLM-based intelligent agent project, which leverages structured data. This session was pivotal in aligning our goals and setting the stage for the project's development. Here are the key outcomes:

#### 1. Roles & Tasks
- **Assignment:** Each team member has been assigned specific responsibilities tailored to their expertise to maximize project efficiency and output.

#### 2. Collaborative Efforts
- **Architectural Design:** Recognized as one of the most complex segments due to its intricate diagrams, this section will require a collaborative approach to tackle effectively.

#### 3. Project Timeline
- **Milestones:** We have established clear milestones to ensure we track our progress effectively and adhere to our project schedule.

#### 4. Next Steps
- **Task Commencement:** All team members will start on their designated tasks, with scheduled regular check-ins to maintain project alignment and address any emerging challenges.


## Weekly 1 - Product Owner
- **Date:** 03/02/2025
- **Type:** Planning
- **Evidence:**
![image](https://github.com/user-attachments/assets/7a14cf5e-6a29-4417-960e-f78ea7b12396)
![image](https://github.com/user-attachments/assets/f3bed8b5-fd3f-4f71-9ecc-9c3c5a44cbec)


### Overview
During our recent meeting with Leon, our product owner from SoftServe, we discussed the project objectives and addressed key questions concerning our upcoming development of an LLM-based intelligent agent. Below is a summary of the key points covered during the meeting.

### Project Objectives
- **Reiteration of Goals:** Leon reiterated the primary objectives, which focus on developing an LLM-based intelligent agent that integrates structured data.

#### 1. Database Clarification
- **Database Use:** Leon recommended using a relational database filled with synthetic data on a topic of our interest. This approach avoids any direct connection to SoftServe’s actual databases at this stage.

#### 2. RAG vs. Fine-Tuning
- **Research Task:** The team was tasked to explore and understand the differences between Retrieval-Augmented Generation (RAG) and fine-tuning techniques to determine the most suitable approach for our project.

#### 3. Technology Stack
- **Programming Language:** Python has been confirmed as the programming language of choice.
- **Framework:** FastAPI will be used as the development framework, supporting our needs for rapid development and performance.

#### 4. Next Steps
- **Upcoming Meeting:** The next meeting will involve Leon’s colleague, the originator of the project, to finalize the requirements and clarify further expectations.

#### 5. Conclusion
The meeting was highly productive, providing us with a clearer direction regarding the database usage, technical approach, and the next steps in our project development.

## Weekly 2 - Team
- **Date:** 05/02/2025
- **Type:** Stand-up
- **Evidence:** Since the meeting took place at the university, no evidence is available.

### Overview
- Division of tasks for the Sprint 0 delivery
- Assignment of roles in the team
- Q&A

## Weekly 2 - Product Owner
- **Date:** 07/02/2025
- **Type:** Stand-up
- **Evidence:**
![image](https://github.com/user-attachments/assets/8c825065-1bc6-41a5-aec3-58e986cd885c)


### Overview
In this weekly meeting, we reviewed progress, clarified expectations, and discussed next steps for the project. Here’s a summary:

#### 1. Project Expectations Recap:
- **Core Deliverables:** Synthetic data generation, user interface development, integration with an LLM, natural language query handling.

#### 2. Extra Features
- Report generation, automated alerts.

#### 3. Progress on Synthetic Data Tools
- We shared updates on our research into tools for generating synthetic data.

#### 4. RAG vs. Fine-Tuning Discussion
- The product owners explained the concept of Retrieval-Augmented Generation (RAG) and its impact on the industry.
- It was agreed that RAG is the preferred approach for our solution, as Fine-Tuning could be more resource-intensive (both financially and academically).

#### 5. Technical Recommendations
- **Use of Lambdas:** It was recommended to use AWS Lambdas (or similar serverless functions) to handle the conversion of queries into vectors. These Lambdas can transform natural language inputs into numerical representations for processing.
- **Logging Interactions:** All user interactions with the system must be logged and stored for future analysis, model improvement, and auditing purposes.

#### 6. Next Steps
- Continue researching synthetic data tools.
- Finalize task assignments and begin execution.
- Focus on implementing RAG as the core technique for our LLM integration.

## Weekly 3 - Product Owner
- **Date:** 10/02/2025
- **Type:** Planning
- **Evidence:**
- https://www.youtube.com/watch?v=v05etLi75F0&ab_channel=SantiagoRuiz
![meeting-product-owner](https://github.com/user-attachments/assets/c246f34b-223d-4695-ad9a-55a77ff4626d)

### Overview
We held another meeting with the product owner to discuss progress and clarify key aspects of the project. Here’s a summary of what was discussed:

#### 1. Synthetic Data Generation: 
- The synthetic data must be generated by us through the application. We need to find or create a custom script to achieve this and integrate it into the system.

#### 2. Frontend Framework Recommendation: 
- When asked about the preferred framework for the frontend, the product owner recommended using React.

#### 3. Functional Requirements Review: 
- We reviewed the functional requirements, and the product owner suggested some corrections to better align with the project goals.

#### 4. Non-Functional Requirements: 
The product owner provided guidance on the non-functional requirements, emphasizing the following:
- **Security and Scalability:** These are not a priority for now.
- **Usability:** The system should be user-friendly.
- **Performance:** Focus on the number of users the MVP can handle and the speed of the system.
- **Maintainability:** Ensure clean code and a well-designed architecture.
- **Portability and Compatibility:** Use containers (e.g., Docker) and ensure mobile accessibility.
- **Localization:** Support at least Spanish and English (lang).
- **Regulatory Compliance:** Be aware of legal and regulatory constraints regarding what can and cannot be used.

## Weekly 3 - Team
- **Date:** 10/02/2025
- **Type:** Planning
- **Evidence:**
![meeting-team](https://github.com/user-attachments/assets/f6ac1d65-cf59-4fa2-9619-4751f581d702)

### Key Points

#### 1. Refinement of Functional Requirements:
- Updated requirements based on discussions with Leon.
- Documented changes for clarity and alignment.

#### 2. Delivery Progress Review:
- Assessed the current state of the delivery.
- Identified pending tasks and areas needing completion.

#### 3. User Stories:
- Defined and detailed each user story.
- Established clear acceptance criteria for all stories.

#### 4. Mockups Review:
- Evaluated existing mockups and pinpointed required changes.
- Added new elements to improve the mockups.

# Sprint 1
## Weekly 1 - Product Owner
- **Date:** 17/02/2025
- **Type:** Retrospective & Planning
- **Evidence:**
![p2-week1sprint1](https://github.com/user-attachments/assets/7ccd26a1-33a8-400a-be1b-ec9038bc1d6b)
After presenting our delivery, we held a retrospective meeting with the product owner to review progress and identify areas for improvement. Here are the key points discussed:
### Key Points

#### 1. Alert Creation via LLM:
- Instead of using a form, alerts should be created through the LLM (Large Language Model) to streamline the process.

#### 2. Backlog Reorganization:
- The "To Do" section should be renamed and restructured into Product Backlog and Sprint Backlog for better clarity and organization.

#### 3. Limit on User Stories in Progress:
- A maximum limit should be set for the number of user stories in progress to avoid bottlenecks and ensure focus.

## Weekly 1 - Team
- **Date:** 19/02/2025
- **Type:** Retrospective & Planning
- **Evidence:**
![week1-team1](https://github.com/user-attachments/assets/24898ab8-8fc2-4cc9-ba86-36a95aca4296)
After the retrospective, we held a meeting to review Sprint 1 requirements and clarify doubts about the project documentation.
### Key Points

#### 1. Sprint 1 Requirements:
- Reviewed deliverables and tasks for Sprint 1.

## Weekly 2 - Product Owner
- **Date:** 24/02/2025
- **Type:** Planning
- **Evidence:**
![week2-product-ow](https://github.com/user-attachments/assets/52b684e1-bd07-4480-8cf4-8fdcec9dd6c5)
We presented the progress made so far. Here’s a summary of what was demonstrated and discussed:
### Key Points

#### 1. Key Advancements:
- Chat Functionality: The chat now supports asking questions using custom data (our own dataset), marking a significant milestone in integrating the LLM with structured data.
- Dashboard Development: A functional dashboard was showcased, which includes basic analytics for the custom data. This provides initial insights and visualizations of the data.

## Weekly 2 - Team
- **Date:** 26/02/2025
- **Type:** Planning
In the team meeting, we discussed the new proposed structure for the project, which includes significant changes to improve organization and scalability. Here’s a summary of the key points:
### Key Points

#### 1. Backend Restructuring:
- The backend will now be split into services to enhance modularity, maintainability, and scalability.
- Each service will handle a specific functionality, making the system more robust and easier to manage.

#### 2. Frontend with Vue.js:
- We reviewed how Vue.js works and its role in the project.
- The team discussed best practices for integrating Vue.js with the restructured backend services.

## Weekly 3 - Product Owner
- **Date:** 03/03/2025
- **Type:** Planning
- **Evidence:**
![image](https://github.com/user-attachments/assets/7cb74932-484e-45fd-bc64-9fb5935d8b07)

We presented the latest progress on the project and received valuable feedback. Here’s a summary of what was discussed:
### Key Points

#### 1. Key Advancements:
- Synthetic Data Generation: Demonstrated advancements in generating synthetic data. The product owner recommended implementing a feature in a future sprint to allow the synthetic data to be added to the original CSV file used for its generation. This will help maintain data consistency and provide a more comprehensive dataset.
- Graphing Functionality: Showcased progress on the graphing functionality, including visualizations and analytics based on the data.

## Weekly 3 - Team
- **Date:** 08/03/2025
- **Type:** Planning
- **Evidence:**
![image](https://github.com/user-attachments/assets/9d755fe4-6ea5-474f-a265-eef53c86d62c)
In the team meeting, we focused on reviewing progress and planning the integration of all components. Here’s a summary of the discussion:
### Key Points

#### 1. Key Advancements:
- Progress Review: We discussed the current state of development and the advancements made by each team member.
- Integration Plan: First, push changes to the development branch. Then, perform merges of completed features into the merge branch. Finally, test the merged code to ensure functionality and identify any issues.


## Weekly 4 - Product Owner
- **Date:** 10/03/2025
- **Type:** Planning
- **Evidence:**
![image](https://github.com/user-attachments/assets/85c6fd49-5dc7-4640-aa77-99009ad34265)
In the latest meeting with the product owner, we presented progress and discussed key technical and testing aspects. Here’s a summary based on the notes:
### Key Points

#### 1. Key Advancements:
- Progress on Synthetic Data Generation: The synthetic data generation feature now displays the generated information in tables, improving readability and usability. Discussed data partitioning to avoid overloading the model, which could lead to inaccuracies or "hallucinations". The product owner suggested determining the optimal data size for processing (e.g., why 40 records?) and ensuring the model handles data efficiently.
- Data Representation: Showcased the table-based representation of data, which provides a clear and structured view of data.
- Testing Approach: Discussed how to orient tests to validate functionalities
 - Acceptance Tests: These can be manual or automated and focus on verifying that features meet requirements.
 - Unit Tests: Focused on the backend to ensure individual components work as expected.

# Sprint 2
## Weekly 1 - Product Owner
- **Date:** 18/03/2025
- **Type:** Planning
- **Evidence:**
![image](https://github.com/user-attachments/assets/f7133214-4463-49ec-a770-51dd32dbbd79)
### Key Points

#### 1. Key Advancements:
- Sprint Discipline & Focus: Addressed urgency to avoid delays, with emphasis on incremental progress (no last-minute work).
- Enhanced Data Export: Expanded functionality to support downloading tables (previously only graphs) generated by the agent.
- Bilingual Support:
  - Backend: Dual-language prompts (English/Spanish) for LLM interactions.
  - Frontend: lang folder for UI localization (i18n).
-  Guardrails Integration: Implemented for handling missing information and out-of-scope queries, improving response reliability.

## Weekly 1 - Team
- **Date:** 30/03/2025
- **Type:** Planning
- **Evidence:**
![image](https://github.com/user-attachments/assets/ee620443-c94c-423e-b524-6fd56924ec42)

In the team meeting, we focused on reviewing progress and planning the integration of all components. Here’s a summary of the discussion:
### Key Points

#### 1. Key Advancements:
- Bilingual Support (Manuela): Ready to demo implementation across multiple views (UI translations).
- Chat History (Santiago): Enhanced features for conversation tracking/retrieval to showcase.
- Chart Downloads (Stiven): Successfully implemented export functionality for visualizations.

## Weekly 2 - Product Owner
- **Date:** 31/03/2025
- **Type:** Planning
- **Evidence:**
![image](https://github.com/user-attachments/assets/04084da2-ecca-4e3e-8dfb-6aa807714da1)
![image](https://github.com/user-attachments/assets/ee58fa17-1831-486d-8c29-994c9e2221cc)
### Key Points

#### 1. Key Advancements:
- Backlog Review & Task Prioritization: Demonstrated current backlog status. 
- New Recommendation: "Implement table export capability alongside existing graph downloads"
- Translation Feature: Implemented language translation interface. Resolved question about synthetic data prompt translation: Product Owner (Leon) confirmed: "Keep original English prompts for data generation". Rationale: Maintains consistency in data generation quality.
- Conversation History Improvements: Enhanced interactivity in chat interface. New restriction: Users can only access their own conversation histories. Security measure to prevent cross-user data access

## Weekly 2 - Team
- **Date:** 06/04/2025
- **Type:** Planning
- **Evidence:**
![image](https://github.com/user-attachments/assets/4e20ac4d-f986-4317-b1ae-ea1106450fa8)

In the team meeting, we focused on reviewing progress and planning the integration of all components. Here’s a summary of the discussion:
### Key Points

#### 1. Key Advancements:
- Alerts Model Updates: Implemented changes to the alerts logic (specific improvements to be detailed in the demo).
- Migrations Issues: Identified and documented problems in data migrations that require fixes.

## Weekly 3 - Product Owner
- **Date:** 07/04/2025
- **Type:** Planning
- **Evidence:**
![image](https://github.com/user-attachments/assets/13f43b51-33ef-4852-b1e5-0091e1f81e3b)
### Key Points

#### 1. Key Advancements:
- Report Feature Review: Pablo presented the first version of the reports functionality. Product Owner (León) noted it resembled a dashboard more than traditional reports, but acknowledged significant improvements over previous versions.
- Main Feedback: Need to adjust design to follow standard report format (less interactive, more document-style).
- Resolution: Team will prioritize report layout redesign while maintaining all other approved functionalities.

## Weekly 3 - Team
- **Date:** 16/04/2025
- **Type:** Planning
- **Evidence:**
![image](https://github.com/user-attachments/assets/fbcd81a9-7119-42ca-88fd-385e22270848)

In the team meeting, we focused on reviewing progress and planning the integration of all components. Here’s a summary of the discussion:
### Key Points

#### 1. Key Advancements:
- Team Allocation: Clearly divided delivery items among team members (specific features/modules assigned).
- Bilingual Support (Manuela): Urged completion of core functionalities ASAP to seamlessly integrate language switching.
- Action Items:
  - Finish pending features to unlock bilingual support rollout.
  - Each member to write tests for their assigned modules.

## Weekly 4 - Product Owner
- **Date:** 21/04/2025
- **Type:** Planning
- **Evidence:**
![image](https://github.com/user-attachments/assets/26879cb6-9b5f-47df-8148-b6da6374ace4)

### Key Points

#### 1. Key Advancements:
- Final Reports Version Demo: Presented the refined report format incorporating previous feedback (more document-like, less dashboard-style).
  - Client Feedback: Acknowledged improvement but requested an embedded chat feature for dynamic report customization (e.g., modifying date 
  ranges/metrics via prompts). Example: "Show last 6 months of accumulated sales instead of last month."
  - Decision: Postponed to next sprint due to time constraints.
- Alarms System Progress: Could not be reviewed due to time limitations (PO had to leave early).

# Sprint 3
## Weekly 1 - Team
- **Date:** 02/05/2025
- **Type:** Planning
- **Evidence:**
![image](https://github.com/user-attachments/assets/59f59f0f-4e6c-45d0-ad70-afdd2fc0c2b1)

### Key Points
#### 1. Key Advancements:
- User Story Assignments: Each member was assigned specific user stories from the backlog, aligning with their expertise.
- Wiki Documentation Tasks: Assigned sections of the wiki documentation to complement code deliverables.
- Immediate Next Steps: Begin work on assigned user stories, daily/weekly standup updates on progress/blockers.

## Weekly 1 - Product Owner
- **Date:** 05/05/2025
- **Type:** Planning
- **Evidence:**

![image](https://github.com/user-attachments/assets/22cfd170-262d-411f-a4b2-edc32a4c353f)

### Key Points
#### 1. Key Advancements:
- Business Plan Functionality: We will incorporate a feature to define prompt limits for users as part of the business plan. The application should be able to track and regulate user access when those limits are reached.
- Product Robustness: The team must ensure a solid and seamless user experience across all functionalities, maintaining the ability to query data regardless of the specific use case.
- Feature Exploration: We will explore similar applications to identify appealing features or design elements that could be adapted and implemented in our product.
- User Guidance: It’s important to provide clear instructions to users on how to effectively use the application.

# Sprint 3
## Weekly 2 - Product Owner
- **Date:** 16/05/2025
- **Type:** Planning
- **Evidence:**

![image](https://github.com/user-attachments/assets/02787ba0-cf3c-423e-a311-c898c0b49bec)

### Key Points:
- Project Presentation at SoftServe: 
   - Prepared to showcase the project’s progress and deliverables.
   - Highlighted key features, challenges, and lessons learned.

- Team Feedback on the Project:
   - Satisfaction Level: Shared whether the team enjoyed working on the project.
   - Difficulty Assessment: Discussed if the project was easy/challenging and why.

- Next Steps:
   - Incorporate feedback for future improvements.
