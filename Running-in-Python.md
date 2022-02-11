If you are a Python user and want to use this R package, there are some ways to work it out. Here, I present the setup and usage steps for one method. 

## Installation package in Python 

#### Download R and this package 
Download and install [R](https://www.r-project.org/) and/or [RStudio](https://www.rstudio.com/products/rstudio/download/) (the most widely used IDE for R). And then install this package following this [installation](https://github.com/wltcwpf/RCTC) step.

#### Install the ```rpy2``` module in Python
If using pip, you can run the following command to install the module:

```pip install ryp2```

If using conda, you can run the following command to install the module:

```conda install -c r rpy2```

#### Mannually copy the ```RCTC``` module into Python (Optional)

Sometimes Python cannot automatically connect with R and copy all useful packages into the Python R-package folder, so the error "there is no package called 'xx'" will pop up in Python when importing some R packages. To solve the issue, users can manually copy the R packages into Python folder as follows:

1) Check your ```rpy2``` library location (in Python): 
```python 
from rpy2.robjects.packages import importr
base = importr('base')
print(base._libPaths())
```

2) Check your R library location (in R): 
```r
.libPaths()
```

3) Find the R package from the listed paths in step 2) and copy the whole folder into the path in step 1) as it is shown in the following figure. The left side directory is the R package folder, and the right side directory is the Python R-package folder.

![Copying R packages into Python R-package folder](https://github.com/wltcwpf/Images/blob/main/RCTC/pkg_transfer1.png)



## Use R in Python
Once the R package and ```rpy2``` module are installed, you can work with R in Python. One example is presented here to illustrate the usage. 


#### Import packages through ```rpy2```
```python
from rpy2.robjects.packages import importr
import rpy2.robjects as robjects
# import the RCTC module for R.
RCTC = importr("RCTC")
```

#### Convert R functions to be callable in Python
```python 
# convert RotD_cal_PSA function to be callable in Python and rename it as rRotD_cal_PSA
rRotD_cal_PSA = robjects.r['RotD_cal_PSA']
# load the attached example datasets h1 and h2 from the RCTC package
rh1 = robjects.r['h1']
rh2 = robjects.r['h2']
```

#### Call functions 
Users need to convert Python variables into robjects variables to run converted R functions in Python by ```robjects.r['x']``` (where ```x``` is a Python variable). 

```python 
# run rRotD_cal_PSA function
rRes = rRotD_cal_PSA(data1=rh1[4], data2=rh2[4], dt=rh1[3])
# convert R returned results into Python dictionary
Res = dict(zip(rRes.names, map(list,list(rRes))))
# print the results 
print(Res['period'])
print(Res['PSA_h1'])
print(Res['PSA_h2'])
print(Res['PSA_RotDxx'])
```


To learn more about ```rpy2```, please check out its [official documentation](https://rpy2.github.io/doc/v3.3.x/html/index.html). 



### Before: [Functions](https://github.com/wltcwpf/RCTC/wiki/Functions) 

### Home: [Home](https://github.com/wltcwpf/RCTC/wiki)

