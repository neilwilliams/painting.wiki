It is very easy to run the application in a production environment, as it is used on a server

There is another docker compose file - docker-compose-staging.yml, which is very similar to the docker cloud stack file. This can be used instead of the default docker-compose.yml.

Before we use it though, we need to build the image into the tag "painting:latest". So first, execute the following command from your projects root directory:
```
docker build -t painting:latest .
```

Once this has finished you can then run docker-compose, using the different file:
```
docker-compose -f docker-compose-staging.yml up
```

This command will execute a binary file which was created during the build phase. It also uses the application-prod.conf file.

When it's up and running, you can view the site on port 80:
> http://localhost
