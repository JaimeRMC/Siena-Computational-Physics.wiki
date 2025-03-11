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
* With an added driving force, the acceleration equation becomes:
 
$$ a_x = -\frac{k}{m} x - q v_x  + F_D sin(\Omega_D t)$$

* For the simulation, FD = 0 and ω_D = 0 are added as optional input parameters to make it easier to add or take away the driving force term.
## Parameters & Plotting
* Given Parameters
    * A = 0.05, m = 1, k = 1, x0 = A, vx0 = 0, φ = 0
    * ω = sqrt(k/m), T = 2π/ω, dt = T/100, tmax = 15T
```

plt.figure(figsize = (10,4))

# adjust the spacing between plots
plt.subplots_adjust(wspace=.3)

# use q = 0.5 while we vary the values of FD
myq = 0.5

# set the frequency of the damping force, OmegaD, to 1/3 of the
# natural frequency omega
Omega_D = 1/3*omega

# create a list of values to loop over
FDlist = [0, 0.5, 1.2]
for FD in FDlist:
  # call initialize and save returned arrays as t, x, and v
  t, x, v = initialize(x0, vx0, tmax, dt)

  # call calculate
  tc, xc, vc = euler_cromer_calculate(t, x, v, omega, dt, q=myq, FD=FD, Omega_D=Omega_D)

  plt.subplot(1,2, 1)
  # plot position versus time, label each plot with value of q and FD
  plt.plot(tc,xc,label=f'q={myq}, FD={FD}')

  plt.subplot(1,2,2)
  # plot velocity vs position to create a phase-space diagram
  # label each plot with value of q and FD
  plt.plot(xc,vc,label=f'q={myq}, FD={FD}')


# overplot your analytic solution from Part 1
plt.subplot(1,2,1)
t_analytic = np.linspace(0,tmax,1000)
xeqn = A*np.cos(omega*t_analytic)
plt.plot(t_analytic,xeqn,ls='--',lw=1,label='Analytic Solution')

# add legend, labels and title for the left plot
plt.legend()
plt.xlabel("Time (s)")
plt.ylabel("Position (m)")
plt.title("SHO with Damping")

plt.subplot(1,2,2)
# add legend, labels and title for the right plot
plt.legend()
plt.xlabel("Position (m)")
plt.ylabel("Velocity (m/s)")
plt.title("Phase Space")
```
![image](https://github.com/user-attachments/assets/647c50a9-cb99-4d27-ad51-03aabf0b5430)

# Part 3: Damped and Driven Pendulum
## Update to acceleration function
* Recall - angular acceleration of a simple pendulum:

$$ \frac{d^2\theta}{dt^2} = - \frac{g}{\ell} sin(\theta) $$

* Simple harmonic motion is achieved at small angles (when sinθ~θ), and the square of angular velocity ω is the remaining g/l term.
* Damping and driving forces produce bigger |θ|, resulting in chaotic motion and this updated acceleration equation:

$$ a_\theta = -\omega^2 sin(\theta) - qv  + F_D sin(\Omega_D t)$$

## Parameters & Plotting
* Given parameters: theta0 = np.pi/6, omega0 = 0, g = 9.8, l = 9.8, omega = np.sqrt(g/l), T = 2 * np.pi/omega, dt = T/100, tmax = 10 * T, myq = 0.5, OmegaD = 2/3*omega
```
###   PLOTTING
# make a figure with figsize=(10,4)
plt.figure(figsize=(10,4))
# adjust spacing between plots
plt.subplots_adjust(wspace=.3)


# calculate the result for the following damping forces
FDlist = [0, 0.5, 1.2]

# loop over values of FD
for FD in FDlist:
  # call initialize
    #TIME, POSITION, VELOCITY = initialize(x0, v0, tmax, dt)
    t, theta, v = initialize(theta0, omega0, tmax, dt)
  # call calculateP
    t, theta, omega_vals = calculateP(t, theta, v, omega, dt,  q=myq, FD=FD, OmegaD=OmegaD)

  # plot position versus time in plt.subplot(1,2,1)
    plt.subplot(1, 2, 1)
    plt.plot(t, theta, label=f"FD = {FD}, q = {myq}")
  # plot velocity vs time in plt.subplot(1,2,2)
    plt.subplot(1, 2, 2)
    plt.plot(theta, omega_vals, label=f"FD = {FD}, q = {myq}")

# overplot your analytic solution
plt.subplot(1,2,1)
t_analytic = np.linspace(0,tmax,1000)
xeqn = A*np.cos(omega*t_analytic)
plt.plot(t_analytic, xeqn, 'k--', label="Analytic")

# label axes for subplot(1,2,1) using 16 point font
plt.xlabel("Time (s)", fontsize=16)
plt.ylabel("Position (rad)", fontsize=16)

# add a title and legend for suplot(1,2,1)
plt.title("Damped and Driven Pendulum", fontsize=16)
plt.legend()

plt.subplot(1,2,2)
# label axes for subplot(1,2,2) using 16 point font
plt.xlabel("Position (rad)", fontsize=16)
plt.ylabel("Velocity (rad/s)", fontsize=16)

# add a title (Phase Space Diagram) and legend for suplot(1,2,2)
plt.title("Phase Space Diagram", fontsize=16)
plt.legend()
plt.show()
```
![image](https://github.com/user-attachments/assets/84f45b21-92ca-4412-baec-8ae5ee60058f)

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