## HEALTHCARE CONTENT DATA MANAGEMENT SYSTEM 
__________________________________________________________________________________________________________________________
**Team-3**

* SIRISHA RELLA - 43
* RAJESHWARI CHOLLETI – 08
* NIKITHA PATEEL -39 
* VINEETH DUDIPALLI – 11
__________________________________________________________________________________________________________________________
## **Project goal:**
The main goal of the project is to facilitate the user to access the information related to any of the diagnosis.User can also upload images with meta data. User can search based on the key words and get the data of the disease accordingly.This will help the user to know the information of disease and the cost of diagnosis.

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

# Second Increment Report:

### Existing Services/REST API : 
* Tesseract API
* Bar Code API


# Detail Design of Features

### Architecture Diagrams:

**Class Diagram**

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_2/ASE_PROJECT/ClassDiagram.PNG)

**Activity Diagram**

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_2/ASE_PROJECT/Activity%20Diagram.PNG)

# Testing
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_1/testcase.JPG) 

# Implementation:
Created application in Web Storm which has login page and registration page where user can register to use the services provided in the application.User can upload images of the disease(lab,X ray) reports and prescription. The text from prescription is extracted and stored in firebase as meta data. QR code is set to the metadata. User can access information based on the meta data. Implemented search functionality to filter data based on the searched key word.

### Fire base Storage of Images with Meta Data:
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_2/ASE_PROJECT/Firebase.PNG)

### Tesseract APIfor OCR:
Extracted the text in the images and stored it in the Firebase data base

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_2/ASE_PROJECT/TestCases.PNG)

### Profile Info:

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_2/ASE_PROJECT/Profile%20info.PNG)

### Contact Page:

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_2/ASE_PROJECT/ContactInfo.png)

### QR Code API:

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_2/ASE_PROJECT/Content.PNG)

### Code Snippets:
### Tessract API to extract text from images and storing in the firebase:
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_2/ASE_PROJECT/Tesseract.PNG)

### Extracting images from firebase and displaying it in the Home Page:
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_2/ASE_PROJECT/Firebase_Retrival.PNG)

### Search and Bar Code API:

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_2/ASE_PROJECT/Search%20and%20Bar%20Code.PNG) 

### Project Management: Implementation Status Report: Work Completed:

Update the contact page with the contact details. Uploaded images to the Fire base database with the metadata.The meta data is extracted from the images using the Tesseract api. The data we are getting from the tesseract api are stored in the QR Code.Once the user scans the code he will get the required data. Implemented the search functionality to retrieve data based on the keywords.

### Work Completed:
Firebase data base to store images with metadata.
Metadata is extracted from the images using Tesseract API.
Implemented the search functionality so that user can retrieve details based on the key words.

### Responsibility and Time Taken: 
* Sirisha – Retrieval of images from firebase storage and displayed it in the front end. Profile info using local storage and contact page
* Nikitha -Extracted Meta data form the images using tesseract api and stored it in the firebase database,Documentation
* Rajeshwari – Implemented QR Code API for Meta Data
* Vineeth - Search API and Session timeout,UML Diagrams

### Work To be Completed:
* Clarifie API for Organ Recognition.
* Four Square API to get nearest hospitals. 

### Zen Hub:
**Story Board:**
![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_2/ASE_PROJECT/Zenhub.PNG)

### Sprint Burndown Chart

![](https://github.com/srnk2/CS551_Team3_Project/blob/master/ASE_Project_Increment_2/ASE_PROJECT/Burndown%20Report.PNG)

### Reference:

* https://www.youtube.com/watch?v=F6UWb9FNnj4
* https://firebase.google.com/docs/web/setup?authuser=0
* https://github.com/naptha/tesseract.js#tesseractjs
* https://www.w3schools.com/







