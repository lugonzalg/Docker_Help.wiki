Page 59

```bash
#src = https://stackoverflow.com/questions/2853803/how-to-echo-shell-commands-as-they-are-executed

set -x

if [ "$1" = "create" ]
then
    docker pull registry:2
    docker run -d -p 5000:5000 registry:2
    curl -i http://localhost:5000/v2/
elif [ "$1" = "pull" ]
then
    docker pull ubuntu:14.04
elif [ "$1" = "push" ]
then
    docker tag ubuntu:14.04 localhost:5000/ubuntu
    docker push localhost:5000/ubuntu
elif [ "$1" = "ping" ]
then
    curl -i http://localhost:5000/v2/
elif [ "$1" = "ip" ]
then
    ifconfig | grep -A1 docker0 | grep inet | awk '{ print $2 }'
else
    if [ -z $1 ]
    then
        echo "Error: No parameters"
    else
        echo "Error: Wrong parameter"
        echo "Commands:\n\tcreate\n\t"
    fi
fi
```

enable insecure-registry option.

```file
sudo vim /etc/default/docker

> DOCKER_OPTS="--insecure-registry [docker_IP]:5000"
```
restart docker
```bash
sudo service docker restart
```
Page 61
```bash
...
elif [[ "$1" = "catalog" ]]; then
	curl -i "$ip"_catalog
elif [[ "$1" = "manifest" ]]; then
	curl -i "$ip"foobar/manifests/latest
elif [[ "$1" = "tag-list" ]]; then
	curl -i "$ip"foobar/tags/list
...
```
[Docker API](https://docs.docker.com/registry/spec/api/)

AUTOMATION THROUGH GIT HOOK

Page 66

```quote
create a bash script, ./git/hooks/post-commit
```
```bash
#!/bin/bash

tag=`git log -1 HEAD --format="%h"`
docker build -t foobar:$tag $DOCKERFILE_PATH

```
Each commit is done, it will build a new image. This way, testing your own programs would be easier.
[webhook](https://docs.docker.com/docker-hub/builds/#webhooks)