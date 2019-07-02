
_Name: Saran Akkiraju_

_Class ID: 1_

_Name: Koushik Katakam_

_Class ID: 11_


**Objective:**

The main objective of this lab assignment is to get the understanding of python and some concepts of machine learning algorithms i.e., classification algorithms like SVM, Naive Bayes, K-Nearest Neighbors, Regression algorithms like multiple linear regression, Clustering techniques like KMeans Clustering, along with their corresponding metrics. 

**Technologies/IDE's used:**

* Python 3.7
* Pycharm IDE


**Workflow:**

The workflow of the any machine learning algorithm in this lab assignment is as follows:

* Choose a dataset
* Pre - process the data
* Split into train and test
* Fitting the model
* Metrics calculation 


**Program 1:**

_Suppose you have a list of tuples as follows:_

[( ‘John’, (‘Physics’, 80)) , (‘ Daniel’, (‘Science’, 90)), (‘John’, (‘Science’, 95)), (‘Mark’,(‘Maths’, 100)), (‘Daniel’, (’History’, 75)), (‘Mark’, (‘Social’, 95))]

_Create a dictionary with keys as names and values as list of (subjects, marks)in sorted order._

{John : [(‘Physics’, 80), (‘Science’, 95)]Daniel : [ (’History’, 75), (‘Science’, 90)]Mark : [ (‘Maths’, 100), (‘Social’, 95)]}

**Python code:**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program1_Code2.JPG)

From the above code,

We have initialized the empty dictionary and then using the conditional and a looping statement, appending the values to the dictionary in a sorted order.

**Output:**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program1_Output.JPG)

**Program 2:**

_Given a string, find the longest substrings without repeating characters along with the length as a tuple Input:_ 

"pwwkew"  Output: (wke,3), (kew,3)

**Python code:**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program2_Code1.JPG)

* Firstly, an empty string is created to store all the non-repeating characters.
* Now, iterate through the input, if the particular character is not available in the empty string just append the character.

**Output:**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program2_Output.JPG)

**Program 3:**

_Write a python program to create any one of the following management systems._

_1. Airline Booking Reservation System (e.g. classes Flight, Person, Employee, Passenger etc.)_

_2. Library Management System(e.g: Student, Book, Faculty, Department etc.)_

Library management System with 5 classes

* Person - Base class
* Student - Inherited class (single inheritance)
* Librarian - Inherited class (single)
* Book - Contains the private variable.
* Borrow_book - Multiple inheritance

**Python code:**

The Person class is as follows:

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program3_Code1.JPG)

Inheritance by Student class:

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program3_Code2.JPG)

Super call:

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program3_Code3.JPG)

private member:

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program3_Code4.JPG)

Multiple inheritance:

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program3_Code5.JPG)

Instances:

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program3_Code6.JPG)

**Output:**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program3_Output1.JPG)

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program3_Output2.JPG)

**Program 4:**

_Create Multiple Regression by choosing a dataset of your choice (again before evaluating, clean the data set with the EDA learned in the class). Evaluate the model using RMSE and R2 and also report if you saw any improvement before and after the EDA._

**Dataset:** sklearn.datasets.load_boston

**Dataset link:** [https://github.com/scikit-learn/scikit-learn/blob/7813f7efb5b2012412888b69e73d76f2df2b50b6/sklearn/datasets/data/boston_house_prices.csv](https://github.com/scikit-learn/scikit-learn/blob/7813f7efb5b2012412888b69e73d76f2df2b50b6/sklearn/datasets/data/boston_house_prices.csv)

**Python code:**

Loading the dataset using pandas:

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program4_Code1.JPG)

Correlation in between features:

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program4_Code2.JPG)

**Output:**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program4_Output1.JPG)

Creating the pivot plots:

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program4_Code3.JPG)

**Output of pivot plots:**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program4_Output2.JPG)
![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program4_Output3.JPG)
![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program4_Output4.JPG)

Fitting the model and calculating the scores:

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program4_Code5.JPG)

**Output before eliminating the features:**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program4_Output11.JPG)

**Output after eliminating the features:**

I observe an increase in the score as we are eliminating the data that are less correlated to the target variable.

## **Common steps for Question 5 and Question 6**

* Read the data from dataset
* Perform EDA (Cleaning the data)
* Split the data into training and test data
* fit the model on training data
* Predict the response on test data
* Evaluate the performance of the Model

## **Question 5:**
**Dataset Choosen**: Cancer
* Perform exploratory data analysis on the data set
![5_1](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program_5_1.PNG)

* Apply the three classification algorithms Naïve Baye’s, SVM and KNN on the chosen data set 
![5_2](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program_5_2.PNG)

* Better Result : **Naive Baye's**

## **Question 6:**
**Dataset Choosen**: Iris
*  Apply K-means on the dataset
*  Visualize the clusters using matplotlib or seaborn
![Kmean](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program_6_1.PNG)

![Kmeans](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program_6_3.PNG)

*  Report which K is the best using the elbow method
![Elbow](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program_6_2.PNG)
**Best K : 3**

*  Standardization(PCA)
![standard](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program_6_4.PNG)

*  Evaluate with silhouette score 
![Silhoutte](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab1/Documentaion/Program_6_5.PNG)


