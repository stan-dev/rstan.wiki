In most cases, this page is not necessary. It is only necessary if you need to install RStan from source or are developing a package that comes with Stan programs, which requires some additional configuration to the C++ toolchain provided by Rtools.

#### Download and Install Rtools

If you have not done so already, call

```R
pkgbuild::has_build_tools(debug = TRUE)
```

which will offer to install the correct version of Rtools if you do not already have it.

If you want to install Rtools manually, download Rtools35.exe (even if you are using R 3.4.x) from http://cran.r-project.org/bin/windows/Rtools/. If you have a previous version of Rtools installed, you should uninstall it first. We recommend that you accept all the default options. **Note that it is NOT necessary to change the path anymore.**
 
## Configuration

The code below should work to create or edit a personal Makevars [file](https://cran.r-project.org/doc/manuals/r-release/R-admin.html#Customizing-package-compilation) programmatically from R:
```R
dotR <- file.path(Sys.getenv("HOME"), ".R")
if (!file.exists(dotR)) dir.create(dotR)
M <- file.path(dotR, "Makevars.win")
if (!file.exists(M)) file.create(M)
cat("\nCXX14FLAGS=-O3 -march=corei7 -mtune=corei7",
    "CXX14 = $(BINPREF)g++ -m$(WIN) -std=c++1y",
    "CXX11FLAGS=-O3 -march=corei7 -mtune=corei7",
    file = M, sep = "\n", append = TRUE)
```
Be advised that setting the optimization level to 3 (CXX1*FLAGS=-O3) may prevent some other R packages from installing from source if they are only tested with the default optimization level of 2.

# Installing RStan from source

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
remotes::install_github("stan-dev/rstan", ref = "develop", subdir = "rstan/rstan", build_opts = "")
```
to install the development version of RStan from GitHub.

* Then proceed to [How to Use RStan](RStan-Getting-Started#how-to-use-rstan)