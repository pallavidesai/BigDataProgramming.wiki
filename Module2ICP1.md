# Big Data Programming Module 2 ICP 1

## Objective

* To write a spark program with an interesting use case using text data as the input 
* To present use case in map reduce paradigm
* To implement secondary sorting in Map Reduce

## Introduction 

* Secondary sorting is used to sort the values in the reducer phase
* Program is having at least Two Spark Transformations and Two Spark Actions

## Configuration 

* Install intellij and install scala plugin to use it with scala.

## Approach 

## Use Case 1: Sorting

### Code 

* Sorting is being done using Map function of scala as shown in below code snippet.
* Winutil is necessary for windows and it is being set as Hadoop home as shown below.

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP1/Screenshots/code1.JPG)

### Input 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP1/Screenshots/in1.JPG)

### Output

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP1/Screenshots/out1.JPG)

## Use Case 2: Sorting

### Code 

* Secondary sorting is the technique that allows for ordering by values in addition to sorting by key in the reduce phase of a Map-Reduce job

* The crucial part of secondary sorting is which values to include in the key to enable the additional ordering which is shown in below code 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP1/Screenshots/code2.JPG)

### Input 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP1/Screenshots/in1.JPG)

### Output

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP1/Screenshots/out1.JPG)

 