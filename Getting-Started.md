This app makes use of Docker to manage the local environment. 

- Download and install docker for your mac:
https://docs.docker.com/engine/installation/mac/

- clone this app into your working directory (e.g. ~/Sites/play/painting)

- execute this docker command:
```
docker-compose up
```

Then your server will be running on: 
> http://localhost:9000!

For debugging, head over to the [debugging page](https://github.com/craigdavies7/painting/wiki/Debugging)

## Cleaning the build after changes
```
docker exec -it painting_web sbt clean
```