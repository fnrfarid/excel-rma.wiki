**How to start RMA Server**

Let's get an understanding of the project and how things are structured.

Let's begin with cloning the project and open this in a text editor.

`git clone https://github.com/fnrfarid/excel-rma`

![image](https://user-images.githubusercontent.com/31440952/157432523-9661c0f5-fecb-4ae1-b919-0611b91ab4d4.png)

**What is this?**

**RMA-Server**

Excel-RMA is a project meant for warranty management and extending features of ERPNext

* Here we would work with the backend part.
* Lies in packages/rma-server
* A Rest-API server built with NestJS.
* Uses MongoDB as its database.

**What do we need?**

For rma-server to start we would need 2 things.

* Get a MongoDB container running.
* Create 2 users on mongo
* a user for rma-server to maintain a Database.
* a user for shared token-cache, so services can have a common cache.

**Where to begin?**

Start with creating a .env file on the root of the project. i.e. inside `excel-rma/.env`

Copy `env-example` as `.env`. Using this we will provide an environment to create our MongoDB container.

`cp env-example .env`

Use this command to compose/start a container.

`docker-compose -p excel-rma -f docker/backing-services/docker-compose-mongo.yml up -d`

You should see something like following :
```
Creating network "excel-rma_default" with the default driver
Creating volume "excel-rma_mongo-vol" with default driver
Creating excel-rma_fix-mongodb-permissions_1 ... done
Creating excel-rma_mongo_1                   ... done
```

To check if MongoDB is running use

`docker ps`

let's test and login as root (environment that we gave in our last .env). this should log you into mongoDB.

`mongo -u root --authenticationDatabase admin -p admin`

run `show dbs`; and you must see something like this :

```
> show dbs
admin   0.000GB
config  0.000GB
local   0.000GB
```

**Something went wrong?**

Note. if you see errors flagging possible reason could be. invalid or miss placed .env file and where your running docker-compose command from try to debug.

worst case try to reset docker and try again. to clean up your docker.

```
docker stop $(docker ps -a -q)
docker system prune -f && docker volume prune -f
```

**Now let's go to rma-server and try to run it.**

1st we have to create a new .env file for our app so it could connect to mongoDB.

Copy `env-example` to `.env` file inside packages/rma-server/.env

```
cd packages/rma-server
cp env-example .env
```

Next, let's run our server.
```
npm i
npm run start:debug
```

Note:

If you see something like this

![image](https://user-images.githubusercontent.com/31440952/157432863-4f046f3a-20e7-4ecf-8739-8847a80a0352.png)

Possible reasons could be invalid mongo user or .env. you can create a mongo user by: change that constants with your environment accordingly.

```
mongo rma-server \
        --host localhost \
        --port 27017 \
        -u $MONGODB_PRIMARY_ROOT_USER \
        -p $MONGODB_ROOT_PASSWORD \
        --authenticationDatabase admin \
        --eval "db.createUser({user: 'rma-server', pwd: '$MONGODB_PASSWORD', roles:[{role:'dbOwner', db: 'rma-server'}], passwordDigestor: 'server'});"

mongo cache-db \
        --host localhost \
        --port 27017 \
        -u $MONGODB_PRIMARY_ROOT_USER \
        -p $MONGODB_ROOT_PASSWORD \
        --authenticationDatabase admin \
        --eval "db.createUser({user: 'cache-db', pwd: '$MONGODB_PASSWORD', roles:[{role:'dbOwner', db: 'cache-db'}], passwordDigestor: 'server'});"
```


You should see something like this, we are good to go, it's done.

![image](https://user-images.githubusercontent.com/31440952/157432886-7417f9bf-9722-4adc-b4d1-d674300515b2.png)

**What about frontend(s)?**

This app has 2 frontends

* packages/rma-frontend
* packages/rma-warranty

**How to start rma-frontend?**

```
cd packages/rma-frontend
npm i
npm run start
```

**How to start rma-warranty?**
```
cd packages/rma-warranty
npm i
npm run start
```

# Follow Setup Server Settings, to setup RMA-Server

**Setup RMA Server**

Make sure the server and frontend under development is running

You will need access to an ERPNext instance for this, you can setup one locally 

* `rma-server` runs on port 8800.
* `rma-frontend` runs on port 4700.
* `rma-warranty` runs on port 4800.

**Setup Server**

Request URL:

`POST http://rma.localhost:4700/api/setup`

Request Body:
```
{
  "appURL" : "http://rma.localhost:4700",
  "warrantyAppURL" : "http://warranty.localhost:4800",
  "frontendClientId" : "e1c60f6992",
  "backendClientId" : "d4f775e6f4",
  "serviceAccountUser" : "service@castlecraft.in",
  "serviceAccountSecret" : "<ask-team-member>",
  "authServerURL" : "https://v12default.mntechnique.com",
  "serviceAccountApiKey" : "<ask-team-member>",
  "serviceAccountApiSecret" : "<ask-team-member>"
}
```

After this setup, you can login on `http://rma.localhost:4700` should work via the site that its setup against. e.g. https://erpnext.localhost

For setting up other defaults you can go to `Menu > Settings > Server` and setup necessary things. `Warehouse` and `Debtor Account` needs `Default Company` to be set first.

Setup everything except for `Warehouse `and `Debtor Account` and logout. After logging in again, Warehouse and Debtor Account will show a dropdown list. Select warehouse and account and update settings.

If you have any error on login/redirect please check your client and API credentials and try to setup again.

To reset settings, Follow these steps.

**Go to MongoDB**
```
mongo -u root --authenticationDatabase admin -p admin
Select your database and drop server_settings collection.
> show database;

admin                0.000GB
cache-db             0.000GB
config               0.000GB
local                0.000GB
rma-server           0.097GB

> use rma-server;
> db.server_settings.drop();
or to drop databases

> use rma-server;
> db.dropDatabase();
> use cache-db;
> db.dropDatabase();

```
You can now re-setup from beginning.

**Setup Webhooks**

`POST http://rma.localhost:4700/api/settings/v1/setup_webhooks`
Headers:
```
{
  "Authorization": "Bearer <system manager token>"
}
```
This will create Webhooks in ERPNext synchronously. If it fails, delete the created webhooks from ERPNext and make this request again.

For local development of webhooks you can setup local tunnel with localtunnel or ngrok.

OR setup ERPNext locally and set host in webhook url as http://172.17.0.1:8800, requires good performance development laptop/computer.