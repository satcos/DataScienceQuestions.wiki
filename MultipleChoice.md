### Multiple Choice Questions

**Let’s suppose we model the Indian map boundary using the following equation: y = f(x) = ax + b, and learn the values of scalars a and b using 100,000 coordinates sampled uniformly from the Indian map boundary. Which of the following problems is our model likely to suffer from?**
1. High bias
1. High variance
1. Low entropy
1. High entropy 

Answer - High Bias

**Consider an A versus B two-class classifier. Recall(A) = 100% implies which of the following:**
1. Precision(A) < 100% 
1. Recall(B) = 100% 
1. Precision(B) < 100% 
1. None of the above 

Answer - Precision(A) < 100%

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

Answer - Multi-Class / Prediction, Also, well on Categorical (1 & 3)

**Decision trees have the following properties**
1. Over-fitting does not occur when decision trees are used
1. They work well with continuous variables
1. Type of input data doesn't matter
1. It's not a parametric method

Answer - Non Parametric, 2-3-4

**k-Means clustering method has the following properties**
1. Each new element refers to a class based on the distance to this class
1. It's not a parametric method
1. Each element belongs just to one class.
1. It's a supervised machine learning method

Answer - 2-3

**Support vector machine is used in the following cases**
1. Binary classification for linear separable classes
1. Multiple classification for linear separable classes.
1. Binary classification for classes that are not linear separable.
1. Finding number of clusters that input points belong to

Answer - 3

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

Answer = 1, 3

**You have two attributes Attribute1 and Attribute2 in a dataset. Attribute2 is always multiple folds larger than Attribute1. What kind of data pre-processing would you apply to ensure that both the attributes are given equal importance by the learning algorithm? Choose all that apply**
1. Standardization	
1. Normalization
1. Min-Max Transformation
1. Log transformation

Answer 2-3-4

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

Answer - 9,57

**Some recommended ways to initialize the weights of a neural network are**
1. Random initialization
1. Small Random initialization
1. Zero initialization
1. Sparse Initialization
1. Batch Normalization
1. Random initialization with variance calibration

Answer - Random

**Some cases where the problem of vanishing gradients could occur are**
1. Relu activation
1. CNN
1. Zero initialization
1. Sigmoid activation
1. RNN

Answer - Sigmoid

**A box contains 731 black balls and 2000 white balls. The following process is to be repeated as long as possible.
Arbitrarily select two balls from the box. If they are of the same colour, throw them out and put a black ball into the box 
(enough extra black balls are available to do this). If they are of different colours, place th white ball back into the box and throw the black ball away.  
Which of the following is correct?**


1. The process can be applied indefinitly without any a prior bound
1. The process will stop with a single white ball in the box
1. The process will stop with a single black ball in the box
1. The proccess will stop with the box emplty
1. None of the above

Answer - The process will stop with a single black ball in the box

**The hour hand and the minute hands of clock meet at noon and again at midnight. In between they meet N times, where N is:**
1. 6
1. 11
1. 12
1. 13
1. None of the above

Answer - None of the above - N = 10

**Given 10 tosses of a coin with probability of head = 0.4 and tail = (1- head probabolity). The probability of at least one head is**
1. (0.4)^10
1. 1 - (0.4)^10
1. 1 - (0.6)^10
1. (0.6)^10
1. 10(0.4)(0.6)^9

Answer - 1 - (0.6)^10

A cube whose faces are colored is split into 1000 small cubes of equal size. The cubes thus obtained are mixed thoroughly.
The probability that a cube drawn at random will have exactly two colored facs is

1. 0.096
1. 0.12
1. 0.104
1. 0.24
1. None of the above

Answer - 1 - (8 * 12 / 1000 = 0.096)


