## What is statistical learning? 
Making decisions by learning data based on a set of data points.
Why? 
### Prediction 
>Predict Y based on X
### Inference
>Understand how X influences Y

## Most statistical methods are parametric or non-parametric
> Parametric
>* Make assumption about pattern or shape (eg; Linear model)
>* Train data to find parameters. Most common approach to fitting is Ordinary Least Squares.
>* Reduce the problem to estimating a few parameters. Which works well, even when we have a small dataset.
>* Nevertheless, we could overfit a lot using parametric methods
> What is the difference between OLS and MLE?
>
> Non-parametric
>* Do not make an assumption of the pattern. Therefore, higher chances of accurately defining f.
>* Far more observations required to estimate f

## An important trade-off to be discussed
> Linear Regression is less flexible because we're limited to only generating lines or plane surfaces. However, it > highly interpretable. But the more flexible our method becomes, the less interpretable it is.
> Keeping this in mind, one must choose a selection of models to start with.

## Assessing model accuracy
> Train MSE vs. Test MSE
> We can choose a model with the lowest mean squared error on training data. But the lowest MSE in training data 
> wouldn't necessarily mean that we have the lowest MSE in test data. We care about the validity of our future 
> predictions. Small training MSE but a large test MSE means that we are overfitting our data.This happens when 
> our method of prediction is too flexible. This happens because our statistical learning
> procedure is working too hard to find patterns in the training data, and
> may be picking up some patterns that are just caused by random chance
> rather than by true properties of the unknown function f

## Bias-Variance trade-off
> Error term is composed of variance + random error + squared bias. 
We can think of variance as the error caused by training small samples each time and not the whole population. 
Squared bias is the error caused by using a model that is simple and making some assumptions about the data.
The idea is to minimize variance and squared bias.

## Exercise 1
>For each of parts (a) through (d), indicate whether we would generally
>expect the performance of a flexible statistical learning method to be
>better or worse than an inflexible method. Justify your answer.
>(a) The sample size n is extremely large, and the number of predictors
>p is small.
>* Performance of an flexible method would be higher and more accurate than a inflexible method. We have more data 
> points that would help build an accurate flexible model 
>(b) The number of predictors p is extremely large, and the number
>of observations n is small.
>* An inflexible model would be accurate. We have too few data points and must make assumptions about the 
> structure of our data. Given that our assumption is accurate, we could find f by estimating coefficients for our > predictors.
>(c) The relationship between the predictors and response is highly
>non-linear.
>* Inflexible method would be more accurate. 
>(d) The variance of the error terms, i.e. σ2 = Var(), is extremely
high

## Exercise 2
We now revisit the bias-variance decomposition.
(a) Provide a sketch of typical (squared) bias, variance, training error,
test error, and Bayes (or irreducible) error curves, on a single
plot, as we go from less flexible statistical learning methods
towards more flexible approaches. The x-axis should represent
the amount of flexibility in the method, and the y-axis should
represent the values for each curve. There should be five curves.
Make sure to label each one.
(b) Explain why each of the five curves has the shape displayed in
part (a).
4. You will now think of some real-life applications for statistical learning.
(a) Describe three real-life applications in which classification might
be useful. Describe the response, as well as the predictors. Is the
goal of each application inference or prediction? Explain your
answer.
(b) Describe three real-life applications in which regression might
be useful. Describe the response, as well as the predictors. Is the
goal of each application inference or prediction? Explain your
answer.
(c) Describe three real-life applications in which cluster analysis
might be useful.


## Exercise 3

5. What are the advantages and disadvantages of a very flexible (versus
a less flexible) approach for regression or classification? Under what
circumstances might a more flexible approach be preferred to a less
flexible approach? When might a less flexible approach be preferred?
> A very flexible method has tendencies to overfit - so it may work on 
a population that does not have a high variance. However, if the population 
has a high variance, we lose predictive power with a flexible model.
With an inflexible model, our squared error might be higher but we can 
predict a highly variant population decently. So a flexible model is preferred 
when a population isn't highly variant.

6. Describe the differences between a parametric and a non-parametric
statistical learning approach. What are the advantages of a parametric
approach to regression or classification (as opposed to a nonparametric
approach)? What are its disadvantages?
>Parametric approaches make assumptions about the structure of the data.
Non-parametric approaches (deep learning) are more inflexible methods that attempt 
to fit the data well. 
Parametric approaches work well when the assumptions about the data are close to being
correct. It's disadvantage is that it doesn't work with data (especially some real-world data)
where a structure doesn't exist. We might additionally, lose some predictive power by
making assumptions and using those to build models.

7. The table below provides a training data set containing six observations,
three predictors, and one qualitative response variable.
Obs. X1 X2 X3 Y
1 0 3 0 Red
2 2 0 0 Red
3 0 1 3 Red
4 0 1 2 Green
5 −1 0 1 Green
6 1 1 1 Red
Suppose we wish to use this data set to make a prediction for Y when
X1 = X2 = X3 = 0 using K-nearest neighbors.
(a) Compute the Euclidean distance between each observation and
the test point, X1 = X2 = X3 = 0.
54 2. Statistical Learning
(b) What is our prediction with K = 1? Why?
(c) What is our prediction with K = 3? Why?
(d) If the Bayes decision boundary in this problem is highly nonlinear,
then would we expect the best value for K to be large or
small? Why?