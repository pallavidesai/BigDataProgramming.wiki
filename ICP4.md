# Big Data Programming  ICP 4
## Submitted by : Pallavi Desai

## Contents

1. Objective 
2. Introduction
3. Query Execution

## Objective 

* Create Hive Tables and Perform Queries for Use Case based on Petrol Data.
* Create Hive Tables and Perform Queries for Use Case based on Olympics Data. 

## Introduction

* Hive is a data warehousing system to store structured data on Hadoop file system and provides an easy query these data by execution Hadoop MapReduce plans. 
* In this ICP I am executing Hive QL.

## Query Execution 

## Use Case-1:

### Create petrol table

create table petrol (ID_Distributer STRING,Name_Distributer STRING,amt_IN STRING,amt_OUT STRING,vol_IN INT,vol_OUT INT,year INT)  row format delimited  fields terminated by ","  stored as textfile;

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP4/1Query1.JPG)

### Load datset into table 

load data local inpath ‘/home/cloudera/ICP4/petrol.txt’ into table petrol;

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP4/1Loading.JPG)

Problem 1: What is the total amount of petrol in volume sold by every distributor?

Query 1: SELECT Name_Distributer,SUM(vol_OUT) FROM petrol GROUP BY Name_Distributer;

## Query Execution - 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP4/1.Query1.JPG)

## Query Result -

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP4/1.Query1Result.JPG)

Problem 2:Which are the top 10 distributors ID’s for selling petrol and also display the amount of petrol sold in volume by them individually?

Query 2: SELECT ID_Distributer,vol_OUT FROM petrol order by vol_OUT desc limit 10;

## Query Execution - 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP4/1.Query2.JPG)

## Query Result -

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP4/1.Query2Result.JPG)

Problem 3:Find real life 10 distributor name who sold petrol in the least amount?

Query 3: SELECT ID_Distributer,vol_OUT FROM petrol order by vol_OUT limit 10;

## Query Execution - 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP4/1.Query3.JPG)

## Query Result -

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP4/1.Query3Result.JPG)

Problem 4:The constraint to this query is the difference between volumeIN and volumeOuT is illegal in real life if greater than 500. As we see all distributors are receiving patrols on every next cycle.List all distributors who have this difference, along with the year and the difference which they have in that year.

Query 4: SELECT Name_Distributer,(vol_IN-vol_OUT) as Difference,year FROM petrol GROUP  BY Name_Distributer,Difference,year having (vol_IN - vol_OUT) > 500;

## Query Execution - 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP4/1.Query4.JPG)

## Query Result -

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP4/1.Query4Result.JPG)



