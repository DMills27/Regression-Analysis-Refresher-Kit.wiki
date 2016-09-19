Last week, we did a basic introduction to some of the data types and functions used in R. This week we will continue to explore some more introductory concepts in R. Remember you can run the any code I write here with r-fiddle (<http://www.r-fiddle.org/#/>). It may be easier to just switch through tabs, for this lesson, than continuously going back and forth between the browser and the R IDE you should have already downloaded.

Back to business! This week we will give a **basic overview of matrices** in R.

###Matrices in R

The simplest and most straightforward way to create a matrix in R is to use the `matrix()` function. It's best to give an example of how this function is used to get the point across in this case.

```R
> A = matrix(c(1,2,3,4,5,6),nrow=2,ncol=3,byrow = TRUE)
> A
     [,1] [,2] [,3]
[1,]    1    2    3
[2,]    4    5    6
```

Notice that the `matrix()` function takes 4 arguments here, with the first being a vector of entries that we wish to fill our matrix with. Now, by using the help command on our matrix function

```R
> ?matrix()
```

we can find out what the remaining arguments do. So we now know that the 2nd and 3rd arguments specify the desired number of rows and columns, respectively. And the last argument has to be a boolean (TRUE/FALSE). If FALSE (the default argument) the matrix is filled by columns, otherwise the matrix is filled by rows. In other words, if we had written 

```R
> A = matrix(c(1,2,3,4,5,6),nrow=2,ncol=3,byrow = FALSE)
```

or simply,

```R
> A = matrix(c(1,2,3,4,5,6),nrow=2,ncol=3)
```

then `A` would have been the matrix

```R
> A
     [,1] [,2] [,3]
[1,]    1    3    5
[2,]    2    4    6
```

Notice the difference in the ordering of the elements. When `byrow` is set to `FALSE` it takes the vector and begins to fill the columns until it reaches a size is equal to `nrow` then begins filling a new column until the matrix is completely filled. 

Note to access elements in a matrix is done in a way similar to how one would access the elements in a vector, i.e.

```R
> A[2, 1] #returns the entry in the 2nd row and 1st column
> A[1, ]  #returns the  entire first row
> A[,3]   #returns the entire third column
```

##Operations on matrices

Now that we know how to create a matrix in R, a natural question to ask would be: How do I perform certain matrix operations in R?

```R
> A = matrix(c(1,2,3,4,5,6),nrow=2,ncol=3)
> A
     [,1] [,2] [,3]
[1,]    1    3    5
[2,]    2    4    6
> t(A)  #finds the transpose
     [,1] [,2]
[1,]    1    2
[2,]    3    4
[3,]    5    6
> c(A)  #transforms matrix into column vector
[1] 1 2 3 4 5 6
> B = matrix(c(4,2,3,9,5,10),nrow=2,ncol=3) #new matrix 
> A+B   #matrix addition
> A%*%t(B) #multiplies A by the transpose of B
     [,1] [,2]
[1,]   35   44
[2,]   44   56
```

.... to be continued (very soon)

