# Automated CI/CD Deployment of a Java Application on AWS

A hands-on DevOps project to automate the build, containerization, deployment, and monitoring of the open-source [Spring PetClinic](https://github.com/spring-projects/spring-petclinic) Java application using AWS and DevOps tools.

## 📌 Project Overview

This project aims to build an automated CI/CD workflow for deploying a Java application on AWS EC2.

It uses Maven for application builds, Docker for containerization, Terraform for infrastructure provisioning, and GitHub Actions for automating the build and deployment process.

Amazon CloudWatch will be used to monitor application and infrastructure activity.

## 🏗️ Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions (CI/CD)
    |
    v
Maven Build & Test
    |
    v
Docker Image
    |
    v
AWS EC2 Instance
    |
    v
Spring PetClinic Application
    |
    v
Amazon CloudWatch Monitoring
```

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Java | Application development |
| Maven | Build automation |
| Git & GitHub | Version control |
| GitHub Actions | CI/CD automation |
| Docker | Application containerization |
| AWS EC2 | Application hosting |
| Terraform | Infrastructure as Code |
| AWS IAM | Access management |
| AWS Security Groups | Network access control |
| Amazon CloudWatch | Monitoring and logging |
| Linux | Server environment |

## 📂 Project Structure

```text
java-cicd-deployment-aws/
│
├── application/
│   └── spring-petclinic/
│
├── docker/
│   └── Dockerfile
│
├── terraform/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── screenshots/
│
└── README.md
```

*The directory structure will be updated as the project is implemented.*

## ⚙️ Project Implementation Plan

### Phase 1: Application Setup
- Clone the Spring PetClinic repository.
- Understand the Java application structure.
- Configure the application build using Maven.
- Build and test the application locally.

### Phase 2: Docker Containerization
- Understand Docker fundamentals.
- Create a Dockerfile.
- Build a Docker image.
- Run and test the application inside a container.

### Phase 3: AWS Infrastructure Provisioning
- Create AWS infrastructure using Terraform.
- Provision an EC2 instance.
- Configure IAM permissions and security groups.
- Prepare the Linux environment for deployment.

### Phase 4: CI/CD Pipeline
- Configure GitHub Actions.
- Automate Maven build and testing.
- Build the Docker image.
- Automate application deployment to AWS EC2.

### Phase 5: Monitoring
- Configure Amazon CloudWatch.
- Monitor EC2 instance metrics.
- Configure application logging.
- Explore CloudWatch alarms.

## 🚀 Expected Outcome

The goal is to create a repeatable deployment workflow where code changes pushed to GitHub trigger an automated build, testing, containerization, and deployment process on AWS EC2.

## 📚 Learning Objectives

- Understand end-to-end CI/CD workflows.
- Gain practical experience with Docker.
- Learn Infrastructure as Code using Terraform.
- Automate deployments using GitHub Actions.
- Understand AWS EC2, IAM, and security groups.
- Learn application monitoring using CloudWatch.

## 🔗 Reference

- [Spring PetClinic – Official Repository](https://github.com/spring-projects/spring-petclinic)
- [AWS Documentation](https://docs.aws.amazon.com/)
- [Docker Documentation](https://docs.docker.com/)
- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)

---

**Author:** Rajesh Gudikal

**Focus:** Cloud Computing | AWS | DevOps | CI/CD
