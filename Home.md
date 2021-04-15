Welcome to the Miniproject_RouthArray wiki!

### What is a control system?
A control system is a system, which provides the desired response by controlling the output. The following figure shows the simple block diagram of a control system.

![](https://www.tutorialspoint.com/control_systems/images/block_diagram.jpg)

### What is the importance of stability?
A system is said to be stable, if its output is under control. Otherwise, it is said to be unstable. A stable system produces a bounded output for a given bounded input. During control system design, ensuring stability of the system is important if we need a physically realizable system that actually works.
`Routh Hurwitz stability criterion` determines stability of systems in the 's' domain.

If all the roots of the characteristic equation exist to the left half of the ‘s’ plane, then the control system is stable. If at least one root of the characteristic equation exists to the right half of the ‘s’ plane, then the control system is unstable. So, we have to find the roots of the characteristic equation to know whether the control system is stable or unstable. But, it is difficult to find the roots of the characteristic equation as order increases.
So, to overcome this problem there we have the Routh array method. In this method, there is no need to calculate the roots of the characteristic equation. First formulate the Routh table and find the number of the sign changes in the first column of the Routh table. The number of sign changes in the first column of the Routh table gives the number of roots of characteristic equation that exist in the right half of the ‘s’ plane and the control system is unstable.

Follow this procedure for forming the Routh table:

1.Fill the first two rows of the Routh array with the coefficients of the characteristic polynomial as mentioned in the table below. Start with the coefficient of s<sup>n</sup> and continue up to the coefficient of s<sup>0</sup>.

2.Fill the remaining rows of the Routh array with the elements as mentioned in the table below. Continue this process till you get the first column element of row s<sup>0</sup> is a<sub>n</sub>. Here, a<sub>n</sub> is the coefficient of s<sup>0</sup> in the characteristic polynomial.

a<sub>0</sub>s<sup>n</sup> + a<sub>1</sub>s<sup>n-1</sup> + a<sub>2</sub>s<sup>n-3</sup> +....+ a<sub>n</sub>s<sup>0</sup> = 0

![](https://static.javatpoint.com/tutorial/control-system/images/routh-hurwitz-criterion-step2.png)

The table will have `n+1` rows at which point we check the first column for sign changes. If the number of sign changes is 0, the system is stable and otherwise it is unstable,

There are two special cases that can arise:

1.The first element of any row of the Routh array is zero.
The system is unstable if such a situation arises and the subsequent rows of the table need not be calculated.

2.All the elements of any row of the Routh array are zero.
An auxiliary equation is formed from the last row containing non-zero elements, it is differentiated, and is used to fill the row of zeros. Further calculations are done as usual.

### Using the application

The user enters the coefficients of the characteristic equation in decreasing order of power and the program gives the answer as `Stable` or `Unstable` after calculating the Routh array.