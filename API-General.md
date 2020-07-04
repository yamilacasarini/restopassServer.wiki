
**Note:** Every request with body must implement the Content-Type header with value "application/json".

**Note 2:** Every request that need authentication (all except user creation and login) must implement the X-Auth-Token header, providing the user token to validate him. 

**Note 3:** In case none X-Auth-Token header is provide, userId header could be send with user's email. ONLY FOR TESTS.

#### How to integrate

To access the app we have the domain [restopass.herokuapp.com](https://restopass.herokuapp.com/restaurants/test)


#### How to run

Play RestoPassApp class in the project's root. That's it!

#### How to contribute

We use a new branch for each new functionality. PR it to master BEFORE deploying it to the cloud hosting. 

#### How to deploy

After merging all changes to the master branch, execute "git push heroku master" inside the project's folder. 

#### Architecture highlights to know

All data is store in a cloud-based MongoDB. To achieve this we use Mlab + Mongo Atlas. Before adding a new collection to the code you must create it in the remote DB, otherwise it will fail. You need permissions for making changes on Mongo Atlas repository.

The app is hosted in Heroku free cloud in Restopass Project. If the domain is not working, maybe the dyno went to sleep, give him a little time to wake up. You need permissions for making changes on Heroku repository.

For further information on how to contribute to the Mongo Atlas Project or Heroku Project contact me! (Yami).

#### Exceptions

All exceptions in this API response to the following model: 

```json
{
    "code": "INTEGER",
    "httpStatusCode": "INTEGER",
    "message": "STRING"
}
```

Example: 

```json
{
    "code": 40001,
    "httpStatusCode": 400,
    "message": "Invalid username or pass"
}
```





