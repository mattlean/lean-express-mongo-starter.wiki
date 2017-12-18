The application can be run with different configurations depending on what environment flag is passed in when the application process is started. The environment flag is determined by ```NODE_ENV```.

The three configurations that are available are:
* Development
* Testing
* Production

So for example, to run the application with the production configuration, pass the "production" environment flag to it with this command: ```NODE_ENV=production node index```

These configurations can be viewed and edited in ```config/```.