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
