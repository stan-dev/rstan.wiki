This page contains instructions for installing RStan for **Mac and Linux users only**. 
Windows users should consult the separate instructions at [Installing RStan on Windows](https://github.com/stan-dev/rstan/wiki/Installing-RStan-on-Windows). 

---------

Jump to:
* [Prerequisite: R](Installing-RStan-on-Mac-or-Linux#r)
* [Prerequisite: Toolchain](Installing-RStan-on-Mac-or-Linux#toolchain)
* [Prerequisite: Configuration](Installing-RStan-on-Mac-or-Linux#configuration)
* [RStan Installation](Installing-RStan-on-Mac-or-Linux#installing-rstan)


# Prerequisites 

## R

R version 3.0.2 or later is required, although RStan is known to not work in some respects for versions of R less than 3.2.0 (e.g., plots based on ggplot2 will fail). The minimal requirement of R version 3.0.2 or later is intended to allow RStan to mostly work on remote servers that may not be able to upgrade to a more recent version of R. RStan is barely tested on anything but the latest stable version of R and the develop version of R. If you have administrative rights to the computer you are using --- including especially anyone who may be participating in a conference workshop involving RStan --- you should absolutely be using the latest stable version of R, which is available from

* http://www.r-project.org/ 

Follow the download link, then choose a mirror (we recommend https://cloud.r-project.org/ 
because it redirects to the closest reliable mirror), then click on the link for your platform. 
The Linux and Mac versions should install and work with the default configurations.  

#### RStudio

Although it is not required, for most users we strongly recommend installing [RStudio](https://www.rstudio.com/products/rstudio/#Desktop) which has basic support for .stan file 
types and syntax highlighting for Stan 2.10.0 and higher (if using RStudio version >= 0.99.1259).

* [Download RStudio](https://www.rstudio.com/products/rstudio/download/)

## Toolchain

* For Mac, see [RStan Mac OS X C++ Toolchain](https://github.com/stan-dev/rstan/wiki/RStan-Mac-OS-X-Prerequisite-Installation-Instructions#step-2--install-c-toolchain).
* For Linux, use your package manager to install build-essential and a recent version of either g++ or clang++.  The package libssl-dev (up to version 1.0; version 1.1 brakes package PKI) is required as well.

## Configuration

#### Create or edit file `~/.R/Makevars`

R uses a configuration file called `Makevars` in a hidden directory in your user home (login) directory named `.R`, which contains compiler directives.
 This file is described in
[the R Admin Manual's customization section](https://cran.r-project.org/doc/manuals/r-release/R-admin.html#Customizing-package-compilation).
If you don't already have one, you should create the directory and/or file.

The following set of R commands will create your personal Makevars file,
as well as a `.R` directory in your home directory, as needed.
You can run these commands from within the R GUI, the R terminal application,
or RStudio. We recommend using RStudio.

The following commands create a personal Makevars file.  The variable `M` is set
to the path to this file, and is referenced in subsequent commands:
```R
dotR <- file.path(Sys.getenv("HOME"), ".R")
if (!file.exists(dotR)) dir.create(dotR)
M <- file.path(dotR, "Makevars")
if (!file.exists(M)) file.create(M)
```

Configure compiler flags:

```R
cat("\nCXXFLAGS=-O3 -mtune=native -march=native",
    "CXXFLAGS= -Wno-unused-variable -Wno-unused-function  -Wno-macro-redefined",
    file = M, sep = "\n", append = TRUE)
```
Be advised that setting the optimization level to 3 may prevent some other R packages from installing from source if they are only tested with the stock R configuration.

#### Mac OS X using clang++

The c++ compiler from xcode is clang++.  Unless you've installed another compiler,
you should add the following to your Makevars file:

```R
cat("\nCC=clang",
    "CXX=clang++ -arch x86_64 -ftemplate-depth-256", 
    file = M, sep = "\n", append = TRUE)
```

#### If you're using g++ 

If using g++ version 4.9 or higher (which is rare on a Mac), in addition to the above commands,
we recommend executing the following:
```R
cat("\nCXXFLAGS+=-flto -Wno-unused-local-typedefs", 
    file = M, sep = "\n", append = TRUE)
```

If you use g++ version 6 or higher, you may want to turn off some verbose warnings that are not relevant to Stan by
executing
```R
cat("\nCXXFLAGS += -Wno-ignored-attributes -Wno-deprecated-declarations", 
    file = M, sep = "\n", append = TRUE)
```

#### Checking your work

If you're still in the same session,  you can check your current configuration by executing
```R
cat(readLines(M), sep = "\n")
```
To see the path to your configuration file,
just run the following command:
```R
cat(M)
```
If you're in a new session, you should first set up the file path and check whether it exists:
```
M <- file.path(file.path(Sys.getenv("HOME"), ".R"), "Makevars");
file.exists(M)
```


# Installing RStan

You're finally ready to install RStan! 


## Installing the RStan package and dependencies

First you must install RStan and the packages it depends on and suggest from CRAN.

* The RStudio Application provides the top toolbar option "Tools", first menu item "Install Packages" which will install RStan and dependencies from CRAN.

* The R GUI and R command line applications, type the following _exactly_ like this:
```R
# note: omit the 's' in 'https' if you cannot handle https downloads
install.packages("rstan", repos = "https://cloud.r-project.org/", dependencies=TRUE)
```
Make sure not to omit `dependencies=TRUE`. 

If you are using Ubuntu, you can install a binary version of rstan with
```
# Add marutter's c2d4u repository, (and rrutter for CRAN builds too)
sudo add-apt-repository -y "ppa:marutter/rrutter"
sudo add-apt-repository -y "ppa:marutter/c2d4u"
sudo apt-get update
sudo apt-get install r-cran-rstan
```

## Building from source

* For source builds, you may set the number of processes to use for the build to the number of cores on your machine you want to devote to the build. The default is 1, so using more cores will speed up the build process.  For example, to use 4 processes, execute the following in R:
```R
Sys.setenv(MAKEFLAGS = "-j4") 
```

* Install the latest version of RStan and the packages it depends on and suggests from CRAN.

* Compile the downloaded source locally:
```R
install.packages("rstan", type = "source")
```
* Should you use a non-standard compiler for your system (e.g. gcc6 on Mac which defaults to clang), then you need to install RStan **and** Rcpp from source with
```R
install.packages(c("Rcpp", "rstan"), type = "source")
```

* Should building from source still fail, try building as superuser, i e by invoking `sudo R` and repeating the commands above.

## Checking your install

* **Restart** R after the installation and, before loading RStan, verify 
that no objects created by an older version of RStan are (perhaps auto-)loaded into R 

* Verify that your toolchain works by executing the code below in R and checking that it returns the value `10`:
```R
fx <- inline::cxxfunction( signature(x = "integer", y = "numeric" ) , '
	return ScalarReal( INTEGER(x)[0] * REAL(y)[0] ) ;
' )
fx( 2L, 5 ) # should be 10
```

* Proceed to [How to Use RStan](RStan-Getting-Started#how-to-use-rstan)