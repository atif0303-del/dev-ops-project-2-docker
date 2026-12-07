# DevOps Project 2 — Docker Practical

A complete hands-on project: package a static website with Nginx, build a Docker image, run containers, use volumes and networks, use Docker Compose, and publish to Docker Hub.

## Folder structure
```text
devops-project-2-complete/
├── README.md
├── index.html
├── about.html
├── Dockerfile
├── compose.yaml
├── .dockerignore
└── docs/
    ├── 01-installation.md
    ├── 02-images-containers.md
    ├── 03-ports-volumes.md
    ├── 04-networks-compose.md
    ├── 05-docker-hub-github.md
    └── 06-practice-challenges.md
```

## 1. Install and verify
Install Docker Desktop for your operating system. On Windows, follow Docker's current WSL 2 setup instructions if prompted. Start Docker Desktop and wait for the engine to become ready.

```bash
docker --version
docker info
docker run hello-world
```

## 2. Build your first image
Run these commands from the project root (the folder containing Dockerfile):

```bash
docker build -t devops-project-2:v1 .
docker images
```

## 3. Run the container
```bash
docker run -d --name devops-web -p 8080:80 devops-project-2:v1
docker ps
```
Open http://localhost:8080 in your browser.

## 4. Inspect the container
```bash
docker logs devops-web
docker inspect devops-web
docker exec -it devops-web sh
```
Inside the container shell, run `ls /usr/share/nginx/html`, then type `exit`.

## 5. Stop, start, and remove
```bash
docker stop devops-web
docker ps -a
docker start devops-web
docker rm -f devops-web
```

## 6. Change the host port
```bash
docker run -d --name devops-web-9090 -p 9090:80 devops-project-2:v1
```
Open http://localhost:9090.

## 7. Use a bind mount (live website changes)
From the project root:

```bash
docker run -d --name devops-live -p 8081:80 -v "$(pwd):/usr/share/nginx/html:ro" nginx:alpine
```
Open http://localhost:8081. Edit `index.html`, refresh the browser, and see the change. On Windows PowerShell, if `$(pwd)` does not work in your shell, use `${PWD}:/usr/share/nginx/html:ro`.

Remove it:
```bash
docker rm -f devops-live
```

## 8. Use Docker Compose
```bash
docker compose up -d --build
docker compose ps
docker compose logs
```
Open http://localhost:8082. Stop the Compose app:
```bash
docker compose down
```

## 9. Publish to Docker Hub
Create a Docker Hub account, then:
```bash
docker login
docker tag devops-project-2:v1 YOUR_DOCKERHUB_USERNAME/devops-project-2:v1
docker push YOUR_DOCKERHUB_USERNAME/devops-project-2:v1
```
Replace the placeholder with your actual Docker Hub username. Never put passwords or tokens in project files.

## 10. Push to GitHub
Create an empty GitHub repository named `devops-project-2-docker`. Then run:
```bash
git init
git add .
git commit -m "Complete Docker practical project"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/devops-project-2-docker.git
git push -u origin main
```
Replace the placeholder with your GitHub username.

## Completion checklist
- [ ] Docker Desktop installed and engine running
- [ ] `hello-world` ran successfully
- [ ] Built `devops-project-2:v1`
- [ ] Website opened on port 8080
- [ ] Inspected logs and container shell
- [ ] Practised stop/start/remove
- [ ] Tested port mapping and bind mount
- [ ] Started and stopped app with Compose
- [ ] Pushed image to Docker Hub
- [ ] Pushed project to GitHub

Read the files in `docs/` for detailed explanations and extra challenges.
