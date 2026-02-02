# Docker Compose Based Node.js & MariaDB Application

This project demonstrates how to build and run a multi-container application using **Docker Compose**.  
It includes a **Node.js backend application** and a **MariaDB database**, both running in separate containers and connected through a Docker network.

---

## 🚀 Technologies Used
- Docker
- Docker Compose
- Node.js
- MariaDB
- JavaScript

---

## 📂 Project Structure

Project1/
│
├── docker-compose.yml
│
└── app/
├── Dockerfile
├── package.json
└── server.js


---

## 🧠 Project Overview

- The **Node.js application** runs inside a Docker container.
- The **MariaDB database** runs in a separate container.
- Docker Compose is used to manage and run both services together.
- Containers communicate using Docker’s internal network.
- The application connects to the database using the service name (`db`) instead of `localhost`.

---

## ⚙️ How to Run the Project

### 1️⃣ Clone the Repository
```bash
git clone <your-repo-url>
cd Project1
2️⃣ Build and Start Containers
docker compose up --build
3️⃣ Access the Application

Application runs on:
http://localhost:3000

🛠️ Docker Compose Services
App Service

Built using a custom Dockerfile

Exposes port 3000

Depends on the database service

Database Service

Uses mariadb:10.6 image

Environment variables configured for database setup

Runs on default MariaDB port 3306

📌 Key Learnings

Understanding Docker images vs containers

Using Docker Compose to run multiple services

Container networking and service communication

Managing application dependencies using containers

Running databases inside Docker

✅ Future Improvements

Add Docker volumes for database persistence

Add health checks for services

Use slimmer base images for optimization

Deploy on AWS EC2 or ECS

👩‍💻 Author

Vaibhavi Ghadge
