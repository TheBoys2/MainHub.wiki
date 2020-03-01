# NumPy/SciPy
first, you need to `import numpy` `from scipy import stats`. these have a lot of functions that will help us analyze datasets.

## Mean, Median, and mode.
Getting these are as easy as typing in a function. Let's start by creating a set, x, with some random numbers in it.

`x = [1,5,3,7,4,2,6,4,2,5]`
`Mean = numpy.mean(x)`
`Median = numpy.median(x)`
`Mode = stats.mode(x)`
And from there you can print it.
***
## MAD
This is also super easy, it's just `mad = numpy.std(x)`

## Other stuff you might need from a data set:
### Variance
the square of the MAD, and another measure of the spread of the data. `Variance = numpy.var(x)`
### Percentile
how much of the data is below a %.
For example, if we made a set `ages = [5,31,43,48,50,41,7,11,15,39,80,82,32,2,8,6,25,36,27,61,31]`
and used the numpy function `x = numpy.percentile(ages, 75)` where 75 is the %, we would get 43, meaning 75% of the people are 43 or younger.

examples at [https://repl.it/@squidcoder/Intro-to-Machine-learning](https://repl.it/@squidcoder/Intro-to-Machine-learning)
