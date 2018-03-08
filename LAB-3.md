## Author
### Abdoh Jabbari
### University of Missouri-Kansas City   
##  Objective
The following assignment focus on to make one familiar with python machine learning, such as Linear Discriminant Analysis(LDA), Implement Support Vector Machine classification, summarizing a text file using natural language processing (nltk) and k nearest neighbor algorithm.
## Features
#### Code1: Linear Discriminant Analysis (LDA)
The feature we use in this code is to import multiple library and classes from those libraries such as numpy, pandas, and sklearn libraries and the classes such as Linear Discriminant Analysis, and train_test_split. In this part, splitting the dataset to training and testing sets, and split the data to 20% testing data, 80% training data to check the different can happened between the training sets and machine learning testing sets. 

#### Code2: Support Vector Machine classification (SVM)
In this code, we just imported one library learn and two classes SVM, datasets, metrics, and train_test_spli. First, we loaded datasets.load_digits from skylearn, and then we split the dataset to training and testing sets and also we split the data into 20% testing data, 80% training data. Then we apply SVC with Linear kernel and with RBF kernel. Then we compare the accuracy of the model on both models.  

#### Code3: Summarize a text file using natural language processing (nltk)
In this code, we worked on importing text file and using natural language processing (nltk), to get into the text file and bring out multiple functions such as reading the text and then apply lemmatization on the words, using the bigram on the text, calculating the word frequency, and choosing top five bi-grams that has been repeated most. 


#### Code4: k Nearest neighbor algorithm
In this code we imported K Neighbors Classifier from sklearn library, to apply k nearest neighbor algorithm into our code to find the K accuracy, and how would changing the value of K could affect the accuracy.   

## Configuration
The configuration environment used in this work is Python 3.6 with Spyder 3.2.4 installed and configured on Win 10 pro workstation.

## Deployment

### The deployment in each part done in a couple of steps: 
#### Software and tools
Install python 3.6
Install and configure Spyder 3.2.4 as Python IDL
#### Libraries and Models 
#### Code1
* import numpy
* import matplotlib.pyplot as plt
* import pandas as pd
* from sklearn.model_selection import train_test_split
* from sklearn.preprocessing import StandardScaler
* from sklearn.discriminant_analysis import LinearDiscriminantAnalysis as LDA
* from sklearn.linear_model import LogisticRegression
* from sklearn.metrics import confusion_matrix
* from matplotlib.colors import ListedColormap
#### Code2
* from sklearn import svm, datasets,metrics
* from sklearn.cross_validation import train_test_split
#### Code3
* import re, collections
* from nltk.tokenize import wordpunct_tokenize,sent_tokenize,word_tokenize
* from nltk.tag import pos_tag
* from nltk.stem import WordNetLemmatizer
#### Code4
* from sklearn.neighbors import KNeighborsClassifier
* from sklearn import datasets, metrics
* from sklearn.model_selection import train_test_split

## Input/output (screenshots)
### Linear Discriminant Analysis (LDA)
![](https://github.com/jabbarigit/Pyth-DL/blob/master/LAB3_Doc/pics/Cod1_1.PNG)
![](https://github.com/jabbarigit/Pyth-DL/blob/master/LAB3_Doc/pics/Cod1_2.PNG)
![](https://github.com/jabbarigit/Pyth-DL/blob/master/LAB3_Doc/pics/Cod1_3.PNG)
![](https://github.com/jabbarigit/Pyth-DL/blob/master/LAB3_Doc/pics/Cod1_4.PNG)

### Support Vector Machine classification (SVM)
![](https://github.com/jabbarigit/Pyth-DL/blob/master/LAB3_Doc/pics/Cod2_1.PNG)
![](https://github.com/jabbarigit/Pyth-DL/blob/master/LAB3_Doc/pics/Cod2_2.PNG)
### Summarize a text file using natural language processing (nltk)
![](https://github.com/jabbarigit/Pyth-DL/blob/master/LAB3_Doc/pics/Cod3_1.PNG)
![](https://github.com/jabbarigit/Pyth-DL/blob/master/LAB3_Doc/pics/Cod3_2.PNG)
### k nearest neighbor algorithm
![](https://github.com/jabbarigit/Pyth-DL/blob/master/LAB3_Doc/pics/Cod4_1.PNG)
![](https://github.com/jabbarigit/Pyth-DL/blob/master/LAB3_Doc/pics/Cod4_2.PNG)

Implementation including the code snippet
## Code1: Linear Discriminant Analysis (LDA)
![](https://github.com/jabbarigit/Pyth-DL/blob/master/LAB3_Doc/snip/1_1.PNG)

in this code is to import multiple library and classes from those libraries such as numpy, pandas, and sklearn libraries and the classes such as Linear Discriminant Analysis, and train_test_split. In this part, splitting the dataset to training and testing sets, and split the data to 20% testing data, 80% training data to check the different can happened between the training sets and machine learning testing sets. 

## Code2: Support Vector Machine classification (SVM)
![](https://github.com/jabbarigit/Pyth-DL/blob/master/LAB3_Doc/snip/2.PNG)
In this code, we just imported one library learn and two classes SVM, datasets, metrics, and train_test_spli. First, we loaded datasets.load_digits from skylearn, and then we split the dataset to training and testing sets and also we split the data into 20% testing data, 80% training data. Then we apply SVC with Linear kernel and with RBF kernel. Then we compare the accuracy of the model on both models.  

## Code3: Summarize a text file using natural language processing (nltk)
In this code, we worked on importing text file and using natural language processing (nltk), to get into the text file and bring out multiple functions such as reading the text and then apply lemmatization on the words, using the bigram on the text, calculating the word frequency, and choosing top five bi-grams that has been repeated most. 
### PartA
![](https://github.com/jabbarigit/Pyth-DL/blob/master/LAB3_Doc/snip/3_1.PNG)
### PartB
![](https://github.com/jabbarigit/Pyth-DL/blob/master/LAB3_Doc/snip/3_2.PNG)
## Code4: k Nearest neighbor algorithm
![](https://github.com/jabbarigit/Pyth-DL/blob/master/LAB3_Doc/snip/4.PNG)
In this code we imported K Neighbors Classifier from sklearn library, to apply k nearest neighbor algorithm into our code to find the K accuracy, and how would changing the value of K could affect the accuracy.   


## Limitation
The limitation is this lab was in some case where the modules are not very clear on why we got certain results and the algorithms behind each class models are not easy to understand. 
## References
* http://archive.ics.uci.edu/ml/index.php
* https://www.youtube.com/watch?v=8vEEeFgVWPw&t=5s
* https://www.youtube.com/watch?v=Vxw1b8f_yts
* https://github.com/rashmitripathi/Machine_Learning_From_Sctrach/blob/master/LDA/LDA.pdf
* https://www.youtube.com/watch?v=hGWKwxvzpAQ&index=2&list=PL2yCeGM10HrW4gX6taaawvrmXO_JsgaRE
* https://www.youtube.com/channel/UCGD8R7ct8cQfMMuUFImqDdQ


