If you are a Python user and want to use this R package, there are some ways to work it out. Here, I present the setup and usage steps for one method. 

### Install R and this package 
Download and install [R](https://www.r-project.org/) and/or [RStudio](https://www.rstudio.com/products/rstudio/download/) (the most widely used IDE for R). And then install this package. 

### Install the ```rpy2``` module in Python
If using pip, you can run the following command to install the module:
```pip install ryp2```
In using conda, you can run the following command to install the module:
```conda install -c r rpy2```

### Using R in Python
Once the R package and ```rpy2``` module are installed, you can work with R in Python. One example is presented here to illustrate the usage. 

#### Import packages through ```rpy2```
```python
from rpy2.robjects.packages import importr
# imports the base module for R.
base = importr("base")
 
# imports the utils package for R.
utils = importr("utils")
```





