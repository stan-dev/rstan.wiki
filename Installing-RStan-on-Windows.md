This page contains instructions for installing RStan for **Windows users only**. 
Mac and Linux users should consult the separate instructions at [Installing RStan on Mac or Linux](https://github.com/stan-dev/rstan/wiki/Installing-RStan-on-Mac-or-Linux).
If you are using Windows >= 10 but trying to install RStan inside Windows Subsystem for Linux (WSL), then you should instead use the aforementioned link / instructions for Linux.
---------

Jump to:
* [Prerequisite: R](Installing-RStan-on-Windows#r)
* [Prerequisite: Toolchain](Installing-RStan-on-Windows#toolchain)
* [Prerequisite: Configuration](Installing-RStan-on-Windows#configuration)
* [RStan Installation](Installing-RStan-on-Windows#installing-rstan)


# Prerequisites 

## R

R version 3.4.0 or later is required, which is available from

* http://www.r-project.org/ 

Follow the download link, then choose a mirror (we recommend https://cloud.r-project.org/ because it redirects to the closest reliable mirror), then click on the link for Windows. On the next page select the link to the "base" package.


#### RStudio

Although it is not required, for most users we strongly recommend installing [RStudio](https://www.rstudio.com/products/rstudio/download/preview/) version >= 1.2, which great support for Stan.

## Toolchain

Rtools provides a toolchain for Windows that works well with R. It mainly includes GNU make, GNU gcc, and other utilities commonly used on UNIX-ish platforms.

#### Download Rtools

Download Rtools35.exe from http://cran.r-project.org/bin/windows/Rtools/. If you have a previous version of Rtools installed, you should uninstall it first. If you have more than one version of R, it is possible to have more than one version of Rtools, but you may have to adjust some environmental variables to compile a Stan program.

#### Rtools Installer Steps

1. Choose a language. 

We recommend English because that is what the screenshots below are in
[[/screenshots/01-Language.png|Language]]

2. Scroll through this information, 

particularly if you are planning to install Rtools to a different directory 
[[/screenshots/02-Information.png|Information]]

3. Choose a directory. 

We recommend accepting the default C:\Rtools (note capitalization)
[[/screenshots/03-Directory.png|Directory]]

If you do not accept the default C:\Rtools , then you must subsequently execute in R
```R
cat('Sys.setenv(BINPREF = "C:/path/to/your/Rtools/mingw_$(WIN)/bin/")',
    file = file.path(Sys.getenv("HOME"), ".Rprofile"), 
    sep = "\n", append = TRUE)
```
where `C:\path\to\your\Rtools` is whatever you selected in this step, as mentioned in Step 2 toward the end.

4. Select option. We recommend accepting the default 

"Tools for building R packages from source"
[[/screenshots/04-Options.png|Options]]

5. Add rtools to system PATH. Initially this box will be _unchecked_ 
[[/screenshots/05-Tasks.png|Tasks]] 

and you must __checkmark__ it

[[/screenshots/06-Checkmark.png|Checkmark]]

6. Edit your PATH by deleting anything that refers to a directory with 

mingw_32 or mingw_64 in it
[[/screenshots/07-Path.png|Path]]

Other programs may have added additional lines to your PATH that are unrelated to Rtools, which are fine as long as the directory containing Rtools is on the first line.

7. Verify your selections and click Install. 

You will have to wait a few minutes for it to finish.
[[/screenshots/08-Install.png|Install]]
 
#### Verify that Rtools can be used in R

* Close your current R session.

* Open a new R session.

* Install the __pkgbuild__ R package if you do not already have it via
```R
install.packages("pkgbuild")
```

* Check that __pkgbuild__ believes your Rtools installation is correct
```R
pkgbuild::has_build_tools(debug = TRUE)
```
If this returns FALSE, then go back to the previous section and install Rtools correctly.

* Verify that your toolchain works by executing the code below in R:
```R
fx <- inline::cxxfunction( signature(x = "integer", y = "numeric" ) , '
	return ScalarReal( INTEGER(x)[0] * REAL(y)[0] ) ;
' )
fx( 2L, 5 ) # should be 10
```
If this returns anything other than 10, then go back to the previous section and install Rtools correctly.

## Configuration

The code below should work to create or edit a personal Makevars [file](https://cran.r-project.org/doc/manuals/r-release/R-admin.html#Customizing-package-compilation) programmatically from R:
```R
dotR <- file.path(Sys.getenv("HOME"), ".R")
if (!file.exists(dotR)) 
  dir.create(dotR)
M <- file.path(dotR, "Makevars.win")
if (!file.exists(M)) 
  file.create(M)
cat("\nCXX14FLAGS=-O3 -Wno-unused-variable -Wno-unused-function",
    "CXX14 = $(BINPREF)g++ -m$(WIN) -std=c++1y",
    "CXX11FLAGS=-O3 -Wno-unused-variable -Wno-unused-function",
    file = M, sep = "\n", append = TRUE)
```
Be advised that setting the optimization level to 3 (CXX1*FLAGS=-O3) may prevent some other R packages from installing from source if they are only tested with the default optimization level of 2.

# Installing RStan

You're finally ready to install RStan! 

You can install RStan by following these steps in order:

* Open R (either the R GUI, in the terminal using command R, or by opening the recommended RStudio application).

* Uninstall any existing RStan by executing
```R
remove.packages("rstan")
if (file.exists(".RData")) file.remove(".RData")
```
* Restart R
* Install the latest version of RStan and the packages it depends on and suggests from CRAN _exactly_ like this:
```R
install.packages("rstan", repos = "https://cloud.r-project.org/", dependencies = TRUE)
```
Make sure not to omit `dependencies = TRUE`. Otherwise, compiling Stan programs will not work. 

* If all else fails you can try to install the **rstan** package from source via
```R
# note: replace the '4' with the number of cores you want to devote to the build
Sys.setenv(MAKEFLAGS = "-j4") 
install.packages("rstan", type = "source")
```

* Proceed to [How to Use RStan](RStan-Getting-Started#how-to-use-rstan)