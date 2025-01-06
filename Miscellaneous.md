## Creating a Docker container with Ruby on it

Clone this repo 
```
git clone https://github.com/hectorcorrea/webdev-nutshell.git
cd webdev-nutshell
```

Once inside the `webdev-nutshell` directory create the docker image (the command must be run on the same folder as the `Dockerfile` is saved):

```
docker build -t ruby-image .
```

Create the Docker container
```
docker create --name ruby-server --publish 3000:3000 ruby-image
```

Start the container
```
docker start ruby-server
```

SSH into the container
```
docker exec -it ruby-server /bin/bash
```

## Docker clean up
```
docker stop your-container
docker rm your-container
docker system prune -a -f
```

## Docker
Docker Hub https://hub.docker.com/_/ruby
Keep container running https://devopscube.com/keep-docker-container-running/

Start the container (detached interactive) https://stackoverflow.com/a/31143261/446681
```
docker run -dit -p 3000:3000 --name ruby-server ruby-image
```


## Mozilla web
https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web


## VS Code Docker Extension
https://code.visualstudio.com/docs/devcontainers/containers
https://code.visualstudio.com/docs/devcontainers/tutorial
https://code.visualstudio.com/docs/devcontainers/create-dev-container

https://containers.dev/implementors/json_reference/
https://containers.dev/implementors/reference/


