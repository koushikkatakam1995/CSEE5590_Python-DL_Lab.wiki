Name: Saran Akkiraju

Class ID: 1

Name: Koushik Katakam

Class ID: 11

# Objectives:

**The main objective of this lab assignment is to get the understanding of python and introduction to machine learning algorithms in both supervised and unsupervised techniques.**

1. Implement the Linear Regression with anydata set of your choice (except the datasets being discussed in the classor source code)
a. Show the graph in TensorBoard
b. Plot the loss and then change the below parameter and report your view how the result changes in each case
a.learning rate
b.batch size
c.optimizer
d.activation function

2. Implement Logistic Regression with any data set of your choice.
a. Show the graph in TensorBoard
b. Show the Loss in TensorBoard
c. use score=model.evaluate(x_text,y_test)and then print(‘test accuracy’, score[1])to print the accuracy
d. Change three hyperparameter and report how the accuracy changes

3. Implement the text classification with CNN model on Spam text classification dataset or Reuters dataset.
4. Implement the text classification with LSTM modelon Spam text classification dataset or Reuters dataset.
5. Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text classification based on your results.
6. Implement the image classification with CNN model, with a new dataset which is not used in the class.


## Technologies/IDE's used:

* Python 3.7
* Pycharm IDE
* Spyder

## Summary of the implementation
![Summary](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Summary.PNG)

## Common work flow across all the Programs
**1. Import the required Libraries**

**2. Read the dataset**

**3. Dataset Preprocessing**

**4. Model Creation**

**5. Model Execution**

**6. Model Evaluation**

## Program-1 

**1. Import the required Libraries**
![11](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Code1_1.PNG)

**2. Read the dataset**
![12](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Code1_2.PNG)

**3. Dataset Preprocessing**
![13](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Code1_3.PNG)

**4. Model Creation**
![14](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Code1_4.PNG)

**5. Model Execution**
![15](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Code1_5.PNG)

**6. Model Evaluation**
![16](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Code1_6.PNG)

**Outputs**

### With Initial Hyper Parameters
![O1](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Out1_1.PNG)

![O2](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Out1_2.PNG)

![O3](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Out1_3.PNG)

### With Change in Hyper Parameters
![O5](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Out1_5.PNG)

![O6](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Out1_6.PNG)

![O4](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Out1_4.PNG)

## Program 2

**1. Import the required Libraries**
![21](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Code2_!.PNG)

**2. Read the dataset**
![22](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Code2_2.PNG)

**3. Dataset Preprocessing**
![23](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Code2_3.PNG)

**4. Model Creation**
![24](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/code2_4.PNG)

**5. Model Execution**
![25](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/code2_5.PNG)

**6. Model Evaluation**
![26](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Code2_6.PNG)

**Outputs**

### With Initial Hyper Parameters

![O7](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Out2_1.PNG)

![O8](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Out2_2.PNG)

![O9](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Out2_3.PNG)

### With Change in Hyper Parameters
![O10](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Out2_5.PNG)

![O11](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Out2_6.PNG)

![O12](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Out2_4.PNG)

## Program 3

**1. Import the required Libraries**
![31](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Code3_!.PNG)

**2. Read the dataset**
![32](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Code3_2.PNG)

**3. Dataset Preprocessing**
![33](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Code3_3.PNG)

**4. Model Creation**
![34](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Code3_4.PNG)

**5. Model Execution**
![35](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Code3_5.PNG)

**Outputs**
![O13](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Out3_!.PNG)

![O14](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Out3_2.PNG)

## Program 4

**1. Import the required Libraries**

![31](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Code3_!.PNG)

**2. Read the dataset**

![32](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Code3_2.PNG)

**3. Dataset Preprocessing**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program3_code1.JPG)

**4. Model Creation**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program4_code.JPG)

**5. Model Execution**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program3_code3.JPG)




**Outputs**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Out3_!.PNG)

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program4_output.JPG)

## Program 5 

While comparing the text classification for both CNN and RNN, CNN has given us slightly the good results. The reason may be configured as RNN works for long sequences because of having a good memory whereas the CNN works fine for the short sequences. As the given dataset have short sequences probably less than 500 number for each sentence so, that would be the reason for CNN to be performed best. 

## Program 6

**1. Import the required Libraries**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program6_output1.JPG)

**2. Read the dataset**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program6_output2.JPG)

**3. Dataset Preprocessing**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program6_output3.JPG)

**4. Model Creation**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program6_code1.JPG)

**5. Model Execution**


**6. Model Evaluation**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program6_output4.JPG)

**Outputs**

![](https://github.com/koushikkatakam1995/CSEE5590_Python-DL_Lab/blob/master/Lab_2/Documentation/Program6_output.JPG)