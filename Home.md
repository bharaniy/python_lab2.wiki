# Python and Deep Learning Course
## Lab 2
### Mohit Sriram Tirumala, Class ID:26 
### Bharani Yellanki, CLass ID:29

## Introduction: 
The objective of the assignment is make one familiar with D/L concepts and trying hands on models using KERAS.

## Objectives:
* Creating and evaluating the model with accuracy and Loss score.
* Creating Convolutional Neural Network models.
* Train text classification & image classification model with different datasets and check the accuracy score for each model.
* Changing hyper parameters and understanding how it reflects the over all accuracy and loss.
* Creating LSTM model for text classification.
* Performing Sentiment Analysis 

## Approach:
* Reading the dataset using pandas module
* Splitting the data into train and test data 
* Normalizing/Preprocessing of data
* Creation of model
* Compiling the model using compile function
* Training the model using fit function
* Evaluation of model
* Printing summary, accuracy and loss

## 1) To create a Sequential Model and to perform Linear Regression using bouston housing dataset. To change the hyper parameters and report the changes by plotting on Tensor Board.

![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/1_output.JPG)

![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/1_no_change.JPG)

Changing the Activation method to 'sigmoid'
![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/2_activation.JPG)

Changing the batchsize from 64 to 256
![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/2_batchsize.JPG)

Changing the learning rate from 0.1 to 0.01
![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/2_lr.JPG)

Changing the optimizer from adam() to sgd
![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/2_sigmoid.JPG)

## 2) Implement Logistic Regression using the heart dataset.
![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/2_normal.JPG)

Changing the batch size
![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/2_real_batchsize.JPG)

Changing the optimizer
![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/2_real_optimizer.JPG)

Changing the activation function
![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/2_sigmoid.JPG)

## 3)Image classification with CNN using Monkey species dataset
![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/3_code.JPG)

![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/3_output.JPG)

## 4)CNN and text classification on Movie reviews dataset
![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/4_code.JPG)

![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/4_output.JPG)

## 5)Creating LSTM model and text classification on Movie reviews dataset
![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/5_code.JPG)

![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/5_output.JPG)

## 6)Comparing the above two results of CNN and LSTM models
![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/5_output.JPG)

![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/4_output.JPG)

CNN performed better compared to LSTM for the dataset. But, LSTM is better than when it comes to text classification than CNN. When the number of epochs were same LSTM performed better than CNN.

## 7)Apply autoencoding on the MNIST dataset
![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/7_code.JPG)

![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/7_output1.JPG)

![](https://github.com/bharaniy/python_lab2/blob/master/Documentation/7_output2.JPG)
