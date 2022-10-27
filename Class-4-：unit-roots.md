# Unit roots
## is important： unit root is someting that gets in the way of us properly measuring a time series
>  - because if time series with unit root, its not stationary，can't apply AR MA， we  must remove unit root at first

### math of unit root ：

> ![image](https://user-images.githubusercontent.com/109273484/198213642-896fb273-d413-4468-96b0-7d30010105d7.png)

>  picture above is a AR1 model （aka one lag）， we  focus on what different value  φPhi can take
> > P.S： AR(1) is same as MA(∞)
> > after conducted， we find Var() and E()

### To find time series is stationary depend on each φPhi

1. 
![image](https://user-images.githubusercontent.com/109273484/198218335-44932452-cf8b-46b2-82c7-8e3c85e6db58.png)

> -1<φPhi<1 , is stationary


2.
![image](https://user-images.githubusercontent.com/109273484/198218543-51e7d7ad-6738-415e-9023-4fe6fa1d875e.png)

> φPhi>1 is not stationary

3. 
(**define unit root**)

![image](https://user-images.githubusercontent.com/109273484/198221023-e823c092-b8bc-438c-8d5c-2c78b0cd9511.png)


>  φPhi = 1  have unit root is not stationary

###  how do we make this AR1 model stationary？ - **first difference**

![image](https://user-images.githubusercontent.com/109273484/198221832-a4d05a2e-f1d8-4786-a316-e97d1bf61303.png)


