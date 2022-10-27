ref：https://www.youtube.com/watch?v=DeORzP0go5I&list=PLvcbYUQ5t0UHOLnBzl46_Q6QKtFgfMGc3&index=2&ab_channel=ritvikmath

![image](https://user-images.githubusercontent.com/109273484/197994868-14716d69-80d7-4ff1-895b-7a998cace60e.png)

### Predict fish price
1. St = avg price this m
2. st-1 = avg price last m
3. St-2 = avg price 2 m prior
.
.
.
.
affect to each other
> * direct effect ：   eg- J to M
> * indirect effect：  eg- J to F to M

![image](https://user-images.githubusercontent.com/109273484/197997690-75c02684-4ac9-413a-abe2-e158bc2fed50.png)

## then，define ACF（same with CORR() ）:

* the ACF（corr） between  St-2 and St is going to made of two pices （two way to get there， compose by directly path and indirectly path ）
> to find ACF use PEARSON 

## Then， define PACF：

![image](https://user-images.githubusercontent.com/109273484/198000776-618e8ac0-98e0-4930-99ad-2b092cb53381.png)

* For the PACF, we only care directly effect， "because we wanna see whether the price 2 periods ago is a good predictor to today’s price"
> >  on the other hand， though ACF， it may look like a good predictor, because high PERARSON ， may only because indirect effect， but directly effect no coor.

> > > that's why PACF is so Imp， PACF taking off all of those indirect away

### creating a regression to find PACF：

![image](https://user-images.githubusercontent.com/109273484/198183686-709e377d-d8d8-4cd7-a8ae-6ca518a203c3.png)
K=2  equal  lag 2

> in this regression，  every directly effect stack together
> any PACF within error band， is no different than zero， AKA insignificant
>  PACF tell us the [coefficient] of the  St-n  is a good factor in this predict model

> >  this model with use PACF call ## **AR**（is a regression auto because they base on themself in the past）
![image](https://user-images.githubusercontent.com/109273484/198201532-adea1b6c-1a19-4b62-a645-731c2b5f7fe4.png)
