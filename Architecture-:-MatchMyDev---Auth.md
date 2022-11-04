This page will describe the architecture of our feature, the Authentication. It is composed of the 3 SSO layers : Single Sign On. 
We also have detailed our technical stack [on this page](https://github.com/marouachd/matchmydev-auth/wiki/Technical-stack)

# First Layer - presentation
The presentation layer represents the interface that will be displayed to the client to allow him to access the application.
Authentication is the process of recognizing a user's identity. It runs at the start of an application and validates users to ensure that they meet all security requirements.

## Single page application

SPA is a type of frontend architecture, all the application will be on the same web page.
We will use SPA architecture because they can cost less than traditional MPA sites, and they demand less time from developers because they can use repetitive layouts and act as "content on demand" apps.

# Second Layer - business layer
The business layer is in charge of the logical decisions, which allows the site to be dynamic. To do this, the business layer uses 2 tools. 
* First, it takes in charge of the datas calls and receiving. Once it received the datas, it treats them. 
* Second, it executes functions.
## The API REST
For this project, we decided to use the API REST organization.
### What is the API REST ?
The API Rest is a SOA, Service Oriented Architecture. The API Rest organization will impact the communication between the client and the services and the datas transfer. 

To make this communication easier between several stakeholder, the API Rest involves standard formats : thus, the communication between everyone is easy even though every stakeholder has its own stack.
The most used format is called JSON, as it is very intuitive and efficient compared to the other formats.

### Why did we decide to use it on our project ?
As mentionned above, we decided to use the API REST architecture with the JSON format. This will be practical do make the communication between the 4 apps of the Match My Dev project easier. Since the architecture and the format are highly restrictive, the entire projet and its communication between the apps will be more reliable.

# Third layer - DataBase
The database has 3 main responsabilities :
* Stock datas
* Sort datas
* Provide datas to business layer
 
## Schema
![IMG_20221025_141751](https://user-images.githubusercontent.com/108141551/197771199-6fe14b60-73d2-4904-b0de-dac321ad14ad.jpg)


