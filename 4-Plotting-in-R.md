#Plotting in R

At this point it is natural to ask: How can one visualise data within R?

The simple (and somewhat unsatisfactory) answer to this is to use the `plot()` function. However, once one has visualised the data there still exists the problem of interpreting it.

Say we've constructed a linear model, Mod1, relating some y to some x. When we call the plot function on this model, four graphs will be produced which can be navigated through by pressing the enter/return key.

```R
> Mod1 = lm(y~x)
> plot(Mod1)
```

