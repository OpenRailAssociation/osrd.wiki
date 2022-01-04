# Introduction

OSRD, as a train operation simulator, needs to be able to simulate the physics behind a train journey. The acceleration of the train being impacted by many different factor changing along the path (slope, curvature, motor traction force...), the simulation needs to be sepatated in steps small enough to consider all these factors as constant, and then use Newton's equation of motion to calculate the train's displacement and speed. The easiest way to compute this is to use Euler's Method, however it comes with a certain number of drawbacks. This article will explain Euler's method, why it does not suit OSRD's needs, and which integration method should be used to replace it.

# Euler's method
## With time steps
Euler's method applied to the integration of a train's equation of motion is :

![f1] (1)

![f2] (2)

With :
* _v<sub>n+1</sub>_ : speed calculated at step n+1
* _&gamma;<sub>n</sub>(v<sub>n</sub>)_ : acceleration calculated at step n
* _v<sub>n</sub>_ : speed calculated at step n

## With distance steps

Insted of using a time step _dt_, we separate the calculation with distance steps _h_. So using the time integration equation (2) above, knowing _x<sub>n+1</sub>-x<sub>n</sub>=h_, we get :

![f3] (3)

And using (1), replacing _dt_ gives : 

![f4] (4)

And then simply :

![f5] (5)

# Why Euler's method using time integration doesn't suit our needs ?

Euler's integration method over time has a certain number of issues:

* because we integrate over time, we can only retrieve the conditions of the starting point of the integration step (slope, infrastructure parameters, etc) because we don't know where it ends
* it doesn't allow anticipating future directive changes: we can only react by comparing the current state of the train to what it's supposed to be
* the current method generates a lot of data, as there are a lot of integration steps

# Euler-Cauchy method

## With time steps
Euler-Cauchy method applied to the integration of a train's equation of motion is :

![f6] (6)

![f7] (7) 

![f8] (8)

It works the same way as Euler's method, but replacing the acceleration at step n by the mean value of the acceleration between step n and an approximate step n+1.

## With distance steps

Same thing as Euler's method, knowing _x<sub>n+1</sub>-x<sub>n</sub>=h_, we get :

![f9] (9)

With : 

![f7]

![f6]

# RK4 method

## With time steps
Runge-Kutta 4 method applied to the integration of a train's equation of motion is :

![f10] (10)

With : 

![f11] (11) 

![f12] (12)

![f13] (13) 

![f14] (14)

## With distance steps

Same thing again, but this time : 

![f9] (9)

With : 

![f15] (15)

# Which method should OSRD use ?

## Precision & calculation speed study

Different integration methods could have replaced the basic Euler integration in OSRD's algorithm. In order to decide which method would suit best, a study about precision and calculation speed of different methods has been run. That study compared the following methods : 
* Euler
* Euler-Cauchy
* Runge-Kutta 4
* Adams 2
* Adams 3

All the explainations about these methods can be found in [this document](./documents/integration/MethodesNumeriques_EricGoncalves.pdf), and the python code used for the simulation is [here](./code/integration/Tests_precision.py).

The simulation calculates the position and speed of a 2TGVDAZYEUM accelerating on a flat straight line. The integration was time-wise and not distance-wise, because it was much faster to implement.

## Simulation with same time steps

One reference curve was simulated using Euler's method with a 0.1s timestep, then other methods were simulated with a 1s timestep. Then it is possible to simply compare each curve to the reference one, calculating the absolute value of the difference at each calculated point. Here is the resulting absolute error of the train's position over its travelled distance : 

![Precision of different methods with same step h](./images/integration/precisions_h_equivalent.png)

It immediately appears that Euler's method is about one order of magnitude less precise than the four others. Every curve has a peak where the precision is extremely high (error extremely low), explained by the fact that all curves start slightly above the reference one, cross it at a point and end up slightly under, or vice-versa.

But because precision is not the only important indicator, the calculation time of each method has been measured, and this is what we get for the same entry parameters (values are in seconds) : 

![Calculation time of different methods with same step h](./images/integration/time_h_equivalent.png)

So Euler-Cauchy and Adams 2 are about twice slower than Euler, Adams 3 is about three times slower, and RK4 is about four times slower. These results have been verified on much longer simulation, and the ratios 2 and 3 are maintained.

## Simulation with equivalent calculation time

Because all methods' time calculation are linearely dependant on the time step, it is quite easy to compare precision for about the same calculation time. Multiplying the time step of Euler-Cauchy and Adams 2 by 2, the time step of Adams 3 by 3, and the time step of RK4 by 4, here are the resulting absolute error curves : 

![Precision of different methods with about same calculation time](./images/integration/precisions_time_equivalent.png)

And here are the calculation times, in seconds : 

![Calculation time of different methods with about same calculation time](./images/integration/time_time_equivalent.png)

After a certain time, RK4 tends to be the most precise method, slightly more accurate than Euler-Cauchy, and still way more accurate than Euler's method.

# Why keeping Runge-Kutta 4

## Conclusions from the previous study

The precision & calculation speed study presented above shows that RK4 and Euler-Cauchy would be good candidates to replace Euler's algorithm in OSRD : both are fast, precise, and fairly easy to implement as they only do calculation within one current step. **It has been decided that OSRD will use Runge-Kutta 4 method because it is slighlty more precise than Euler-Cauchy and it is a well-know method for this type of calculation, so very suitable for an open-source simulator.**

## Main problems solved

Runge-Kutta 4 method, in opposition to a simple Euler's method, is a good solution to our needs : 

* it allows anticipating future directive changes, as we calculate an estimate next step every time to compute its corresponding acceleration
* it is more precise for the same calculation time, allowing for bigger integration steps, hence less data points and faster calculation time

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=v_{n%2B1}=\gamma_{n}(v_n)dt%2Bv_{n}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=x_{n%2B1}=\frac{1}{2}\gamma_{n}(v_n)dt^{2}%2Bv_{n}dt%2Bx_{n}
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=dt=-\frac{v_n}{\gamma_{n}(v_n)}%2B\sqrt{\left(\frac{v_n}{\gamma_{n}(v_n)}\right)^2%2B\frac{2h}{\gamma_{n}(v_n)}}
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=v_{n%2B1}=\sqrt{v_n^2%2B2h\gamma_n(v_n)}
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=x_{n%2B1}=x_n%2Bh
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=v^*_{n%2B1}=\gamma_n(v_n)dt%2Bv_{n}
[f7]: http://chart.apis.google.com/chart?cht=tx&chl=\gamma=\frac{\gamma_n(v_n)%2B\gamma_{n%2B1}(v^*_{n%2B1})}{2}
[f8]: http://chart.apis.google.com/chart?cht=tx&chl=v_{n%2B1}=\gamma+dt%2Bv_{n}
[f9]: http://chart.apis.google.com/chart?cht=tx&chl=v_{n%2B1}=\sqrt{v_n^2%2B2h\gamma}
[f10]: http://chart.apis.google.com/chart?cht=tx&chl=v_{n%2B1}=v_{n}%2B\frac{h}{6}(k_1%2B2k_2%2B2k_3%2Bk_4)
[f11]: http://chart.apis.google.com/chart?cht=tx&chl=k_1=\gamma_n(v_n)
[f12]: http://chart.apis.google.com/chart?cht=tx&chl=k_2=\gamma_{n%2B\frac{1}{2}}(v_n%2B\frac{h}{2}k_1)
[f13]: http://chart.apis.google.com/chart?cht=tx&chl=k_3=\gamma_{n%2B\frac{1}{2}}(v_n%2B\frac{h}{2}k_2)
[f14]: http://chart.apis.google.com/chart?cht=tx&chl=k_4=\gamma_{n%2B1}(v_n%2Bhk_3)
[f15]: http://chart.apis.google.com/chart?cht=tx&chl=\gamma=\frac{1}{6}(k_1%2B2k_2%2B2k_3%2Bk_4)