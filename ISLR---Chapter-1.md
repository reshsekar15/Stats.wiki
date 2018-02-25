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
