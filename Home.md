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




