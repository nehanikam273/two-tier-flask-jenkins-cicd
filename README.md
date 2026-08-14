# Two-Tier Flask Application — Jenkins CI/CD with Docker

## 📌 Project Overview

This project demonstrates an **end-to-end CI/CD pipeline for a Two-Tier Flask Application using Jenkins and Docker**.

The project automates the application delivery process from **source code management to Docker image creation, Docker Hub image publishing, and application deployment using Docker Compose**.

The main objective is to gain practical experience with **Continuous Integration, Continuous Delivery, Jenkins Pipeline Automation, Docker Containerization, GitHub Integration, Docker Hub, and Deployment Automation**.

---

## 🏗️ Architecture

```text
                Developer
                    |
                    | Git Push
                    ↓
              GitHub Repository
                    |
                    | Source Code Checkout
                    ↓
                  Jenkins
                    |
                    ↓
              Build Application
                    |
                    ↓
             Build Docker Image
                    |
                    ↓
                Docker Hub
                    |
                    ↓
             Docker Compose
                    |
                    ↓
          Two-Tier Flask Application
                    |
                    ↓
              Web Application
```

---

## 🔄 CI/CD Pipeline Workflow

The implemented CI/CD workflow is:

**GitHub → Jenkins → Build → Docker Image → Docker Hub → Docker Compose → Deployment**

### Pipeline Stages

### 1. Source Code Checkout

Jenkins retrieves the latest source code from the GitHub repository.

### 2. Application Build

The application is prepared and built through the Jenkins pipeline.

### 3. Docker Image Creation

Jenkins builds a Docker image using the project's `Dockerfile`.

```bash
docker build -t two-tier-flask-app .
```

### 4. Docker Hub Push

The Docker image is tagged and pushed to Docker Hub.

Docker Hub authentication is handled securely using **Jenkins Credentials** rather than hard-coding credentials in the pipeline.

### 5. Application Deployment

Docker Compose is used to deploy the application environment.

```bash
docker compose up -d
```

### 6. Application Access

After successful deployment, the Flask application can be accessed through the configured host and port.

For local deployment:

```text
http://localhost:5000
```

---

## 🛠️ Technologies Used

| Technology         | Purpose                             |
| ------------------ | ----------------------------------- |
| Python             | Application development             |
| Flask              | Web application framework           |
| Git                | Version control                     |
| GitHub             | Source code management              |
| Jenkins            | CI/CD automation                    |
| Docker             | Containerization                    |
| Docker Hub         | Docker image registry               |
| Docker Compose     | Application deployment              |
| PowerShell / Linux | DevOps commands and troubleshooting |

---

## 📂 Project Structure

```text
two-tier-flask-jenkins-cicd/
│
├── app.py
├── requirements.txt
├── Dockerfile
├── Jenkinsfile
├── docker-compose.yml
├── README.md
├── .gitignore
│
├── templates/
│   └── ...
│
└── static/
    └── ...
```

> The exact structure may vary depending on the Flask application's implementation.

---

## 🐳 Docker

### Build Docker Image

```bash
docker build -t two-tier-flask-app .
```

### Run Docker Container

```bash
docker run -d --name two-tier-flask-app -p 5000:5000 two-tier-flask-app
```

### Check Running Containers

```bash
docker ps
```

### Check Docker Images

```bash
docker images
```

### View Container Logs

```bash
docker logs two-tier-flask-app
```

### Stop Container

```bash
docker stop two-tier-flask-app
```

### Remove Container

```bash
docker rm two-tier-flask-app
```

---

## 🧩 Docker Compose

Docker Compose is used to define and manage the application environment.

### Start Application

```bash
docker compose up -d
```

### Check Services

```bash
docker compose ps
```

### View Logs

```bash
docker compose logs
```

### Stop Application

```bash
docker compose down
```

---

## 🔧 Jenkins CI/CD

The CI/CD pipeline is defined in the `Jenkinsfile`.

The pipeline automates the following process:

```text
GitHub
   ↓
Checkout
   ↓
Build
   ↓
Docker Image
   ↓
Docker Hub
   ↓
Docker Compose
   ↓
Deployment
```

### Jenkins Responsibilities

* Checkout source code from GitHub
* Build the application
* Build the Docker image
* Authenticate securely with Docker Hub
* Push the Docker image to Docker Hub
* Deploy the application using Docker Compose

---

## 🔐 Jenkins Credentials

Docker Hub credentials are managed through the **Jenkins Credentials Store**.

Credentials are injected into the pipeline only when required.

Sensitive information such as:

* Docker Hub passwords
* Access tokens
* API keys
* Database credentials

should **never be hard-coded** in the `Jenkinsfile` or committed to GitHub.

---

## 🌿 Git Branching

Git branching was used during development to manage changes independently.

Example:

```text
main
 |
 └── development
       |
       └── Project Changes
```

After testing and validation, changes can be merged into the main branch.

---

## 🚀 How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/two-tier-flask-jenkins-cicd.git
```

### 2. Navigate to the Project

```bash
cd two-tier-flask-jenkins-cicd
```

### 3. Build the Docker Image

```bash
docker build -t two-tier-flask-app .
```

### 4. Start the Application

If Docker Compose is configured:

```bash
docker compose up -d
```

### 5. Check Running Services

```bash
docker compose ps
```

### 6. Access the Application

Open your browser:

```text
http://localhost:5000
```

---

## 🔍 Troubleshooting

### Docker

Check running containers:

```bash
docker ps
```

Check all containers:

```bash
docker ps -a
```

View logs:

```bash
docker logs <container-name>
```

Check images:

```bash
docker images
```

### Docker Compose

```bash
docker compose ps
docker compose logs
docker compose restart
```

### Jenkins

Useful troubleshooting areas include:

* Jenkins Console Output
* Pipeline Stage View
* Jenkins Credentials
* Docker build logs
* Docker container logs
* Docker Compose logs

---

## 🎯 Project Objectives

The objectives of this project were to:

* Implement a practical CI/CD pipeline using Jenkins
* Integrate GitHub with Jenkins
* Containerize a Flask application using Docker
* Automate Docker image creation
* Push Docker images to Docker Hub
* Manage Docker Hub credentials securely
* Deploy the application using Docker Compose
* Practice Git branching and version control
* Understand CI/CD pipeline stages
* Develop DevOps troubleshooting skills

---

## 📚 Key Concepts Demonstrated

* Continuous Integration
* Continuous Delivery
* CI/CD Pipeline Automation
* Git & GitHub
* Jenkins Pipeline
* Jenkinsfile
* Docker Images
* Docker Containers
* Docker Hub
* Docker Compose
* Jenkins Credentials
* Application Deployment
* Git Branching
* DevOps Troubleshooting

---

## 💡 Key Learning Outcome

This project provided hands-on experience in integrating **GitHub, Jenkins, Docker, Docker Hub, and Docker Compose** into an automated application delivery workflow.

The project helped strengthen practical knowledge of **CI/CD automation, containerization, pipeline configuration, secure credential management, deployment automation, and troubleshooting**.

---

## 👩‍💻 Author

**Neha Nikam**

B.E. Computer Engineering Student
Aspiring DevOps & Cloud Engineer

---

## 🚀 Future Improvements

Possible future enhancements include:

* Automated unit testing
* GitHub Webhook integration
* Docker image vulnerability scanning
* Docker image versioning
* Automated rollback
* Cloud deployment
* Application monitoring
* Centralized logging

---

## 📌 Disclaimer

This project was developed as a hands-on learning project to gain practical experience with **DevOps, CI/CD, Jenkins, Docker, Docker Compose, GitHub, and application deployment automation**.
