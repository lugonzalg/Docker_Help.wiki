Deploy DB, APP and a wen server.

```bash
#!/bin/bash

if [[ "$1" = "run" ]]; then
	docker run -d --name database -e MYSQL_ROOT_PASSWORD=root mysql
	docker run -d -p 5000:5000 --link database:db --name web flask:latest
	docker run -d --link web:application --name lb nginx
fi
```

The app is linked to the DB. It share's ENV with the DB.

```bash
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
```bash
docker exec -it web cat /etc/hosts | tail -2
```
```terminal
172.17.0.2	db e1254d1942fd database
172.17.0.3	6d55ab0ed140
```

The web is linked to the app. It share's ENV with the app.

```bash
docker exec -it lb env
```
```terminal
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
HOSTNAME=573df4bf537a
TERM=xterm
APPLICATION_PORT=tcp://172.17.0.3:5000
APPLICATION_PORT_5000_TCP=tcp://172.17.0.3:5000
APPLICATION_PORT_5000_TCP_ADDR=172.17.0.3
APPLICATION_PORT_5000_TCP_PORT=5000
APPLICATION_PORT_5000_TCP_PROTO=tcp
APPLICATION_NAME=/lb/application
APPLICATION_ENV_LANG=C.UTF-8
APPLICATION_ENV_GPG_KEY=A035C8C19219BA821ECEA86B64E628F8D684696D
APPLICATION_ENV_PYTHON_VERSION=3.10.4
APPLICATION_ENV_PYTHON_PIP_VERSION=22.0.4
APPLICATION_ENV_PYTHON_SETUPTOOLS_VERSION=58.1.0
APPLICATION_ENV_PYTHON_GET_PIP_URL=https://github.com/pypa/get-pip/raw/6ce3639da143c5d79b44f94b04080abf2531fd6e/public/get-pip.py
APPLICATION_ENV_PYTHON_GET_PIP_SHA256=ba3ab8267d91fd41c58dbce08f76db99f747f716d85ce1865813842bb035524d
NGINX_VERSION=1.21.6
NJS_VERSION=0.7.3
PKG_RELEASE=1~bullseye
HOME=/root
```
```bash
docker exec -it lb cat /etc/hosts | tail -2
```
```terminal
172.17.0.3	application 6d55ab0ed140 web
172.17.0.4	573df4bf537
```

[linking containers](https://docs.docker.com/network/links/)