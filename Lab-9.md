# Goals
* Visualize and analyze global earthquake data (1984–1986)
* Identify patterns in earthquake locations and magnitudes
* Interpret seismic waveforms from the 1985 Mexico City earthquake
* Apply Fourier analysis to extract dominant ground motion frequencies
* Connect building height to resonance risk during earthquakes
* Recommend safer building practices based on seismic analysis

# Overview
* Plotted global earthquake locations and magnitude distributions
* Graphed seismic wave data: acceleration, velocity, and displacement
* Detected oscillation periods from time series plots
* Used FFT to identify dominant seismic frequencies
* Calculated building heights most at risk of resonance
* Proposed construction guidelines to reduce earthquake damage

# Part 1: Earthquakes from 1984-1986
## Visualizing the data
* Read in file
* Printed first few rows to see the column names
* Graphed latitude vs longitude of 1984-1986 earthquakes
```
plt.figure(figsize=(10,6))
plt.scatter(equakes['longitude'], equakes['latitude'], s=equakes['mag']**3, alpha=0.5)
plt.xlabel('Longitude')
plt.ylabel('Latitude')
plt.title('Earthquakes (1984–1986): Latitude vs Longitude')
plt.grid(True)
plt.show()
```
![image](https://github.com/user-attachments/assets/e74ecdab-3c93-41bd-b14b-e0282e866bdf)
## Question 1
The earthquakes are not distributed evenly across the Earth's surface. They are clustered along tectonic plate boundaries, especially the Pacific Ring of Fire, mid-Atlantic ridge, and other fault zones. This is evidence that seismic activity is linked to plate movement.
## Distribution of Magnitudes
## Question 2
Earthquakes with a magnitude of 8 are extremely rare. According to the data from 1984–1986, the vast majority of earthquakes fall below magnitude 6. To calculate the fraction:
```

# plot histogram of magnitudes
mybins = np.arange(2, 9, 0.5)
plt.figure(figsize=(8,5))
plt.hist(equakes['mag'], bins=mybins, edgecolor='black')
plt.yscale('log')
plt.xlabel('Magnitude')
plt.ylabel('Count (log scale)')
plt.title('Distribution of Earthquake Magnitudes (1984–1986)')
plt.grid(True)
plt.show()

# calculating fraction with magnitude = 8
total_eqs = len(equakes)
mag_8_eqs = sum(equakes['mag'] == 8.0)
fraction = mag_8_eqs / total_eqs
print(f"Fraction of earthquakes with magnitude = 8: {fraction:.6f}")
```
Fraction of earthquakes with magnitude = 8: 0.000102
![image](https://github.com/user-attachments/assets/66ec5cab-1931-4e42-baa5-69915f3bc70c)

# Part 2: Analyze the Seismic Waves
## Plotting time series data
* Downloaded a csv file of seismographic data from an earthquake in Mexico City
* Plotted acceleration, velocity, and displacement versus time
```
# plot the amplitude of acceleration, velocity, and displacement versus time
time = wave['time']
accel = wave['accel']
vel = wave['vel']
disp = wave['displ']

plt.figure(figsize=(12, 9))

plt.subplot(3, 1, 1)
plt.plot(time, accel)
plt.title('Acceleration vs Time')
plt.ylabel('Acceleration (cm/s²)')

plt.subplot(3, 1, 2)
plt.plot(time, vel)
plt.title('Velocity vs Time')
plt.ylabel('Velocity (cm/s)')

plt.subplot(3, 1, 3)
plt.plot(time, disp)
plt.title('Displacement vs Time')
plt.xlabel('Time (s)')
plt.ylabel('Displacement (cm)')

plt.tight_layout()
plt.show()
```
![image](https://github.com/user-attachments/assets/36588027-d299-49d6-bec3-43e1840bc28a)
## Question 3
There are clear oscillations visible in all three plots, especially prominent between approximately 40 and 80 seconds. The signal appears to peak regularly every 2.5 to 3 seconds, which indicates a dominant oscillation period in that range. These are likely the natural resonant frequencies of the ground or structures being measured during the Mexico City earthquake.
# 2.2 Determine the Frequency Spectrum of the Seismic Data
## Original frequency graph
* Plotted the Fourier spectrum of the previous graphs using python’s Fourier module
```
# your code to calculate fft here
N = len(time)
dt = time[1] - time[0]  # Time step
freq = np.fft.fftfreq(N, dt)
half = slice(0, N//2+1)

# Compute FFTs
fft_accel = np.fft.fft(accel)
fft_vel = np.fft.fft(vel)
fft_disp = np.fft.fft(disp)

# your code to plot the results here for frequencies up to the Nyquist frequency
plt.figure(figsize=(12, 9))

plt.subplot(3, 1, 1)
plt.plot(freq[half], np.abs(fft_accel[half]))
plt.title('FFT of Acceleration')
plt.ylabel('Amplitude')

plt.subplot(3, 1, 2)
plt.plot(freq[half], np.abs(fft_vel[half]))
plt.title('FFT of Velocity')
plt.ylabel('Amplitude')

plt.subplot(3, 1, 3)
plt.plot(freq[half], np.abs(fft_disp[half]))
plt.title('FFT of Displacement')
plt.xlabel('Frequency (Hz)')
plt.ylabel('Amplitude')

plt.tight_layout()
plt.show()
```
![image](https://github.com/user-attachments/assets/20758246-9819-43a9-abb6-aa2a442acde8)
## Question 4
The maximum amplitude occurs at approximately 0.48 Hz in all three plots. The range of significant amplitude spans from roughly 0.3 Hz to 0.55 Hz, where the peaks are clearly visible.
## Question 5
All three signals show dominant frequencies in the same range. The strongest peaks for each occur near 0.48 Hz, which means that they reflect the same seismic oscillations, just measured as different physical quantities.
## Question 6
The dominant frequency range for the acceleration data is approximately 0.3 Hz to 0.55 Hz. This corresponds to periods from about 3.33 seconds (1/0.3) to about 1.82 seconds (1/0.55).
## Zoomed in frequency graph - for frequency range at high amplitudes
```
# your code to plot the results here for the frequency range where the amplitudes are large
plt.figure(figsize=(12, 9))

plt.subplot(3, 1, 1)
plt.plot(freq[half], np.abs(fft_accel[half]))
plt.xlim(0, 1)  # Focus on dominant frequencies
plt.title('Zoomed FFT of Acceleration')
plt.ylabel('Amplitude')

plt.subplot(3, 1, 2)
plt.plot(freq[half], np.abs(fft_vel[half]))
plt.xlim(0, 1)
plt.title('Zoomed FFT of Velocity')
plt.ylabel('Amplitude')

plt.subplot(3, 1, 3)
plt.plot(freq[half], np.abs(fft_disp[half]))
plt.xlim(0, 1)
plt.title('Zoomed FFT of Displacement')
plt.xlabel('Frequency (Hz)')
plt.ylabel('Amplitude')

plt.tight_layout()
plt.show()
```
![image](https://github.com/user-attachments/assets/4e64d362-a1c0-4c0d-acf0-6d355dd6db90)

# Part 3: Recommending Changes in Construction Practices
## Resonant frequency vs building stories
This formula relates a building’s number of stories to its resonant frequency:

$$
f_0 = \frac{10}{N_{stories}}
$$

## Question 7
Buildings between about 18 and 33 stories tall would be most at risk. This range matches the dominant frequency of the earthquake (0.3 to 0.55 Hz) based on the rule that a building’s resonant frequency is roughly ten divided by the number of stories. These buildings are more likely to experience strong resonance and shaking during a similar event.
## Question 8
I'd recommend extra design requirements for buildings in the 18 to 33 story range, including dampers, base isolation, or structural reinforcements to reduce resonance. Building codes should also require frequency analysis during design, so structures avoid matching dominant seismic frequencies.