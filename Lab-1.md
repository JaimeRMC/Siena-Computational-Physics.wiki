# Goals
This lab seeks to review python basics. Its sections address different aspects of python coding through editing existing code, guided code writing, and independent code writing. 

# Overview
## Python Syntax
- This included fixing errors and changing coding outcomes. 
- It is important because writing code inevitably comes with error-fixing. 
## Markdown
- This section was a practice of how to make text appear in different forms (bold, italics, underline, etc.) in markdown format.
- It is important because sections of markdown can help separate large sections of code, and contextualize the transition between sections.
## Formatted Printing
- This section was about how to print the same result in different formats. 
- A notable example of this is learning how to report a certain number of decimal points, which is important for showing the correct amount of significant figures:
```python
# we can limit the number of decimal places that it prints
print(f"my ratio = {myratio:.2f}")
```
## Loops
- This section introduced while loops and for loops, for use in repeating coding actions for large data sets.
```
# Use a while loop to add up the multiples of 3 (starting at 0), while the total is less than 100.
python
current = 0
total = 0

while total < 100:
    if total + current < 100:
        total += current
    else:
        break
    current += 3

print(total) 
```
## Conditionals
- This section practices if statements in python, for use in testing the truth of statements, the equality of different quantities, and the compatibility of data sets with one another.
```python
# Are these two strings equal? If not write some code to figure out what is different.
x = "00000000000000000000000000000000000000000000000000"
y = "00000000000000000000000000000000000000000000O00000"

if x == y:
  print("They are equal")
else: print("They are NOT equal")
```
## Functions
- Like loops, functions are used to handle large data sets, the elements of which require the completion of a specific task.
```python
# Your code here
def feet2miles(feet=100):
    return feet / 5280

# This part is for testing the above.

m = feet2miles(5280)
print(m) # Should be 1

m = feet2miles(1)
print(m)

m = feet2miles(1000)
print(m)
```

## Basic Plotting
- This section practices plotting data, which is a useful visual representation of the relationships between data sets.
```python
# Functions
def height(t):
    return 50 + 15 * t - 4.9 * t**2
def velocity(t):
    return 15 - 9.8 * t
def acceleration(t):
    return -9.8

time = np.linspace(0, 3.68, 100)

heights = height(time)
velocities = velocity(time)
accelerations = np.full_like(time, -9.8)  # SEE LINK REFERENCE AT TOP

# Height
plt.figure()
plt.plot(time, heights)
plt.title('Height vs Time')
plt.xlabel('Time (s)')
plt.ylabel('Height (m)')
plt.grid()

# Velocity
plt.figure()
plt.plot(time, velocities)
plt.title('Velocity vs Time')
plt.xlabel('Time (s)')
plt.ylabel('Velocity (m/s)')
plt.grid()

# Acceleration
plt.figure()
plt.plot(time, accelerations)
plt.title('Acceleration vs Time')
plt.xlabel('Time (s)')
plt.ylabel('Acceleration (m/s²)')
plt.grid()

plt.show()
```
![image](https://github.com/user-attachments/assets/1f4b2621-7b4d-4c5c-89c1-4480b7c91ed3)
![image](https://github.com/user-attachments/assets/887b1682-69c4-4990-a00e-663a31fe45d4)
![image](https://github.com/user-attachments/assets/7e875eb7-e3af-4c19-bf6c-1cb3467fa957)