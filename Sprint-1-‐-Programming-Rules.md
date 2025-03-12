# Static Code Analysis

Static code analysis is a method of debugging by examining source code before a program is run. This technique ensures code quality, adherence to coding standards, and early detection of potential issues.

## Backend Tools

For our Python backend, we implemented the following tools:

- **autoflake**: Removes unused imports and variables.
- **autopep8**: Automatically formats Python code to conform to the PEP 8 style guide.
- **flake8**: Checks the code for compliance with PEP 8 and identifies potential errors.
- **isort**: Sorts and organizes import statements.

Python follows the [PEP 8 style guide](https://peps.python.org/pep-0008/), which provides conventions for writing readable code. Our team was familiar with these tools, facilitating easy integration. We configured `flake8` with the following settings:

```ini
[flake8]
ignore = E501, E722, W503
exclude = venv, __pycache__, __init__.py
```

This configuration ignores specific warnings and excludes certain directories and files from analysis.

## Frontend Tools

For our TypeScript-based frontend, we utilized:

- **Prettier**: An opinionated code formatter.
- **ESLint**: Identifies and reports on patterns found in ECMAScript/JavaScript code.

We disabled certain ESLint rules that were not applicable to our project's scope:

```json
{
  "rules": {
    "@typescript-eslint/no-explicit-any": "off",
    "vue/multi-word-component-names": "off",
    "@typescript-eslint/no-unused-vars-experimental": "off",
    "@typescript-eslint/no-unused-vars": "off",
    "no-unused-vars": "off",
    "vue/block-lang": "off"
  }
}
```

This customization ensured that ESLint's checks aligned with our project's requirements.

# Naming Standards

Consistent naming conventions enhance code readability and maintainability.

## Backend (Python)

- **Variables, Methods, and Files**: Used `snake_case`.
- **Classes and Modules**: Used `PascalCase`.

These conventions align with Python's standard naming practices ([reference](https://en.wikipedia.org/wiki/Naming_convention_%28programming%29)).

## Frontend (TypeScript)

- **Variables**: Used `camelCase`.
- **Files, Classes, Components, Views, and Interfaces**: Used `PascalCase`.

These standards are consistent with common TypeScript naming conventions.

# Testing

To ensure code reliability, we implemented unit tests:

- **Framework**: Utilized `pytest` for Python.
- **Structure**: Tests are located in a separate `./backend/tests` directory, with files corresponding to specific applications or APIs. For example, tests for the `/api/chat` endpoint reside in `test_chat.py`, with functions named descriptively, such as `test_chat_efficient_time_response()`.

This organization facilitates targeted testing and simplifies test management.

# Automation with GitHub Actions

To maintain code quality and streamline development, we automated linting and testing processes using GitHub Actions:

- **Triggers**: Workflows run on every pull request or push to the `main` or `development` branches.
- **Processes**: The workflows execute the configured linters and test suites, ensuring immediate feedback on code quality and functionality.

This automation enforces coding standards and detects issues early in the development cycle, promoting a robust codebase.

# Security and Vulnerability Analysis Tools
According to the OWASP Top 10 vulnerabilities for Large Language Models (LLM), the five most critical security risks that could compromise data integrity in our project are:
- **Prompt Injection:** Manipulation of input prompts to alter the model’s behavior.
- **Sensitive Information Disclosure:** Unintentional exposure of confidential data in LLM responses.
- **Data and Model Poisoning:** Malicious modification of training data to influence the model’s outputs.
- **Inadequate Output Handling:** Generation of responses that may be offensive, inaccurate, or insecure.
- **System Prompt Leakage:** Exposure of internal system prompts, making them vulnerable to exploitation.

To mitigate these risks and enhance system security, we analyzed security tools that offer the best cost-effectiveness ratio and effectively address the identified vulnerabilities.

1. **Cloudflare WAF – Mitigating Prompt Injection & System Prompt Leakage:** 

The Cloudflare Web Application Firewall (WAF) helps protect against Prompt Injection attacks by filtering and analyzing incoming traffic for malicious payloads. Since Prompt Injection often involves adversarial inputs designed to manipulate LLM behavior, Cloudflare WAF’s adaptive filtering and rule-based detection can effectively block unauthorized input patterns before they reach the model.

Additionally, Cloudflare WAF helps prevent System Prompt Leakage by detecting and blocking unauthorized API requests attempting to extract system instructions or prompt engineering techniques that could compromise security. By integrating machine learning-based anomaly detection, Cloudflare ensures real-time response to evolving threats.

2. **Nightfall AI – Mitigating Sensitive Information Disclosure & Inadequate Output Handling:** 

Nightfall AI is a Data Loss Prevention (DLP) tool that specializes in preventing Sensitive Information Disclosure within LLM-generated responses. Since LLMs may inadvertently expose confidential data (such as credentials, PII, or business secrets), Nightfall AI automatically scans and redacts sensitive data before it reaches end users.

Moreover, Nightfall AI also addresses Inadequate Output Handling by ensuring AI-generated responses do not contain offensive, unethical, or unsafe content. Its automated content moderation detects anomalies in text output, blocking inappropriate or harmful responses before they are delivered to users.

3. **Cloudflare API Gateway – Mitigating Data and Model Poisoning:** 

Cloudflare API Gateway enhances API security by automatically discovering endpoints and filtering traffic using machine learning and heuristics. It blocks OWASP's top API vulnerabilities, including unauthorized access, data leaks, and DDoS attacks. With mutual TLS authentication and JWT validation, it ensures only legitimate clients interact with the system. Additionally, it enforces strict adherence to OpenAPI schemas, preventing malformed requests and anomalous traffic. By detecting abuse patterns and monitoring responses for sensitive data exposure, Cloudflare API Gateway effectively mitigates Data and Model Poisoning, ensuring data integrity and safeguarding against malicious manipulation.

4. **Google Perspective API – Mitigating Inadequate Output Handling:** 

Google's Perspective API, developed by Jigsaw (a subsidiary of Google), is designed to analyze and filter harmful or toxic content in text. It helps prevent models from generating offensive, inappropriate, or biased responses by scoring text based on toxicity levels. This allows developers to implement content moderation filters in real-time, reducing the risk of harmful or misleading outputs.

5. **Imperva API Security – Comprehensive API Protection:**

Imperva API Security provides an automated positive security model that detects vulnerabilities in applications and protects them from exploitation. By leveraging predefined security rules tailored to APIs, Imperva ensures comprehensive coverage against the OWASP API Top 10 vulnerabilities, preventing threats such as Injection attacks, Broken Authentication, Excessive Data Exposure, and Improper Asset Management.

Beyond OWASP’s API Top 10, Imperva extends its security capabilities with advanced bot protection, DDoS mitigation with a 3-second SLA, cloud-based WAF to block application-layer attacks, and credential stuffing prevention. These additional layers of security help safeguard APIs from automated threats, malicious traffic, and unauthorized access attempts, making Imperva API Security a robust and cost-effective solution for securing AI-driven applications.

# Branching Strategy

## Feature Branch Workflow

The Feature Branch Workflow is a Git branching model where developers create dedicated branches for each new feature or functionality. These branches are later then merged to a "development" branch through pull requests after code review and testing. This approach ensures that the main or “master” branch remains stable, while allowing developers to work independently without interfering with each other. At the end of a sprint, once all features are reviewed, the development branch is merged into main, ensuring that only tested and approved code reaches this final stage.

For this project we adopted the Feature Branch Workflow due to its alignment with Agile and Scrum methodologies, as well as our team size. This workflow provides a clear structure for handling new features, promotes collaborative development through pull requests, and promotes code revision with peers. Our approach allows for better control and higher code quality.

By using this strategy, we avoid merge conflicts, maintain a stable main branch, and facilitate development without disrupting ongoing work. This Git strategy also allows automated tests to validate each pull request before merging. It’s a great strategy for teams of small size that need to quickly deliver functionalities in the context of Scrum.