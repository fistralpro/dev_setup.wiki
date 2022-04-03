# Common commands
## BUILD IMAGE 
Using [example](https://github.com/fistralpro/dev_setup/commit/64a813a7c4441d3cbb1053dec4424d70eb1906b1) dockerfile
```
docker build -t {typeofbuild}/{app_name} .
docker build -t springio/mock_planefinder .
```

## RUN CONTAINERS
Start a _new_ container for an image   
```
docker run {image}
docker run springio/mock_planefinder 
docker run -p {host}:{docker internal} --name {human readable} {image}
docker run -p 7634:8080 --name foo springio/foo
```
Start an _existing container for an image  
```
docker start {human readable or container id}
docker run foo
// or interactively - you'll need to stop it elsewhere is ctrl+c won't work
docker run -a foo
```
Enter shell of running container (you'll need to identify the shell)  
```
docker exec -it {human readable or container id} /bin/sh
docker exec -it foo /bin/sh
docker exec -it foo /bin/bash
```

Stop container/s
```
docker stop {container ID/Name}
docker stop mock_planefinder
docker stop e9bd29aa56b8
docker stop e9bd29aa56b8 6486cf29b6dd
```
  
## Network
List network  
```
docker network ls
docker network inspect {name}
docker network inspect bridge
```

## Test images for vulnerabilities
```
docker scan {image}
docker scan d312aa7e4c8d
docker scan mongo:latest
```

## Issues
[Docker Snyk does not work on WSL2 for alpine versions ](docs.docker.com/engine/scan/)


