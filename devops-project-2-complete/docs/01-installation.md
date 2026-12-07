# 01 — Installation and first run

1. Download Docker Desktop from the official Docker website for your OS.
2. Install it. On Windows, follow the WSL 2 requirements if the installer asks.
3. Start Docker Desktop and wait until the engine is running.
4. Open a terminal in VS Code.

```bash
docker --version
docker info
docker run hello-world
```

`docker --version` checks the CLI. `docker info` checks that the engine can respond. `hello-world` downloads a small test image (if needed), creates a container, runs it, and prints a success message.
