The included Dockerfile's will build images for JungleServer and the database using PostgreSQL.

These instructions assume you've `cd`'d to repository directory.

## With docker-compose

The following will build and run the database image:

`docker-compose up -d --build db`

The following will stop and remove the running container:

`docker-compose down`

## Without docker-compose

Build the image:

`docker build docker/postgres/ --pull --tag jungle_db:latest`

Create and run the container:

```
docker run \
--name jungle_db \
-p 5432:5432 \
-e POSTGRES_USER='jungle' \
-e POSTGRES_PASSWORD='45v*b1*kGZPo5TR%D!9@caL0%rIjjpBZ' \
--restart unless-stopped \
jungle_db
```

And the following will run the container in detached mode (so it doesn't block your console):

```
docker run \
-d \
--name jungle_db \
-p 5432:5432 \
-e POSTGRES_USER='jungle' \
-e POSTGRES_PASSWORD='45v*b1*kGZPo5TR%D!9@caL0%rIjjpBZ' \
--restart unless-stopped \
jungle_db
```

To stop the container if running in the background:

`docker stop jungle_db`

To remove the container:

`docker rm jungle_db`

And finally, to remove the image itself:

`docker rmi jungle_db`

