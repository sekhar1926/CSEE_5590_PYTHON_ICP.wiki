# *Python and Deep Learning*
## *Lab Assignment-3*
*TEAM ID :8*

*VIDEO 🔗 : [https://drive.google.com/open?id=191SI32aZuLJlWmGRFjvRFqHWbHC7UjZ9](https://drive.google.com/open?id=191SI32aZuLJlWmGRFjvRFqHWbHC7UjZ9)

*NAME 1: Nimmagadda Sudheer*

*ID: 17*

*NAME 2: Uppalapati Adisekhar*

*ID: 21*

*NAME 3: Mandava Mahesh*

*ID: 15*

## Introduction

* The following assignment focus on how to use Keras Library and also how to build deep learning models for different types of data.

* In this assignment we focus on building neural network models.

## Objectives

* Familiarity in using Keras library.

* Preprocessing the data before feeding it to the model.

* Building CNN models.

* changing the hyper parameters[activation functions, Optimizer, Learning Rate, Batch size].

## Approaches

* Building sequential model using Keras for both linear and logistic regression.

* Building CNN models for Image classification and movie reviews dataset.

* Building LSTM model for movie reviews dataset.

* changing hyper parameters to attain good accuracy.

## Datasets

* [https://www.kaggle.com/ronitf/heart-disease-uci](https://www.kaggle.com/ronitf/heart-disease-uci)

* [https://www.kaggle.com/slothkong/10-monkey-species](https://www.kaggle.com/slothkong/10-monkey-species)

* [https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data](https://www.kaggle.com/c/sentiment-analysis-on-movie-reviews/data)

## Workflow

* Team member-1: completed question 1,2 and video.
* Team member-2: completed question 4,5,6 and documentation.
* Team member-3: completed question 3 and documentation.

## Evaluation and Discussion

**QUESTION-1**

### We build a sequential model on linear regression using Keras. we have taken crime dataset from data.gov to implement linear regression in Keras.

1. Graph on Tensor board.

![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/linear%20tensor%20board.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/linear%20tensor%20board.png?raw=true)

2. plot loss

![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/linear.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/linear.png?raw=true)

### plot after changing learning rate, batch size and optimizer

![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/linear2.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/linear2.png?raw=true)

* After changing the parameters like learning rate, optimizer, activation function and batch size the accuracy decreases in every case.


**QUESTION-2**

### Implemented Logistic regression on heart-disease dataset in Keras.

1. Normalizing the data

![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/Screen%20Shot%202019-04-30%20at%209.20.46%20PM.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/Screen%20Shot%202019-04-30%20at%209.20.46%20PM.png?raw=true)

### plots

### Accuracy
![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/logistic%20accuracy.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/logistic%20accuracy.png?raw=true)

### Loss
![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/logistic%20loss.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/logistic%20loss.png?raw=true)

### precision
![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/logistic%20precision.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/logistic%20precision.png?raw=true)

2. Loss on Tensor board

![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/logistic%20tensor%20board.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/logistic%20tensor%20board.png?raw=true)

![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/logistic%20tensor%20board1.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/logistic%20tensor%20board1.png?raw=true)

3. After changing activation function, optimizer and learning rate the accuracy and loss are recorded as follows.

### Loss
![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/log2%20_loss.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/log2%20_loss.png?raw=true)

### Accuracy
![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/log2_accuracy.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/log2_accuracy.png?raw=true)

* After changing hyper parameters such as optimizer, activation function and learning rate the accuracy decreased.

**QUESTION-3**

### Implemented image classification with CNN model on monkey species dataset.

* Unzipping the dataset

![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/monkey1.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/monkey1.png?raw=true)

![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/monkey2.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/monkey2.png?raw=true)

![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/monkey3.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/monkey3.png?raw=true)

* CNN model for Image classification.

![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/monkey4.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/monkey4.png?raw=true)

* Accuracy and Loss curves.

![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/monkey5.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/monkey5.png?raw=true)

* We got accuracy around 98%.


**QUESTION-4**

### Implemented CNN model on movie-reviews dataset from rotten tomatoes.

* Pre processing the data before feeding into the model

![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/preprocess%204&5.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/preprocess%204&5.png?raw=true)

* Model building

![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/cnn%20model.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/cnn%20model.png?raw=true)

* Accuracy
![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/cnn.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/cnn.png?raw=true)

**QUESTION-5**

### Implemented LSTM model on movie reviews dataset from rotten tomatoes.

* Preprocessing dataset

![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/preprocess%204&5.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/preprocess%204&5.png?raw=true)

* LSTM Model building

![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/lstm.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/lstm.png?raw=true)

* Accuracy

![https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/lstm3.png?raw=true](https://github.com/sekhar1926/CSEE_5590_PYTHON_ICP/blob/master/lab-3/Documentation/lstm3.png?raw=true)


**QUESTION-6**

* We built both the CNN and LSTM models on movie reviews dataset.
* Among them CNN model got better accuracy than LSTM model.
* Accuracy for CNN model = 80%
* Accuracy for LSTM model = 78%
* For both the models we have tried different hyper parameters and we recorded the best accuracy for both the models.



**REFERENCES**

* [https://towardsdatascience.com/building-a-convolutional-neural-network-cnn-in-keras-329fbbadc5f5](https://towardsdatascience.com/building-a-convolutional-neural-network-cnn-in-keras-329fbbadc5f5)

* [https://stackoverflow.com/questions/35861482/nltk-lookup-error/35862172](https://stackoverflow.com/questions/35861482/nltk-lookup-error/35862172)

* [https://richliao.github.io/supervised/classification/2016/11/26/textclassifier-convolutional/](https://richliao.github.io/supervised/classification/2016/11/26/textclassifier-convolutional/)





                                                         THE END