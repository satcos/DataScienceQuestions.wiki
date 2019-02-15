### Explain the Assumptions and violations of k-means clustering
***
### Give use cases of k-means and k-medoids
***
### How to compute correlation with categorical variables?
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

### What is cross entropy? Information Gain, Gini Index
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

![Logistic Regression Hypothesis](https://latex.codecogs.com/png.latex?%5CLARGE%20h_%5Ctheta%28x%29%20%3D%20%5Cfrac%7B1%7D%7B1%20&plus;%20e%5E%7B%5Csum%7B%5Ctheta_i%20x_i%7D%7D%7D)

Logistic Regression Hypothesis is given in the above equation. By setting all values of X to zero except xi element and solve for theta i, repeat the above step for all element of x.

***

### What is RBM and What are it's application?

[http://imonad.com/rbm/restricted-boltzmann-machine/](http://imonad.com/rbm/restricted-boltzmann-machine/)

[http://blog.echen.me/2011/07/18/introduction-to-restricted-boltzmann-machines/](http://blog.echen.me/2011/07/18/introduction-to-restricted-boltzmann-machines/)

***

### Will it be of any use if PCA is applied to data which is not linearly separable?
***
### What are the assumptions of decision tree?
***
### How missing values are handled in decision tree?
***
### What is surrogate variable in decision tree ?
***
### How to compute importance of variable in decision tree?
***
### How do you evaluate decision tree result ?

































