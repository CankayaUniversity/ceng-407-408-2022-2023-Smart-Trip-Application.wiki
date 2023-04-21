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

## 2.2 Log In (LI)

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

# 3. Features not to be tested

# 4. Pass/Fail Criteria

## 4.1. Exit Criteria
In this document, “H” refers to the Highest priority, and “M” refers to the Medium priority. If all the High (also called “H”) and Medium (also called “M”) priority cases are passed the product is considered to be successful. 

# 5.Test Cases

## 5.1 Login Part
![loginpart](https://user-images.githubusercontent.com/79934790/233726805-13e515bb-71dc-4dfe-8079-dad63d2f89c9.PNG)

# 6.Detailed Test Cases

## 6.1 LG.US.01
![forgotpassword](https://user-images.githubusercontent.com/79934790/233726821-aa2d501a-0739-4752-9283-c7cc64b1f6bf.PNG)

## 6._ RS.AR.01
![image](https://user-images.githubusercontent.com/110225035/230508414-7c33e140-9525-45fe-860a-8fbe513e9c33.png)

## 6._ RS.SR.01
![image](https://user-images.githubusercontent.com/110225035/230506010-f884da36-5da0-411d-9c3d-614e320567f3.png)

## 6._ RS.DF.01
![Capture](https://user-images.githubusercontent.com/101476251/230518114-db882818-3369-46df-8e4c-d9251aaa3d27.JPG)

## 6._ RS.DR.01
![Capture2](https://user-images.githubusercontent.com/101476251/230732218-b373abc5-e10e-4ddf-a644-9f32529796c5.JPG)

## 6._ RS.AL.01
![image](https://user-images.githubusercontent.com/57957472/233717875-fbf2342e-36b4-42dd-b84c-0ebb475ad1a3.png)

## 6._ RS.CL.01
![image](https://user-images.githubusercontent.com/57957472/233719161-d6d014d6-820c-4509-a68f-f11950170a62.png)

