# Comp354 Server

## Setting Up Your Environment
Clone the repository. Go to the Comp354 Google Drive folder and download the `.env` file from the `Server Config Files` directory. Save the `.env` file to the root of the folder where you cloned the project. It should be ignored by git. Please never commit this file for security purposes.

## Scripts
**npm start** - Run the server on http://localhost:3040

**npm test** - Run all the unit tests

## Database Conventions
Use the credentials in the `.env` file to access the database to add tables or try out scripts.
For consistency, please follow the following convention so that the ORM works correctly and we are all on the same page:
### Required Columns:
* `id` (int) - Always use an integer primary key with name `id`
* `created` (timestamp) - Always use a timestamp with name `created` and default value `now()`

## REST Conventions
Use resource names and `/` to refer to hierarchical relationships. Each API endpoint should just be the name of the resource being accessed or manipulated, and depending on the HTTP method, the API should respond as we desire. 

For example:
```
HTTP GET http://api.example.com/users  //Get all users

HTTP POST http://api.example.com/users //Create new user (data passed in as post variables)

HTTP GET http://api.example.com/users/{id}  //Get user with the given ID

HTTP PUT http://api.example.com/users/{id}  //Update user for given ID

HTTP DELETE http://api.example.com/users/{id}  //Delete user for given ID
```

For more details, check out the best practices here: [https://restfulapi.net/resource-naming/](https://restfulapi.net/resource-naming/)