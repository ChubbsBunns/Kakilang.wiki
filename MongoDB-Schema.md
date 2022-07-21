<img src=https://user-images.githubusercontent.com/55905659/174251854-e4016448-dfd5-4e89-ad86-23c74a081faf.png width=500px />

MongoDB is the NoSQL document database that is used in our project.  
As MongoDB is a document database, schemas are required to define the parameters of the data stored.  
All Schemas will include updatedAt and createdAt along with unique object _id.   
Currently, the following Schemas are used to store data (more will be added accordingly):
- User
- Session
- Events
- Convo
- Message

## User Schema
- Contains one subdocument, `Profile`  
- References the `Session schema` (for subdocument expiry).
- Referenced by the `Convo, Events, and Message schema`.  

<details>

<summary> Parameters </summary>

| param | description |
| ----- | ----------- |
| ```email``` | Login Email ```required``` |
| ```password``` | Login Password ```required``` |
| ```sessionID``` | Login Session ObjectID |
| ```name```  | User's Name ```required``` |
| ```profileIMG``` | User's Profile Image |
| ```Profile``` | Subdocument containing User's profile for display|
</details>

<details>
<summary> <code>Profile</code> Subdocument </summary>

| param | description |
| ----- | ----------- |
| ```year.value``` | User's year |
| ```year.display``` | User's choice to display their year |
| ```major.value``` | User's major |
| ```major.display``` | User's choice to display their major |
| ```house.value``` | User's house |
| ```house.display``` | User's choice to display their house |
| ```floor.value``` | User's floor |
| ```floor.display``` | User's choice to display their floor |
| ```cca.value``` | User's CCAs |
| ```cca.display``` | User's choice to display their CCAs |
| ```bio``` | User's bio |
| ```interest``` | User's interests |
</details>

<details>
<summary> <code>Document.info()</code> Method </summary>

| param | description |
| ----- | ----------- |
| ```name```  | User's Name ```required``` |
| ```img``` | User's Profile Image |
| ```Profile``` | Subdocument containing User's profile that were allowed for display|
</details>

## Session Schema
- Referenced by the `User schema` for authentication purposes.  
- All session documents expire two hours from their creation date.  
<details>
<summary> Parameters </summary>

| params | Description |
| ------ | ----------- |
|  JWT   | The session's valid Json Web Token ```required``` |
</details>

## Events Schema
- References `User schema` (one to many model)
- Referenced by `Convo schema`
<details>
<summary> Parameters </summary>

| param | Description |
| ----- | ----------- |
| ```name```  | Event's Name ```required``` |
| ```ownerID``` | Event Creator's userID ```required``` |
| ```eventDate``` | Event's start date ```required``` |
| ```description``` | Event's description |
| ```eventIMG``` | Event's banner image |
| ```registeredIDs``` | Users' ID that have registered for the event |
</details>
<details>
<summary> <code>Document.info()</code> Method </summary>

| param | Description |
| ----- | ----------- |
| ```name```  | Event's Name ```required``` |
| ```ownerID``` | Event Creator's userID ```required``` |
| ```eventDate``` | Event's start date ```required``` |
| ```description``` | Event's description |
| ```img``` | Event's banner image |
| ```registeredIDs``` | Users' ID that have registered for the event |
</details>

## Convo Schema
- References `Events, and User schema` (one to many model)
- Referenced by `Message schema`

<details> 
<summary> Parameters </summary>

| param | Description |
| ----- | ----------- |
| ```EventChat```  | The eventID to reference the conversation to |
| ```participants``` | The two userID to reference the direct conversation to |
</details>

## Message Schema
- References `Convo schema` (one to squillions model)
- References `User schema` (one to squillions model)

<details> 
<summary> Parameters </summary>

| param | Description |
| ----- | ----------- |
| ```convoID```  | The convoID to reference the message to |
| ```senderID``` | The userID that represents the User that sent the message |
| ```message```  | The message to display |
</details>
