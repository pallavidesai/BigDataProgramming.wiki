# Big Data Programming Module 2 ICP 2

## Objective 

* To create a Map-Reduce Program to perform Merge-Sort Algorithm in Spark
* To implement Breadth First Search in Graph in Apache Spark

## Introduction 

* Sorting is implemented in map-reduce framework 
* Sorting is done on the Reducer Node
* Sorting happens at the reducer on the basis of keys
* Breadth-first algorithm is implemented to perform Merge-Sort Algorithm in Spark
## Input / Output 

### Input for MergeSort 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP2/mi.JPG)

### Output for MergeSort 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP2/mo.JPG)

### Input for Breadth-First Algorithm  

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP2/bfsi.JPG)

### Output for Breadth-First Algorithm 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP2/bfso.JPG)

## Approach 

### Code for Merge Sort 

* Merge Sort is a Divide and Conquer algorithm
* It divides input array in two halves, calls itself for the two halves and then merges the two sorted halves
* The merge () function is used for merging two halves
* The merge (arr, l, m, r) is key process that assumes that arr[l..m] and arr[m+1..r] are sorted and merges the two sorted sub-arrays into one

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP2/m1.JPG)

### Code for Breadth-first Search 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP2/bfs1.JPG)

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP2/bfs2.JPG)

