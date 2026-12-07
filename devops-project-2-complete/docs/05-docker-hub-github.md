# 05 — Docker Hub and GitHub

## Docker Hub
1. Create a Docker Hub account.
2. Sign in from your terminal with `docker login`.
3. Tag and push the image:

```bash
docker tag devops-project-2:v1 YOUR_DOCKERHUB_USERNAME/devops-project-2:v1
docker push YOUR_DOCKERHUB_USERNAME/devops-project-2:v1
```

Replace the placeholder. Keep credentials private.

## GitHub
Create an empty GitHub repository named `devops-project-2-docker`, then:

```bash
git init
git add .
git commit -m "Complete Docker practical project"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/devops-project-2-docker.git
git push -u origin main
```
