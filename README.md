# MLOps Assignment 3

## Objective
Deploy an Nginx container using a Kubernetes Pod and expose it with a Service.

## Tools
- Windows 11
- Kubernetes
- Minikube
- kubectl
- Docker Desktop
- Visual Studio Code
- Git and GitHub

## Project Files
- `app.yml` — Creates the Nginx Pod.
- `service.yml` — Exposes the Pod through a NodePort Service.
- `requirements.txt` — No Python packages are required.

## Step 1: Start Minikube

```bash
minikube start --driver=docker
```

## Step 2: Deploy the Pod

```bash
kubectl apply -f app.yml
```

## Step 3: Deploy the Service

```bash
kubectl apply -f service.yml
```

## Step 4: Check Deployment

```bash
kubectl get pods
kubectl get services
```

Wait until `nginx-pod` shows `Running`.

## Step 5: Open Nginx

```bash
minikube service nginx-service
```

The browser should display the Nginx Welcome Page.

## Step 6: Remove Resources

```bash
kubectl delete -f service.yml
kubectl delete -f app.yml
```

## Git Workflow

### 1. Initialize Git

```bash
git init
```

### 2. Add Files

```bash
git add .
```

### 3. Commit Changes

```bash
git commit -m "Complete MLOps Assignment 3"
```

### 4. Create Main Branch

```bash
git branch -M main
```

### 5. Connect GitHub Repository

```bash
git remote add origin https://github.com/jazil604/mlops-assignment-3.git
```

### 6. Push Project

```bash
git push -u origin main
```

### 7. Create Feature Branch

```bash
git checkout -b feature/nginx-update
```

### 8. Make Changes and Push

```bash
git add .
git commit -m "Update Nginx project"
git push -u origin feature/nginx-update
```

### 9. Create Pull Request

1. Open the GitHub repository.
2. Select Pull requests.
3. Click New pull request.
4. Base branch: `main`.
5. Compare branch: `feature/nginx-update`.
6. Click Create pull request.git add README.md

## Deployment Status

Nginx Pod deployed successfully using Minikube.
Kubernetes Service is working successfully.