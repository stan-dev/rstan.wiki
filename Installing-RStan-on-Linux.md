This page contains instructions for configuring your C++ toolchain on Linux in order to use RStan.

Using RStan requires either `g++` version 4.9 and up or `clang++` version 3.4 and up as they support the C++14 standard. Such a compiler is almost always available and is likely already installed system wide but may not be the default compiler on older systems such as RHEL7.

### Installing from the repository

It is possible to install a packaged (pre-built) RStan binary from your distribution's repositories.

Ubuntu users on R>=3.5.0 can install a binary version of RStan with

```
# Add Michael Rutter's c2d4u3.5 PPA (and rrutter3.5 for CRAN builds too)
sudo add-apt-repository -y "ppa:marutter/rrutter3.5"
sudo add-apt-repository -y "ppa:marutter/c2d4u3.5"
sudo apt update
sudo apt install r-cran-rstan
```
Ubuntu users on R 3.4.* or older should drop the "3.5" part of the above PPA's (e.g. use c2d4u instead of c2d4u3.5). More details [here](https://rubuntu.netlify.com/post/2018-05-25-announcing-c2d4u3-5/).

Debian users of DebianTesting can use
```
apt-get install r-cran-rstan
```

### C++ toolchain configuration

The following will create or edit a configuration file for the C++ toolchain
```R
dotR <- file.path(Sys.getenv("HOME"), ".R")
if (!file.exists(dotR)) dir.create(dotR)
M <- file.path(dotR, "Makevars")
if (!file.exists(M)) file.create(M)
cat("\nCXX14FLAGS=-O3 -march=native -mtune=native -fPIC",
    "CXX14=g++", # or clang++ but you may need a version postfix
    file = M, sep = "\n", append = TRUE)
```
Note that your compiler may have a version number postfix, such as `g++-7` or `clang++-6.0`.

As of version 2.21, RStan depends on the ```V8``` R package. For Linux, this means that you need to have the ```libv8``` library installed on your system. There are instructions for installing this library on a variety of distributions on the ```V8``` Github: https://github.com/jeroen/V8#getting-started.

If, however, you are not able to install the ```libv8``` library on your particular system, you can request that a static build be downloaded during the R package installation. This is done via:
```
Sys.setenv(DOWNLOAD_STATIC_LIBV8 = 1)
install.packages("V8")
```

At this point, you can proceed to [How to Use RStan](RStan-Getting-Started#how-to-use-rstan) if you have installed the binary version of it or otherwise build it from source.

### Installing RStan from source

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

### Special Note: CentOS 7.0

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

* Then proceed to [How to Use RStan](RStan-Getting-Started#how-to-use-rstan)