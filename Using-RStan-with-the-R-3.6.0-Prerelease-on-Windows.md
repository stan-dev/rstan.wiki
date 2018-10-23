The next major version of R, namely 3.6.0, will likely be released in April 2019 and use a new version of RTools that comes with version 8.x of the `g++` compiler. Although it will take all of the intervening time to successfully build both R and all of its packages with version 8.x of the `g++`, it is possible today to use Stan with a prerelease of R 3.6.0. Moreover, if you have to use Windows, then using this prerelease of R 3.6.0 is likely a better option for research that utilizes Stan than using the current version of R (3.5.x) with the version 4.9.3 of `g++` that comes with RTools currently. The reasons for this statement include:

* In version 4.9.3 of `g++` used by R 3.5.x, the implementation of the C++14 standard is incomplete, which may yield subtle bugs (although we test for obvious bugs). The C++14 implementation was completed in version 5 of `g++`, so version 8.x has a very mature implementation of the C++14 standard (and a complete albeit less mature implementation of the C++17 standard).
* Version 8.x of `g++` is likely to generate code that executes faster, particularly on hardware that was introduced after version 4.9.0 of `g++` was released in 2014
* With version 8.x of `g++`, you can utilize threading, MPI, and GPUs (not yet implemented as of Stan 2.18), which do not work with version 4.9.3 of `g++`

You can install the pre-release of R version 3.6.0 along with corresponding RTools40 **alongside** an existing installation of R and RTools --- so it will not interfere with any other work you want to do in the existing R --- by going to https://cloud.r-project.org/bin/windows/testing/rtools40.html and following the instructions. The only real drawbacks to this approach are that

1. It consumes a lot of disk space
2. All packages for the pre-release of R version 3.6.0 have to be compiled from source

For more information about this effort, see Part III of https://jeroen.github.io/uros2018/ .

In addition, you should execute the following in (any version of R) **once**

```
dotR <- file.path(Sys.getenv("HOME"), ".R")
if (!file.exists(dotR)) 
  dir.create(dotR)
M <- file.path(dotR, "Makevars")
if (!file.exists(M)) 
  file.create(M)
cat("\nR_VERSION := $(shell Rscript --vanilla -e 'cat(R.version[[7L]])')",
    "ifeq ($(shell expr $(R_VERSION) \\>= 6.0), 1)",
    "\tCC    = C:\\\\rtools40\\\\mingw64\\\\bin\\\\gcc -m$(WIN)",
    "\tCXX   = C:\\\\rtools40\\\\mingw64\\\\bin\\\\g++ -m$(WIN)",
    "\tCXX11 = C:\\\\rtools40\\\\mingw64\\\\bin\\\\g++ -m$(WIN)",
    "\tCXX14 = C:\\\\rtools40\\\\mingw64\\\\bin\\\\g++ -m$(WIN)",
    "\tCXX14FLAGS = --Wno-unused-variable -Wno-unused-function -Wno-unused-local-typedefs",
    "\tCXX14FLAGS += -Wno-ignored-attributes -Wno-deprecated-declarations -Wno-attributes",
    "\tCXX14FLAGS += -O3 -march=native -mtune=native -DSTAN_THREADS",
    "endif",
    file = M, sep = "\n", append = TRUE)
```

Then start the pre-release of R 3.6.0 and do
```
Sys.setenv(MAKEFLAGS = parallel::detectCores())
install.packages(c("Rcpp", "RcppEigen", "BH", "StanHeaders", "rstan"), 
                 INSTALL_opts = "--no-multiarch")
```
to use Stan as normal, including via packages such as **brms**. Installing **rstanarm** is a bit more involved because it depends on packages that rely on external libraries that have to be installed via _pacman_. To do so, first click on Start -> Rtools40 -> Rtools Bash to open a shell. Then in that shell, execute
```
pacman -Sy
pacman -Sy mingw-w64-{i686,x86_64}-{curl,glpk,libxml2,nlopt}
```
and press Y to accept any prompts. Then, in R, execute
```
install.packages("remotes", dependencies = TRUE, INSTALL_opts="--no-multiarch")
local_build_tools <- pkgbuild::with_build_tools
Sys.setenv(LOCAL_CPPFLAGS = "-I/mingw$(WIN)/include/libxml2")
remotes::install_github("r-windows/RCurl", INSTALL_opts="--no-multiarch")
Sys.setenv(LIB_XML = "/mingw${WIN}")
install.packages("rstanarm", dependencies = TRUE, INSTALL_opts="--no-multiarch")
```
If you want to change your RStudio to use the 3.6.0 pre-release of R, open RStudio and go to Tools -> Global Options and then click on the Change button in the upper right and select [64 bit] C:\Program Files\R\R-testing . Then click through the OK buttons and restart RStudio. You would follow a similar process to switch back to a previous version of R.