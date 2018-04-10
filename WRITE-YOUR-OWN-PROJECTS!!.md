Don't let me have all the fun!  If you had the patience to read through my entire project comparing GLM and NN predictive models, you would have noticed that I simply chose two random datasets -- data about the price of diamonds, and data about win/loss performance for an NBA team.  I found some results... but they are by no means conclusive or representing some sort of universal truths about GLM versus NN.  (except the `NN takes longer to compute than GLM' part.  That I think is pretty air-tight)

I welcome more analysis!  Try other datasets!  Try different train/test splits!  Different sized datasets!  More iterations of cross-validation!  Etc etc.  More experiments, more observations about relative performance.  And then maybe some broader truths might emerge?  ...or maybe not, but, still, why not give it a shot??!

So, in name of _citizen science_, I have the code for my data analysis below.  First of all, get the se.estimate function I used (and wrote!!) to perform the cross-validation and standard error estimations.

```{r}
require(devtools)
install_github("wj107/SEestimate")
```

Next, get some data!  Obviously your own creativity is key here, to get some interesting examples, but I'll just use another dataset from R.  The main thing:  make sure you have the data as a data frame, and identify a response variable to predict.

```{r}
require(datasets)
dat<-mtcars
response.var<-"mpg"
head(dat)
```
Notice: my response variable is one of the variable names for my data frame.  Be sure to put it in quotes!!

Now, estimate those standard errors!  My response is a quantitative variable, so notice the "continuous" argument I specify.

```{r}
se.estimate(dat,response.var,resamples=10,test.pct=0.1,method="both",distrib="continuous")->out
out
```
There you go!  Standard errors, ripe for analysis!  Compare the NN to the GLM and compare to my results.  There's science to be done -- and written about!  Take up a page here and tell the world what you find!!