# Appendix C – The Fourier Transform
### Sources
* Text: Computational Physics (Giordano)
* New markdown techniques: markdownguide.org

---

## Section C.1 – Theoretical Background

### Purpose
The Fourier Transform allows a signal \y(t)\ to be decomposed into its frequency components. This is especially useful in physics and signal processing, where analyzing the behavior of a signal in the frequency domain is often more insightful than viewing it in the time domain.

### Simple Representation

A time-domain signal can be approximated by a sum of sinusoids:

$$
y(t) = \sum_j A_j \sin(2\pi f_j t + \phi_j) \tag{C.1}
$$

Where:
- A_j: amplitude of the jth frequency component  
- f_j: frequency of the jth component  
- \ \phi_j \: phase offset of the jth component

### Continuous Fourier Transform

To capture all possible frequencies, we generalize the representation using integrals over all \f\:

**Forward Fourier Transform**:

$$
Y(f) = \int_{-\infty}^{\infty} y(t)e^{-2\pi i f t} dt \tag{C.2}
$$

**Inverse Fourier Transform**:

$$
y(t) = \int_{-\infty}^{\infty} Y(f)e^{2\pi i f t} df \tag{C.3}
$$

Where:
- Y(f) is the frequency-domain representation of the signal  
- y(t) is the time-domain signal  
- f: frequency (Hz)  
- i: imaginary unit

### Figure C.1  
![image](https://github.com/user-attachments/assets/432048c1-3cc1-45ee-9529-a2a3157fd57b)  
- Left: Hypothetical time-domain signal  
- Right: Superposition of sine wave components that recreate the signal

---

## Section C.2 – Discrete Fourier Transform (DFT)

### Discretizing the Signal

In practice, signals are sampled at discrete intervals:

$$
t_n = n \Delta t, \quad y_n = y(t_n), \quad n = 0, 1, \ldots, N-1
$$

Where:
- \Delta t\: time step between samples  
- \N\: number of total samples

### Discrete Fourier Transform

**Forward DFT**:

$$
Y_k = \sum_{n=0}^{N-1} y_n e^{-2\pi i k n / N} \tag{C.6}
$$

**Inverse DFT**:

$$
y_n = \frac{1}{N} \sum_{k=0}^{N-1} Y_k e^{2\pi i k n / N} \tag{C.7}
$$

Where:
- Y_k: Fourier coefficient for frequency index k  
- y_n: time-domain sample at n

---

## Section C.3 – Fast Fourier Transform (FFT)

### Purpose
Calculating the DFT directly takes O(N^2) operations. The Fast Fourier Transform (FFT) is an algorithm that reduces this to O(Nlog(N)), enabling fast analysis for large datasets.

### Requirements
- Most FFT algorithms assume N = 2^m for some integer m  
- Uses divide-and-conquer and symmetry properties of exponentials

### FFT Algorithm Steps (Example C.1)
1. Read in data
2. Check that N is a power of 2  
3. Rearrange input in bit-reversed order  
4. Recursively combine results using butterfly operations  
5. Normalize if needed

### Figure C.2  
![image](https://github.com/user-attachments/assets/f238e3eb-02be-48a5-a489-6c25b3c5d044)
Illustrates signal and how it is decomposed and reconstructed using the FFT

---

## Section C.4 – Sampling Interval and Number of Data Points

### Sampling Effects

The duration and resolution of the FFT are affected by:
- Number of samples: \( N \)  
- Time interval between samples: \( \Delta t \)

These determine:
- Total signal duration:  
  
$$
T = N \Delta t
$$

- Frequency resolution:  
  
$$
\Delta f = \frac{1}{T}
$$

- Nyquist frequency:  
  
$$
f_{\text{Nyquist}} = \frac{1}{2\Delta t}
$$

### Figure C.3  
![image](https://github.com/user-attachments/assets/e421f4e6-6482-47e6-bc63-074932b79479) 
Shows effects of sampling interval and number of samples on the accuracy of FFT output

---

## Section C.5 – Examples: Aliasing

### Concept

Aliasing occurs when the sampling frequency is too low to capture the highest frequency in the signal. Frequencies above the Nyquist limit are folded into lower frequencies and misrepresented in the FFT.

To avoid aliasing:

$$
f_{\text{sample}} > 2 f_{\text{max}} \Rightarrow \Delta t < \frac{1}{2 f_{\text{max}}}
$$

### Figure C.4 and C.5  
![image](https://github.com/user-attachments/assets/9d622305-dabc-40ed-8e89-6be8e6701380)
![image](https://github.com/user-attachments/assets/4c37c69b-28ac-41ac-983c-fd4e564c9883)
Demonstrate aliasing effect with different sampling rates and distorted FFT results caused by undersampling

---

## Section C.6 – Power Spectrum

### Purpose

The power spectrum shows how the power (energy per unit time) of a signal is distributed over different frequency components.

Given the Fourier Transform \( Y(f) \), the power spectrum is:

$$
P(f) = \frac{1}{T} |Y(f)|^2 \tag{C.13}
$$

### Parseval's Theorem

Connects total energy in time and frequency domains:

$$
\int_{-\infty}^{\infty} |y(t)|^2 dt = \int_{-\infty}^{\infty} |Y(f)|^2 df \tag{C.15}
$$

### Figure C.6  
![image](https://github.com/user-attachments/assets/c2161e22-66e1-4f00-9047-f96c145ee280)
Power spectrum plot with peaks at dominant signal frequencies

---

## Summary of Key Equations

**Continuous Fourier Transform**:

$$
Y(f) = \int_{-\infty}^{\infty} y(t)e^{-2\pi ift} dt
$$

$$
y(t) = \int_{-\infty}^{\infty} Y(f)e^{2\pi ift} df
$$

**Discrete Fourier Transform**:

$$
Y_k = \sum_{n=0}^{N-1} y_n e^{-2\pi i k n / N}
$$

$$
y_n = \frac{1}{N} \sum_{k=0}^{N-1} Y_k e^{2\pi i k n / N}
$$

**Nyquist Frequency**:

$$
f_{\text{Nyquist}} = \frac{1}{2 \Delta t}
$$

**Power Spectrum**:

$$
P(f) = \frac{1}{T} |Y(f)|^2
$$

**Parseval’s Theorem**:

$$
\int |y(t)|^2 dt = \int |Y(f)|^2 df
$$

---

## Questions

1. Why does the FFT assume periodic extension of the signal? What implications does this have for edge behavior?   
2. In what cases would the FFT be inappropriate or misleading?  
3. How are FFTs adapted for non-uniformly sampled data?  

---