# Big Data Programming  ICP 3
## Submitted by : Pallavi Desai

## Contents

1. Objective 
2. Introduction
3. Steps followed
4. Input / Output
5. Map and Reduce approach

## Objective 

* Create a Map-Reduce Program to perform the task of matrix multiplication

## Introduction

* There is i x j matrix given
* Element in row i and column j will be denoted Mij
* j x k matrix N whose element in row j and column k is donated by Njk then the product P = MN will be i x k matrix P whose element in row i and column k will be donated by, where = Pik.

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP3/Screenshots/Question.JPG)

## Approach

### Map and reduce code which is explained later is exported as Jar file 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP3/Screenshots/JarFile.JPG)

### This jar file is uploaded to Haddop and then is executed in Hadoop as shown below 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP3/Screenshots/ExceutingJarInHadoop.JPG)

### After execution new output file is created in Hadoop which is shown below 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP3/Screenshots/output.JPG)

## Input / Output

### Matrix 1:

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP3/Screenshots/Input1.JPG)

### Matrix 2:

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP3/Screenshots/input2.JPG)

## Output of Multiplication 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP3/Screenshots/output_Multiplication.JPG)

## Map and Reduce Code 

## Map

* The whole program of matrix multiplication is divided into map and reduce phase.
* In map phase we will take 2 matrices that need to be multiplied.
* Figure out which variable needs to be multiplied with what in number according to that row column formula of matrix multiplication.
* Keep these numbers ready and pass it to the reduce phase 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP3/Screenshots/Map.JPG)

## Reduce

* Reduce will take in the list of numbers that need to be multiplied and added to get the result of i * k matrix.
* Reduce phase will do the computation and result will be the matrix multiplication result 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP3/Screenshots/Reduce.JPG)

## Main

This main method will call the mp and reduce phase function calls as shown below 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP3/Screenshots/CallMain.JPG)








