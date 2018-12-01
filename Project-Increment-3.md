## HEALTHCARE CONTENT DATA MANAGEMENT SYSTEM 
__________________________________________________________________________________________________________________________
**Team-3**

* SIRISHA RELLA - 43
* RAJESHWARI CHOLLETI – 08
* NIKITHA PATEEL -39 
* VINEETH DUDIPALLI – 11
__________________________________________________________________________________________________________________________
## **Project goal:**
The main goal of the project is to facilitate the user to access the information related to any of the diagnosis.User can also upload images with meta data. User can search based on the key words and get the data of the disease accordingly.This will help the user to know the information of disease.

### **Objective**:
Developing an open source application that ease the users work in digital data life cycle management. Below are the system Features:
* User can register and then login to the application.
* User can login through oAuth.
* User will be able to upload the images with meta data.
* The meta data includes Prescription,Laboratory Reports,billing information(Cost of diagnosis).
* User can also perform search operation based on the keywords in the meta data. 

### **Significance:**
Following are the key benefits of the application:

This application can be used by non-technical minds and can be accessed from anywhere.
It can be used by any size of business associations.
It is an open source project.
It has collaboration environment for content sharing.

# Third Increment Report:

### Existing Services/REST API : 
* Tesseract API
* Bar Code API
* Four Square API
* Google oAuth

# Detail Design of Features

### Architecture Diagrams:

**Class Diagram**

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/ASE%20Project%20image3.png)

**Activity Diagram**

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/ASE%20project%20image1.png)

# Testing
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/test%20cases.png)

# Implementation:
Created application in Web Storm which has login page and registration page where user can register to use the services provided in the application.User can upload images of the disease(lab,X ray) reports and prescription. The text from prescription is extracted and stored in firebase as meta data. QR code is set to the metadata. User can access information based on the meta data. Implemented search functionality to filter data based on the searched key word. Displayed near by Hospitals.Added my uploads to User Profile.
After the user logs out of application, the user is signed out of application OAuth but not from the actual gmail and when session out occurs the same thing occurs. All this are tested when end user logged in via OAuth.   

## Output:
## Near By Hospitals:

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/Hospitals.JPG)

## My Uploads:
## Profile 1:

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/rella%20uploads.JPG)

## Profile 2:

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/sai%20uploads.JPG)

## Content Page:
Displaying the content of all users

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/content.JPG)

## Home Page:
To Upload the images and meta data

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/home.JPG)

## Profile Info:

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/rella%20profile.JPG)

## Contact Page:

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/contact.JPG)

## Login Page:
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/Login.JPG)

## OAuth
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/OAuth%20login%20updated.png)

## OAuth Loggedin
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/OAuth%20LoggedIn.PNG)

## Session timeout in various pages:
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/session%20timeout%201%20updated.png)

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/session%20timeout%202%20updated.png)

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/session%20timeout%203%20updated.png)

# Code Snippets:
## MyUploads:
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/myuploads.JPG)

## Near By Hospitals:
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/hosp%20code.JPG)

## OAuth Logout
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/OAuth%20Logout%20snippet.PNG)


## OAuth Session Logout 
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/OAuth%20Session%20Logout%20snippet.PNG)

### Project Management: Implementation Status Report: 
### Work Completed:
* Displayed nearby Hospitals
* Added my Uploads to User Profile
* Oauth Session Logout
* OAuth Logout

### Responsibility and Time Taken: 
* Sirisha –Added My Uploads to the User Profile, UI Modifications
* Nikitha - Displayed nearby Hospitals using Four Square API, UI Modifications, WIKI
* Rajeshwari, Vineeth - OAuth logout , Session OAuth logout, WIKI

### Zen Hub:
**Story Board:**
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/story%20board.PNG)

### Sprint Burndown Chart
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/burndown%20chart.PNG)

### Reference:

* https://www.w3schools.com/
* https://developers.google.com/identity/sign-in/web/sign-in 
