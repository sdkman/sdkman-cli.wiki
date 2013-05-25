GVM is deployed to three distinct Heroku environments. Each environment matches a branch on the GitHub repository:

* **dev**: the continuous deployment environment triggered by push to master branch
* **beta**: for new features to be trialled by the community prior to release
* **production**: speaks for itself

Pushing to the appropriate branch will trigger a build of that branch on [drone.io](https://drone.io/github.com/gvmtool/gvm), which will in turn deploy to the appropriate Heroku instance.

### What it takes to get a GVM instance running on Heroku

To deploy to Heroku, you need to follow their initial instructions for [getting started](https://devcenter.heroku.com/articles/quickstart#step-1-sign-up).

Because GVM is a [Vert.x](http://vertx.io/) application, Heroku instances are provisioned using a special [Vert.x Buildpack](https://github.com/marcoVermeulen/heroku-buildpack-vertx-jdk7). Open a terminal and run the following commands:

    $ cd /path/to/my/gvm
    $ heroku apps:create --app mygvm
    $ heroku config:add --app mygvm BUILDPACK_URL=https://github.com/marcoVermeulen/heroku-buildpack-vertx-jdk7.git

This will provision a new empty Heroku Vert.x application and add a `heroku` remote to your git repo. A new Heroku instance needs to be backed by a MongoDB database. Our dev, beta and production instances are currently hosted at [MongoHQ](https://www.mongohq.com), although other providers will work equally well. The database can be configured by setting the following environment variables on Heroku:

    GVM_DB_ADDRESS="mongo-persistor"
    GVM_DB_HOST="xxx.mongohq.com"
    GVM_DB_PORT="1234"
    GVM_DB_NAME="gvm"
    GVM_DB_PASSWORD="mypassword"
    GVM_DB_USERNAME="myusername"

This is performed by issuing the following command using the heroku toolbelt:

    $ heroku config:set --app mygvm \
        GVM_DB_ADDRESS="mongo-persistor" \
        GVM_DB_HOST="xxx.mongohq.com" \
        GVM_DB_PORT="1234" \
        GVM_DB_NAME="gvm" \
        GVM_DB_USERNAME="myusername" \
        GVM_DB_PASSWORD="mypassword"

To prime the database with your first Candidate and version, please refer to the [readme file](https://github.com/gvmtool/gvm#running-the-server-locally) of this project.

Last but not least, branch, build and push your gvm application to Heroku for deployment:

    $ git checkout -b release
    $ ./gradlew -i
    $ git add -f build
    $ git commit -m 'Release message.'
    $ git push -f heroku release:master

After a few moments, your application should be up and running which can be confirmed by:

    $ curl -s http://mygvm.herokuapp.com/alive
    OK

Happy deploying!