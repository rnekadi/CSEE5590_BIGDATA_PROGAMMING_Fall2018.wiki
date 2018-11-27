
### Member 1: Raju Nekadi  
 
### Class Id: 7  

### GitHub Link:  

https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/wiki/ICP13-Lesson-6-Spark . 

### Video Link:  
https://youtu.be/um9S1TBAdwE

### Introduction:  
In Lesson 6 Spark programming we will be practice GraphX Algorithm.  

### Objective:  
1.Import the dataset as a csv file and create data framesdirectly on import than create graph out of the data frame created.  
  
2.Triangle Count  
 
3.Find Shortest Paths w.r.t. Landmarks   
 
4.Apply Page Rank algorithm on the dataset.  
  
5.Save graphs generated to a file.  

### Approach:  
We will be using the GraphFrame Libraries and we will be suing the trips and station datasets.  

### Datasets:  
  https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/tree/master/ICP13/data

### Workflow:  
First, imported all the Apache Spark and GraphFrame libraries.The we have loaded the trip and station datasets . 
We created the trip and station dataframe.  

![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/ICP13/data/IMG1.png) . 

In second step we created the Graph Station using the vertices and Edges from datasets as shown below.  

![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/ICP13/data/IMG2.png)  

In Third step we get the Traingle Count, Shoertest Path,Page Rank and Save the Vertices and Edges to text file.
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/ICP13/data/IMG3.png) . 

After we run the program below are the Outputs

Triangle Count   

![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/ICP13/data/TriangleCount.png)

Shortest Path . 

![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/ICP13/data/ShotestPath.png)

PageRank
![](https://github.com/rnekadi/CSEE5590_BIGDATA_PROGAMMING_Fall2018/blob/master/ICP13/data/PageRank.png) . 

### Conclusion:  
The GraphFrame are very efficient and  Fast in finding Triangle Count , PageRank and ShortestPath






 


