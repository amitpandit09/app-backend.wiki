### Setup for implementing NODE JS backend Rest full APIs.

1. Make sure you have "npm" installed in your local system in order to install dependencies for the node js code.
   Please refer [npm](https://www.npmjs.com/get-npm) to install the same. Configure the environment variables and below 
   should be the expected output for this step.

   C:\Spring2019\freshSampleApp\backend>npm --version
   6.7.0
   
   Note: backend is the folder where you have all your files after cloning.

2. Execute command: 
   >> npm install

3. Make sure to change the below line of code based on your setup for Mongo DB in server.js

// Change the below URL as per your database end point. In this case, it is mongo db deployed on AWS EC2 instance.
mongoose.connect('mongodb://ec2-user@<ip-address-of-server>:27017/students');

4. Execute command:
    >> npm start

You have the expected output saying that you have connected to mongo DB successfully. Once connected, you could try out below APIs from the postman
