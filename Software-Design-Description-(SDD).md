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

As travelers, we often find ourselves in unfamiliar places and in need of essential services such as restrooms or places to eat. However, locating these services can be time-consuming and stressful, especially when we are in a hurry or have specific needs. That's where our smart trip application comes in. By using our app, users can easily plan their trips and locate essential services along the way, saving time and hassle. With the ability to customize their trips based on their needs, our app helps users make the most of their travels and enjoy a smoother, more convenient experience. Whether you're a frequent traveler or just embarking on a one-time journey, our smart trip app is the perfect companion to help you navigate your way.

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

### 2.4.1 Register

![reg](https://user-images.githubusercontent.com/110225035/210086627-b1488ecb-84f6-429d-8042-7946987a677c.png)
> Figure 2.4.1.1 Register

### 2.4.2 Sign In

![sign in](https://user-images.githubusercontent.com/110225035/210086667-2fac111f-769b-4e15-8c12-29403451a2e5.png)
> Figure 2.4.2.1 Sign In

### 2.4.3 Forgot Password

![seqforgotpass](https://user-images.githubusercontent.com/110225035/210086864-0d9ac23d-dbeb-4f1c-9258-5c0e7a62c019.png)
> Figure 2.4.3.1 Forgot Password

### 2.4.4 Enable Location

![Untitled](https://user-images.githubusercontent.com/101476251/210114915-a4f2aa97-3fb6-46de-ac97-19176464650a.jpg)

> Figure 2.4.4.1 Enable Location, Start Trip

### 2.4.5 Add Rating

![sequence](https://user-images.githubusercontent.com/79934790/210092649-bc086423-f710-4820-b67a-5dec155824fd.PNG)
> Figure 2.4.5.1 Add Rating, Update Rating

### 2.4.6 Suggest Location

![image](https://user-images.githubusercontent.com/57957472/210412110-78e5a6a8-b52d-43d9-af8c-533e0deb90ce.png)
> Figure 2.4.6.1 Suggest Location

### 2.4.7 Check Location Suggestion

![image](https://user-images.githubusercontent.com/57957472/210431664-ac095e14-fde6-42b0-a240-d99ae87c8da8.png)
> Figure 2.4.7.1 Check Location Suggestion

### 2.4.8 Add Location

![image](https://user-images.githubusercontent.com/57957472/210591009-1373ee47-c0f9-46bd-8498-75a5fbb6678c.png)
> Figure 2.4.8.1 Add Location

### 2.4.9 Search Location

![image](https://user-images.githubusercontent.com/57957472/210678306-a8924132-2a5e-4fd1-8bbf-17f71291943c.png)
> Figure 2.4.9.1 Add Location

##  2.5 User Interface Design
### 2.5.1 Sign-in Page

![1](https://user-images.githubusercontent.com/101476251/210653881-5a75f11c-feff-4e87-ab17-89d8d6868d81.JPG)

### 2.5.2 Sign up Page
![2](https://user-images.githubusercontent.com/101476251/210654012-b223263e-07be-45c7-b859-55e00a4344c2.JPG)

### 2.5.3 Authentication Page
![3](https://user-images.githubusercontent.com/101476251/210654416-99ce468a-7c89-4954-9ed4-b50ee7ac6001.JPG)

### 2.5.4 General Map Page
![4](https://user-images.githubusercontent.com/101476251/210654558-4ce3383f-36b6-4682-9ede-f084df59f075.JPG)

### 2.5.5 Choose Facilities Page
![5](https://user-images.githubusercontent.com/101476251/210654643-6a22be7a-605b-466c-9307-0c0e0a762181.JPG)

### 2.5.6 Choose Trip Mode Page
![6](https://user-images.githubusercontent.com/101476251/210654699-0d85a654-c9e4-41b6-bf5c-162d3cd8682b.JPG)

### 2.5.7 Route Page
![7](https://user-images.githubusercontent.com/101476251/210654802-75bdd2f3-c36a-4331-ae1d-8dc7d2e3bb0b.JPG)

### 2.5.8 Rating Page
![8](https://user-images.githubusercontent.com/101476251/210654863-9413d0cc-e363-4787-a99f-1595f1f20f0c.JPG)

***
![toplu1](https://user-images.githubusercontent.com/101476251/210654887-d865e9be-f4df-421f-aca5-fabd3df8081a.JPG)

![toplu2](https://user-images.githubusercontent.com/101476251/210654897-92e50f04-71e6-4ba8-88ce-30896746f5e5.JPG)
![toplu3](https://user-images.githubusercontent.com/101476251/210654920-8616ba3d-814a-4736-91bc-a3b10c23a1d4.JPG)
