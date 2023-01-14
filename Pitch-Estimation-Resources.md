# Introduction
Pitch is the fundamental frequency which is the lowest possible frequency
of a periodic waveform. An algorithm like Pitch Detection Algorithm (PDA)
are used to estimate the pitch or fundamental frequency of a signal, usually
for a digital recording of speech. The fundamental frequency of speech is
in a range of 40 Hz to 600 Hz for low-pitched voices to high-pitched voices
respectively.
Pitch estimation can be done in the time domain, the frequency domain,
or both. In our project, we are calculating pitch in the time domain using
the autocorrelation method which is a commonly used and easy method for pitch
detection.

The first step is to divide the given speech signal into 10-20ms blocks of speech frames. Then calculate the energy of each obtained frame to distinguish whether they are voiced or unvoiced. Pitches are estimated from autocorrelation sequences of only the voiced frame. The pitch period can be computed by finding the time lag corresponding to the second-largest peak from the central peak of the autocorrelation sequence. The peaks can be found by a simple peak-picking algorithm.

Documentation for some useful python libraries that are used in the project:
1. [Pandas](https://pandas.pydata.org/docs/reference/frame.html)
2. [Numpy](https://numpy.org/doc/stable/user/whatisnumpy.html)
3. [scipy.signal.find_peaks](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.find_peaks.html)
4. [scipy.signal.correlate](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.correlate.html)

## Algorithm
1. Frames from speech signal are generated, the total number of generated frames is given by the formula:

            Total Frames = Length(speech) // Length(winSize), where speech and winSize are discrete signals.

2. The energy of each frame is calculated by signal energy discrete time.

![Energy of Discrete Signal](https://github.com/Lakshay-Bansal/Pitch-Estimation/blob/main/wiki_Images/energy.JPG)

3. The energy of frames is normalized with the maximum frame energy among all frames. And if the normalized frame energy is above the threshold value then it is classified as the voiced otherwise as an unvoiced frame.

4. Then the autocorrelation function for the voiced frame is calculated and the time period of the autocorrelation function is used to calculate the pitch of the frame.

### Autocorrelation Function
Autocorrelation is calculated using below formula:
 
![Autocorrelation](https://github.com/Lakshay-Bansal/Pitch-Estimation/blob/main/wiki_Images/ACF.JPG)

The properties of the Autocorrelation function are:
1. It is an even function; i.e., ɸ(k) = ɸ (-k). 
2. It attains its maximum value at k = 0; i.e., |ɸ(k)| < ɸ(0) for all k. 
3. The quantity ɸ(0) is equal to the energy for deterministic signals or the average power for random or periodic signals.

## Application
Pitch Estimation has several applications from voice recognition to the Detection of background noise in the industry. Spoken word consist of alphabets
and alphabets have their unique pitch. That's why pitch estimation is the basic block used in voice recognition like in Alexa, Siri, etc. The appliance or devices can be driven just by the voice command from the user. The words spoken by the user can be stored in a text file or real-time text can be generated. Pitch estimations are a basic to start the complicated process of speech recognition. Which determines the spoken word using the frequency of different alphabets with the pitch estimated in the frame.


## Reference from other Projects:
1. [Pitch Estimation in Praat](https://medium.com/@neurodatalab/pitch-tracking-or-how-to-estimate-the-fundamental-frequency-in-speech-on-the-examples-of-praat-fe0ca50f61fd)
2. [Pitch Estimation MATLAB](https://vlab.amrita.edu/index.php?sub=59&brch=164&sim=1012&cnt=1)