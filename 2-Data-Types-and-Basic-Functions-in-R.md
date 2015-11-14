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

##Importing and Reading Data into R
When performing statistical analyses, one often finds it necessary to import data from some external source. One needs to ensure that R knows the location (directory) of your file. 

This is easily done by going to the `change dir...` command found under File.

![](http://www3.epa.gov/caddis/images/screenShot1.gif)

One can check that they've selected the correct directory containing the required file by typing

```R
> getwd()
[1] "C:/Users/Dominic/Documents"
```

To check that the required file is in the directory, type

```R
> dir()
```
which should list all the files within the directory.

Now on to reading the file into R. Granted that we have selected the correct directory to import the file into R, simply type

```R
> x = read.table(file, header = T) #When importing a .txt file with tab spaced columns
> x = read.csv(file, header = T)   #When importing a .csv file the delimiter in this case is a comma
```

Notice the second argument is `header = T`. This simply means that we are assuming that there exists the relevant headings for the file we're trying to import. Also, remember to declare a variable  such  as the `x` or else the data with only be read and not saved anywhere in R. 

*N.B:* Had we typed the command 
```R
> x = file.choose(new=F)
```

A command prompt would have appeared allowing us to select the file. One could have used this method to bypass the  changing directories to where the file is located.