If you are a Python user and want to use this R package, there are some ways to work it out. Here, I present the setup and usage steps for one method. 

## Install R and this package 
Download and install [R](https://www.r-project.org/) and/or [RStudio](https://www.rstudio.com/products/rstudio/download/) (the most widely used IDE for R). And then install this package. 

## Install the ```rpy2``` module in Python
If using pip, you can run the following command to install the module:

```pip install ryp2```

In using conda, you can run the following command to install the module:

```conda install -c r rpy2```

## Using R in Python
Once the R package and ```rpy2``` module are installed, you can work with R in Python. One example is presented here to illustrate the usage. 



To learn more about ```rpy2```, please check out its official [documentation](https://rpy2.github.io/doc/v3.3.x/html/index.html). 


#### Import packages through ```rpy2```
```python
from rpy2.robjects.packages import importr
# imports the RCTC module for R.
RCTC= importr("RCTC")
```

#### 





