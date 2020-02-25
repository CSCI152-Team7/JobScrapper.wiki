Welcome to the JobScrapper wiki!
# Table of Contents
---
### [Introduction](#intro)
### [Team Members](#teamMembers)
### [Specific Requirements](#sReq)
### [Wireframe](#wf)
### [Tools](#tl)
---
#### <a name="intro"></a> 1. Introduction

#### 1.1. Purpose 
* The idea behind JobScrapper(name pending) web app is to streamline the job hunting experience. Currently there are many sites dedicated to finding jobs.However, these sites only post information they receive from potential employers. There is no standardized format for employers follow, and that often times leads to job posting with unclear and unnecessary information. Through the use of machine learning, text summarization, and web scraping, our web app will make the job-hunting process less tedious by creating a standardized format with information relevant to a potential job-hunters.

#### 1.2. Process
* We will require a user to input information relating to what they wish to search for. They'll need to enter a job title and a location. location will be either zip-code or by city name and state. With this data, well search through our database of job applications and display through the web app matching titles and locations.

---
#### <a name="teamMembers"></a> 2. Team Members
* Aizaz Ahmad
* Salvador Chavarin
* Andy Chuemeng Moua
* Fausto G. Preciado

**2.1 Product perspective**

* The system will consist of multiple parts, and those are: website, server, and backend. The website will display the information the user has requested. The backend will take the user’s search input and use that to display the results available. The server will communicate with both the front and backend to be able to take input and display information relevant to the search. 
---
#### <a name="sReq"></a> 3. Specific Requirements
* This section contains all of the functional and quality requirements of the system. It gives a detailed description of the system and all its features. 
#### 3.1 Functional Requirements

**ID: FR1**  
TITLE: Access website through web browser  
DESC: User should be able to open web application on any web browser by using entering the name of the website into the url  
DEP: Having internet connection to access the website.

**ID: FR2**  
TITLE: Search  
DESC: User will be able to input a job title to search for.  
DEP: FR1
 
**ID: FR3**  
TITLE: Enter location.  
DESC: User will be able to specify a location to search by entering either a zip-code or city,state into location box.  
DEP: FR1  

**ID: FR4**  
TITLE: Experience filter  
DESC: User will be able to filter search result according to experience requirements.  
DEP: Having internet connection to access the website.

**ID: FR5**  
TITLE: Salary filter 
DESC: User will be able to filter search result according to salary range.  
DEP: FR1
 
**ID: FR6**  
TITLE: Distance filter.  
DESC: User will be able to filter search result according to distance from initial locaiton.  
DEP: FR1  


#### 3.2 Nonfunctional requirements

**ID: NFR1**  
TITLE: Security of the communication between the user and server.  
SCALE: The website would give access to any user.  Maybe log-in of the user in the future.  
METER: Attempts to get user-name and password through obtained messages on 1000 log-in session
during testing.  
MUST: The user would have secure access to the website.  

**ID: NFR2**  
TITLE: JobScrapper extendibility  
DESC: The JobScrapper website is easy to extend. The code should be written in a way that it favors
implementation of new functions.  
RAT: In order for future functions to be implemented easily to the application.  
DEP: none  

**ID: NFR3**  
TITLE: JobScrapper efficiency  
DESC: Website will load/transition between actions in less than 1 second.   
RAT: In order for future functions to be implemented easily to the application.  
DEP: none  

---
#### <a name="wf"></a> WireFrame
![Image](https://cdn.discordapp.com/attachments/674412161233322012/677675690136567819/Home_Page_Basic_Wireframe_2.png)
(https://cdn.discordapp.com/attachments/674412161233322012/677675690136567819/Home_Page_Basic_Wireframe_2.png)
---
#### <a name="tl"></a> Tools 
* github
* python
* Django
* sqlite
* lucidchart
* Discord
