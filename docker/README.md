# BotSmith Docker Hub Image

Starts BotSmith from [DockerHub Image](https://hub.docker.com/r/botsmithai/botsmith)

## Usage

1. Create `.env` file and specify the `PORT` (refer to `.env.example`)
2. `docker compose up -d`
3. Open [http://localhost:3000](http://localhost:3000)
4. You can bring the containers down by `docker compose stop`

## 🔒 Authentication

1. Create `.env` file and specify the `PORT`, `BOTSMITH_USERNAME`, and `BOTSMITH_PASSWORD` (refer to `.env.example`)
2. Pass `BOTSMITH_USERNAME` and `BOTSMITH_PASSWORD` to the `docker-compose.yml` file:
    ```
    environment:
        - PORT=${PORT}
        - BOTSMITH_USERNAME=${BOTSMITH_USERNAME}
        - BOTSMITH_PASSWORD=${BOTSMITH_PASSWORD}
    ```
3. `docker compose up -d`
4. Open [http://localhost:3000](http://localhost:3000)
5. You can bring the containers down by `docker compose stop`

## 🌱 Env Variables

If you like to persist your data (flows, logs, apikeys, credentials), set these variables in the `.env` file inside `docker` folder:

-   DATABASE_PATH=/root/.botsmith
-   APIKEY_PATH=/root/.botsmith
-   LOG_PATH=/root/.botsmith/logs
-   SECRETKEY_PATH=/root/.botsmith
-   BLOB_STORAGE_PATH=/root/.botsmith/storage

BotSmith also support different environment variables to configure your instance. Read [more](https://docs.flowiseai.com/environment-variables)
