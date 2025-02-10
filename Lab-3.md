# Background
* Ordinary Differential Equation
    * A differential equation relates an unknown function and its derivative(s). An ordinary differential equation is a differential equation that only depends on one variable.
* Taylor Expansion
    * A Taylor Expansion approximates the value of a function that might not be able to be approximated by integration. The Taylor Expansion rewrites the function as an infinite sum of terms, where each incorporated addend brings the approximation closer to the actual function value. 
* Euler Method
    * General form: y_n+1 = y_n + step(t_n, y_n)
    * This is a first order method, so local error is proportional to step size squared, and global error is proportional to step size. These error calculations hold because global error is bigger than local error by a factor of the step size.
    * Euler's method is useful algebraically because we can control the accuracy of our approximation with the number of terms we report, as well as the step size between values calculated.
# This Lab
* Uranium Decay Application
    * The Euler approximation in this code iterates small time steps, and updates the number of nuclei with N(t+(delta-t)) = N(t) - N/tau(delta-t)
* Usefulness of Euler despite having the analytic solution
    * With our Euler approximation, we can graphically visualize the line segments that build the general curve.
    * We can also play with time steps, keeping in mind that smaller time steps reduce error at the cost of more calculations.
![image](https://github.com/user-attachments/assets/af6e5031-6f79-469a-ad1f-b92e18b0965d)