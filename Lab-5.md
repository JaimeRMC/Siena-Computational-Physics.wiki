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
Now we plot the data set against the analytic solution, playing with phi until there is a considerable match:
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
## Euler Method Review
The Euler Method is a basic numerical technique to approximate solutions to differential equations. For SHM:
* Compute acceleration from Hooke’s Law: 

$$ a = -\frac{k}{m}x $$

* Update velocity with the previous acceleration:

$$ v_i+1 = v_i + a_i dt $$

* Update position with the previous velocity:

$$ x_{i+1} = x_i + v_{i+1} dt $$

## Acceleration Function
This is the code for our known function for acceleration:
```
def acceleration(k, m, x):
  """
  description: This function calculates the acceleration using Hooke's law.
  parameters: Spring constant k, mass m, displacement from equilibrium x
  return: acceleration a
  """
  # your code here
  a = -(k*x)/m
  return a
```
## Initialize Function
This function initializes position and velocity arrays using np.zeros:
```
def initialize(x0, v0, tmax, dt):
  """
  description: This function calculates the number of times steps for use in the Euler approximation.
  parameters: initial position x0, initial velocity v0, total time tmax, times step dt
  return: time array, position array, velocity array
  """
  nsteps = int(tmax/dt) + 1

  TIME = np.zeros(nsteps)
  POSITION = np.zeros(nsteps)
  VELOCITY = np.zeros(nsteps)

  TIME[0] = 0.0
  POSITION[0] = x0
  VELOCITY[0] = v0

  for i in range(1, nsteps):
        TIME[i] = TIME[i-1] + dt

  return TIME, POSITION, VELOCITY
```
## Euler Function
As discussed at the beginning of the section, the Euler function updates position and velocity in a for loop:
```
def calculate(TIME, POSITION, VELOCITY, k, m, dt):
  """
  description: This function calculates the position and velocity as a function of time using the Euler Method.
  parameters: time array TIME, position array POSITION, velocity array VELOCITY, spring constant k, mass m, time step dt
  return: New arrays for time, position, and velocity
  """
  # your code here
  for i in range(len(TIME) - 1):
        acceleration = -k/m * POSITION[i]
        VELOCITY[i+1] = VELOCITY[i] + acceleration * dt
        POSITION[i+1] = POSITION[i] + VELOCITY[i] * dt
  return TIME, POSITION, VELOCITY
```
## Parameters & Plotting
Given parameters
* x0 = 0.0293
* v0 = 0.322
* A = 0.041
* m = 0.15
* k = ω^2 * m
* T = 0.75
* dt = T/100
* tmax = 5T

Now this code plots the Euler Approximation against the analytic solution: 
```
# call initialize
TIME, POSITION, VELOCITY = initialize(x0, v0, tmax, dt)

# call calculate
TIME, POSITION, VELOCITY = calculate(TIME, POSITION, VELOCITY, k, m, dt)

# plot position versus time
# set the figure size to (8,6)
# overplot your analytic solution from Part 1

x_analytic = x0 * np.cos(omega * TIME) + (v0 / omega) * np.sin(omega * TIME)

plt.figure(figsize=(8,6))
plt.plot(TIME, POSITION, label='Euler Approximation')
plt.plot(TIME, x_analytic, '--', label='Analytic Solution')
plt.xlabel('Time (s)')
plt.ylabel('Position (m)')
plt.title('Harmonic Oscillator: Euler vs Analytic')
plt.legend()
plt.show()
```
![image](https://github.com/user-attachments/assets/6959005c-8c12-4cb8-932c-a333283174e2)
## Conservation of Energy
The total mechanical energy of a mass oscillating on a spring is:

$$ E = KE + PE  $$

For a one-dimensional oscillator that is moving only in the x direction, the total energy is:

$$ E = \frac{1}{2}m v_x^2 + \frac{1}{2} k x^2 $$

Does the Euler solution conserve energy? Explain.
* No, it does not conserve energy. The numerical errors accumulate over time, which means the computed energy will drift rather than stay constant.

Is the Euler method a good approach for modeling oscillatory motion? Explain.
* Yes, this is a good approach because the Euler method adds smaller and smaller steps for more accuracy, just as oscillatory motion features oscillations that have smaller and smaller amplitude. Reporting more of these oscillations in an approximation improves accuracy, but at the cost of more (smaller) equation.

We now make a plot of total energy vs time for the Euler solution:
```
# Your plot of energy vs time here
energy = ((0.5*m*VELOCITY**2)+(0.5*k*POSITION**2))
plt.plot(TIME, energy)
plt.xlabel("Time (s)")
plt.ylabel("Energy (J)")
plt.title("Energy vs Time")
```
![image](https://github.com/user-attachments/assets/bb37d872-65ef-48da-89f8-901a7b268e9a)

# Part 3: Modeling motion with the Euler-Cromer Method
## Updating the calculate function
To reflect the Euler-Cromer method of using current instead of previous velocity, we update the calculate function to:
* Calculate $v_{i}$ before  $x_{i}$
* Use $v_{i}$ instead of $v_{i-1}$ when calculating $x_{i}$.

```
def euler_cromer_calculate(TIME, POSITION, VELOCITY, k, m, dt):
  """
  description: This function calculates the position and velocity as a function of time using the Euler-Cromer Method.
  parameters: time array TIME, position array POSITION, velocity array VELOCITY, spring constant k, mass m, time step dt
  return: New arrays for time, position, and velocity
  """
  n = len(TIME)
  for i in range(n - 1):
        acceleration = -k/m * POSITION[i]
        VELOCITY[i+1] = VELOCITY[i] + acceleration * dt
        POSITION[i+1] = POSITION[i] + VELOCITY[i+1] * dt
  return TIME, POSITION, VELOCITY
TIME, POSITION, VELOCITY = euler_cromer_calculate(TIME, POSITION, VELOCITY, k, m, dt)
```
We now plot this new Euler-Cromer solution:
```
def calculate_energy(POSITION, VELOCITY, m, k):
    return 0.5 * m * VELOCITY**2 + 0.5 * k * POSITION**2

TIME, POSITION, VELOCITY = euler_cromer_calculate(TIME, POSITION, VELOCITY, k, m, dt)
energy = calculate_energy(POSITION, VELOCITY, m, k)

plt.figure(figsize=(8,6))
plt.plot(TIME, energy, label="Euler-Cromer Energy")
plt.xlabel("Time (s)")
plt.ylabel("Energy (J)")
plt.title("Energy vs Time (Euler-Cromer)")
plt.legend()
plt.show()
```
![image](https://github.com/user-attachments/assets/2aaceb41-f7dc-43e4-b10e-7592d013934b)
## Plotting speed vs position
We make a plot of velocity vs position, which forms an ellipse, the expected shape for simple harmonic motion. It shows show energy is exchanged between kinetic and potential forms as the system oscillates—velocity is highest at equilibrium and drops to zero at maximum displacement. Since Euler-Cromer conserves energy better than standard Euler, the points stay on a stable path instead of spiraling outward or collapsing inward due to numerical errors.
```
plt.figure(figsize=(8,6))
plt.scatter(POSITION, VELOCITY, c=TIME, cmap='viridis')
plt.xlabel("Position (m)")
plt.ylabel("Velocity (m/s)")
plt.title("Velocity vs. Position (Euler-Cromer)")
plt.colorbar(label="Time (s)")
plt.show()
```
![image](https://github.com/user-attachments/assets/276ba29e-fc35-4a05-aee3-88155b7974a0)

# Bonus
We update the Euler-Cromer calculate function to include a damping force with the form:

$$ F_{damping} = -bv_{x} $$
```
def euler_cromer_damped(TIME, POSITION, VELOCITY, k, m, dt, b):
    n = len(TIME)
    for i in range(n - 1):
        acceleration = (-k * POSITION[i] - b * VELOCITY[i]) / m
        VELOCITY[i+1] = VELOCITY[i] + acceleration * dt
        POSITION[i+1] = POSITION[i] + VELOCITY[i+1] * dt
    return TIME, POSITION, VELOCITY
```
By testing out different damping factors q, we plot the undamped Euler-Cromer against increasing damping factors:
```
b_values = [0.0, 0.5, 1.0, 2.0]  # Testing different damping factors
plt.figure(figsize=(8,6))

for b in b_values:
    TIME, POSITION, VELOCITY = euler_cromer_damped(TIME, POSITION, VELOCITY, k, m, dt, b)
    plt.plot(TIME, POSITION, label=f'b = {b}')

plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.title("Damped Oscillation with Euler-Cromer")
plt.legend()
plt.show()
```
![image](https://github.com/user-attachments/assets/6aad68d2-0749-462f-bbaa-dfe99296f09f)
