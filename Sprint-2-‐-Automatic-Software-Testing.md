# Tests for User Stories
| User Story | Type of Test | Justification |
|------------|---------------|----------------|
| US1 - Validate response fields | Unit Test | Verifies that the endpoint response contains the necessary data so it can be correctly displayed to the user. |
| US1 - Validate OpenAI API connection | Integration Test | Ensures the connection with the server is working properly and that it is accepting questions. |
| US3 - Reply to missing-information questions | Unit Test | Simulates a scenario where the question and the database are unrelated to verify if the system returns the correct output. |
| US3 - Exceptions in Database access | Unit Test | Validates that when performing queries with fields not defined in the database, an appropriate error-handling mechanism is triggered. |
| US4 - Efficient Time Response | Performance Test | Ensures that a query involving all system components returns a result in less than 30 seconds. |

# Ejecución de Pruebas en PR
- Ejecutar las pruebas en cada propuesta de cambio que se realice al código.
- Evitar fusionar código que no pase las pruebas.

# Coverage
- Qué es y cuánto porcentaje vamos a cubrir
- Dependencias, instalación
- Correr

# Análisis estático de código