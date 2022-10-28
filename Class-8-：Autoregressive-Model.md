# AR model
* predict sth base on past value itself

## example ： 
> ![image](https://user-images.githubusercontent.com/109273484/198476570-c3bfc35b-22f9-460d-9246-5ad2ca2327ed.png)

quantity of milk： Mt ， Mt-1， ....... Mt-n

> Q： why not add all lag in to model？
> A： may strong but will  overfitting ， and simple model always better hold over time
  Then ， we need know only which lags are important
*  - Use PACF chart， without error band ， those lags statistic different from zero 
* ![image](https://user-images.githubusercontent.com/109273484/198513505-a0617703-1506-4547-b958-5495a411ee6a.png)
