This page contains instructions for installing RStan for **Mac and Linux users only**. 
Windows users should consult the separate instructions at [Installing RStan on Windows](https://github.com/stan-dev/rstan/wiki/Installing-RStan-on-Windows). 

---------
_Click the arrows for instructions for installing each prerequisite._

### Prerequisite: R

If you already have recent R and RStudio installations (and are not using RStan on a server), skip ahead to the **C++ toolchain** section.

<details><summary><strong>R installation and version requirements</strong></summary>

R version 3.4.0 or later is required, which is available from

* http://www.r-project.org/ 

Follow the download link, then choose a mirror (we recommend https://cloud.r-project.org/ 
because it redirects to the closest reliable mirror), then click on the link for your platform. 
The Linux and Mac versions should install and work with the default configurations.  
</details>

<details><summary>RStudio (recommended)</summary>

Although it is not required, for most users we strongly recommend installing [RStudio](https://www.rstudio.com/products/rstudio/download/preview/) version >= 1.2, which has great support for Stan.
</details>

### Prerequisite:  C++ toolchain and configuration

<details><summary><strong>Mac toolchain and configuration<strong></summary> 

#### Toolchain

We recommend using the [**macOS R toolchain installer**](https://github.com/coatless/r-macos-rtools#how-do-i-use-the-installer). Otherwise, to do the steps manually yourself see [RStan Mac OS X C++ Toolchain](https://github.com/stan-dev/rstan/wiki/RStan-Mac-OS-X-Prerequisite-Installation-Instructions#step-2--install-c-toolchain).

#### Configuration for clang++ 

After installing the toolchain there is a configuration step. 
R uses a configuration file called [`Makevars`](https://cran.r-project.org/doc/manuals/r-release/R-admin.html#Customizing-package-compilation) which contains compiler directives and lives in a hidden directory `.R` in the user home (login) directory. Running the code chunk below in R will create a `.R` directory and Makevars file (if they do not already exist) and then configure the recommended compiler flags. This assumes that your toolchain is the one installed in the previous step.

```R
dotR <- file.path(Sys.getenv("HOME"), ".R")
if (!file.exists(dotR)) dir.create(dotR)
MAKEVARS <- file.path(dotR, "Makevars")
if (!file.exists(MAKEVARS)) file.create(MAKEVARS)

cat(
  "\nCXX14FLAGS=-O3 -mtune=native -march=native -Wno-unused-variable -Wno-unused-function  -Wno-unknown-pragmas",
  "CC=clang",
  "CXX14=clang++ -arch x86_64 -ftemplate-depth-256",
  if (!file.exists("/usr/include/stdlib.h"))
    "CPPFLAGS = -isystem /Library/Developer/CommandLineTools/SDKs/MacOSX.sdk/usr/include",
  file = MAKEVARS, 
  sep = "\n", 
  append = TRUE
)

# print the contents to the console 
cat(readLines(MAKEVARS), sep = "\n")
```

Notes:

* Be advised that setting the optimization level to 3 may prevent some other R packages from installing from source if they are only tested with the stock R configuration. 
* If you want to use g++ instead of clang on Mac see the g++ items in the Linux instructions.     

</details>

<details><summary><strong>Linux toolchain and configuration</strong></summary> 

#### Toolchain

For Linux, use your package manager to install build-essential and a recent version of either g++ or clang++. 

#### Config

Running the following code chunk in R will create your personal Makevars file
as well as a `.R` directory in your home directory (if needed) and set some 
appropriate compiler flags for Stan. 

```R
dotR <- file.path(Sys.getenv("HOME"), ".R")
if (!file.exists(dotR)) dir.create(dotR)
MAKEVARS <- file.path(dotR, "Makevars")
if (!file.exists(MAKEVARS)) file.create(MAKEVARS)

cat(
  "\nCXX14FLAGS=-O3 -mtune=native -march=native -Wno-unused-variable -Wno-unused-function -fPIC",
  "CXX14 = g++", # could also you clang++ but your compiler may have a version number postfix
  file = MAKEVARS, 
  sep = "\n", 
  append = TRUE
)
```

Linux users can also use clang++, but if using g++ these extra instructions may apply:

* If using g++, in addition to the above commands, we recommend executing the following:
    ```R
    cat("\nCXX14FLAGS+=-flto -Wno-unused-local-typedefs -Wno-ignored-attributes -Wno-deprecated-declarations", 
        file = MAKEVARS, sep = "\n", append = TRUE)
    ```

To print the resulting contents of the Makevars file you can execute

```R
cat(readLines(MAKEVARS), sep = "\n")
```

</details>

### Checking your toolchain

1. Start R and install the __pkgbuild__ package if you do not already have it
```R
install.packages("pkgbuild")
```
and check that __pkgbuild__ believes your toolchain is working
```R
pkgbuild::has_build_tools(debug = TRUE)
```
If this returns FALSE, then go back to the previous section and install a toolchain correctly.

2. Verify that your toolchain works. If the `inline` package is not installed yet, install it with `install.packages("inline")`. Then executing the code below in R:
```R
fx <- inline::cxxfunction( signature(x = "integer", y = "numeric" ) , '
	return ScalarReal( INTEGER(x)[0] * REAL(y)[0] ) ;
' )

fx( 2L, 5 ) # should be 10
```
If this returns anything other than 10, then go back to the previous section and install a toolchain correctly.

### Installing RStan

For Mac users RStan can be installed by running the following line in R:

```R
install.packages("rstan", repos = "https://cloud.r-project.org/", dependencies=TRUE)
```
Make sure not to omit `dependencies=TRUE`.

Linux users can pick one of two options:

<details><summary><strong>Install RStan binary (Debian or Ubuntu)</strong></summary>

Ubuntu users can install a binary version of RStan with

```
# Add marutter's c2d4u repository, (and rrutter for CRAN builds too)
sudo add-apt-repository -y "ppa:marutter/rrutter"
sudo add-apt-repository -y "ppa:marutter/c2d4u"
sudo apt-get update
sudo apt-get install r-cran-rstan
```

Other Debian-based distributions may be able to do (as root)
```
apt-get install r-cran-rstan
```

</details>

<details><summary><strong>Building from source (Linux or Mac) </strong></summary> 

For Mac users, we recommend installing the binary version (instructions above), but it is possible to install RStan 
from source. For most Linux users installing from source will be necessary.

For source builds, you may set the number of processes to use for the build to the number of cores on your machine you want to devote to the build. The default is 1, so using more cores will speed up the build process.  For example, to use 4 processes, execute the following in R:

```R
Sys.setenv(MAKEFLAGS = "-j4") 
```

Compile the downloaded source locally:

```R
install.packages(c("Rcpp", "rstan"), type = "source")
```


Should building from source still fail try building as superuser, i.e., 
by invoking `sudo R` and repeating the commands above.
</details>

Then proceed to [How to Use RStan](RStan-Getting-Started#how-to-use-rstan)

If you run into an error during installation please visit the [Stan Forums](http://discourse.mc-stan.org/).