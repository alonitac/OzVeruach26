# Docker images

So far you ran images other people built: `postgres`, `python`. Now you build one for your own code: `registry-service`.

## The Dockerfile

A **Dockerfile** is a text file with the steps that build an image. Create `services/registry-service/Dockerfile`:

```dockerfile
FROM python:3.12-slim

RUN pip install --no-cache-dir uv

WORKDIR /app

COPY pyproject.toml uv.lock ./
RUN uv sync --locked --no-dev

COPY . .

ENV PATH="/app/.venv/bin:$PATH"
EXPOSE 8000
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

| Instruction | What it does |
| --- | --- |
| `FROM python:3.12-slim` | The **base image**. Every image starts from another image. This one already has Debian and Python 3.12. |
| `RUN pip install --no-cache-dir uv` | Installs `uv` with `pip` at build time. `--no-cache-dir` keeps pip's download cache out of the image. In a real project, pin a version (`uv==X.Y.Z`). |
| `WORKDIR /app` | The directory the next instructions run in. Docker creates it. |
| `COPY pyproject.toml uv.lock ./` | Copies only the two dependency files from the host into the image. |
| `RUN uv sync --locked --no-dev` | Runs a command **at build time**. It installs the exact versions from `uv.lock` into `/app/.venv`, without dev dependencies like `pytest`. |
| `COPY . .` | Copies the rest of the service code. |
| `ENV PATH=...` | Puts the virtual environment first on the `PATH`, so `uvicorn` is the one from `.venv`. |
| `EXPOSE 8000` | Documentation only: the container listens on `8000`. It doesn't publish anything. You still need `-p`. |
| `CMD [...]` | The default command when a container starts. It runs **at run time**, not at build time. |

Two of these lines are worth a closer look: why the code is copied in two steps, and why `--host 0.0.0.0`. We'll get to both.

## `.dockerignore`

`COPY . .` copies everything in the folder. Not everything should go in. Create `services/registry-service/.dockerignore`:

```text
.venv
.env
registry.db
__pycache__
.pytest_cache
htmlcov
```

- **`.venv`**: your local virtual environment would overwrite the one the image just installed. If you are on macOS, it has macOS binaries, which don't run on Linux.
- **`.env`**: anything in the image can be read by anyone who has the image. Secrets never go in an image. Configuration comes in at run time.
- **`registry.db`**: your local SQLite data doesn't belong in the image.

## Build and run

From `services/registry-service`:

```bash
docker build -t registry-service:dev .
```

- `-t registry-service:dev` gives the image a name and a tag.
- `.` is the **build context**: the folder whose files the Dockerfile can `COPY`. Docker sends it to the build, minus what's in `.dockerignore`.

Run it:

```bash
docker run --rm -p 8000:8000 registry-service:dev
```

In another terminal:

```bash
curl http://127.0.0.1:8000/health
```

`{"status":"ok"}`. Your service runs from an image that has everything it needs. The machine doesn't need Python or `uv`.

## `127.0.0.1` inside a container

Remove `--host "0.0.0.0"` from the `CMD`, build, and run again. `curl` now fails, even though the logs say Uvicorn is running. Without `--host`, Uvicorn listens on `127.0.0.1`, its default.

A container has its own network, with its own `127.0.0.1`. `127.0.0.1` inside the container is the container itself, not the host machine. `-p 8000:8000` forwards traffic from the host into the container's network interface. An app that listens only on `127.0.0.1` never sees that traffic. Inside a container, a server must listen on `0.0.0.0` (all interfaces).

Put `--host "0.0.0.0"` back.

The same rule hits you from the other side, and it will happen to you soon. Run the image with your `.env`:

```bash
docker run --rm -p 8000:8000 --env-file .env registry-service:dev
```

`DATABASE_URL` says `@127.0.0.1:5432`. Inside the container, that's the container itself, and there is no PostgreSQL there. The service fails to connect.

## Containers talk by name

The fix: put both containers on the same Docker **network**. On a network you create, containers reach each other by **container name**. Docker runs a small DNS server that resolves the name to the container's address.

```bash
docker network create agropilot

docker rm -f registry-db
docker run -d --name registry-db --network agropilot \
  -e POSTGRES_USER=agropilot -e POSTGRES_PASSWORD=agropilot -e POSTGRES_DB=registry \
  -v registry-pgdata:/var/lib/postgresql/data \
  postgres:17

docker run --rm -p 8000:8000 --network agropilot \
  --env-file .env \
  -e DATABASE_URL=postgresql://agropilot:agropilot@registry-db:5432/registry \
  registry-service:dev
```

- PostgreSQL has no `-p` anymore. Only `registry-service` needs to reach it, and it does that over the `agropilot` network. Nothing on the host or on the internet can reach the database directly.
- `-e` after `--env-file` overrides the value from the file. The host in the URL is now `registry-db`, the container's name.


## Layers and the build cache

Build again, without changing anything:

```bash
docker build -t registry-service:dev .
```

It finishes in a second. Every step says `CACHED`.

Each instruction in a Dockerfile creates a **layer**: the files that this step added or changed. The image is the stack of its layers. When you build, Docker checks each step: if the instruction and the files it uses are the same as last time, it reuses the layer instead of running the step again.

The catch: once one step changes, **every step after it** runs again.

Now change the code. Add a comment to `main.py` and build:

```console
 => CACHED [3/6] WORKDIR /app
 => CACHED [4/6] COPY pyproject.toml uv.lock ./
 => CACHED [5/6] RUN uv sync --locked --no-dev
 => [6/6] COPY . .
```

`uv sync` came from the cache. That's why the Dockerfile copies the dependency files first, installs, and only then copies the code. Your code changes many times a day. Your dependencies change rarely. Put what changes rarely at the top.

## Image tags and versions

`dev` is a tag you made up. In a pipeline, tag each image with the commit it was built from:

```bash
docker build -t registry-service:$(git rev-parse --short HEAD) .
```

Now every image says exactly which code is in it, and going back to a version is running an older tag.

To run your image on another machine, you **push** it to a registry (Docker Hub, GitHub Container Registry, Amazon ECR), and the other machine **pulls** it. You do that in the exercises below. From then on, the compose file runs images from Docker Hub and never builds them.

## Multi-stage builds

Some apps need tools to build that they don't need to run. The `frontend` is one: `npm ci` installs hundreds of packages and `npm run build` compiles the app. The running server needs only the build output.

A **multi-stage build** has more than one `FROM`. Each stage starts from a clean filesystem, and `COPY --from=<stage>` takes only the files you choose from an earlier stage:

```dockerfile
# Stage 1: build
FROM node:22-slim AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: run. Only the build output, no build tools
FROM node:22-slim
WORKDIR /app
ENV NODE_ENV=production
ENV HOSTNAME=0.0.0.0
COPY --from=build /app/.next/standalone ./
COPY --from=build /app/.next/static ./.next/static
COPY --from=build /app/public ./public
EXPOSE 3000
CMD ["node", "server.js"]
```

The final image is only the last stage. Everything else from the `build` stage is thrown away.

This Dockerfile expects `output: "standalone"` in `next.config.ts`. With it, `npm run build` writes a small, self-contained server to `.next/standalone`, with only the packages it really uses. `HOSTNAME=0.0.0.0` is the same rule as `--host 0.0.0.0` for Uvicorn.


# Exercises

### :pencil2: Dockerize the weather and planner services

Write a `Dockerfile` and a `.dockerignore` for `weather-service` (port `8001`) and `planner-service` (port `8002`).

- Build both images. Run all three Python services and PostgreSQL on the `agropilot` network.
- The planner calls the registry and the weather service. Which URLs does it need now? Which containers need `-p`, if all you want is to `curl` the planner from the host?
- Look at `docker images`. How big is each image? Where does most of the size come from?

### :pencil2: The frontend image

Build the `frontend` image with the multi-stage Dockerfile above.

- If your app has no `public/` folder, the build fails on that `COPY`. Fix it.
- Compare the size of your image with the size of the `build` stage alone: `docker build --target build -t frontend:build-stage .`
- The frontend talks to the registry and the planner. Check in your code **where** each request is sent from: from the Next.js server (server components, route handlers), or from the browser? A request from the Next.js server runs inside the container and can use container names. A request from the browser runs on the grower's phone, which has never heard of `registry-service`.


### :pencil2: Build the image in CI

A Dockerfile that nobody builds breaks quietly. Someone adds a package without updating `uv.lock`, and you find out on the day you deploy.

Add a job to the registry CI workflow that, on every pull request:

1. Builds the image.
2. Runs it in the background.
3. Polls `/health` until it answers, and fails the job if it doesn't within 30 seconds.

Docker is already installed on the GitHub Actions `ubuntu-latest` runner.

Then add a last step that, on pushes to `main`, logs in to Docker Hub with a token from Actions secrets and pushes the image tagged with the commit SHA.
