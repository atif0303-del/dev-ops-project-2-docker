# 02 — Images and containers

- **Image:** a packaged, read-only template used to create containers.
- **Container:** a running or stopped instance created from an image.
- **Dockerfile:** the recipe Docker uses to build an image.

```bash
docker build -t devops-project-2:v1 .
docker images
docker run -d --name devops-web -p 8080:80 devops-project-2:v1
docker ps
docker ps -a
docker logs devops-web
docker inspect devops-web
docker exec -it devops-web sh
```

Inside the shell, try `ls` and `ls /usr/share/nginx/html`, then `exit`.

```bash
docker stop devops-web
docker start devops-web
docker rm -f devops-web
docker rmi devops-project-2:v1
```
Only remove the image after its containers are removed.
