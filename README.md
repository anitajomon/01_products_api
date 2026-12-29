# Products API – CI/CD and Kubernetes Deployment

## Project Overview
The Products API is a Spring Boot application integrated with MySQL for managing product-related information. The application is containerized using Docker and deployed on Kubernetes.

## Technologies Used
- Java 17
- Spring Boot
- Maven
- MySQL
- Docker
- Docker Hub
- Kubernetes (Minikube)
- Jenkins
- Git and GitHub
- AWS EC2 (Ubuntu)

## Project Implementation

### 1. Application Build
The Spring Boot application is built using Maven.

### 2. Docker Containerization
A Dockerfile is used to package the application into a Docker image.

### 3. Docker Hub
The generated image is tagged and pushed to Docker Hub:
`anitajomon/products_api:latest`

### 4. Kubernetes Deployment
Kubernetes Deployment and Service configuration files are used to deploy and expose the application. MySQL is configured separately, with database credentials stored using Kubernetes Secrets.

### 5. CI/CD Pipeline
Jenkins automates the following stages:
1. Maven Build
2. Docker Image Creation
3. Docker Image Push
4. Kubernetes Deployment

## Repository Structure
- `src/` – Spring Boot application source code
- `pom.xml` – Maven project configuration
- `Dockerfile` – Docker image configuration
- `Jenkinsfile` – Jenkins CI/CD pipeline
- `Deployment.yml` – Products API Kubernetes Deployment and Service
- `mysql.yaml` – MySQL Kubernetes configuration
- `DB_Setup.sql` – Database initialization script

## Project Outcome
The application was successfully built, containerized, pushed to Docker Hub and deployed on Kubernetes through an automated Jenkins pipeline.
