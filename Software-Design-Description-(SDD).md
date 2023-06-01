# Table Of Contents

***
> ##  1. INTRODUCTION

>  1.1. Purpose

>  1.2. Scope

>  1.3. Definitions And Acronyms, Abbreviations

>  1.4. Motivation

>##  2. DESIGN APPROACH

> 2.1 Class Diagram

> 2.2 Data Flow Diagram

> 2.3 Activity Diagrams

> 2.4 Sequence Diagrams

> 2.5 User Interface Design


***

# 1. INTRODUCTION

## 1.1. Purpose

This software design document explains the Smart Trip Application architecture and system design. The primary goal of this document is to describe the technical vision for how the criteria in the SRS paper will be achieved. This contains the architectural aspects of the system as well as the operations that each module will conduct. The goal is to guide a design that any user reading this report may simply apply. This document's primary audience is users of Smart Trip Application, i.e. people who want to find a clean and reliable restroom when traveling.

## 1.2.Scope

Smart Trip Application is a user friendly mobile application designed to make your travel experiences more convenient and hygienic. With a focus on cleanliness, the app provides users with real-time information about clean and well-maintained toilets in their vicinity, both for users on the go and in their current location. By simply downloading the app onto their smartphones, users gain instant access to a vast database of toilet facilities, ensuring they can find a clean and comfortable restroom wherever they are. To enhance user experience, the Smart Trip Application seamlessly integrates with Google Maps, allowing users to create routes and navigate to their desired location while simultaneously identifying nearby clean toilets. By connecting with Google Maps, the app optimizes travel routes based on the user's current location, ensuring they can easily find a restroom when needed without any hassle or detours.To utilize the full functionality of the app, users are prompted to grant location access, enabling the Smart Trip Application to provide precise and accurate information about nearby clean toilets. This feature ensures that users can quickly identify the closest facilities, even in unfamiliar surroundings, saving them time and ensuring their comfort while on the move.Once registered, users can leave comments and ratings for the facilities they visit.

## 1.3. Definitions And Acronyms, Abbreviations


| TERM| DEFINITION |
| --- | --- |
| Activity Diagram | A flowchart showing how one activity leads to another activity. |
| Sequence Diagram | Shows process interactions in the area of software engineering that are time-ordered. |
| Class Diagram | A graphical notation for building and visualizing object-oriented systems. |
| Software Design Description | A description of software created to facilitate analysis, planning, implementation, and decision-making. |
| User Interface Design | the technique designers use to construct interfaces in software or technological devices, focused on appearances or style. |
| Android | An open source and free mobile operating system based on Linux, developed for use on mobile devices and mobile phones. |
| iOS | Apple's mobile operating system originally developed for the iPhone but later used on the iPod touch and iPad. |
| User | Someone that uses a product or service such as Smart Trip Application.|
|Database| A structured collection of information or data that is often saved electronically in a computer system. |
|IEEE| Institute of Electrics and Electronics Engineering |

> Glossary of the Smart Trip Application

## 1.4. Motivation

As users, we often find ourselves in unfamiliar places and need basic services such as toilets or places to eat. However, finding the best of these services can be time-consuming and stressful, especially when we are in a hurry or have special needs. This is where our smart travel app comes into play. Using our app, users can easily plan their trips and find essential services along the way, saving time and hassle. Our application, which offers the opportunity to customize according to the needs of the users, is the biggest source of motivation for us, the project developers, for the users to benefit from and see the cleanest facilities, and thus to create a happy user policy.

##  2. DESIGN APPROACH

This section of the system design includes the system's architectural design, the definition of the problem, the technologies used, user interface design. It also includes diagrams such as Class Diagram, Activity Diagram, Sequence Diagram and Data Flow Diagram.

##  2.1 Class Diagram

![classdiagram](https://user-images.githubusercontent.com/79934790/210638624-58fa8447-9b2c-4930-af25-7c1766e66bad.png)
> Figure 2.1.1 Class Diagram

## 2.2 Data Flow Diagram

![dfd diagram2](https://user-images.githubusercontent.com/79934790/210856516-2a4386d7-bb8f-4491-b76e-6714940725ca.png)
> Figure 2.2.1 Data Flow Diagram

##  2.3 Activity Diagrams

### 2.3.1 Sign Up 

![login](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/79934790/0fe7b8ee-993d-4391-8f4d-5e1393751650)
> Figure 2.3.1.1 Sign up

### 2.3.2 Sign In 

![sign-in](https://user-images.githubusercontent.com/110225035/210086080-cfdb39be-0fd2-4b53-a92b-f83992e9cad6.png)
> Figure 2.3.2.1 Sign In, Authentication, Forgot Password

### 2.2.3 Start Trip
![activity vpd](https://user-images.githubusercontent.com/101476251/210104842-5dc3874b-8464-4d4d-a761-aaf7335561d1.jpg)
> Figure 2.3.3.1 Enable Location, Start Trip

### 2.3.4 Add Rating

![addRating-updateRating](https://user-images.githubusercontent.com/79934790/210092535-57781d4f-0184-4ad0-9b1b-6f3fb160ad7d.PNG)
> Figure 2.3.4.1 Add Rating, Update Rating

### 2.3.5 Suggest Location
![image](https://user-images.githubusercontent.com/57957472/210110684-7a71709d-db15-4d69-9797-b0384204a0e9.png)
> Figure 2.3.5.1 Suggest Location

### 2.3.6 Check Location Suggestion
![image](https://user-images.githubusercontent.com/57957472/210110692-6c836879-b415-42a6-9138-ad7253421209.png)
> Figure 2.2.6.1 Check Location Suggestion

### 2.3.7 Add Location
![image](https://user-images.githubusercontent.com/57957472/210110810-d243ac95-c568-4678-b217-d5dda176e042.png)
> Figure 2.3.7.1 Add Location

### 2.3.8 Search Location
![image](https://user-images.githubusercontent.com/57957472/210110821-315895a6-ea71-4f11-b24b-adfae5c0faf1.png)
> Figure 2.3.8.1 Search Location

##  2.4 Sequence Diagrams

### 2.4.1 Sign up

![signup](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/1c82e38d-2cc9-4517-919e-b1da77405b23)
> Figure 2.4.1.1 Sign up

### 2.4.2 Login
![login](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/895579a5-b8a3-4140-8423-c4a2d79d802c)
> Figure 2.4.2.1 Login

### 2.4.3 Enable Location

![enable](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/48fb3b5c-3294-40bb-8d28-2f9862e959b6)
> Figure 2.4.3.1 Enable Location, Start Navigation

### 2.4.4 Search Location

![image](https://user-images.githubusercontent.com/57957472/210678306-a8924132-2a5e-4fd1-8bbf-17f71291943c.png)
> Figure 2.4.4.1 Search Location , Start Trip Mode

##  2.5 User Interface Design
### 2.5.1 Home Page
![home](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/bd332c12-d4ac-4c49-ae4c-dedcac7f390e)


### 2.5.2 Sign up Page
![sign up](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/7cbec1c0-6332-4b11-9252-d1524ab816dc)


### 2.5.3 Login Page
![loginn](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/0073eea1-19f5-48b0-9e24-6479a5ef7328)


### 2.5.4 General Map Page
![map](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/b108ddd8-839d-42b1-bcfc-0fdd599a4d32)


### 2.5.5 Choose Facilities Page
![near](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/13603900-b159-4f04-8f0d-787afc1aeb84)


### 2.5.6 Search Page
![avm](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/71767fcb-c55a-4716-8e88-836dca43f96f)
![armada](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/e956c585-700d-4ca7-9047-ebfd2650756d)

### 2.5.7 Profile Setup Page
![profile](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/5e434782-8bf1-4b8d-9244-f1d44859bd54)


### 2.5.8 Choose Trip Mode Page
![trip](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/b5ca1dc2-ae6b-46fe-93a7-3bfd8876969f)



### 2.5.9 Rating && Comment Page



***

