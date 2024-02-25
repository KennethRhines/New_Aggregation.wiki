From Miruna Clinciu, Teaching Assistant, MIT, Designing & Building AI Products and Services, Feb 23, 2024

Miruna Clinciu (She/Her) , Ken Rhines
Designing and Building AI Products and Services
February 22, 2024 at 8:02am
 
I hope this message finds you well.

Hi there,

In response to numerous inquiries regarding additional learning materials, I have compiled a list of resources for those who wish to delve deeper into the realm of machine learning.

It's important to note that while these materials can offer valuable insights, the comprehensive information provided in the course videos and content should be more than sufficient for a thorough understanding

==========

# Machine Learning - short description + resources

# 1. Gradient descent
Gradient Descent is an algorithm that solves optimization problems using first-order iterations. Since it is designed to find the local minimum of a differential function, gradient descent is widely used in machine learning models to find the best parameters that minimize the model's cost function.

Let’s say you are playing a game where the players are at the top of a mountain, and they are asked to reach the lowest point of the mountain. Additionally, they are blindfolded. So, what approach do you think would make you reach the lake?

Tthe sloppiness of the hill is high at the top, one single slip, and you are done! The sloppiness when you reach the bottom of the hill is minimal or close to or equal to zero, the same scenario works in Mathematics as well.

## Resources:

What Does Gradient Descent Actually Mean

https://www.analyticsvidhya.com/blog/2020/10/what-does-gradient-descent-actually-mean/  Links to an external site.
Gradient Descent Algorithm and Its Variants

https://towardsdatascience.com/gradient-descent-algorithm-and-its-variants-10f652806a3Links to an external site.
Optimization Methods GD

https://github.com/y33-j3T/Coursera-Deep-Learning/blob/master/Improving%20Deep%20Neural%20Networks%20Hyperparameter%20tuning,%20Regularization%20and%20Optimization/week6/Optimization_methods_v1b.ipynbLinks to an external site.
https://medium.com/@jackyfeng530/machine-learning-gradient-descent-8681c40d27c3Links to an external site.


# 2. Learning Rate
- the learning rate is a tuning parameter in an optimization algorithm that determines the step size at each iteration while moving toward a minimum of a loss function

If the learning rate is too high then it bounces to convex function but not reached local minimum efficiently

If the learning rate is too small then it reached to local minimum but it takes too much time

It must be chosen carefully to end up with local minima.

If the learning rate is too high, we might OVERSHOOT the minima and keep bouncing, without reaching the minima
If the learning rate is too small, the training might turn out to be too long
a) Learning rate is optimal, model converges to the minimum

b) Learning rate is too small, it takes more time but converges to the minimum

c) Learning rate is higher than the optimal value, it overshoots but converges ( 1/C < η <2/C)

d) Learning rate is very large, it overshoots and diverges, moves away from the minima, performance decreases on learning

## Resources:

Understand the Impact of Learning Rate on Neural Network Performance

https://machinelearningmastery.com/understand-the-dynamics-of-learning-rate-on-deep-learning-neural-networks/Links to an external site.


# 3. Batch-Gradient Descent (Vanilla)

It is also called as vanilla gradient descent technique. In this technique we calculates the error at each observation but perform the update only when all observation done evaluating

Batch gradient descent technique is computationally expensive technique. It is very slow and large data-sets does not load into memory.

# 4. Stochastic Gradient Descent (SGD)
SGD performs the weight updates on each observation with every iterations. here we first need to shuffle the data-set so that we get completely randomised data set.

As our data-set is randomised data-set and error and weight updated for each example gradient weights are arriving at global minima instead of stuck in local minima.

SGD is faster than batch gradient technique. This technique also computationally redundant because it computes each example at a time

SGD is noisy - Due to frequent updates, the steps taken towards the minima are very noisy. This can often lean the gradient descent into other directions. Also, due to noisy steps, it may take longer to achieve convergence to the minima of the loss function.

# 5. Mini-Batch Gradient Descent

This technique is a combination of sgd and batch gradient technique. First it split the data-set into small batches and then perform updates on each batches. Here as we take data in batch samples it removes the noise which is variance of the weight update. It is speedy technique as compared to both batch and sgd method.

## Resources:

Gradient descent: Why and How ?

https://medium.com/analytics-vidhya/gradient-descent-why-and-how-e369950ae7d3#:~:text=Mini%2DBatch%20Gradient%20Descent%20%3A%2D,perform%20updates%20on%20each%20batches Links to an external site..


# 6. Cost function

In the case of gradient descent, the objective is to find a line of best fit for some given inputs, or X values, and any number of Y values, or outputs. A cost function is defined as:

Cost function - function that maps an event or values of one or more variables onto a real number intuitively representing some “cost” associated with the event.

## Resources:

https://medium.com/@lachlanmiller_52885/understanding-and-calculating-the-cost-function-for-linear-regression-39b8a3519fcbLinks to an external site.


# 7. Transformer

A transformer is a deep learning Links to an external site.model that adopts the mechanism of self-attention Links to an external site., differentially weighting the significance of each part of the input data.

## Resources:

https://www.theaidream.com/post/transformer-neural-network-in-deep-learning-explained

# 8. Self-attention
A self-attention module works by comparing every word in the sentence to every other word in the sentence, including itself, and reweighing the word embeddings of each word to include contextual relevance. It takes in n word embeddings without context and returns n word embeddings with contextual information.

## Resources:

https://towardsdatascience.com/an-intuitive-explanation-of-self-attention-4f72709638e1Links to an external site.


# 9 & 10. Regularization L1/L2

Overfitting is a phenomenon that occurs when a machine learning or statistics model is tailored to a particular dataset and is unable to generalise to other datasets. This usually happens in complex models, like deep neural networks.

Regularisation is a process of introducing additional information in order to prevent overfitting.

A linear regression model that implements L1 norm for regularisation is called lasso regression, and one that implements (squared) L2 norm for regularisation is called ridge regression.

L2 - combats overfitting by forcing weights to be small, but not making them exactly 0.
L1 regularization penalizes the sum of absolute values of the weights, whereas L2 regularization penalizes the sum of squares of the weights.
The L1 regularization solution is sparse. The L2 regularization solution is non-sparse.
L2 regularization doesn’t perform feature selection, since weights are only reduced to values near 0 instead of 0. L1 regularization has built-in feature selection.
L1 regularization is robust to outliers, L2 regularization is not.
L1 regularization gives output in binary weights from 0 to 1 for the model’s features and is adopted for decreasing the number of features in a huge dimensional dataset.
L2 regularization disperse the error terms in all the weights that leads to more accurate customized final models.
The main intuitive difference between the L1 and L2 regularization is that L1 regularization tries to estimate the median of the data while the L2 regularization tries to estimate the mean of the data to avoid overfitting.


# 11. Difference between Discriminative and Generative Models

Discriminative models draw boundaries in the data space, while generative models try to model how data is placed throughout the space. A generative model focuses on explaining how the data was generated, while a discriminative model focuses on predicting the labels of the data.

Discriminative models:

Logistic regression
Scalar Vector Machine (SVMs)
‌Traditional neural networks
‌Nearest neighbor
Conditional Random Fields (CRFs)
Decision Trees and Random Forest
Generative Models:

‌Naïve Bayes
Bayesian networks
Markov random fields
‌Hidden Markov Models (HMMs)
Latent Dirichlet Allocation (LDA)
Generative Adversarial Networks (GANs)


## Resources:

2023’s Best Guide to Descriptive & Generative Machine Learning Models

https://www.analyticsvidhya.com/blog/2021/07/deep-understanding-of-discriminative-and-generative-models-in-machine-learning/Links to an external site.


# 12. Logistic Regression

Logistic regression is applied to predict the categorical dependent variable. In other words, it's used when the prediction is categorical, for example, yes or no, true or false, 0 or 1.

## Resources:

Conceptual Understanding of Logistic Regression for Data Science Beginners

https://www.analyticsvidhya.com/blog/2021/08/conceptual-understanding-of-logistic-regression-for-data-science-beginners/Links to an external site.


# 13. Bias - Variance Tradeoff

Bias is the simplifying assumptions made by the model to make the target function easier to approximate. Variance is the amount that the estimate of the target function will change given different training data.

“Bias and variance are complements of each other” The increase of one will result in the decrease of the other and vice versa.

## Resources:

Gentle Introduction to the Bias-Variance Trade-Off in Machine Learning

https://machinelearningmastery.com/gentle-introduction-to-the-bias-variance-trade-off-in-machine-learning/Links to an external site.

# 14. Normalization

The goal of normalization is to transform features to be on a similar scale.

# 15. Gradient boosting

Gradient boosting is a machine learning boosting type. It strongly relies on the prediction that the next model will reduce prediction errors when blended with previous ones.

# 16. Naive-Bayes

A Naive Bayes classifier is a probabilistic machine learning model that’s used for classification task.

Based on the Bayes theorem.

Bayes Theorem:

Using Bayes theorem, we can find the probability of A happening, given that B has occurred. Here, B is the evidence and A is the hypothesis. The assumption made here is that the predictors/features are independent. That is presence of one particular feature does not affect the other. Hence it is called naive.

## Resources:

What’s ‘naive’ about Naive Bayes Classifier?

https://pub.towardsai.net/whats-naive-about-naive-bayes-classifier-dab83d98dfe0Links to an external site.


# 17. Linear Regression

Linear regression Links to an external site.is an analysis that assesses whether one or more predictor variables explain the dependent (criterion) variable. The regression has five key assumptions:

Linear relationship (There must be a linear relationship between the outcome variable and the independent variables. Scatterplots can show whether there is a linear or curvilinear relationship.)

Multivariate normality (Multivariate Normality–Multiple regression assumes that the residuals are normally distributed.)

No or little multicollinearity Links to an external site.(Multicollinearity occurs when two or more independent variables are highly correlated with one another in a regression model. )

No auto-correlation (No autocorrelation refers to a situation in which no identifiable relationship exists between the values of the error term.)

Homoscedasticity Links to an external site.(This assumption states that the variance of error terms are similar across the values of the independent variables. A plot of standardized residuals versus predicted values can show whether points are equally distributed across all values of the independent variables.)

## Resources:

Patterns of Autocorrelation

https://www.dummies.com/article/business-careers-money/business/economics/patterns-of-autocorrelation-156434/Links to an external site.


# 18. Decision Tree

A decision tree is a non-parametric supervised learning algorithm, which is utilized for both classification and regression tasks. It has a hierarchical, tree structure, which consists of a root node, branches, internal nodes and leaf nodes.

A decision tree starts with a root node, which does not have any incoming branches. The outgoing branches from the root node then feed into the internal nodes, also known as decision nodes. Based on the available features, both node types conduct evaluations to form homogenous subsets, which are denoted by leaf nodes, or terminal nodes. The leaf nodes represent all the possible outcomes within the dataset.

## Resources:

What is a Decision Tree?

https://www.ibm.com/uk-en/topics/decision-treesLinks to an external site.


# 19. K-means

The working of the K-Means algorithm is explained in the below steps:

Step-1: Select the number K to decide the number of clusters.

Step-2: Select random K points or centroids. (It can be other from the input dataset).

Step-3: Assign each data point to their closest centroid, which will form the predefined K clusters.

Step-4: Calculate the variance and place a new centroid of each cluster.

Step-5: Repeat the third steps, which means reassign each datapoint to the new closest centroid of each cluster.

Step-6: If any reassignment occurs, then go to step-4 else go to FINISH.

Step-7: The model is ready.

## Elbow Method

It executes the K-means clustering on a given dataset for different K values (ranges from 1-10).
For each value of K, calculates the WCSS value.
Plots a curve between calculated WCSS values and the number of clusters K.
The sharp point of bend or a point of the plot looks like an arm, then that point is considered as the best value of K.


# 20. Random Forest Importance

Random Forests is a kind of a Bagging Algorithm that aggregates a specified number of decision trees. The tree-based strategies used by random forests naturally rank by how well they improve the purity of the node, or in other words a decrease in the impurity (Gini impurity) over all trees. Nodes with the greatest decrease in impurity happen at the start of the trees, while notes with the least decrease in impurity occur at the end of trees. Thus, by pruning trees below a particular node, we can create a subset of the most important feature

# 21. Principal Components Analysis (PCA)

Standardize the range of continuous initial variables
Compute the covariance matrix to identify correlations
Compute the eigenvectors and eigenvalues of the covariance matrix to identify the principal components
Create a feature vector to decide which principal components to keep
Recast the data along the principal components axes


# 22. SVM

https://web.mit.edu/6.034/wwwbob/svm-notes-long-08.pdfLinks to an external site.
https://www-users.cse.umn.edu/~kumar001/dmbook/slides/chap4_svm.pdfLinks to an external site.
https://web.mit.edu/6.034/wwwbob/svm-notes-long-08.pdfLinks to an external site.
https://phillipi.github.io/6.882/2020/notes/6.036_notes.pdfLinks to an external site.
https://www.youtube.com/watch?v=gUzEN2TxnxELinks to an external site.



# BOOKS and Courses:

- Introduction to Data Mining by Michael Steinbach, Pang-Ning Tan, and Vipin Kumar
Link: https://www-users.cse.umn.edu/~kumar001/dmbook/

- Artificial Intelligence: A Modern Approach 3rd + 4th versions
Link: https://github.com/yanshengjia/ml-road/blob/master/resources/Artificial%20Intelligence%20-%20A%20Modern%20Approach%20(3rd%20Edition).pdf

- Pattern Recognition and Machine Learning by Christopher Bishop
Link: https://www.microsoft.com/en-us/research/uploads/prod/2006/01/Bishop-Pattern-Recognition-and-Machine-Learning-2006.pdf

- Deep Learning by Ian Goodfellow and Yoshua Bengio and Aaron Courville
Link https://www.deeplearningbook.org/

LSTM http://colah.github.io/posts/2015-08-Understanding-LSTMs/
CNN https://e2eml.school/how_convolutional_neural_networks_work.html
Math for Gradients: https://medium.com/swlh/understand-the-math-for-neural-networks-ae4f75c7ccd9
Math DL: https://explained.ai/matrix-calculus/

A/B testing:
https://medium.com/@talraviv/please-please-dont-a-b-test-that-980a9630e4fb

Data drift vs Model drift
https://deepchecks.com/data-drift-vs-concept-drift-what-are-the-main-differences/
https://www.datacamp.com/tutorial/understanding-data-drift-model-drift

Concept drift
https://www.coursera.org/lecture/gcp-production-ml-systems/concept-drift-kcTDO?utm_source=link&utm_medium=page_share&utm_content=vlp&utm_campaign=top_button

Understanding Neural Networks =>

Network Depth: Depending on the problem, shallow networks might be sufficient.
We consider deep neural networks when we have more than 3 layes.
However, we have problems associated with deep neural networks: vanishing or exploding gradients

Number of neurons: Too few neurons may cause underfitting, while too many can lead to overfitting.
https://machinelearningmastery.com/introduction-to-regularization-to-reduce-overfitting-and-improve-generalization-error/
Check this thread: https://www.researchgate.net/post/why_the_prediction_or_the_output_of_neural_network_does_not_change_during_the_test_phase
https://www.linkedin.com/pulse/choosing-number-hidden-layers-neurons-neural-networks-sachdev

Other resources:
http://neuralnetworksanddeeplearning.com/
https://tanthiamhuat.files.wordpress.com/2018/03/deeplearningwithpython.pdf
https://machinelearningmastery.com/deep-learning-with-python/
http://silverio.net.br/heitor/disciplinas/eeica/papers/Livros/[Chollet]-Deep_Learning_with_Python.pdf
https://news.mit.edu/2017/explained-neural-networks-deep-learning-0414
https://www.deeplearningbook.org/