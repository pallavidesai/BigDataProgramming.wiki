# Big Data Programming ICP 5

## Objective 

* Use Sqoop to import and export mySQL Tables to HDFS.
* Create Hive Tables through HQL Script , Use Sqoop to import and export tables to Relational Databases
* Perform three queries from databases

## Approach 

## Use Sqoop to import and export mySQL Tables to HDFS

### Step 1 : Create database

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP5/CreateDatabase.JPG)
   
## Step 2: Create table and populate it

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP5/CreatingTable.JPG)

### Step 3 : Import the table into HDFS from SQL

Query : sqoop import --connect jdbc:mysql://localhost/db1 --username root --password cloudera --table acad --m 1  --target-dir /sqoopimports/ --as-textfile --direct --split-by number

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP5/Import.JPG)

### Step 4 : Export the table from HDFS to SQL

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP5/export.JPG)

## Create Hive Tables through HQL Script, Use Sqoop to import and export tables to Relational Databases

Step 1 : Create Hive Tables through HQL Script

Step 2 :  Use Sqoop to import from Relational Databases

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP5/hiveImport.JPG)

Step 3 :  Use Sqoop to export to Relational Databases

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP5/hiveExport.JPG)

## Perform three queries from databases

### Query 1 : Pattern Identifier 

This is the query that recognizes pattern 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP5/Query1.JPG)

### Query 2 : Word Count 

I am writing a user-defined function 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP5/Query2.JPG)

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP5/Query2_SQL.JPG)

### Query 3 : Analysis 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/ICP5/Query3.JPG)



