### CS5590  BigData Programming - Lab Assignment 4 . 

### Team Id: 3 . 

### Member 1: Raju Nekadi .    				
### Class Id: 7 . 					           

### Member 2: Sushma Manne  
### Class Id: 3 . 

### Raju’s GitHub Link:    
https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/tree/master/Lab4 . 

### Video Link 


### Contribution:

Raju Nekadi : Question 1 50%

Sushma Manne : Question 2 50% .

### Introduction: 

In Lab4, We will the Word Count on  Twitter Data on real time and machine learning algorithm on Absenteeism dataset. 

### Objective:  
To Perform Twitter Word Count analysis.

### Approaches:  
Spark Streaming API consumes the tweets from Twitter. We can apply the transformation on stream data to push further downstream.

We will use the Spark Streaming to connect with Twitter.

We need to get the consumer token, access token from twitter.

Spark Streaming creates the streams of data and pass it to downstream. Then we will use map and reduce by transformation, action to perform word count.  

### Dataset:  
Not applicable as we are consuming data directly from twitter.

### Workflow:  
First, of all we will create the Spark Config and Context variable and then we will pass our consumerKey, consumerSecret, accessToken, accessTokenSecret through arguments as shown below.

![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab4/documents/TweetConf.png)

Then will create the stream of data from TwitterUtil on which apply map and reducebyKey as shown below.  

![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab4/documents/Twitter%20map.png)

### Evaluation:  
Spark Streaming easily handles the streaming of Twitter data and pushing down the further down to count the word in very less time.

![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab4/documents/Tweetresult.png)


### Conclusion:  
Spark Streaming handles Twitter data very swiftly.

### Objective:  
a.Use the following Classification Algorithms: Naïve Bayes, Decision Tree and Random Forest for the same attribute classification    
 
b.Report the Confusion matrix, Accuracy based on FMeasure, Precision & Recall for all the algorithms

### Approaches:  
We will read the Absenteeism dataset and convert the string column into float type. The Classification is performed on columns "Month of Absence", "Day of the week", "Height", "Travel expenses", "Distance" ,"Body Mass Index".   

### Workflow:  

The original dataset will be split into train and test in ratio of 70% and 30%. Finally we evaluated the model and 
prediction on test data. Then we calculated confusion matrix using the above columns and find the precision and recall values.  

### 1.Naive Bayes

![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab4/documents/NaiveBayes.png)

### 2. Random Forest . 
 

![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab4/documents/RandomFOrest.png)

### 3. Decision Tree .  

![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab4/documents/DecisionTree.png)




### Data set and Parameter:  
DataSet Can be Found at https://archive.ics.uci.edu/ml/datasets/Absenteeism+at+work . 

### Evaluation . 
Accuracy and Error Calculated using the 3 different Classifier and picked the best possible algorithm.  

### Output:
The output of all 3 algorithm  given below.  

### Naive Bayes

![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab4/documents/NaiveBayesRes.png)

### Decision Tree 

![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab4/documents/DecisionTreeRes.png)

### Random Forest
 
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab4/documents/RandomForestres.png)

### Conclusion:
Based on the accuracy, for the columns chosen, Decision Tree has the highest accuracy of 95 % and the lowest error of 5%. Also the confusion matrix is plotted for all the 3 classifications and is shown in the above output images
 
### References:  

https://www.programcreek.com/scala/org.apache.spark.streaming.twitter.TwitterUtils




