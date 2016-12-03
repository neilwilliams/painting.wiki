Start your containers:
```
docker-compose up
```

Open a new tab (cmd-t), and run the following:
```
docker exec -it painting_web sbt -jvm-debug 9999
```

Then setup a new debug configuration in IntelliJ:
http://stackoverflow.com/a/22195593