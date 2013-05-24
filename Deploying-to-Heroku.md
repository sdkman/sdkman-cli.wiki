GVM is deployed to three distinct Heroku applications matching branches on GitHub:

* **dev**: the continuous deployment environment triggered by push to master branch
* **beta**: for new features to be trialled by the community prior to release
* **production**: speaks for itself

Pushing to the appropriate branch will trigger a build of that branch on [drone.io](https://drone.io/github.com/gvmtool/gvm), which will in turn deploy to the appropriate Heroku instance.

### Getting a GVM instance running.

Heroku instances are provisioned using a special [Vert.x Buildpack](https://github.com/marcoVermeulen/heroku-buildpack-vertx-jdk7) as follows:

    heroku apps:create --app myapp
    heroku config:add --app myapp BUILDPACK_URL=https://github.com/marcoVermeulen/heroku-buildpack-vertx-jdk7.git

A new Heroku instance needs to be backed by a MongoDB instance (currently hosted at [MongoHQ](https://www.mongohq.com)), and the database can be configured by setting the following environment variables on Heroku:

    GVM_DB_ADDRESS="mongo-persistor"
    GVM_DB_HOST="xxx.mongohq.com"
    GVM_DB_PORT="1234"
    GVM_DB_NAME="gvm"
    GVM_DB_PASSWORD="mypassword"
    GVM_DB_USERNAME="myusername"

This is performed by issuing the following command using the heroku toolbelt:

    heroku config:set --app myapp \
        GVM_DB_ADDRESS="mongo-persistor" \
        GVM_DB_HOST="xxx.mongohq.com" \
        GVM_DB_PORT="1234" \
        GVM_DB_NAME="gvm" \
        GVM_DB_USERNAME="myusername" \
        GVM_DB_PASSWORD="mypassword"
