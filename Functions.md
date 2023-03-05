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





### Before: [Home](https://github.com/wltcwpf/RCTC/wiki)

### Next: [Runing in Python](https://github.com/wltcwpf/RCTC/wiki/Running-in-Python)



