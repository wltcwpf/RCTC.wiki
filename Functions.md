This section talks about a few useful utility functions. 

## PSA related functions

#### ```PS_cal_cpp()```
This function calculates actual spectral acceleration, PSA, and spectral displacement for a given acceleration time series at the specified oscillator period and damping ratio. (Use ```?PS_cal_cpp``` command in R to check out the detailed function help page). 

#### ```RotD_cal_PSA()```
This function calculates the rotated combination of the two input horizontal acceleration time series data for PSA. Users can specify an array of oscillator periods of interest, a damping ratio, and the percentile of the rotated combinations (e.g., 50 for RotD50). This function also calls internal functions ```Interpft()``` (which implements Sinc Interpolation algorithm) and ```subset_select()``` for interpolation and sub-selection, respectively. Users do not need to make any changes to these input arguments because the defaults are our recommended. Please check out our [PEER report](https://peer.berkeley.edu/sites/default/files/2017_09_stewart_9.10.18.pdf) for more discussions on these for your interest. (Use ```?RotD_cal_PSA``` command in R to check out the detailed function help page). 
Example code to run the function: 
```r
library(RCTC)
# note h1 and h2 are saved examples of two-horizontal time series data, use ```?h1``` to check more info.
RotD_cal_PSA(data1=h1$data, data2=h2$data, dt=h1$dt) 
```

#### ```IMplot()```
This is an assembled function that calculates a suite of PSA-related results, saves the results in CSV files, and generates a few plots. Please check out our [PEER report](https://peer.berkeley.edu/sites/default/files/2017_09_stewart_9.10.18.pdf) for more information. (Use ```?IMplot``` command in R to check out the detailed function help page). 



## AI and SigDurs related functions

#### ```AI_cal()```
This function returns the calculated AI values. (Use ```?AI_cal``` command in R to check out the detailed function help page). 

#### ```AI_times()```
This function computes time for SigDurs based on AI results. Users can specify an array of normalized AI values (e.g., 0.05, 0.95, etc.). The default is an array of values from 0.05 to 0.95 with a 0.05 increment. (Use ```?AI_times``` command in R to check out the detailed function help page). 

#### ```RotD_cal_SigDur()```
This function calculates the significant duration of the rotated combination of the two input horizontal acceleration time series data in the same manner as RotD for PSA. The paired start and end of normalized AI values for the interest SigDur can be specified. The percentile of the rotated combinations (e.g., 50 for RotD50) can also be specified. (Use ```?RotD_cal_SigDur``` command in R to check out the detailed function help page). 


## CAV related functions

#### ```CAV_cal()```
This function returns the calculated CAV values. (giUse ```?CAV_cal``` command in R to check out the detailed function help page). 

#### ```CAVsd_cal()```
This function computes the standardized CAV that is standardized by a user-specified threshold. The standardization is conducted by excluding the 1-second time intervals whose PGA (Peak Ground Acceleration) is less than the specified threshold from the cumulative calculation. (Use ```?CAVsd_cal``` command in R to check out the detailed function help page). 


## FAS related functions

#### ```FAS_cal()```
This function conducts Fast Fourier Transform (FFT) and returns the calculated Fourier transformed coefficients, Fourier Amplitude Spectra (FAS), the associated frequency, and smoothed FAS if the argument ```smooth_flag = TRUE``` is set. This function utilizes Konno and Ohmachi (1998) smoothing method. Users can specify a different value from the default ```smooth_bandwidth = 20``` to different smoothing intensity. The argument ```unitarty_normalization``` is used to determine whether a 1/sqrt(N) normalization factor is applied in FFT. (Use ```?FAS_cal``` command in R to check out the detailed function help page). 

#### ```EAS_cal()```
This function computes effective FAS of two horizontal acceleration time series. The normalization and smoothing operations are also applicable in the same manner as ```FAS_cal()``` function. (Use ```?EAS_cal``` command in R to check out the detailed function help page). 

#### ```KO_smooth()```
This function implements Konno and Ohmachi (1998) smoothing method to smooth FAS for a given smoothing bandwidth. (Use ```?KO_smooth``` command in R to check out the detailed function help page). 


### Before: [Home](https://github.com/wltcwpf/RCTC/wiki)

### Next: [Runing in Python](https://github.com/wltcwpf/RCTC/wiki/Running-in-Python)



