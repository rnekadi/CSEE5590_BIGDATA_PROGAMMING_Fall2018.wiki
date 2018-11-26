### Team Id​​: 3 . 
Member 1: Raju Nekadi . 
Member 2: Sushma Manne
Class Id: 7   
Class Id: 3 . 

### Raju’s GitHub Link:
https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/tree/master/Lab3 . 

### Sushma’s GitHub Link:
https://github.com/sushmamanne/CSEE5590_BIGDATA_PROGRAMMING_FALL2018 . 

### Video Link:
https://youtu.be/zLlH6hD7B7c . 

### Introduction:
In Lab3, we will be using Apache Spark, Data frames and Spark SQL examples on various datasets.  
   

### Objective:
​​Facebook Common Friend Finding using Apache Spark. Approaches:
Let us take basic friend list from Facebook given dataset and do our computation to find common friend.
0134 5 .  
102 4 .    
213 4 .  
30 2 .  
4012 5 .  
50 4 . 

Here 0 have friends 1 3 4 5 and 1 have friend 0 2 4 so the output of this program should be Common friend between 0, 1 is 4. Similarly, we will compute Common friend for other users given in example.  
   
We will have map and reducer phase in our program to find the final Common friends. Map function take input as 0 1 3 4 5 and generate pair of friend list by key and output along entire friend list.     

Reducer Function use group by key . 

### Datasets:
https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab 3/data/facebook_combined.txt . 

### Workflow:
Here the friendMapper Function that perform mapping.   

![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/FriendMapper.png)

Here is the friendReducer Function that perform reducing.

![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/FriendReducer.png)

Both the function called in Spark flatmap, reducebykey along with filter and sortby transformations.  

Finally, at last we are saving our result using Coalesce Action transformation in text file.  

### Evaluation:
Apache Sparks requires very less number of line as compare to traditional Map Reduce program and is very fast due to its framework.  

### Conclusion:
Spark is faster and better than traditional Map Reduce program.  
 

### Objective:   
The goal of this part is to use Spark RDD, DataFrames and Spark Sql concepts.   

### Approaches:
To work on this problem we will take FIFA World Cup dataset and perform various step as mentioned below.
1. We will create the Data Frame from all 3 datasets for our analysis.
2. Using the all 3 dataframes we will be creating 3 temporary view on which we will be
running Spark Sql.
3. Then we will perform 10 Apache Spark Sql operation and get the meaningful results.
4. For the last part we will creating the RDDs ,Dataframes and Apache Spark Sql perform
various queries to see difference in result.


### Datasets:
https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab 3/data/WorldCups.csv . 

### Workflow:
We have chosen Fifa World Cup dataset and are using all 3 Fifa datasets given in the Kaggle repository. 

a) Importing the dataset and creation of dataframe . 
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/DataframeCreation.png) . 


Printing the Schema for three datasets and Structure type.  
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/df_printSchema.png) . 

b) Creating the tempView on Apache Spark using the above dataframes.   
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/Tempview.png) . 

c) Performing 10 Apache Sql Queries on view . 
Query: ​ ​val ​​wcAtd = spark.sql(​"select Attendance,Year from WorldCup Order By Year"​​) wcAtd.show()
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/Qry_1_1.png) . 






