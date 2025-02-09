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
Lists and describes the components and subsystems of the project’s architecture. A component is understood as a modular, self-contained unit that performs a specific function within the system. Each component has its own functionality and may interact with other components through well-defined interfaces.

# System Components Diagram
A diagram illustrating the system’s architectural solution. The design should be justified based on the type of application and the prioritized non-functional requirements.