# Seasonal ARIMA Model

* **AR** - predict today base on the value in the past
* **I** - my time series has up/downward **trend** so using differency in order to get rid of that to、 make it stationary moving （ have trend have to account for）
* **MA** - using my error from previous to inform my prediction today
* **S** - seasonality

## Example： donut sales， you record every 3 months
![image](https://user-images.githubusercontent.com/109273484/198586376-3ea62e63-07de-41fb-a1d6-9619fed75a7e.png)


### ARIMA （p,d,q）(P,D,Q)m
> next three are kind of just analogues of the first three except in a seasonal context

![image](https://user-images.githubusercontent.com/109273484/198912512-c7b2c0a8-57c9-4270-ab5b-7362026c6a18.png)



* m - seasonal factor - the number of periods whitin a year, **in our case** , is 4 (every 4 time record will repeat the form)

d - back shift whole time by one period

D - back shift whole time also by four time period because “m”



