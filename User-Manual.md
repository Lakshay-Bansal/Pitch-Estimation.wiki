In this I will walk you through the input asked by the program when main.py file is run.

## Output Console 

### Step 1:
![Address](https://github.com/Lakshay-Bansal/Pitch-Estimation/blob/main/wiki_Images/S1.JPG)

* First you have to provide the address where the sound file is present, which you want to used for pitch estimation.
If the file is read successfully then it will print the sampling frequency of the read sound file.

* If user is not satisfied with the default value of winsize and hoplength. Then it will ask user to provide the winsize and hoplength both in millisecond. 

### Step 2:

![Frame Energy](https://github.com/Lakshay-Bansal/Pitch-Estimation/blob/main/wiki_Images/S2.JPG)

* It notify that the default window for sampling is rectangular. If user want to use hamming window then enter h or H.

* Then it ask for the threshold value that will be used to label frames being voiced or unvoiced.

* And also ask the user to provide a frame number whose plot he/she want to see. Plot have frame, its autocorrelation with marked peaks. Plot will be drawn if the corresponding frame number is voiced.

### Step 3:

![Output](https://github.com/Lakshay-Bansal/Pitch-Estimation/blob/main/wiki_Images/S4.JPG)

* It will ask for the address where you want store the generate pitch output file.

* Then it ask for the format in which you want to save the file whether in .csv or in .txt file.

## Result Obtained from Program:

### Spectrum of Sound Waves:
![Spectrum](https://github.com/Lakshay-Bansal/Pitch-Estimation/blob/main/wiki_Images/Spec1.png)
![Spect2](https://github.com/Lakshay-Bansal/Pitch-Estimation/blob/main/wiki_Images/Spectrum.png)

### Normalized Energy plot of frames Speech:
![Frame Energy](https://github.com/Lakshay-Bansal/Pitch-Estimation/blob/main/wiki_Images/FE2.png)
![Frame Energy 2](https://github.com/Lakshay-Bansal/Pitch-Estimation/blob/main/wiki_Images/FE.png)

### Autocorrelation plot for voiced frame
![ACF](https://github.com/Lakshay-Bansal/Pitch-Estimation/blob/main/wiki_Images/ACF2.png)