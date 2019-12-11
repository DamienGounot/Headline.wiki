![headline](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/@headline.png)

# Introduction

## 1.1 Purpose

The purpose of this SRS is to allow the users of our application to have access to the world press on his software. The app will be only available in computer and not for smartphones.

We don&#39;t target any specific audience in fact. Anyone who wants to read the press and wants to be aware of the news in the world can use our application. So our target will be people which use frequently their laptop ( +16 years).

## 1.2 Scope

While using our software, the user will be able to create his own account. We will use a DBMS to store all the user data (username, password, user preferences etc…)

By default, there is some of the latest articles that are display on the main page , and the user will be able to do some requests to search for a specific info.

We will use MySQL DBMS for this project.

Our goal is to allow user to have a quickly access for the info that they are looking for, compared to if they use a classic search engine. In fact we want that our user save time.

## 1.3 Definitions, Acronyms and abbreviations

**DBMS :**  Database Management System is system software for creating and managing databases. The DBMS provides users and programmers with a systematic way to create, retrieve, update and manage data.

**UI :** The user interface (UI) is everything designed into an information device with which a person may interact. This can include display screens, keyboards, a mouse and the appearance of a desktop.

**Wireframe :** A software wireframe, also known as a page schematic or screen blueprint, is a visual guide that represents the skeletal framework of a software.Wireframes are created for the purpose of arranging elements to best accomplish a particular purpose.

**API :** API is the acronym for Application Programming Interface, which is a software intermediary that allows two applications to talk to each other.

## 1.4 References

**WaterFall Planning :** This is the planning that we made for the whole project, it follows the waterfall project management methodology.

**Design Wireframe :** This document will offer a perfect view of the UI of our software, it will show all the possible interface of someone that will use @Headlines.

## 1.5 Overview

![overview](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/overview.png)

Above is the graphical overview, with their computer, the user will be able to use our software. It will communicate with API  and Databases for login or registration, the API will communicate with the NewsPaper website, that will answer the API. The software will retrieve the infos, and will be display on it.



#     2. Overall description

## 2.1 Product perspective

### 2.1.1 System interfaces

We will use a database for all the login.

Each users will have a pseudo, a password, and some preferences for articles. With this method we will be able to propose to the user what he want every time he log himself.

We will use also an API. With this api we can get all informations about articles from a newspaper website.

We will be able to show the good articles to the user because we will modify the request of the api each time we need to use it : search windows and my articles windows



### 2.1.2 User interfaces

 #### Login / Registration : 
The user will be able to log himself or to create an account. An account is required to use the software , it allow us to give licence to use the software.

![UILogin](https://githubimage.000webhostapp.com/headline/newUI/login.png)
![registration](https://githubimage.000webhostapp.com/headline/newUI/registration.png)
#### Home window: 
The page with top headline articles from the world. It&#39;s the page which appears when the user is logged.

![tophead](https://githubimage.000webhostapp.com/headline/newUI/home.png)

#### Preferences : 
It&#39;s the window where he will be able to specify what are his preferences, if he fill it, next time the software will remember it and the user will be able to do quick research.

![preferences](https://githubimage.000webhostapp.com/headline/newUI/preferences.png)

#### Articles : 
It&#39;s the window where the software will display all the infos about an article (title,description,author,source,date,content…)

![article](https://githubimage.000webhostapp.com/headline/newUI/article.png)

#### Search windows: 
This is the form were the user will do his research, it will display some articles corresponding to his research.

![search](https://githubimage.000webhostapp.com/headline/newUI/search.png)

### 2.1.3 Hardware interfaces

We don&#39;t need to use the hardware for our project.

### 2.1.4 Software interfaces

In fact we already explain this part with user interface and system interface

### 2.1.5 Communications interfaces

As we said before, we will have a communication between the application on the user device and the database on internet.

And the use of API ( news api).

### 2.1.6 Memory constraints

We will not need secondary memory because we will not use the hardware. We don&#39;t have any characteristics or limits for the primary memory, our goal is to create a basic application like all others on laptops

### 2.1.7 Operations

The different operations is communications with internet via API. The creation of the request for the api with some manipulation of string. And the display of the good window when the user click on some part of the windows.

There is no interactive operations

### 2.2 Product functions

#### Create Account :

The  goal of this fonction is to create a new user account depending on what the user fill in the form for registration.
The different required informations are : username (string) , email (string) , password (string) and a confirmation password (string).

When clicking on the registration button of the form, the software will send querries to the MSQL database, to retrieve if there is an account with the same username or the same email. If this is the case, it will display an error message to the user. If it's not the case a new account is created (inserted) into the database, and the user is redirected to the Login page.

##### State Case Diagram
![State](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/stateDiagramLogin.png)

##### Use Case Diagram
![UseCase](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/UseCaseRegistration.png)

##### Class Diagram
![Class](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/classDiagramRegistration.png)

##### User Interface
![registration](https://githubimage.000webhostapp.com/headline/newUI/registration.png)
#### Login:

This function will get two imputs (username and password) that the user will enter in the login window, when clicking on the login button, the software will check that the username and the password textbox are not empty. If it&#39;s the case it will display an error message and the user will not be log in. If they are not empty the software will connect to the Microsoft SQL Server, and send a querry to verify if there is a result in the Users table with the username and the password that have been entered by the user, if there is a result it means that the user has entered correct informations, so he will be redirect to the homepage


##### State Case Diagram
![StateCaseLogin](https://githubimage.000webhostapp.com/headline/headline/documentation/Software/img/misc/stateDiagramRegistration.png)

##### Use Case Diagram
![UseCaseLogin](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/UseCaseLogin.png)

##### Class Diagram
![ClassLogin](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/classDiagramLogin.png)

##### User Interface
![UILogin](https://githubimage.000webhostapp.com/headline/newUI/login.png)
#### Display Multiple :

We want to display many article in the home windows. Some randoms article from the most famous websites. So this function will have the responsibilities to display many articles at the same time, not all the article, just a title and short description and maybe a pictures if there is one. The objective of this little introduction is to attract the user to read it. Or simply to help him to find the good article.


##### State Case Diagram

![StateCaseDisplayMultiple](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/stateDisplayMultiple.png)

##### Use Case Diagram

![StateCaseDisplayMultiple](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/UseCaseDisplayMultiple.png)
##### Class Diagram

![StateCaseDisplayMultiple](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/classDiagramDisplayMultiple.png)
#### Search:

In order to make our project successful we need to call the news API. There is two types of news API, one can display every article about something, the other is the top headline mode that send the headlines about subject. We decide to use the second mode because it’s more interesting to have the headlines from the newspaper, it’s more relevant.
The API is http request, we call it and then we receive a json file with all the data about headlines.
The link look like this:
https://newsapi.org/v2/top-headlines?keyword=keyword&country=country&sources=sources&apiKey=Your_api_key
As you can see the link contains different part, before the “?” is to set which version of the API want to use and also the mode as we explain earlier.
The second part is about the parameters of the search of the headlines. 
The last one is where we put the API Key to have the authorization to use it.
The first and the third are fixed in our logic. We decide to always search for the top-headlines, and we will not change our API key.
Now let’s focus on the second part, the most important one. In this part we define what we want to search, then the API will send to us the headlines about it. So, we need to implement the features that allow the user to find the headlines about what he wants.
In the search form, we only need 3 different textbox, each of them will correspond to a different parameters (keyword, country or sources).  So, with the textbox the software is able to get the parameters that the user wants in his search.
With the parameters we receive we can now use the API.

##### Use Case Diagram
![StateCaseDisplayMultiple](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/UseCaseGetKeyword.png)
##### Class Diagram
![StateCaseDisplayMultiple](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/classDiagramGetKeyword.png)
#### Get Article:

As explain in the part before we get the parameters as string format. This allow us to create the good url format. We can had the parameters to the url with addition of string basically. Then we can call the api with this url just like this.
var json = new WebClient().DownloadString(url);
Then we need to read the json file in order the create our article.
After we need to convert the json file, as we receive it, its just a string with data inside with zero structure, so we do this to create convert it to the good format: 

var jPerson = JsonConvert.DeserializeObject<dynamic>(json);

After that we just need to read this file and create a list of article of type article from the class we show before. 
Then we read all the articles in the articles part in the json file. For each data in an article we stock it in the article, then we add the new article to list. This action repeat itself as much as the number of article. 

Now we have a list of article with all the data from the API.

#### Display Article:
The article form where we display all the data about the articles receive in argument an article from the list of articles. 
So when we are on the form we can display the data in labels and textboxs from the article in parameter of the form.

##### State Case Diagram

![StateCaseDisplayArticles](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/stateDisplayArticle.png)

##### Use Case Diagram

![StateCaseDisplayArticles](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/UseCaseDisplayArticle.png)

##### Class Diagram

![StateCaseDisplayArticles](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/classDiagramDisplayArticle.png)

## 2.3 Usecase Diagram

![Usecase Diagram](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/usecase-diagram.png)

## 2.4 Constraints

The only hardware limitations will be the storage space available on the user&#39;s computer, just to allow the application to be installed.

The others constraints is to have an access to internet, battery and a mouse.

## 2.5 Assumptions and dependencies

It can have factors that affect the requirements stated in SRS, such as the internet connection. If internet connection is not available, the SRS will be impossible to used.

## 2.6 Apportioning of requirements

It will be interessant in some other versions of the software, to use a mobile compatibility using a mobile app.

The design of the software could be something that we can delayed until future versions of the

system.

# 3. Specific requirements

## 3.2 Functions

The software shall communicate with the API using query , to avoid problems we should catch all the exceptions that could appears related to the user input.

It shall also be able to insert into the database every info that is related to the result from the API, as we know databases are case sensitive , so here again we should be able to have a perfect control about what is send and what is received.

It shall at the login page check is a user is registered, if not it will propose to sign up , if a user is already in the database , it will show an error message &quot;username already taken&quot; .

To login to an account the user should enter a correct username and a correct password associate to this username.

### 3.2.1 Class Model Diagram
![Part 1](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/DiagramPart1.png)
![Part 2](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/DiagramPart2.png)
![Part 3](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/DiagramPart3.png)

## 3.3 Performance requirements

We will be able to support one terminal at time, and only one user at time.

If you want to use more instance of our software in multiple terminals, you should install our software on each terminal.

About the infos that are handled, when our software will look for the information of the different press sites, the data recovered via NewsAPI will be in JSON format, we made the choice to store them in an external file.

After the query, all the infos about the articles shall be processed in less than 2 s.

## 3.4 Logical database requirements

Our database will be structure as mentioned in the picture bellow , we used MySQL Workbench to create and design the DataBase.

It will store all the infos relative to a user ( username, password, his preferences… )

We give him the possibility to change the design of the software (the background, for a more personal experience) . He will also have the possibility to select a favorite source of article and a favorite author or a favorite keyword (that we give him the ability to do quick request to the API)

### 3.4.1 Data Model

![datamodel](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/BDD_png.png)


From API side we have lot of infos to store , under is the result of a request, so we created 3 tables , one with the Author infos , one with the source name , and the last one with all direct data that are from the article (title,description,url,content, …)

![api](https://githubimage.000webhostapp.com/headline/documentation/Software/img/misc/jsonFileCapture.png)

## 3.5 Design constraints

### 3.5.1 Standards compliance

The main purpose of our software application is to have access to the world press on his software. So, an obvious constraint is to keep the same content of the article. It has to remain unchanged. Otherwise, our software won&#39;t be valid. We might change the form of the content, but never the content itself.

And also, we think we will display maximum 15 articles in a day.

## 3.6 Software system attributes

3.6.1 Reliability

The login / register feature should be done and correctly send and receive data to the Database.

The query should not give exceptions relative to the user input.

The software should receive data according to the query that the user did , and all the infos have to be display in a nice way.



### 3.6.3 Security

We will not use any cryptographical techniques , except maybe for the storage of the password in the Database (using SHA256 or MD5) , otherwise we will also use a user/password system for the access to the software.

### 3.6.4 Maintainability

In order to keep the software useful and simple, we will need to adapt it each time there is a new version of news api, they are at 2.0 but we don&#39;t know how many time it will change in the future. In fact, if the json file that we receive from the api request change we will need to update the software, or simply if the request change his logic.

With the first version of our software we will need feedback about users, with there remarks we will modify our application to improve it.



### 3.6.5 Portability

The portability of our software is really simple. Each user has on his laptop the software downloaded and installed. One user can be log in on the software on one computer. You can log in on two differents laptop at the same time. The softwares will run independently of each other and have no impact on the other one.

Our device will be only on windows.



## 3.7 Organizing the specific requirements

### 3.7.2 User class

We have only one type of user.

The user attributes are username, name, email and password.



### 3.7.4 Feature

The most desired features of our software will be the search part, the user will be able to find the right article for what he is looking.

By the way,another feature that characterizes our software.