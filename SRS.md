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