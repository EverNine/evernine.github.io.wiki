# Basic Concepts
### 1. What is AI?
+ Acting humbanly: The Turing test approach
+ Thinking humanly: The cognitive modeling approach
+ Thinking rationaly: the "laws of thought" approach
+ Acting rationalty: the rational agent approach

### 2. Turing test
+ A computer passes the test if a human interrogator, after posing somewritten questions, can not tell whether the written responses come from a person or from a computer.

### 3. Strong AI and Weak AI
+ Phibsophers use the term **weak AI** for the hypothesis that machines could possibly behave intelligently, and **strong AI** for the hypothesis that such machines would count as having actual minds.

### 4. Supervised learning approach (predictive approach)
+ Regression, classification (SVM)
+ Traing phase (learning phase), prediction phase
+ Traing set (with target vector), test set
+ Binary classification, multiclass classification

### 5. Unsupervised learning approch (descriptive approach)
+ Knowledge discovery
+ Clustering, density estimation, dimensionality reduction (manifold learning)
+ Traing set (without target vector), test set

### 6. Reinforcement learning
### 7. Error function
+ SSE (the sum-of-squares error)

![](http://evernine.github.io/img/wiki/ai/sse.png)

+ RMS (the root-mean-sqare error)

![](http://evernine.github.io/img/wiki/ai/rms.png)

### 8. Over-fitting phenomenon

![](http://evernine.github.io/img/wiki/ai/ofp.png)

+ How to control?
+ ***Regularizationg (penalty term), Bayesian approach (prior), CV...***
+ Shrinkage methods: ridge regression (wight decay)

### 9. Model comparison (model selection)
+ validation set, Cross-validation (CV)
    + The technique of *S*-fold cross-validation, illustrated here for the case of *S* = 4, involves takeing the avaliable data and partitioning it into *S* groups (in the simpliest case these are of equal size). Then *S* - 1 of the groups are used to train a set of models that are then evaluated on the remaining gourp. This procedure is then repeated for all *S* possible choices for the held-out group indicated here by the red blocks, and the performance scores from the *S* runs are then averaged.

　　　　![](http://evernine.github.io/img/wiki/ai/cv.png)

### 10. The curse of dimensionality
+ Divide the input space into regular cells

![](http://evernine.github.io/img/wiki/ai/cod1.png)
![](http://evernine.github.io/img/wiki/ai/cod2.png)
![](http://evernine.github.io/img/wiki/ai/cod3.png)

### 11. Frequentist vs. Bayesian statistics
+ View probabilities in terms of the frequencies of random, repeatable events.

　　　　![](http://evernine.github.io/img/wiki/ai/fre.png)

+ Probabilities provide a quantification of uncertainty and make rational coherent inference.

　　　　![](http://evernine.github.io/img/wiki/ai/bay.png)

### 12. Likelihood function
+ It expresses how probable the observed data set is for different settings of the parameter vector w.
+ The likelihood is not a probability distribution over w, and its integral with respect to w does not (necessayily) equal one.
+ Maximum Likelihood - ML (widely used frequentist estimator)
    + <font color="blue">Maximizing the likelihood is equivalent to minimizing the error (e.g. SSE)</font>
    + <font color="red">iid (independentand identically distributed)</font>
+ Maximum posterior - MAP

### 13. Decision regions, decision boundaries (decision surface)
### 14. Linearly separable
### 15. Loss function (cost function, -utility function), loss matrix
+ Minimize the average loss:
    + ![](http://evernine.github.io/img/wiki/ai/lkj.png), fork=j, other 1.

　　　　![](http://evernine.github.io/img/wiki/ai/lf.png)

### 16. Reject option
+ Threshold θ
+ θ=1: reject all
+ For K clasees, θ < 1/K: no examples rejected

　　　　![](http://evernine.github.io/img/wiki/ai/ro.png)

### 17. Discriminant function
### 18. Generative models and discriminative models
### 19. Relative entropy (Kullback-Leibler divergence or KL divergence)

　　　　![](http://evernine.github.io/img/wiki/ai/kl.png)

### 20. Conjugacy and Conjugate priors
+ Posteriord distribution has the same functional form as the prior.
+ **The mean of a Gaussian ↔ another Gaussian**
+ Beta distribution ↔ Binomial distribution
+ Dirichlet distribution ↔ multinomial distribution

### 21. Exponential family of distribution
### 22. Mahalanobis distance
　　　　![](http://evernine.github.io/img/wiki/ai/md.png)

### 23. Covariance matrix and precision matrix
+ The inverse of the covariance matrix

### 24. Parametric and non-param etric models
+ Probability distributions have specific functional forms governed by a small number of parameters.
+ There is few assumptions about the form of the distribution.

### 25. Jacobian matrix
### 26. Linear models
+ Linear model

　　　　![](http://evernine.github.io/img/wiki/ai/lm.png)

+ Linear basis function model

　　　　![](http://evernine.github.io/img/wiki/ai/lfm.png)

+ Generalized linear model
    + ![](http://evernine.github.io/img/wiki/ai/glm.png)
    + Activation function and link function
    + logistic sigmoid function and logit function

### 27. The Fisher's criterion
+ maximize the separation between the projected class means as well as the inverse of the total with in-class variance.
+ Generalized Rayleigh quotient. Between-class covariance matrix and with-in class covariance matrix

　　　　![](http://evernine.github.io/img/wiki/ai/fc.png)

### 28. The perception criterion
　　　　![](http://evernine.github.io/img/wiki/ai/pc.png)

### 29. The probit regression
+ Use CDF of N(x|0,1) to construt an activation function (Inverse probit function)

### 30. The Laplace Approximation
+ Find a Gaussian approximation q(z) which is created on a mode of the distribution p(z)

### 31. Kernal function
　　　　![](http://evernine.github.io/img/wiki/ai/kf.png)
+ symmetric function
+ How to construct kernel functions?
+ Kernel trick
+ The simplest kernal function:

　　　　![](http://evernine.github.io/img/wiki/ai/skf.png)
