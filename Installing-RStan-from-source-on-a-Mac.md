This page contains instructions for configuring your C++ toolchain on a Mac in order to use RStan.

### Prerequisite:  C++ toolchain and configuration

We recommend using the [**macOS R toolchain installer**](https://github.com/coatless/r-macos-rtools#how-do-i-use-the-installer) for _pre-Catalina_ versions of the operating system, in which case you can then install the binary version of the RStan package. **If you have Catalina**, then you need to open it by pressing CTRL+right-click and then clicking Open in order to bypass the security settings that took effect on Macs with Catalina on January 1, 2020. Catalina users need to then execute

```R
install.packages("Rcpp", repos = "https://rcppcore.github.io/drat")
```
and then install RStan from source as explained below.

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
