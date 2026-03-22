# LinkedIn Clone Microservices

This project is a LinkedIn-style social media backend built using a **Microservices Architecture**.  
It supports user authentication, posts, connections, notifications, and file uploads.  
The system uses Kafka for asynchronous communication and is containerized using Docker, Docker Compose, and deployed on Kubernetes.

---

## Tech Stack
- Java
- Spring Boot
- Spring Cloud
- Eureka Discovery Server
- Spring Cloud API Gateway
- Apache Kafka
- PostgreSQL
- Neo4j
- Docker
- Docker Compose
- Kubernetes
- Cloudinary / Google Cloud Storage
- Maven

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
- Service Discovery using Eureka
- API Gateway Routing
- Dockerized Services
- Docker Compose Setup
- Kubernetes Deployment

---

## Microservices Architecture

The system is built using Spring Boot microservices architecture.  
All services register with Eureka Discovery Server and are accessed through API Gateway.  
Kafka is used for asynchronous communication between services.  
Each service has its own database:
- PostgreSQL for User, Posts, Notification services
- Neo4j for Connections service
- Cloud Storage for file uploads

---

## Architecture Diagram
![Architecture1](images/architecture1.png)
![Architecture2](images/architecture2.png)

---

## Run Using Docker Compose

Start all services:
```bash
docker compose up -d
```

---

## Kubernetes Deployment

Apply Kubernetes configuration:
```bash
kubectl apply -f k8s/
```
