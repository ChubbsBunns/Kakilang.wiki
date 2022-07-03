Other Milestone 2 requirements  
- [Milestone 2 Poster](https://github.com/ChubbsBunns/Kakilang/wiki/Milestone-2#milestone-2-poster)  
- [Milestone 2 Video](https://github.com/ChubbsBunns/Kakilang/wiki/Milestone-2#milestone-2-video)  
- [Project Log](https://github.com/ChubbsBunns/Kakilang/wiki/Project-Log)  
  
[[https://user-images.githubusercontent.com/55905659/172584277-7c8dca42-ca22-479c-bf0e-7a3b09e27dad.png| width=500px]]   
  
**Kakilang! Deployment and Technical Proof:** 
- [https://kakilang.vercel.app/](https://kakilang.vercel.app/)
- Test Accounts (will be deleted and revoked after 4 July):  
email & pass: `testingMan@email.com`  
email & pass: `newPerson@email.com`  
- Please use a one time (throwaway) password if you want to register your own account  

# **README**

## Project Recap

### Team Name:
Ropasalis

### Proposed Level of Achievement:
Project Gemini

### Aim
>_Our aims remain largely the same as [Milestone 1](https://github.com/ChubbsBunns/Kakilang/wiki/Milestone-1)._   
>_Our motivations and user stories remain the same as [Milestone 1](https://github.com/ChubbsBunns/Kakilang/wiki/Milestone-1)_    
  
We hope to be able to make a social platform that allows _NUS_ people within the same community to connect with one another more easily, allowing more people to know more people within their own community.
  
  
### Milestone 1 feedback
We received much feedback that the Events features were more core to the product than social media integrations and hence, pushed forward the implementation of Events.  
It was also noted that there were better ways to manage the project and document it, through the Github Wiki and Github Issues/Projects and we have adopted this advice.

---

## **Features Implemented**
These are the current updates on what features we have implemented, a brief description of what we used, 
and some aspects that we might want to improve if we have the time.

- **Login/Registration**  
The login and registration page have been implemented. Logging in requires the user's email and password while registration requires the name of the user, some characteristics that they are willing to share, and a profile picture of their choice. Passwords are currently hashed through bcrpyt which, while older, is still secure and protects the user's password. We will be looking at better password protections like Argon2 if necessary. The user can also automatically log in if they have yet to properly log out through the usage of Json Web Tokens that are secure and do not expose user passwords. 

- **Kakilang! Chat-App**  
The chat app is fully functional. Users can message others users easily and near-instantly receive other users' messages without needing to refresh their page. Messages are retrieved from MongoDB securely using JsonWebTokens(JWT) and will only retrieve the JWT owner's messages. These messages are then filtered based on which person the user is communicating with to display the correct messages. New messages are automatically received without refreshing by the use of Socket.IO (WebSockets ReactJS equivalent) 

- **User Discovery**  
All users are currently visible from the main page and can be filtered using the navigation sidebars. The users are shown with their names and their profile pictures. The users visible are directly taken from the MongoDB database and updated as new users register. In the future, we will allow better privacy control for users to decide if they would like to be visible to everyone, their own majors/house/floor/year, etc.

- **Profile & Event Pages**  
Profile pages have been minimally implemented that display the individual's profile picture, name, major, house, and floor. These are information that is directly taken from registration and from the MongoDB database. There is currently only One Event page implemented (the Chess impromptu Event) which displays an image banner, name, and some information. There are currently only minimally implemented through ReactJS and will be expanded upon in further iterations.

---

## **Features to be Implementent**

- **Customisable Profile & Event Pages**  
The current Profile&Event Pages lack customization and change from the original registration (events pages have not been made creatable yet). Users that are event organizers want to be able to make events to invite housemates, floormates, or people from our school to join them in activities. Allowing customization for their events will also make it more appealing for people to join. Making better profile pages will allow users to have better control over their privacy (what they want to display) and allow them to feel more personal to their page. The implementation of these features will also allow our sidebar to be fully functional.

- **Rich text & Media Chat-App**  
The current Chat-App lacks media/file attachment support and message formatting support when sending messages. All users would like to be able to send images and format their text to better communicate and socialize with one another. 

- **Impromptu Events (Games/API/Links to social games)**  
In the scenario that there are not many users that want to organize events, it is proposed that there can be website-organized events instead. The impromptu events can be in the form of making lobbies for web-based social games like [Gartic Phone](https://garticphone.com/), [Blitz Chess tournaments](https://lichess.org/tournament), and others alike to create a more social environment. The implementation of these events seem very complicated to our team that is new to web development, however, so we appreciate feedback on its possibility and implementation.

### Proposed Timeline
The next and last milestone is due on 25 July which means there are 28 days of possible development.  
We will break the days into 4 weeks for a more flexible schedule as our team is still new to project management and web development.  

- **Week 1: 28 June to 3 July**  
  - Both: Evaluate other teams and submit feedback for Milestone 2  
  - William: Work on Event creation, Event editing, and Profile editing routes on the back-end  
  - Dylan: Work on Event creation UI, editing UI, and Profile editing UI in ReactJS on the front-end  
- **Week 2: 4 July to 10 July** 
  - Both: Review Feedback from Milestone 2, planning changes and updates accordingly
  - William: Work on rich text/formattable messages and uploading of media files on the back-end
  - Dylan: Work on any UI/UX feedback from Milestone 2, update Navigation bar functionality on the front-end 
- **Week 3: 11 July to 17 July** 
  - Both: Work on impromptu implementation  
- **Week 4: 18 July to 24 July**
  - Both: Unscheduled week for bug fixes, implementation delays, and other feedback received from user tests  
  - Both: Also working on Milestone 3 deliverables and requirements
- **Deadline: 25 July**
  - Both: Final touchups, completing any quick leftover work

---

## UI/UX
> _See our [User Guide](https://github.com/ChubbsBunns/Kakilang/wiki/User-Guide) and test it out for yourself at 
[Kakilang!](https://kakilang.vercel.app/)_  
   
This is the expected user experience with our web app.  
![Flowchart](https://user-images.githubusercontent.com/55905659/175987642-25ba8666-f15f-40d3-8219-05b0c53eb784.jpg)
  
We have opted for a simple Login and Registration design. For the homepage, we have opted for a left-to-right funnel design where the Sidebar is meant to filter the selection list which is meant to be selected to be seen in the action box. You can see the left-to-right design in the Flowchart above. We have chosen the color palette as we feel that the warm colors may make the user feel more invited and personal like a fireside chat. We do note that our Advisor feels that the warmer palette may make an individual feel hungry (warm fluorescent lighting is often used in restaurants for this purpose). However, as of now, we feel that keeping the feeling of a fireside chat is more important (and users may Jio others to eat together if they feel hungry).      

  
We have also asked some of our friends for [feedback](https://docs.google.com/document/d/1x0zmo2QKOk5KcIOLEi-oTFDYyWuU6ilD2SmB-rFvPwg/edit?usp=sharing) on using our web app. Here is an extract:  

> Chat App is intuitive and sending messages is responsive   
> Sidebar is not acting as a navigation bar, but rather as a filter for the less important list [which is unintuitive]  
> ~XY

While we have yet to fully overhaul some UI/UX features based on their feedback, we are pleased and happy that they like some of our designs and share some of our intuition. We will take their feedback into consideration for milestone 3 and will then ask for their feedback again.

---

## Testing
>_See our [Developer's Guide](https://github.com/ChubbsBunns/Kakilang/wiki/Developer-Guide) for more details_  
  
- Unit Testing: We used Git branches whenever we wish to add a new feature. In each of these branches we test them until they are deemed adequate for the main branch, before being merged with the main branch.  

- Continuous Integration: By pushing our changes to the main branch frequently, we minimize merge conflicts and are able hence able to reduce integration problems  

- Continuous Deployment: Stable builds and hotfixes are continuously pushed to Vercel for the front-end and Heroku for the back-end. These build are then tested manually on production to make sure that they work  

- Communication and Collaboration: We also utilized Github's "Projects" Kanban-style list-management system to keep track of everyone's progress. 

---

## Tech Stack

### MERN Stack
Our team continues to use the **MERN** stack to develop our Kakilang! web-app.  
We find that the popularity of the **MERN** stack grants us greater access to many different tutorials (including Mission Controls) for many different features that we have and would like to implement. Its popularity also meant that there were many add-on modules that can be installed for greater functionality. As students new to web development, we have since learned that other databases (like Firebase and PostgreSQL) are available and perhaps better suited for social sites. However, the greater documentation and modularity within the stack - with Mongoose and GraphQL - have made it easier for us to learn MongoDB and code with it. Overall, we are glad to have used the **MERN** stack and to have learned so much about web development from it. Although to be honest, if given the chance to start over the project again, we might choose Firebase over MongoDB as it has many of the functions that we require already integrated into the database. It is likely that authentication through Firebase AUTH would be much easier than through Server-side bcrypt, JsonWebTokens, and MongoDB storage. It is also likely that messaging through Firebase Cloud Messaging would be much easier than through Server-Client Websockets, Server-side Message filtering and authentication, and MongoDB storage.
  
### ReactJS
Our front-end uses ReactJS to render dynamic web pages. We find ReactJS easy to use and its component-based system helpful in creating reusable code. You can view our expected app flow [here](https://github.com/ChubbsBunns/Kakilang/wiki/Milestone-2#uiux) as we have already explained and shown it above. 
  
### NodeJS & ExpressJS
>_See our [Server Documentation](https://github.com/ChubbsBunns/Kakilang/wiki/Server-Documentation) for more details_  
  
Our back-end uses NodeJS, ExpressJS, and some other modules installed within the NodeJS environment to create a highly functional server. 
Generally, NodeJS, ExpressJS, and the modules interact in this way (as of 17/06/2022):  
<img src="https://user-images.githubusercontent.com/55905659/174273680-7b7ce02a-3828-4947-ac6e-8c20c68d7bf3.png" alt="Server Interactions">
  
### MongoDB
>_See our [MongoDB Schemas](https://github.com/ChubbsBunns/Kakilang/wiki/MongoDB-Schema) for more details_  
  
MongoDB is used as our database to store user information and other details. As a NoSQL database and as part of the popular MERN stack, it is easy to work with and connect to.    

---

## Software Engineering Practices
> _For more details on how we manage our Project and our documentation in general, you can view the [Kakilang! Wiki](https://github.com/ChubbsBunns/Kakilang/wiki)_  
  
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/55905659/176095635-00406a32-777d-445f-99ae-4bbaf390732d.png">
  <img alt="Github Logo. Lightmode: 'Dark' Dark: 'White" src="https://user-images.githubusercontent.com/55905659/176095610-c95fe44d-b374-417b-9b00-49bc5007e8a5.png" height="40px" />
</picture>  
  
- **Github Issues & Projects**  
The Project is managed through Github Projects, which is a kanban-style board that automatically incorporates issues as tasks.   
These issues are used to create, assign, update, and complete tasks like documentation creation, bug fixes, and feature implementation. This is a great help to our project as we can easily assign and communicate our individual progress to each other while keeping in mind the Milestone 2 deadline through the Github Milestone feature.  
- **Git branching & merging**  
Web features and bug fixes are developed in git branches and tested individually for functionality before being merged into our main branch. This allows us to develop different features at once while minimally affecting each other. Using branches also allows us to more easily revert, undo or redo our functions accordingly as the operations within the branch do not affect the main branch. This also helps with keeping the project modular, in such a way that adding new features should not severely affect the operation of existing features.   
- **Github Wiki**  
The Github wiki is an excellent tool that allows us to not only document our designs but also to document the thinking behind our designs. While other methods of documentation are available (ReactJS Storybook, Github.io pages, repo JSDocs and etc.), the ease of both using and accessing the GitHub wiki made it our preferred choice. Viewing the wiki to refresh and reflect on our current design choices has made it easier for us to remember, understand and improve on our own codes and designs.
  
<img alt="Vercel logo" src="https://user-images.githubusercontent.com/55905659/176104220-62da7b6d-11f2-4ef5-b015-3ee2ba69752b.png" height="40px" />
<img alt="Heroku logo" src="https://user-images.githubusercontent.com/55905659/176103537-0b96f72d-210b-424c-a81e-d84607b7e95d.png" height="40px" />

- **Deployment**  
The Kakilang! Web-App is continuously deployed through [Vercel](https://vercel.com) for the front-end while the back-end is deployed through [Heroku](https://heroku.com). You can visit the website at [Kakilang!](https://kakilang.vercel.app). The production branch is managed through the use of a fork and updated by fetching upstream manually for stable main releases or quick production hotfixes. This allows the independent development of our features while the website continues to work.   
  
As year 1 students, we are new to Software Engineering (SWE) and its concepts, and find it difficult to understand what it means to practice Software Engineering perfectly. From the Mission Control on SWE, we believe that practicing good SWE is not only writing code deliberately and with great thought but also communicating these deliberate and thorough thoughts. Hence, we have written this Kakilang! Project Wiki to document our thoughts and communicate them as much as possible. We seek your advice on how better to improve our Software Engineering to become better coders/programmers in general.  
  

---
 
# Milestone 2 Poster
[![Kakilang Milestone 2 Poster](https://user-images.githubusercontent.com/55905659/175966882-99a03fcc-2fe0-41ed-9fb6-3ca0a35a4b9d.jpg)](https://drive.google.com/file/d/1p0ezLJ6J3F6uKYIX7EBHkNxtUzbvl8H-/view)  
You can click the image for higher fidelity

---

# Milestone 2 Video
[![Image of the Milestone 2 Video](https://user-images.githubusercontent.com/55905659/176002528-617886a5-dbe6-4207-8a3a-941910768026.png)](https://drive.google.com/file/d/1ggiGTtopC2kmFIfB9OZi3tIwZt0gbl-V/view)