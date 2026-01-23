# docker-postgresql

Explore how to use the PostgreSQL on a Docker Container

## Commands

### CLI

1\. Pull the PostgreSQL Docker Image

```sh
docker pull postgres:17-alpine
```

2\. Run a PostgreSQL Container

```sh
docker run -d \
  --name test-postgres-container \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=test \
  -p 5432:5432 \
  postgres:17-alpine
```

with Volume

```sh
docker run -d \
  --name test-postgres-container \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=secret \
  -e POSTGRES_DB=test \
  -p 5432:5432 \
  -v test_pddata:/var/lib/postgresql/data \
  postgres:17-alpine
```

check the Docker volumes ( [doc ref](https://docs.docker.com/reference/cli/docker/volume/ls/) )

```sh
docker volume ls
```

check the disk used by Docker ( [doc ref](https://docs.docker.com/reference/cli/docker/system/df/) )

```sh
docker system df
```

3\. Connect to PostgreSQL

```sh
docker exec -it test-postgres-container psql -U admin -d test
```

Test query

```sql
CREATE TABLE users (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT UNIQUE NOT NULL
);

INSERT INTO users (name, email) VALUES ('John Snow', 'john@snow.got');

SELECT * FROM users;
```

4\. Stop Container

```sh
docker stop test-postgres-container
```

5\. Remove Container

```sh
docker rm -f test-postgres-container
```

## Useful links

- [PostgreSQL](https://www.postgresql.org/)

- [Docker](https://www.docker.com/)

- [Install Docker Engine on Ubuntu | Docker Docs](https://docs.docker.com/engine/install/ubuntu/)

```sh
sudo apt install \
  docker-ce docker-ce-cli \
  containerd.io \
  docker-buildx-plugin \
  docker-compose-plugin
```

- [postgres - Official Image | Docker Hub](https://hub.docker.com/_/postgres/)

- [Getting Started with PostgreSQL on Docker | Postgres Guide](https://postgres.guide/docs/getting-started/)

- [PostgreSQL in Docker: A Step-by-Step Guide for Beginners | DataCamp](https://www.datacamp.com/tutorial/postgresql-docker)

- [[GitHub] matschik/docker-compose-postgres-pgadmin](https://github.com/matschik/docker-compose-postgres-pgadmin) - A Docker Compose setup for PostgreSQL and pgAdmin, ideal for development and testing environments.
