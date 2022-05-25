Docker Cookbook - Page 22
    
    1.12 Running a Docker Container in Detached Mode
        
        flag : -d (Detached)
        
        simple pull : docker run -d -p 1234:1234 python:2.7 python -m SimpleHTTPServer 1234

        With the below snippet, it pulls/run the container, gets in to interact inside of it, shows it in Firefox and lists the available           
        docker images.

```bash
if [ "$1" = "run" ]
then
    docker run -d -p 1234:1234 python:2.7 python -m SimpleHTTPServer 1234
elif [ "$1" = "interact" ]
then
    docker_id=$(docker ps | grep Simple | awk '{ print $1 }' | tr -d '\n')
    echo "The docker id is $docker_id"
    docker exec -ti $docker_id /bin/bash
elif [ "$1" = "list" ]
then
    docker ps | head -1 | awk '{ print $3 }'
    docker ps | tail -n +2 | awk '{ print $2 }'
elif [ "$1" = "status" ]
then
    docker ps
elif [ "$1" = "show" ]
then
    ifconfig | grep -A1 docker0 | grep inet | /usr/bin/firefox --new-window $(awk '{ print $2 }'):1234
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

![](https://github.com/lugonzalg/Docker_Help/blob/master/img/Screenshot%20from%202022-05-25%2020-50-28.png)