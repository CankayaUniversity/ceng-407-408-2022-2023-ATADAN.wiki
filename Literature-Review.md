[literature_reviewimiz.docx](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-ATADAN/files/10024489/literature_reviewimiz.docx)

1.1	Abstract
Agriculture, which forms the basis of our diet, is becoming increasingly important for humanity. The quality of agriculture has an important place in our lives when the increasing human population, global warming, diseases that occur in humans due to genetic and environmental factors are considered. In this literature review paper, we have benefited from x different conferences, journals, and articles such as Google Scholar search tool, IEEEXplore and Springer.

Keywords: Machine Learning, Image Procession, Plant Disease, Deep Learning, CNN, Classification

1.2	Introduction
Based on the information we received from the Turkish Journal of Agriculture and Forestry [1] , factors such as high humidity and increased temperature caused by global climate change cause an increase in plant diseases. One of the most important steps in preventing the rapid increase in vegetative diseases is the early diagnosis of diseases before they spread. In this respect, we decided to make an agriculture and farmer-friendly mobile application that can easily reach farmers and all segments of agriculture. Our aim with this application is to determine the type of plant first. Then we would like to analyze the health status of the mentioned plant. One of the important and basic functions of our application is to archive the photos of the plant and to compare the disease/health status of the plant based on old data. We aim to recognize leaf-based plant diseases. The primary objective of this research is to identify plant illnesses, and to do this, we will combine machine learning techniques like K-Means, Decision Trees, CNN, and Support Vector Machines with image processing. The process of detecting plant diseases consists of the following steps. Image Acquisition, Image Segmentation, Feature Extraction, and Classification.




1.3	Image Acquisition
Our main goal in developing this application is to give the user access to our dataset. The user will be able to upload a leaf-based photo of his own plant to the system at the same time using a camera, tablet, phone, or computer. To make the next user more efficient, the user's added images will be preserved in the system's image database.

1.4	Image Pre-Processing & Segmentation 
In this process, the image must go through some methods to reach the required efficiency. This process is a basic process that we will consider using our application efficiently. Algorithms to be used at this stage.
•	Otsu's Algorithm
•	K-means clustering
After this algorithm our image will be more efficiency.

1.5	Data Pre-Process
There are some algorithms that try to make the data smooth by putting our incoming data into some methods before creating the model. Among the methods we will use are Outlier detection, Missing value, Scaling and Standardize. Since we want to create an instance-based model, scaling and standardized methods are of great importance to us.

1.6	Classification
After the feature extraction phase, we will use image classification to identify the disease. Our artificial intelligence will be ready through the model we have created to identify plant diseases.

The most accurate classification algorithms will be used in our mobile application. For this, the classification method that gives the most accurate result will be decided according to the determined data.



1.7	The Classification Techniques That We Will Planned to Use

1.7.1	KNN Classifier
The K-nn classifier method, which is used for both regression and classification, is of great importance in our application. K-nn performs plant phenotype clustering and filtering and we will use that algorithm.

1.7.2	Support-Vector Machine
The purpose of the SVM method is an algorithm used to minimize the classification error. It usually performs statistical classification and regression analysis.

1.7.3	Decision Trees
The Decision tree algorithm is an algorithm that allows us to arrive at a probabilistic result. The reason why we think of using this algorithm is to act according to the possibility of reaching the direct result since it is a Leaf-based application. Also, it has a fast prediction.

1.7.4	Convolutional Neural Networks (CNN)    
Convolutional neural networks (CNN) are widely used in deep learning to solve various computer vision problems. There are several CNN architectures and each has a unique effect. Some pre-trained models trained on more than 1 million native photos in the dataset are still viable today. As a result, the weights of these previously taught models can be used in     structures. Alternative architectures will be designed in such a way that they do not affect the weights or deviations of visual information, which may change according to plant diseases.




1.8     Related Works
•	Agrio
A program called Agrio uses artificial intelligence to identify plant diseases. The app delivers correct information about herbal illness therapy after using user-uploaded photos to match data from the app's database.
•	CropsAl
There are presently just a few goods that this app supports, but more are planned in the future. Use the camera on your phone to take pictures of the infected crop, then upload them to CropsAI. With the use of artificial intelligence, the app will provide you with the finest guidance for treating plant problems.
•	Plantix
Upload a picture of the impacted plant to the app. The app will automatically detect the illness and provide you with all relevant information on the illness and its treatment (biologically and chemically). By providing information on how to grow a new crop, the app also helps. Calculating how much fertilizer to use also helps. In general, farmers can benefit from using it. APK is accessible for Android, but not on iPhone yet.
•	Pasific & Pests Pathogens
This app asks the farmer questions regarding the crop that has been afflicted with pests. It is whittled down after a series of inquiries until the ideal match is discovered. The app's offered photographs may then be compared to the crop that has been infected. The Australian Center for International Agricultural Research, or ACIAR, is a sponsor of the Pests and Pathogens of the Pacific application. It is available for iPhone or Android download.




1.9   Conclusion
The methods and algorithms we have described above will be used in the most appropriate way according to the data we have and the model creation process will be started. 
References
[1]- Tarim ve Orman Dergisi. Türk Tarım Orman Dergisi. (n.d.). Retrieved November 12, 2022, from http://www.turktarim.gov.tr/Haber/145/iklim-degisikligi-bitki-hastaliklarinin-artmasina-neden-oluyor 




