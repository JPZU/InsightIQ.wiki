# Section 1: Project Generalities

## Problem Description and Software Solution
### Problem Description
In today’s data-driven world, organizations face significant challenges in managing and extracting value from structured data. Manual processes for generating reports, monitoring data trends, and responding to critical situations are time-consuming, error-prone, and inefficient. Additionally, non-technical users often struggle to interact with complex databases, as this typically requires specialized knowledge of query languages like SQL.

These challenges highlight the need for solutions that address automation, data accessibility, and real-time decision-making. Specifically, the problem we are addressing is the lack of an intuitive and automated system that can:

1. Enable users to query data in natural language, eliminating the need for technical expertise in query languages like SQL.
2. Provide a system that is always available, ensuring users can access data without relying on a subject matter expert.
3. Automate the generation of periodic reports, reducing manual effort and improving efficiency.
4. Deliver real-time alerts for critical situations, such as low stock levels, to enable proactive decision-making.

## Software Solution
To address these challenges, we propose the development of an Intelligent Agent for Tabular Data Management. This software solution leverages Large Language Models (LLMs) to automate data interaction and provide actionable insights. The solution is divided into the following key components:

1. **Natural Language Query Interface:** Users will be able to interact with the system using natural language queries (e.g., “What is the current stock level of Product X?”). The system will process these queries, retrieve the relevant data, and provide accurate responses in real time, eliminating the need for technical expertise in query languages like SQL.
2. **Integration with Structured Data:** The solution will integrate seamlessly with existing relational databases (e.g., inventory management systems) to ensure that the data used for reporting, alerts, and queries is always up-to-date and accurate.
3. **User-Friendly Interface:** A simple user interface (UI) will allow users to configure alerts, view reports, and interact with the system without requiring technical expertise.
4. **Automated Report Generation:** The system will generate periodic reports based on predefined criteria, reducing the time and effort required for manual report creation.
5. **Real-Time Alerts:** The system will monitor data for critical conditions (e.g., low inventory levels or unusual trends) and emit alerts to relevant stakeholders, enabling quick responses to potential issues.

## Members and Roles

| Name                           | Email                          | Role                         |
|--------------------------------|--------------------------------|------------------------------|
| Manuela Castaño Franco         | mcastanof1@eafit.edu.co        | Tester / Developer           |
| Sara Valentina Cortes Manrique | svcortesm@eafit.edu.co         | UX Designer / Developer      |
| Santiago Neusa Ruiz            | sneusar@eafit.edu.co           | Scrum Master / Developer     |
| Jhonnathan Stiven Ocampo Diaz  | jsocampod@eafit.edu.co         | Architect / Developer        |
| Juan Pablo Zuluaga Pelaez      | jpzuluagap@eafit.edu.co        | Product Designer / Developer |

## Target Public and Context
### Target Public
1. **End-Users (Non-Technical Stakeholders):** Employees or managers who need to access data insights but lack technical expertise in querying databases (e.g., inventory managers, sales representatives, or financial analysts). They will interact with the system through a natural language interface to ask questions, view reports, and receive alerts. Example: An inventory manager asking, “What products are low in stock?”
2. **Technical/System Administrators:** IT staff or data engineers responsible for configuring and maintaining the system. They will set up the system, integrate it with existing databases, configure alert thresholds, and ensure the system runs smoothly. Example: A database administrator connecting the system to the company’s inventory management database.
3. **Third-Party Companies (Clients of the Company):** External organizations that contract the outsourcing company to develop and implement this solution for their specific needs. They will provide requirements, data sources, and feedback during the development and deployment process. Example: A retail company requesting a custom inventory management solution.

### Context Diagram
![Context Diagram](https://github.com/user-attachments/assets/2167a0be-c792-4041-9349-6d665a8ddc84)

### Software Environment
| Service           | Technology       | Description |
|------------------|----------------|-------------|
| **Backend**      | FastAPI (Python) | The backend will handle data processing, integration with LLMs, and communication with the database. FastAPI provides a lightweight structure and an understandable architecture, allowing us to use only the components we need. It is also an opportunity to work with an unopinionated framework while leveraging Python, a language we are already familiar with. |
| **Frontend**     | React            | The frontend will provide an intuitive user interface for interacting with the system. React was recommended by the product owner, and since we have previous experience with JavaScript-based frontend frameworks, we decided to use it for this project. |
| **Database**     | MySQL            | The system will integrate with relational databases where structured data (e.g., inventory, sales) is stored. MySQL is a well-known database that is easy to use. Since the team is exploring new tools on the backend and frontend, we chose a standard database to minimize future inconveniences. |
| **LLM Integration** | RAG using OpenAI | The system will use a Large Language Model with Retrieval-Augmented Generation to process natural language queries and generate responses. OpenAI was selected for its industry-leading security and compliance standards, aligning with the product owner's concerns. |
| **Deployment**   | AWS              | The system will be deployed in a cloud environment to ensure scalability and accessibility. AWS has a strong presence in the market and provides various services that facilitate deployment, making it a natural choice for our infrastructure. |

### Hardware Environment:
- **Servers:** The system will run on cloud-based servers, which can be scaled according to the client’s needs.
- **User Devices:** End-users will access the system via web browsers on desktops, laptops, or mobile devices.
- **Database Servers:** The relational databases will be hosted on dedicated servers or cloud-based database services.


## Iteration Process Description
![p2flowchart drawio](https://github.com/user-attachments/assets/6230a454-e9c0-4f7b-9294-58eca922cd17)

## Glosary
* **Alert System**: A mechanism for monitoring and notifying users of specific conditions.
* **API (Application Programming Interface)**: A set of rules for software communication.
* **Backend**: The server-side part of a software application.
* **Cloud Computing**: The delivery of computing services over the internet.
* **Endpoint**: A specific URL or URI in an API representing a function or resource.
* **FastAPI**: A modern, fast web framework for building APIs with Python.
* **Fine-Tuning**: Adapting a pre-trained model to a specific task or domain.
* **Frontend**: The user-facing part of a software application.
* **LLM (Large Language Model)**: An AI model trained to understand and generate human-like language.
* **MVP (Minimum Viable Product)**: The most basic version of a product with core features.
* **Natural Language Processing (NLP)**: A field of AI focused on human-computer language interaction.
* **ORM (Object-Relational Mapping)**: A technique for interacting with databases using objects.
* **RAG (Retrieval-Augmented Generation)**: A framework that combines retrieval and generation for enhanced responses.
* **Relational Database**: A type of database that stores data in tables with rows and columns.
* **Report Generation**: The process of automatically creating data summaries or analyses.
* **Request out of scope**: A request that the system cannot fulfill due to limitations in its capabilities or permissions. For example, the system can answer queries and generate reports, but it cannot modify the database directly. When the user makes a request that is out of scope, the system reports that it cannot make the request and explains the reasons.
* **Structured Data**: Data organized in a predefined format, such as tables.
* **Synthetic Data**: Artificially generated data that mimics real-world data.
* **User Experience (UX)**: The overall experience of a user interacting with a product.
* **User Interface (UI)**: The visual and interactive part of a software application.

# Section 2: Needs Determinations
To define the key functionalities of this development, we considered the inputs obtained from our Product Owner meeting, as well as the specification document available at the following link: .

Based on this information, we followed the structure presented in the following image to write the requirements: 
![image](https://github.com/user-attachments/assets/ced44394-5a70-48be-be0e-28d0af67dd1f)

As a result of this analysis, the following functional requirements (FR) were identified and defined:
## Functional Requirements
- FR1: The system shall provide the user with the ability to ask questions in natural language through the chat.
- FR2: After the user submits a new message in the chat, the system shall interpret the content and generate the corresponding response.
- FR3: If the user requests a visual resource along with the response, the system should display a plot or table with the corresponding data.
- FR4: The system could provide users with the ability to export answers in different formats such as **CSV** or **Excel**.
- FR5: if the user isn't registered, the system shall allow it to create an account.
- FR6: If the user is logged in, the system should allow them to create personalized alerts for the data uploaded to the platform.
- FR7: In case the user tries to modify the information in the loaded database, the system should display an error message indicating that no changes can be made.
- FR8: The system shall provide the user with the ability to create an account.
- FR9: The system shall be able to maintain a chat history.


## Background Scan
Currently in the market, there are 3 platforms/applications that are similar to this project.

1. **Claire GPT**: Developed by Informatica, Claire GPT is a GenAI-powered data management assistant, which uses Large Language Models (LLMs) to deliver a natural language-based chat interface that automates complex data management workflows and increases productivity for data teams. It's a personalized assistant, which runs on the business data provided to it. It enables non technical users to access and analyze datasets. It is able to generate monthly reports, and also send relevant notifications. Available at: https://www.informatica.com/about-us/claire.html 

![Captura de pantalla 2025-02-09 202711](https://github.com/user-attachments/assets/a755453d-3c60-49a5-98a9-08567422ab95) 

![Captura de pantalla 2025-02-09 202738](https://github.com/user-attachments/assets/02b23c7c-053e-4d30-903f-bbdb6081733a)


2. **CustomGPT.ai**: It’s a no-code platform based on ChatGPT-4 for creating AI agents for a specific business or organization. It's tailored to the business model and needs, since it is able to ingest all the data that the user wishes to share with it, such as PDF documents, videos, google docs, google drive files, etc. The result is a personalized AI chatbot. It guarantees no “hallucinations” from the resulting AI agent. However, since it runs on ChatGPT-4, it doesn’t generate monthly reports for example, nor send notifications. Available at: https://customgpt.ai/ 

![Captura de pantalla 2025-02-09 204940](https://github.com/user-attachments/assets/e2ea5b2a-7d65-4291-8b79-c6cc1749e99c)

![Captura de pantalla 2025-02-09 210003](https://github.com/user-attachments/assets/2824a94a-8e6d-4ac0-8192-a409857f88dc)


3. **Watsonx**: Developed by IBM, Watsonx is a comprehensive AI platform designed for enterprise applications. It offers tools for building, training, and deploying custom LLMs, allowing businesses to fine-tune models using their proprietary data while ensuring data privacy and security. Available at: https://www.ibm.com/es-es/watson 

![Captura de pantalla 2025-02-09 210216](https://github.com/user-attachments/assets/ea43f1e6-4cd8-4ff7-9012-40dfd827620e)

Our AI is designed for ease of use. No overwhelming options, no need to adjust tones or styles—just a simple, intuitive tool that works right out of the box. Whether you’re a business owner, a manager, or an employee, this AI fits seamlessly into your workflow, helping you focus on what matters most: making smarter, faster, and more informed decisions.

Motto: “AI that feels like part of the team

# Section 3: User Story Mapping and Product Backlog

## Story Mapping
This is the preview of the board build on Miro. To view in detail please access to this [**link**](https://miro.com/welcomeonboard/OXJwSTdYb0tMRzNOTmpaQ1JxK3piTk9MZzV4bWZJb0tJbFFJdnp0ZlVBeGRjbDVZa1FMK1IrQnZZbkdXY2VRRGpIQ0hqUVEyV1NCeVBQcVdYYWZCdkViV0JsSVNLdW9CSGk1UGU1MmgvdENtQ1ZyMjRJc0pNNklMSEpjV2x5ZU5BS2NFMDFkcUNFSnM0d3FEN050ekl3PT0hdjE=?share_link_id=767695780752).

![image](https://github.com/user-attachments/assets/d95068a7-48b2-4d3e-ac6a-93549b8de1c3)
## Backlog
[The backlog](https://github.com/users/JPZU/projects/2/views/4) contains 21 user stories, divided on 3 sprints. The platform used is GitHub Projects.

![image](https://github.com/user-attachments/assets/21266fc1-050d-4839-95ba-224eb58d8774)

## Sprint 1 Planning
[Here](https://github.com/users/JPZU/projects/2/views/7) you can see the stories for the Sprint 1, each one with its own acceptance criteria and corresponding labels.

![image](https://github.com/user-attachments/assets/4e707a5a-b1ab-4d20-b6c3-1c7f683b0e52)