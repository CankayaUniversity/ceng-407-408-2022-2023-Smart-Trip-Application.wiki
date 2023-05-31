##  CONTENTS

***
>1. INTRODUCTION 

> 1.1 Purpose

> 1.2 Scope of Project

> 1.3 Definitions, acronyms, and abbreviations

> 1.4 References

> 1.5 Overview of the Document

>2. OVERALL DESCRIPTION

> 2.1 Product perspective

> 2.2 Product functions

> 2.3 User characteristics

> 2.4 Constraints

> 2.5 Assumptions and dependencies

>3. REQUIREMENT SPECIFICATION 

> 3.1 External Interface Requirements

> 3.1.1 User Interface

> 3.1.2 Hardware Interface

> 3.1.3 Software Interface

> 3.1.4 Communication Interface

>  3.2 FUNCTİONAL REQUİREMENTS

> 3.2.1 Use Case Diagrams

> 3.2.2 Use Cases

> 3.2.2.1 Register

> 3.2.2.2 Login

> 3.2.2.3 Forgot Password

> 3.2.2.4 Enable Location

> 3.2.2.5 Start Trip

> 3.2.2.6 Authentication

> 3.2.2.7 Check Location Permission

> 3.2.2.8 Add Rating

> 3.2.2.9 Update Rating

> 3.2.2.10 Show Location

***
## 1. INTRODUCTION

This software requirements setting document aims to identify requirements for the “Smart Journey Application” co-creation project. This project provides information about how the application works and how the application is developed with this new technology. In addition, restrictions on the use of the application in SRS and information about the functions of the recommended software are given.

Smart Trip Application is a mobile application designed to assist users' activities depending on their user needs, which they can use both for travel and daily use.
Our application allows users to go from their current location to the desired location by obtaining their location information, and the user can search and find the facility that will serve him best in line with his needs. By using the filtering feature, the user can see, score, and comment on high-rated and clean facilities suitable for their needs. In this way, it is possible for the users to see the facilities and toilets around them by remote calculation and to make plans.

## 1.1 Purpose 

The aim of this project is to develop a smart system that aims to reach the cleanest and most comfortable ones while reaching the basic needs of the users and to integrate this system into the mobile application. Thanks to this mobile application, people will be able to see the facilities suitable for their needs, plan remotely and reach the location they will go from their own location in case of any travel.
The mobile application detects where the user is, thanks to the location information requested from the users. If the user wishes, s/he can filter the facilities with the desired features by using the filtering feature, accessing the comments about these facilities, and making his/her own comments and ratings. If the user wants, s/he can start with his own location, specify the destination and switch to travel mode. During the project, various software requirements will be used so that the user can see an advanced application in the mobile application.

***
## 2. General Description
Various aspects of the project will be discussed in this section.
## 2.1 Product Perspective
This system consists of a mobile application and this mobile application will be used to see the toilets between the current and destination locations and their evaluations by the users. To determine the user's location, the mobile application will need to connect with a GPS application on the phone, which will then communicate with an actual GPS device. The position of the user and the restrooms, as well as the distance between them, will be provided by the GPS to the mobile application. Additionally, because this product is data-driven, it will require a place to store the data. A database will be utilized for that. In this project, Ionic and Java software tools and Google Maps library will be used.

## 2.2. Glossary
| TERM| DEFINITION |
| --- | --- |
| Mobile Application | A software application developed particularly to run on mobile devices rather than desktop or laptop computers, such as smartphones and tablets. |
| Pathfinding | Drawing the shortest path between two points with a computer application. |
| Ionic | It is an open-source framework for mobile applications based on HTML5. |
| SRS | Software Requirements Specifications |
| User interface (UI) | The component of a software application that the user can see and interact with. |
| Android | An open source and free mobile operating system based on Linux, developed for use on mobile devices and mobile phones. |
| iOS | Apple's mobile operating system originally developed for the iPhone but later used on the iPod touch and iPad. |
| IEEE | Institute of Electrical and Electronics Engineers |

## 2.3. User Characteristics
### 2.3.1 Users
- User must have an Internet and mobile phone and should know how to use it.
- User can login and register.
- User can see nearby toilets and their reviews.
- User can rate the toilets they have used.

###  2.3.2 Admin
- Admin must have an Internet and mobile phone.
- Admin can edit/delete reviews.
- Admin must have a browser on a PC or similar smart device.
- Admin must have the required computer skills.

## 2.4. General Constraints and Assumptions
###  2.4.1 Constraints
The system interface limits the mobile application to the GPS navigation system within the mobile phone. Another limitation of the application is the Internet connection. It is essential that there be an Internet connection for the application to run because it retrieves data from the database over the Internet. The user needs register in the system and complete the registration form in order to use the application and rate the restrooms.

###  2.4.2 Assumptions
- User should be at least somewhat familiar with how to use a smartphone.
- The user's device must be capable of supporting Android services.
- User must allow GPS services access.
- The user's internet connection should be steady.
- It is hoped that users make a proper comment and rate accordingly about the relevant toilet.

***
## 3.REQUIREMENTS SPECIFICATION
## 3.1 External Interface Requirements
## 3.1.1 User Interface

The user interface of our application will be clear and user-friendly. This application can work on both IOS and Android based mobile devices. According to their location, users will be able to see the clean restrooms nearby or the places they have chosen without filtering from the map in the interface. Our users who want to start a trip will be able to see it on the map from the starting point to the ending point. Users will be able to add places that are not in the application, but actually exist, to the application by rating.

## 3.1.2 Hardware Interface

This application works on all mobile devices based on IOS and Android.

## 3.1.3 Software Interface

In our mobile application, it is written with Ionic, which is used with Angular.Js for the front end. HTML, CSS, JavaScript programming languages are mainly used in the development process of the application and Java is used for the back end.

## 3.1.4 Communication Interface

IOS and Android based mobile devices must have an internet connection in order for the application to reach places in locations.

***
## 3.2 Functional Requirements
## 3.2.1 Use Case Diagrams

![usecase1](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/9bb1ffcc-5abb-4217-a6cd-1c0593cb0ea5)


![usecase2](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/f802c02f-5247-4ab5-a66d-a7166ad72e9b)


![usecase3](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/b2eefa4e-8a80-4f23-a48e-5ba7e957bb55)


## 3.2.2 Use Cases

3.2.2.1 Register

![1](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/9f8e8b02-db06-41d3-89d4-19c9c45edcb9)

3.2.2.2 Login

![2](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/ec6b4962-0ba8-4772-9fa9-be8eb89f62ca)

3.2.2.3 Enable Location

![3](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/7633e055-7f9f-49cb-81d8-7a1a0ee233f7)

3.2.2.4 Start Trip

![4](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/9586f8d0-6a83-4097-8148-6357787f616c)

3.2.2.5 Authentication

![uc-6](https://user-images.githubusercontent.com/79934790/207991938-3673a61d-444e-4cfc-94b3-1bca31a8de72.PNG)

3.2.2.6 Check Location Permission

![6](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/48948e17-daf4-4b08-b12a-886d92359ba2)

3.2.2.7 Add Rating

![7](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/49f91eea-39cf-42e3-9e75-e9333feefa97)

3.2.2.8 Update Rating

![8](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/c9ab237c-c337-47c6-b78a-310f5ca0c873)

3.2.2.9 Show Location

![uc-10](https://user-images.githubusercontent.com/79934790/207992044-b607ab9f-c9db-436b-92b5-629f4768062d.PNG)

3.2.2.10 Suggest Location

![image](https://user-images.githubusercontent.com/57957472/208136645-707b8aa5-3f43-4cd7-8193-ab4cf6d03971.png)

3.2.2.11 Check Location Suggestion

![image](https://user-images.githubusercontent.com/57957472/208136542-d300c1ff-d5f2-4a5f-8d76-40be21cf03f6.png)

3.2.2.12 Add Location

![image](https://user-images.githubusercontent.com/57957472/208136393-d28a7858-1b6e-4068-b3bb-cf3fc33f6e05.png)

3.2.2.13 Search Location

![image](https://user-images.githubusercontent.com/57957472/210110001-eca919fe-63c0-42ef-b918-ca392cb80204.png)

***
## 3.3 Non-Functional Requirements

This section includes non-functional requirements of the project.

***

## 3.3.1 Performance Requirements 

![image](https://user-images.githubusercontent.com/57957472/208135503-cce46c0f-3ad0-402b-9a1d-2bec498809cd.png)

## 3.3.2 Software Quality Attributes

![image](https://user-images.githubusercontent.com/57957472/208136978-9a8391e8-22e7-4a9c-bd57-e19dc0eb1dd6.png)








