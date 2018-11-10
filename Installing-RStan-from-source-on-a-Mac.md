This page contains instructions for configuring your C++ toolchain on a Mac in order to use RStan.

### Prerequisite:  C++ toolchain and configuration

We recommend using the [**macOS R toolchain installer**](https://github.com/coatless/r-macos-rtools#how-do-i-use-the-installer). However, if you have the Mojave version of the MacOS operating system, this installer is not quite ready yet. To do the steps manually yourself see [RStan Mac OS X C++ Toolchain](https://github.com/stan-dev/rstan/wiki/RStan-Mac-OS-X-Prerequisite-Installation-Instructions#step-2--install-c-toolchain).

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
