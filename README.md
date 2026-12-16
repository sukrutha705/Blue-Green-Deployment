# Automated Blue-Green Deployment Using Jenkins, Docker and Nginx

## 1. Project Overview

This project demonstrates an automated **Blue-Green Deployment strategy** using Jenkins, Docker, Docker Compose, Nginx and GitHub.

The primary objective is to deploy updated application versions while minimizing service interruption and reducing deployment risks.

The application runs in two separate environments:

- **Blue Environment:** Represents the existing application version (Version 1.0).
- **Green Environment:** Represents the updated application version (Version 2.0).

Nginx acts as a reverse proxy and directs incoming user requests to the currently active environment. Jenkins automates the deployment process, including building Docker images, creating containers, performing health checks, executing smoke tests, promoting the new version and switching traffic.

The project also includes rollback handling and deployment history tracking.

---

## 2. Project Objectives

- Implement the Blue-Green Deployment strategy.
- Automate application deployment using Jenkins.
- Containerize application versions using Docker.
- Manage application environments using Docker Compose.
- Route incoming traffic using Nginx.
- Perform Docker health checks before deployment.
- Execute smoke tests to verify the candidate application.
- Implement rollback handling when deployment fails.
- Maintain deployment history using a CSV file.
- Integrate GitHub as the source code repository.

---

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Git and GitHub | Source code management |
| Jenkins | CI/CD pipeline automation |
| Docker | Application containerization |
| Docker Compose | Multi-container management |
| Nginx | Reverse proxy and traffic routing |
| Linux / Ubuntu (WSL2) | Development environment |
| Shell scripting | Deployment automation |

---

## 4. System Architecture

The architecture consists of two application containers and one Nginx reverse proxy.

### Application Environments

**Blue Environment**
- Application version: 1.0
- Container name: `vvce-blue`
- Host port: `8081`

**Green Environment**
- Application version: 2.0
- Container name: `vvce-green`
- Host port: `8082`

**Nginx Reverse Proxy**
- Container name: `traffic-router`
- Host port: `8088`
- Routes incoming requests to either Blue or Green.

**Jenkins**
- Container name: `jenkins`
- Host port: `8085`
- Executes the deployment pipeline defined in the Jenkinsfile.

### Architecture Diagram

```text
                 Developer
                     |
                     |
                GitHub Repo
                     |
                     |
                  Jenkins
                     |
              Deployment Pipeline
                     |
             Build Docker Image
                     |
             Candidate Container
                     |
              Health Check
                     |
               Smoke Test
                     |
               Promote Version
                     |
              Update Nginx
                     |
                     v
                User Request
                     |
                     v
              Nginx Reverse Proxy
                     |
             -------------------
             |                 |
             v                 v
        BLUE Environment  GREEN Environment
          Version 1.0       Version 2.0
          Port 8081         Port 8082
```

Only the environment selected by Nginx receives live application traffic.

---

## 5. Repository Structure

```text
Blue-Green-Deployment/
│
├── blue/
│   ├── Dockerfile
│   └── index.html
│
├── green/
│   ├── Dockerfile
│   └── index.html
│
├── jenkins/
│   └── Dockerfile
│
├── nginx/
│   └── default.conf
│
├── .gitignore
├── docker-compose.yml
├── Jenkinsfile
└── README.md
```

### Description of Important Files

| File | Description |
|---|---|
| `blue/Dockerfile` | Builds the Blue application image. |
| `green/Dockerfile` | Builds the Green application image. |
| `blue/index.html` | Contains the original application interface. |
| `green/index.html` | Contains the updated application interface. |
| `jenkins/Dockerfile` | Creates the custom Jenkins image with required command-line tools. |
| `nginx/default.conf` | Defines the Nginx reverse proxy configuration. |
| `docker-compose.yml` | Defines the Blue, Green and Nginx services. |
| `Jenkinsfile` | Defines the automated deployment pipeline. |
| `.gitignore` | Specifies files that should not be tracked by Git. |

---

# 6. Prerequisites

Before setting up the project, ensure the following software is installed.

### Required Software

1. Git
2. Docker Desktop
3. WSL2 with Ubuntu (for Windows users)
4. A GitHub account
5. A web browser

For Linux users, Docker Engine and the Docker Compose plugin can be used instead of Docker Desktop.

### Windows Setup

1. Install Docker Desktop.
2. Enable the WSL2 backend in Docker Desktop.
3. Enable WSL integration for your Ubuntu distribution.
4. Open Ubuntu through WSL.
5. Verify that Docker is accessible.

Check the installations:

```bash
git --version
docker --version
docker compose version
```

Verify Docker is running:

```bash
docker ps
```

If these commands execute successfully, the environment is ready.

---

# 7. Project Setup and Installation

Follow these steps to set up the project on a new system.

## Step 1: Clone the GitHub Repository

Open Ubuntu / WSL terminal.

Clone the repository:

```bash
git clone https://github.com/sukrutha705/Blue-Green-Deployment.git
```

Navigate into the project directory:

```bash
cd Blue-Green-Deployment
```

Verify the project files:

```bash
ls -la
```

## Step 2: Start the Application Environments

The Docker Compose configuration defines the Blue environment, Green environment and Nginx reverse proxy.

Build the application images and start the services:

```bash
docker compose up -d --build
```

The `-d` option runs containers in detached mode, allowing them to run in the background.

Verify running containers:

```bash
docker ps
```

The following containers should be available:

- vvce-blue
- vvce-green
- traffic-router

## Step 3: Verify the Application

Open a browser and access:

```text
http://localhost:8088
```

Alternatively, use curl:

```bash
curl -s http://localhost:8088
```

To display only the application version:

```bash
curl -s http://localhost:8088 | grep "Version"
```

Initially, the application should display:

```text
Version 1.0 - BLUE
```

---

# 8. Jenkins Configuration

Jenkins is used to automate the deployment process.

This project uses a custom Jenkins Docker image that includes the tools required to execute Docker-based deployment commands.

## Step 1: Build the Custom Jenkins Image

From the project root directory, execute:

```bash
docker build -t custom-jenkins:latest ./jenkins
```

This builds the custom Jenkins image using the Dockerfile inside the `jenkins` directory.

## Step 2: Start the Jenkins Container

Execute:

```bash
docker run -d \
  --name jenkins \
  --restart unless-stopped \
  -p 8085:8080 \
  --group-add "$(stat -c '%g' /var/run/docker.sock)" \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v "$(pwd):/workspace" \
  custom-jenkins:latest
```

### Explanation

| Option | Purpose |
|---|---|
| `-d` | Runs Jenkins in the background. |
| `--name jenkins` | Assigns the container name. |
| `-p 8085:8080` | Maps host port 8085 to Jenkins port 8080. |
| `--group-add` | Adds the Docker socket's group ID to the container. |
| `-v jenkins_home:/var/jenkins_home` | Persists Jenkins data. |
| Docker socket mount | Allows Jenkins to execute Docker commands through the host Docker daemon. |
| `/workspace` mount | Makes project files available to Jenkins. |

Connect Jenkins to the application network:

```bash
docker network connect blue-green-deployment_default jenkins
```

This allows Jenkins to communicate with the Nginx container and the application containers through their Docker network.

If Jenkins is already connected to this network, this command is unnecessary.

## Step 3: Access Jenkins

Open:

```text
http://localhost:8085
```

Complete the Jenkins initial setup if this is the first launch.

The Jenkins container uses a persistent volume, so its configuration and job data are retained across container restarts.

## Step 4: Create a Jenkins Pipeline Job

1. Open the Jenkins dashboard.
2. Click **New Item**.
3. Enter the job name:

   `Blue-Green-Deployment`

4. Select **Pipeline**.
5. Click **OK**.
6. Scroll to the Pipeline configuration.
7. Under Definition, select **Pipeline script from SCM**.
8. Select **Git**.
9. Enter the repository URL:

   ```text
   https://github.com/sukrutha705/Blue-Green-Deployment.git
   ```

10. Set the branch:

    ```text
    */main
    ```

11. Set the Script Path:

    ```text
    Jenkinsfile
    ```

12. Enable lightweight checkout if available.
13. Click **Save**.

The repository is public, so no GitHub credentials are required for this checkout configuration.

---

# 9. Blue-Green Deployment Pipeline

The deployment process is defined in the `Jenkinsfile`.

The pipeline consists of the following operations.

## Stage 1: Checkout

Jenkins retrieves the latest source code from GitHub.

This ensures that the pipeline executes using the latest committed project files.

## Stage 2: Detect Active Environment

Jenkins sends an HTTP request to the Nginx reverse proxy.

It examines the returned application HTML to determine which environment is currently active.

If the response contains `BLUE`:
- Blue is active.
- Green becomes the deployment target.

If the response contains `GREEN`:
- Green is active.
- Blue becomes the deployment target.

This allows the pipeline to alternate environments automatically.

## Stage 3: Build Docker Image

Jenkins builds a new Docker image using the Dockerfile of the target environment.

Example:

```bash
docker build -t vvce-green:build-9 ./green
```

The image tag includes the Jenkins build number.

This makes different deployment builds distinguishable.

## Stage 4: Deploy Candidate Container

Jenkins creates a temporary candidate container.

Example:

```bash
docker run -d \
  --name vvce-green-candidate-9 \
  --network blue-green-deployment_default \
  vvce-green:build-9
```

The candidate container is used for testing before promotion.

It does not receive live traffic from Nginx.

## Stage 5: Docker Health Check

The Dockerfiles define a health check that verifies whether the Nginx application inside the container is responding.

Example health-check configuration:

```dockerfile
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1/ || exit 1
```

Jenkins periodically checks the container's health status.

The possible statuses include:

- Starting
- Healthy
- Unhealthy

The pipeline proceeds only when the candidate becomes healthy.

## Stage 6: Pre-Deployment Smoke Test

A smoke test checks whether the candidate is serving the expected application version.

Example:

```bash
docker exec vvce-green-candidate-9 \
  wget -q -O - http://127.0.0.1/
```

The pipeline checks the returned HTML for the expected environment marker.

For Green, it checks for `GREEN`.

For Blue, it checks for `BLUE`.

If the expected version is not found, deployment is stopped and rollback handling is triggered.

## Stage 7: Promote the New Version

After the candidate passes its tests:

1. The temporary candidate container is removed.
2. The previous target container is stopped.
3. The previous target container is removed.
4. A new container is created using the newly built image.
5. The new container uses the same network alias and host port as the target environment.

This is the promotion stage.

## Stage 8: Promoted Container Health Check

Jenkins checks the health of the newly promoted application container.

The pipeline waits until Docker reports that the container is healthy.

If the health check fails, rollback handling is initiated.

## Stage 9: Switch Nginx Traffic

Jenkins modifies the Nginx configuration.

For example, the configuration may change from:

```nginx
proxy_pass http://blue:80;
```

to:

```nginx
proxy_pass http://green:80;
```

Before switching traffic, Jenkins validates the Nginx configuration:

```bash
docker exec traffic-router nginx -t
```

If the configuration is valid, Jenkins reloads Nginx:

```bash
docker exec traffic-router nginx -s reload
```

Nginx then directs incoming requests to the newly deployed environment.

## Stage 10: Post-Deployment Validation

Jenkins sends another HTTP request through Nginx.

It checks whether the response contains the expected application version.

If the expected version is returned, deployment is marked successful.

---

# 10. Rollback Mechanism

The Jenkins pipeline includes rollback handling through a shell `EXIT` trap.

If a deployment fails before successful completion, the rollback function attempts to:

1. Remove any remaining candidate container.
2. Restore the previous target container using its saved Docker image ID if it was stopped.
3. Restore the previous Nginx configuration from its backup.
4. Validate and reload the restored Nginx configuration.
5. Record the failed deployment attempt in the deployment history.

This helps recover the previous application state when deployment operations fail.

The rollback mechanism depends on the previous image and configuration backup being available.

---

# 11. Deployment History

The project maintains deployment history using a CSV file stored in the persistent Jenkins home volume.

The history file is:

```text
/var/jenkins_home/deployment-history.csv
```

The file records:

| Field | Description |
|---|---|
| Timestamp | Date and time of deployment |
| Build | Jenkins build number |
| Previous Environment | Previously active environment |
| Target Environment | Environment selected for deployment |
| Version | Expected application version |
| Result | SUCCESS or FAILURE |

Example:

```csv
"Timestamp","Build","Previous Environment","Target Environment","Version","Result"
"2026-12-10 14:26:21 UTC","9","blue","green","GREEN","SUCCESS"
```

After the pipeline completes, Jenkins copies the history file into the build workspace and archives it as a build artifact.

To access it:

1. Open Jenkins.
2. Open the `Blue-Green-Deployment` job.
3. Select a completed build.
4. Open **Archived Artifacts**.
5. Select `deployment-history.csv`.

---

# 12. Running and Testing the Project

After completing the setup, use the following steps to execute a deployment.

### Step 1: Check the current application version

```bash
curl -s http://localhost:8088 | grep "Version"
```

### Step 2: Open Jenkins

```text
http://localhost:8085
```

### Step 3: Trigger the pipeline

1. Open the `Blue-Green-Deployment` job.
2. Click **Build Now**.
3. Open the running build.
4. Select **Console Output**.
5. Observe the deployment stages.

### Step 4: Verify the new version

After Jenkins reports successful completion:

```bash
curl -s http://localhost:8088 | grep "Version"
```

The output should display the newly active environment.

### Step 5: Verify Docker containers

```bash
docker ps
```

### Step 6: Verify deployment history

Open the successful Jenkins build and download the archived CSV file.

### Step 7: Test the reverse deployment

Trigger the Jenkins pipeline again.

The pipeline detects the currently active environment and deploys to the opposite environment.

For example:

```text
Blue (Version 1.0)
        |
        | Jenkins Build
        v
Green (Version 2.0)
        |
        | Jenkins Build
        v
Blue (Version 1.0)
```

This demonstrates automatic environment selection and traffic switching.

---

# 13. Important Commands Reference

### Docker Commands

Check running containers:

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

List Docker images:

```bash
docker images
```

View container logs:

```bash
docker logs <container-name>
```

Inspect container health:

```bash
docker inspect --format='{{.State.Health.Status}}' <container-name>
```

### Docker Compose Commands

Start services:

```bash
docker compose up -d
```

Build and start services:

```bash
docker compose up -d --build
```

Stop and remove Compose containers and network:

```bash
docker compose down
```

View Compose logs:

```bash
docker compose logs
```

### Jenkins Commands

View Jenkins logs:

```bash
docker logs jenkins
```

Restart Jenkins:

```bash
docker restart jenkins
```

Stop Jenkins:

```bash
docker stop jenkins
```

Start Jenkins:

```bash
docker start jenkins
```

### Git Commands

Check repository status:

```bash
git status
```

Add changes:

```bash
git add .
```

Commit changes:

```bash
git commit -m "Update project"
```

Push changes:

```bash
git push origin main
```

---

# 14. Troubleshooting

### Problem 1: Docker is not running

**Cause:** Docker Desktop or the Docker Engine is not running.

**Solution:** Start Docker Desktop and verify:

```bash
docker ps
```

### Problem 2: Jenkins cannot communicate with Docker

**Cause:** Docker socket is not mounted correctly or Jenkins does not have the required socket group permissions.

**Solution:** Verify the socket mount and container configuration.

```bash
docker inspect jenkins
```

### Problem 3: Jenkins cannot reach Nginx

**Cause:** Jenkins may not be connected to the application Docker network.

**Solution:**

```bash
docker network connect blue-green-deployment_default jenkins
```

Only run this if Jenkins is not already connected.

### Problem 4: Application is not accessible

**Cause:** The application containers or Nginx container may not be running.

**Solution:**

```bash
docker ps
```

Check Nginx logs:

```bash
docker logs traffic-router
```

### Problem 5: Deployment fails during health checks

**Cause:** The candidate container is not becoming healthy.

**Solution:** Inspect its logs and health status.

```bash
docker logs <candidate-container-name>
```

```bash
docker inspect <candidate-container-name>
```

### Problem 6: Git changes are not appearing in Jenkins

**Cause:** The latest changes may not have been pushed to GitHub.

**Solution:**

```bash
git status
git add .
git commit -m "Update project"
git push origin main
```

Then trigger a new Jenkins build.

---

# 15. Advantages

- Automates the deployment process.
- Maintains separate application environments.
- Reduces deployment risks.
- Performs health checks before promotion.
- Validates the candidate application using smoke tests.
- Supports rollback to the previously deployed image and Nginx configuration.
- Enables controlled traffic switching.
- Maintains deployment history.
- Demonstrates CI/CD concepts using commonly used DevOps tools.

---

# 16. Limitations

- The project uses a simplified static web application for demonstration.
- Deployment is performed on a local development environment.
- Jenkins and Docker share the same Docker daemon.
- The implementation does not provide a production-grade high-availability architecture.
- The deployment sequence does not guarantee zero downtime under every failure or timing condition.
- Monitoring dashboards and distributed logging are not included.

---

# 17. Future Enhancements

The project can be extended with:

- Prometheus and Grafana for monitoring.
- Automated notifications after deployment.
- Container image vulnerability scanning.
- Automated unit and integration testing.
- Deployment approval mechanisms.
- Remote deployment to cloud infrastructure.
- Improved access control and secrets management.

These are possible extensions and are not part of the current implementation.

---

# 18. Conclusion

The project successfully demonstrates an automated Blue-Green Deployment workflow using Jenkins, Docker, Docker Compose and Nginx.

By maintaining two separate application environments, the system can prepare and validate a new application version before directing live traffic to it.

Jenkins automates the deployment process, Docker provides isolated application containers, and Nginx manages traffic routing between environments.

The implementation also incorporates Docker health checks, pre-deployment smoke tests, rollback handling and CSV-based deployment history.

This project provides practical exposure to CI/CD pipelines, containerization, reverse proxy configuration and automated deployment strategies.

---

# 19. References

1. [Docker Documentation](https://docs.docker.com/)
2. [Docker Compose Documentation](https://docs.docker.com/compose/)
3. [Jenkins Documentation](https://www.jenkins.io/doc/)
4. [Nginx Documentation](https://nginx.org/en/docs/)
5. [Git Documentation](https://git-scm.com/doc)
6. [GitHub Documentation](https://docs.github.com/)

---

## Author

**Project:** Automated Blue-Green Deployment Using Jenkins, Docker and Nginx

**GitHub Repository:** https://github.com/sukrutha705/Blue-Green-Deployment
