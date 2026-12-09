# Blue-Green Deployment using Jenkins, Docker and Nginx

An automated CI/CD project demonstrating Blue-Green Deployment to minimize application downtime.

## Technology Stack

- Jenkins – CI/CD automation
- Docker – Containerization
- Docker Compose – Container orchestration
- Nginx – Reverse proxy and traffic routing
- Git and GitHub – Version control

## Application Versions

- Blue: VVCE Student Portal v1.0
- Green: VVCE Student Portal v2.0

## Local Access

| Component | URL |
|---|---|
| Blue | http://localhost:8081 |
| Green | http://localhost:8082 |
| Nginx | http://localhost:8088 |
| Jenkins | http://localhost:8085 |

## Deployment Workflow

1. Developer pushes changes to GitHub.
2. Jenkins checks out the source code.
3. Docker builds the application image.
4. The inactive environment is deployed.
5. Health checks validate the new version.
6. Nginx switches traffic to the new environment.
7. Post-deployment validation checks the application.
8. Failed validation triggers rollback to the previous version.

## Project Status

Initial Blue-Green environments and Jenkins setup are complete. Automated CI/CD pipeline integration is in progress.
