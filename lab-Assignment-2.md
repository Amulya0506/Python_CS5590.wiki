                                        Lab Assignment-2
**Objective:**
**To predict the model using Linear Discriminant Analysis and differentiating Logistic Regression and Linear Discriminant Analysis.**
**To implement SVM classification with Linear kernel and RBF kernel methods**
**To implement lemmatization and bigram on text using NLTK**
**To apply K nearest neighbor algorithm(KNN) and analyze the accuracy with change of amount of K**

**Task 1: Linear Discriminant Analysis:**

Code Snippet:

Approach:
I have considered iris data set available in scikit-learn library. Iris has 3 labels(classes) 'setosa', 'versicolor', 'virginica' and four features Sepal Length, Sepal Width, Petal Length and Petal Width. Partitioned the data as 60% train data and 40% test data. Applied Linear Discriminant Analysis model on training data and predicted the test label values based on the LDA classifier. Then calculated the accuracy of the model.

Both Logistic regression, Linear Discriminant Analysis are appropriate for linear classification technique, i.e. models associated with linear boundaries between the groups. Logistic regression is a classification algorithm limited to only two-class classification problems. It is often used when we aren’t even interested in categorization but in getting the probability ratios for each variable. If you have more than two classes then Linear Discriminant Analysis is the preferred linear classification technique. In the case of iris data set, it has 3 classes.

Output: