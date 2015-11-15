**Some notes on p-values, F-statistics etc.**

![](http://mathurl.com/3kwwdyh.png) (coefficient of determination)

`Multiple R-squared: 0.4981, Adjusted R-squared: 0.4402`

![](http://mathurl.com/3kwwdyh.png) is a measure of the model’s quality. Bigger is better. Mathematically, it is the fraction of the variance of y that is explained by the regression model. The remaining
variance is not explained by the model, so it must be due to other factors (i.e.,
unknown variables or sampling variability). In this case, the model explains 0.4981
(49.81%) of the variance of y, and the remaining 0.5019 (50.19%) is unexplained.
That being said, I strongly suggest using the adjusted rather than the basic ![](http://mathurl.com/3kwwdyh.png). The
adjusted value accounts for the number of variables in your model and so is a more
realistic assessment of its effectiveness. In this case, then, I would use 0.4402, not
0.4981.

![](http://mathurl.com/qycsylx.png) statistic

`F-statistic: 8.603 on 3 and 26 DF, p-value: 0.0003915`

The ![](http://mathurl.com/qycsylx.png) statistic tells you whether the model is significant or insignificant. The model is significant if any of the coefficients are nonzero (i.e., ![](http://mathurl.com/ng9f8wz.png) if  for some i). It is
insignificant if all coefficients are zero ![](http://mathurl.com/ppdmygj.png). Conventionally, a p-value of less than 0.05 indicates that the model is likely significant
(one or more βi are nonzero) whereas values exceeding 0.05 indicate that
the model is likely not significant. Here, the probability is only 0.000391 that our
model is insignificant. That’s good.
Most people look at the R2 statistic first. The statistician wisely starts with the
F statistic, for if the model is not significant then nothing else matters.

**Bonferri and Schaffe simulataneous confidence intervals**

still trying to find a concise way to explain this