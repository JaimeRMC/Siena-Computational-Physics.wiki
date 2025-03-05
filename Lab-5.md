⚠️ TO ADD BEFORE GRADING: Part 3 main function ⚠️ 

# Goals
* How does damping affect the motion of a damped oscillator in the form of a mass on a spring?
* How does a damping coefficient (q) influence oscillatory motion?
* How do driving forces (FD) affect the motion of a driven pendulum system?
* When does a driven pendulum exhibit periodic versus chaotic motion?
* How do numerical results from the Euler-Cromer method compare to respective analytical solutions?

# Overview
* Modeled the damped harmonic oscillator using a mass-spring system
    * Implemented equations that describe motion under different levels of damping
* Simulated and plotted the motion for varying damping constants (q)
    * Observed effects on oscillation amplitude and energy dissipation
* Extended model to a driven pendulum
    * Added a periodic external driving force (FD) to see how the system behaves under different conditions.
* Analyzed phase space plots to distinguish between stable, periodic motion and chaotic behavior in the driven pendulum
* Compared numerical results to analytical approximations
* Interpreted results by identifying the conditions under which damping or driving forces dominate the system’s motion

# Part 1: Euler-Cromer Method for Simple Harmonic Oscillator with Damping
## Acceleration Function
* The acceleration of a mass on a spring with damping force is modeled by:

$$ a_x = - \omega^2 x - q v_x $$

where $\omega^2 = \frac{k}{m}$.

* This acceleration function models a simple harmonic oscillator with the negative angular frequency squared term, and subtracts an additional, q-sized velocity term that scales with physical damping.
    * The term for velocity in the x is an optional argument, which means its default value is zero until it is explicitly assigned a value when the whole function is called later.
```
def acceleration(omega, x, q=0, vx=0, FD=0, Omega_D=0, t=0):
  """
  description: This function calculates the acceleration for a simple harmonic oscillator with damping.
  parameters: Angular frequency omega, displacement from equilibrium x, damping parameter q (optional), velocity in the x direction vx (optional)
  return: Acceleration a
  """
  ax = -(omega**2 * x) - (q * vx) + (FD*np.sin(Omega_D*t))
  return ax
```
## Initialize Function
* This is from the previous lab; it gets the time steps ready for the Euler approximation.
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
## Euler-Cromer Solution Function
* The function that calculates the Euler-Cromer solution for the simple harmonic oscillator. The distinction from the Euler method is that Euler-Cromer takes the velocity of the current time step, as opposed to the velocity of the past time step. 
```
def euler_cromer_calculate(TIME, POSITION, VELOCITY, omega, dt, q=0, FD=0, Omega_D=0):
  """
  description: This function calculates the position and velocity as a function of time using the Euler-Cromer Method.
  parameters: time array TIME, position array POSITION, velocity array VELOCITY, spring constant k, mass m, time step dt
  return: New arrays for time, position, and velocity
  """
  n = len(TIME)
  for i in range(n - 1):
        VELOCITY[i+1] = VELOCITY[i] + acceleration(omega, POSITION[i], q=q, vx=VELOCITY[i], FD=FD, Omega_D=Omega_D, t=TIME[i]) * dt
        POSITION[i+1] = POSITION[i] + VELOCITY[i+1] * dt
        TIME[i+1] = TIME[i] + dt
  return TIME, POSITION, VELOCITY
```
## Parameters & Plotting
* Given Parameters
    * A = 0.5, m = 1, k = 1, x0 = A, vx0 = 0, phi = 0, ω = sqrt(k/m), T = 2π/ω, dt = T/100, tmax = 3T
```
plt.figure(figsize=(10,4))

# adjust spacing between subplots
plt.subplots_adjust(wspace=.3)

# choose 3 different values of q to create the damping scenarios shown above
qvals = [0, 0.5, 2, 5]
for myq in qvals:
  # call initialize
  TIME, POSITION, VELOCITY = initialize(x0, vx0, tmax, dt)

  # call calculate
  TIMEC, POSITIONC, VELOCITYC = euler_cromer_calculate(TIME, POSITION, VELOCITY, omega, dt, q=myq)

  plt.subplot(1,2,1)
  # plot position versus time
  plt.plot(TIMEC, POSITIONC, label=f'q = {myq}')



  plt.subplot(1,2,2)
  # plot velocity vs position - the phase space diagram
  plt.plot(POSITIONC, VELOCITYC, label=f'q = {myq}')



plt.subplot(1,2,1)
# overplot your analytic solution from Part 1
t_analytic = np.linspace(0,tmax,1000)
xeqn = A*np.cos(omega*t_analytic)
plt.plot(t_analytic,xeqn,ls='--',lw=3,label='Analytic Solution')
# label axes for subplot(1,2,1) using 16 point font
plt.xlabel("Time (s)", fontsize=16)
plt.ylabel("Position (m)", fontsize=16)
# add a title and legend for suplot(1,2,1)
plt.title("SHO with Damping")
plt.legend()

plt.subplot(1,2,2)
# label axes for subplot(1,2,2) using 16 point font
plt.xlabel("Position (m)", fontsize=16)
plt.ylabel("Velocity (m/s)", fontsize=16)
# add a title (Phase Space Diagram) and legend for suplot(1,2,2)
plt.title("Phase Space Diagram")
plt.legend()
```
![image](https://github.com/user-attachments/assets/76509075-d933-41f5-b8e6-d42b7079ad5c)

# Part 2: Damped and Driven Mass on a Spring
## Dry,  Damp,  Drenched!
### Underdamped Motion
* System oscillates while gradually losing energy due to damping
* Longer than natural period due to energy loss
* Example: swinging pendulum with air resistance
* This simulation: Small q values produce plots with decreasing amplitude over time
### Critically Damped Motion
* System returns to equilibrium as quickly as possible without oscillating
* Smooth motion
* Example: Car suspension systems
* This simulation: q value matches critical damping condition so that the plot reflects a smooth return to rest
### Overdamped Motion
* System takes longer to reach equilibrium
* Damping force is too strong and produces excessive friction/resistance
* Example: Shock absorbers in vehicles
* This simulation: Increasing a beyond the critical value produces a plot where motion decays slower than in the critically damped case. 
## Update to acceleration function
## Parameters & Plotting

# Part 3: Damped and Driven Pendulum
## Update to acceleration function
## Update to calculate function
## Parameters & Plotting

# Conclusion
* As the damping constant increases in a mass-spring system, the motion changes noticeably. 
    * With little to no damping, the mass oscillates back and forth with only a slow loss of amplitude, like a typical underdamped harmonic oscillator. 
    * When damping increases, energy is lost more quickly, and the oscillations die out sooner. At critical damping, the system returns to equilibrium as fast as possible without overshooting.
    * In the overdamped case, it moves so sluggishly that it takes even longer to settle. 
    * Generally, more damping smooths out the motion, turning sharp oscillations into a slow, steady return to rest.
* For the driven pendulum, the behavior depends on how strong the driving force is. 
    * When the force is small, the motion is regular and repeats predictably, much like a lightly damped oscillator. 
    * As the force increases, the pendulum can hit a resonance where it oscillates with large, steady swings. 
    * But if the driving force gets too strong, the motion becomes chaotic. Patterns disappear, and small differences in initial conditions lead to wildly different outcomes. At this point, long-term prediction becomes impossible, and the pendulum moves in an irregular, almost random way. 
    * The shift from predictable to chaotic motion is one of the most fascinating aspects of nonlinear dynamics, and it highlights how small changes in force can have huge effects on the system.