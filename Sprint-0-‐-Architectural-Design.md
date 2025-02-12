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
## System Dimensions
The system is designed to handle a low workload, supporting up to 10 concurrent users under normal operating conditions. The system doesn’t prioritize fast responses, but response times shall definitely remain within 90 seconds. The platform's containerized architecture, leveraging Docker, ensures seamless deployment. Additionally, the system shall maintain high availability and accessibility due to its web nature, functioning across various devices and automatically adapting its language to users’ browser settings (English or Spanish) to enhance the user experience.

## Scalability and Scope Limitations
The system is designed primarily for academic and research purposes rather than enterprise-level deployment; for that reason, the system is not intended to be highly scalable nor efficient when the number of users grow exponentially.

## Non Functional Requirements
1. The system shall give accurate and precise responses, according to the organization's database, ensuring reliability.
2. The system shall be accessible via a web-based interface, allowing compatibility across multiple devices, including desktop computers, laptops, tablets, and smartphones.
3. The system shall be developed following clean code principles and a well-structured architecture to facilitate long-term maintainability and debugging.
4. The system shall implement robust security measures, including user authentication, and access control mechanisms, to protect sensitive business information and ensure compliance with data protection regulations.
5. The system shall adhere to relevant legal and regulatory frameworks, ensuring compliance with data protection laws and industry standards.
6. The system shall leverage containerization technologies, such as Docker, to ensure seamless deployment across different environments, facilitating consistency, scalability, and ease of maintenance.
7. The platform should ensure that responses are generated within a maximum time of 90 seconds to maintain usability.
8. The application should provide multilingual support, automatically adjusting between English and Spanish based on the user’s browser settings to enhance usability.
9. The platform should provide an intuitive and user-friendly interface, ensuring ease of navigation and accessibility to improve user experience.
10. The system should provide real-time visual feedback, such as a loading indicator, within 1 second of receiving user input to enhance usability.

# Class Diagram
![Diagrama en blanco (14)](https://github.com/user-attachments/assets/64c12378-2546-472b-8d78-2a423b4f04bc)

# Class Diagram Explanation

## 1. User

### Description:
Represents system users who can interact with the chat, upload dataSet, and manage alerts.

### Methods:
- `CRUD()` → Methods for **creating, reading, updating, and deleting** users.
- `createAccount()` → Allows a new user to register.
- `login()` → Manages user authentication.

## 2. Chat
### Description:
Represents a conversation session with AI, where the user can ask multiple questions.

### Methods:
- `CRUD()` → Basic methods for managing chat sessions.
- `sendMessage()` → Sends a message in the chat for AI processing.

## 3. Question
### Description:
Represents each question submitted by the user within a chat.

### Methods:
- `CRUD()` → Methods for managing questions.

## 4. Response
### Description:
Stores the AI-generated response for a specific question.

### Methods:
- `CRUD()` → Methods for managing responses.
- `generateVisualResource()` → Generates visual resources like graphs or tables.

## 5. VisualResource
### Description:
Represents an additional visual resource, such as graphs or tables, generated along with a response.

### Methods:
- `CRUD()` → Methods for managing visual resources.

## 6. DataSet
### Description:
Represents a database uploaded by the user for analysis within the chat.

### Methods:
- `CRUD()` → Methods for managing dataSet.
- `uploadDataSet()` → Allows a user to upload a new dataSet.

## 7. Alert
### Description:
Allows users to create personalized alerts based on their data within the system.

### Methods:
- `CRUD()` → Methods for managing alerts.
- `notifyUser()` → Notifies the user when the specified condition is met.

## Key Relationships Summary
1. A `User` has multiple `Chats` and `Alerts` but only one `DataSet`.
2. A `Chat` has multiple `Questions` and `Responses`.
3. Each `Question` has a single `Response`.
4. Each `Response` can include multiple `VisualResources`.
5. Each `User` can create multiple `Alerts` and `Chats`.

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
![Components Diagram - CP2](https://github.com/user-attachments/assets/e257238c-b764-4b84-9cf7-280e60dce342)

# System Architecture Overview

This diagram represents the architecture of a web system composed of a **frontend**, **backend**, **file system**, **database**, and interaction with **external components** (OpenAI). Below is a detailed description of its main components:

## **1. Frontend (React)**
The frontend is developed using **React** and is responsible for handling the user interface. It includes various sections and components:

- **Router**: Manages navigation and routing within the application.
- **Admin**:
  - **Simulations Manager**: Manages simulations.
  - **Datasets Manager**: Handles dataset management.
  - **Roles Manager**: Manages user roles.
- **Auth**:
  - **Log In**: Interface for user authentication.
  - **Sign In**: Interface for new user registration.
- **Chats**: Handles chat interactions within the system.
- **Reports System**: Generates and displays reports.
- **Alerts System**: Manages alerts and notifications.
- **Profile**: Manages user profile details.
- **Services**: Facilitates communication between internal frontend components.

## **2. Backend (FastAPI)**
The backend is built using **FastAPI** and is responsible for data processing, authentication, and request handling:

- **Router**: Handles incoming requests and routes them to the appropriate controllers.
- **Admin**:
  - **Simulations Manager**: Manages simulations at the backend level.
  - **Datasets Manager**: Handles dataset operations.
  - **Roles Manager**: Manages user roles.
- **Auth**:
  - **Log In**: Endpoint for user authentication.
  - **Sign In**: Handles user registration.
- **Chats**: Service for managing chat interactions.
- **Reports System**: Handles report generation and storage.
- **Alerts System**: Manages notifications and alerts.
- **Profile**: Handles user profile management.
- **Utils**: Auxiliary functions and utilities.
- **Support Resources**: Backend support resources.
- **Files System**: Interacts with the file storage system.
- **LLM**: Interface for communication with language models (such as OpenAI).

## **3. File System**
The backend interacts with a file storage system that manages different types of data formats, including:

- **Excel (.xlsx)**
- **CSV (.csv)**
- **SQLite (.sqlite)**

These files can be processed and used within the system.

## **4. Database (MySQL)**
The **MySQL** database stores structured system data. It communicates with the backend via **LangChain**, indicating that natural language processing (NLP) might be applied to stored data.

## **5. External Component: OpenAI**
The system interacts with **OpenAI**, meaning that the backend sends requests and receives responses from OpenAI’s API, likely for AI-based text generation or natural language processing.

## **6. Communication Flow**
The diagram illustrates different types of communication:

- **Request/Response** (black arrows): Communication between the user, frontend, backend, and OpenAI.
- **Inter Process Communication (IPC)** (yellow arrows): Communication between the backend and the database/file system.
- **References** (gray lines): Indicate relationships between internal components.

## **Summary**
This system is a **web application** with a **React frontend**, a **FastAPI backend**, data storage in **MySQL**, and a **file system** for managing structured data. Additionally, it integrates **OpenAI** to provide AI-powered functionalities, likely leveraging **LLMs (Large Language Models)**.

