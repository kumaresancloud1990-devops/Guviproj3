🚀 Brain Tasks App – CI/CD Deployment using AWS EKS
📌 Project Overview

This project demonstrates the deployment of a React application using a complete CI/CD pipeline with Docker, Kubernetes, and AWS services.

The application is containerized and deployed to Amazon EKS, with automated build and deployment using CodeBuild and CodePipeline, and monitoring via Amazon CloudWatch.

🏗️ Architecture
GitHub → CodePipeline → CodeBuild → Docker → ECR/DockerHub → EKS → CloudWatch
🛠️ Technologies Used
React.js
Docker
Kubernetes
AWS EKS
AWS CodeBuild
AWS CodePipeline
Amazon CloudWatch
📂 Application Repository
git clone https://github.com/Vennilavanguvi/Brain-Tasks-App.git
cd Brain-Tasks-App
🐳 Docker Setup
Dockerfile
FROM node:18
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
Build Docker Image
docker build -t brain-app .
Run Docker Container
docker run -d -p 3000:3000 brain-app
📦 Push Image to DockerHub
docker login
docker tag brain-app <your-username>/brain-app
docker push <your-username>/brain-app
☸️ Kubernetes Deployment
deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: brain-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: brain-app
  template:
    metadata:
      labels:
        app: brain-app
    spec:
      containers:
      - name: brain-app
        image: <your-docker-image>
        ports:
        - containerPort: 3000
service.yaml
apiVersion: v1
kind: Service
metadata:
  name: brain-service
spec:
  type: LoadBalancer
  selector:
    app: brain-app
  ports:
    - port: 80
      targetPort: 3000
Deploy to EKS
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl get pods
kubectl get svc
⚙️ AWS EKS Setup
eksctl create cluster --name brain-cluster --region ap-south-1
aws eks update-kubeconfig --region ap-south-1 --name brain-cluster
kubectl get nodes
🔄 CI/CD Pipeline
AWS CodeBuild
buildspec.yml
version: 0.2

phases:
  pre_build:
    commands:
      - docker login -u $DOCKER_USER -p $DOCKER_PASS
  build:
    commands:
      - docker build -t brain-app .
      - docker tag brain-app $DOCKER_USER/brain-app
  post_build:
    commands:
      - docker push $DOCKER_USER/brain-app
      - kubectl apply -f deployment.yaml
      - kubectl apply -f service.yaml
AWS CodePipeline

Pipeline Stages:

Source → GitHub
Build → CodeBuild
Deploy → EKS
📊 Monitoring & Logging

Monitoring is implemented using Amazon CloudWatch

Logs:
CodeBuild Logs → /aws/codebuild/...
EKS Logs → /aws/containerinsights/...
Application Logs → via Fluent Bit
