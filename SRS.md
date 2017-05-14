# SRS - Software Requirements Specification
## Table of Contents

*  ####  [Introduction:](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#introduction)
1. ##### [Goal](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#goal)
1. ##### [Tools](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#tools)
1. ##### [Glossary](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#glossary)
*  ####   [Use Cases :](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#use-cases)
1. ##### [Actor & Stakeholders](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#actor--stakeholders)
1. ##### [Main Use-case Diagram](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#main-use-case-diagram)
1. ###### [Use Case 1](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#uc1)
1. ###### [Use Case 2](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#uc2)
1. ###### [Use Case 3](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#uc3)
1. ###### [Use Case 4](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#uc4)
1. ###### [Use Case 5](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#uc5)
1. ##### [User Stories](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#user-stories)
*  ####  [Other/Non-functioanl Requirements :](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#other--non-functioanl-requirements)
1. ##### [Software Requirements](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#software-requirements)
1. ##### [Hardware Requirements](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#hardware-requirements)
1. ##### [Additional Requirements](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#additional-requirements)
1. ##### [Client feedback](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#client-feedback)
*  ####  [User Interface Prototype](https://github.com/ZeinaAbuSwai/Salametcom/wiki/SRS#user-interface-prototype)

***
## Introduction
### Goal
A web application that is dedicated to the volunteers and the management of the Salametcom organization, which allows a better and faster communication between the management and the volunteers.
In order to enter the web app, users should fill in their usernames and passwords, and according to the permissions of the user to which they are registered, they will be able to access their respective area and do the appropriate actions, such as: 
- Volunteer user: can update his/her personal information, enter when he/she can volunteer, and the type of help/volunteering that he/she can provide to the organization.                               
- Administrator user: can follow the actions of the volunteer users, update the details, communicate with the volunteers in person or in groups according to the volunteer type and their available hours, and it can generate reports.

The advantages of this app is the capability of the administrators to have more effective communication with the volunteers and the capacity to replay to the volunteers and finding volunteers to a specific event faster in a limited time.
 
### Tools
The system will be based on a web application that will be accessible and easy to use.
The information will be filled by the users themselves and they can enter whenever and update it, the data will be saved in a data base, also all of the updates on the Facebook page of the Salametcom organization will be displayed in the home page of our website. 
We are going to use MVC5 software development tool, uploading the site to the network will be done by firebase or by a domain and server provided by the organization.

### Glossary
Users – the management of the organization and the volunteers.
The volunteers - people who are interested in contributing to the organization or visiting the hospitals.

## Use cases
### Actor & Stakeholders
|Actor|Goal|
|--|--|
|Organization's administration|Adding voluntary events, sending sms through the website to volunteers, approve a volunteer's request to a be a part of a specific voluntary event, downloading a report with the over all number of voluntary hours|
|Volunteers|Add themselves to voluntary events|
|Donors|Donate money to the organization|
|Anyone interested in contacting the organization|Sending the organization a message via the web app|
|Paypal|Used for donation|
|Facebook|Used when signing in/up by a volunteer or an admin|
|Ipuzzle sms service|Used when an admin is interested in sending a message via the web app|

|Stakeholders|
|--|
|The organization|
|The volunteers|
|Hospitals|


### Main Use-case Diagram
![diagram](https://github.com/ZeinaAbuSwai/Salametcom/blob/master/SalametcomUseCase.jpg)
### UC1
|Name of the scenario|Insert event/request|
|---|---|
|Leading actor|The administrator|
|Purpose|The administrator enters the requested event|
|Scope|Entered a request|
|Level|The administrator|
|Stakeholders and interests|The administrator: Interested in placing a request/event.<br>The Volunteer: Interested in accessing the event/request.|
|Description|The administrator insert a request to the system.|
|Trigger|The administrator logs on and selects a request entry option.|
|Prerequisites|The administrator passed the login screen and successfully identified  as an administrator .|
|Successful termination conditions|The administrator saving his request.|
|Termination failure conditions|Failed to save request.|
|A major success scenario|1.The administrator clicks on insert a request/event.<br>2. The administrator inserted the request.<br>3.The administrator clicks "Ok".<br>4. the request/event will apear on the Monthly voluntary events Schedule.
|Extensions (Errors)|The system can not insert the request / event that the administrator has entered.|
|Alternative scenarios|The system will enter the state where it requests to re-enter the request/event.|

### UC2
|Name of the scenario|sign in/sign up|
|---|---|
|Leading actor|The volunteer/The administrator.|
|Purpose|The volunteer/The administrator sign in/sign up on the salametcok web.|
|Scope|sign in/sign up
|Level|The volunteer/The administrator.
|Stakeholders and interests|The volunteer/The administrator intersted to sign in/sign up to the Salametcom web.|
|Description|The volunteer/The administrator sign in/sign up on the web.|
|Trigger|The volunteer/The administrator and press "Login".|
|Prerequisites|The volunteer/The administrator Enters the page site "Salametcom web".|
|Successful termination conditions|The volunteer/The administrator logged in.|
|Termination failure conditions|The volunteer/The administrator can not logged in.|
|A major success scenario|1. Signing in as a volunteer\administrator or Signing in via facebook as a volunteer\administrator.<br>2. will appear a massege "remember me?" if you press "yes" then the computer save the user name and the passward.<br>3. if you don't have a Username then you signing up.<br>4. if you register via facebook Then login to his/her site will be by username and passward.
|Extensions (Errors)|The system can not complete the signning in Process.|
|Alternative scenarios|The system enters a state where it requests to re-register.|

### UC3
|Name of the scenario|Enter a schedule according to needs|
|---|---|
|Leading actor|The volunteer|
|Purpose|The volunteer wants to enter the hours during which he can volunteer|
|Scope|Schedule|
|Level|The volunteers|
|Stakeholders and interests|Volunteer: wants to enter the hours he or she can attend. <br>Manager: Interested in knowing what times the volunteer can be present|
|Description|The volunteer decides for which event he can volunteer according to his needs and the hours when he can be present|
|Trigger|The volunteer enters the system and chooses the option of entering a system of hours according to the needs|
|Prerequisites|The volunteer passed the login screen and identified himself as a volunteer|
|Successful termination conditions|The volunteer saves the data he entered|
|Termination failure conditions|Failed to enter hours|
|A major success scenario|1. The volunteer clicks on entering a system of hours according to the needs.<br>2. The volunteer brings the hours he wants to volunteer.<br>3. The volunteer clicks "Ok".<br>4. his hour that can to volunteer sending to the administrator.<br>5. if the administrator accepted that then on the monthlu Schedule will appear that.
|Extensions (Errors)|The system can not confirm/save the schedule data entered by the volunteer|
|Alternative scenarios|The system will be in a state where it requests to re-enter hours|

### UC4
|Name of the scenario|Cooking food once a week|
|---|---|
|Leading actor|The volunteer|
|Purpose|The volunteer wants to cook food for people in need|
|Scope|Cooking|
|Level|The volunteers|
|Stakeholders and interests|The Volunteer:  want to cook food this week <br>The manager: would like to know which of the volunteers is cooking food for the current week|
|Description|The volunteer decides that he wants to cook food for this week and specifies the type of cooking.|
|Trigger|The volunteer enters the system and chooses the option of cooking food|
|Prerequisites|The volunteer passed the login screen and identified himself as a volunteer|
|Successful termination conditions|The volunteer saves the data he entered|
|Termination failure conditions|Feed type not accepted|
|A major success scenario|1. The volunteer presses the entrance to cooking food.<br>2. The volunteer Declares that he want to cook this week.<br>3. The volunteer clicks on "OK". <br>4. on the Monthly Schedule will appear that he will cooking this week.
|Extensions (Errors)|The system can not confirm / save the cooking data entered by the volunteer|
|Alternative scenarios|The system enters a state where it requests a retype|

### UC5
|Name of the scenario|Donation from an external sources to the organization "Salametcom"|
|---|---|
|Leading actor|Donor|
|Purpose|The donor wants to donate to the organization|
|Scope|Financial contribution|
|Level|Donors|
|Stakeholders and interests|the organization|
|Description|The donor donates to the organization|
|Trigger|The donor enters the organization's web site and contributes.|
|Prerequisites|The donor will enter the site and press "donate".|
|Successful termination conditions|The donor contributed to the organization by payment.|
|Termination failure conditions|The donation was unsuccessful for some reason.|
|A major success scenario|1. The donor enters the organization's web site.<br>2. The donor press on the Button "donate".<br>3. Donors will be redirected to the Paypal website or will download a specific document and fill it in.
|Extensions (Errors)|The system can not confirm the donation.|
|Alternative scenarios|The system request to reload the contribution.|

## User Stories
|#|Story|Description|
|-|-|-|
|US1|Signing up as a volunteer|A new volunteer is interested in registration, so he/she will fill in his/her personal details, such as; full name, phone number, address, etc. And later on the user can edit his/her personal details|
|US2|Signing in|Registered volunteers will have access to the monthly volunteering schedule and to signing up for a specific voluntary event. When the volunteer signs up for a voluntary event, the administration will get information about the request. When signing in there will also be the option of "Remember me" in the used web browser|
|US3|Monthly voluntary events calendar|A monthly calendar containing details of voluntary events(day, time, place, type of volunteering needed - transportation, translation, providing food ...). The administration can add new events, remove or edit events, and confirm a volunteer's request to sign up for an event|
|US4|Sending messages/contact us|Parents of children staying at hospital, people in need, volunteers, and any other person who needs to contact the organization, may send a message through the web app|
|US5|Donations|Donors will be redirected to the Paypal website or will download a specific document and fill it in|
|US6|Signing in/up via Facebook|There is a possibility to register via Facebook, And receive a user name and password based on Facebook's information.Then login to his/her site will be by username and password.|
|US7|Sending SMS|The Organization's administration can send SMS messages to volunteers' phone,This thing will happen in exceptional cases when they need something right away.|

## Other / Non-functioanl Requirements
### Software Requirements
The app will include two areas with proper permissions: an area for the volunteers, and an area for management. In the management area there will be an option to send emails and text messages as a group message via an outside service that the organization owns.
Our service will produce monthly reports as a summary for the volunteered hours.
The required software: visual studio code , mvc5.


### Hardware Requirements
A Database that will include the users details, contact information and a calendar that will list the possible dates and hours of volunteering for each volunteer.
If the organization prefers to provide us with a server to upload the website on the network.
The users will logon using a device that supports a web application.

### Additional Requirements
- The app will load quickly and without malfunctions.
- The main language of the app should be Arabic.
- The app will be user friendly.
- In the event of a malfunction, the app would be able to report the problem.
- Security - the different areas will be protected.
- Accessibility - every user will have access only to the appropriate area.
- Confidentiality - a user who is not an administrator will not be able to view the reports or other users details.
- Converting between English and Arabic.
- When a volunteer signs up for an event, send an email to the organization's mail asking for their confirmation.

###  Client feedback 
- Cancel The page is connected to Facebook.
- They are satisfied with the initial design of the site.
- Remain only to sent to us what the colors of the pages, and how many forms to add to the Website.

## User Interface Prototype
https://zenseifalden.wixsite.com/slamtcom