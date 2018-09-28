**Project**: CONTENT DATA MANEGEMENT SYSTEM 
__________________________________________________________________________________________________________________________
**Team-3**

* SIRISHA RELLA - 43
* RAJESHWARI CHOLLETI – 08
* NIKITHA PATEEL -39 
* VINEETH DUDIPALLI – 11
__________________________________________________________________________________________________________________________
## **Project goal:**
The main goal of the project is to facilitate the user work in creating, searching and retrieving the image collections based on metadata, author and category.

### **Motivation**:
We have friends who gets panicked when they get some allergy/infection and they are not aware how critical it is.  To overcome this problem and to ease the peoples lives by providing digital information we have come up with this idea. The project comprises of different kind of health data. 

### **Significance**:
Following are the key benefits of the application:
1.	This application can be used by non-technical minds and can be accessible from anywhere.
2.	It can be used by any size of business associations.
3.	It is an open source project.
4.	It has collaboration environment for content sharing.

### **Objective**:
Developing an open source application that ease the users work in digital data lifecycle management. 

### **First Increment Report**:
1.Login and Registration Page , where the user creates an account.There is also a provision for OAuth login. This information is stored in Firebase Database.

2.User will be prompted to upload an image from his local system. This image is the stored in database.

### **Implementation**:
Created a project in WebStorm where user can login and Register to use the application. We also made use of Google API to ease the login process. User can upload images from his local system into the database. We made use of Google Firebase.

### **Architecture Diagrams:**

Class Diagram

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/Class%20Diagram.png)

Sequence Diagram

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/Sequence%20Diagram.png)

Architecture Diagram

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/Architecture1.png) 

### **Google Firebase**:
We used Firebase database for our project work. We are using this to store the user information and to store images uploaded by the user. Initially we have created a project in the Firebase account and generated the API key and credentials.


![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/firebaseAPIKey.PNG)

### **Login Page**:
Here user can register to create an account. 


![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/RegPage.PNG)




If already registered he can directly login to his account.


![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/LoginPage.PNG)
![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/AfterloginPage.PNG)




The user information is stored in the Google Firebase database


![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/firebaseRegData.PNG)




Code snippets for the page.


![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/firebaseRegDetails.PNG)
![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/firbaseValidationCheck.PNG)



### **Home Page**
Once done with registration the user is redirected to home page where he can upload the image form his local system.


![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/HomePage.PNG)


This image will be stored in the Firebase Storage.


![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/firebaseImageStorage_2.PNG)



Code Snippet for uploading the image to the Firebase storage.


![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/firebaseImgStorage.PNG)

### **Zen Hub**

Story Board

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/zen1.PNG)

### **Burndown Chart**

![](https://github.com/RajeshwariCh/CS-5551_Team3_Project/blob/master/Screenshots/burn.PNG)

### **Reference**

www.stackoverflow.com

www.youtube.com

www.google.com






