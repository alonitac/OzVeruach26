# Docker containers

Every machine that runs AgroPilot needs the same steps in the same order - install `uv`, install Node, clone the repo, write a `.env` per service, write systemd units, install PostgreSQL, all with the same versions.

A **container** solves this. It packages an app together with everything it needs to run (the OS libraries, the Python version, the installed packages) and runs it isolated from the rest of the machine. A machine that has Docker can run any container, no matter what else is installed on it.


## Images and containers

Three words you need:

- An **image** is a read-only package: a filesystem (OS files, Python, your code, the installed packages) plus a default command to run.
- A **container** is a running instance of an image. You can start many containers from one image, like many objects from one class.
- The **host machine** (or just **the host**) is the machine the containers run on: your laptop, the CI runner, or the EC2 instance. Docker is installed on the host. The containers share the host's CPU, memory, and disk, but each one has its own filesystem, its own processes, and its own network.

Images are stored in a **registry**. The default one is [Docker Hub](https://hub.docker.com). When you ask Docker to run an image you don't have, it pulls it from there.

## Install Docker

- **Linux, or WSL on Windows**:

    ```bash
    curl -fsSL https://get.docker.com | sudo sh
    sudo usermod -aG docker $USER
    ```

    Log out and back in so the group change applies. Then you can run `docker` without `sudo`.

- **macOS**: install [Docker Desktop](https://docs.docker.com/desktop/setup/install/mac-install/).

Check it works:

```bash
docker run --rm hello-world
```

## Your first container

You don't need Python installed to run Python:

```bash
docker run --rm python:3.13-slim python -c "import sys; print(sys.version)"
```

The first time, Docker downloads the image. Then it starts a container, runs the command, prints the version and exits.

The image name is `python`, and the **tag** is `3.13-slim`. A tag is a version of an image. `slim` is a smaller variant without tools you rarely need. If you don't give a tag, Docker uses `latest`. Avoid `latest` for anything that matters: it points at whatever was released last, so the same command can give a different result next month.

List the images you have locally:

```bash
docker images
```

## Run PostgreSQL for the registry

You already installed PostgreSQL on your machine. Here is the same database, in one command, without installing anything:

```bash
docker run -d --name registry-db \
  -e POSTGRES_USER=agropilot \
  -e POSTGRES_PASSWORD=agropilot \
  -e POSTGRES_DB=registry \
  -p 5432:5432 \
  postgres:17
```

| Flag | What it does |
| --- | --- |
| `-d` | **Detached**. The container runs in the background and your terminal is free. |
| `--name registry-db` | A name for the container, so you don't have to use its random ID. |
| `-e NAME=value` | Sets an environment variable inside the container. The [`postgres` image](https://hub.docker.com/_/postgres) reads these three on its first start, creates the user and the database. |
| `-p 5432:5432` | **Publishes a port**: `<host port>:<container port>`. The container has its own network. Without `-p`, nothing outside the container, not even the host, can reach PostgreSQL. |

See what's running:

```bash
docker ps
```

Read the container's output:

```bash
docker logs -f registry-db
```

Wait for `database system is ready to accept connections`, then `CTRL+C` (this stops following the logs, not the container).


## Run a command inside a running container

Let's say we want to seed the running database with the tables and rows the registry needs. You can run `psql` tool **inside** the container (the `postgres` image has it):

```bash
docker exec -it registry-db psql -U agropilot -d registry
```

- `docker exec` runs a command in a container that is already running.
- `-it` gives you an interactive terminal, so you can type.

Inside `psql`, list the tables with `\dt`, query one of them, and leave with `\q`.

To get a shell inside the container:

```bash
docker exec -it registry-db bash
```

Look around: `ls /`, `cat /etc/os-release`, `env | grep POSTGRES`. It looks like a separate Linux machine. Type `exit` to leave. The container keeps running.


## Volumes

Every file a container writes goes into a layer that belongs to that container. Delete the container, and its files are deleted with it. That's fine for a stateless service. For a database, the data has to persist.


A **volume** is storage that Docker manages outside of any container. You mount it into a path inside the container. The container writes there as usual, but the data lives in the volume, and the volume outlives the container.

```bash
docker rm -f registry-db

docker run -d --name registry-db \
  -e POSTGRES_USER=agropilot \
  -e POSTGRES_PASSWORD=agropilot \
  -e POSTGRES_DB=registry \
  -p 5432:5432 \
  -v registry-pgdata:/var/lib/postgresql/data \
  postgres:17
```

`-v registry-pgdata:/var/lib/postgresql/data` mounts a volume named `registry-pgdata` at the path where PostgreSQL 17 keeps its data. If the volume doesn't exist, Docker creates it.

Create the tables and seed again. Then delete the container and start a new one with the same `-v`. The data is still there.

```bash
docker volume ls
docker volume rm registry-pgdata     # this deletes the data, for real
```

## Bind mounts

A **bind mount** maps a file or a directory from the host machine into the container. Same `-v` flag, but with a path instead of a name:

```bash
docker run --rm -v "$(pwd)":/data python:3.13-slim ls /data
```

The container sees your current directory at `/data`. Changes on either side are visible on the other side right away.

| | Volume | Bind mount |
| --- | --- | --- |
| Where the data lives | Docker manages it | A path you choose on the host |
| Typical use | Database files, data the app owns | Config files you edit, source code during development |
| `-v` syntax | `-v name:/path` | `-v /host/path:/path` |

## Environment variables and `.env`

A container is configured the same way as your services: environment variables. Pass them one by one with `-e`, or load a whole file with `--env-file`:

```bash
docker run --env-file .env ...
```

The file is read at run time. It is not stored in the image.


# Exercises

### :pencil2: Database tests, on SQLite and on PostgreSQL

The registry tests run on SQLite. Production runs on PostgreSQL. You use SQLAlchemy so the same code works on both, but the two databases don't behave the same. PostgreSQL is stricter about types, `LIKE` is case-sensitive on PostgreSQL but not on SQLite, and SQLite ignores foreign keys unless you turn them on. A test suite that runs only on SQLite never sees these bugs. Production does.

#### API tests vs database tests

Your API tests send an HTTP request to an endpoint and check the response. They test the whole service at once: routing, validation, the code, the database. When one fails, you know *something* is broken.

A **database test** skips HTTP. It calls the code that talks to the database directly, against a real database, and checks what was written and what came back. It answers questions an API test answers poorly:

#### 1. Find your data access layer

The registry service should have one Python module where all the SQLAlchemy code lives: the models (`Farm`, `Plot`, ...) and the functions that read and write them, such as `create_plot(session, ...)`, `get_plot(session, plot_id)`, `list_plots(session, farm_id)`. It may be called `db.py`, `models.py`, `repository.py`, or `crud.py`.

Find it. If your route handlers build SQLAlchemy queries themselves, move those queries into functions in one module first. A handler should only call them. Now you can test the queries without HTTP.

#### 2. Write the tests

A database test is a simple function - it gets a SQLAlchemy session to an empty database, writes, reads back, and checks if the data is what you expect, e.g.:

```python
def test_plot_round_trip(session):
    farm = repo.create_farm(session, name="North")
    plot = repo.create_plot(session, farm_id=farm.id, name="Block A")

    assert repo.get_plot(session, plot.id).name == "Block A"
```

Let your coding agent write the rest:

> In `services/registry-service`, write database tests for the data access layer in `<your module>`.
>
> - In `tests/conftest.py`, add a `session` fixture: a SQLAlchemy session to a fresh, empty database for every test. Read the URL from `DATABASE_URL`, default to in-memory SQLite. Create the tables before the test and drop them after.
> - In `tests/test_db.py`, call the data access functions directly, not through HTTP. Reach 100% branch coverage of `<your module>`.
> - Cover: round trips (what you write is what you read back), constraints (unknown farm id, duplicate unique values, missing required fields raise `IntegrityError`), list and filter queries with mixed-case names.
> - Don't change the code to make a test pass. If a test finds a bug, stop and tell me.

#### 3. Run them on SQLite, then on PostgreSQL

On SQLite (the default):

```bash
uv run pytest tests/test_db.py
```

On PostgreSQL. Start a throwaway database:

```bash
docker run -d --rm --name registry-test-db \
  -e POSTGRES_PASSWORD=test -e POSTGRES_DB=registry_test \
  -p 5433:5432 \
  --tmpfs /var/lib/postgresql/data \
  postgres:17
```

- `--tmpfs` keeps the data in memory: fast, and it disappears with the container. Exactly what tests want.

Run the same tests against it. Use the URL prefix your driver needs (for example `postgresql+psycopg://`):

```bash
DATABASE_URL=postgresql+psycopg://postgres:test@127.0.0.1:5433/registry_test \
  uv run pytest tests/test_db.py
```

Do all tests pass on both? If not, which bug did SQLite hide? Fix the code, not the test.

When you're done, run `docker stop registry-test-db`. Because of `--rm`, the container and its data are deleted.


#### 4. Run both in CI

SQLite is what developers use day to day. PostgreSQL is what production uses. CI should test both. In the registry CI workflow:

- Use a [matrix](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/run-job-variations) with two values, `sqlite` and `postgres`, so the test job runs twice.
- For the `postgres` run, start PostgreSQL as a [service container](https://docs.github.com/en/actions/tutorials/use-containerized-services/create-postgresql-service-containers): GitHub Actions runs the same `postgres:17` image next to your job, the same way you just ran it with `docker run`. Set `TEST_DATABASE_URL` to point at it.
- A pull request is green only when both runs pass.
