## Start your containers using this command instead of docker-compose up:
```
docker-compose run --service-ports painting_web sbt -jvm-debug 9999 run
```

Then setup a new debug configuration in IntelliJ:
http://stackoverflow.com/a/22195593