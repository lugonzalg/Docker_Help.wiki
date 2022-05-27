Page 38

# Use Docker commit to create new image with persistent changes made on it.

docker run -t -i ubuntu:14.04 /bin/bash

![](https://github.com/lugonzalg/Docker_Help/blob/master/img/Screenshot%20from%202022-05-27%2023-03-38.png)

docker_ID=69079aaaaab1

Run the container create a file inside of it, exit container and commit it.

docker commit [docker ID] ubuntu:update

Docker diff [container ID], it will show the differences.



Page 59

A means that the file or directory 
listed was added, C means that there was a 
changemade, and D means that it was deleted.