In most cases, this page is not necessary. It is only necessary if you need to install RStan from source, which requires some additional configuration to the C++ toolchain provided by Rtools.

#### Download and Install Rtools

Download Rtools35.exe (even if you are using R 3.4.x) from http://cran.r-project.org/bin/windows/Rtools/. If you have a previous version of Rtools installed, you should uninstall it first. We recommend that you accept all the default options as illustrated by the following screenshots. **Note that it is NOT necessary to change the path anymore.**

1. Choose a language. 

We recommend English since that is what the screenshots below are in

[[/screenshots/01-Language.png|Language]]

2. Scroll through this information, 

[[/screenshots/02-Information.png|Information]]

3. Choose a directory. 

We recommend accepting the default C:\Rtools (note capitalization)

[[/screenshots/03-Directory.png|Directory]]

4. Select option. We recommend accepting the default 

"Tools for building R packages from source"

[[/screenshots/04-Options.png|Options]]

5. Do not add rtools to system PATH but do save the version information in the registry. 

[[/screenshots/05-Tasks.png|Tasks]] 

6. Verify your selections and click Install. 

You will have to wait a few minutes for it to finish.

[[/screenshots/08-Install.png|Install]]
 
## Configuration

The code below should work to create or edit a personal Makevars [file](https://cran.r-project.org/doc/manuals/r-release/R-admin.html#Customizing-package-compilation) programmatically from R:
```R
dotR <- file.path(Sys.getenv("HOME"), ".R")
if (!file.exists(dotR)) dir.create(dotR)
M <- file.path(dotR, "Makevars.win")
if (!file.exists(M)) file.create(M)
cat("\nCXX14FLAGS=-O3 -march=native -mtune=native,
    "CXX14 = g++ -m$(WIN) -std=c++1y",
    "CXX11FLAGS=-O3 -march=native -mtune=native",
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