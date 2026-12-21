# Docker Compose

At the end of the images tutorial you ran PostgreSQL and three services with `docker network create` and four long `docker run` commands. Nobody remembers those flags, and nobody types them right twice.

[Docker Compose](https://docs.docker.com/compose/) describes the whole stack in one YAML file. One command pulls the images, creates the network and the volumes, and starts every container. The compose file doesn't build anything: it runs the images you pushed to Docker Hub in the images tutorial. It's the same tool you used to start RAGFlow and Langfuse.

## The AgroPilot stack

```text
                 host machine
                      │  127.0.0.1:8000 / 8001 / 8002
┌─────────────────────┼─────────────────────────────────────────────┐
│ compose network     ▼                                             │
│                                                                   │
│   planner ──► registry ──► db (postgres:17) ──► volume pgdata     │
│      │                                                            │
│      └──────► weather ──► Open-Meteo                              │
└───────────────────────────────────────────────────────────────────┘
```

Create `compose.yaml` in the **root** of the repo:

```yaml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_USER: agropilot
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: registry
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U agropilot -d registry"]
      interval: 2s
      retries: 15

  registry:
    image: ${DOCKERHUB_USER}/registry-service:v1
    env_file: ./services/registry-service/.env
    environment:
      DATABASE_URL: postgresql://agropilot:${POSTGRES_PASSWORD}@db:5432/registry
    ports:
      - "127.0.0.1:8000:8000"
    depends_on:
      db:
        condition: service_healthy

  weather:
    image: ${DOCKERHUB_USER}/weather-service:v1
    env_file: ./services/weather-service/.env
    ports:
      - "127.0.0.1:8001:8001"

  planner:
    image: ${DOCKERHUB_USER}/planner-service:v1
    env_file: ./services/planner-service/.env
    environment:
      REGISTRY_URL: http://registry:8000
      WEATHER_URL: http://weather:8001
    ports:
      - "127.0.0.1:8002:8002"
    depends_on:
      - registry
      - weather

volumes:
  pgdata:
```

`REGISTRY_URL` and `WEATHER_URL` are examples. 

Each key under `services` is one container, and maps to flags you already know:

| Compose | `docker run` |
| --- | --- |
| `image: postgres:17` | the image to run |
| `image: <user>/registry-service:v1` | the image to run. If it isn't on the machine, compose pulls it from Docker Hub |
| `environment:` | `-e` |
| `env_file:` | `--env-file` |
| `ports: ["127.0.0.1:8000:8000"]` | `-p 127.0.0.1:8000:8000` |
| `volumes: [pgdata:/var/lib/...]` | `-v pgdata:/var/lib/...` |


### The password and the Docker Hub user

`${POSTGRES_PASSWORD}` and `${DOCKERHUB_USER}` are filled in by compose when it reads the file. It takes the values from your shell, or from a file named `.env` **next to `compose.yaml`**. Create it in the repo root:

```bash
POSTGRES_PASSWORD=agropilot
DOCKERHUB_USER=<your-user>
```

Check that the root `.gitignore` covers it before you commit anything.

## Up

```bash
docker compose up -d
```

- `up` pulls the images it doesn't have, creates everything that doesn't exist yet, and starts it.
- `-d` runs it in the background.
- If you push a new version, change the tag in `compose.yaml` and run `up -d` again. Compose replaces only the containers whose image changed. For a tag that moves, like `latest`, run `docker compose pull` first.

```bash
docker compose ps
```

Every service should be `running`, and `db` should be `healthy`.

Create the tables and the seed rows in the new database. Run your FR-2.2 command inside the `registry` container:

```bash
docker compose exec registry <your setup command>
```

Then:

```bash
curl http://127.0.0.1:8002/<your plan endpoint for North block>
```

## The network, for free

You didn't create a network. Compose creates one for the stack and attaches every service to it. Each service is reachable from the others **by its service name**: `db`, `registry`, `weather`, `planner`. That's why `DATABASE_URL` points at `db:5432` and the planner at `http://registry:8000`.

`127.0.0.1` still means "this container". A URL with `127.0.0.1` between services worked on EC2 with systemd, because all services were processes on the same machine. In containers, each service has its own `127.0.0.1`.

## `depends_on` and health checks

`depends_on` sets the **start order**. On its own, it only waits until the other container has started, not until it's ready. PostgreSQL needs a few seconds after the container starts before it accepts connections. If `registry` connects at startup, it can crash in that window.

That's what the `healthcheck` on `db` is for. Docker runs `pg_isready` every 2 seconds and marks the container `healthy` when it succeeds. `condition: service_healthy` makes `registry` wait for that.

This protects the start of the stack. It doesn't protect you when the database restarts at 3 AM. A service that reaches another service over the network still needs timeouts and retries, as you did with Open-Meteo in P2.

## Working with the stack

```bash
docker compose logs -f planner          # follow one service's logs
docker compose logs -f                  # all of them, interleaved
docker compose exec db psql -U agropilot -d registry
docker compose restart weather
docker compose up -d planner            # replace only the planner (after you changed its tag)
docker compose down                     # stop and delete the containers and the network
```

`down` keeps the volumes, so the data survives. `docker compose down -v` deletes the volumes too, and with them the database. Use it when you want a clean start, and never on production.

## AWS credentials inside containers

`registry-service` writes plot photos to S3 with `boto3`, and `boto3` looks for credentials in `~/.aws/credentials`. Inside the container there is no `~/.aws`. You'll see `NoCredentialsError`.

- **On your laptop**: bind-mount your AWS folder from the host into the container, read-only:

    ```yaml
      registry:
        volumes:
          - ~/.aws:/root/.aws:ro
    ```

    `:ro` means the container can read the files but can't change them. The credentials stay in your home folder, never in the image and never in Git.

- **On EC2**: the instance role from the S3 tutorial works inside containers too. `boto3` gets temporary credentials from the instance metadata service. If it fails only inside the container, raise the instance's metadata **hop limit** to 2: by default, the extra network hop of a container can make the answer get dropped.

    ```bash
    aws ec2 modify-instance-metadata-options --instance-id <id> --http-put-response-hop-limit 2
    ```


# Exercises

### :pencil2: Add the frontend

Build the `frontend` image from the multi-stage Dockerfile from the images tutorial, push it to Docker Hub, and add the `frontend` service to compose with `image:`.

- The grower opens it from a phone. Which address should its port be published on, `127.0.0.1` or all interfaces?
- Go back to the question from the images tutorial: which of the frontend's requests come from the Next.js server, and which from the browser? Each kind needs a different URL.
- Open `http://localhost:3000` and see today's plan for North block.


### :pencil2: Deploy with Compose

In P3, the pipeline installs `uv` and Node on EC2, writes a systemd unit for each service, and runs PostgreSQL in Docker next to them. Replace all of that with the compose file.

- Remove the systemd units from the pipeline. The instance doesn't need them.
- On a clean instance, the pipeline installs only Docker. The rest comes from `compose.yaml`.
- The instance doesn't need the code, only `compose.yaml`. The script copies it to the instance, writes every `.env` from Actions secrets, then runs `docker compose up -d`. The images come from Docker Hub.
- A crash on startup must still turn the job red. Add a `healthcheck` to every service, and look at `docker compose up --wait`.
- The images are public, so the instance can pull them without logging in. What changes if you make the repositories private?
