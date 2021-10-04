# Euler's method
## With time steps
Euler's method applied to the integration of a train's equation of motion is :

![f1] (1)

![f2] (2)

With :
* v<sub>n+1</sub> : speed calculated at step n+1
* &gamma;<sub>n</sub> : acceleration calculated at step n
* v<sub>n</sub> : speed calculated at step n

## With distance steps

Insted of using a time step dt, we separate the calculation with distance steps h. So using the time integration equation (1) above, knowing x<sub>n+1</sub>-x<sub>n</sub>=h, we get :

![f3]

And using (2), replacing dt gives : 

![f4]

And then simply :

![f5]

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=v_{n%2B1}=\gamma_{n}dt%2Bv_{n}
[f2]: http://chart.apis.google.com/chart?cht=tx&chl=x_{n%2B1}=\frac{1}{2}\gamma_{n}dt^{2}%2Bv_{n}dt%2Bx_{n}
[f3]: http://chart.apis.google.com/chart?cht=tx&chl=dt=-\frac{v_n}{\gamma_n}%2B\sqrt{\left(\frac{v_n}{\gamma_n}\right)^2%2B\frac{2h}{\gamma_n}}
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=v_{n%2B1}=\sqrt{v_n^2%2B2h\gamma_n}
[f4]: http://chart.apis.google.com/chart?cht=tx&chl=x_{n%2B1}=x_n%2Bh