What will you be using to make this? 
Do a bit of research into the technologies, toolchains, frameworks, and APIs that you will use. This list does not have to be exhaustive -- you may pivot or discover more as you go -- but you must certainly include more than just “Git, Heroku, Flask, and C9”.  

We aim to use several API's and construct a plethora of web applications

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


