# **Project**: HEALTHCARE CONTENT DATA MANAGEMENT SYSTEM 
__________________________________________________________________________________________________________________________
**Team-3**

* SIRISHA RELLA - 43
* RAJESHWARI CHOLLETI – 08
* NIKITHA PATEEL -39 
* VINEETH DUDIPALLI – 11
__________________________________________________________________________________________________________________________
## **Project goal:**
The main goal of the project is to facilitate the user to access the information related to any of the diagnosis.User can also upload images with meta data.This will help the user to know the information of disease and the cost of diagnosis.

### **Motivation**:
We have friends who gets panicked when they get some allergy/infection and they are not aware how critical it is.  To overcome this problem and to ease the peoples lives by providing digital information we have come up with this idea. The project comprises of different kind of health data. 

### **Significance**:
Following are the key benefits of the application:
1.	This application can be used by non-technical minds and can be accessed from anywhere.
2.	It can be used by any size of business associations.
3.	It is an open source project.
4.	It has collaboration environment for content sharing.

### **Objective**:
Developing an open source application that ease the users work in digital data life cycle management. Below are the system Features:
* User can register and then login to the application.
* User can login through oAuth.
* User will be able to upload the images with meta data.
* The meta data includes Prescription,Laboratory Reports,billing information(Cost of diagnosis).

#First Increment Report:

### Existing Services/REST API : 
* Fire base AP
* REST API for Registration and Login

# Detail Design of Features

### Architecture Diagrams:

**Class Diagram**

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/Class%20Diagram.png)

**Sequence Diagram**

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/Sequence%20Diagram.png)

**Architecture Diagram**

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/Architecture1.png) 

#Testing
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_1/testcase.JPG) 

# Implementation:
Created application in Web Storm which has login page and registration page where user can register to use the services provided in the application.User can upload images with metadata.

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/firebaseAPIKey.PNG)

# Code Snippet:
### Firebase API for storing registration data.

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/firebaseRegDetails.PNG)

### Firebase API for authentication.

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/firbaseValidationCheck.PNG)

### Firebase API to store images

![]https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/firebaseImgStorage.PNG


###Registration Page:

If the user is new to the application or never used the application he should register using registration page or user can login using Google account

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/RegPage.PNG)

If user has an account he can login with valid credentials

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/LoginPage.PNG)

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/AfterloginPage.PNG)

### Home Page:
After Login user will be redirected to the Home page.

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/HomePage.PNG)

###Firebase Database:

It is used to store the user information to validate the login Credentials.
![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/firebaseRegData.PNG)

###Firebase Storage:

It is used to store the images.

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/firebaseImageStorage_2.PNG)

### Project Management: Implementation Status Report: Work Completed:

Login Page – Login Page is the first page of the application where user will be able to login with his username and password and if the user is new to the application he can register with registration page or he can login using Google.
The data of the user is stored in the Fire base database. The images which are uploaded by the user are stored in the Fire base Storage.

### Work Completed:
Implemented Registration and Login Page. 
Fire base database to store user data 
Fire base Storage to store images. 

### Responsibility and Time Taken: 
* Sirisha – Front End Design,Uploading user details in to Fire base database, (3 days)
* Nikitha - Uploading Images in Fire base Storage  (3 days) 
* Rajeshwari – oAuth Login and Design Documentation ,Research on APIs(3 days)
* Vineeth -Registration,Home Page and Login(3 days)

### Work To be Completed:
Meta data should be added to the uploaded images.
API that pulls details from the images(prescription).
Search functionality that displays images based on the search criteria. 

###Zen Hub:
**Story Board:**

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/zen1.PNG)

###Sprint Burndown Chart

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/burn.PNG)

###Reference:

* https://www.youtube.com/watch?v=F6UWb9FNnj4
* https://firebase.google.com/docs/web/setup?authuser=0
* https://www.w3schools.com/







