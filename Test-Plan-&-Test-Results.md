# 1. Introduction
## 1.1. Version Control

## 1.2. Overview
The purpose of this test plan is to establish a structured approach for conducting tests on the Smart Trip application. It serves as a reference for team members, outlining which features will be tested or omitted, as well as providing details on planned test cases, workflows, and testing methods.

## 1.3. Scope
This test plan document includes test cases for Sign-Up, Log-In, Allowing Camera, Photo Library, Location, Ranking, Reviewing (Making and Showing Review), Navigation (Checking Location), Filtering, and Listing Facilities. This document will go over each of these functions in depth. The test requirements, test scenarios, and how tests will be passed or failed, and test scenarios are also explained in this document. The document's goal is to clarify what should be tested and how test cases should be executed.

## 1.4. Glossary

# 2. Features to be tested

## 2.1 Open Page (OP)

This is the page that the user will encounter when entering the application for the first time. This page is the page where the user will log in or be directed to the sign-up screen if s/he is not registered.

## 2.2 Login (LI)

Users enter their email and password. After clicking the log-in button, it redirects to the homepage.

## 2.3 Sign Up (SU)

Users who want to register for the application enter their username, email, and password. Then the user presses the register button and the profile is created successfully after this process.

## 2.4 Add Rating (AR)

Users rate the facilities out of 5 stars. These scores are kept and updated by taking their averages.

## 2.5 Do Filtering (DF)

It includes the features that the user wants to be in the location they go to (shopping mall, babysitting place, disabled toilet, etc.). The user clicks on the desired filtering feature or features and selects the save button. The eligible ones are then listed.

## 2.6 Add Review (AR)

Users review the facility they have visited by clicking the review section.

## 2.7 Show Reviews and Ratings (SR)

The reviews and ratings can be accessed by clicking the show reviews button.

## 2.8 Allow Location (AL)

App must access user location. Users allows application to use location services. This can be undone in settings page.

## 2.9 Check Location (CL)

Location of user must be viewable and consistent on the map.

## 2.10 Allow Camera (AC)

The application can access its camera and photo gallery depending on the user's request. This can be reverted from the settings page.

## 2.11 Profile Setup (PS)

Users can change their profile photo and can log out from the profile setup page.

## 2.13 Home Page (HP)

Homepage includes the main functionalities in the program. Viewing map, searching facility, routing, writing reviews/rating and profile setup button are functionalities of the home page.

# 3. Features not to be tested

# 4. Pass/Fail Criteria

## 4.1. Exit Criteria
In this document, “H” refers to the Highest priority, and “M” refers to the Medium priority. If all the High (also called “H”) and Medium (also called “M”) priority cases are passed the product is considered to be successful. 

# 5.Test Cases

## 5.1 Open Page
![openPage](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/79934790/9a4316b9-4565-4abe-86e3-aa3bac509446)

## 5.2 Login Part
![loginPart](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/79934790/98281874-bf20-40ba-bc7a-8244e23a7ceb)

## 5.3 Sign Up
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/57957472/d4c489d3-67b3-4324-9792-9d34b35cb79a)

## 5.4 Home Page
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/57957472/2eedbaa4-48e6-4c2e-9c44-bd95194faec9)

# 6.Detailed Test Cases

## 6.1 OP.US.01
![opus01](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/79934790/a230770d-8e4e-4fab-8ccd-ef7450f345ae)

## 6.2 OP.US.02
![opus02](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/79934790/899b6f2a-c30b-4b4e-9a50-a50fce206636)

## 6.3 LG.US.01
![lgus01](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/79934790/1de0fd09-86e0-45ad-a203-4b15e255399d)

## 6.4 LG.US.02
![lgus02](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/79934790/74d0a915-2c65-42af-8db7-c2e3848a1a0d)

## 6.5 LG.US.03
![lgus03](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/79934790/b0d5fae8-4f31-4f32-9a83-fcc81ad48ccf)

## 6.6 LG.US.04
![lgus04](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/79934790/d155a4ff-e7fc-4469-be9c-bfc4a8c4fe45)

## 6.7 LG.US.05
![lgus05](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/79934790/56a3a281-34db-4ea7-b4d4-ae773f363412)

## 6.8 LG.US.06
![lgus06](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/79934790/e7d1ec1d-d63a-4632-b9d8-5f6981001c0c)

## 6.9 RS.AR.01
![image](https://user-images.githubusercontent.com/110225035/230508414-7c33e140-9525-45fe-860a-8fbe513e9c33.png)

## 6.10 RS.SR.01
![image](https://user-images.githubusercontent.com/110225035/230506010-f884da36-5da0-411d-9c3d-614e320567f3.png)

## 6.11 RS.DF.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/57957472/cb974baa-e422-4c8e-b8d4-163c99a6b0bd)

## 6.12 RS.DR.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/57957472/11d21c56-3a39-471c-9df9-4b52bd3651f4)

## 6.13 RS.AL.01
![image](https://user-images.githubusercontent.com/57957472/233717875-fbf2342e-36b4-42dd-b84c-0ebb475ad1a3.png)

## 6.14 RS.CL.01
![image](https://user-images.githubusercontent.com/57957472/233719161-d6d014d6-820c-4509-a68f-f11950170a62.png)

## 6.15 SU.SU.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/57957472/7d851634-e6bb-4b73-973e-16493eebbbdc)

## 6.16 PS.PS.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/57957472/460aa54e-0992-4894-a5b5-8d171eff1668)

## 6.17 HP.FT.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/57957472/e6fa386f-a5cb-4fbd-8a7c-b4583c03b643)

# 7. Test Results
## 7.1 Individual Test Results

## 7.2 Summary Of Test Results

## 7.3 Exit Criteria

