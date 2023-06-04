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

> 2.5 Database Design

> 2.6 User Interface Design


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
![class_diagram](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/928f5e74-5589-4f40-9caf-9c9b589c3940)

> Figure 2.1.1 Class Diagram

## 2.2 Data Flow Diagram

![data_flow](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/a5fea869-85b0-44f7-a0bf-bd34363a4d88)

> Figure 2.2.1 Data Flow Diagram

##  2.3 Activity Diagrams

### 2.3.1 Sign Up 

![signup](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/79934790/5cbc4b9f-f648-47d8-810d-db05c72325d0)
> Figure 2.3.1.1 Sign up

### 2.3.2 Login

![login](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/79934790/5d7b74d0-e052-49b7-a869-d2a5d8a131ae)
> Figure 2.3.2.1 Login, Authentication

### 2.2.3 Start Trip

![startTrip](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/79934790/2743160b-9285-496b-9b31-7a3adf960a84)
> Figure 2.3.3.1 Enable Location, Start Trip

### 2.3.4 Add Rating

![addRating-updateRating](https://user-images.githubusercontent.com/79934790/210092535-57781d4f-0184-4ad0-9b1b-6f3fb160ad7d.PNG)
> Figure 2.3.4.1 Add Rating, Update Rating

### 2.3.5 Add Location

![addLocation](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/79934790/0c132a5d-9265-431f-8c7a-5510e5ec5878)
> Figure 2.3.5.1 Add Location

### 2.3.6 Search Location

![searchLocation](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/79934790/d893482f-72a8-43d2-bf34-b866caaf5741)
> Figure 2.2.6.1 Search Location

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

## 2.5 Database Design

### 2.5.1 AWS Overview
While considering the choice of a database solution for our application, it is crucial for us to evaluate various factors to ensure optimal performance, scalability, and ease of management. In the case of our application, AWS DynamoDB emerges as a compelling choice due to its unique features and benefits considering all the options.

AWS DynamoDB is a fully managed NoSQL database service provided by Amazon Web Services (AWS). It offers a highly scalable, flexible, and performant solution for storing and retrieving data. Here are the reasons why DynamoDB is a favorable option for our application:

Scalability: DynamoDB is designed to scale effortlessly. It can handle massive workloads and accommodate sudden spikes in traffic without compromising performance. As our application grows in terms of user base and data volume, DynamoDB can seamlessly scale to meet the demands, ensuring uninterrupted service availability.

Performance: DynamoDB delivers exceptional performance with low-latency access to data. It employs distributed architecture and automatically manages data partitioning and load balancing behind the scenes. This distributed nature allows for high throughput and fast response times, enabling our application to deliver a smooth and responsive user experience.

Fully Managed Service: DynamoDB eliminates the burden of database administration and infrastructure management. AWS takes care of all operational aspects such as provisioning, configuration, security, backups, and maintenance. This frees up our development team to focus on application logic and functionality rather than dealing with database management tasks.

Flexible Data Model: DynamoDB's NoSQL nature provides flexibility in data modeling. It allows us to store and access data in a schema-less manner, accommodating evolving application requirements and varying data structures. This flexibility enables us to adapt and iterate on our data model as our application will evolve over time.

Global Distribution and High Availability: DynamoDB supports multi-region replication, allowing us to replicate data across different geographic regions. This enables us to provide low-latency access to our users around the world and enhances the overall performance and reliability of our application. Additionally, DynamoDB's built-in redundancy and data replication across multiple availability zones within a region ensure high availability and data durability.

Security: DynamoDB offers robust security features to protect our data. It supports encryption at rest and in transit, allowing us to maintain data confidentiality. With fine-grained access control through AWS Identity and Access Management (IAM), we can enforce data access policies and limit privileges to authorized entities. DynamoDB is also compliant with various industry regulations, helping us meet data privacy and compliance requirements.

Integration with AWS Ecosystem: DynamoDB seamlessly integrates with other AWS services, forming a powerful ecosystem for building scalable and efficient applications. Integration with services like AWS Lambda enables us to create serverless architectures, where we can trigger application logic based on data changes in DynamoDB. This synergy allows us to leverage AWS's vast array of services to build comprehensive and efficient solutions.


### 2.5.2 Database Table

In Amazon Web Services (AWS), a DynamoDB table is a core component of the fully managed NoSQL database service. It stores data as items, each uniquely identified by a primary key consisting of a partition key and an optional sort key. Tables are schema-less and can handle any amount of data with fast and predictable performance. The ID refers to the primary key attribute(s) that uniquely identify items within the table. It is used to access and manage individual items, allowing efficient querying and data retrieval. DynamoDB also provides options for secondary indexes, allowing additional querying flexibility. We are recording users and facilities in one table in our application.

![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/57957472/2c465266-ec3f-4033-a221-d6ace8abb8d7)
> Figure : Smart Trip Application DynamoDB(AWS) Database Table

### 2.5.3 Conclusion
Overall, AWS DynamoDB was an optimal choice for us because it offers a highly scalable, flexible, and fully managed NoSQL database service with strong performance, global availability, security, and seamless integration with other AWS services. These factors make it an optimal choice for building our app that requires high scalability, low latency, and flexible data models while minimizing operational overhead.


##  2.6 User Interface Design
### 2.6.1 Home Page
![home](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/bd332c12-d4ac-4c49-ae4c-dedcac7f390e)


### 2.6.2 Sign up Page
![sign_up](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/07f54ae3-1c59-43de-acff-2f10a1865dd3)



### 2.6.3 Login Page
![login](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/7103fd4d-06f0-4d79-8c5c-27337324fe44)



### 2.6.4 General Map Page
![map](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/b108ddd8-839d-42b1-bcfc-0fdd599a4d32)


### 2.6.5 Choose Facilities Page
![near](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/13603900-b159-4f04-8f0d-787afc1aeb84)
![filter](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/0842c1aa-88a3-474b-867e-2f38008131d8)




### 2.6.6 Search Page
![avm](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/71767fcb-c55a-4716-8e88-836dca43f96f)
![armada](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/e956c585-700d-4ca7-9047-ebfd2650756d)

### 2.6.7 Profile Setup Page
![profile](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/5e434782-8bf1-4b8d-9244-f1d44859bd54)


### 2.6.8 Choose Trip Mode Page
![trip](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/b5ca1dc2-ae6b-46fe-93a7-3bfd8876969f)



### 2.6.9 Rating && Comment Page
![rating comment](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/101476251/81bdc330-b887-43d6-a173-5d15c67fab93)



***

