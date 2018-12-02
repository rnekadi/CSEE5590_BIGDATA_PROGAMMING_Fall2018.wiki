### CS5590  BigData Programming - Lab Assignment 4 . 

### Team Id: 3 . 

### Member 1: Raju Nekadi .    				
### Class Id: 7 . 					           

### Member 2: Sushma Manne  
### Class Id: 3 . 

### Raju’s GitHub Link:    
https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/tree/master/Lab4 . 

### Video Link 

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

 



 
 
 




