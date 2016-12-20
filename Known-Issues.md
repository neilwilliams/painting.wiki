Sometimes, some errors can appear which just don't make any sense.

E.g.
```
[CompletionException: java.lang.IllegalStateException: JSR-303 validated property 'name' does not have a corresponding accessor for data binding - check your DataBinder's configuration (bean property versus direct field access)]
```

If you get things like this, try the following steps:

- Clean and recompile
```
docker exec -it painting_web sbt clean compile
```
- Restart the server
  - Go to the tab running docker-compose up, press ctrl-c. Then rerun: 

    > docker-compose up
- Refresh the page:  

  > localhost:9000