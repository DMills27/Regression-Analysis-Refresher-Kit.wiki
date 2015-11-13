#Basic Functions in R

In this section I will briefly go through some data types and functions in R.

R has five basic or "atomic" classes of objects:
* Character
* Numeric (real numbers)
* Integer
* Complex
* Logical (True/False)

##Creating Vectors
* The `c()` function can be used to create a vector of objects 
* Alternatively vectors could be created from the `vector()` function

*Examples*
```R
> x <- c("a", "b", "c", "c", "d", "a")
> x[1]
[1] "a"
> x[2]
[1] "b"
> x[1:4]
[1] "a" "b" "c" "c"
> x[x > "a"]
[1] "b" "c" "c" "d"
> u <- x > "a"
> u
[1] FALSE TRUE TRUE TRUE TRUE FALSE
> x[u]
[1] "b" "c" "c" "d"
```
##Math functions
* abs(x)
* sqrt(x)
* ceiling(x)
* floor(x)
* round(x,digits=n)
* signif(x,digits=n)
* cos(x), sin(x)
* log(x) #natural log
* log2(x), log10(x)
* exp(x)

*Examples*
```R
> q = 8
> log2(q)
[1] 3
> cos(q)
[1] -0.1455
> sqrt(q)
[1] 2.828427
> y = c(1,2,3,4,5)
> y
[1] 1 2 3 4 5
> sqrt(y) #applies it to each object in the vector
[1] 1.000000 1.414214 1.732051 2.000000 2.236068
> log(y)
[1] 0.0000000 0.6931472 1.0986123 1.3862944 1.6094379
> exp(y)
[1]   2.718282   7.389056  20.085537  54.598150 148.413159
```

##Reading Data into R
