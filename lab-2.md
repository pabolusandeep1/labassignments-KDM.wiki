# Name: SANDEEP PABOLU
# Assignment 2 
## Class ID:19
## UMKC ID:16230088

LAB ASSIGNMENT #2
1.	In Class Question
Generate the output (changes or transformations in the data) manually when the following Spark tasks are applied on the input text. Show your output in details.

Input: 
The dog saw John in the park
The little bear saw the fine fat trout in the rocky brook.

Spark Tasks:
a.	Map vs FlatMap
b.	Map Reduce
c.	Group by Starting Letter (Draw diagram how the spark methods used changes the data similar wordcount diagram as shown below)
Ans.
 

 



2.	In Class Question
Write a simple spark program to read a dataset and group each word by the starting letter of its lemmatized word (in this exercise, we assume case-not-sensitive).
a.	Write a function F in Java using CoreNLP to extract Lemmatized Words 
b.	Call the function F from a Spark Transformation function
c.	Use 1 (c) diagram to guide the rest of the task.

Ans.


3.	Take home Question
Create a simple question answering system as an extension of the dataset and tasks done in (2).  Continuation from Tutorial 1B. Make sure to use at least two Spark Transformations and two Spark Actions.


a.	Use the Question Type 
(https://en.wikipedia.org/wiki/Interrogative_word). Suggestions are When, Who, What. Also try your questions with Google Search engine (https://google.com) or the Yahoo Answer Demo (https://answers.yahoo.com/)



b.	Spark Implementation for Step III in the above diagram (How to process the Data)

i.	For Step III, Part 1 Reading Dataset: Use spark methods to read the dataset. (Hint: Check Tutorial 2B ppt)
ii.	For Step III, Part 2 Processing Dataset: Use the spark’s transformation and actions to call the coreNLP function.

Draw a process diagram for spark methods used (similar to the word count diagram) to guide you through the coding process. Include your diagram in your report.

