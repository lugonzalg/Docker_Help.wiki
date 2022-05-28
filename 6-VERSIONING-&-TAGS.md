Page 48

Tag an image:

```bash
docker tag ubuntu:14.04 foobar
```

```bash
docker_id=$(docker images | grep 14.04 | awk '{ print $3 }')                                                                                                                                                       
echo "id: $docker_id"

if [ "$1" = "cookbook" ]                                                                                                                                                                                         
then                                                                                                                                                                                                               
    docker tag $docker_id barfoo:cookbook                                                                                                                                                                          
fi           
```