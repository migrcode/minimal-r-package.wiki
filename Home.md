# How to install

### Install
* Download the files from this repo
* Set your working directory to the main directory of the downloaded files
```r
setwd(r"(C:\Users\johndoe\r\\myutils)")
```
* Build the library
```r
system("R CMD build myutils")
```
* Install the library via command or Tools > Install in RStudio
```r
system("R CMD INSTALL myutils_0.1.0.tar.gz")
```
