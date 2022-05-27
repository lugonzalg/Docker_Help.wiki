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
    docker build .                                                                                                                                                                                                 
elif [ "$1" = "run" ]                                                                                                                                                                                              
then                                                                                                                                                                                                               
    docker_id=$(docker images | sed -n '2p' | awk '{ print $3 }')                                                                                                                                                  
    echo "id: $docker_id"                                                                                                                                                                                          
    docker run $docker_id "hey from bash D:"                                                                                                                                                                       
fi                                                                                                                                                                                                                 
```

Change ENTRYPOINT for CMD, the argument will change the binary it executes.

i.e 
   CASE 1: docker run [docker_ID] "HeyHo"
           > HeyHo
   CASE 2: docker run ... /bin/date
           > Fri May 27 22:24:01 UTC 2022

```Dockerfile
FROM ubuntu:14.04

CMD ["/bin/echo" , "Hi CMD!"]
```
