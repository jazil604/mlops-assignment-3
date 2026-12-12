# MLOps Assignment 3

## Objective
Deploy an Nginx container using a Kubernetes Pod and expose it with a Service.

## Tools
- Ubuntu
- Kubernetes
- Minikube
- kubectl
- Docker
- Visual Studio Code

## Project files
- `app.yml` — creates the Nginx Pod.
- `service.yml` — exposes the Pod through a NodePort Service.
- `requirements.txt` — no Python packages are needed for this project.

## Start Minikube
```bash
minikube start --driver=docker
```

## Deploy the Pod and Service
Run these commands from this project directory:

```bash
kubectl apply -f app.yml
kubectl apply -f service.yml
```

## Check deployment
```bash
kubectl get pods
kubectl get services
```

Wait until `nginx-pod` shows `Running`.

## Open Nginx
```bash
minikube service nginx-service
```

The browser should show the Nginx welcome page.

## Remove resources
```bash
kubectl delete -f service.yml
kubectl delete -f app.yml
```

## Git workflow
Create an empty GitHub repository, then run:

```bash
git init
git add .
git commit -m "Add Kubernetes Nginx project"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/MLOps-Assignment-3.git
git push -u origin main
```

To create a feature branch and open a Pull Request:

```bash
git checkout -b feature/nginx-update
# Make a change to a project file, then:
git add .
git commit -m "Update Nginx project"
git push -u origin feature/nginx-update
```

On GitHub, open **Pull requests** → **New pull request**, select
`feature/nginx-update` as the compare branch and `main` as the base branch,
then create the pull request.
