the **important of** stationary:
> because they tell you when you can use a lot of model eg AR, MA

## outline: 
1. what ? 
2. how measure,check for? 
3. how to make by trick？


### 1. what is stationary ? 
* mean is constant
* std is constant （fluctuation more or less over time）
* no seasonality

> > example： three table, each violate one of above rule

![image](https://user-images.githubusercontent.com/109273484/198204395-03818436-6837-4ff7-831d-42136462c05a.png)

> > > p.s： white noise： mean is zero，std is constant ，no seasonality， then  white noise is stationary*


### 2. how to measure,check for? 
* visually
* global  vs local test （eg：local mean and global mean separately）
* statistic test （eg：Augmented Dickey Fuller Test  -   aka  ADF）


### 3. how to make by trick？
> ![image](https://user-images.githubusercontent.com/109273484/198205702-96af6c63-14a3-4f8f-a1a3-fbbaa998aa89.png)
>  is no stationary， mean clearly moving up over time in the liner 
*  A trick：
> * create new series Zt from Yt，the man of Zt = beta1， aka the mean of this new series is constant， var also constant，
> * therefore， new time series **“ Zt ”**  become stationary， and one less data point than  Yt
> * Use model to Zt， then we got Zt bake to Yt




