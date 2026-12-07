# 04 — Networks and Docker Compose

## Create and inspect a network
```bash
docker network create devops-net
docker network ls
docker network inspect devops-net
docker network rm devops-net
```

## Docker Compose
Compose reads `compose.yaml` and manages the app as a service.

```bash
docker compose up -d --build
docker compose ps
docker compose logs
docker compose down
```

Open http://localhost:8082 while the Compose service is running.

Compose creates a project network automatically. You do not need to create one manually for this simple app.
