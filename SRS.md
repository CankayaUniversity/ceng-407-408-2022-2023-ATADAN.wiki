# 1. Software Requirements Specification
## 1.1 Introduction
We are making an application for the analysis and detection of herbal diseases. We will create leaf-based plant recognition system and disease recognition system with image recognition and machine learning models. Although there are applications configured for this purpose in the market, we want to add different and additional functions to it. While doing this, we will stay in one-on-one communication with potential users and take their needs as a basis. We also want to make this accessible and easy-to-use for farmers and people at all levels, who are involved with plants. 
### 1.1.1 Purpose
AtadanSRS is a document created to give a detailed description of the requirements for the "ATADAN (Smart Advisor for Smart Agriculture)" project. In addition to defining the purpose, this document will provide information about interfaces and system restrictions. A comprehensive description of the project to be developed will be made. Therefore, this document will guide the development process. 
### 1.1.2 Scope of Project
Plants have different kinds of diseases just like humans. If the people who take care of the plants do not have the necessary information, the diseases can spread among the plants and progress to a point where they cannot be treated. It is important to detect these diseases early, because the earlier they are detected, the faster the treatment process and at the same time, thanks to early diagnosis, the disease that develops in the plant prevents the transmission of the disease to other plants around it. 

The application we have developed helps people dealing with plants in any field to reach the information they need about plant diseases. Its main purpose is to reduce and correct plant diseases as much as possible. The uploaded plant photos will be scanned in detail and compared with the data in the hands of the application, the correct determination will be reached. The use of the application by more people will increase the amount of data owned, and thus the consistency of the determinations will be more. 

Thanks to the mobile application of Atadan, those who need it can be easily accessed. It is practical and easy to use and does not give the user any trouble. It only needs a photograph to reach the necessary information. It is much easier for the app to detect in well-lit photos with high clarity. In order to take up less space on the user's phone, it reaches the necessary data via the internet and adds the diseased plant photos uploaded by the user to the database. 
### 1.1.3 Glossary
![image](https://user-images.githubusercontent.com/101708004/206760863-7e7e027b-4593-4bf5-9ba3-0f4bdd4a9bbc.png)
### 1.1.4 Overview of Document
## 1.2 Overall Description
### 1.2.1 Product Perspective
ATADAN is a mobile application that aimed detect plant types and plant diseases with leaf-based image recognition. Users can get information about expected diseases in their early stages also. 
1. ### 1.2.1.1 User Interfaces
This mobile application is designed for farmers, agricultural engineers and anyone who has an interest in plants. For this reason, the interface should be simple and user-friendly. Users will be able to use this mobile application without any registration obligation after downloading it from the Google Play Store. After opening the application, a main menu will appear. This main menu is divided into sections such as adding new plant image (from gallery or camera), communication. After the photo is added, the user will be shown the result on the screen. 
1. ### 1.2.1.2 Hardware Interfaces
Access can be from any device that supports android.
1. ### 1.2.1.3 Software Interfaces
Since our application is mobile, it will run on the android operating system. It will be accessible from google play store and app store. 
1. ### 1.2.1.4 Communication Interfaces
will access the data of the application through the internet. It is not possible to make accurate determinations without the internet. 
1. ### 1.2.1.5 Memory
The memory space required for our application is about 40-50 mb. As the user uses the application, the application will take up more space due to the option to add photos.

Minimum system requirements: above 4-gb ram, 1.6 GHz Quad-Core ARM Cortex, Android 8.0 (OREO), stable net connection for background AI Services.
### 1.2.2 Development Methodology 
### 1.2.3 Product Functions 
1. ### 1.2.3.1 Login Page
 ![image](https://user-images.githubusercontent.com/101708004/206766961-dbf78d28-d456-4e45-8b3e-3583eedffa22.png)
![image](https://user-images.githubusercontent.com/101708004/207686433-78feb1fc-9fa1-4f1b-907f-4b6e8885b508.png)

1. ### 1.2.3.2 Edit Profile Page
 ![image](https://user-images.githubusercontent.com/101708004/206767218-45ac5ec5-9d26-4602-8609-398533c2f6d4.png)
![image](https://user-images.githubusercontent.com/101708004/207687459-d3e21901-6fc8-4424-abdf-ee6ef30e8343.png)


1. ### 1.2.3.3 Add and Take Photo to Album
 ![image](https://user-images.githubusercontent.com/101708004/206767545-97965c57-3aa4-453b-8537-8f01391ace04.png)
![image](https://user-images.githubusercontent.com/101708004/207686903-1188a165-1eb3-4121-bf6a-0594a67d8501.png)


1. ###  1.2.3.4 Find the Closest Pesticide Dealer
 ![image](https://user-images.githubusercontent.com/101708004/206767682-020082e3-3b17-4bcd-8e80-af14da0e2ae5.png)
![image](https://user-images.githubusercontent.com/101708004/207687306-5c45e798-5e39-4361-b1c0-2e2af78c249b.png)


1. ### 1.2.3.5 Show Natural and Chemical Solution Methods
 ![image](https://user-images.githubusercontent.com/101708004/206767856-b2594fe5-4382-42ef-8c23-4faf344ff3e9.png)
![image](https://user-images.githubusercontent.com/101708004/207687607-e6926402-5fba-44c2-a052-47d2edafa2de.png)


1. ### 1.2.3.6 Analyze Plant Type  
![image](https://user-images.githubusercontent.com/101708004/207108007-284e637f-804c-42c5-93e0-d86e2dd3efbd.png)
![image](https://user-images.githubusercontent.com/101708004/207687725-57c982d2-79fc-4cf5-aeee-afad010410d6.png)


1. ### 1.2.3.7 Analyze Disease 
![image](https://user-images.githubusercontent.com/101708004/207108292-2d594023-2aab-4784-8e60-6ff22dc07424.png)
![image](https://user-images.githubusercontent.com/101708004/207687795-7b345fe7-5402-4d42-924b-6726d1191018.png)

1. ### 1.2.3.8 Ask to an Agricultural Engineer 
![image](https://user-images.githubusercontent.com/101708004/207108591-364d9d30-228a-44b5-82b6-29c26bc375cd.png)
![image](https://user-images.githubusercontent.com/101708004/207687952-97685d53-e3f6-48e5-ad29-70efa525c972.png)


1. ### 1.2.3.9 Contribute to Data Labeling
![image](https://user-images.githubusercontent.com/101708004/207108712-a61f5eeb-7c16-4d26-92ca-6b5a93e4adce.png)
![image](https://user-images.githubusercontent.com/101708004/207688251-5996bfdd-e94a-4f06-9a48-5251dab5d4aa.png)

1. ### 1.2.3.10 Check the Agricultural Weather Forecast
![image](https://user-images.githubusercontent.com/101708004/209989156-930bcbfa-b124-47de-9a87-8e8a9a0813c5.png)
![image](https://user-images.githubusercontent.com/101708004/210638571-eddf0906-feea-4463-8bd6-6291258e7543.png)


## 1.3 Software System Attributes
There are some non-functional requirements here. These are the constraints that the system must operate within these requirements.
### 1.3.1. Portability
The application of the system must run on the Android operating system. With the phone application, our project will become very portable.
### 1.3.2. Performance
All users should be able to use the app at the same time. At the same time, it should be able to upload photos to the system from the gallery or with the camera.
### 1.3.3. Usability
The interface of the application will be quite simple and user-friendly. Users will be able to easily upload photos of their plants and see the result.
### 1.3.4. Reliability
First, we make sure that no bots are logged into this app. We will also use the user data in a separate database and only the administrator can access and modify the plant database of our application.
### 1.3.5. Scalability
As this system uses Machine Learning, as time goes on, the system recognizes plant species and plant diseases much more easily. We will also integrate the data we receive from users into our database. Therefore, ML algorithms will work much more smoothly as time goes on.
### 1.3 6. Availability
We will ensure that our application can be easily accessed by everyone by placing it in a store accessible to everyone, such as the Google Play Store.
### 1.3.7. Security	
To ensure security, we will put user data in a different database.

