10/5. Ah, That's another self-learning class. God,
1-What's the Euler method
Suppose an analytical solution of the equation cannot be obtained, we try to calculate some specific values of y(t) at using approximation. This is called numerical method. There is always a large amount of calculations needed. But it is not a problem when we use a computer.
   According to the approximation of dy/dt，
                while          y`=[(yi+1)-yi]/h
                then           𝑦𝑖+1 = 𝑦𝑖 + ℎ ∗ 𝑦
   This is the Euler method. Here h is the time step h = ti+1-ti,
2-Euler方法有各种格式，但其精度最高不超过2阶，一般难以满足实际计算的精度要求。因此，有必要构造精度更高的数值计算公式求解微分方程。Runge-Kutta方法就是一种高精度的经典的解常微分方程的单步方法.https://blog.csdn.net/SanyHo/article/details/107017076
