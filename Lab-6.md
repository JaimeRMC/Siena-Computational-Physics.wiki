# Goals
The primary goal of this lab is to model the motion of a planet orbiting a star using numerical integration techniques. Specifically, we aim to:
* Implement a computational model of planetary motion using Newton's laws of motion and gravity.
* Simulate the Earth's orbit around the Sun using Astronomical Units (AU) for distance and years for time.
* Develop a flexible framework that can be adapted to model other two-body systems.
* Analyze the stability and accuracy of different numerical integration methods, such as Euler's and Verlet’s methods.
* Visualize orbital trajectories to understand the impact of different initial conditions on planetary motion.
# Overview

In this lab, we construct a numerical model to simulate planetary motion using an iterative time-stepping approach:
* Initialization: Define the initial conditions for position, velocity, total simulation time, and time step.
* Numerical Integration: Implement integration techniques such as Euler's and Verlet’s methods to update position and velocity iteratively.
* Force Calculation: Compute the gravitational force acting on the planet based on Newton’s law of universal gravitation.
* Simulation Execution: Run the numerical simulation over multiple time steps to track the planet’s motion.
* Visualization: Plot the trajectory of the planet to verify that it follows an elliptical orbit, consistent with Kepler’s laws of planetary motion.
# Functions
## Initialize
* inputs x and y position and velocity, total time tmax, and time step dt
* calculates number of time steps and sets initial values for the time, position, and velocity arrays
* outputs time, position, and velocity arrays for use in later functions
```
def initialize(x0, y0, v0x, v0y, tmax, dt):
  '''This function creates arrays for position and velocity, sets up the initial values for each array, and calculates the number of time steps.'''
  nsteps = int(tmax/dt)
  tarr = np.zeros(nsteps)
  xarr = np.zeros(nsteps)
  xarr[0] = x0
  yarr = np.zeros(nsteps)
  yarr[0] = y0
  vxarr = np.zeros(nsteps)
  vxarr[0] = v0x
  vyarr = np.zeros(nsteps)
  vyarr[0] = v0y
  return tarr, xarr, yarr, vxarr, vyarr
```
## Distance
* inputs Earth’s x and y position
* calculates the distance between the Earth and Sun
* outputs this radius r
```
def distance(x,y):
  '''This function calculates the distance between the Earth and the Sun given the Earth's x and y positions.'''
  r = np.sqrt(x**2 + y**2)
  return r
```
## Calculate
* inputs time, position, and velocity arrays from initialize function
* calculates vx, vy, and time
* uses Euler or Euler-Cromer method depending on optional Boolean input
* outputs updated arrays for time, position, and velocity
```
def calculate(tarr, xarr, yarr, vxarr, vyarr, dt, cromer=True):
  '''This function calculates x and y velocities and time, using either Euler-Cromer or Euler.'''
  for i in range(1, len(tarr)):
    ax = -4*np.pi**2 * (xarr[i-1]/distance(xarr[i-1],yarr[i-1])**3)
    ay = -4*np.pi**2 * (yarr[i-1]/distance(xarr[i-1],yarr[i-1])**3)
    tarr[i] = tarr[i-1] + dt
    vxarr[i] = vxarr[i-1] + ax*dt
    vyarr[i] = vyarr[i-1] + ay*dt
    if cromer==True:
      xarr[i] = xarr[i-1] + vxarr[i]*dt
      yarr[i] = yarr[i-1] + vyarr[i]*dt
    else:
      xarr[i] = xarr[i-1] + vxarr[i-1]*dt
      yarr[i] = yarr[i-1] + vyarr[i-1]*dt
  return tarr, xarr, yarr, vxarr, vyarr
```
## Make_Plots
* inputs time, position, and velocity arrays from calculate function
* creates scatter subplots for:
    * y vs x
    * xarr, yarr, and the radius vs time
    * vxarr, vyarr, and the magnitude of the total velocity vs time
```
def make_plots(tarr, xarr, yarr, vxarr, vyarr):
  '''
  This function makes three scatter subplots:
  1) y vs x
  2) xarr, yarr, and the radius vs time
  3) vxarr, vyarr, and the magnitude of the total velocity vs time
  '''
  plt.figure(figsize=(15,4))
  plt.subplots_adjust(wspace=.35)

  plt.scatter(xarr,yarr,c=tarr,s=10)
  plt.colorbar(label="Time (yr)")
  plt.axis('equal')

  plt.subplot(1,3,1)
  plt.scatter(yarr,xarr)
  plt.xlabel("x position (AU)")
  plt.ylabel("y position (AU)")
  plt.title("x vs y")

  plt.subplot(1,3,2)
  plt.scatter(tarr, xarr, label="x position vs time")
  plt.scatter(tarr, yarr, label="y position vs time")
  plt.scatter(tarr, distance(xarr,yarr), label="radius vs time")
  plt.legend()
  plt.xlabel("time (s)")
  plt.ylabel("position (AU)")
  plt.title("Position vs time")

  plt.subplot(1,3,3)
  v = np.sqrt(vxarr**2+vyarr**2)
  plt.scatter(tarr, vxarr, label="x velocity vs time")
  plt.scatter(tarr, vyarr, label="y velocity vs time")
  plt.scatter(tarr, v, label="total velocity vs time")
  plt.legend()
  plt.xlabel("time (s)")
  plt.ylabel("velocity (AU/yr)")
  plt.title("Velocity vs time")
```
## Main
* inputs initial x and y position and velocity, total time tmax, time step dt, and optional Boolean Cromer
* calls initialize, calculate, and make_plots functions
* returns updated arrays for time, position, and velocity
```
def main(x0, y0, v0x, v0y, tmax, dt, cromer=True):
  itarr, ixarr, iyarr, ivxarr, ivyarr = initialize(x0, y0, v0x, v0y, tmax, dt)
  ctarr, cxarr, cyarr, cvxarr, cvyarr = calculate(itarr, ixarr, iyarr, ivxarr, ivyarr, dt, cromer=True)
  make_plots(ctarr, cxarr, cyarr, cvxarr, cvyarr)
  return ctarr, cxarr, cyarr, cvxarr, cvyarr
```
# Original Orbitals
## Parameters
* x_0 = 1 (AU)
* y_0 = 0 (AU)
* v0x = 0 (AU/yr)
* v0y = 2π (AU/yr)
* tmax = 1
* dt = 0.01
## Graphs
```
# call main
tarr, xarr, yarr, vxarr, vyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=True)
tarr
```
![image](https://github.com/user-attachments/assets/35ee2258-867d-4109-93ad-f62a1c83a454)
## Question 1
Describe the Earth's orbit.  How does the radius change with time?  How does the magnitude of the velocity or speed change with time?
* The Earth's orbit around the Sun is slightly elliptical, so its distance from the Sun changes over the year. It is closest in early January and farthest in early July. Because of this, Earth's speed also varies—it moves faster when closer to the Sun and slower when farther away. This happens due to the Sun's gravity and how angular momentum is conserved. Though these changes are subtle, they affect the timing of the seasons and how much sunlight we receive.
# Modifying Initial Velocity
## Increasing Velocity
* Changed parameter: v0y = 2π + 1 (AU/yr)
![image](https://github.com/user-attachments/assets/1bd083de-45e0-48c0-8382-a69ac11072bc)
## Decreasing Velocity
* Changed parameter: v0y = 2π - 1 (AU/yr)
![image](https://github.com/user-attachments/assets/0e3e149b-d4b7-4f7d-bf0b-5b6be05dad50)
## Question 2
Describe what happens to the Earth's orbit when you increase the initial velocity.  Describe how the distance between the Earth and Sun changes with time.  Describe how the Earth's speed changes with time. What is the relationship between speed and distance from the Sun?
* When the Earth's initial velocity is increased, its orbit becomes more elongated, and it moves farther from the Sun. The distance between the Earth and the Sun steadily increases over time, so the planet could escape orbit if the velocity got too high. The Earth's speed initially starts high but decreases as it moves away from the Sun due to weaker gravitational attraction. This follows the general trend that a planet slows down as it moves farther from the Sun.

Describe what happens to the Earth's orbit when you decrease the initial velocity. Describe how the distance between the Earth and Sun changes with time.  Describe how the Earth's speed changes with time. What is the relationship between speed and distance from the Sun?
* When the Earth's initial velocity is decreased, its orbit becomes smaller and more elliptical, pulling it closer to the Sun. The distance between the Earth and the Sun decreases over time, leading to a tighter orbit. The Earth speeds up as it approaches the Sun because of the stronger gravitational pull. This shows that as a planet gets closer to the Sun, it moves faster.

Kepler's 1st Law states that the planets orbit the Sun in elliptical orbits, with the Sun at one of the foci.  Are your modeling results consistent with Kepler's 1st Law?  What determines if a planet or other solar system body orbits in a circular or elliptical orbit?
* The modeling results are consistent with Kepler's first law because in the original and reduced velocity cases, the orbits remain elliptical, while the increased velocity case suggests a trajectory approaching escape. Whether a planet's orbit is circular or elliptical depends on its initial velocity. So if it matches the required speed for a circular orbit, it remains circular; otherwise, it follows an elliptical path.

Kepler's 2nd Law states that planets sweep out equal area in equal time.  This means that planets travel faster when they are closer to the Sun, and slower when they are further from the Sun.  Are your modeling results consistent with Kepler's 2nd Law?
* The simulation supports this by showing that when the initial velocity is decreased, the Earth moves closer to the Sun and speeds up, while when the initial velocity is increased, the Earth moves farther away and slows down. It confirms that a planet's speed is directly related to its distance from the Sun, as a stronger gravitational attraction at smaller distances leads to faster motion. Hence, the results align with Kepler's Second Law by demonstrating how orbital motion is governed by the balance between gravitational force and velocity.
# Stability of Orbital Model
## Changing total time
* The following graphs have increased the total time to 2, 3, and 4 years respectively.
![image](https://github.com/user-attachments/assets/f54aafc9-1dd9-49a6-a40a-6f65b32dea9a)
## Question 3
Does the orbit stay stable?  If the orbit stays stable, then the points from multiple orbits will fall on top of each other.
* Yes, the orbit stays stable because if you change inputs other than initial velocity, the same graphical result is obtained.
# Euler vs Euler-Cromer
## Parameters
* x_0 = 1 (AU)
* y_0 = 0 (AU)
* v0x = 0 (AU/yr)
* v0y = 2π (AU/yr)
* tmax = 1
* dt = 0.01
## Graph
```
tarr, xarr, yarr, vxarr, vyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=False)
```
![image](https://github.com/user-attachments/assets/9ed48532-a31f-4ae7-a1a4-fc92ad9245ca)
## Question 4
Does orbit stay stable when using the Euler method? Describe what happens to the radius and speed over time.  What does this imply about the total energy of our Earth-Sun model? Are your results consistent with what we observed when using the Euler method to model the simple harmonic motion of a mass on a spring? Is the Euler method appropriate to use when modeling planetary motion?
* The Euler method leads to a less stable orbit over time because it does not properly conserve energy. Unlike Euler-Cromer, which updates velocity before position, the standard Euler method updates position and velocity simultaneously, causing the system to slowly gain or lose energy. When run for tmax = 4 years, the planet's trajectory gradually expands outward, which suggests an artificial increase in energy. In contrast, the Euler-Cromer method better maintains an elliptical orbit because it correctly accounts for velocity changes before updating position, and preserves the system's physical stability.
# Mars Model
## Background from notebook
For objects moving in elliptical orbits, the maximum distance between the planet and Sun is:

$$r_{max} = a(1+e) $$

At this point, the object is moving with its slowest speed (Kepler's Second Law).  The min speed is given by:

$$v_{min} = \sqrt{GM_{sun}} \sqrt{\frac{1-e}{a(1+e)} \left( 1 + \frac{M_P}{M_{sun}}\right) }$$

Kepler's 3rd Law states that the period squared is proportional to the semi-major axis cubed.  When dealing with objects that are orbiting the Sun, if we measure the period in years and the semi-major axis (or radius) in AU, then the relationship simplifies to:

$$p_{yr} ^2 = a_{AU}^3.$$

## Parameters & Plotting
```
# Mars
a = 1.52
e = 0.093
M_sun = 2e33
M_p = 6.6e23
G = 39.478

r_max = a * (1 + e)
v_min = np.sqrt(G * (1 - e) / (a * (1 + e)) * (1 + M_p / M_sun))

x0 = r_max
y0 = 0
v0x = 0
v0y = v_min
tmax = np.sqrt(a**3) # Kepler's 3rd Law
dt = 0.01

tarr, xarr, yarr, vxarr, vyarr = main(x0, y0, v0x, v0y, tmax, dt, cromer=True)
```
![image](https://github.com/user-attachments/assets/898202d8-a061-473f-b880-de53c29b3900)
## Commentary
This shows a nearly circular orbit instead of the expected elliptical orbit for Mars. However, the orbit looks stable, so the numerical integration is working correctly. The planet follows a closed path without drifting away or spiraling in. Kepler’s Third Law predicts a period of about 1.87 years for Mars, and from my plot, the planet completes an orbit in roughly the right amount of time.
# Conclusion
This lab demonstrates how numerical methods can be used to accurately model planetary motion. This exercise provides a foundation for further exploration of celestial mechanics and computational physics, allowing for extensions such as multi-body simulations and relativistic corrections. By leveraging computational techniques, we can:
* Recreate realistic orbital paths that obey Kepler’s laws.
* Compare the effectiveness of different numerical integration methods in terms of accuracy and stability.
* Extend the model to explore variations in orbital parameters, such as different planetary masses or eccentricities.