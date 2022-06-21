<img 
src=https://user-images.githubusercontent.com/60569243/174790428-353a87a6-3844-4ff9-8f43-82dea1767697.png height=300px 
alt="Image of NodeJS Black" />

NodeJS is used to create an asynchronous server environment that is able to handle multiple requests server-side.  
As NodeJS is an active and popular open-source project, it is free and works with multiple other modules.
This gives the server greater functionality and makes code more maintainable.
  
Currently, our project uses these modules to supplement NodeJS server functions:
- Axios (Internal Access Verification)
- Bcrypt (Server-side Password Hashing)
- CORS (Access-Control-Allow-Origin)
- ExpressJS (Manages Server Routes)
- http (Low Latency Connection)
- JsonWebToken (Server-side Token Verification)
- Mongoose (Connection to MongoDB)
- Multer (Image Storing for MongoDB)
- Socket.IO (Web Socket Implementation)

The following routes exists:
- /getUser (GET request to get basic user info)
- /login (POST request to login user)
- /message
    - /get (GET request to get messages)
    - /send (POST request to send message)
- /register
    - /add (POST request to register User)

Generally, the server and the modules interact in this way (as of 17/06/2022):
![Server Interactions](https://user-images.githubusercontent.com/55905659/174273680-7b7ce02a-3828-4947-ac6e-8c20c68d7bf3.png)

Specific methods of each route can be found in the in-line documentation for each route.js file






