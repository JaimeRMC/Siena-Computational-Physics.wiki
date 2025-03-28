# Goals
* Apply numerical integration techniques to estimate the area under a curve.
* Write and use a custom trapezoidal rule function to integrate functions from data points.
* Evaluate the accuracy of integration by adjusting step sizes and comparing to known values.
* Compare results from custom code with scipy.integrate.trapezoid tool.
* Implement Monte Carlo integration and visualize hit-or-miss behavior.
# Overview
* Implement trapezoidal rule and testing it on basic functions.
* Use trapezoidal rule to integrate a Gaussian function and analyze how step size affects accuracy.
* Integrate top half of a circle and compare to the known area using both custom and SciPy methods.
* Write Taylor series approximation of sine, integrate it, and compare to np.sin.
* Code a Monte Carlo integration function with optional visualization, and use it to estimate the area under a curve like the half circle.
# Part 1 - Trapezoid integration method
## Trap function
* The x array contains identical widths that divide the semicircle to integrate (see Part 2) into trapezoids.
* The y array contains the heights for these trapezoids. 
* Since the area of a trapezoid equals the average of its two heights multiplied by its width, the function includes a for loop that multiplies each average height by its respective width and adds the resulting areas together.
```
def trap(y,x):
  '''
  Input:
  array of y values
  array of x values, spanning from from xmin to xmax
  Function should integrate using the trapezoid method.
  Return:
  the integral of  𝑓(𝑥)  between xmin and xmax
  '''
  A = 0
  for i in range(1, len(x)):
      dx = x[i] - x[i - 1]
      avg_height = 0.5 * (y[i] + y[i - 1])
      A += dx * avg_height
  return A
```
# Part 2 - Area under half of a circle
## mycircle function
* This function takes in the radius and an x value from a semicircle and outputs the corresponding y values by solving for y in the Pythagorean theorem:

$$ f(x) = y = \sqrt{r^2 - x^2} $$

```
# write your function mycircle here
def mycircle(r, x):
  '''
  This function uses the pythagorean theorem with inputs r (radius) and x to output the y value for a given x value.
  '''
  yval = np.sqrt(r**2 - x**2)
  return yval
```
## Area under half circle using integration
* We now let the x array go from -2 to 2 with 100 steps, calculate each of their y-values with the mycircle function, and then use the trap function to estimate the area under the circle.
* Note: r is set to 2. This will help assess the accuracy of the integral in the next step.
```
r = 2
x = np.linspace(-2,2,100)
y = mycircle(r, x)

A = trap(y,x)

print(f'Area = {A:.5f} units squared')
```
## Accuracy of integral
* Since r = 2, we know that the exact area of the circle is π*2^2, which is 4π. Using the percent error formula, we calculate how far away our trapezoid integration method was from the exact circle area, 4π.

Percent Error = (|Experimental − Theoretical| / Theoretical) × 100%

```
A_true = 0.5*np.pi*r**2 # factor of 0.5 for semicircle

error = abs((A - A_true)/A_true)*100
print(f'Error = {error}%')
```

## Impact of spacing in the x-array
* We repeat the calculation by replacing 100 steps with 1000 steps. As the size of the steps in the x-direction decreases, the accuracy of the integral improves. This is because smaller steps allow the trapezoids used in the approximation to follow the shape of the curve more closely, which reduces the error in the estimate.

```
# New area with increased timesteps
r = 2
x = np.linspace(-2,2,1000)
y = mycircle(r, x)
A_new = trap(y,x)
print(f'Area = {A_new:.5f} units squared')

# New error with increased timesteps
A_true = 0.5*np.pi*r**2 # factor of 0.5 for semicircle
error_new = abs((A_new - A_true)/A_true)*100
print(f'New error = {error_new}%')
```
* The new area is found to be 6.28297 units squared, and the new error is reduced to less than 0.004%.

# Part 3 - Integral of the Gaussian distribution
## mygauss function
## Integrating the Gaussian for different x ranges
### -σ < x < σ
### -2σ < x < 2σ
### -3σ < x < 3σ
# Part 4 - Using python built-in functions
## scipy.integrate.trapezoid
## Half circle area vs expectation
## Gaussian area vs expectation
# Part 5 - Calculating area using Monte Carlo
## mcintegrate function
## Running Monte Carlo integration function