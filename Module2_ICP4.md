#  Big Data Programming and Application Module 2 ICP 4
### Submitted by: Pallavi Desai

## Objective 

* To do spark streaming using Log File Generator
* To do spark streaming for TCP Socket

## Introduction 

* Spark Streaming is done using log file generator
* Spark Streaming is done by receiving from a data server listening on a TCP socket
* Spark Streaming is an extension of the core Spark API 
* It enables scalable, high-throughput, fault-tolerant stream processing of live data streams
* Spark Streaming provides a high-level abstraction called discretized stream or DStream
* It represents a continuous stream of data.

## Configuration 

* We should enable telnet using "dism /online /Enable-Feature /FeatureName:TelnetClient" command 
* I configured netcat from this github link:

[Click here to get to the Github link](https://github.com/rsanchez-wsu/jfiles/wiki/Windows-10-Telnet-&-NetCat)

## Approach 

## Part 1 : Using Log File Generator

### Log file taking in the input from lorium text file and putting them in 30 log files 

* Spark Streaming is done using log file generator
* This program takes in the input text file and  generates the log files that consists of part of that text file 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP4/docs/1i.jpeg)

### Input Text file

* Log file takes in this input text and creates log file

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP4/docs/lo.jpeg) 

### Streaming program taking in those 30 log files and performing word count

* Taking in the input from those 30 log files streaming performs word count 
* Using spark functions word count is performed 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP4/docs/2.jpeg) 

## Part 2 : Using TCP Socket 

### Input to the wordcount 

* Using netcat input is sent to the program 
* It is sent to local port of 15

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP4/docs/nc.jpeg)

### Word Count Program Listening to port 15 and performing word count 

* It is listening to port number 15
* It takes in the input and performs wordcount using spark functions 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP4/docs/w.jpeg)

## Output

## Part 1 : Using Log File Generator

### Log files created from log program 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP4/docs/1.jpeg)

### Streaming program taking log files and performing word count 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP4/docs/1o.jpeg)

## Part 2 : Using TCP Socket 

### Output of word count file using TCP Streaming 

![](https://github.com/pallavidesai/BigDataProgramming/blob/master/Module2/ICP4/docs/wo.jpeg)







 