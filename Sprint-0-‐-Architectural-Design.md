# Scope
The **Minimum Viable Product (MVP)** will focus on delivering the **Core Features** of the Intelligent Agent for Tabular Data Management, as agreed upon with the Product Owner. These features represent the essential functionality required to address the primary problem and provide value to the users. The **Other Features**, while important for the complete solution, will be considered out of scope for the MVP and may be developed in future iterations.
## MVP Scope
1. Integration of Data and Generation of Synthetic Data: The system will integrate with structured data sources (relational databases) and synthetic data for testing and validation purposes.

2. Development of the LLM Agent for Interaction with Relational Tables: The LLM agent will be capable of processing and interacting with relational data, enabling users to query and retrieve information from structured tables.

3. Natural Language Query Responses: The system will allow users to ask questions in natural language (e.g., “What is the current stock level of Product X?”) and provide accurate responses based on the data.

4. User Interface (UI) for Interaction and Configuration: A basic user interface will be developed to allow users to interact with the system (e.g., submit queries, view responses) and configure basic settings.

## Out of Scope for MVP

1. Generation of Periodic Reports: Automated generation of periodic reports (e.g., daily, weekly) will not be included in the MVP but is planned for future development.

2. Automatic Alert Generation: The system will not include automatic alerts for critical situations (e.g., low inventory levels) in the MVP, but this functionality could be added later.

3. Evaluation and Continuous Improvement Pipeline: The MVP will not include a pipeline for continuous evaluation and improvement of the LLM agent, though this is a planned feature for the complete solution.

# System Dimensions and Non-Functional Requirements
Describes expected system performance, including response times, number of users, requests per second, and other metrics that clarify the scale of the system’s intended environment. Additionally, includes any relevant non-functional requirements such as security, accessibility, and usability.

# Domain Modeling
Identifies and describes the key entities that make up the business domain and the proposed solution. This section should also include diagrams that illustrate how these entities relate and interact, such as class diagrams, entity-relationship diagrams, or bounded context diagrams.

# Component Descriptions
| **Component**      | **Description** |
|--------------------|----------------|
| **User's Browser** | The entry point for users to interact with Soft Serve Analytics. The application is designed as a web-based tool, meaning users only need a modern browser (Chrome, Firefox, Edge, Safari) and an internet connection. The browser communicates with the frontend by sending requests and receiving responses. |
| **Frontend** | Developed using React.js, this component provides the graphical user interface (GUI). It is responsible for rendering pages, capturing user input, and sending API requests to the backend. Since the frontend is decoupled from the backend, it allows design flexibility and independent UI updates. |
| **Backend** | Powered by FastAPI, the backend serves as the system’s core. It handles business logic, processes requests from the frontend, interacts with the database, manages files, and communicates with external services (such as the LLM service). It acts as the intermediary between all system components. |
| **Database** | A MySQL-based database stores user data, alerts, reports, and other structured information. It ensures data persistence, integrity, and security, allowing each user to have personalized and isolated data storage. |
| **File System** | Handles file storage for user uploads and metadata management. When a user submits a file for evaluation, this component ensures that the file is securely stored and retrieved when needed. |
| **LLM Service** | The intelligence layer of the system, provided by OpenAI. It processes natural language queries, performs complex analyses, and enhances user interactions by providing AI-driven insights. The backend communicates with this service via API requests. |


# System Components Diagram
![image](https://github.com/user-attachments/assets/f7788322-0952-4121-8472-02bb0a2689e5)
