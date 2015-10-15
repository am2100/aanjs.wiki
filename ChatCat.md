* [Create project directories](https://github.com/am2100/aanjs/wiki/ChatCat#create-project-directories)
* [Create package.json](https://github.com/am2100/aanjs/wiki/ChatCat#create-packagejson)
* [Install express.js](https://github.com/am2100/aanjs/wiki/ChatCat#install-expressjs)
* [Create app.js in root directory](https://github.com/am2100/aanjs/wiki/ChatCat#create-appjs-in-root-directory)
* [Start app in console](https://github.com/am2100/aanjs/wiki/ChatCat#start-app-in-console)
* [Set views directory](https://github.com/am2100/aanjs/wiki/ChatCat#set-views-directory)
* [Install hogan-express](https://github.com/am2100/aanjs/wiki/ChatCat#install-hogan-express)
* [Set templating engine to use html](https://github.com/am2100/aanjs/wiki/ChatCat#set-templating-engine-to-use-html)
* [Set static assets directory](https://github.com/am2100/aanjs/wiki/ChatCat#set-static-assets-directory)
* [Use rendering engine to serve up html](https://github.com/am2100/aanjs/wiki/ChatCat#use-rendering-engine-to-serve-up-html)
* [Set a page title programmatically](https://github.com/am2100/aanjs/wiki/ChatCat#set-a-page-title-programmatically)
* [Create a routes module](https://github.com/am2100/aanjs/wiki/ChatCat#create-a-routes-module)
* [Set up MongoLab db](https://github.com/am2100/aanjs/wiki/ChatCat#set-up-mongolab-db)
* [Session management](https://github.com/am2100/aanjs/wiki/ChatCat#session-management)
* [Install the session module](https://github.com/am2100/aanjs/wiki/ChatCat#install-the-session-module)
* [Setting and retrieving session variables](https://github.com/am2100/aanjs/wiki/ChatCat#setting-and-retrieving-session-variables)
* [Create environment specific configurations](https://github.com/am2100/aanjs/wiki/ChatCat#create-environment-specific-configurations)
* [Loading environment settings](https://github.com/am2100/aanjs/wiki/ChatCat#loading-environment-settings)
* [Specifying your environment at the command line](https://github.com/am2100/aanjs/wiki/ChatCat#specifying-your-environment-at-the-command-line)
* [Handling sessions in production](https://github.com/am2100/aanjs/wiki/ChatCat#handling-sessions-in-production)
* [Storing production environment session values in a MongoLab database](https://github.com/am2100/aanjs/wiki/ChatCat#storing-production-environment-session-values-in-a-mongolab-database)
* [Failed to load C-bson extension using pure js version](https://github.com/am2100/aanjs/wiki/ChatCat#failed-to-load-c-bson-extension-using-pure-js-version)
* [Install node gyp](https://github.com/am2100/aanjs/wiki/ChatCat#install-node-gyp)
* [resave](https://github.com/am2100/aanjs/wiki/ChatCat#resave)
* [saveUninitialized](https://github.com/am2100/aanjs/wiki/ChatCat#saveuninitialized)
* [Modeling application data](https://github.com/am2100/aanjs/wiki/ChatCat#modeling-application-data)
* [Avoiding multiple connections to your mongo db](https://github.com/am2100/aanjs/wiki/ChatCat#avoiding-multiple-connections-to-your-mongo-db)

---
## Create project directories
```
app
|- public
|   |- css
|   `- images
`- views
```

## Create package.json
```bash
npm init
```

## Install express.js
```bash
npm install express@4.2.0 --save
```
Use the `--save` switch to add express 4.2.0 to the dependencies section of the `package.json` file.

## Create app.js in root directory
```js
var express = require('express'),
app = express();

app.route('/').get(function(req,res, next){
  res.send('<h1>Hello World!</h1>');
})

app.listen(3000, function(){
   console.log('ChatCat working on Port 3000');
})
```

## Start app in console
Check your basic server is working.
```bash
node app.js
```

## Set views directory
```js
var path = require('path');

app.set('views', path.join(__dirname, 'views'));
```

## Install hogan-express
```bash
npm install hogan-express@0.5.2 --save
```

## Set templating engine to use html
```js
app.engine('html', require('hogan-express'));
app.set('view engine', 'html');
```
This tells the templating engine inside express to use `html` files, and to give responsibility for rendering them to the `hogan-express` module.

## Set static assets directory
```js
app.use(express.static(path.join(__dirname, 'public')));
```

## Use rendering engine to serve up html
```js
app.route('/').get(function(req,res, next){
  // res.send('<h1>Hello World!</h1>');
  res.render('index', {})
})
```

## Set a page title programmatically
```html
  <title>{{title}}</title>
```
```js
res.render('index', {title: 'Welcome to Chatcat'});
```

## Create a Routes module
Create module directory and `routes.js` file.
```
app
 `- routes
     ` routes.js
```
Create routes module, passing in references to `express` and `app`.<br />
Use the express Router to manage all your routes. <br />
Finally tell your app to use your new `router` for the default path.

```js
module.exports = function(express, app){
  var router = express.Router();

  router.get('/', function(req, res, next){
    res.render('index', {title: 'Welcome to ChatCat'});
  })

  router.get('/chatrooms', function(req, res, next){
    res.render('chatrooms', {title: 'Chatrooms'});
  })

  app.use('/', router);
}
```
Replace the routes in your `app.js` file with a call to the new routes module.
```js
require('./routes/routes.js')(express, app);
```
## Set up MongoLab db
**N.b.** Do not use `@` symbols in your database password.

**MongoLab username:** am2100<br />
**MongoLab password:** m1k3lIM@

**db name:** chatcat<br />
**db username:** chatcatuser<br />
**db password:** charl13CHARLIE

To connect using the shell:
```
mongo ds051553.mongolab.com:51553/chatcat -u chatcatuser -p charl13CHARLIE
```
To connect using a driver via the standard URI:
```
mongodb://chatcatuser:charl13CHARLIE@ds051553.mongolab.com:51553/chatcat
```

<a href="#">Top</a>

## Session Management
Add the cookieParser module to `app.js`.
```js
var cookieParser = require('cookie-parser');
```
Set the app to use the cookieParser.
```js
app.use(cookieParser());
```
Install the `cookie-parser` module.
```bash
npm install cookie-parser@1.1.0 --save
```
**N.b.** In versions earlier than express 4.0, the cookie parser module was part of the express package, so if using earlier versions, you don't need to explicitly install the cookie-parser module.

<a href="#">Top</a>

## Install the session module
Install the `express-session` module.
```bash
npm install express-session@1.2.0 --save
```
Require the module in `app.js`.
```js
var session = require('express-session');
```
Enable the session.
```js
app.use(session({
  secret: 'catscanfly',
  resave: false,
  saveUninitialized: false
}));
```

## Setting and retrieving session variables
Set and retrieve session variables in your routes module.
```js
routes.get('/setcolor', function(req, res, next){
  req.session.favColor = 'Red';
  res.send('Setting favColor');
})

routes.get('/getcolor', function(req, res, next){
  res.send('favColor: ' + (req.session.favColor === undefined?'Not found':req.session.favColor));
})
```

## Create Environment specific configurations
Add an `env` variable to `app.js`.
```js
var env = process.env.NODE_ENV || 'development';
```
You can log the current mode to the console when you start the server by adding the following code to the `app.listen` callback function:
```js
console.log('Mode: ' + env);
```

## Loading environment settings
In your `app.js` file:
```js
if(env === 'development'){
  // use development specific settings
}else{
  // use production specific settings
}
```

## Specifying your environment at the command line
You can set environment for the length of the shell session.
```bash
export NODE_ENV=production
node app.js
```
Alternatively you can use the `env` command to supply the environment variable to the command without setting it for the rest of the shell session
```bash
env NODE_ENV=production node app.js
```

## Handling sessions in production
When you set `NODE_ENV=production`, you will get the following warning:
```bash
Warning: connect.session() MemoryStore is not
designed for a production environment, as it will leak
memory, and will not scale past a single process.
```
The way session data is stored using a combination of cookies and sessions is fine for development on a local machine, but for a production environment we need to store cookie and session data in a MongoDB database.

## Storing production environment session values in a MongoLab database

Create a config module directory, a `config.js` file, and two config settings files.
```bash
app
 `- config
     |- config.js
     |- development.json
     `- production.json
```

Store your session salt and mongoDB URL in your settings files.<br />
**N.b.** Only use alphanumeric characters in your salt!
```js
{
  "dbURL":"mongodb://chatcatuser:ch@rl13CHARLIE@ds051553.mongolab.com:51553/chatcat",
  "sessionSecret":"jfdioNVOIVOG12857459HIdhvlkdi"
}
```

The config file will require the correct `.json` file based on how the `NODE_ENV` variable is set
```js
module.exports = require('./' + process.env.NODE_ENV + '.json');
```

Import your config file into `app.js`
```js
var config = require('./config/config.js');
```

In `development` mode, use the session salt set in the `development.json` file
```js
if(env === 'development'){
  // development specific settings
  app.use(session({
    secret: config.sessionSecret,
    resave: false,
    saveUninitialized: false
  }));
} else {
  // production specific settings
  ...
}
```

Require the module in `app.js`
```js
var ConnectMongo = require('connect-mongo')(session);
```

The connect-mongo module requires a reference to the session module, and returns a function.

Now update the production session code in `app.js`. The `stringify` setting ensures all data is sent to the MongoDB as a string.

```js
if(env === 'development'){
  // development specific settings
  app.use(session({
    secret: config.sessionSecret,
    resave: false,
    saveUninitialized: false
  }));
} else {
  // production specific settings
  app.use(session({
    secret: config.sessionSecret,
    resave: false,
    saveUninitialized: false,
    store: new ConnectMongo({
      url: config.dbURL,
      stringify: true
    })
  }))
}
```

The final piece of the puzzle required to store production session data in our MongoDB is the addition of the `connect-mongo` module. 
```bash
npm install connect-mongo@0.8.2 --save
```
## Failed to load c++ bson extension, using pure JS version
However, the module may fail to install correctly:
```bash
npm WARN package.json chatcat@0.0.1 No repository field.
npm WARN package.json chatcat@0.0.1 No README data
|
> kerberos@0.0.3 install /home/jim/Documents/aanjs/chatcat/node_modules/connect-mongo/node_modules/mongodb/node_modules/kerberos
> (node-gyp rebuild 2> builderror.log) || (exit 0)

make: Entering directory '/home/jim/Documents/aanjs/chatcat/node_modules/connect-mongo/node_modules/mongodb/node_modules/kerberos/build'
  SOLINK_MODULE(target) Release/obj.target/kerberos.node
  COPY Release/kerberos.node
make: Leaving directory '/home/jim/Documents/aanjs/chatcat/node_modules/connect-mongo/node_modules/mongodb/node_modules/kerberos/build'

> bson@0.2.5 install /home/jim/Documents/aanjs/chatcat/node_modules/connect-mongo/node_modules/mongodb/node_modules/bson
> (node-gyp rebuild 2> builderror.log) || (exit 0)

make: Entering directory '/home/jim/Documents/aanjs/chatcat/node_modules/connect-mongo/node_modules/mongodb/node_modules/bson/build'
  CXX(target) Release/obj.target/bson/ext/bson.o
bson.target.mk:83: recipe for target 'Release/obj.target/bson/ext/bson.o' failed
make: Leaving directory '/home/jim/Documents/aanjs/chatcat/node_modules/connect-mongo/node_modules/mongodb/node_modules/bson/build'
connect-mongo@0.4.1 node_modules/connect-mongo
└── mongodb@1.3.23 (kerberos@0.0.3, bson@0.2.5)
```

This is because of an older module within connect-mongo called `bson` which refuses to compile properly.

When you run your app in production, the command line will report:
```bash
Failed to load c++ bson extension, using pure JS version
Warning: connect.session() MemoryStore is not
designed for a production environment, as it will leak
memory, and will not scale past a single process.
ChatCat working on Port 3000
Mode: production
```
### Install `node-gyp`
This fix worked for me.
```bash
sudo npm install -g node-gyp &&
rm -r node_modules/* &&
npm install
```
After installation however, `express-session` started to issue deprecation warnings and I had to update my session object to include `resave` and `saveUninitialized` properties:
```js
session({
  secret: config.sessionSecret,
  resave: false,
  saveUninitialized: false,
  store: new ConnectMongo({
    url: config.dbURL,
    stringify: true
  })
})
```
### resave

Forces the session to be saved back to the session store, even if the session was never modified during the request. Depending on your store this may be necessary, but it can also create race conditions where a client makes two parallel requests to your server and changes made to the session in one request may get overwritten when the other request ends, even if it made no changes (this behavior also depends on what store you're using).

The default value is `true`, but using the default has been deprecated, as the default will change in the future. Please research into this setting and choose what is appropriate to your use-case. Typically, you'll want `false`.

How do I know if this is necessary for my store? The best way to know is to check with your store if it implements the touch method. If it does, then you can safely set `resave: false`. If it does not implement the touch method and your store sets an expiration date on stored sessions, then you likely need `resave: true`.

### saveUninitialized

Forces a session that is "uninitialized" to be saved to the store. A session is uninitialized when it is new but not modified. Choosing `false` is useful for implementing login sessions, reducing server storage usage, or complying with laws that require permission before setting a cookie. Choosing `false` will also help with race conditions where a client makes multiple parallel requests without a session.

The default value is `true`, but using the default has been deprecated, as the default will change in the future. Please research into this setting and choose what is appropriate to your use-case.

Note if you are using Session in conjunction with PassportJS, Passport will add an empty Passport object to the session for use after a user is authenticated, which will be treated as a modification to the session, causing it to be saved.

<a href="#">Top</a>

## Modeling application data
Install `mongoose.js`
```bash
npm install mongoose@4.1.9 --save
```

When our app connects to Facebook for the log in, it needs to store the Facebook user profile in our MongoLab database. `Mongoose.js` allows us to interact with our MongoLab account.

Mongoose provides a straight-forward, schema-based solution to modeling your application data.

To use mongoose.js, call mongoose inside the app.
```js
var mongoose = require('mongoose').connect(config.dbURL)
```
We supply the `config.dbURL` for our MongoLab account to the mongoose `.connect` method so we can directly connect to our database.

### Working with mongoose
Define a schema. The schema defines the structure within which you want to store your data.
```js
var userSchema =  mongoose.Schema({
  username:String,
  password:String,
  fullname:String
})
```

Turn the schema into a model. We will use the model to interact with the database. The model represents the 'collection' that will appear in the MongoLab database.
```js
var Person = mongoose.model('users', userSchema);
```

Create a record. This is an instance of the mongoose model we just created.
```js
var John = new Person({
  username:'johndoe',
  password:'mypassword',
  fullname:'John Doe'
})
```

Save the data into the database
```js
John.save(function(err){
  console.log('Done!');
})
```

<a href="#">Top</a>

### Avoiding multiple connections to your mongo db
Up until now the we have used the `url: config.dbURL` property on the `ConnectMongo` object to open a database connection in order to store our session variables in our MongoLab database. However, the mongoose object opens its own connection to the database. To use the same connection to the database in our production environment when we need to store session information, we change the connection information in the `ConnectMongo` object to use the mongoose connection.

```js
store: new ConnectMongo({
  // url: config.dbURL,
  mongooseConnection: mongoose.connections[0],
  stringify: true
})
```

<a href="#">Top</a>