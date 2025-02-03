# Goals
The purpose of this lab is to learn how to visualize data by plotting with various methods. Mainly, the lab uses the matplotlib package to display graphs.

# Overview
## Warm-Up
- This was an opportunity to practice functions from the previous lesson. A function was created to report whether an integer was odd or even using the Modulo Operator (%) to see if when divided by two, it had a remainder of 0 (even) or 1 (odd).
- Something new learned from writing this function is that since the if statements will already print the applicable result, there is no need to write "print" at the end to test the function. This redundancy will cause python to print "None" after the function result.
```
def oddeven(x):
  "This function reports whether an integer input is odd or even by seeing if it has a remainder of 0 or 1 when divided by 2"
  if type(x) != int:
    print("Please input an integer")
  if x%2 == 0:
    print("even steven")
  if x%2 == 1:
    print("that's odd...")
```
## Reading in data from a file
- This section showed how to read in files and images to work with them in later cells. This is also where the first plot of the lab is made, using the given star data set. 
- The last two lines of code here show how to label something within a graph. The notable difference between labeling inside a graph and labeling an axis/title is that the inside label requires the coordinates (of where to put it) as the first two inputs of the plt.text line.
```
# open a figure
plt.figure(figsize=(7,6))

# use the plt.plot command to plot magnitude versus temperature
# plot the points using blue stars
# set alpha=.2 so you can see the points better

plt.plot(temp, mag, 'b*', alpha=0.2)
plt.title('Magnitude vs Temperature')

# limit the x range uto (0,13000) using plt.xlim()
plt.xlim(0,13000)

# limit the x range uto (-5,20) using plt.ylim()
plt.ylim(-5,20)

# invert the x axis so that high lumonisities are on the left
ax = plt.gca()
ax.invert_xaxis()

# invert the y axis because magnitudes are weird in that
# brighter objects have lower magnitudes
ax.invert_yaxis()

# label your x and y axis
plt.xlabel('Temperature (K)')
plt.ylabel('Magnitude')

# the sequence in the lower left is white dwarfs
# add a text label to show where the white dwarfs are
# using plt.text()  (use help(plt.text) to learn how to use it.)
plt.text(10000, 12, 'White Dwarfs', fontsize=12, color='red', ha='center', va='center')

# the sequence around T=5000 and magnitude=0 are giants
# add a label to show where the giants are using plt.text()
plt.text(5000, 0, 'Giants', fontsize=12, color='green', ha='center', va='center')

plt.show()
```
![image](https://github.com/user-attachments/assets/68e67d67-bfd9-47d3-8aaa-ae269c8d65f6)
## Polar Plot
- This code show the plot for a line on a polar axis. It spirals because it is Cartesian coordinates converted to polar, which means traditional x and y being defined as an angle and radial distance away from the origin.
```
# create an array of radial values, r, that range from 0 to 2 with 200 steps
r = np.linspace(0, 2, 200)
# create an array of angles, theta, that is 2*np.pi*r
theta = 2*np.pi*r

# the main plotting commands are in place below
fig, ax = plt.subplots(subplot_kw={'projection': 'polar'})
ax.plot(theta, r)
ax.set_rmax(2)
ax.set_rticks([0.5, 1, 1.5, 2])  # Less radial ticks
ax.set_rlabel_position(-22.5)  # Move radial labels away from plotted line
ax.grid(True)

ax.set_title("A line plot on a polar axis", va='bottom')
plt.show()
```
![image](https://github.com/user-attachments/assets/5339ab52-9b60-49d4-b9d4-3d9335ae270b)
## Displaying an image
- This code pulls an image from your downloads (in the file folder icon to the right of your code) and displays it.
```
myimage = image.imread("Siena_Obs_3.jpg")
plt.imshow(myimage)
```
![image](https://github.com/user-attachments/assets/6f94015a-38c3-47bf-96ed-8614c3abdb6b)
## Fitting a straight line to data
- Numpy's polyfit is used to fit a line to data displayed in a graph.
- In np.polyfit, you must note the variables being compared in the data, followed by the degree of function you want to plot over it (a linear function has degree 1, etc)
- This code also has a helpful process for multi-step formulas that eventually make a data set to graph.
```
# enter your code here
# first create a series of comments to describe what your code will do
# then develop the code

# Load data from file (frequency (nu) and voltage (V) columns)
data = np.loadtxt("millikan.txt")

# Extract frequency and voltage columns from the data
frequency = data[:, 0]  # frequency in Hertz
voltage = data[:, 1]    # voltage in Volts

# Fit a straight line to the data
coefficients = np.polyfit(frequency, voltage, 1) # 1 denotes the degree (we want a linear function)

# Get slope (h/e) and intercept (phi) from the fit
slope = coefficients[0]  # slope = h/e
intercept = coefficients[1]  # intercept = phi

# Calculate Planck's constant (h) and the work function (phi)
e = 1.6e-19  # electron charge in Coulombs
h = slope * e  # Planck's constant in J·s
work_function = intercept  # Work function in Volts

# Plot the data and the best-fit line
xline = np.linspace(np.min(frequency), np.max(frequency), 100)

# Compute the corresponding y-values (voltage) for the best-fit line
yline = np.polyval(coefficients, xline)

# Create the plot
plt.figure(figsize=(8, 6))
plt.plot(frequency, voltage, 'b*', label='Data', alpha=0.6)  # Data points (blue stars)
plt.plot(xline, yline, 'r-', label='Best-fit line')  # Best-fit line (red)
plt.xlabel('Frequency (Hz)')
plt.ylabel('Voltage (V)')
plt.title('Millikan Photoelectric Effect Data')
plt.grid(True)
plt.legend()

# Show the plot
plt.show()

# Step 6: Display the calculated physical quantities
print(f"Planck's constant (h) = {h:.6e} J·s")
print(f"Work function (phi) = {work_function:.3f} V")
```
![image](https://github.com/user-attachments/assets/c1b1faf3-365f-436e-bea7-07a5a9b476c0)
## Histograms
- This code section plotted a histogram of random numbers (which of course came out to a bell curve)
- A vertical line is graphed at the mean of the data, and dotted vertical lines are graphed at one standard deviation away from this mean. This is done using plt.axvline.
```
plt.figure(figsize=(8,6))

gauss_values = np.random.normal(size=10000)
plt.hist(gauss_values)
print("average value = {:.2f}".format(np.mean(gauss_values)))
print("the STD = {:.2f}".format(np.std(gauss_values)))

#plt.hist(gauss_values, bins=20, alpha=0.7, color='green', label='Gaussian Distribution')

# Calculating the mean and standard deviation
mean = np.mean(gauss_values)
std_dev = np.std(gauss_values)

# add code to plot a solid vertical line at the average
# you can pick the color, but it should be different from the histogram
# use plt.axvline()
plt.axvline(mean, color='pink', linestyle='-', linewidth=2, label='Mean')

# add code to plot dotted vertical lines at
# you can pick the color, but it should be different from the histogram
# average + std
# average - std
plt.axvline(mean + std_dev, color='green', linestyle='--', linewidth=2, label='Mean + STD')
plt.axvline(mean - std_dev, color='purple', linestyle='--', linewidth=2, label='Mean - STD')

# Other plotting details
plt.xlabel('Value')
plt.ylabel('Frequency')
plt.title('Histogram of Gaussian Values')
plt.legend()
plt.grid(True)
plt.show()

# once your figure is set, try increasing the sample size
# what happens to the mean and std as the sample size increases?
  # The bell curve becomes narrower, making the dotted lines closer to the solid mean line.
```
![image](https://github.com/user-attachments/assets/1482f58f-5869-4e34-a570-cdfd50b2cdc4)
## Multipanel plot
- This section shows how to display multiple graphs in a grid format. 
- The plt.sublot command takes, in order, the number of rows of graphs, number of columns of graphs, and which number graph each subplot is.
```
a = theta
b = np.sin(theta)
c = np.cos(theta)
d = np.tan(theta)

plt.figure(figsize=(10,10))

plt.subplot(2,2,1) 
plt.plot(a,b, "b", markersize=4, alpha=0.5)
plt.xlabel("theta")
plt.ylabel("sin(theta)")
plt.title("Sine")
plt.grid(True)
plt.legend()

plt.subplot(2,2,2)
plt.plot(a,c, "k", markersize=4, alpha=0.5)
plt.xlabel("theta")
plt.ylabel("cos(theta)")
plt.title("Cosine")
plt.grid(True)
plt.legend()

plt.subplot(2,2,3)
plt.plot(a,d, "r", markersize=4, alpha=0.5)
plt.xlabel("theta")
plt.ylabel("tan(theta)")
plt.title("Tangent")
plt.grid(True)
plt.legend()


plt.subplot(2,2,4)
plt.plot(a,b)
plt.plot(a,c)
plt.plot(a,d)
plt.xlabel("theta")
plt.ylabel("All functions together")
plt.title("All functions together")
plt.grid(True)
plt.legend()
```
![image](https://github.com/user-attachments/assets/cb63f50b-5527-4710-982b-936161b4c2d1)
## 3D Plotting
- This is really cool, and according to the notebook, will be talked about more in future labs.
```
fig = plt.figure()

# keeping the projection = 3d
# ctreates the 3d plot
ax = plt.axes(projection = '3d')
time = np.linspace(0,10)
x = np.cos(time)
y = np.sin(time)
plt.plot(x,y,time)

plt.title("Path of holding a marker in your palm and rotating 4pi radians without dropping the marker")
```
![image](https://github.com/user-attachments/assets/abb55df9-bb1e-467d-a977-baf3f771320c)
## Plot of Choice
- This was an opportunity to explore what else plotting with matplotlib can do.
- This specific example uses plt.fill_between, which is a way to color in sections of a graph.
```
n = 256
X = np.linspace(-np.pi,np.pi,n,endpoint=True)
Y = np.sin(2*X)

plt.axes([0.025,0.025,0.95,0.95])

plt.plot (X, Y+1, color='blue', alpha=1.00)
plt.fill_between(X, 1, Y+1, color='blue', alpha=.25)

plt.plot (X, Y-1, color='blue', alpha=1.00)
plt.fill_between(X, -1, Y-1, (Y-1) > -1, color='blue', alpha=.25)
plt.fill_between(X, -1, Y-1, (Y-1) < -1, color='red',  alpha=.25)

plt.xlim(-np.pi,np.pi), plt.xticks([])
plt.ylim(-2.5,2.5), plt.yticks([])
plt.show()
```
![image](https://github.com/user-attachments/assets/efb092db-3a0b-4da1-aafd-e2ac6f0dec84)
