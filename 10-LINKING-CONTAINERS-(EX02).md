Deploy DB, APP and a wen server.

```bash
#!/bin/bash

if [[ "$1" = "run" ]]; then
	docker run -d --name database -e MYSQL_ROOT_PASSWORD=root mysql
	docker run -d --link database:db --name web flask:latest
	docker run -d --link web:application --name lb nginx
fi
```

The app is linked to the DB. It's share ENV with the DB.

```terminal
docker exec -it web env
```
```terminal
...
DB_PORT=tcp://172.17.0.2:3306
DB_PORT_3306_TCP=tcp://172.17.0.2:3306
DB_PORT_3306_TCP_ADDR=172.17.0.2
DB_PORT_3306_TCP_PORT=3306
DB_PORT_3306_TCP_PROTO=tcp
DB_PORT_33060_TCP=tcp://172.17.0.2:33060
DB_PORT_33060_TCP_ADDR=172.17.0.2
DB_PORT_33060_TCP_PORT=33060
DB_PORT_33060_TCP_PROTO=tcp
DB_NAME=/web/db
DB_ENV_MYSQL_ROOT_PASSWORD=root
DB_ENV_GOSU_VERSION=1.14
DB_ENV_MYSQL_MAJOR=8.0
DB_ENV_MYSQL_VERSION=8.0.29-1debian10
...
```