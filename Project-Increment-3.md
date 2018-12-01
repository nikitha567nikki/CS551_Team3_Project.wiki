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

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_2/ASE_PROJECT/ClassDiagram.PNG)

**Activity Diagram**

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_2/ASE_PROJECT/Activity%20Diagram.PNG)

# Testing
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_1/testcase.JPG) 
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/Testcase1.PNG)

# Implementation:
Created application in Web Storm which has login page and registration page where user can register to use the services provided in the application.User can upload images of the disease(lab,X ray) reports and prescription. The text from prescription is extracted and stored in firebase as meta data. QR code is set to the metadata. User can access information based on the meta data. Implemented search functionality to filter data based on the searched key word. Displayed near by Hospitals.Added my uploads to User Profile.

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

# Code Snippets:
## MyUploads:
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/myuploads.JPG)

## Near By Hospitals:
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/hosp%20code.JPG)

## Session timeout in various pages:
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/OAuthmain.png)



![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/OAuthloggedin.png)



![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/contactsession.png)



![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/homesession.png)



![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/contentsession.png)

## Session Code
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/codesession.png)

### Project Management: Implementation Status Report: Work Completed:

Update the contact page with the contact details. Uploaded images to the Fire base database with the metadata.The meta data is extracted from the images using the Tesseract api. The data we are getting from the tesseract api are stored in the QR Code.Once the user scans the code he will get the required data. Implemented the search functionality to retrieve data based on the keywords. Displayed near by Hospitals. Added my uploads to User Profile.

### Work Completed:
Displayed nearby Hospitals
Added my Uploads to User Profile
Oauth Session Logout
Re-Login

### Responsibility and Time Taken: 
* Sirisha –Added My Uploads to the User Profile, UI Modifications
* Nikitha - Displayed nearby Hospitals using Four Square API, UI Modifications
* Rajeshwari, Vineeth - OAuth logout , Session OAuth logout

### Zen Hub:
**Story Board:**
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_2/ASE_PROJECT/Zenhub.PNG)

### Sprint Burndown Chart
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/session/burndown.PNG)

### Reference:

* https://www.w3schools.com/
* https://developers.google.com/identity/sign-in/web/sign-in 
