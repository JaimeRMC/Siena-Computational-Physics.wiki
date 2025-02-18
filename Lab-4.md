# Goals
This project investigates the physics of projectile motion using numerical methods, specifically modeling the trajectory of a cannonball launched from a cannon. The simulation explores how air resistance impacts the motion, range, and acceleration of the projectile. The key objectives are:

- Implement projectile motion equations numerically.
- Model the effects of air resistance on the cannonball’s trajectory.
- Compare the range with and without air resistance.
- Visualize and interpret the results through plots.

# Overview
Projectile motion describes the path of an object launched into the air under the influence of gravity. If air resistance is neglected, the trajectory follows a simple parabolic path, as dictated by kinematic equations. However, in real-world scenarios, air resistance plays a crucial role, modifying the trajectory and significantly reducing the range. 

This notebook numerically solves the equations of motion for a cannonball launched at an angle, iterating through small time steps to simulate realistic trajectories. The study provides insights applicable to ballistics, sports physics, and aerospace engineering.

# Function Warm-Up
Before working with projectiles, we ensure that numerical computations work correctly. First, we import necessary libraries:
```python
# import numpy and pyplot here
import numpy as np
import matplotlib.pyplot as plt
```

To build confidence in numerical operations, we define a function that calculates a weighted course grade:
```python
# your function here
def func(grades, weights):
  '''This function takes a list of assignment grades and the weight of each assignment type, and outputs the resulting course grade.'''
  hw = weights[0] * grades[0]
  quiz = weights[1] * grades[1]
  midterm = weights[2] * grades[2]
  project = weights[3] * grades[3]
  exam = weights[4] * grades[4]
  grade = hw + quiz + midterm + project + exam
  return grade
```

We test this function with a set of grades and weights:
```python
# create a list of grades
grades = [80, 100, 90, 95, 85, 89]
# create the list of weights
weights = [0.35, 0.15, 0.2, 0.1, 0.2]
# Feed the following array into your function
cg = func(grades, weights)
# print out your course grade
# use a formatted print statement to print two decimal places
print(f'The course grade is {cg:.2f}%.')
```

# Projectile Motion
## Parameters
To simulate the launch of a cannonball, we define key physical constants that influence its motion:
```python
# Constants
g = 9.81  # Gravity (m/s^2)
m = 0.1   # Mass of the cannonball (kg)
Cd = 0.47 # Drag coefficient for a sphere
rho = 1.225 # Air density (kg/m^3)
A = 0.01  # Cross-sectional area (m^2)
```
These parameters determine the forces acting on the projectile, including gravitational acceleration and air resistance.

## Air Resistance
Unlike idealized motion, a real cannonball moving through the air experiences drag, which is a resistive force opposing motion. The drag force is calculated using:

$$ F_d = \frac{1}{2} \rho C_d A v^2 $$

where \( v \) is the cannonball’s velocity. This force always acts opposite to the direction of motion and significantly alters both the horizontal and vertical accelerations.

### Why Consider Air Resistance?
Air resistance is crucial in real-world scenarios. Ignoring it leads to overestimating the range, which would be unrealistic for cannonball trajectories or missile launches. Including it allows for more accurate predictions in ballistics and aerospace simulations.

## Function for y-acceleration
The vertical acceleration accounts for both gravity and air resistance:

$$ a_y = -g - \frac{F_d}{m} $$

```python
# write your function to calculate the vertical acceleration
def vert_accel(v, vy, m, B2):
  '''This function calculates vertical acceleration given the object's speed, y velocity, mass, and B2 (drag coefficient).'''
  ay = -g - ((B2*v*vy)/m)
  return ay
```

## Function for x-acceleration
Similarly, the horizontal acceleration is:

$$ a_x = -\frac{F_d}{m} $$

```python
def horz_accel(v, vx, m, B2):
  '''This function calculates horizontal acceleration given the object's speed, x velocity, mass, and B2 (drag coefficient).'''
  ax = -((B2*v*vx)/m)
  return ax
```

# When to stop the calculation?
The simulation stops when the cannonball reaches the ground. This ensures the calculation stops once impact occurs.
To achieve this with code, we use a while loop to update position and velocity as long as the cannonball is above the ground.
```python
# write your calculate function to compute the Euler solution for position and velocity
# NOTE: this function will initialize the x/y position and velocities as empty lists

def euler(x0, y0, v0x, v0y, dt, m, B2):
  '''This function computes the Euler solution for position and velocity including air resistance.'''
  x = [x0]
  y = [y0]
  vx = [v0x]
  vy = [v0y]
  t = [0]
  i = 1
  while (y[i-1] >= 0):
    # Position updates
    x.append(x[i-1] + vx[i-1]*dt)
    y.append(y[i-1] + vy[i-1]*dt)
    # Velocity updates
    v = np.sqrt(vx[i-1]**2 + vy[i-1]**2)
    vx.append(vx[i-1] + horz_accel(v, vx[i-1], m, B2)*dt)
    vy.append(vy[i-1] + vert_accel(v, vy[i-1], m, B2)*dt)
    t.append(t[i-1] + dt)
    i += 1
  return x, y, vx, vy, t
```

# Plotting Results
Before plotting, we call the function to run the calculation:
```python
dt= 1
x, y, vx, vy, t = euler(x0, y0, v0x, v0y, dt, m, myB2)
print(y)
```
Then, to visualize the cannonball’s trajectory, we generate plots:
```python
plt.figure(figsize=(10,6))

plt.subplot(2,2,1)
plt.plot(t, x, 'k*')
plt.title("x position vs time")
plt.xlabel("time (s)")
plt.ylabel("x position")

plt.subplot(2,2,2)
plt.plot(t, y, 'k*')
plt.title("y position vs time")
plt.xlabel("time (s)")
plt.ylabel("y position")

plt.subplot(2,2,3)
plt.plot(t, vx, 'k*')
plt.title("x velocity vs time")
plt.xlabel("time (s)")
plt.ylabel("x velocity")

plt.subplot(2,2,4)
plt.plot(t, vy, 'k*')
plt.title("y velocity vs time")
plt.xlabel("time (s)")
plt.ylabel("y velocity")
```
![image](https://github.com/user-attachments/assets/f7882b61-e31f-43b2-b086-b85246a91638)

# Playing with Range
### How does the range vary with the initial angle?
We analyze how the range depends on the launch angle by running simulations for different firing angles:
```python
theta0_deg = np.arange(15,90,15)
theta0 = np.radians(theta0_deg)
for i in theta0:
  v0x = v0 * np.cos(i)
  v0y = v0 * np.sin(i)
  x, y, vx, vy, t = euler(x0, y0, v0x, v0y, dt, m, myB2)
  plt.scatter(x, y, label=f'{np.degrees(i):.2f} degrees')
  plt.legend()
  plt.title("y vs x for different starting angles")
plt.xlabel("x position")
plt.ylabel("y position")
```
![image](https://github.com/user-attachments/assets/a6f52b96-38de-4d7e-86bd-61e646931ba5)

### Comparing range values with and without air resistance
- Without air resistance: The cannonball follows a parabolic trajectory, with the range determined by:

$$ R = \frac{v_0^2 \sin(2\theta)}{g} $$

- With air resistance: The range is significantly reduced due to drag forces slowing the motion.