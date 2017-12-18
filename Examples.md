# Hello World
* Source: ```routes/index.js```
* URI: ```/hello-world```

Sends text from Express application to the client. [Based off the Express Hello world example.](https://expressjs.com/en/starter/hello-world.html)

# Template Test
* Sources: ```app.js```, ```routes/index.js```
* URI: ```/template-test```

Sends HTML document from Express application to the client. Demonstrates utilization of Pug templates and serving of static files.

# Kitten Database
* Sources: ```app.js```, ```models/kitten.js```, ```routes/kitten-db.js```
* URI: ```/kitten-db```

Demonstrates basic querying and storing of MongoDB data with Mongoose. [Based off the Mongoose Getting Started guide.](http://mongoosejs.com/docs/index.html)

# REST API
* Sources: ```app.js```, ```models/question.js```, ```routes/rest-api.js```
* Test: ```routes/__tests__/rest-api.test.js```
* URI: ```/rest-api```

Demonstrates a basic REST API implemented with Express and Mongoose.