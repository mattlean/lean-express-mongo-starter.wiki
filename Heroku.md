There is an example project setup for deployment to [Heroku](https://heroku.com) found on the ```heroku``` branch. This branch is basically identical to the ```master``` branch except it is configured to use the [mLab MongoDB Heroku add-on](https://elements.heroku.com/addons/mongolab) when running on Heroku.

You can compare the differences between the ```master``` and ```heroku``` branches here:
https://github.com/IsaacLean/lean-express-mongo-starter/compare/master...heroku

# Setup
1. [Register a Heroku account](https://heroku.com)
2. [Setup the Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli)
3. [Create a Heroku app to deploy to](https://devcenter.heroku.com/articles/git#creating-a-heroku-remote)
4. [Add the mLab MongoDB add-on to your Heroku app](https://devcenter.heroku.com/articles/mongolab#adding-mlab-as-a-heroku-add-on)
5. Deploy the ```heroku``` branch with: ```git push heroku heroku:master```

# Run Heroku App Locally
To run your Heroku app locally, first [setup your ```.env``` file](https://devcenter.heroku.com/articles/heroku-local#set-up-your-local-environment-variables) to point to the mLab MongoDB. Note that ```.env``` should never be versioned and is already listed in your ```.gitignore```.

After that all you need to do is run ```npm run preview``` and view the application at [http://localhost:5000](http://localhost:5000). Now start developing!

