# Static Code Analysis

# Naming standards

# Security and Vulnerability Analysis Tools

# Branching Strategy

## Feature Branch Workflow

The Feature Branch Workflow is a Git branching model where developers create dedicated branches for each new feature or functionality. These branches are later then merged to a "development" branch through pull requests after code review and testing. This approach ensures that the main or “master” branch remains stable, while allowing developers to work independently without interfering with each other. At the end of a sprint, once all features are reviewed, the development branch is merged into main, ensuring that only tested and approved code reaches this final stage.

For this project we adopted the Feature Branch Workflow due to its alignment with Agile and Scrum methodologies, as well as our team size. This workflow provides a clear structure for handling new features, promotes collaborative development through pull requests, and promotes code revision with peers. Our approach allows for better control and higher code quality.

By using this strategy, we avoid merge conflicts, maintain a stable main branch, and facilitate development without disrupting ongoing work. This Git strategy also allows automated tests to validate each pull request before merging. It’s a great strategy for teams of small size that need to quickly deliver functionalities in the context of Scrum.