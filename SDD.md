## **1. Introduction**
### 1.1 Purpose
Plant diseases are one of the biggest problems faced by plant owners and agricultural people. This problem, which can be encountered in all plants, leads to more significant problems if not diagnosed and intervened in a timely manner. For example, some plant diseases are contagious, and they can quickly spread to the surrounding plants and cause great harm, especially to those who are engaged in agriculture. A mistake made in the diagnosis leads to the wrong treatment and causes similar problems. Consulting plant diseases with botanists is costly and time-consuming, and in time lost, the disease can progress and spread. The Atadan project aims to diagnose plant diseases early and accurately, and thus solve the problems that the plant owner and people engaged in agriculture may encounter, in an easy and cost-effective way.
### 1.2 Scope
Atadan project offers applications that detect plant diseases to people who need them. It is enough for people who want to use the application to download it to their phone, the application is very easy to use, the user takes a photo of the plant that he thinks is diseased and uploads it to the application. The system examines the uploaded photo and detects the disease thanks to the dataset it has. After the determination, the user who uploads the photo is shared the necessary information about the disease of the plant and solutions. If a successful result is obtained, the system adds the uploaded photo with the necessary information to the dataset.
### 1.3 Glossary
![image](https://user-images.githubusercontent.com/101708004/210088336-fc226e7e-b54b-4fcf-a5dd-d4bf94197c6e.png)
### 1.4 Overview of the Document
The first part of this document contains a table explaining the purpose, scope, and terms used in the project.
The second part is the architectural design section, which shows the development stages of the project. It also contains an architecture design that lists actors, exceptions, fundamental sequences, priorities, pre-conditions, and post-conditions, as well as a system class diagram. This section also contains the activity diagram for the scenario generator.
The final stage is called Use Case Realization. This section presents a block diagram of the system that is created in accordance with the use cases in the SRS paper.
The environment is covered in the fourth part. In this section, we've described the circumstance and shown sample environment frames from the prototype.
### 1.5 Conceptual Model for Software Design Description
In this section, basic SDD words, ideas, and context will be provided.
## 1.5.1 Software Design in Context
The task of the project is to solve plant diseases and collect data on the same diseases. Atadan project is a mobile application. In order to prevent the progression and spread of plant diseases, those in need download and use the Atadan app. This application aims to help people who own diseased plants and to provide necessary services.
This project will be implemented with JavaScript and PHP as scripting languages and CSS and bootstrap as style sheet languages. In addition, it is planned to use Google Play Store and App Store to install the application.
## 1.5.2 Software Design Descriptions within the Life Cycle
### 1.5.2.1 Influences on SDD Preparation
Typically, the software requirements specification serves as the primary software life cycle product that informs software design.
The specifications for the SRS (product viewpoint, functional and non-functional requirements, and interface requirements), as well as the expectations of the stakeholders, define the project's design.
### 1.5.2.2 Influences on Software Life Cycle Products
Some needs may change when the SDD is being prepared or as the project is being implemented. 
SDD also affects the Carpool System's test strategies and test documentation.
### 1.5.2.3 Design Verification and Design Role Validation
After creating the test cases, verification and validation will be tested.
Those scenarios will be used to test every component of the system.
The fulfillment of the conditions will be evaluated.
## **2. System Design**
### 2.1 Architectural Design
## 2.1.1 Activity Diagram
### 2.1.1.1 Login Activity Diagram
![image](https://user-images.githubusercontent.com/101708004/210088750-637330ce-c32c-4c3b-9634-2a99cd2b2907.png)
### 2.1.1.2 Add and Take Photo Diagram
![image](https://user-images.githubusercontent.com/101708004/210088757-fb55686b-7648-4da3-951e-105495c1b768.png)
### 2.1.1.3 Find the Closest Pesticide Dealer
![image](https://user-images.githubusercontent.com/101708004/210088767-89441b64-32f4-4a8b-9ed1-1b19e92955bb.png)
### 2.1.1.4-Show Chemical or Natural Solutions
![image](https://user-images.githubusercontent.com/101708004/210090149-4ae03b3f-6dc5-488a-9534-3292c1f3c636.png)
### 2.1.1.5-Analyze Plant Type and Disease
![image](https://user-images.githubusercontent.com/101708004/210090166-17197a20-ae22-482d-9c0f-a29faff331e8.png)
### 2.1.1.6-Contribute to Data Labeling
![image](https://user-images.githubusercontent.com/101708004/210090190-4fc111ad-2b02-41f6-abfa-48c964b81177.png)
### 2.1.1.7- Check the Agricultural Weather Forecast
![image](https://user-images.githubusercontent.com/101708004/210090201-9612ffce-dc9e-4c9e-811d-3f566e8b4cff.png)
## 2.1.2 Sequence Diagram
### 2.1.2.1 Login Sequence Diagram
![Untitled-Page-1](https://user-images.githubusercontent.com/64708829/210114488-9006743e-96b9-4506-b075-ba6bbb89f6bb.png)
### 2.1.2.2 Add and Take Photo Sequence Diagram
![Untitled-Page-2](https://user-images.githubusercontent.com/64708829/210114491-5d141b7d-8973-454e-9932-e65164896a1c.jpg)
### 2.1.2.3 Find the Closest Pesticide Dealer
![Untitled-Page-3](https://user-images.githubusercontent.com/64708829/210114492-6a683afb-6b95-4c85-a9c2-59dd6e31e3d4.jpg)
### 2.1.2.4 Show Chemical or Natural Solutions
![Untitled-Page-4](https://user-images.githubusercontent.com/64708829/210114493-686b8b13-0579-4744-a249-b37950b90845.jpg)
### 2.1.2.5 Analyze Plant Type and Disease
![Untitled-Page-5](https://user-images.githubusercontent.com/64708829/210114494-c10f71e2-6942-4772-9644-3828fa8f6368.jpg)
### 2.1.3 Class Diagram
![image](https://user-images.githubusercontent.com/117853129/213302799-1b4d7936-c361-400c-88f8-ff5e8fd8c7b6.png)

### 2.2 User Interface Design
### 2.2.1. Login Screen UI
![Screenshot_1685953610](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ATADAN/assets/101708004/b98c08ef-2986-4419-b9a2-0297513660ee)
### 2.2.2. Register Screen UI
![Screenshot_1685953623](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ATADAN/assets/101708004/75bc2806-b456-45f7-8f54-efeb31b74eae)
### 2.2.3. Home Page UI
![Screenshot_1685953750](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ATADAN/assets/101708004/8cb3d1ce-3e8c-429c-a6d3-323d1bf1afaa)
### 2.2.4. Add and Take Photo UI
![Screenshot_1685953699](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ATADAN/assets/101708004/40f3c15b-074f-47f3-9262-53c9e180e19f)
### 2.2.5 Show Result Page UI
![Screenshot_1685953767](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ATADAN/assets/101708004/53d61ca1-bc7b-46f9-a196-2e1bac2274fb)
### 2.2.6 Show Natural Solution UI
![Screenshot_1685953792](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ATADAN/assets/101708004/41bf223c-c385-4c11-90fa-ba6b2336687d)
### 2.2.7 Show Chemical Solution UI
![Screenshot_1685953815](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ATADAN/assets/101708004/4b3752df-90f4-407b-b945-ed90cc3c2258)
### 2.2.8 Find the Closest Pesticide Dealer UI
![Screenshot_1685953845](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ATADAN/assets/101708004/89350eda-c05c-47c7-bfc9-7e96cd92b2d5)
### 2.2.9 Contribute AI Model UI
![Screenshot_1685954048](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ATADAN/assets/101708004/708d14aa-c332-45e5-bee2-4a9ef305593d)
## 2.3 Hardware
### 2.3.1 Architecture of a Cloud Based Image Classification System
![image](https://user-images.githubusercontent.com/117853129/213302597-1a9d1bff-6166-4ce0-80d1-942f14ffc71a.png)
## **3. Plant Recognition**
### 3.1 Introduction
In the first stage, plant images are entered into the database with the reading camera. After the system reads the images, it goes to the preprocessing stage. After successfully completing the various pre-processing steps, he moves on to the training phase, where he will learn to identify the plant image. After various pieces of training are completed, the models are tested and the most correct working model is selected. The result, after the whole process has been successfully completed, the system will display the plant type and plant disease if any. 
### 3.2 Datasets
We need to consider every possibility that may occur in these datasets. We need to distribute all kinds of situations evenly. In this way, our model will give more reliable and more accurate results. As in every data set, there will be many missing errors in the data set we will use. This is why the preprocessing steps are of great importance to our dataset. In supervised learning, datasets used for machine learning research assign labels to the data. A training set and a test set are created from the preprocessed data set. The ratio of training and test sets may vary according to the models to be created.
### 3.3 Training dataset
We use this dataset to train our model. It is a compilation of both diseased plant and healthy plant information. Since we will use it in education, it is important that the distribution of the data in these two knowledge is balanced. For this reason, they are often grouped by the same number of components or features. The training dataset is one of the most important components of future feature extraction for plant detection.
![image](https://user-images.githubusercontent.com/101708004/210090460-84db7a65-f138-4046-834c-d8bf0ecbe94e.png)
### 3.4 Testing dataset
The test data set is the data that has not been used before in the training of the model to test the created model. The balanced distribution of the test data set is important for the accuracy of the test result.
### 3.5 Training and classification
### 3.5.1 OpenCV 
OpenCV is a huge open-source library used for applications such as computer vision, machine learning, image processing, and video analysis. It plays a very important role in real-time transactions. It contains hundreds of functions that support the capture, analysis, and processing of visual information connected to a computer by webcams, video files, or other devices, thanks to the OpenCV library.
In this project, various analyzes will be made from the images of the plants and the diagnosis of plant species and diseases will be made with the OpenCV library. We will reach various information by processing the images using the OpenCV library in the same way in the diagnosis of plants taken with the camera.
It has interfaces with OpenCV to C++, C, Python, Java, and MATLAB, and the API for these interfaces can be found in the online documentation. OpenCV also supports Windows, Linux, Mac OS, iOS, and Android.
Deep learning algorithms, especially convolutional networks, have quickly become the preferred method for analyzing plant images. CNN is a deep learning algorithm used in image processing that takes images as input.
Visuals passing through the Convolutional Layer, Pooling, and Fully Connected layers are developed to the stage of entering the deep learning model by applying many different processes. When creating CNN models, we lose much less time in data preprocessing than machine learning algorithms, since we deal with unstructured data.
![image](https://user-images.githubusercontent.com/101708004/210090734-3548ccf8-cdcd-4e77-acc9-a056931b3494.png)

### 3.5.2 Convolutional Layer
It is the first layer that handles the image in CNN. Images are matrices of pixels with certain values in them. In the convolution layer, a matrix filter smaller than the original image size hovers over the original image and thus aims to find certain features from the original images.
![image](https://user-images.githubusercontent.com/101708004/210090778-e3c19a38-36c1-4d59-b082-94ea97dc6a04.png)

### 3.5.3 ReLU
It is a function that works as f(x) = max(0,x). It is used to prevent our model from learning negative values or failing to grasp some features due to these negative values.
![image](https://user-images.githubusercontent.com/101708004/210090805-00b7bcee-ad57-445f-b179-4ad286fc4afa.png)

### 3.5.4 Pooling
It is applied to reduce dimensionality. By applying pooling, the required processing power is reduced and more important features are focused on instead of unnecessary features that are captured.
![image](https://user-images.githubusercontent.com/101708004/210090832-6fb6ab67-f945-4a34-8631-7a13f1f5f045.png)

### 3.5.5 Fully Connected Layer
At the nodes in the layers, the features are kept and the learning process is entered by changing the weight and bias.
![image](https://user-images.githubusercontent.com/101708004/210090872-3523db75-bd04-4871-89cc-2584815c9248.png)
