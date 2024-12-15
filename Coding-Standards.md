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

## Deployment Procedure
Docker compose has been leveraged to handle the deployment of the project. It consists of three images, where they are backend, frontend and postgresql. Custom dockerfiles have been created for backend and frontend images whereas existing postgres image has been used. Networking and communication between layers are mainly handled via env variables and docker network stack, details can be inspected in docker compose file [here.](https://github.com/SWE574-G3/SWE-574-G3/blob/main/Communitter/docker-compose.yml)

### Deployment Steps:

1. SSH into the virtual machine through Google Compute Engine dashboard.
2. Use command 'sudo su' to switch to the root user and 'cd /' to move up to root directory.
3. If repository does not exists, clone the repository; else 'cd <repository directory' and pull the latest changes of the target branch ('git checkout <branch-name>' then 'git pull').
4. 'cd <Repository>/communitter-frontend/src/utilities/config.js' and 'vi config.js'.
5. Update the 'url' variable to have public IP of the Google Compute Engine(Public IP can be found in the list of instances on the google compute engine dashboard).
6. 'cd <Repository>/Communitter'
8. 'docker compose down' if there is already a deployment running ('docker ps' command to check existing containers).
7. Finally, run 'docker compose up' command

### Important Note on Docker re-using already existing images
For each 'docker compose up' invocation, docker uses the existing images in local image repository. If there are images of components, running 'docker compose up' alone will not take new changes into consideration, as the command will make use of current images built for previous versions. In order to solve the problem, it is required to remove the existing images first and then ramp up the new containers.

1. 'docker images' to see the list of existing images
2. 'docker rmi <image-name>' to remove an existing image (You can input multiple image names separated by space to remove at once)
3. 'docker compose up' should now properly build a new images with latest changes

