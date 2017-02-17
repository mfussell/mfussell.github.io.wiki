# Front End Masters: Zero to Production Node.js on Amazon Web Services

This course uses TODO MVC app but storing in database using express api layer

**Grunt** task runner. can be used with webpack.
config settings in Gruntfile.js in root of project
Make NPM tasks available to grunt using:
  grunt.loadNpmTasks('grunt-sass');
  grunt.loadNpmTasks('grunt-browserify');
  etc...

Custom tasks (non-npm) can be run using:
grunt.loadTasks('bin/tasks');

###Using databases with Node
**Sequelize **
- Best ORM for node

**POSTgreSQL **
- Performant and feature-rich
- Works with Amazon RDS

**NoSQL** 
- better support. Mongoose provides ODM (object document mapper) for MongoDB

**Sequelize**
config in .sequelizerc in root of project
other db settings go in db/database.js

migrations file has 2 functions - 
up() - sql interface for adding tables, columns, etc
down() - for rolling back migrations

db authentications occurs in src/server/models/db.js
config/index.js - sets default values for Sequelize

Use PostMan app in chrome to test api endpoints and pass parameters

to create a new db migration, run:
sequelize migration:create
add human readable name after timestamp portion of filename

to run migration:
sequelize db:migrate

### Amazon Elastic Beanstalk
Elastic beanstalk is:
more configuarble than most PaaS (Platforms as a service)
Easy to interact with other Amazon products

install EB CLI 
from within project directory run:
eb init and then
eb create which will deploy the app to Elastic Beanstalk
eb deploy
eb logs - displays last 100 lines from application log

through AWS console, you can view which version of the application is currently deployed and roll back to previous versions if necessary

Elastic Beanstalk alternatives
**Heroku **
- Fully managed
- Minimal devOps
- Expensive at scale

**Digital Ocean/EC2**
- Must write own deploy/orchestration software
- More DevOps
- Most cost effecient

EB falls between the 2, offering tools to manage instances but is cumbersome to configure

### Preprocessors
**Browserfy for JS**
- Transforms JS to ES5 using Babel
- Provides CommonJS modules for the browser
- Managed in package.json


**SASS for CSS**
- Better modularization with mix-ins and includes
- Variables allow reusable CSS declerations

### Socket IO
- standard way to add real-time functionality to a node app
- provides client side library that communicates over to websocket to server
- socket.io creates a client accessible file at /socket.io/socket.io.js

### Load testing with Locust
- python based
- simulate different types of load

If testing on a mac, it creates a file for each simulated session so the limit needs to be increased using: ulimit -n 1000

### ROLLBAR forProduction monitoring
- 3rd party service for tacking exceptions
- built-in integration for Express
- Integrates with services like PagerDuty

### Universal Analytics in Node
- universal-analytics npm package - https://www.npmjs.com/package/universal-analytics
- support for page view
- support for custom events
- for SPA, routes must be manually added to track pageviews















