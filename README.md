# Jenkins CI/CD Pipeline Using Docker

## Project Overview

This project demonstrates the implementation of a basic CI/CD pipeline using Jenkins and Docker. The pipeline automates the application build, testing, and deployment process through different stages defined in a Jenkinsfile.

## Objective

To understand how CI/CD pipelines automate application deployment, reduce manual effort, and improve the software delivery process.

## Technologies Used

- **Jenkins** – CI/CD pipeline automation
- **Docker** – Application containerization
- **Git** – Version control
- **GitHub** – Source code management
- **HTML** – Website development

## Project Structure

```text
Jenkins-CICD/
│
├── website/
│   └── index.html
│
├── Dockerfile
├── Jenkinsfile
└── README.md
```

### File Description

| File / Folder | Description |
|---|---|
| `website/` | Contains the static website files. |
| `index.html` | Main HTML page of the website. |
| `screenshots/` | Contains project implementation screenshots. |
| `Dockerfile` | Defines instructions to build the Docker image. |
| `Jenkinsfile` | Defines the Build, Test, and Deploy pipeline stages. |
| `README.md` | Contains project documentation. |

## Implementation Steps

**1. Created a Simple Website**

Created a static website using HTML to demonstrate the deployment process.

**2. Created a GitHub Repository**

Uploaded the application source code to GitHub for version control and centralized code management.

**3. Created a Dockerfile**

Defined the instructions to package the website into a Docker image using Nginx as the base image.

**4. Created a Jenkinsfile**

Defined the CI/CD pipeline with three stages:

- Build – Builds the Docker image.
- Test – Validates the Docker image.
- Deploy – Runs the application inside a Docker container.

**5. Configured Jenkins Pipeline**

Created a Pipeline job in Jenkins and configured it to retrieve the source code and Jenkinsfile from the GitHub repository.

**6. Executed the Pipeline**

Executed the Jenkins pipeline and monitored the Build, Test, and Deploy stages through the Jenkins dashboard.

**7. Verified the Deployment**

Verified the running Docker container and accessed the deployed website through the browser.

## CI/CD Workflow

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Pipeline
    |
    v
Build Stage
    |
    v
Test Stage
    |
    v
Deploy Stage
    |
    v
Docker Container
    |
    v
Running Website
```

## Project Screenshots

### 3. Jenkins Pipeline Execution
<img width="1626" height="747" alt="image" src="https://github.com/user-attachments/assets/50a69cd4-e25d-4e57-a763-c5cbe1d21f5c" />



### 6. Deployed Website
<img width="1387" height="896" alt="image" src="https://github.com/user-attachments/assets/dfcd8002-d4b6-466f-8c77-53cf3dfb83b3" />


## Project Outcome

Successfully implemented a basic Jenkins CI/CD pipeline using Docker and gained practical experience in pipeline configuration, Docker image creation, container deployment, and application automation.

## Author

**Vinay Jonnadula**

Aspiring DevOps & Cloud Engineer

- GitHub: [vinayjonnadula11-svg](https://github.com/vinayjonnadula11-svg)
- LinkedIn: [Connect with me](https://www.linkedin.com/in/jonnadula-vinay-3428853b2/)

---

*This project was completed as part of my DevOps internship to gain practical experience with Jenkins CI/CD pipelines and Docker.*
