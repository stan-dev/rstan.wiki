This page contains instructions for configuring your C++ toolchain on a Mac in order to use RStan.

### Prerequisite:  C++ toolchain and configuration

We very strongly recommend installing R version 4.0.0 or later. Use the [**macOS R toolchain installer**](https://github.com/coatless/r-macos-rtools#how-do-i-use-the-installer) to setup the C++ toolchain. If you have Catalina or a later version of the Mac operating system, then you may need to open it by pressing CTRL+right-click and then clicking Open in order to bypass the security settings that took effect on Macs with Catalina on January 1, 2020.

You can then enable some compiler optimizations to improve the estimation speed of the model:

```R
dotR <- file.path(Sys.getenv("HOME"), ".R")
if (!file.exists(dotR)) dir.create(dotR)
M <- file.path(dotR, "Makevars")
if (!file.exists(M)) file.create(M)
cat("\nCXX14FLAGS += -O3 -mtune=native -arch x86_64 -ftemplate-depth-256",
    file = M, sep = "\n", append = FALSE)
```

If you have Catalina or later then you can now go back to install the RStan binary
with the instructions at [Installation of RStan](https://github.com/stan-dev/rstan/wiki/RStan-Getting-Started).
Otherwise, see below to install RStan from source.


### Optional: Installing RStan from source

You are now ready to install RStan from source. Execute in R

```R
remove.packages("rstan")
if (file.exists(".RData")) file.remove(".RData")
```
and then restart R and set the desired number of cores to use during installation
```R
Sys.setenv(MAKEFLAGS = "-j4") # four cores used
```
Install the main dependencies with the same compiler settings
```R
install.packages(c("Rcpp", "RcppEigen", "RcppParallel", "StanHeaders"), type = "source")
```
Finally, either do
```R
install.packages("rstan", type = "source")
```
to install the CRAN version of RStan from source or
```R
remotes::install_github("stan-dev/rstan", ref = "develop", 
                        subdir = "rstan/rstan", build_opts = "")
```
to install the development version of RStan from GitHub.

* Then proceed to [How to Use RStan](RStan-Getting-Started#how-to-use-rstan)
