# How to install

### Install
* Download the files from this repo
* Set your working directory to the main directory of the downloaded files
```r
setwd(r"(C:\Users\johndoe\r\myutils)")
```
* Build the library
```r
system("R CMD build myutils")
```
* Install the library via command or Tools > Install in RStudio
```r
system("R CMD INSTALL myutils_0.1.0.tar.gz")
```

# Usage

```r
library(myutils)
myutils::fancy_color_palette()
```

# How to update library

1. Edit your code and keep NAMESPACE file in sync. If you add new functions in /R, add them in the NAMESPACE file as well. 
```shell
export(fancy_color_palette_new)
```
2. Update version in DESCRIPTION file.
```yaml
Version: 0.1.1
```

3. Build and install from parent of myutils/
```r
setwd(r"(C:\Users\johndoe\r\myutils)")
system("R CMD build myutils")
system("R CMD INSTALL myutils_0.1.1.tar.gz")
```

4. Verify installation
```r
detach("package:myutils", unload = TRUE); library(myutils)
packageVersion("myutils")
fancy_color_palette("primary")
```

5. CAVE: Make sure that R does not load an old copy. If it does, check where from

```r
find.package("myutils"); .libPaths()
```


