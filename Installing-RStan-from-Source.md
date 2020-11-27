# Windows

First, ensure that you have configured your system to be able to compile C++ by following the instructions in [Windows - Configuring C++ Toolchain](https://github.com/stan-dev/rstan/wiki/Configuring-C---Toolchain-for-Windows).

First, remove any existing installations and configurations:
```R
remove.packages("rstan")
if (file.exists(".RData")) file.remove(".RData")
```
and then restart R and set the desired number of cores to use during installation
```R
Sys.setenv(MAKEFLAGS = "-j4") # four cores used
```
Finally, to install the CRAN version of RStan from source you can run:
```R
install.packages("rstan", type = "source")
```

Or to install the development version of RStan from GitHub:
```R
remotes::install_github("stan-dev/rstan", ref = "develop", subdir = "rstan/rstan", build_opts = "")
```

Finally, you can test that your installation is working by running:
```R
example(stan_model, package = "rstan", run.dontrun = TRUE)
```

The model should then compile and sample. You may also see the warning:
```R
Warning message:
In system(paste(CXX, ARGS), ignore.stdout = TRUE, ignore.stderr = TRUE) :
  'C:/rtools40/usr/mingw_/bin/g++' not found
```

* Then proceed to [How to Use RStan](RStan-Getting-Started#how-to-use-rstan)

# Mac

First, ensure that you have configured your system to be able to compile C++ by following the instructions in [Mac - Configuring C++ Toolchain](https://github.com/stan-dev/rstan/wiki/Configuring-C---Toolchain-for-Mac).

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

# Linux

First, ensure that you have configured your system to be able to compile C++ by following the instructions in [Linux - Configuring C++ Toolchain](https://github.com/stan-dev/rstan/wiki/Configuring-C-Toolchain-for-Linux).


You are now ready to install RStan from source. Execute in R
```R
remove.packages("rstan")
remove.packages("StanHeaders")
if (file.exists(".RData")) file.remove(".RData")
```
and then restart R and set the desired number of cores to use during installation
```R
Sys.setenv(MAKEFLAGS = "-j4") # four cores used
```
Finally, either do
```R
install.packages("rstan", type = "source")
```
to install the CRAN version of RStan from source or
```R
remotes::install_github("stan-dev/rstan", ref = "develop", subdir = "rstan/rstan", build_opts = "")
```
to install the development version of RStan from GitHub.

## Special Note: CentOS 7.0

When installing rstan from source on CentOS 7, even if you have a compatible gcc compiler installed, you may have an error like
```R
rstan /lib64/libstdc++.so.6: version 'GLIBCXX_3.4.20' not found (required by 
/usr/lib64/R/library/rstan/libs/rstan.so)
```
pop up and terminate your install (or, after the install, your library load). This is a known issue on CentOS, and can often be worked around by ensuring that the LD_LIBRARY_PATH is set properly. To do this as a one-time fix, run
```R
export LD_LIBRARY_PATH=/usr/local/lib:/usr/lib:/usr/local/lib64:/usr/lib64
```
before launching R and running one of the above commands. This can be setup as a permanent fix in the usual fashion. If you are using RStudio Server and want rstan to work for all your users, you can set the LD_LIBRARY_PATH in /etc/rstudio/rserver.conf, as
```R
rsession-ld-library-path=/usr/local/lib:/usr/lib:/usr/local/lib64:/usr/lib64
```
which will ensure each session launched has appropriate access.