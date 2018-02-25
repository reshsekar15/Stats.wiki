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