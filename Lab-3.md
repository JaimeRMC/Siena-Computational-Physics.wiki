# Radioactive Decay: Background
* Ordinary Differential Equation
    * A differential equation relates an unknown function and its derivative(s). An ordinary differential equation is a differential equation that only depends on one variable.
* Taylor Expansion
    * A Taylor Expansion approximates the value of a function that might not be able to be approximated by integration. The Taylor Expansion rewrites the function as an infinite sum of terms, where each incorporated addend brings the approximation closer to the actual function value. 
* Euler Method
    * General form: y_n+1 = y_n + step(t_n, y_n)
    * This is a first order method, so local error is proportional to step size squared, and global error is proportional to step size. These error calculations hold because global error is bigger than local error by a factor of the step size.
    * Euler's method is useful algebraically because we can control the accuracy of our approximation with the number of terms we report, as well as the step size between values calculated.
# Radioactive Decay: This Lab
* Uranium Decay Application
    * The Euler approximation in this code iterates small time steps, and updates the number of nuclei with N(t+(delta-t)) = N(t) - N/tau(delta-t)
* Usefulness of Euler despite having the analytic solution
    * With our Euler approximation, we can graphically visualize the line segments that build the general curve.
    * We can also play with time steps, keeping in mind that smaller time steps reduce error at the cost of more calculations.
![image](https://github.com/user-attachments/assets/af6e5031-6f79-469a-ad1f-b92e18b0965d)
# Euler Air Resistance
* Usefulness of Euler Method
    * The Euler method is a numerical technique for approximating solutions to differential equations by stepping forward in small time increments (Δt). 
    *It helps model motion when analytical solutions are impractical, as seen in our cyclist simulation, where we predict velocity changes using Newton’s Second Law.
* Modeling Complex Forces
    * Real-world forces, like air resistance, complicate motion. 
    * While a constant force leads to linear acceleration, air resistance limits velocity. 
    * Adding this to our Euler calculations makes the model more realistic by preventing infinite speed growth.
* Accuracy and Time Step Choice
    * Smaller Δt values improve accuracy but increase computation time, while larger values risk instability. 
    * A well-chosen Δt balances efficiency and precision; in our case, Δt=0.1 seconds provided reliable results.
# Cyclist Lab: Overview
* This project explores the numerical modeling of an object falling under the influence of gravity and air resistance using the Euler Method. Instead of solving differential equations analytically (which is often impossible for complex systems), we use a stepwise numerical approach to approximate the motion.
* Newton’s third law: F = ma
    * Isolating for acceleration gives a = F/m, but for free fall under only gravity, acceleration is simply a = g.
    * However, when air resistance is introduced, we use the drag force, which is inversely proportional to velocity: F(drag) = -bv
* Using the Euler Method, we numerically update velocity and position at each small time step Δt, instead of solving a differential equation directly. This allows us to observe how air resistance affects motion over time.
# Cyclist Lab: Modeling With & Without Air Resistance
* Modeling free-fall without air resistance
    * This is used for objects falling under gravity alone. The object starts at rest, and at each time step Δt, velocity us updated with v(i+1) = v(i) + gΔt, and position is updated with x(i+1) = x(i) + v(i)*Δt. 
```
# define variables and initial conditions

P = 400
m = 70
v0 = 4
dt = 0.1
tmax = 200

# call initialize and save output as t,v
t, v = initialize(v0, tmax, dt)
# call calculate, and save output as tnoair,vnoair
tnoair, vnoair = calculate(t, v, dt, P, m)

# plot velocity vs time with a line
plt.plot(t, v, color = 'k', linestyle='-', label = 'Velocity vs time')
# be sure to label the x and y axes
plt.xlabel('Time (s)')
plt.ylabel('Velocity (m/s)')
# include a legend and figure title
plt.legend()
plt.title('Velocity vs. Time')
plt.show()
```
![image](https://github.com/user-attachments/assets/d8381ac8-7984-4512-8f89-b1cef23e6d02)
# Cyclist Lab: Adding Air Resistance
* Air resistance limits velocity growth and forecasts a terminal velocity. 
* With the previously defined drag force formula, the Euler velocity with air resistance updates with this step equation: v(i+1) = v(i) + (g - (bv(i)/m))Δt
* Position updates the same way as without air resistance.
* Air resistance increases until it balances gravity, at which point acceleration becomes zero and velocity stabilizes at terminal velocity: v(terminal) = mg/b
```
P = 400
m = 70
v0 = 4
dt = 0.1
tmax = 200
rho = 1.225
C = 0.5
A = 0.33

# calculate B2
B2 = 0.5 * C * rho * A

# call intialize from Part 1, save output as tnoair,vnoair
# Already done

# calculate the Euler method with no air resistance
# save output as tnoair, vnoair
# Already done

# call intialize, save output as tair,vair
tair, vair = initialize(v0, tmax, dt)

# calculate the Euler method WITH air resistance
# save output as tair, vair
tair, vair = calculate_resist(tair, vair, dt, P, m, B2)

plt.figure(figsize = (6,6))
# plot velocity with no air resistance vs time with a solid line
plt.plot(tnoair, vnoair, color = 'k', linestyle = '-', label = 'No air resistance')
# plot velocity with air resistance vs time with a dashed line
plt.plot(tair, vair, color = 'b', linestyle = '--', label = 'Air resistance')
# be sure to label the x and y axes
plt.xlabel('time (s)')
plt.ylabel('velocity (m/s)')
# include a legend and figure title
plt.legend()
plt.title('Bicycle simulation: velocity vs. time')
plt.show()
```
![image](https://github.com/user-attachments/assets/e7d27984-2c31-40df-b9ed-657b00355a46)
# Cyclist Lab: Takeaways
* Without air resistance, velocity increases indefinitely.
* With air resistance, velocity stabilizes at terminal velocity.
* Using Euler’s method helps model real-world physics problems and approximate solutions for systems that are difficult to solve analytically