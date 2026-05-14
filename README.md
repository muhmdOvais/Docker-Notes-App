# 🚀 Dockerized Django Notes App with MySQL & Nginx

A fully containerized Notes Application built using Django, MySQL, Docker, Docker Compose, and Nginx.

This project demonstrates how modern applications can be containerized and managed using Docker and Docker Compose while following real-world DevOps practices.

---

# 📌 Project Overview

This is a multi-container Django Notes Application where:

* Django handles backend logic and application functionality
* MySQL stores application data
* Nginx acts as a reverse proxy/web server
* Docker containerizes the entire application
* Docker Compose manages multiple services together

The complete application can be started using a single command.

---

# 🛠️ Tech Stack

| Technology     | Purpose                       |
| -------------- | ----------------------------- |
| Python 3.9     | Backend Language              |
| Django         | Backend Framework             |
| MySQL          | Database                      |
| Docker         | Containerization              |
| Docker Compose | Multi-container orchestration |
| Nginx          | Reverse Proxy / Web Server    |

---

# 🐳 Docker Concepts Used

* Docker Images
* Docker Containers
* Dockerfile
* Docker Compose
* Container Networking
* Volume Mounting
* Port Mapping
* Environment Variables

---

# 📂 Project Structure

```bash id="og2zuv"
.
├── api/
├── mynotes/
├── nginx/
├── notesapp/
├── Dockerfile
├── docker-compose.yml
├── manage.py
├── requirements.txt
├── README.md
└── .gitignore
```

---

# ⚙️ Prerequisites

Make sure the following are installed:

* Docker
* Docker Compose
* Git
* Python 3.9

Verify installation:

```bash id="e48xdi"
docker --version
docker compose version
git --version
python3 --version
```

---

# 🚀 How To Run The Project

## 1️⃣ Clone Repository

```bash id="kqjlwm"
git clone https://github.com/muhmdOvais/Docker-Notes-App.git
cd Docker-Notes-App
```

---

## 2️⃣ Build & Start Containers

```bash id="jlwmac"
docker compose up --build
```

---

## 3️⃣ Access Application

Open browser:

```bash id="jlwmad"
http://localhost
```

or

```bash id="jlwmae"
http://localhost:8000
```

(depending on nginx/docker-compose configuration)

---

# 🌐 Nginx Setup

Nginx is used as a reverse proxy to expose the application.

Install Nginx:

```bash id="jlwmaf"
sudo apt update
sudo apt install nginx
```

Check status:

```bash id="jlwmag"
systemctl status nginx
```

---

# 🐳 Useful Docker Commands

## View Running Containers

```bash id="jlwmah"
docker ps
```

---

## Stop Containers

```bash id="jlwmai"
docker compose down
```

---

## Restart Containers

```bash id="jlwmaj"
docker compose up
```

---

## Rebuild Containers

```bash id="jlwmak"
docker compose up --build
```

---

# 🔥 Features

* Create and manage notes
* Multi-container architecture
* Persistent MySQL storage
* Nginx reverse proxy setup
* Easy deployment using Docker Compose
* Portable and reproducible environment

---

# 📚 What I Learned

Through this project, I gained hands-on experience with:

* Docker containerization
* Multi-container applications
* Django + MySQL integration
* Nginx configuration
* Docker networking
* Docker volumes
* Environment variables
* Real-world DevOps workflow

---

# 🔥 Future Improvements

* Kubernetes Deployment
* AWS Deployment
* CI/CD Pipeline Integration
* Docker Hub Integration
* Terraform Infrastructure Automation

---

# 👨‍💻 Author

### Mohammed Ovais

Aspiring DevOps Engineer passionate about:

* Cloud
* Automation
* Containers
* Infrastructure
* DevOps Technologies

GitHub:
https://github.com/muhmdOvais
