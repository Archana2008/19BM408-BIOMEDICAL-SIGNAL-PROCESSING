# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/6e884110-e423-4610-9968-a85f4566525d" />
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/cc5d17ac-df36-452e-8e6a-220b0a8c09f1" />
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/216e6841-33be-43a4-95be-51bf121ea18d" />

# OUTPUT GRAPH :
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/7afefb97-a9bf-4351-8610-3ea2ecfb072d" />

# RESULT :
The FIR filter was designed using Hanning window.
