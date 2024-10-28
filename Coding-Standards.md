To maintain consistency and readability in our codebase, all contributors must follow a unified set of coding standards. This page outlines the coding conventions for both the backend and frontend code to ensure everyone works with the same style.

## Java Backend Code (Spring Boot)
We are using IntelliJ IDEA as our integrated development environment (IDE) for the Java Spring Boot backend. To standardize the code style across the team, we have implemented the following configurations:

* Google Java Style Guide: We will follow the Google Java coding style with a minor adjustment.
* Indentation: We have customized the Google style indentation from 2 spaces to 4 spaces for improved readability.
## Setting Up the Coding Style in IntelliJ
1. Import the Google style settings [file](https://github.com/google/styleguide/blob/gh-pages/intellij-java-google-style.xml) and make the indentation change:
   * Go to File > Settings > Code Style > Java.
   * Select the imported Google style and change Indent to 4 spaces.
2. Save the changes to ensure IntelliJ automatically formats your code according to this style.

With this setup, the entire team will have consistent formatting across all Java files.

## Frontend Code
For frontend consistency, we use ESLint to enforce a uniform style across the project. ESLint will ensure that all frontend code adheres to our coding standards, helping avoid formatting issues and improving code readability.

Setting Up ESLint
* Follow the instructions in the [link](https://www.jetbrains.com/help/webstorm/eslint.html)

By following these coding standards, we aim to make the code more readable, maintainable, and consistent across all team members.

## Commit Message Guidelines

Each commit message should include:

1. **Title**: A brief, descriptive summary of the code change.
   - Keep it short and written in an imperative style, such as “add,” “fix,” or “update.”
   - Always start with the **issue number** (e.g., `#12`).

2. **Description** (optional): Adds more context when necessary, detailing what changes were made and why.

### Additional Guidelines
- **Be concise**: Keep messages short and to the point, avoiding unnecessary details.
- **Make frequent commits**: Each commit should reflect a single change or update rather than bundling multiple changes together.

### Example
```
#12 add authentication module
```

## Branch Naming Convention and Pull Request Standards

### Branch Creation Rules

Branches will be created based on issues with the following naming conventions:

1. **Feature Branches**  
   For new features, use the format:  
   `feature/{issue-number}/{short-description}`  
   *Description should be concise and clear.*

2. **Bugfix Branches**  
   For bug fixes, use the format:  
   `hotfix/{issue-number}/{short-description}`  
   *Description should also be concise and clear.*

#### Base Branch
All branches must be created from the `dev` branch. The `main` branch serves as the production environment, and releases will be made through this branch.

---

### Pull Request Guidelines

When an issue is completed, follow these steps to create a pull request:

1. **Pull Request Title**  
   The title must include the issue type ( DEV, BUGFIX, BACKEND, FRONTEND) issue number and a brief description of the changes.  
   **Example:**  
   `[DEV][BACKEND] Issue 12: Created post comment functionality`

2. **Pull Request Description**  
   Provide a summary of the changes made in the branch.  
   **Example:**  
   *Created a database table for the comment entity, implemented validation, and updated the API.*

3. **Assignee and Reviewers**  
   The person responsible for the branch should assign themselves as the assignee and include all team members as reviewers.

4. **Target Branch**  
   Pull requests for issue branches should **always** be opened against the `dev` branch.

5. **Review Process**  
   After receiving approval from at least one reviewer, the branch can be merged into `dev`. 

6. **Conflict Resolution**  
   If there are conflicts in the pull request, the branch owner is responsible for resolving them before merging into `dev`.

7. **Release Process**  
   Once `dev` is stabilized, it will be merged into `main` for releases.

---
