# LinkedIn Clone Microservices

This project is a LinkedIn-style social media backend built using a **Microservices Architecture**.  
It supports user authentication, posts, connections, notifications, and file uploads.  
The system uses Kafka for asynchronous communication and is containerized using Docker and deployed on Kubernetes.

---

## Tech Stack
- Java
- Spring Boot
- Spring Cloud
- Eureka Discovery Server
- API Gateway
- Apache Kafka
- MySQL
- Docker
- Kubernetes
- Google Cloud Storage / Cloudinary

---

## Microservices
- API Gateway
- Discovery Server (Eureka)
- User Service
- Posts Service
- Connections Service
- Notification Service
- Uploader Service

---

## Features
- User Signup & Login
- Create Posts
- Like Posts
- Send Connection Requests
- Accept Connections
- Notifications
- Image Upload
- Microservices Communication using Kafka
- Dockerized Services
- Kubernetes Deployment

---

## Microservices Architecture

The system is built using Spring Boot microservices architecture.
All services register with Eureka Discovery Server and are accessed through API Gateway.
Kafka is used for asynchronous communication between services.
Each service has its own database and the uploader service stores files in cloud storage.

## Architecture Diagram
![Architecture1](images/architecture1.png)
![Architecture2](images/architecture2.png)

---

## Run Using Docker
```bash
docker-compose up --build