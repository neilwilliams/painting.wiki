Follow this:
https://github.com/craigdavies7/painting/wiki/Getting-Started

## Using a Mongo client
Download and install a client. E.g 
https://robomongo.org/download

Setup new connection:
- Address: localhost
- Port: 27017

## Using the Mongo Shell
Connect to the painting_db container:
```
docker exec -it painting_db /bin/bash
```

Login to.mongo
```
mongo
```

To exit mongo, whilst in the terminal:

`
exit
`

# Creating a new Database, and simple queries
To create a new database 

`
use myDataBase
`

To check you are in the correct place:

`
db
`

This will show you the name of the database you are currently in.

**N.B if you do not insert anything into the database then it will not be saved.**

To insert something, making sure you're in the right database

`
db.myCollection.insert({"Greeting":"Hello World", "project":"courses_api"})
`

**myCollection** is the name of the collection. Collections do not have to be created before they are inserted in to. If they don't exist they just get created when the insert happens.

To find stuff

`
db.myCollection.find()
`

To make it easier to read:

`
db.myCollection.find().pretty()
`

To find by any fields (like a where clause in SQL)

`
db.myCollection.find({"project":"courses_api"}).pretty()
`

This will then return all documents in myCollection that "project" with the value "courses_api". 

The same logic can be used for deleting:

`
db.myCollection.remove({"project":"courses_api"})
`

Updating is a little bit more complicated.

`
db.myCollection.update({"project":"courses_api"},{"$set":{"branch":"master","Greeting":"This is the courses API"}})
`

This query will add a new property "branch" with the value "master" and will also change the "Greeting" to "This is the courses API". update() takes two parameters, the first parameter is the same as find. then the second paramter tells the update what to do. For this example it's the "$set" update operator to set new values.

This is a good reference page:
https://docs.mongodb.com/manual/core/crud-introduction/

# Tutorial
https://www.codeschool.com/courses/the-magical-marvels-of-mongodb