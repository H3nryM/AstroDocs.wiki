<h2 align="center">Objective: To provide a brief tutorial on how to do basic Digital Signal Processing</h>

Do note that this various parts of this is covered in various Sophomore-Senior ECE classes

### Contents
- [Prerequisites](#prerequisites)
- [Filtering](#Filtering)
  - [Goals of Filtering](#Goals-of-Filtering)
  - [Types of Filters](#Types-of-Filters)
  - [Digital Signal Processing](#Digital-Signal-Processing)
- [How to](#How-to)

# Prerequisites
The basics of Filtering are covered below, but having taken Signals and Systems is essential to understanding much of this.
DOWNLOAD MATLAB SIGNAL PROCESSING TOOLBOX!!!

# Filtering
## Goals of Filtering
Every signal is composed of various components with different frequencies and amplitudes. The goal of filtering is to suppress the components with unwanted frequencies, usually noise and allow the relevant signal to get through. 

## Types of Filters
Filters are first defined by what frequencies they attenuate. Ones that suppress high frequencies relative to the passband are high pass, ones that do the same for low frequencies are low pass. Filters that suppress frequencies that are both above and below a frequency range are bandpass, whereas those that suppress frequencies between two points are band reject. 

Then there is the mathematics of the filters (what polynomial they use). The main impact this has is the shape of the bode plot and where ripples are. They are summarized below in order of how quickly they transition from passband to stopband. 

Filter Type | Passband Ripple | Stopband Ripple | Attenuation Speed Rank| Notes
-- | -- | -- | -- | --
Bessel | No | No | 5 | Linear phase delay in transition band
Butterworth | No | No | 4 | --
Chebyshev Type 1 | Yes | No | 2 | --
Chebyshev Type 2 | No | Yes | 2 | --
Elliptic | Yes | Yes | 1 | --

Do note that for 90% of applications, Butterworth and Chebyshev have sufficient attenuation speeds. 

## Digital Signal Processing
Digital Signal Processing's goal is to filter using a computer instead of analog components (resistors, capacitors, inductors). Instead of the number of components that are used being a limiting factor, the issue is generally precision (in terms of bits) and memory usage. 
For digital filters there are two subtypes of filters: Finite Impulse Response (FIR) and Infinite Impulse Response (IIR). 
Category | IIR | FIR
-- | -- | -- 
Memory Efficiency | Better | Worse
Computational Efficiency | Better | Worse
Phase in Passband | Varies | Linear
Distortion | More distortion | Less distortion
Stability | Could be an issue | Always stable



# How to
