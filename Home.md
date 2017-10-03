# Welcome to the paceMaker wiki!


## Name: 
What’s it called?
Come up with a name for your project! Make sure it’s descriptive enough to communicate your idea in a few words or short phrase -- don’t use a moniker like “Project Red”.


## Team: 
Who will be working on it?
List your full names, emails, Github usernames, and Slack usernames. This will be used by course staff to reach and organize you. 
Each of you should have title associated with your name. 

For example:   
Jason Bourne, Software Architect 
Email: jason@csumb.edu 
Github: https://github.com/bourne 
Slack: @jbourne


## Deliverables: 
What are the pieces of software that you will produce?
Write down the software you will have completed by the end of the project.

Example: “We aim to deliver a real-time chat app accessible from the browser. The chat app will provide social login to allow users to easily identify themselves, and feature a butler-like chatbot with an attitude, which enables users to do tasks like email and SMS.”
## Motivation:
 Why are you making this?
Create a short statement that justifies why you’ll be working on this. Whether there is a real-world problem, or this is just for fun or exploration, write that down here.
Example: “We’ve used many group communication apps, but couldn’t find one that had all the integrations in a bot that we wanted, so we aim to build one that’s better.”
## Approach and Technologies: 
 What will you be using to make this? 
Do a bit of research into the technologies, toolchains, frameworks, and APIs that you will use. This list does not have to be exhaustive -- you may pivot or discover more as you go -- but you must certainly include more than just “Git, Heroku, Flask, and C9”.  
Technologies: The project must involve a cloud-hosted service and a client (web and/or mobile). Otherwise groups are free to choose implementation technologies but are advised to apply technologies they are familiar with from coursework, either initial CST438 lectures or other CSUMB courses. 
The project must integrate multiple technologies and capabilities, including some of: storage, user accounts, web, mobile, integrations with third party services, e.g. Facebook accounts API, Google Maps API, Twitter search API.
You must draw up very high level System overview of technologies and platform that your team will be using. (see sample diagrams below). Please note that Github.com doesn’t allow you to load image on their Wiki.  You will have to upload your diagram on image hosting site like (http://photobucket.com/) and link it on Github Wiki page. 
Example: 
● Platform:  AWS with Elastic Beanstalk
○ Elastic Beanstalk will be used for easy deployment, management and load balancing. The application will be hosted through Amazon Web services
Or 
We’ll be building a web app using Flask in the backend and React/JS in the frontend, tied together using Socket.io. 
● Java / EC2 Server
○ Application logic will be implemented in Java on EC2 and will run within the AWS cloud.  OR  Our application logic will be implemented in Node.js and will run within Heroku. 
● Database
○ Data storage will be in the NoSQL DynamoDB that plays well within the AWS cloud. 
● Search
○ DynamoDB queries, if just simple search by ingredient or by tags, otherwise Amazon
● Web client:
○ jQuery/Javascript/CSS will be used for the frontend
● User Login
○ Facebook Login will be used for user login (https://developers.facebook.com/docs/ 
facebook-login/web) and user level information will be stored in DynamoDB against the userID returned. 


## Dependencies and risks:
 What could go wrong?
Note the ways in which your project can be potentially derailed. Are there new frameworks you have to learn? Are you cross-duplicating this project for CST499 as well? Will the be a random API you need to rely on? How likely will you run into these problems?
Example: “React is new to us, so we anticipate a bit of time before we’re fully productive with the technology. We also researched Twilio a bit and discovered that trial accounts can’t send to arbitrary numbers. Finally, as our app is deployed on Heroku, we have a hard dependency on Heroku functioning for our app to work.”

## Milestones 
Altogether, you will have at least 7 academic weeks (plus a Fall break week) to work on group project. To help you get there, you will have handins due every other week, each of which represents a milestone towards your final deliverable. You and your group should collectively decide the deliverables by each milestone.

## Milestone 1: 
Middle of Oct: what will be the foundation?
You should aim to have the foundation of your app completed by this date. This means setting up a basic server and client in production, with one or two basic user stories completed. The first milestone would be setting up the barebones number sending (or text sending) examples with React and Socket.io.

Example:  “The base of the app is the core chat functionality that allows multiple users to send messages to a common room, and have those messages be relayed to other users. This is captured in the first user story above, and is what we aim to have fully finished by this handin. Since we will take a bit of time to get used to React, we anticipate this milestone will be unpolished and unstyled -- something we will fix by the second.”
## Milestone 2
Beginning of Nov: what will be the big features?
You should aim to have major features completed by this date. This means 6-8 additional user stories completed. (Remember: there are four of you -- work on these in parallel!). For example, Styling the clients to look nice, building active users list, a simple chatbot, persistence, and authentication.
Example: “Building on the above, we’d like to add styling to the page to make it look like the mocks. We’d also like to add in an active users list, social login, and persistence via a database.”
## Milestone 3
Due End of Nov: what are the finishing touches?
You should aim to complete finishing touches by this date. For the most part, you should not be starting on major new user stories; you may complete 2-3 small ones. Odds are, many of you will have bugs in your project; you should also allocate time towards fixing these. 
Example: “Finishing things up, we will spend the last two weeks fixing interaction bugs in our app. It is also at this point we’d like to add in email and SMS to our chatbot -- we believe these will be simple finishing touches. If time permits, we’d also like to add inline links and image parsing.”
