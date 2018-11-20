# Deep Learning ICP 5

## Submitted By : Pallavi Desai - 6

## Video Link
### https://youtu.be/9BIQlX-MZPs 

## Objective 

* To check how performance of our model changes by adding more convolutional layer
* Visualize the graph and loss with TensorBoard
* Predict the first 4 image of the test data
* Print the actual label for those 4 images

## Introduction

* Used cifar10 dataset for image prediction
* Size of rectifier activation function is 3×3
* Size of Max Pool layer is 2×2
* Used Dropout layer at 20%

## Description 

## Scenario 1 : 
## Accuracy = 42.71 %

![](https://github.com/pallavidesai/PythonDeepLearningICP/blob/master/DLICP5/document/WithoutChanging.PNG)

When we have following convolution layer with following hyper parameter.

![](https://github.com/pallavidesai/PythonDeepLearningICP/blob/master/DLICP5/document/scenario1.PNG)

First we will import necessary libraries 

![](https://github.com/pallavidesai/PythonDeepLearningICP/blob/master/DLICP5/document/import.PNG)

We will fit the model and test accuracy using train and test data set 

![](https://github.com/pallavidesai/PythonDeepLearningICP/blob/master/DLICP5/document/model.PNG) 

## Scenario 2 :

## Accuracy = 55.93 %

I added following convolution layers to my code

![](https://github.com/pallavidesai/PythonDeepLearningICP/blob/master/DLICP5/document/convolution.PNG)

Result changed when compared to previous model. Accuracy increased

![](https://github.com/pallavidesai/PythonDeepLearningICP/blob/master/DLICP5/document/WithChanging.PNG)

![](https://github.com/pallavidesai/PythonDeepLearningICP/blob/master/DLICP5/document/WithoutChanging1.PNG)

More Convolution layers are added like below 

![](https://github.com/pallavidesai/PythonDeepLearningICP/blob/master/DLICP5/document/withchnage.PNG)

## Reason for increased efficiency

* Adding more layers will help you to extract more features
* And hence adding more hidden layers, it will give more accuracy
* Adding layers increases the number of weights in the network, ergo the model complexity. 

## Visualize the graph and loss with TensorBoard

## Accuracy Graph

![](https://github.com/pallavidesai/PythonDeepLearningICP/blob/master/DLICP5/document/TensorflowAcc.PNG)

## Loss Graph

![](https://github.com/pallavidesai/PythonDeepLearningICP/blob/master/DLICP5/document/Tensorflowloss.PNG)

## Tensorflow Graph

![](https://github.com/pallavidesai/PythonDeepLearningICP/blob/master/DLICP5/document/Tensorflowgraph.PNG)

## Predict the first 4 image of the test data

* To the above model, few lines of extra code was added
* Data Augmentation is done as shown below

![](https://github.com/pallavidesai/PythonDeepLearningICP/blob/master/DLICP5/document/p1.PNG)

Label in the data set is printed along with the predicted value is as shown below

![](https://github.com/pallavidesai/PythonDeepLearningICP/blob/master/DLICP5/document/p2.PNG)

Below Image shows results of it

![](https://github.com/pallavidesai/PythonDeepLearningICP/blob/master/DLICP5/document/p3.PNG)

## Reference 

https://gist.github.com/hiepph/8c679cdf5910dff2bebc0d1332dfa9a3
 












