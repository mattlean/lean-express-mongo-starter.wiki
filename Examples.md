# Hello World
* Source: ```routes/index.js```
* URI: ```/hello_world```

Sends text from Express application to the client. [Based off the Express Hello world example.](https://expressjs.com/en/starter/hello-world.html)

# Template Test
* Sources: ```app.js```, ```routes/index.js```
* URI: ```/template_test```

Sends HTML document from Express application to the client. Demonstrates utilization of Pug templates and serving of static files.

# MongoDB & Mongoose Test
* Sources: ```app.js```, ```models/kitten.js```, ```routes/mongoTest.js```
* URI: ```/mongo_test```

Demonstrates basic querying and storing of MongoDB data with Mongoose. [Based off the Mongoose Getting Started guide.](http://mongoosejs.com/docs/index.html)

# REST API Test
* Sources: ```app.js```, ```models/question.js```, ```routes/restAPITest.js```
* Test: ```routes/__tests__/restAPITest.test.js```
* URI: ```/rest_api_test```

Demonstrates a basic REST API implemented with Express and Mongoose.