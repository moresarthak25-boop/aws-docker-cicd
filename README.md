# 🚀 End-to-End AWS Docker CI/CD Pipeline

## 📌 Project Overview

This project demonstrates an end-to-end Continuous Integration and Continuous Deployment (CI/CD) pipeline using GitHub Actions, Docker, and AWS services.

Whenever new code is pushed to the `main` branch, GitHub Actions automatically builds a Docker image, pushes it to Amazon ECR, and deploys the latest image to an AWS EC2 instance.

## 🏗️ Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
GitHub Actions
    |
    v
Build Docker Image
    |
    v
Amazon ECR
    |
    v
AWS EC2 (Ubuntu)
    |
    v
Docker Container
    |
    v
Live Web Application
```

## 🛠️ Technologies Used

- AWS EC2 – Application hosting
- AWS ECR – Docker image repository
- Docker – Containerization
- GitHub – Source code management
- GitHub Actions – CI/CD automation
- Ubuntu Linux – Server operating system
- YAML – Workflow configuration
- Git – Version control

## ⚙️ Project Workflow

1. Developer pushes code to GitHub.
2. GitHub Actions automatically triggers the workflow.
3. Docker image is built.
4. AWS credentials are configured.
5. Docker image is pushed to Amazon ECR.
6. EC2 pulls the latest Docker image.
7. Docker container is deployed.
8. Application becomes accessible through the EC2 public IP.

## 🌐 Live Application

**Public IP:** http://65.2.74.49

## 🐳 Docker Commands

Check running containers:

```bash
sudo docker ps
```

Pull Docker image:

```bash
sudo docker pull YOUR_ECR_IMAGE_URI:latest
```

View container logs:

```bash
sudo docker logs CONTAINER_NAME
```

Test application:

```bash
curl http://localhost
```

## 🔄 CI/CD Automation

The pipeline uses GitHub Actions to automate application deployment whenever code is pushed to the `main` branch.

Workflow file:

`.github/workflows/deploy.yml`

## 🎯 Key Learnings

- Understanding AWS cloud infrastructure.
- Creating and managing Docker containers.
- Working with Amazon ECR.
- Deploying applications on AWS EC2.
- Automating deployments using GitHub Actions.
- Managing Linux servers.
- Implementing an end-to-end CI/CD pipeline.

## 👨‍💻 Author

**Sarthak More**

Aspiring AWS Cloud & DevOps Engineer

Skills: AWS | Docker | Terraform | Linux | Git | GitHub Actions | CI/CD

---

⭐ If you find this project useful, feel free to explore the repository and learn from it.
