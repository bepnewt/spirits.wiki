[PostgreSQL 11 Documentation](https://www.postgresql.org/docs/11/index.html)

## Install docker community edition
https://hub.docker.com/editions/community/docker-ce-desktop-windows

## Run the following commands from the command line

### Install PostgreSQL version 11.2
docker pull postgres:11.2

### Start PostgreSQL 
docker run --rm --name pg-spirits -e POSTGRES_PASSWORD=docker -d -p 5432:5432 postgres

### Connect to container and run psql
docker exec -it pg-spirits psql -h localhost -p 5432 -U postgres

### Test that the database works

`psql (11.2 (Debian 11.2-1.pgdg90+1))`
`Type "help" for help.`

`postgres=# SELECT 1;`
 `?column?`
`----------`
        `1`
`(1 row)`

_type \q and press enter to exit_

### Optional

### Download a PostgreSQL Client
[https://wiki.postgresql.org/wiki/PostgreSQL_Clients](https://wiki.postgresql.org/wiki/PostgreSQL_Clients)  I'm looking at using [pgadmin](https://www.pgadmin.org/) or [dbForge](https://www.devart.com/dbforge/postgresql/studio/)

***

Current issues:

1. Figure out how to connect to the container from the host.  You should be able to connect from localhost:5432.  This may be fixed now but I haven't tested.
1. Add a local windows volume that holds the postgres database files so they can persist outside of the container.  I'm able to do this but I'm having an issue with permissions inside the docker container.  The directory I want to mount /var/lib/postgresql/data is owned by root.
