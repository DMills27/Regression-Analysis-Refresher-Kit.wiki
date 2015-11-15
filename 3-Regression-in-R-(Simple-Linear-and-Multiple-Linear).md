#Regression in R

###Simple Linear Regression
In this section we're going to discuss how to use R to perform tasks involving linear and multiple linear regression. We know from part 2 how to import data from a .csv or .txt file. So for the remainder of this section I will use the built-in data sets which R comes with. In particular, I'll be using the `mtcars` dataset.

```
> data()
> data(mtcars)
> mtcars
                     mpg cyl  disp  hp drat    wt  qsec vs am gear carb
Mazda RX4           21.0   6 160.0 110 3.90 2.620 16.46  0  1    4    4
Mazda RX4 Wag       21.0   6 160.0 110 3.90 2.875 17.02  0  1    4    4
Datsun 710          22.8   4 108.0  93 3.85 2.320 18.61  1  1    4    1
Hornet 4 Drive      21.4   6 258.0 110 3.08 3.215 19.44  1  0    3    1
Hornet Sportabout   18.7   8 360.0 175 3.15 3.440 17.02  0  0    3    2
Valiant             18.1   6 225.0 105 2.76 3.460 20.22  1  0    3    1
Duster 360          14.3   8 360.0 245 3.21 3.570 15.84  0  0    3    4
Merc 240D           24.4   4 146.7  62 3.69 3.190 20.00  1  0    4    2
Merc 230            22.8   4 140.8  95 3.92 3.150 22.90  1  0    4    2
Merc 280            19.2   6 167.6 123 3.92 3.440 18.30  1  0    4    4
Merc 280C           17.8   6 167.6 123 3.92 3.440 18.90  1  0    4    4
Merc 450SE          16.4   8 275.8 180 3.07 4.070 17.40  0  0    3    3
Merc 450SL          17.3   8 275.8 180 3.07 3.730 17.60  0  0    3    3
Merc 450SLC         15.2   8 275.8 180 3.07 3.780 18.00  0  0    3    3
Cadillac Fleetwood  10.4   8 472.0 205 2.93 5.250 17.98  0  0    3    4
Lincoln Continental 10.4   8 460.0 215 3.00 5.424 17.82  0  0    3    4
Chrysler Imperial   14.7   8 440.0 230 3.23 5.345 17.42  0  0    3    4
Fiat 128            32.4   4  78.7  66 4.08 2.200 19.47  1  1    4    1
Honda Civic         30.4   4  75.7  52 4.93 1.615 18.52  1  1    4    2
Toyota Corolla      33.9   4  71.1  65 4.22 1.835 19.90  1  1    4    1
Toyota Corona       21.5   4 120.1  97 3.70 2.465 20.01  1  0    3    1
Dodge Challenger    15.5   8 318.0 150 2.76 3.520 16.87  0  0    3    2
AMC Javelin         15.2   8 304.0 150 3.15 3.435 17.30  0  0    3    2
Camaro Z28          13.3   8 350.0 245 3.73 3.840 15.41  0  0    3    4
Pontiac Firebird    19.2   8 400.0 175 3.08 3.845 17.05  0  0    3    2
Fiat X1-9           27.3   4  79.0  66 4.08 1.935 18.90  1  1    4    1
Porsche 914-2       26.0   4 120.3  91 4.43 2.140 16.70  0  1    5    2
Lotus Europa        30.4   4  95.1 113 3.77 1.513 16.90  1  1    5    2
Ford Pantera L      15.8   8 351.0 264 4.22 3.170 14.50  0  1    5    4
Ferrari Dino        19.7   6 145.0 175 3.62 2.770 15.50  0  1    5    6
Maserati Bora       15.0   8 301.0 335 3.54 3.570 14.60  0  1    5    8
Volvo 142E          21.4   4 121.0 109 4.11 2.780 18.60  1  1    4    2

```

Suppose we want to see if there is a relationship between mpg and disp. Recall from the lab that to access an attribute of the already imported dataset we use the `$` operator. Let's create two variables to store them in

```R
> miles = mtcars$mpg
> displ = mtcars$disp
```
Now, we have everything we need to create our linear model. By typing the command

```R
> Mod = lm(miles~displ)
> Mod

Call:
lm(formula = miles ~ displ)

Coefficients:
(Intercept)        displ  
   29.59985     -0.04122 
```
we will obtain the linear model

![](http://mathurl.com/qhofqwd.png)

where ![](http://mathurl.com/kt496dt.png) is the number of miles traveled and ![](http://mathurl.com/2az2c7m.png) refers the displacement achieved.
As you should have already known the coefficients were obtained through [linear least squares estimation](https://en.wikipedia.org/wiki/Least_squares). Now, having obtained a linear model from our data set, we can now calculate a number of things using R built-in functions.

Firstly, the `summary()` function, when applied to our linear model gives us a lot of information.

```R
> summary(Mod)

Call:
lm(formula = miles ~ displ)

Residuals:
    Min      1Q  Median      3Q     Max 
-4.8922 -2.2022 -0.9631  1.6272  7.2305 

Coefficients:
             Estimate Std. Error t value Pr(>|t|)    
(Intercept) 29.599855   1.229720  24.070  < 2e-16 ***
displ       -0.041215   0.004712  -8.747 9.38e-10 ***
---
Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1 

Residual standard error: 3.251 on 30 degrees of freedom
Multiple R-squared: 0.7183,     Adjusted R-squared: 0.709 
F-statistic: 76.51 on 1 and 30 DF,  p-value: 9.38e-10 
```  

This table needs some explanation.

Ideally, the regression residuals would have a perfect, normal distribution. These
statistics help you identify possible deviations from normality. The orthogonal least squares (OLS) algorithm
is mathematically guaranteed to produce residuals with a mean of zero. Hence the
sign of the median indicates the skew’s direction, and the magnitude of the median
indicates the extent. In this case the median is negative, which suggests some skew
to the left.
If the residuals have a nice, bell-shaped distribution, then the first quartile (1Q)
and third quartile (3Q) should have about the same magnitude. In this example,
the larger magnitude of 3Q versus 1Q (1.6272 versus -2.2022) indicates a slight
skew to the right in our data, although the negative median makes the situation
less clear-cut. The Min and Max residuals offer a quick way to detect extreme outliers in the data,
since extreme outliers (in the response variable) produce large residuals.

The p-value here refers to the p-value used for a two-tail test, if you are conducting an experiment where a one tail test needs to be used this p-value needs to be divided by 2. 

The `signif. codes` section refers to the range in which the respective values lie, for example, the significant code  `‘***’` means the range lies between 0 and 0.001 ,i.e, in the interval ![](http://mathurl.com/o7x5umy.png) and so on and so fourth. 

**Prediction and Confidence intervals**

There are in general *two ways* to construct confidence intervals in R:
* The function `confint()`,by default, would provide us with a 95% confidence interval for the coefficients of our linear model.
* the function `predict()` can also be used to generate prediction intervals.

*Examples*
```R
> confint(Mod)
                  2.5 %      97.5 %
(Intercept) 27.08843246 32.11127705
displ       -0.05083797 -0.03159227
> confint(Mod, "displ",level=0.95)
            2.5 %      97.5 %
displ -0.05083797 -0.03159227
> predict(Mod, interval="confidence",level=0.95)
> predict(Mod, interval="prediction",level=0.95)
> predict(Mod, data.frame(displ=20), interval="confidence",level=0.95)
```

In the first example we see `confint()` returning a 95% confidence interval (it's default action) for the parameters of our linear model. 

In the second example, we've added an additional two parameters which is possible since `confin()` is an [overloaded function](https://en.wikipedia.org/wiki/Function_overloading). The `"displ"` parameter in this case restricts the confidence intervals to the coefficients of the response variable. It may seem trivial here but its use is more appreciated in the context of multiple regression where it would be possible to obtain confidence intervals for the coefficients for each of the response variables.

The two examples following the previously mentioned one showcase the `predict()` function. Notice that those two functions will produce a list of fitted values and their corresponding confidence/prediction intervals. The fitted values are produced from the the values of the displacement under our linear model.

Finally, the last `predict()` function produces a  point estimate and the corresponding confidence interval around the point estimate of the displacement at 20. Take note that of the second parameter as the `data.frame()` [wrapper](https://en.wikipedia.org/wiki/Wrapper_function) is necessary for this to produce the correct output.

###Multiple Linear Regression