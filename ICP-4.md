## PYTHON AND DEEP LEARNING CLASS
## IN CLASS PROGRAMMING 4
## NITEESHA KOTHINTI
## CLASS ID : 31

## OBJECTIVE
To exercise different algorithms using the iris dataset given.

## TASK 1
*  Implementing Naive Bayes method using scikit-learn library and use the iris dataset. Use cross validation to create 
   training and testing part and Evaluate the model on testing part.
![](https://github.com/Niteesha97/CS5590PythonDeepLearning/blob/master/ICP%204/DOCUMENTATION/prog%201.PNG)

![](https://github.com/Niteesha97/CS5590PythonDeepLearning/blob/master/ICP%204/DOCUMENTATION/naivebayes.PNG)

Above we have implemented the naive bayes method using the scikit learn library. first we imported the dataset library, metric function, cross validation split function and gaussian model which i have used for the dataset. Load the iris dataset and then we divide the dataset into training and test data  using the cross validation. Now we fit the model with training and test it using test data. We will then calculate the accuracy of the predicted and actual values of the test data.

## TASK 2
* Implement linear SVM method using scikit library and use the iris dataset given.
![](https://github.com/Niteesha97/CS5590PythonDeepLearning/blob/master/ICP%204/DOCUMENTATION/prog%202.PNG)

![](https://github.com/Niteesha97/CS5590PythonDeepLearning/blob/master/ICP%204/DOCUMENTATION/svm%20linear.PNG) 

Above we implemented the svm method using the scikit learn library and same as above the same procedure but here we fit the model and the kernel is used as linear.

From the above outputs we can see that the svm method has the highest accuracy than naive bayes method as in the naive bayes each feature is independent of each other and fit the model accordingly whereas in the svm method we have a model where we find hyperplane with the largest margin that splits the input space into two region. Here the values also change when we change the test_size and random_state and the accuracy  changes time to time.

## TASK 3
* Use the SVM with RBF kernel on the same dataset.
![](https://github.com/Niteesha97/CS5590PythonDeepLearning/blob/master/ICP%204/DOCUMENTATION/prog%203.PNG)

![](https://github.com/Niteesha97/CS5590PythonDeepLearning/blob/master/ICP%204/DOCUMENTATION/rbf%20svm.PNG)

Above we implemented the svm with the rbf kernel method using the scikit learn library and same as the linear kernel the program is executed and the kerne is used as rbf.
Here we get the same accuracy as we have kept the test_size and random_state same but if we change them then the accuracies also changes.

### VIDEO LINK : https://drive.google.com/drive/u/0/folders/1EMnqeWQ0B0S1jHlSDx07bCGmcxPEWQfj


