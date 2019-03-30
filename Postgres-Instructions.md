### Install docker community edition
open up powershell or command prompt and enter the following commands

### Install postgres version 11.2
docker pull postgres:11.2

### start postgres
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

### type \q and press enter to exit