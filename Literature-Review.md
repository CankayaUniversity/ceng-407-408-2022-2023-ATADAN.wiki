# 1.1 Abstract 
Agriculture, which forms the basis of our diet, is becoming increasingly important for humanity. The quality of agriculture has an important place in our lives when the increasing human population, global warming, and diseases that occur in humans due to genetic and environmental factors are considered. In this literature review paper, we have benefited from x different conferences, journals, and articles such as Google Scholar search tool, IEEEXplore, and Springer. 

### Keywords: Machine Learning, Image Procession, Plant Disease, Deep Learning, CNN, Classification 

# 1.2 Introduction 
Based on the information we received from the Turkish Journal of Agriculture and Forestry [1], factors such as high humidity and increased temperature caused by global climate change cause an increase in plant diseases. One of the most important steps in preventing the rapid increase in vegetative diseases is the early diagnosis of diseases before they spread. In this respect, we decided to make an agriculture and farmer-friendly mobile application that can easily reach farmers and all segments of agriculture. Our aim with this application is to determine the type of plant first. Then we would like to analyze the health status of the mentioned plant. One of the important and basic functions of our application is to archive photos of the plant and to compare the disease/health status of the plant-based on old data. We aim to recognize leaf-based plant diseases. The primary objective of this research is to identify plant illnesses and to do this, we will combine machine learning techniques like K-Means, Decision Trees, CNN, and Support Vector Machines with image processing.  

It is very difficult to monitor plant diseases manually. It requires a tremendous amount of work, and expertise in plant diseases, and also requires excessive processing time. Hence, image processing is used for the detection of plant diseases. Disease detection involves the steps like image acquisition, image pre-processing, image segmentation, feature extraction, and classification.[2] 

# 1.3 Image Acquisition 
Our main goal in developing this application is to give the user access to our dataset. The user will be able to upload a leaf-based photo of his own plant to the system at the same time using a camera, tablet, phone, or computer. To make the next user more efficient, the user's added images will be preserved in the system's image database. 

# 1.4 Image Pre-Processing & Segmentation 
In this process, the image must go through some methods to reach the required efficiency. This process is a basic process that we will consider using our application efficiently. Algorithms are to be used at this stage.  

#### • Otsu's Algorithm

> `_a. According to the threshold, Separate pixels into two clusters  _`

> `_b. Then find the mean of each cluster.  _`

> `_c. Square the difference between the means.  _`

> `_d. Multiply the number of pixels in one cluster times the number in the other [otsualgo] _`

• K-means clustering After this algorithm our image will be more efficient. 

1.5 Data Pre-Process There are some algorithms that try to make the data smooth by putting our incoming data into some methods before creating the model. Among the ways, we will use are Outlier detection, Missing value, Scaling, and Standardize. Since we want to create an instance-based model, scaling and standardized methods are of great importance to us. 

1.6 Classification After the feature extraction phase, we will use image classification to identify the disease. Our artificial intelligence will be ready through the model we have created to identify plant diseases. 

The most accurate classification algorithms will be used in our mobile application. For this, the classification method that gives the most accurate result will be decided according to the determined data. 

1.7 The Classification Techniques That We Will Planned to Use 

1.7.1 KNN Classifier The K-nn classifier method, used for regression and classification, is of great importance in our application. K-nn performs plant phenotype clustering and filtering and we will use that algorithm. 

Pseudocode for kNN[*knncode] 

`from sklearn.neighbors import KNeighborsClassifier  
`

`from sklearn import metrics  
`

`#Train Model and Predict  
`

`k = 3 
`
`neigh = KNeighborsClassifier(n_neighbors = k).fit(X_train,y_train)  
`

`Pred_y = neigh.predict(X_test)  
`

`print("Accuracy of model at K=3 is",metrics.accuracy_score(y_test, Pred_y)) `

1.7.2 Support-Vector Machine The purpose of the SVM method is an algorithm used to minimize classification error. It usually performs statistical classification and regression analysis. 

Pseudocode for Support-Vector Machine[*SVM] 

`from sklearn.svm import SVC `

`# Building a Support Vector Machine on train data `

`svc_model = SVC(C= .1, kernel='linear', gamma= 1) `

`svc_model.fit(X_train, y_train) `

`prediction = svc_model .predict(X_test) `

`# check the accuracy on the training set `

`print(svc_model.score(X_train, y_train)) `

`print(svc_model.score(X_test, y_test)) `

1.7.3 Decision Trees The Decision tree algorithm is an algorithm that allows us to arrive at a probabilistic result. The reason why we think of using this algorithm is to act according to the possibility of reaching the direct result since it is a Leaf-based application. Also, it has a fast prediction. 

`DT(Instances,Target_feature,Features)  `

`If all instances at the current node belong to the same category then create a leaf node of the corresponding class  `

`else  `

`{ Find the features A that maximizes the goodness measure Make A the decision feature for the current node for each possible value v of A { add a new branch below node testing for A = v Instances_v:= subset of Instances with A = v if Instances_v is empty then add a leaf with label the most common value of Target_feature in Instances; else { below the new branch add subtree DT(Instances_v,Target_feature, Features - {A}) } } }  `

Fig. Pseudo-code for building a decision tree [5] 

1.7.4 Convolutional Neural Networks (CNN) 
Convolutional neural networks (CNN) are widely used in deep learning to solve various computer vision problems. There are several CNN architectures and each has a unique effect. Some pre-trained models trained on more than 1 million native photos in the dataset are still viable today. As a result, the weights of these previously taught models can be used in structures. Alternative architectures will be designed in such a way that they do not affect the weights or deviations of visual information, which may change according to plant diseases. Convolutional neural networks have entered critical attention in recent times as they've proven able of outperforming former records in image recognition challenges. utmost noticeable is the work by Krizhevsky, Sutskever, and Hinton(2012), who in 2012 set the record in the ImageNet Large Scale Visual Recognition Challenge[*] with a periphery of 10.9 compared to the alternate-stylish entry. 

Pooling returns the form of restatement invariance[ * 2]; works singly on each depth slice of the input and resizes it spatially. Lapping pooling is usefully enforced to reduce overfitting. Also, to reduce overfitting, a drop subcaste[* 3] is used on the first two completely clicked layers. still, the strike is that it increases the training time by 2- 3 times compared to a standard neural network with the same armature[ * 4]. Bayesian optimization trials also proved that ReLUs and release have a community effect, which means they're profitable when used together[ * 5]. 

The advance of CNNs refers to their ability to learn rich mid-level image representations as opposed to hand-designed low-level features used in other image classification methods [*6]. 

1.8 Related Works  

• Agrio App program called Agrio uses artificial intelligence to identify plant diseases. The app delivers correct information about herbal illness therapy after using user-uploaded photos to match data from the app's database. [*x] 

• CropsAl There are presently just a few goods that this app supports, but more are planned in the future. Use the camera on your phone to take pictures of the infected crop, then upload them to CropsAI. With the use of artificial intelligence, the app will provide you with the finest guidance for treating plant problems. [*x+1] 

• Plantix Upload a picture of the impacted plant to the app. The app will automatically detect the illness and provide you with all relevant information on the illness and its treatment (biologically and chemically). By providing information on how to grow a new crop, the app also helps. Calculating how much fertilizer to use also helps. In general, farmers can benefit from using it. APK is accessible for Android, but not on iPhone yet. [*x+2] 

• Pasific & Pests Pathogens  

This app asks the farmer questions regarding the crop that has been afflicted with pests. It is whittled down after a series of inquiries until the ideal match is discovered. The app's offered photographs may then be compared to the crop that has been infected. The Australian Center for International Agricultural Research, or ACIAR, is a sponsor of the Pests and Pathogens of the Pacific application. It is available for iPhone or Android download.[*x+3] 

• Blossom - Plant Identification 
Identify plants, flowers, succulents, and trees by photo and get how-tos and useful plant care tips. 
Features: accurate plant recognition, plant disease identification, virtual care assistant (chatbot), garden for edible plants, botanist hotline, plant care reminders, personal plant collection, customized water calculator, useful information and smart tips, green blog, notes, light meter. [*x+4] 
 

1.9 Conclusion  

The methods and algorithms we have described above will be used in the most appropriate way according to the data we have and the model creation process will be started.  

 
References  
[1]- Tarim ve Orman Dergisi. Türk Tarım Orman Dergisi. (n.d.). Retrieved November 12, 2022, from http://www.turktarim.gov.tr/Haber/145/iklim-degisikligi-bitki-hastaliklarinin-artmasina-neden-oluyor 

[2introduction_end] - A. B. Patil, Sachin D. Khirade, Plant Disease Detection Using Image Processing, 2015 International Conference on Computing Communication Control and Automation, https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=7155951 

-CNN references- 

[*] Russakovsky etal., 2015 https://www.sciencedirect.com/science/article/abs/pii/S1537511016301465 

[*2] A. Romero, Assisting the training of deep neural networks with applications to computer vision [Ph.D. thesis], Universitat de Barcelona, Barcelona, Spain, 2015. 

[otsualgo] - Rashmi Pawar, Ambaji Jadhav, Pomogranite Disease Detection and Classification, IEEE International Conference on Power, Control, Signals and Instrumentation Engineering (ICPCSI-2017), https://www.researchgate.net/publication/325978588_Pomogranite_disease_detection_and_classification 

[*3] S. Han, J. Pool, J. Tran, and W. J. Dally, “Learning both weights and connections for efficient neural network,” in Proceedings of the Advances in Neural Information Processing Systems (NIPS '05), NIPS Proceedings, pp. 1135–1143, 2015. 

[*4] N. Srivastava, G. Hinton, A. Krizhevsky, I. Sutskever, and R. Salakhutdinov, “Dropout: a simple way to prevent neural networks from overfitting,” The Journal of Machine Learning Research, vol. 15, no. 1, pp. 1929–1958, 2014. 

[*5] G. E. Dahl, T. N. Sainath, and G. E. Hinton, “Improving deep neural networks for LVCSR using rectified linear units and dropout,” in Proceedings of the 38th IEEE International Conference on Acoustics, Speech, and Signal Processing (ICASSP '13), pp. 8609–8613, Vancouver, Canada, May 2013. 

[*6] M. Oquab, L. Bottou, I. Laptev, and J. Sivic, “Learning and transferring mid-level image representations using convolutional neural networks,” in Proceedings of the 27th IEEE Conference on Computer Vision and Pattern Recognition (CVPR '14), pp. 1717–1724, IEEE, Columbus, Ohio, USA, June 2014. 

[5]- S. B. Kotsiantis, Decision trees: a recent overview, [Artificial Intelligence Review](https://link.springer.com/journal/10462) volume 39, pages261–283, 2013. https://link.springer.com/content/pdf/10.1007/s10462-011-9272-4.pdf 

-Related Works References- 

[*x] - Agrio App, https://play.google.com/store/apps/details?id=com.agrio&hl=tr&gl=US 

[*x+1] - CropsAI, https://download.cnet.com/CropsAI/3000-20418_4-78607761.html 

[*x+2] - Plantix - your crop doctor, https://play.google.com/store/apps/details?id=com.peat.GartenBank&hl=en_US&gl=US 

[*x+3] - PestNet and Pacific Pests, Pathogens & Weeds, https://play.google.com/store/apps/details?id=com.lucidcentral.mobile.pacific_pests&hl=en&gl=US 

[*x+4] - Blossom - Plant Identification, https://play.google.com/store/apps/details?id=com.conceptivapps.blossom&hl=en_US&gl=US 

 

[*knn code]-Medium, https://medium.com/swlh/k-nearest-neighbor-ca2593d7a3c4 

[*SVM] - Geeksforgeeks, https://www.geeksforgeeks.org/support-vector-machine-algorithm/