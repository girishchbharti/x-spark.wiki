### Aim:

Complete all the questions given below using Spark Shell or creating an SBT application using 
Spark dependencies. 
 
**Format of Data​:** 

* First Column: Project Code
* Second Column: Title of Page
* Third Column: Number of Requests
* Fourth Column: Size of the content returned
 
**Eg: A line of the dataset is as follows:** 
 
`aa 2,4­Dinitrophenylhydrazine/en/Brady%27s_test 1 4680`

Here:
* Project Code: ­ aa
* Page Title: ­ 2,4­Dinitrophenylhydrazine/en/Brady%27s_test
* Number of Requests: ­ 1
* Size of the Content: ­ 4680
 
### Questions: 

**Q1​. Create an RDD (Resilient Distributed Dataset) named ​pagecounts​ from the input file.**
 
**Q2​. Get the 10 records from the data and write the data which is getting printed/displayed.**
 
**Q3​. How many records in total are in the given data set?**
 
**Q4​. The second field is the “project code” and contains information about the language of the pages. For example, the project code “en” indicates an English page. Derive an RDD containing only English pages from ​pagecounts​.**
 
**Q5​. How many records are there for English pages?**
 
**Q6. ​Find the pages that were requested more than 200,000 times in total.**

### Input File​:

The Input File for completing the assignment can be downloaded from here:­ 
[Sample Data File](https://dumps.wikimedia.org/other/pagecounts­raw/2015/2015­12/pagecounts­20151201­220000 .gz) 


### Solutions:

Here is link for the solutions:

[Assignment 1 Solutions](https://github.com/girishchbharti/x-spark/blob/master/src/main/scala/com/knoldus/spark/sessions/assignments/Assignment1.scala)