# 03 — Ports and volumes

## Port mapping
`-p HOST_PORT:CONTAINER_PORT` connects a port on your computer to a port inside the container.

```bash
docker run -d --name web-9090 -p 9090:80 devops-project-2:v1
```
Open http://localhost:9090.

## Bind mount
A bind mount makes a folder on your computer available inside the container. This example mounts the current project folder read-only as Nginx's website directory.

```bash
docker run -d --name devops-live -p 8081:80 -v "$(pwd):/usr/share/nginx/html:ro" nginx:alpine
```
PowerShell alternative if needed: `-v "${PWD}:/usr/share/nginx/html:ro"`.
Edit `index.html`, refresh http://localhost:8081, then remove the test container:

```bash
docker rm -f devops-live
```

A named volume is useful for persistent container data. For this static-site exercise, the bind mount is the simpler demonstration.
