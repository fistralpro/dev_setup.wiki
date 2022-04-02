# Common commands
## BUILD IMAGE
Sample images


## RUN CONTAINERS
Start a new container for an image   
```
docker run {image}
docker run springio/mock_planefinder 
```

## Test images for vulnerabilities
```
docker scan {image}
docker scan d312aa7e4c8d
docker scan mongo:latest
```

## Issues
[Docker Snyk does not work on WSL2 for alpine versions ](docs.docker.com/engine/scan/)


