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
* This is the Gaussian function that the mygauss function uses to turn inputs of x, mean, and sigma into the f(x) output.

$$  f(x) = \frac{1}{\sqrt{2 \pi} \sigma} e^{-\frac{1}{2}\left(\frac{x-\bar{x}}{\sigma}\right)^2} $$

```
def mygauss(x, mean, sigma):
  '''
  This function calculates and outputs f(x) using the given gaussian function formula and inputs x, mean, and sigma.
  '''
  f_x = (1/(sigma*np.sqrt(2*np.pi))) * np.exp(-0.5*((x-mean)/sigma)**2)
  return f_x
```
## Integrating the Gaussian for different x ranges
### -σ < x < σ
```
sigma = 1
mean = 0

x_vals = np.linspace(-sigma, sigma, 1000)
y_vals = mygauss(x_vals, mean, sigma)

area = trap(y_vals, x_vals)

print(f"Area under the Gaussian from -σ to σ: {area:.6f}")
```
* Area under the Gaussian from -σ to σ: 0.682689
### -2σ < x < 2σ
```
sigma = 1
mean = 0

x_vals = np.linspace(-2*sigma, 2*sigma, 1000)
y_vals = mygauss(x_vals, mean, sigma)

area = trap(y_vals, x_vals)

print(f"Area under the Gaussian from -2σ to 2σ: {area:.6f}")
```
* Area under the Gaussian from -2σ to 2σ: 0.954499

### -3σ < x < 3σ
```
sigma = 1
mean = 0

x_vals = np.linspace(-3*sigma, 3*sigma, 1000)
y_vals = mygauss(x_vals, mean, sigma)

area = trap(y_vals, x_vals)

print(f"Area under the Gaussian from -3σ to 3σ: {area:.6f}")
```
* Area under the Gaussian from -3σ to 3σ: 0.997300

# Part 4 - Using python built-in functions
## scipy.integrate.trapezoid
* This tool helps our code automatically perform the trapezoid integration on a defined 2D geometry.
## Half circle area vs expectation
```
# import scipy.integrate.trapezoid
from scipy.integrate import trapezoid
import numpy as np

# set up x and y arrays for the half circle
r = 1
x = np.linspace(-r, r, 1000)
y = np.sqrt(r**2 - x**2)  # upper half of a circle

# call scipy.integrate.trapezoid to perform the integration
area = trapezoid(y, x)

# print your result and the expected answer in a formatted print statement
expected = 0.5 * np.pi * r**2  # area of a half circle
print(f"Half circle area (numerical): {area:.6f}")
print(f"Expected value: {expected:.6f}")
```
* Half circle area (numerical): 1.570744
* Expected value: 1.570796 
## Gaussian area vs expectation
```
# import scipy.integrate.trapezoid
from scipy.integrate import trapezoid
import numpy as np

# set up x and y arrays for the gaussian
mean = 0
sigma = 1
x = np.linspace(-sigma, sigma, 1000)
y = (1 / (sigma * np.sqrt(2 * np.pi))) * np.exp(-0.5 * ((x - mean) / sigma)**2)

# call scipy.integrate.trapezoid to perform the integration between -sigma and sigma
area = trapezoid(y, x)

# print your result and the expected answer in a formatted print statement
expected = 0.682689  # accepted area under the normal distribution from -σ to σ (same source as part 2)
print(f"Gaussian area (numerical): {area:.6f}")
print(f"Expected value: {expected:.6f}")
```
* Gaussian area (numerical): 0.682689
* Expected value: 0.682689
# Part 5 - Calculating area using Monte Carlo
## mcintegrate function
* We now define a new function to use the Monte Carlo technique of analyzing random points on a geometry to get an area estimation.
```
# your monte carlo function here

def mcintegrate(func, xmin, xmax, ymin, ymax, N, visualize=False):
    '''
    Estimates the area under a function using Monte Carlo integration.

    Inputs:
    - func: the function to integrate
    - xmin, xmax: bounds in x
    - ymin, ymax: bounds in y (for bounding box)
    - N: number of random points
    - visualize: whether to show a scatter plot of hits and misses

    Returns:
    - Estimated area under the curve
    '''
    # This is generating random (x, y) points in the bounding box
    x_rand = np.random.uniform(xmin, xmax, N)
    y_rand = np.random.uniform(ymin, ymax, N)

    # This is evaluating the function at the random x-points
    y_func = func(x_rand)

    # This counts how many points fall below the function
    hits = y_rand <= y_func
    area_box = (xmax - xmin) * (ymax - ymin)
    area_estimate = area_box * np.sum(hits) / N

    # Visualization
    if visualize:
        x_vals = np.linspace(xmin, xmax, 1000)
        plt.plot(x_vals, func(x_vals), 'k-', label='Function')
        plt.scatter(x_rand[hits], y_rand[hits], color='blue', s=1, label='Below (hits)')
        plt.scatter(x_rand[~hits], y_rand[~hits], color='red', s=1, label='Above (misses)')
        plt.title(f"Monte Carlo Estimate: Area ≈ {area_estimate:.6f}")
        plt.legend()
        plt.xlabel("x")
        plt.ylabel("y")
        plt.grid(True)
        plt.show()

    return area_estimate
```
## Running Monte Carlo integration function
* Using our Monte Carlo function and making sure the “visualize” Boolean is true, we graph the integrated function, and sort the random points into color-coded groups according to whether they are above or below the function.
```
# your code to calculate the area of a half circle using monte carlo

def mycircle2(x): # Wasn't sure how/if to use the previous circle function
    return np.sqrt(1 - x**2)

area = mcintegrate(mycircle2, xmin=-1, xmax=1, ymin=0, ymax=1, N=100000, visualize=True)

expected = 0.5 * np.pi # Expected value is half the area of a unit circle
print(f"Monte Carlo estimate: {area:.6f}")
print(f"Expected value: {expected:.6f}")
```
![image](https://github.com/user-attachments/assets/d3a72abb-d0fa-42f0-86a5-a7a57c98237a)