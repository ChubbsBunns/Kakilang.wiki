<img src=https://user-images.githubusercontent.com/55905659/174251854-e4016448-dfd5-4e89-ad86-23c74a081faf.png width=500px />

MongoDB is the NoSQL document database that is used in our project.  
As MongoDB is a document database, schemas are required to define the parameters of the data stored. 
All Schemas will include updatedAt and createdAt along with unique object _id. 
Currently, the following Schemas are used to store data (more will be added accordingly):
- User
- Message
- Image (TODO)
- Events (TODO)

## User Schema
1. email (Stores Email)  
    - Required Unique String
2. password (Stores Bcrypt hash)  
    - Required String  
3. name (Stores Username)  
    - Required String
4. major (Stores User major)
    - String
5. house (Stores User house)
    - String
6. floor (Stores User floor)
    - String
7. cca (Stores User CCAs)
    - Array

## Message 
1. toEmail (Stores the recipient's email)
    - Required String
2. fromEmail (Stores the sender's email)
    - Required String
3. message (Stores the message content)
    - Required String



