# Goals
* Deeper understanding of the Fourier Transform and its applications in signal analysis.
* Practice computing Discrete Fourier Transforms (DFT) manually and using built-in Python tools.
* Explore the Fast Fourier Transform (FFT) algorithm and its use in analyzing time and frequency domain signals.
* Apply Fourier analysis to real-world-like signals, including windowing, frequency filtering, and interpreting the physical meaning of frequency components.

# Overview
## Notebook A
This notebook introduces the mathematical foundations and numerical implementation of the Discrete Fourier Transform (DFT). The lab explores:
* Construction of sine waves with different frequencies and sampling intervals.
* Manual implementation of the DFT using matrix multiplication to observe frequency decomposition.
* Use of NumPy's np.fft.fft() function to analyze the frequency components of signals.
* Investigations into how changing the time domain resolution and signal duration affects the frequency domain representation.
* Windowing techniques to reduce spectral leakage when analyzing non-periodic signals.
* Visualization and interpretation of magnitude and phase spectra.
* Key Concepts:
    * DFT vs. FFT
    * Frequency resolution
    * Aliasing and sampling rate
    * Spectral leakage and the use of window functions
## Notebook B
This notebook builds on the concepts from Notebook A, focusing on computational efficiency and real-world applications using the Fast Fourier Transform (FFT). It includes:
* Comparing the efficiency and results of FFT to manual DFT computation.
* Applying FFT to signals composed of multiple sine waves with varying amplitudes and phases.
* Filtering a signal in the frequency domain by removing specific frequency components, then transforming back to the time domain.
* Performing inverse FFT (iFFT) to reconstruct the original signal.
* Demonstrating practical usage such as audio signal decomposition and low-pass filtering.
* Key Concepts:
    * Efficiency of FFT over DFT
    * Noise reduction and signal filtering in frequency space
    * Inverse FFT and signal reconstruction
    * Practical uses of FFT in data analysis and real-world signals
# Part A1 - Summing cosine functions
* Created a time array from 0 to 4 seconds.
* Defined 3 cosine functions with unique amplitudes, angular frequencies, and phase shifts.
* Plotted individual waves and their sum.
```
# use linspace to set up time array called t
t = np.linspace(0,4,100)
# set up the three cosine curves
omega = [np.pi, 2*np.pi, 4*np.pi]
A = [0.5,1,0.75]
phi = [np.pi/2, np.pi, 3*np.pi/2]

# create your graph # create your graph here
f1 = A[0]*np.cos((omega[0]*t) + phi[0])
f2 = A[1]*np.cos((omega[1]*t) + phi[1])
f3 = A[2]*np.cos((omega[2]*t) + phi[2])

plt.figure(figsize=(10,6))

plt.subplot(2,2,1)
plt.plot(t, f1)
plt.xlabel("t")
plt.ylabel("f(t)")
plt.title("Cosine curve 1")

plt.subplot(2,2,2)
plt.plot(t, f2)
plt.xlabel("t")
plt.ylabel("f(t)")
plt.title("Cosine curve 2")

plt.subplot(2,2,3)
plt.plot(t, f3)
plt.xlabel("t")
plt.ylabel("f(t)")
plt.title("Cosine curve 3")

plt.subplot(2,2,4)
plt.plot(t, f1+f2+f3)
plt.xlabel("t")
plt.ylabel("f(t)")
plt.title("Cosine curves sum")

plt.tight_layout()
```
![image](https://github.com/user-attachments/assets/848ea962-5c11-4248-83f6-4d01c113b34f)

# Part A2 - Compute the Fourier Transform of Your Summed Wave
* Used np.fft.rfft() to calculate the FFT of the sum.
* Used np.fft.rfftfreq() to get frequency bins.
* Visualized frequency domain to find significant frequency components.
```
# take the FFT of the summed wave by passing sumwave into np.fft.rfft
# save the output into the variable Y

Y = np.fft.rfft(f1+f2+f3)

# set power equal to the absolute value of Y
power = np.abs(Y) # the power

# set n equal to the length of the time array
n = len(t)

# calculate the time step between data points
dt = t[1]-t[0]

# use rfftfreq to get the array of frequencies
freq = np.fft.rfftfreq(n, d = dt)


# create a figure showing power versus frequency
# label the axes
# add a grid using plt.grid()
plt.figure(figsize=(10,6))
plt.plot(freq, power)
plt.title("Power vs Frequency")
plt.xlabel("Frequency (Hertz or 1/s)")
plt.ylabel("Power (Watt or J/s)")
plt.grid()
```
![image](https://github.com/user-attachments/assets/6fd977f8-3803-485c-aa9c-3152ba7aa0af)
* Observations
    * The frequencies at 0.5, 1.0, and 2.0 have a significant amplitude. Respectively, their amplitudes are 0.5, 1.0, and 0.75, which correspond to the amplitudes of the original cosine curves. The frequencies correspond to teh period of the original cosine curves.
* Then took inverse Fourier transform with irfft, compared to original summed cosine wave
```
# feed Y into irfft and set the result equal to Yinv
Yinv = np.fft.irfft(Y)

# create a plot that shows Yinv vs t
plt.figure(figsize=(10,6))
plt.plot(t, Yinv, label='Yinv vs t')
# overplot sumwave vs t using a dashed line
plt.plot(t, f1+f2+f3, '--', label='Sumwave vs t')
plt.title("Power vs Frequency")
plt.xlabel("Frequency (Hertz or 1/s)")
plt.ylabel("Power (Watt or J/s)")
plt.legend()
plt.grid()
```
![image](https://github.com/user-attachments/assets/0c36d283-9476-432f-821b-f07e4fa9e2d5)

# Part A3 - Analyzing the Periodicity in Sunspots
* Loaded sunspot data and plotted it vs. time.
```
# wget command here
!wget http://www-personal.umich.edu/~mejn/cp/data/sunspots.txt

# code to read in file
# save the month as month and the number of sunspots as nspots
month, nspots = np.loadtxt('sunspots.txt',unpack=True)

# make your graph here
plt.figure(figsize=(10,6))
plt.plot(month, nspots)
plt.xlabel('Months')
plt.ylabel('Sunspots')
plt.title('Sunspots vs Months')
plt.grid()
plt.xlim(0,500)
```
![image](https://github.com/user-attachments/assets/0b7654da-f6ab-438a-8019-024a94ff8fab)
* Took FFT of data to identify periodic signals.
```
x = np.fft.rfft(nspots)

# set power equal to the absolute value of Y
power = np.abs(x) # the power

# set n equal to the length of the time array
n = len(month)

# calculate the time step between data points
d_month = month[1]-month[0]

# use rfftfreq to get the array of frequencies
freq = np.fft.rfftfreq(n, d = d_month)
period = 1/freq

# create a figure showing power versus frequency
# label the axes
# add a grid using plt.grid()
plt.figure(figsize=(10,6))
plt.plot(period, power)
plt.title("Power vs Period")
plt.xlabel("Period")
plt.ylabel("Power (Watt or J/s)")
plt.grid()
```
![image](https://github.com/user-attachments/assets/8b73f609-3de2-49a6-b3e8-6aa9cd59cea4)
* Observations
    * I estimated the period to be 125 months, and from the graph it is roughly 130 months, which is closer to the accepted value of 132 months.

# Part A4 - Build a square wave from cosine functions
* Approximated a square wave using a sum of odd harmonics (Fourier series).
* Visualized how increasing terms improves accuracy.
```
T = 1# Period is 1 sec
a0 = 1 # no DC offset
w0 = 2*np.pi/T

t = np.linspace(0, 4, 1000)
sumwave = np.zeros(len(t))

# try adding 50 sine functions together
# let the frequency increase each time, and
# let the amplitude decrease as the frequency increases

for i in range(1,100,2):
  # compute a new sine function
  amp = a0/i
  freqq = i*w0
  sine = amp*np.sin(freqq*t)
  # plot the sine versus time
  plt.plot(t, sine)
  # add the new function to the sum
  sumwave += sine
# plot the sumwave vs time
plt.plot(t, sumwave, color='black', label='Sum Wave')
plt.title("Sum of 50 Sine Functions")
plt.xlabel("Time (s)")
plt.ylabel("Amplitude")
plt.xlim(0,4)
plt.grid(True)
plt.legend()
```
![image](https://github.com/user-attachments/assets/15403e3f-b22f-4682-a610-e533496305c0)

# Part A5 - Analyzing Sound of Musical Instruments
* Looked at waveforms from different instruments.
```
# wget files
!wget http://www-personal.umich.edu/~mejn/cp/data/piano.txt
!wget http://www-personal.umich.edu/~mejn/cp/data/trumpet.txt

# load files
piano = np.loadtxt('piano.txt', unpack=True)
trumpet = np.loadtxt('trumpet.txt', unpack=True)

# plot the waveforms
plt.figure(figsize=(8,6))

plt.subplot(2,1,1)
plt.plot(piano)

plt.subplot(2,1,2)
plt.plot(trumpet)
```
![image](https://github.com/user-attachments/assets/b4a7d5d8-9cd3-41ad-bc55-260c25ac3339)
* Computed FFT to identify the frequency spectrum and harmonic content.
```

# compute the Fourier transform of the piano data using rfft
# save the results as Ypiano
Ypiano = np.fft.rfft(piano)
# set Ppiano to the absolute value of Ypiano
Ppiano = abs(Ypiano)
# compute the Fourier transform of the trumpet data using rfft
# save the results as Ytrumpet
Ytrumpet = np.fft.rfft(trumpet)
# set Ptrumpet to the absolute value of Ytrumpet
Ptrumpet = abs(Ytrumpet)

# calculate the time array
timearr = np.arange(len(piano))/44100
# calculate dt
dt = timearr[1] - timearr[0]
# convert the output from rfft to a frequency spectrum
freq = np.fft.rfftfreq(len(timearr), d=dt)

plt.figure(figsize=(10,6))
# plot power vs frequency for piano
plt.subplot(1,2,1)
plt.plot(freq, Ppiano)
plt.xlabel('Frequency (Hertz or 1/s)')
plt.ylabel('Power (Watts or J/s)')
plt.title('Power vs Frequency for Piano')
# plot power vs frequency for trumpet
plt.subplot(1,2,2)
plt.plot(freq, Ptrumpet)
plt.xlabel('Frequency (Hertz or 1/s)')
plt.ylabel('Power (Watts or J/s)')
plt.title('Power vs Frequency for Trumpet')
```
![image](https://github.com/user-attachments/assets/cd16bce1-01d9-4040-a9ca-7e4b148a8a33)
* Observations
    * The piano does not have as prominent overtones as the trumpet. This can be seen on the graph because while the piano has one distinct peak at the frequency of the intended note, the trumpet has its biggest peak, surrounded by other sizeable peaks that indicate overtones of the desired note.
    * Both instruments are playing the same musical note. From the Fourier transform results, the note being played was in the 510-540 Hertz range and closest to 525 Hz, which makes the note a C5.
    * This note is in the audible range.

# Part B0 - Calculating the Frequency Array
* When we use np.fft.rfft to compute the Fourier Transform, it gives us an array showing the strength of the different sine and cosine waves that make up the original signal.
* If you already have a time array t, you can generate the matching frequency values to plot alongside the rfft output
```
n=len(t)
dt = (t[1]-t[0])*(n-1)

# create an array of frequency values that you can plot
# with the output from np.fft.rfftfreq
frequency = np.fft.rfftfreq(n, d = dt)
```

# Part B1 - Code Your Own FFT
```
from numpy import zeros
from cmath import exp,pi # complex math

# your function here
def dft(y):
  """
  PARAMETERS
  y: array giving amplitude at evenly spaced time intervals

  RETURN
  c: fourier coefficients

  """
  N = len(y) # y is the input array of amplitude at discrete time intervals
  c = np.zeros(N//2+1,complex) # set up array to store coefficients

  for n in np.arange(N//2+1): # looping over frequencies from 0 to N/2+1
    for m in np.arange(N): # loop over the y array, which effectively loops over time
      c[n] += y[m]*exp((-2j*pi*m*n)/N) # compute new term and add to coefficient
  return c
```
* We now recreate the composite cosine wave from the earlier part of the lab, and pass its amplitude values into your DFT function.
```
# rebuild sum of 3 cosine waves here
om = np.array([np.pi,2*np.pi,4*np.pi])
Twave = 2*np.pi/om
print(Twave)
amp = [0.5,1,0.75]
phi = [np.pi/2,np.pi,3*np.pi/2]
phi = np.zeros(len(om))
t = np.linspace(0,4,100)
plt.figure()
sumwave = np.zeros(len(t))
for i,o in enumerate(om):
  y = amp[i]*np.cos(om[i]*t+phi[i])
  sumwave += y
  plt.plot(t,y,label=f"cos wave {i}")
plt.plot(t,sumwave,lw='3',color='k',ls='-',label='Sum',alpha=0.5)
plt.legend()
```
![image](https://github.com/user-attachments/assets/e31bd93b-99e2-4285-a827-ba4727ab3219)
* Then, we compare the output from the function with the output from np.fft.rfft
```
# plot the absolute value of the frequency spectrum for both
# plot your results using points
n=len(t)
dt = (t[1]-t[0])*(n-1)
frequency = np.fft.rfftfreq(n, d = dt) # create an array of frequency values that you can plot with the output from np.fft.rfftfreq
Y = np.fft.rfft(sumwave)

plt.figure()

plt.plot(frequency, np.abs(dft), 'bo', markersize=4, label='dft function')
plt.plot(frequency, np.abs(Y), 'co', markersize=12, mfc='None', label='np.fft.rfft')

plt.xlabel('Frequency (Hz)')
plt.ylabel('Fourier Coefficient')
plt.title('Frequency vs dft')
plt.grid()
plt.legend()
```
![image](https://github.com/user-attachments/assets/0acd9c0c-bdf8-42c8-b646-a5a73be19d24)

# Part B2 - The Inverse Fourier Transform
* Took inverse FFT to verify reconstruction.
* Highlighted how much frequency data is enough to recover the signal.
```
# your code here
Y = np.fft.rfft(sumwave)
Yinv = np.fft.irfft(Y)

# your plot here
plt.figure(figsize=(10,6))
plt.plot(t, sumwave, label='Original')
plt.plot(t, Yinv, 'ko', label='Yinv')
plt.xlabel('Time (s)')
plt.ylabel('Amplitude')
```
![image](https://github.com/user-attachments/assets/7e7988d6-4fb6-4364-bf5f-54f30a726a46)

# Part B3 - Filter out noise from an audio signal
* Created a noisy signal.
```
# Your code here to construct input signal
omega = [np.pi, 10*np.pi, 15*np.pi]
A = [1,1/10,1/15]

f1 = A[0]*np.cos((omega[0]*t) + phi[0])
f2 = A[1]*np.cos((omega[1]*t) + phi[1])
f3 = A[2]*np.cos((omega[2]*t) + phi[2])

# plot the input signal
plt.figure()
plt.plot(t, f1+f2+f3)

plt.xlabel('Time (s)')
plt.ylabel('Amplitude')
```
![image](https://github.com/user-attachments/assets/4778541d-ba97-41da-9030-13b8d57d6c27)
* Applied FFT, removed high-frequency noise components.
```
def filter_noise(y, fmax=10):

    newY = np.fft.rfft(y)

    n = len(y)
    dt = t[1] - t[0]
    newfrequency = np.fft.rfftfreq(n, d=dt)

    newY[newfrequency > fmax] = 0

    yfiltered = np.fft.irfft(newY, n=n)

    return yfiltered, newY
```
* Reconstructed signal using inverse FFT to show effect of filtering.
```
# Compute frequency bins again
n = len(y)
dt = t[1] - t[0]
frequencies = np.fft.rfftfreq(n, d=dt)

# Compute original FFT
original_fft = np.fft.rfft(y)

# Plot: match professor’s formatting
plt.figure(figsize=(6, 5))
plt.scatter(frequencies, np.abs(original_fft), label='original', color='blue')
plt.scatter(frequencies, np.abs(newY), label='cleaned', facecolors='none', edgecolors='cyan')
plt.axvline(10, color='black', linestyle='--', label='fmax=10Hz')
plt.xlabel('Frequency')
plt.ylabel('Amplitude of Fourier Component')
plt.title('Fourier Components for Original and Cleaned Data')
plt.legend(facecolor='white', edgecolor='black')
plt.grid(True)
plt.tight_layout()
plt.show()
```
![image](https://github.com/user-attachments/assets/9fa43b8d-3af2-4f3a-b8c4-ce5628f0d35d)

# Part B4 - Read in wav file and analyze it
* Loaded .wav file, extracted audio data.
* Computed and plotted its frequency spectrum.
```
# compare all 4 audio files in one figure with 4 rows and 1 column
fig, axs = plt.subplots(4, 1, figsize=(10, 8), sharex=True)

# Violin
samplerate, signal = wavfile.read("violin-C4.wav")
N = len(signal)
T = 1 / samplerate
t_array = np.arange(0, N / samplerate, T)[:len(signal)]
axs[0].plot(t_array, signal)
axs[0].set_ylabel("Amplitude")
axs[0].set_title("Violin - C4")

# Flute
samplerate, signal = wavfile.read("flute-C4.wav")
N = len(signal)
T = 1 / samplerate
t_array = np.arange(0, N / samplerate, T)[:len(signal)]
axs[1].plot(t_array, signal)
axs[1].set_ylabel("Amplitude")
axs[1].set_title("Flute - C4")

# Piano
samplerate, signal = wavfile.read("piano-C4.wav")
N = len(signal)
T = 1 / samplerate
t_array = np.arange(0, N / samplerate, T)[:len(signal)]
axs[2].plot(t_array, signal)
axs[2].set_ylabel("Amplitude")
axs[2].set_title("Piano - C4")

# Trumpet
samplerate, signal = wavfile.read("trumpet-C4.wav")
N = len(signal)
T = 1 / samplerate
t_array = np.arange(0, N / samplerate, T)[:len(signal)]
axs[3].plot(t_array, signal)
axs[3].set_ylabel("Amplitude")
axs[3].set_title("Trumpet - C4")
axs[3].set_xlabel("Time (sec)")

plt.tight_layout()
plt.show()
```
![image](https://github.com/user-attachments/assets/882ec2a5-845b-44ee-9ed5-ebd8b52a11b7)
* Plotted the output from fft (plot power versus frequency) for all 4 instruments
```
fig, axs = plt.subplots(4, 1, figsize=(8, 10), sharex=True) # source: stack overflow

# Piano
samplerate, signal = wavfile.read("piano-C4.wav")
N = len(signal)
dt = 1 / samplerate
freqs = np.fft.rfftfreq(N, d=dt)
fft_mag = np.abs(np.fft.rfft(signal))**2
axs[0].plot(freqs, fft_mag)
axs[0].set_ylabel("Power")
axs[0].set_title("piano")

# Violin
samplerate, signal = wavfile.read("violin-C4.wav")
N = len(signal)
dt = 1 / samplerate
freqs = np.fft.rfftfreq(N, d=dt)
fft_mag = np.abs(np.fft.rfft(signal))**2
axs[1].plot(freqs, fft_mag)
axs[1].set_ylabel("Power")
axs[1].set_title("violin")

# Trumpet
samplerate, signal = wavfile.read("trumpet-C4.wav")
N = len(signal)
dt = 1 / samplerate
freqs = np.fft.rfftfreq(N, d=dt)
fft_mag = np.abs(np.fft.rfft(signal))**2
axs[2].plot(freqs, fft_mag)
axs[2].set_ylabel("Power")
axs[2].set_title("trumpet")

# Flute
samplerate, signal = wavfile.read("flute-C4.wav")
N = len(signal)
dt = 1 / samplerate
freqs = np.fft.rfftfreq(N, d=dt)
fft_mag = np.abs(np.fft.rfft(signal))**2
axs[3].plot(freqs, fft_mag)
axs[3].set_ylabel("Power")
axs[3].set_title("flute")
axs[3].set_xlabel("Frequency (Hz)")

plt.tight_layout()
plt.show()
```
![image](https://github.com/user-attachments/assets/8fd802ae-a602-4e72-968e-d9927b7f68a3)
* Adding noise to a wav file
    * Selected from provided files.  
    * Read the file and computed the real Fourier transform using `rfft`.  
    * Added noise by setting one of the Fourier coefficients to a non-zero value.  
    * Applied the inverse transform (`irfft`) to reconstruct the modified signal.  
    * Played the resulting sound file to hear the effect of the noise.
```
from IPython.display import Audio

samplerate, signal = wavfile.read("violin-C4.wav")
newY = np.fft.rfft(signal)
newY[800] = 1e7
newsignal = np.fft.irfft(newY)
Audio(data=newsignal, rate=samplerate)
```