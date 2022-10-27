# white noise important ：answer the crucial question：**when should stop fitting** model
>  error and residual **should or not** capture

## the criteria a time series with white noise：
> （withe noise is just a type of time series that meet these criteria as below）：
1.  
2.  
3.  eg：Yt higher，Yt+1 more likely higher too
![image](https://user-images.githubusercontent.com/109273484/198270718-dcb92e40-22ab-4b19-ad2f-8500d9e3d93f.png)

> > some time series not white niose：
> > ![image](https://user-images.githubusercontent.com/109273484/198270970-075c080f-0f77-449a-ae37-c7cf857e1e06.png)

if series white noise，we cannot have done better because **white noise is not  predictable**

## why important？

![image](https://user-images.githubusercontent.com/109273484/198272761-f7eab796-c17b-4079-9aeb-1fdfc363610b.png)

we predict a model ， we try to use ML model fit part "signal" ， and if we could prove our "noise"(resigial) **are** or colse to white noise, then this's a great model




## how do we test something  is  white noise？

1. visual test
2. global vs local test 
>  calculate mean and variance of entire time， and slice of that time， then compare
> >  eg： do a rolling Window， 7 days chunks ， do another  7 days，7 days， just roll， and  calculate the mean and dev ，  those different local ones should match up to  each others， and equal to global one
> > ![image](https://user-images.githubusercontent.com/109273484/198274809-96aa6770-345e-4833-afff-c00f42d08668.png)

3. lag chart （ACF） all should within error band ， near to zero
> ![image](https://user-images.githubusercontent.com/109273484/198275442-35c8f272-5812-45d0-921a-552d72942c97.png)



