# SRS - Software Requirements Specification

### Prototype & Risk Status 

###  [[SRS-Review-Summary]]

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
### Actor & Stakeholגerד Table

### Main Use-case Diagram
![diagram](https://github.com/ZeinaAbuSwai/Salametcom/blob/master/SalametcomUseCase.jpg)
### UC1

### UC2

## User Stories
|#|Story|Description|
|-|-|-|
|US1|Signing up as a volunteer|A new volunteer is interested in registration, so he/she will fill in his/her personal details, such as; full name, phone number, address, etc. And later on the user can edit his/her personal details|
|US2|Signing in|Registered volunteers will have access to the monthly volunteering schedule and to signing up for a specific voluntary event. When the volunteer signs up for a voluntary event, the administration will get information about the request. When signing in there will also be the option of "Remember me" in the used web browser|
|US3|Monthly voluntary events calendar|A monthly calendar containing details of voluntary events(day, time, place, type of volunteering needed - transportation, translation, providing food ...). The administration can add new events, remove or edit events, and confirm a volunteer's request to sign up for an event|
|US4|Sending messages/contact us|Parents of children staying at hospital, people in need, volunteers, and any other person who needs to contact the organization, may send a message through the web app|
|US5|Donations|Donors will be redirected to the Paypal website or will download a specific document and fill it in|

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
- The app will be user friendly.
- In the event of a malfunction, the app would be able to report the problem.
- Security - the different areas will be protected.
- Accessibility - every user will have access only to the appropriate area.
- Confidentiality - a user who is not an administrator will not be able to view the reports or other users details.

## User Interface Prototype
![salametcom web](https://zenseifalden.wixsite.com/slamtcom)
