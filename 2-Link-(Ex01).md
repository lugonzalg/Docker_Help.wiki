Page 28

"Start a MySQL container, give it a name via the --name CLI option, and set the 
MYSQL_ROOT_PASSWORD via an environment variable:"
      
       docker run --name mysqlwp -e MYSQL_ROOT_PASSWORD=wordpressdocker -d mysql

Page 30
```bash
if [ "$1" = "pull"  ]
then
    docker pull wordpress:latest
    docker pull mysql:latest
elif [ "$1" = "images" ]
then
    docker images | grep -E "thingsboard|mysql"
elif [ "$1" = "run_mysql" ]
then
    docker run --name mysqlwp -e MYSQL_ROOT_PASSWORD=wordpressdocker \
    -e MYSQL_DATABASE=wordpress \
    -e MYSQL_USER=wordpress \
    -e MYSQL_PASSWORD=wordpresspwd \
    -v /home/docker/mysql:/var/lib/mysql \
    -d mysql
elif [ "$1" = "run_wp" ]
then
    docker run --name wordpress --link mysqlwp:mysql -p 81:80 \
    -e WORDPRESS_DB_NAME=wordpress \
    -e WORDPRESS_DB_USER=wordpress \
    -e WORDPRESS_DB_PASSWORD=wordpresspwd \
    -d wordpress
elif [ "$1" = "show" ]
then
    ifconfig | grep -A1 docker0 | grep inet | awk '{ print $2 }'
else
    if [ -z "$1" ]
    then
        echo "Error: No argument"
    else
        echo "Error: Wrong argument $1"
        echo "Arguments:\n\trun\n\tinteract\n\tlist\n\tshow"
    fi
fi
```

RUN_MYSQL:
    set env for user, pass, database and create a volume for data dump from host.
    name mysql

RUN_WP:
    set env for ... (same).
    name wordpress

After raising both containers, check with 'ls /home/docker/mysql' on the host.