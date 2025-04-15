# Goals
This lab introduces and explores random walks in 1D and 2D as foundational models for understanding diffusion. By writing simulations and analyzing outputs, the goal was to:
* Develop intuition for stochastic (random) motion through coding.
* Visualize how random processes evolve over time.
* Understand how diffusion emerges statistically from simple rules.
* Practice using histograms, plotting, and animation to visualize simulation results.

# Overview
This lab focuses on using computational simulations to explore the behavior of random walks, which are much like real-world diffusion processes. It starts by working with simple random number generation to simulate dice rolls and then progressively builds toward more complex models of motion in one and two dimensions. The developing skillset includes:
* Using Python to simulate random processes.
* Visualizing randomness through plots and animations.
* Observing how mean squared displacement evolves over time—key to recognizing diffusion.
* Applying physics ideas to model microscopic motion, such as Brownian motion, by confining a random walker in a box.

# Part 0: Random number generation by simulating dice rolls
* Created a function rolldie(x) that simulates rolling a fair six-sided die x times using np.random.randint(1,7,x).
* Ran the function for 10, 100, and 1000 rolls.
* Plotted histograms of results side-by-side to see how the distribution becomes more uniform as sample size increases.
```
# your function rolldie here
def rolldie(x):
  '''
  This function simulates rolling a die by randomly picking an integer from 1 to 6.
  '''
  return np.random.randint(1, 7, x)

# call your function and make your plot here
aroll = rolldie(10)
broll = rolldie(100)
croll = rolldie(1000)

plt.figure(figsize=(14,8))

plt.subplot(1,3,1)
plt.hist(aroll, bins=np.arange(1,8), edgecolor='black')
plt.title('10 die rolls')

plt.subplot(1,3,2)
plt.hist(broll, bins=np.arange(1,8), edgecolor='black')
plt.title('100 die rolls')

plt.subplot(1,3,3)
plt.hist(croll, bins=np.arange(1,8), edgecolor='black')
plt.title('1000 die rolls')
![image](https://github.com/user-attachments/assets/7e7d0ce6-763d-4d04-9c72-8733f7dcb46e)
```
This illustrates the Law of Large Numbers, where more rolls lead to a more uniform distribution across all six outcomes.

# Part 1: Simulating a 1D random walker
* Wrote a function randomwalker(Nsteps=100, stepsize=1) that simulates 1D motion.
* Each step randomly moves left or right by one unit.
* Simulated and plotted multiple walks:
```

# Your randomwalker function here
def randomwalker(Nsteps=100, stepsize=1):
  '''
  This function initializes an array x of length Nsteps to store the x values at each step.
  It then calculates the walker's position at each of the steps.

  Input:
  Nsteps - default value 100
  stepsize - default value 1

  Output:
  Position array
  '''
  xarr = np.zeros(Nsteps)
  for i in range(1, Nsteps):
        rand = np.random.random()
        if rand < 0.5:
            xarr[i] = xarr[i-1] - stepsize
        else:
            xarr[i] = xarr[i-1] + stepsize
  return xarr

# your code and graph here
walker1 = randomwalker(Nsteps=100, stepsize=1)
walker2 = randomwalker(Nsteps=100, stepsize=1)

plt.figure(figsize=(10, 6))

plt.plot(walker1, marker='o', linestyle='-', color='b', label="Walker 1")  # Walker 1 with blue circles
plt.plot(walker2, marker='x', linestyle='-', color='r', label="Walker 2")  # Walker 2 with red crosses

plt.title('Random Walkers\' Position vs Step Number')
plt.xlabel('Step Number')
plt.ylabel('Position')
plt.legend()
plt.grid(True)
plt.show()
```
![image](https://github.com/user-attachments/assets/c57a78e3-b3e5-4b83-a004-c40e586cde17)
* Plotted average squared displacement over time:
```

Nwalkers = 500
Nsteps = 100
# create an array xsq_sum to store 100 values of the x^2
xsq_sum = np.zeros(Nsteps)
# create a loop to call your function 500 times (or Nwalkers times)
for i in range (Nwalkers):
  x = randomwalker(Nsteps=100, stepsize=2)
# after each call, square the x values that are returned and add them to xsum
  xsq_sum += x**2

# once the loop is over, divide xsum by the number of walkers to get xsq_ave
avg = xsq_sum/Nwalkers

# create a plot of xsq_ave versus the number of steps.
plt.figure()
plt.plot(np.arange(0,Nsteps), avg)

# fit a polynomial to your data


# plot the best-fit polynomial with the data


coeffs = np.polyfit(np.arange(Nsteps), avg, 1)
poly = np.poly1d(coeffs)

plt.plot(np.arange(Nsteps), poly(np.arange(Nsteps)), label=f'Fit: m = {coeffs[0]:.3f}', color='red')

plt.xlabel('Number of steps')
plt.ylabel('xsq_ave')
plt.legend()
```
![image](https://github.com/user-attachments/assets/5edc99e3-ab38-44b1-b1c1-a9c4ed7ad9e6)
```
Nwalkers = 500
Nsteps = 100
xsq_sum = np.zeros(Nsteps)
for i in range (Nwalkers):
  x = randomwalker(Nsteps=100, stepsize=2)
  xsq_sum += x**2
avg = xsq_sum/Nwalkers

steps = np.arange(1, Nsteps + 1)
plt.plot(steps, avg)
coeffs = np.polyfit(steps, avg, 1)
fit_line = np.polyval(coeffs, steps)
plt.plot(steps, fit_line, 'r--')
plt.xlabel('Steps')
plt.ylabel('<x^2>')
plt.title('<x^2> vs Steps for 1D Random Walk')
```
![image](https://github.com/user-attachments/assets/e6860fe4-3939-4b6a-a7ac-72e28526b7ff)
The walker has no memory. On average, the position stays around zero, but the mean squared distance increases linearly with time. The slope of the graph is around 1, which demonstrates this proportionality.

# Part 2: Extending a random walker into 2D
* Adapted code to allow movement in a random direction in two dimensions.
```

# write a function randomwalker2d here
def randomwalker2d(Nsteps=100, stepsize=1):
  '''
  This function initializes an array x of length Nsteps to store the x values at each step. (same for a y array)
  It then calculates the walker's position in 2D at each of the steps.

  Input:
  Nsteps - default value 100
  stepsize - default value 1

  Output:
  Position arrays
  '''
  xarr = np.zeros(Nsteps)
  yarr = np.zeros(Nsteps)

  for i in range(0, Nsteps-1):
    c = np.random.random()
    theta = c*2*np.pi
    x = np.cos(theta)*stepsize
    y = np.sin(theta)*stepsize
    xarr[i+1] = xarr[i] + x
    yarr[i+1] = yarr[i] + y

  return xarr, yarr
```
```
# create a test for your randomwalker2d function and plot the resulting (x,y) positions
x, y = randomwalker2d(Nsteps=100, stepsize=1)

plt.plot(x,y)
plt.xlabel('x')
plt.ylabel('y')
```
![image](https://github.com/user-attachments/assets/c3ea8e7c-d8f1-4792-99ed-7de8728ea65e)
* Calculated the average squared radial distance ⟨r²⟩ from the origin

```
# determine how <r^2> scales with the number of steps, as we did in Part 1


Nwalkers = 500
Nsteps = 100
xsq_sum = np.zeros(Nsteps)
for i in range (Nwalkers):
  x, y = randomwalker2d(Nsteps=100, stepsize=1)
  xsq_sum += x**2 + y**2
avg = xsq_sum/Nwalkers

coeffs = np.polyfit(np.arange(Nsteps), avg, 1)
print(coeffs)
```
* slope = 0.97027166
* intercept = 0.96992745

# Part 3: Confining the 2D walker to a box to mimic Brownian motion
* NOTE: Brownian motion — microscopic particles in a fluid colliding randomly and bouncing off of container walls
* Reused the 2D random walk code but added boundary constraints to keep the particle inside a 10x10 box.
* If the particle hits the wall, it randomly selects a new direction and continues.
Function:
```
# Your code here
# write a function randomwalker2d here
def brownian(Nsteps=100, stepsize=1):
  '''
  This function simulates 2D motion of a particle confined to a box of length L=10.

  Input:
  Nsteps - default value 100
  stepsize - default value 1

  Output:
  Position arrays
  '''
  xarr = np.zeros(Nsteps)
  yarr = np.zeros(Nsteps)

  for i in range(0, Nsteps-1):
    theta = np.random.randint(0, 2*np.pi)
    x = np.cos(theta)*stepsize
    y = np.sin(theta)*stepsize
    xnew = xarr[i] + x
    ynew = yarr[i] + y

    while (xnew < -10) | (ynew < -10) | (xnew > 10) | (ynew > 10):
      theta = np.random.randint(0, 2*np.pi)
      x = np.cos(theta)*stepsize
      y = np.sin(theta)*stepsize
      xnew = xarr[i] + x
      ynew = yarr[i] + y

    xarr[i+1] = xarr[i] + x
    yarr[i+1] = yarr[i] + y

  return xarr, yarr
```
Graph with 100 steps:
```
# plot the (x,y) position of the particle using 100 steps
x1, y1 = brownian(Nsteps=100, stepsize=1)
plt.plot(x1,y1)
```
![image](https://github.com/user-attachments/assets/f2908a82-b6c2-47a4-a666-13b208dc445a)
Graph with 1000 steps:
```
# plot the (x,y) position of the particle using 1000 steps
x, y = brownian(Nsteps=1000, stepsize=1)
plt.plot(x,y)
```
![image](https://github.com/user-attachments/assets/36e58872-a8bf-4273-85c0-b8d8f27aa296)

# Part 4: Animating Brownian motion to observe dynamic behavior
* Used Matplotlib’s animation tools to create a live animation of the particle’s path over time.
* Played with the number of steps and frame rate to clearly visualize motion.
```
from matplotlib.animation import FuncAnimation
from matplotlib import rc

# ANIMATION CODE
# number of steps of random walker
nsteps = 100
print(f"Our animation will have {nsteps} timesteps")
L = 10 # length of the box that the particle is in


# call your random walker function to get the
# x and y positions
# pass in the length of the box L and the number of steps nsteps
xrand, yrand = brownian(Nsteps=1000, stepsize=1)

fig = plt.figure()
# set the range of our axes to the size of the box
ax = plt.axes(xlim=(-L, L), ylim=(-L,L))


# We also need to create an empty point that we'll draw into each frame
# This looks weird but it's just a regular plot...with no data in it!
point, = ax.plot([], [], 'ro', markersize=20)
line, = ax.plot([], [], '-', markersize=20)

# We need an initialization function that empties the point at the start
# of the animation
#
# These initialization routines are fairly common in other programs and
# routines.
#
# Note that all this is doing is emptying out the data!
def init():
    point.set_data([], [])
    line.set_data([], [])
    return point,

# Now we need an animate function that takes in the step number
# and sets the values for the points
def animate(i):
    xpos = xrand[i]
    ypos = yrand[i]
    point.set_data([xpos], [ypos])
    line.set_data(xrand[0:i], yrand[0:i])
    return point,

# Note that the number of frames is the number of steps here, though it doesn't have to be
# interval is the time in milliseconds between frames
# blit is whether or not to *only* draw the new stuff, see what happens when it's False
anim_walker = FuncAnimation(fig, animate, init_func=init,
                               frames=nsteps, interval=100, blit=True)

# We need this so it doesn't draw an extra figure
plt.close()

# Run the animation here
rc('animation', html='jshtml')
anim_walker
```
![image](https://github.com/user-attachments/assets/514fb34d-6c3d-41e3-93a3-56ccc02d67bc)
The above image is the starting point for the particle before the animation begins. In the animation, the particle moves and only in small steps and does not go beyond the wall because it “bounces” off by finding a different direction to move.