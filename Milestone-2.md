Other Milestone 1 requirements  
- [Milestone 2 Poster](https://github.com/ChubbsBunns/Kakilang/wiki/Milestone-2#milestone-2-poster)  
- [Milestone 2 Video](https://github.com/ChubbsBunns/Kakilang/wiki/Milestone-2#milestone-2-video)  
- [Project Log](https://github.com/ChubbsBunns/Kakilang/wiki/Project-Log)  

# **README**

## Project Recap

### Team Name:
Ropasalis

### Proposed Level of Achievement:
Project Gemini

### Aim
_Our aims remain largely the same as Milestone 1._   
We hope to be able to make a social platform that allows _NUS_ people within the same community to connect with one another more easily, allowing more people to know more people within their own community.

_Our motivations and user stories remain the same as [Milestone 1](https://github.com/ChubbsBunns/Kakilang/wiki/Milestone-1)_  
  
### Milestone 1 feedback
We received much feedback that the Events features was more core to the product than social media integrations and hence, pushed forward the implementation of Events.  
It was also noted that there were better ways to manage the project and document it, through the Github Wiki and Github Issues/Projects and we have adopted this advice.

## **Features Implemented**
These are the current updates on what features we have implemented, a brief description of what we used, 
and a brief discussion on what we might aim to improve.

- **Login/Registration**  
The login and registration page have been implemented. Logging in requires the user's email and password while registration requires the name of the user, some characteristics that they are willing to share, and a profile picture of their choice. Password are currently hashed through bcrpyt which, while old, is still secure and protects the user's password. We will be looking at better password protections like Argon2 if necessary. 

- **Kakilang! Chat-App**  
The chat app is fully functional. Users can message others users easily and near-instantly receive other users' messages without needing to refresh their page. Messages are correctly filtered and displayed (so you won't receive unrelated message details) and they are received and displayed through WebSockets (Socket.IO Reactjs equivalent).

- **User Discovery**  
All users are currently visible from the main page and can be filtered using the navigation sidebars. The users are shown with their names and their profile pictures. The users visible are directly taken from the MongoDB database and updated as new users register. In the future, we will allow better privacy control for users to decide if they would like to be visible to everyone, their own majors/house/floor/year, etc.

- **Profile & Event Pages**  
Profile pages have been minimally implemented that display the individual's profile picture, name, major, house, and floor. These are information that is directly taken from registration and from the MongoDB database. There is currently only One Event page implemented (the Chess impromptu Event) which displays an image banner, name, and some information. There are currently only minimally implemented through ReactJS and will be expanded upon in further iterations.

---

## **Features to be Implementent**

- **Rich text & Media Chat-App**  
The current Chat-App lacks media/file attachment support when sending messages.

- **Customisable Profile & Event Pages**

- **Impromptu Events (Games/API/Links to social games)**

### Proposed Timeline

## UI/UX
_See our [User Guide](https://github.com/ChubbsBunns/Kakilang/wiki/User-Guide) and test it out for yourself at [Kakilang!](/404)_
> Brief explanations of our design choices
> Self-evaluations & Friends testing on working prototype & interviewed on mockups

## Testing
As we are new to web development, we struggled to understand and develop tests for web servers and web pages.  
We have attempted to do some Unit Testing for the registration and login requests to the server.  
We would be grateful if you can suggest some methods/templates to which web development can be easily tested.  

## Tech Stack

### MERN Stack
Our team continues to use the **MERN** stack to develop our Kakilang! web-app.  
We find that the popularity of the **MERN** stack grants us greater access to many different tutorials (including Mission Controls) for many different features that we have and would like to implement. Its popularity also meant that there were many add-on modules that can be installed for greater functionality. As students new to web development, we have since learned that other databases (like Firebase and PostgreSQL) are available and perhaps better suited for social sites. However, the greater documentation and modularity within the stack - with Mongoose and GraphQL - have made it easier for us to learn MongoDB and code with it. Overall, we are happy to have used the **MERN** stack and to have learned so much about web development from it.  
  
### ReactJS
Our front-end uses ReactJS to render dynamic web pages. We find ReactJS easy to use and its component-based system helpful in creating reusable code.  
The picture below details how we used ReactJS components to create dynamic websites.
![Picture of ReactJS pages](@todo)  
  
### NodeJS & ExpressJS
Our back-end uses NodeJS, ExpressJS, and some other modules installed within the NodeJS environment to create a highly functional server. 
Generally, NodeJS, ExpressJS, and the modules interact in this way (as of 17/06/2022):  
<img src="https://user-images.githubusercontent.com/55905659/174273680-7b7ce02a-3828-4947-ac6e-8c20c68d7bf3.png" alt="Server Interactions">
  
### MongoDB
MongoDB is used as our database to store user information and other details. (See [MongoDB Schemas](https://github.com/ChubbsBunns/Kakilang/wiki/MongoDB-Schema) for more details)  

## Software Engineering Practices
As year 1 students, we are new to Software Engineering (SWE) and its concepts, and find it difficult to understand what it means to practice Software Engineering perfectly. From the Mission Control on SWE, we believe that practicing good SWE is not only to writing code deliberately and with great thought but also communicating these deliberate and thorough thoughts. Hence, we have written this Kakilang! Project Wiki to document our thoughts and communicate them as much as possible. We seek your advice on how better to improve our Software Engineering to become better coders/programmers in general. For more details on how we manage our Project and our documentation in general, you can view the [Kakilang! Wiki](https://github.com/ChubbsBunns/Kakilang/wiki).

## Milestone 2 Poster
![Image of Milestone 2 Poster](/404)  

## Milestone 2 Video
[![Image of the Milestone 2 Video](/404)](/404)
