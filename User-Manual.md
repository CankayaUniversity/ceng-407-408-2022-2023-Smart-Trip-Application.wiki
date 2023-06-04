1. [USER MANUAL](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/wiki/User-Manual#1-user-manual)

> [Getting Started](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/wiki/User-Manual#getting-started)

> > 1.1 [Home Page](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/wiki/User-Manual#step-1-home-page)

> > 1.2 [Sign Up](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/wiki/User-Manual#step-2-sign-up)

> > 1.3 [Login](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/wiki/User-Manual#step-3-login)

> > 1.4 [Map](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/wiki/User-Manual#step-4-map)

> > 1.5 [Search Facility](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/wiki/User-Manual#step-5-search-facility)

> > 1.6 [Select Facility](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/wiki/User-Manual#step-6-facility-details-page)

> > 1.7 [Rate and Review the Facility](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/wiki/User-Manual#step-7-rate-and-review-the-facility)

> > 1.8 [Filter Facilities](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/wiki/User-Manual#step-7-rate-and-review-the-facility)

> > 1.9 [Profile Setup Page](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/wiki/User-Manual#step-9-profile-setup-page)

> > 1.10 [Navigation](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/wiki/User-Manual#step-10-navigation)

***

# 1 USER MANUAL

## Getting Started

### Technology
* Ionic Framework – A framework for building native apps using Ionic Angular
* Node.js – for the frontend
* Java 11 – for the backend
* Micronaut - for the java

### Project Stucture

* File -> Project Structure -> Modules -> + -> Import Module -> Select backend folder -> Import module from external model -> Select Gradle -> Finish
* File -> Project Structure -> Modules -> + -> Import Module -> Select frontend folder -> Create module from existing sources -> Next -> Next -> Finish
* File -> Project Structure -> Project -> Select Project SDK as Java 11
* File -> Project Structure -> SDKs -> Select 11

### Build Setup

`$ npm install -g @ionic/cli #to install ionic`

### Use this if you cannot start the application using IDE

`$ ionic serve  #reload at localhost:4200`

### If necessary, do not forget to update these dependencies below

`$ npm i ngx-star-rating –force`

`$ npm install --save @ionic-native/geolocation –force`

`$ ./gradlew shadowJar`

***


## Step-1: Home Page
If the user is not registered with the application, they click on the sign up page, and if they are registered, they press on the login page button to go to the relevant page.

![Web capture_1-6-2023_3472_localhost](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/cf96d67b-090e-4b45-aa83-bc018f678b05)


## Step-2: Sign Up
The user is directed to this page after clicking the sign up button on the home page. After filling in the required information from the user, the user presses the finalize button and now has an account. The user registers to the system by entering their username, e-mail and password information. If the user wishes, they will be able to log into the system with their Google account. They can also access the login page from this page if they have an account.

![sign up](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/b72a5797-388c-4d30-b920-da0ec4c2f8d7)


## Step-3: Login
On this page, if the user has a Smart Trip account that s/he has created before, s/he can log in by pressing the login button. If no mail or password is entered yet, an error is given that it must be filled.

![Web capture_1-6-2023_34711_localhost](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/fd55e393-4a56-4318-b117-5fc480dfcccf)

## Step-4: Map
From this page where the user has seen the Google Maps map, they will be able to see and use the filtering, navigation, profile setup and search bar.

![tab2](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/40e18a5d-ffdd-4364-832a-534f7c069d5d)

## Step-5: Search Facility
After the user writes the location to the search bar with the keyboard, he or she will see the facilities (toilet and shopping mall) within 1 km of this location.

![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/548ffd59-6c96-42b7-906e-4450cc94705e)

## Step-5: Select Facility
A marker is created by pressing one of the facilities listed as a result of the search and selecting it. The user can clearly see where the facility location is. After that, the user presses on the marker, making sure to select the location she wants to go and rate. 

![Screenshot 2023-06-01 040053](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/47370059-c660-45b0-bd0a-7e4d173f7daa)

## Step-6: Facility Details Page

On this page, the user can scroll up and down to see the comments, how many average ratings they have and what content they have according to their needs (toilet, disabled, baby care, mosque)

![Web capture_1-6-2023_161651_localhost](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/7e29c141-ea70-4199-a0f8-d1b9b5912016)

## Step-7: Rate and Review the Facility

The user, by scrolling up and down, selects the closest comments from the comments defined by default in the system, adds his/her comment, by pressing the number of stars that he/she wants to give out of 5 stars, he/she can update his/her information by selecting the rates and the features (toilet, disabled, baby care, mosque) of the disaster he/she wants to rate.

![Web capture_1-6-2023_32541_localhost](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/eee4bf62-ecae-453f-bb99-39f40f5a12e3)


## Step-8: Filter Facilities

According to the needs of toilet, disabled, baby care and mosque, the user sees the facilities that have these features as a list in the menu that will come from the side, by choosing from the buttons, and selects that location by clicking. In addition, the user, by pressing the show closest button, sees the facilities near his/her own as listed and makes the selection from the menu that will appear under the search bar.

![Web capture_2-6-2023_3936_localhost](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/3ea78530-9f7e-4172-8c9e-cac7ec6c380a)

![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/0644f6ea-cc06-4864-9740-e67ccbc38b0c)


## Step-9: Profile Setup Page

By pressing the change avatar button, the user will be able to select the photo that comes randomly from the 5 photos registered in the system as the profile photo. By pressing the Confirm button, the user ensures that the change they have made is saved. The user logs out of the system by pressing the Logout button.

![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/bff40c40-25db-4a1b-b5c4-bc20abcf75dd)

## Step-10: Navigation

When the user presses the navigation button in the middle of the submenu of the Map page, if the location has not been selected yet, the error message will appear as in the first picture, and if the user has chosen, the selected location information is sent to Google Map and Start Trip, that is, navigation starts.

![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/72d36655-d559-409d-8fc7-302df2a3fb7f)
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/c3dee732-bcc3-4894-9934-fb937f777458)
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Smart-Trip-Application/assets/110225035/88c43fd5-9b1f-426e-85c3-f6055cc97825)

