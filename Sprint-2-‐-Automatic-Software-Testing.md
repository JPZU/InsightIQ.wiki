# Tests for User Stories
| User Story | Type of Test | Justification |
|------------|---------------|----------------|
| US1 - Validate response fields | Unit Test | Verifies that the endpoint response contains the necessary data so it can be correctly displayed to the user. |
| US1 - Validate OpenAI API connection | Integration Test | Ensures the connection with the server is working properly and that it is accepting questions. |
| US3 - Reply to missing-information questions | Unit Test | Simulates a scenario where the question and the database are unrelated to verify if the system returns the correct output. |
| US3 - Exceptions in Database access | Unit Test | Validates that when performing queries with fields not defined in the database, an appropriate error-handling mechanism is triggered. |
| US4 - Conversation History | Unit Test | Validates that when asking a question to the agent, the string used for the context has the 10 questions ans answers the user did before, which are queried from the database. |
| US6 - Efficient Time Response | Performance Test | Ensures that a query involving all system components returns a result in less than 30 seconds. |
| US9 - Data Visualization in Charts | Integration Test | The most appropriate test is Integration Testing. This is because the functionality described in the user story involves several components working together to achieve a seamless user experience. |
| US10 - Data Visualization in Tables | Integration Test | The most appropriate test is Integration Testing. This is because the functionality described in the user story involves several components working together to achieve a seamless user experience.  |
| US12 - Downloading Tables | E2E Test | For the chart export feature, E2E testing is critical because it validates the full interactive experience that a real user would go through—submitting a query, rendering a chart, selecting an export format (PNG, JPG, or PDF), and successfully downloading the visual asset.  |
| US13 - Alarm Management with Natural Language | Integration Test | This test suite checks the integration between the API layer and the alarm management logic, simulating user interactions for creating, listing, updating, and deleting alarms using natural language. Mocking and endpoint calls ensure that components work together as expected.  |
| US17 - Database Management Interface | Integration Test | These tests verify the correct interaction between the API, file upload mechanism, and the database. They confirm that default tables are available, CSV and Excel files can be uploaded to create new tables, and previous tables are correctly replaced—ensuring the backend logic is properly integrated. |
| US21 - Detailed Report Generation | Unit Test | Verifies that the `/detail-report` endpoint returns the required report structure with the expected markdown sections ("Inventory Status Summary", "High and Low Turnover Products", "Restocking Recommendations", "Conclusion"). The test uses mocking to isolate the logic and avoid dependency on external services like the LLM agent. |
| US21 - Detailed Report Generation | Unit Test | Verifies that the `/detail-report` endpoint returns the required report structure with the expected markdown sections ("Inventory Status Summary", "High and Low Turnover Products", "Restocking Recommendations", "Conclusion"). The test uses mocking to isolate the logic and avoid dependency on external services like the LLM agent. |
| US22 - Database conection | Unit Test | the goal is to ensure that the system can correctly connect to the database, configure migrations, and maintain data integrity while using the ORM system. Since this involves testing a component's internal behavior, unit tests are the most appropriate choice. |
| US23 - Downloading Tables | E2E Test | End-to-End (E2E) testing is the most appropriate approach for validating the table export functionality because it simulates the real user experience from start to finish. Furthermore, E2E testing confirms the integration between the frontend and backend, and that user feedback (such as success or error messages) is displayed as expected.  |

# Running Tests on Pull Requests

Software development is an incremental process. To ensure that new changes do not negatively affect existing functionality, automated test pipelines are essential. In our project, we use GitHub Actions combined with Pytest to automatically trigger test runs on every pull request.

Every time a contributor opens a pull request to merge new code into the main branch, the pipeline will validate that all components continue to work correctly under the new version. If any test fails, the code cannot be merged.

Branch protection rules are enabled to enforce test success as a prerequisite for merging changes, ensuring reliability and preventing regressions.


# Code Coverage Policy
**Code coverage** is a metric that indicates the percentage of your codebase that is executed when your test suite runs. It helps identify untested parts of your application and ensures that your most critical logic is protected against unexpected behavior.

All new code contributions must be accompanied by relevant tests. We recommend the following guidelines:

- Maintain at least **90% code coverage**.
- Ensure that **all public methods** are tested.
- Cover **critical branches and logic paths**, especially those with potential edge cases.

## Measuring Code Coverage

We use [`pytest-cov`](https://pypi.org/project/pytest-cov/) to measure and report code coverage.

To install the package:
```bash
pip install pytest-cov
```

Run tests with coverage:
```bash
pytest --cov
```