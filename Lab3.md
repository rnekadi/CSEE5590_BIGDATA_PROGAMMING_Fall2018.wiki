### Team Id​​: 3 . 
Member 1: Raju Nekadi . 
 
Class Id: 7   

Member 2: Sushma Manne . 
 
Class Id: 3   

### Raju’s GitHub Link:
https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/tree/master/Lab3 . 

### Sushma’s GitHub Link:
https://github.com/sushmamanne/CSEE5590_BIGDATA_PROGRAMMING_FALL2018 . 

### Video Link:
https://youtu.be/zLlH6hD7B7c . 

### Contribution:   
Raju Nekadi : Question 1  50%

Sushma Manne : Question 2 50% . 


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


Find the goals by years using WorldCup view
​val ​​wcgoal = spark.sql(​"select GoalsScored,Year from WorldCup Order By Year"​​)
wcgoal.show()
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/Qry_1_2.png) . 

Find cities that hosted highest WorldCup matches
Query: ​val ​​cityCount = spark.sql(​"select Count(City),City from wcMatches GroupBy City"​​)
cityCount.show() . 
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/Qry_1_3.png) . 

Teams with the most World Cup final victories on WorldCup view . 
Query: ​val ​​CountryWin = spark.sql(​"select Count(Winner),Winner from WorldCup Group By Winner"​​)
CountryWin.show() . 
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/Qry_1_4.png) . 

Display all Stage Final Matches
​ Query: ​ ​val ​​FinalDF = spark.sql(​"select * from wcMatches where Stage='Final'"​​) FinalDF.show() . 
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/Qry_1_5.png) . 

6. Number of matches in year 2014 . 
Query: year=2014"​​)
​val ​​match2014 = spark.sql(​"select count(*) from wcMatches where match2014.show() . 
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/Qry_1_6.png) . 

Country which hosted WorldCup highest number of times Query: ​ ​val ​​CountHost = spark.sql(​"select Count(Country),Country from
WorldCup Group by Country"​​) CountHost.show()
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/Qry_1_7.png) . 

Stadium with highest number of Matches . 
Query: ​ ​val ​​StadmatchCount = spark.sql(​"select Count(Stadium),Stadium from wcMatches Group By Stadium"​​) . 
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/Qry_1_8.png) 

Home Team Goals count and Home Team Names by Years
​val ​​homeGoals = spark.sql(​"select HomeTeamName,Count(HomeTeamGoals),Year from wcMatches Group By Year,HomeTeamName"​​)
homeGoals.show() . 
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/Qry_1_9.png) . 

Away Team Goals count by Years
Query: ​val ​​awayTeamGoals = spark.sql(​"select AwayTeamName,Count(AwayTeamGoals),Year from wcMatches Group By Year,AwayTeamName"​​)
awayTeamGoals.show() . 
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/Qry_1_10.png) . 

Perform 5 queries in Spark’s RDD and Spark DataFrames .     
We have first created RDD as follows . 


1. Find Highest Number of Goals   
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/Qry_2_1.png)  

2 Retrieve all the hosting countries who are winning countries along with the year.
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/Qry_2_2.png) . 

3. Details of years ending with zero . 
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/Qry_3_3.png) . 

4. Retrieve all the details of the World Cup match organised in 2014 . 
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/QrY_2_4.png) . 

5. Maximum Matches Played
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/Lab3/Documentation/QrY_2_5.png) . 

### Evaluation:
We can see from the execution of above queries that Dataframe and Apache Spark Sql provides better performance and faster query results compared to RDD.
Below are the Comparison of RDD and Dataframe
1. Optimization :​​ RDD doesn’t provide built in optimization while Dataframe does using Catalyst optimizer.  

2. Garbage Collection : ​​There is overhead of garbage Collection associated with RDD, Dataframe avoid same while object creation phase.  

3. Type Safety : ​​RDD provide Compile type Dataframe provide Runtime Safety.   
 
4. Aggregation : ​​Slower in RDD while faster in Dataframe .  

5. Interopertability :​​ RDD get converted to Data Frames while Dataframe can not be converted to RDD.  

### Conclusion:
DataFrame and Apache Spark Sql are better the RDD for doing Query Analysis.

### References:
https://data-flair.training/blogs/spark-rdd-operations-transformations-actions/ https://datascienceplus.com/dataframes-vs-rdds-in-spark-part-1/
https://medium.com/@joydeepubuntu/create-dataframes-in-spark-using-scala-6a3 3dd4bf15e





