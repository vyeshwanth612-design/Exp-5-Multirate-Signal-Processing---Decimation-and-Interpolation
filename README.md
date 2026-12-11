# Multirate Signal Processing- Decimation and Interpolation

# AIM: 
          
  To perform decimation and interpolation operations on a disctrete time signal and study the spectrum using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for Decimation
```scilab

clc;
clear;
close;

n = 0:19;
x = sin(2*%pi*0.1*n);

M = 2;
y = x(1:M:$);

N = length(y);
X = abs(fft(y))/N;
f = (0:N-1)/N;

subplot(2,1,1);
plot2d3(0:N-1,y);
xlabel("Samples");
ylabel("Amplitude");
title("Decimated Signal");

subplot(2,1,2);
plot(f,X);
xlabel("Normalized Frequency");
ylabel("Magnitude");
title("Spectrum of Decimated Signal");
xgrid();
```



# PROGRAM for Interpolation
```scilab

clc;
clear;
close;

n = 0:9;
x = sin(2*%pi*0.1*n);

L = 2;
N = length(x);

y = zeros(1,2*N-1);

y(1:2:2*N-1) = x;
y(2:2:2*N-2) = (x(1:N-1)+x(2:N))/2;

M = length(y);
Y = abs(fft(y))/M;
f = (0:M-1)/M;

subplot(2,1,1);
plot2d3(0:M-1,y);
xlabel("Samples");
ylabel("Amplitude");
title("Interpolated Signal");

subplot(2,1,2);
plot(f,Y);
xlabel("Normalized Frequency");
ylabel("Magnitude");
title("Spectrum of Interpolated Signal");
xgrid();
```




# OUTPUT and spectrum for Decimation

<img width="752" height="623" alt="image" src="https://github.com/user-attachments/assets/338cef65-6f65-49ed-8cab-285666c6ccd7" />



# OUTPUT and spectrum for Interpolation

<img width="753" height="618" alt="image" src="https://github.com/user-attachments/assets/8962e199-d4fb-4a51-82c8-fd3b4cd53cb0" />


# RESULT

Thus, decimation and interpolation operations were successfully performed on a discrete-time signal using SCILAB, and their corresponding frequency spectra were obtained.
