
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

**Program 5:**

_Pick any dataset from the dataset sheet in the class sheet or online which includes both numeric and non-numeric features_

_a. Perform exploratory data analysis on the data set (like Handling null values, removing the features not correlated to the target class, encoding the categorical features, ...)_

_b. Apply the three classification algorithms Naïve Baye’s, SVM and KNN on the chosen data set and report which classifier gives better result._

**Dataset:** Car Evaluation Data Set from UC Irvine Machine Learning Repository

**Dataset Link:** [http://archive.ics.uci.edu/ml/datasets/Car+Evaluation ](http://archive.ics.uci.edu/ml/datasets/Car+Evaluation )

**Features:** 
 
> buying    -  v-high, high, med, low

> maint     -  v-high, high, med, low

> doors     -  2, 3, 4, 5-more

> persons   -  2, 4, more

> lug_boot  -   small, med, big

> safety    -   low, med, high

**Target variable:**

> class values - unacc, acc, good, vgood

**Python code:**

**Importing required libraries**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program5_code1.PNG)

**Output:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program5_output7.PNG)

**Label encoder:**

So, there is non-null value in the dataset need to be handle.

* encoding the categorical features There is all object type data in dataset, even for doors and person, which are already numbers in dataset.
* So, I transform them into numeric features. 
* Based on the dataset features, I assign the number to them like:
number 0,1,2,3 to low, med, high, v-high in feature buying 
number 0,1,2,3 to low, med, high, v-high in feature maint 
number 6 to 5-more in feature doors 
number 6 to more in feature persons 
number 0,1,2 to small, med, big in feature lug_boot 
number 0,1,2 to low, med, high in feature safety 
And target
number 0,1,2,3 to unacc, acc, good, vgood in feature class value 

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program5_code2.PNG)

**Correlation:**

* removing the features not correlated to the target class
* In this part, I calculated the correlation betweem each feature and target.(numeric data)

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program5_code3.PNG)

**Output plots of correlating features:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program5_output1.PNG)
![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program5_output2.PNG)
![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program5_output3.PNG)
![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program5_output4.PNG)
![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program5_output5.PNG)
![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program5_output6.PNG)

**Creating features and target variable:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program5_code4.PNG)

**Gaussian NB Model:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program5_code5.PNG)

**SVM Model:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program5_code6.PNG)

**KNN Model**:

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program5_code7.PNG)

**Output scores of all the models:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program5_output8.PNG)

From the result, we can see that the SVM model is the best with highest accuracy for both training dataset and testing dataset!

**Program 6:**

_Choose any dataset of your choice. Apply K-means on the dataset and visualize the clusters using matplotlib or seaborn._

_a. Report which K is the best using the elbow method._

_b. Evaluate with silhouette score or other scores relevant for unsupervised approaches (before applying clustering clean the data set with the EDA learned in the class)_

**Python code:**

**Importing libraries:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program6_code1.PNG)

**Checking nulls:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program6_code2.PNG)

**Output:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program6_output3.PNG)

**Creating features and target:**
![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program6_code3.PNG)

**Elbow Method:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program6_code4.PNG)

**Output:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program6_output1.PNG)

**Performing PCA:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program6_code6.PNG)

**Output of clustering:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program6_output2.PNG)

**Before PCA result:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program6_output4.PNG)

**After PCA score and result:**

![](https://github.com/SaitejaswiK/CSEE5590_Python-DL_Lab/blob/master/Lab_1/Documentation/Program6_output5.PNG)


