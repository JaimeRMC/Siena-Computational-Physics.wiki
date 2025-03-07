# Overview & Goals
This lab explores Simple Harmonic Motion (SHM) using a mass on a spring system. The motion is analyzed numerically through different computational methods:

* Part 1: Visualizing experimental data and deriving the analytic solution.
* Part 2: Implementing the Euler Method to numerically approximate the motion.
* Part 3: Refining the model using the Euler-Cromer Method for improved accuracy.

We compare experimental data with theoretical predictions, analyze the impact of numerical methods, and plot position, velocity, and energy over time.

# Part 1: Visualize Data and Plot Solution for Simple Harmonic Oscillator

## Understanding Simple Harmonic Motion
Simple Harmonic Motion (SHM) describes a system where a **restoring force** acts proportional to displacement, following Hooke's Law:

$$ F = -kx $$

Applying Newton's second law (F = ma), we get the equation of motion:

$$ m \frac{d^2 x}{dt^2} = - kx $$

Rearranging,

$$ \frac{d^2 x}{dt^2} + \frac{k}{m} x = 0 $$

This is the standard form of SHM, with a general solution:

$$ x(t) = A cos(\omega t - \phi) $$

where:
* x(t) is the position of the mass at time t
* A is the amplitude (maximum displacement)
* omega = sqrt(k/m) is the angular frequency
* phi is the phase shift determining the initial position.

## Data Wrangling
After importing numpy and matplotlib, we install wget to transfer data from github to python:
```
!pip install wget
import wget
```
```
!wget https://raw.githubusercontent.com/rfinn/computational_physics/refs/heads/main/data/shm_mass_spring_good.csv
```
We then use astropy to read in the data file, which contains columns for time, position, velocity, and acceleration:
```
from astropy.io import ascii
data = ascii.read("shm_mass_spring_good.csv",delimiter=',')
```
Finally, we save the time and position variables as arrays, and subtract the average from the position:
```
# save the time and position data
time = data["Time(s)"]
position = data["Position(m)"]
velocity = data["Velocity(m/s)"]
# subtract the mean of the position from the position
sub_mean = position - np.mean(position)
sub_mean 
```
## Plotting Position vs Time
This is the Position vs Time plot using the GitHub data set:
```
# code to plot your position vs time data here
plt.plot(time, sub_mean)
plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.title("Position vs Time")
plt.show()
```
![image](https://github.com/user-attachments/assets/966b491f-c2e3-41d4-a75e-165638453a60)

## Parameters of the Analytic Solution
* A = 0.041 (amplitude in meters)
* T = 0.75 (period in seconds)
* ω = 2π/T

## Plotting data against analytic solution
Before plotting, we need a function to calculate the position of the SHO at a given A, T, ω, and time t:
```
def pos(A, omega, phi, t):
  "This function calculates the position of the SHO using A, omega, phi, and t"
  pos = A * np.cos((omega*t) - phi)
  return pos
```
Now we plot the data set (blue) against the analytic solution (orange), playing with phi until there is a considerable match:
```
phi = -np.pi/4 # radians

plt.plot(time, sub_mean)
plt.plot(time, pos(A, omega, phi, time))
plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.title("Position vs Time")
plt.show()
```
![image](https://github.com/user-attachments/assets/300e2d09-49fa-44c7-ae5b-c87bf560f6e3)

## Recording initial position and velocity
| Parameter | Value |
|--|--|
|$x_0$ |0.0293 |
|$v_0$ |-0.322 |
| $\omega$ |8.38 |
| $k/m$ |70.2 |

# Part 2: Modeling motion with Euler Method