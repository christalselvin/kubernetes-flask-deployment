# Kubernetes Flask Deployment

This project demonstrates containerized application deployment using Docker and Kubernetes.

The application is a simple Python Flask web service that is packaged into a Docker container and deployed to a Kubernetes cluster using kubectl.

---

## Project Overview

This project shows how DevOps engineers deploy containerized applications into Kubernetes environments.

The Flask application runs inside Docker containers and Kubernetes manages container orchestration, scaling and networking.

---

## Project Flow

Developer → Docker Image Build → Kubernetes Deployment → Kubernetes Service → Application Access

---

## Technologies Used

- Python
- Flask
- Docker
- Kubernetes
- kubectl
- Linux

---

## Project Structure


kubernetes-flask-deployment
│
├── app.py
├── requirements.txt
├── Dockerfile
├── deployment.yaml
├── service.yaml
└── README.md


---

## Kubernetes Deployment

The deployment creates multiple replicas of the application container.


kubectl apply -f deployment.yaml


---

## Kubernetes Service

The service exposes the application using NodePort.


kubectl apply -f service.yaml


---

## Access Application


http://localhost:30007


---

## Learning Outcomes

Through this project I learned:

- Docker containerization
- Kubernetes deployments
- Kubernetes services
- Container orchestration
- DevOps deployment workflow

---

## Author

Christal Selvin

GitHub  
https://github.com/christalselvin
