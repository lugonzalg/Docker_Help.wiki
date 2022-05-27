Page 40

ENTRYPOINT.

Create a very simple Dockerfile:

```Dockerfile
FROM ubuntu:14.04

ENTRYPOINT ["/bin/echo"]
```

Run it.

```bash
if [ "$1" = "build" ]                                                                                                                                                                                              
then                                                                                                                                                                                                               
    docker build -t cookbook:hello .                                                                                                                                                                                                 
elif [ "$1" = "run" ]                                                                                                                                                                                              
then                                                                                                                                                                                                               
    docker_id=$(docker images | sed -n '2p' | awk '{ print $3 }')                                                                                                                                                  
    echo "id: $docker_id"                                                                                                                                                                                          
    docker run $docker_id $2"                                                                                                                                                                       
fi                                                                                                                                                                                                                 
```

Change ENTRYPOINT for CMD, the argument will change the binary it executes.

```Dockerfile
FROM ubuntu:14.04

CMD ["/bin/echo" , "Hi CMD!"]
```

i.e 

   CASE 1: docker run [docker_ID] "HeyHo"

           > HeyHo

   CASE 2A: docker run [docker_ID] /bin/date

           > Hey CDM!

   CASE 2B: docker run [docker_ID] /bin/date

           > Fri May 27 22:24:01 UTC 2022

```Dockerfile
FROM ubuntu:14.04

CMD ["/bin/echo" , "Hi CMD!"]
```
```docker
docker build -h
Usage: docker build [OPTIONS] PATH | URL | -
Build a new image from the source code at PATH
--force-rm=false Always remove intermediate containers...
--no-cache=false Do not use cache when building the ...
-q, --quiet=false Suppress the verbose output generated...
--rm=true Remove intermediate containers after ...
-t, --tag="" Repository name (and optionally a tag)...
```

optional src: 

[ ] https://docs.docker.com/develop/develop-images/dockerfile_best-practices/

[ ] https://docs.docker.com/engine/reference/builder/