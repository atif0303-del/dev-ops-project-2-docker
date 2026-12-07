# 06 — Practice challenges

Complete these independently after the main walkthrough.

1. Change the main heading in `index.html`, rebuild the image with tag `v2`, and run it on host port `8083`.
2. Add a third page named `contact.html`, link it from the home page, update the Dockerfile, rebuild, and test it.
3. Run two containers from the same image using different host ports.
4. Inspect a container and identify its mapped ports and network.
5. Create a Docker network, run a container attached to it, inspect the network, then clean up.
6. Start and stop the app using Docker Compose.
7. Push a `v2` tag to Docker Hub.
8. Add screenshots of the running website and terminal output to your GitHub README.

## Useful cleanup
```bash
docker compose down
docker rm -f devops-web web-9090 devops-live
docker network prune
```
Review the containers before removing anything. `docker network prune` removes unused networks.
