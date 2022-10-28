

EXAMPLE : sales of anchor， at = number you sales every month

ARIMA use for no stationary ， and “I” is “integrade” ， 
> more ， “i” is：instand predicting time series itself，you predicting difference from one timestap to the precious time

>  at to Zt ， as table below：
> ![image](https://user-images.githubusercontent.com/109273484/198537292-68c73ee2-7368-4c35-bb78-f3664ef673cd.png)

> why do that？
> * take  difference， then will become constant ， constant mean over time

basic one:   AR(p)I(d)MA(q)1
* p d q  is the order of  three part
* > ARIMA(1,1,1):
* > ![image](https://user-images.githubusercontent.com/109273484/198544364-099b5233-dfd5-479f-8ff8-80c76d147a14.png)

* When we get Zt， need recover at（a sub t）？

do this revise：
![image](https://user-images.githubusercontent.com/109273484/198578259-ce7580fe-7165-4da5-8d63-21e799729f93.png)

