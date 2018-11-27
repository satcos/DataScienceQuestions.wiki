### Explain the Assumptions and violations of K-means clustering
***
### How do you know if one algorithm is better than other?
In the context of Mathematical algorithms, its space and time complexity can be used to compare the algorithms. In the context of Machine Learning algorithm, its capabilities to model complex decision boundaries can be used to compare.
***
### What is the difference between Gradient Boosting and Random Forest?
Random Forest use bootstrapping method for training/testing and decision trees for prediction. Bootstrapping simply means generating random samples from the dataset with replacement. Every bootstrapped sample has a corresponding hold out or ‘out-of-bag’ sample which is used to test. This means that if you generate 100 bootstrapped samples, each time you will get a set of predictions. Final prediction is simply the average of all 100 predictions.

When using a boosting technique, We are free to use any algorithm, it could be decision tree, or NN or KNN or SVM. Now lets look at how is training/testing done here. Boosting methods also produce multiple random samples, but it is done more thoughtfully. The subsequent samples depend on weights given to records in the previous sample which did not predict correctly - hence called weak learners. The final prediction is also not a simple average of all 100 predictions, but a weighted average.

[Analytics Vidhya Reference](https://discuss.analyticsvidhya.com/t/what-is-the-fundamental-difference-between-randomforest-and-gradient-boosting-algorithms/2341/2)
***

### Explain the difference between bagged and boosting models.
The key difference is in the sampling technique.
In bagging, uniform random samples with replacement are taken, individual classifier are independent of each other.
In booting, data points are weighted based on performance of previous classifier on the data point.
Boosting is sequential where as bagging is parallel.
***

### What is cross entropy?
[Best answer from stackoverflow](https://stackoverflow.com/questions/41990250/what-is-cross-entropy/41990932#41990932)
***

### Define parametric and non-parametric methods. Give some examples
Parametric methods have a set of fixed parameters that determine a probability model. Example linear regression, identifying set of slope and intercept is enough to define the regression.

The term non-parametric (roughly) refers to the fact that the amount of stuff we need to keep in order to represent the hypothesis h grows linearly with the size of the training set
A non parametric model can capture more subtle aspects of the data. It allows more information to pass from the current set of data that is attached to the model at the current state, to be able to predict any future data. The parameters are usually said to be infinite in dimensions and so can express the characteristics in the data much better than parametric models. It has more degrees of freedom and is more flexible. A Gaussian mixture model for example has more flexibility to express the data in form of multiple gaussian distributions and another example is locally weighted regression.
***

### What is over fitting?
***

### What is the degree of freedom for lasso?
***

### Given an executable of trained logistic regression model, how do you find coefficients? You can run the model with any input and observe the output but can not get the internals.

![Logistic Regression Hypothesis](https://www.latex4technics.com/imgtemp/esrdvb-1.png?1538116377)

Logistic Regression Hypothesis is given in the above equation. By setting all values of X to zero except xi element and solve for theta i, repeat the above step for all element of x.

***

### What is RBM and What are it's application?

[http://imonad.com/rbm/restricted-boltzmann-machine/](http://imonad.com/rbm/restricted-boltzmann-machine/)

[http://blog.echen.me/2011/07/18/introduction-to-restricted-boltzmann-machines/](http://blog.echen.me/2011/07/18/introduction-to-restricted-boltzmann-machines/)

***

### Let’s suppose we model the Indian map boundary using the following equation: y = f(x) = ax + b, and learn the values of scalars a and b using 100,000 coordinates sampled uniformly from the Indian map boundary. Which of the following problems is our model likely to suffer from?
1. High bias
1. High variance
1. Low entropy
1. High entropy 
***

### Consider an A versus B two-class classifier. Recall(A) = 100% implies which of the following: *
1. Precision(A) < 100% 
1. Recall(B) = 100% 
1. Precision(B) < 100% 
1. None of the above 
****

Multiple Choice Questions

**Normalization is one of the parts of data pre-processing. We do it in order to:**
1. Features scaling
1. Improve performance of machine learning algorithm to be applied further
1. Remove elements from set with missing value.
1. Filling missing values in input data by average value

**Advantages of Naive Bayes classifier are**
1. It perform well in multi class prediction.
1. It perform well in case of dependent predictors.
1. It perform well in case of categorical input variables compared to numerical variable(s)
1. It perform well in case of categorical variable which was not observed in training data set.

**Decision trees have the following properties**
1. Over-fitting does not occur when decision trees are used
1. They work well with continuous variables
1. Type of input data doesn't matter
1. It's not a parametric method

**k-Means clustering method has the following properties**
1. Each new element refers to a class based on the distance to this class
1. It's not a parametric method
1. Each element belongs just to one class.
1. It's a supervised machine learning method

**Support vector machine is used in the following cases**
1. Binary classification for linear separable classes
1. Multiple classification for linear separable classes.
1. Binary classification for classes that are not linear separable.
1. Finding number of clusters that input points belong to

**Logistic regression is used in the following cases**

1. There are set of vectors. Each of them belongs to one of the two classes. First class has label 'Yes' second 'No'. For new vector we should say for which class it belongs to.
1. For input vector predict target value in case nonlinear dependency between input and output variables.
1. There are set of vectors. Each of them belongs to one of the two classes. First class has label 'Yes' second 'No'. For new vector we should calculate probability that it belongs to class with label 'Yes'.
1. For detecting most significant feature(attribute) in the input vector of attributes.

**Linear regression is used in the following cases**
1. For input vector predict continuous target value
1. It is allow to detect degree of influence input vector attribute x_i on the target value y
1. When we make assumption that dependency between input and output data is linear
1. For linear separable classes detect if input vector belongs to first or to the second class

**You have two attributes Attribute1 and Attribute2 in a dataset. Attribute2 is always multiple folds larger than Attribute1. What kind of data pre-processing would you apply to ensure that both the attributes are given equal importance by the learning algorithm? Choose all that apply**
1. Standardization	
1. Normalization
1. Min-Max Transformation
1. Log transformation

**You are learning a logistic regression model with 1000 attributes. You would like to get a sparse solution for the coefficients. How could you achieve this?**
1. By Applying PCA
1. Chi-square feature selection
1. L1 Regularization
1. L2 Regularization

**When applied to different validation dataset composed of 100,000 records, your final model has the following confusion matrix when predicting the value of the churned field:**
**True positive: 15,000**
**True negative: 79,000**
**False positive: 1,000**
**False negative: 5,000**

**What is the accuracy and the recall of this model?**

1. Accuracy: 84% Recall: 75%
1. Accuracy: 94% Recall: 98.75%
1. Accuracy: 94% Recall: 75%
1. Accuracy: 84% Recall: 98.75%

**What can you try to do to improve this new model?**

1. Use regularization in your cost function
1. Remove one or more feature from the dataset
1. Acquire or engineer more features in the dataset
1. Collect more data

**You are learning a logistic regression model with 1000 attributes. You would like to avoid giving too much weightage to very few attributes. How could you achieve this?**

1. By Applying PCA
1. Chi-square feature selection
1. L1 Regularization
1. L2 Regularization


**I have a 3-layer neural network with seven inputs, two hidden layers of 4 neurons each and one neuron in the output layer. When we say N-layer neural network, we do not count the input layer. The layers are fully connected and a bias is used for each node in the hidden layers. What is the total number neurons and total of learnable parameters in this network?**
1. 16, 57
1. 8, 48
1. 10, 51
1. 9, 57

**Some recommended ways to initialize the weights of a neural network are**
1. Random initialization
1. Small Random initialization
1. Zero initialization
1. Sparse Initialization
1. Batch Normalization
1. Random initialization with variance calibration

**Some cases where the problem of vanishing gradients could occur are**
1. Relu activation
1. CNN
1. Zero initialization
1. Sigmoid activation
1. RNN

***































