Other Milestone 3 requirements  
- [Milestone 3 Poster](https://drive.google.com/file/d/1gIN56YLl-bN93F-8OMrw-DMCNJPUw-N2/view)  
- [Milestone 3 Video](https://drive.google.com/file/d/1L42T2NcGkg7GjjvBr-A1edHI7Ei3e8ms/view)  
- [Project Log](https://github.com/ChubbsBunns/Kakilang/wiki/Project-Log)  
  
[[https://user-images.githubusercontent.com/55905659/172584277-7c8dca42-ca22-479c-bf0e-7a3b09e27dad.png| width=500px]]   
  
**Kakilang! Deployment and Technical Proof:** 
- [https://kakilang.vercel.app/](https://kakilang.vercel.app/)
- Test Accounts (will be deleted and revoked after 1 August):  
_NOTE: You may be logged out if someone else logs in with these credentials (for security)_  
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
>_Our aims remain largely the same as [Milestone 1 & 2](https://github.com/ChubbsBunns/Kakilang/wiki/Milestone-1)._   
>_Our motivations and user stories remain the same as [Milestone 1 & 2](https://github.com/ChubbsBunns/Kakilang/wiki/Milestone-1)_    
  
We hope to be able to make a social platform that allows _NUS_ people within the same community to connect with one another more easily, allowing more people to know more people within their own community.
  
  
### Milestone 2 feedback
We have received much feedback on the look and layout of the UI of our website. Hence, we have refreshed and updated the website layout and style.
We have also received feedback on the importance of registering for an event as a feature and have implemented it in our Milestone 3.
Finally, great advice was given on how we could test systematically and automatically both our front-end and back-end. As of Milestone 3 we were only able to test the back-end with some coverage.    
As we have concluded Milestone 3, we would like to thank the reviewing teams and our advisor for their wonderful and insightful feedback. It is thanks to these feedback that our SWE and web development skills have developed greatly through the course of this Orbital. Once again, thanks!

---

## **Features Implemented**
These are the current updates on what features we have implemented, a brief description of what we used, 
and some aspects that we might want to improve if we have the time.

### NEW in Milestone 3

- **More RESTful API**  
From the further reading of good back-end protocols, we have decided to refactor our back-end API to be more RESTful. Links like /getUser is now refactored to GET /users/:id. This makes our back-end APIs more manageable and more defined in how each function should be routed.  

- **More Secure API**  
Previously, the back-end server had little to no authentication. Now several more sensitive APIs can now be secured behind user authentication. This is done using Json Web Tokens and User Sessions. Json Web Tokens are a quick way to authenticate that the user exists on Kakilang and has logged in at most 2 hours ago while User Sessions ensure that users that tokens cannot be reused if the user has logged out before the 2 hour window that their token expires. This creates a more secure and safer experience that will make users feel safer to share.  

- **Event Creation, Reading, Updating and Deleting (CRUD)**  
Events have now been fully implemented with CRUD. Owners of their events have full ability to change their event banners, descriptions and dates. This is secured through the back-end by authenticating that the editor is the owner of the event.  

- **Event Registeration & Event Chat**  
Users can now register for events, indicating that they would like to join the event. This registration step allows users to also join the event group chat which can be used to further organize the event or for light-hearted fireside chats. We believe this function will encourage more users to create and join event groups.

- **UI Revamp with @MUI**  
Using Materials UI, we have revamped the look of our User Interface to create a more professional and streamlined look. This addresses the feedback of various teams back in Milestone 2. We have also refactored the navigation layout to be more minimal and more direct. This has reduced the clutter of our navigation bar and has appropriately pushed down the filter implementation to lower and more detailed React components. With this new revamp, we believe that both old and new users will have a better experience navigating the website.  


### Milestone 2 and before

- **Login/Registration**    
_The login and registration functions remain roughly the same as milestone 2_  
First time users can register for an account and existing users can login with their account details. The UI has been revamped to look better in Milestone 3 while the API calls to the back-end has been updated to reflect the refactored more RESTful API.

- **Kakilang! Chat-App**  
_The Kakilang! Chat-App functionally remains the same as milestone 2 with the exception of new Event Chats._  
However, the way messages are now stored are implemented differently from before to accommodate for multi-user event chats and for greater speed of retrieving potentially millions of messages from a single conversation.  

- **User Discovery**    
All users are currently visible from the main page. The users are shown with their names and their profile pictures. The users visible are directly taken from the MongoDB database and updated as new users register. Due to personal circumstances, William was unable to implement the filters in time for milestone 3.  

- **Profile Pages**  
Profile pages have been minimally implemented that display the individual's profile picture, name, major, house, and floor. These are information that is directly taken from registration and from the MongoDB database. William was, unfortunately, unable to implement more customizable profiles in time for milestone 3 due to personal circumstances.  

---

## **Looking Beyond Orbital**  
Even though Milestone 3 has come to an end, we believe the following features may improve our website. Some of these features were initially planned but were ultimately not implemented due to complexity, knowledge, and time constraints.  

- **Even more Customisable Profile & Event Pages**  
Using a widget-style system, it is possible to create modular subdocuments that allow for greater customization of Profile and Event pages that not can not only scale as more widgets are implemented but also connect to social media and other web APIs. Customization of Profile and Event pages will make them more personal and may make users more likely to socially engage with each other.  

- **Rich text & Media Chat-App**  
Having formattable text will make each user more expressive not only in their profile pages but also in their messages and their created events. This can boost user engagement significantly.

- **Social Media/ Chat-App Integration**  
Allowing users to consolidate their social media into our website can make our website more interesting and engaging. While it is true that this integration may divert users to their social media or their chat app from Kakilang!, the main aim for Kakilang! is for our users to develop hopefully long-term friendships with other NUS students perhaps even alumni to find their Kakilang!.

---

## UI/UX
> _See our [User Guide](https://github.com/ChubbsBunns/Kakilang/wiki/User-Guide) and test it out for yourself at 
[Kakilang!](https://kakilang.vercel.app/)_  
   
Our UI/UX has changed significantly from Milestone 3 after accepting feedback from teams and our advisor.  
- **Material UI**  
We have streamlined components using Material UI. Material UI not only helps to standardize the look of our components to fit a theme but is also highly customizable to break out of the website theme or default layout when necessary. With help from Material UI and our own custom configurations, the current website can actually display (landscape) on mobile pretty well even though the mobile experience was not the main focus of our design.    
- **Dylan's hand-drawn art**  
His hand-drawn art has created a more homebrew, fireside chat feel to our app in general and makes our website feel pretty original. 
  
Some UI/UX ideas remain fundamentally the same from milestone 2. 
- **Left-to-right funnel design**  
The navigation bar, list of subjects, and box of activity is designed to be intuitive to new users and to be able to be quickly accessed by experienced users.  
- **The color scheme remains the same**  
This is in part due to project inertia and in part as we love the fireside chat feel of the warm colors.  

For now due to security reasons, we have restricted user access to pages by typing in weblinks. This may frustrate experienced users as they are already familiar with the link structure of the website they want to access.
  
We have based these changes on the [feedback](https://docs.google.com/document/d/1x0zmo2QKOk5KcIOLEi-oTFDYyWuU6ilD2SmB-rFvPwg/edit?usp=sharing) from some of our friends (tested using Vercel deployment) that could be potential users of our web app.  

---

## Testing
>_See our [Developer's Guide](https://github.com/ChubbsBunns/Kakilang/wiki/Developer-Guide) for more details_  
  
We are new to testing in general and may miscategorize the terminologies of our testing. Do provide feedback for us if you believe that we have miscategorized these tests.  

- Integration tests: By using Jest and Supertest, we were able to test the back-end API extensively using a separate mongoDB environment. We tested for missing credentials, invalid credentials, valid but unauthorized credentials, missing arguments, invalid arguments, and valid arguments for most of our back-end API. 
![Test example](https://user-images.githubusercontent.com/55905659/181293771-361f1a91-ae14-43da-9ae4-d4d355d7d580.png)  
_Example of one such integration test_

- Communication and Collaboration: We continue to utilize Github's "Projects" Kanban-style list-management system to keep track of everyone's progress. 

---

## Tech Stack

### MERN Stack  
>_Our opinions on the MERN stack remains largely the same as [Milestone 2](https://github.com/ChubbsBunns/Kakilang/wiki/Milestone-2)_  
  
Our team continues to use the **MERN** stack to develop our Kakilang! web-app.  
ReactJS and Material UI are used to create our interactive front-end. NodeJS, ExpressJS along with other modules are used to create our back-end. MongoDB is our database that stores semi-permanent information that is required. As we use MongoDB instead of firebase, we had to rely on Json Web Tokens and bcrypt for authentication, MongoDB models, and socketIO (websockets) for messaging and our own session authentication functions for token generation and token security.
  
### ReactJS
Our front-end uses ReactJS to render dynamic web pages. We find ReactJS easy to use and its component-based system helpful in creating reusable code. You can view our expected app flow [here](https://github.com/ChubbsBunns/Kakilang/wiki/Milestone-3#uiux) as we have already explained and shown it above. 
  
### NodeJS & ExpressJS
>_See our new [Server Documentation](https://github.com/ChubbsBunns/Kakilang/wiki/Server-Documentation) for more details_  
    
Our back-end uses NodeJS, ExpressJS, and some other modules installed within the NodeJS environment to create a highly functional server. Our back-end API has been changed to be more RESTful to allow for easier testing, easier development, and easier maintenance.   
Generally, NodeJS, ExpressJS, and the modules interact in this way (as of 17/06/2022):  
<img src="https://user-images.githubusercontent.com/55905659/174273680-7b7ce02a-3828-4947-ac6e-8c20c68d7bf3.png" alt="Server Interactions">
  
### MongoDB
>_See our new [MongoDB Schemas](https://github.com/ChubbsBunns/Kakilang/wiki/MongoDB-Schema) for more details_  
  
MongoDB is used as our database to store user information and other details. As a NoSQL database and as part of the popular MERN stack, it is easy to work with and connect to. MongoDB and mongoose allow for the creation of both static model functions and model instance functions. These functions are especially helpful in the user model we are able to uniformly remove the user's credentials and private information across all usages of the model such that we only need to edit the function if we choose to hide or expose more information in the future. 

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
- **Github Pull Requests**  
We understand the usefulness of pull requests in how they organize and allow for code review in large projects. We have minimally used GitHub pull requests, one for the production branch, and another for the Heroku deployment. This is because we find git merge much easier to combine two branches or to merge back into main rather than using Github's webpage UI to create a pull request. As a two-man team of good friends, code review is essentially already done during our meetings together when discussing our current progress and future work for each other. We understand the usefulness of Github Pull requests for large projects (code review) and for different forks (code review and easier merging with UI) but we find it unnecessary for our use case.
  
<img alt="Vercel logo" src="https://user-images.githubusercontent.com/55905659/176104220-62da7b6d-11f2-4ef5-b015-3ee2ba69752b.png" height="40px" />
<img alt="Heroku logo" src="https://user-images.githubusercontent.com/55905659/176103537-0b96f72d-210b-424c-a81e-d84607b7e95d.png" height="40px" />

- **Deployment**  
The Kakilang! Web-App is continuously deployed through [Vercel](https://vercel.com) for the front-end while the back-end is deployed through [Heroku](https://heroku.com). You can visit the website at [Kakilang!](https://kakilang.vercel.app). The production branch is managed through the use of a fork and updated by fetching upstream manually for stable main releases or quick production hotfixes. This allows the independent development of our features while the website continues to work.   
  
We give thanks for the feedback given on how we can improve our Software Engineering Practices. In future projects, we will make sure to be more deliberate in how we design each and every component in our project before we begin to code. We will also look into Test-driven development that ensures that we not only have proper unit tests, integration tests, and system tests but also that we can be confident that our code has no bugs/issues with functionality. We would also like to continue to ask for advice on ways to improve and become better Software Engineers (perhaps even better colleagues)  

---
 
# Milestone 3 Poster
[![Kakilang Milestone 3 Poster](https://user-images.githubusercontent.com/55905659/181301332-1bf6a7a8-a5ab-4758-be55-ccf0f4009995.png)](https://drive.google.com/file/d/1gIN56YLl-bN93F-8OMrw-DMCNJPUw-N2/view)  
You can click the image for higher fidelity

---

# Milestone 3 Video
[![Image of the Milestone 3 Video](https://user-images.githubusercontent.com/55905659/176002528-617886a5-dbe6-4207-8a3a-941910768026.png)](https://drive.google.com/file/d/1L42T2NcGkg7GjjvBr-A1edHI7Ei3e8ms/view)