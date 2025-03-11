# Introduction
This prototype represents the implementation of key user stories for the project, focusing on user interaction, data visualization, and dataset management. The goal is to provide an interactive and intuitive interface that allows users to ask questions in natural language, visualize data effectively, and manage datasets efficiently.

This prototype is designed with a user-centered approach, focusing on usability, innovation, technical feasibility, and aesthetic quality. The interactive version serves as a functional prototype, allowing users to explore the core features of the system. Future iterations will refine and expand the functionalities based on feedback and testing.

# User Flow

## 1. Asking Questions in Natural Language

1. Accessing the Feature: Users can access the "Asking Questions in Natural Language" functionality in two ways:
 - Via the sidebar: Clicking on the "Chat" option.
 - From the homepage: Clicking on the "Natural Language Queries" card.

2. Querying the Data: Once on the query page, users can input questions related to a predefined dataset. By default, the system uses the Titanic dataset, which is loaded as a table in the database.

3. Processing the Question: The user enters a query in natural language, for example: "How many people survived?". Then, the system processes the query and translates it into an SQL statement. Finally, the query is executed on the database to extract relevant information.

4. Displaying the Answer: The system returns a well-formatted response showing input, output and the query executed.
