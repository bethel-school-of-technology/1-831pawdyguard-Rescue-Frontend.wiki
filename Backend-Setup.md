 npm init 
or
 npm init –yes

Install express framework, mongoose, cors, and body-parser

 npm install express –save (Express Framework)
 
 npm install cors

 npm install body-parser
o This is a node.js middleware for handling JSON, Raw, Text and URL encoded form data.
Server setup:

nodemon will help us to keep track of changes to our application by watching changed files and automatically restart the server.
 npm install --save-dev nodemon


As we switched to MongoDB we use mongoose as middleware:   
npm install --save mongoose

For the Signup and Login Validation process an additional mongoose package is used:   
npm install --save mongoose-unique-validator

=> used in backend/models/user.js for validation of unique login.
const uniqueValidator = require('mongoose-unique-validator');


For hashing passwords we use bcrypt:    
npm install --save bcrypt

Jason WebToken for Auth Functionality:   
npm install --jsonwebtoken

 // npm install mysql –save (for connecting to DB)
//npm install -g sequelize-cli
//npm install -g sequelize

