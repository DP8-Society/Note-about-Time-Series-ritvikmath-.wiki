# AR model
* predict sth base on past value itself

## example ： 
> ![image](https://user-images.githubusercontent.com/109273484/198476570-c3bfc35b-22f9-460d-9246-5ad2ca2327ed.png)

quantity of milk： Mt ， Mt-1， ....... Mt-n

> Q： why not add all lag in to model？
> A： may strong but will  overfitting ， and simple model always better hold over time
  Then ， we need know only which lags are important
*  - Use PACF chart， without error band ， those lags statistic different from zero 
* ![image](https://user-images.githubusercontent.com/109273484/198513632-be1686a4-5412-408c-a0b8-fd88d973827b.png)

## Rolling forecast origin
![image](https://user-images.githubusercontent.com/109273484/198518162-666b6ab4-4642-4930-8aea-3e6ad7773030.png)
* that mean： if you want forecast next 2 month data ， just predict  one a time 

the criteria of residual：
> no pattern is good
>  eg： good one ![image](https://user-images.githubusercontent.com/109273484/198518469-1d1b5440-c120-4cb4-abec-b596c8dd3c44.png)




