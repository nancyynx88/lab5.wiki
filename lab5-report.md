# 1.	Spark Programming:  
# Write a spark program for the following Machine Learning Task.  
# Create your own dataset for Image Classification Problem. Use the workflow as discussed in the Tutorial 4 Session using any classification algorithm (e.g., Random Forest, Naïve Bayes) excluding Decision Tree. Report the accuracy and confusion matrix obtained.
# In the Wiki Page, include a brief description of your dataset and purpose behind image classification problem


Description of Dataset: The category of the my dataset are: "accordion", "airplanes", "anchor", "ant", "barrel", "bass", "beaver", "binocular", "bonsai".
The algorithm used Random Forest.

Below is the source code of my program:
https://github.com/nancyynx88/lab5/blob/master/IPApplab4.scala

Analysis of the result: Each category has 30-33 pictures for training purposes. And 33 for testing. Since the training numbers are too little and so close to the testing image. The accuracy is not very high, it's only 0.196. The confusion matrix and the accuracy are shown in the below picture: 
![](https://github.com/nancyynx88/lab5/blob/master/lab5d.JPG)

The purpose of this program is to understand how the training and testing for the image data set. And how does the number of the images (both training image and testing image) can affect the result accuracy.

# 2.	Client Application using Spark API 
# Write a client application using the Spark API to connecting between Spark and your client. Your client can be either Web application or Android application. Refer to Tutorial 5 Spark API tutorial.

Below is my code link of the program:
https://github.com/nancyynx88/lab5/blob/master/IPApplab5.scala

https://github.com/nancyynx88/lab5/blob/master/SimpleServer.scala

For this problem, I wish I could redo what I have accomplished in the class, however, I forgot the super static code in the command prompt to get the web UI IP address. I hope I could find it in the PPT but it's not there.

# 3.	Google Conversion Actions API 
# Build a simple application to have a conversion using Google Conversation Actions API about the summary you had generated about your video. Refer to Tutorial 5 Conversion Actions API tutorial.

Below is the trail link for this problem. However, I did not get this functionally work.
https://github.com/nancyynx88/lab5/blob/master/TutorialDetails.java