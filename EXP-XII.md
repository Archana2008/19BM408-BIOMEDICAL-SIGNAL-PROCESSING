# ECG Signal Analysis and QRS Detection using MATLAB
# AIM:

To analyze an ECG signal and detect QRS complexes using MATLAB.

# THEORY:

Electrocardiography (ECG) is a diagnostic technique used to measure the electrical activity of the heart. The ECG signal is generated due to the depolarization and repolarization of cardiac muscle cells during each heartbeat.
A typical ECG waveform consists of several components:

•	P wave – atrial depolarization

•	QRS complex – ventricular depolarization

•	T wave – ventricular repolarization

Among these components, the QRS complex has the highest amplitude and is the most significant feature used for detecting heart rate and cardiac abnormalities.
ECG signals are often affected by noise such as:

•	baseline wander

•	muscle noise

•	power-line interference (50 Hz)

Signal processing techniques are used to filter noise and extract useful features from ECG signals. One important technique is QRS detection, which identifies the location of ventricular depolarization peaks.
MATLAB provides functions such as findpeaks() that help detect QRS complexes automatically. Detecting QRS peaks allows biomedical engineers and doctors to calculate heart rate and identify arrhythmias.

# ALGORITHM :
1.	Load ECG signal data.
2.	Define the sampling frequency.
3.	Plot the ECG signal waveform.
4.	Apply a threshold-based method to detect QRS peaks.
5.	Mark the detected peaks on the ECG signal.
6.	Display the result.

# MATLAB CODE :
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/6c0b5ca9-992a-4fdb-8b9d-810a16921cee" />
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/2f5e2fb4-dddb-43fa-baa4-7996cba02fb4" />

# OUTPUT GRAPH :
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/0d40d497-ec67-40aa-b844-fd6dbf95b438" />

# RESULT :
The ECG signal was analyzed and QRS complexes were successfully detected using MATLAB.

