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

Generally, the server and the modules interact in this way (as of 17/06/2022):
![Server Interactions](https://user-images.githubusercontent.com/55905659/174273680-7b7ce02a-3828-4947-ac6e-8c20c68d7bf3.png)

# Server API

---

## Users
  
### Create a user account  
`POST /users` 

<details>
  <summary>Parameters in Request Body</summary>
  
  |  param   | Description |
  | -------  | ----------- |
  |  ```email```   | The new account's email  ```required``` |
  | ```password``` | The new account's password ```required``` |
  |   ```name```   | The new account's name ```required``` |
  |  ```myImage``` | The new account's profile image |
  |  ```major```   | The new account's major |
  |  ```house```   | The new account's house |
  |  ```floor```   | The new account's floor |
  |  ```cca``` | The new account's cca |
</details>

<details>
<summary>Response</summary>

```
201 Created  
message: "Success"
isSuccessful: true
```
</details>
  

### Get all public users
`GET /users`

<details>
  <summary>Authorization</summary>
  
  |  param   | Description |
  | -------  | ----------- |
  |  ```x-access-token```   | A registered user's valid Json Web Token |
</details>

<details>
<summary>Response</summary>

```
200 OK
{
  users: [ infoUser1, infoUser2, ... ]
}
```
</details>
  
### Get specific user
`GET /users/:id`

<details>
  <summary>Authorization</summary>
  
  |  param   | Description |
  | -------  | ----------- |
  |  ```x-access-token```   | A registered user's valid Json Web Token |
</details>
<details>
  <summary>Path Parameters</summary>
  
  |  param   | Description |
  | -------  | ----------- |
  |  ```id```   | The specific user's ID |
</details>

<details>
<summary>Response</summary>

```
200 OK
{
  user: {
    _id: "1232ad5r251sda",
    name: "Specific User",
    img: "profilepic.png",
    // only public information is given
    profile: { 
      major: 
      house:
      floor:
      cca:
      year:
      bio:
      interest:
    }
  }
}
```
</details>

---

## Events

### Create an event
`POST /events`

<details>
  <summary>Authorization</summary>
  
  |  param   | Description |
  | -------  | ----------- |
  |  ```x-access-token```   | The event creator's valid Json Web Token |
</details>
<details>
  <summary>Parameters in Body</summary>
  
  |  param   | Description |
  | -------  | ----------- |
  |  ```name```   | The new event's name  ```required``` |
  | ```eventDate``` | The new event's date ```required``` |
  |   ```ownerID```   | The event creator's userID ```required``` |
  |  ```eventImage``` | The new event's banner image |
  |  ```description```   | The new event's description |
</details>

<details>
<summary>Response</summary>

```201 Created```
</details>
