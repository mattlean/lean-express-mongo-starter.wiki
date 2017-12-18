Tests are run with [Mocha](https://mochajs.org) and [Chai](http://chaijs.com). HTTP assertions are made with [SuperTest](https://github.com/visionmedia/supertest).

All tests are found in ```__tests__``` subdirectories and are suffixed with ```.test.js```. They are run with the "testing" flag so they are saved on a local database separate from the development and production databases. This testing database is named ```{DB_NAME}_test``` which by default will be ```lean-express-mongo-starter_test```.

Run tests with: ```npm test {TEST-FILE}```

You can find an example of an integration test for the REST API Test in ```routes/__tests__/rest-api.test.js```.