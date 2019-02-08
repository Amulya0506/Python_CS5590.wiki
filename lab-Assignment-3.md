                                           Lab Assignment-3

**Objective:**
To implement the Logistic Regression using Tensor board and observe the loss & accuracy by changing the hyperparameters

To implement Word Embeddings and observe the average loss by changing the hyperparameters

To plot the tensor graph in TensorBoard

**Task 1: Logistic Regression-Tensorflow:**

Code Snippet:

Approach:

We considered the csv dataset with two labels ‘Iris-setosa’, ‘Iris-versicolor’ and has four features. Defined the placeholders initially and feed the data in session run. Defined weights with [4,1] dimension. Since it has two classes it’s a binary logistic regression. To map predicted values to probabilities, we use the sigmoid function and we use sigmoid cross-entropy cost function. To minimize the loss, we used GradientDescentOptimizer. We segmented the data for training and testing. Finally calculated the loss and accuracy of test data for each iteration.

Output for set: Learning rate: 0.3, batch size = 50

Graph: number of iterations vs Accuracy:

**Observations:**

**Hyperparameters Sets:**

Set 1:
Learning Rate: 0.01, Number of iteration = 250

Outputs: 

epoch:  245 loss: 0.803493  train_acc: 0.187500  test_acc: 0.150000

epoch:  246 loss: 0.788997  train_acc: 0.187500  test_acc: 0.150000

epoch:  247 loss: 0.759049  train_acc: 0.187500  test_acc: 0.150000

epoch:  248 loss: 0.759992  train_acc: 0.187500  test_acc: 0.150000

epoch:  249 loss: 0.746343  train_acc: 0.187500  test_acc: 0.150000

epoch:  250 loss: 0.768922  train_acc: 0.187500   test_acc: 0.150000

Set 2: 
Learning Rate: 0.5, Number of iteration = 250

epoch:  250 loss: 0.046807  train_acc: 1.000000   test_acc: 1.000000

Set 3:
Learning Rate:0.2

epoch:  250 loss: 0.114095  train_acc: 1.000000   test_acc: 1.000000

Set 4:
Learning Rate:0.1

epoch:  250 loss: 0.216514  train_acc: 1.000000   test_acc: 1.000000

**We observed that with increase in the learning rate loss has decreased and accuracy increased.**