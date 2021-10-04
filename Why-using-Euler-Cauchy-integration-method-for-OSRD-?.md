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

Insted of using a time step dt, we separate the calculation with distance steps h. So using the time integration equation (1) above, knowing _x<sub>n+1</sub>-x<sub>n</sub>=h_, we get :

![f3] (3)

And using (2), replacing _dt_ gives : 

![f4] (4)

And then simply :

![f5] (5)

# Why Euler's method using time integration doesn't suit our needs ?

Euler's integration method has a certain number of issues:

* it doesn't allow anticipating future directive changes: we can only react by comparing the current state of the train to what it's supposed to be
* as we integrate over time and speed controllers work over space, we can only gather information about the starting point of the integration step: we don't know where it ends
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

# Why using Euler-Cauchy method ?

## It solves our main problems

Euler-Cauchy method integrated over distance rather than time, in opposition to a simple Euler's method, is a good solution to our needs : 

* it allows anticipating future directive changes, as we calculate an estimate next step every time to compute its corresponding acceleration
* as we integrate over distance, the influence of the speed controllers is directly calculated
* it is more precise, allowing for bigger integration steps, hence less data points

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=v_{n%2B1}=\gamma_{n}(v_n)dt%2Bv_{n}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=x_{n%2B1}=\frac{1}{2}\gamma_{n}(v_n)dt^{2}%2Bv_{n}dt%2Bx_{n}
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=dt=-\frac{v_n}{\gamma_{n}(v_n)}%2B\sqrt{\left(\frac{v_n}{\gamma_{n}(v_n)}\right)^2%2B\frac{2h}{\gamma_{n}(v_n)}}
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=v_{n%2B1}=\sqrt{v_n^2%2B2h\gamma_n(v_n)}
[f5]: http://chart.apis.google.com/chart?cht=tx&chl=x_{n%2B1}=x_n%2Bh
[f6]: http://chart.apis.google.com/chart?cht=tx&chl=v^*_{n%2B1}=\gamma_n(v_n)dt%2Bv_{n}
[f7]: http://chart.apis.google.com/chart?cht=tx&chl=\gamma=\frac{\gamma_n(v_n)%2B\gamma_{n%2B1}(v^*_{n%2B1})}{2}
[f8]: http://chart.apis.google.com/chart?cht=tx&chl=v_{n%2B1}=\gamma+dt%2Bv_{n}
[f9]: http://chart.apis.google.com/chart?cht=tx&chl=v_{n%2B1}=\sqrt{v_n^2%2B2h\gamma}