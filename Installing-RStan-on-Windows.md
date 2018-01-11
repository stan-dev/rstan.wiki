This page contains instructions for installing RStan for **Windows users only**. 
Mac and Linux users should consult the separate instructions at [Installing RStan on Mac or Linux](https://github.com/stan-dev/rstan/wiki/Installing-RStan-on-Mac-or-Linux). 

---------

Jump to:
* [Prerequisite: R](Installing-RStan-on-Windows#r)
* [Prerequisite: Toolchain](Installing-RStan-on-Windows#toolchain)
* [Prerequisite: Configuration](Installing-RStan-on-Windows#configuration)
* [RStan Installation](Installing-RStan-on-Windows#installing-rstan)


# Prerequisites 

## R

R version 3.0.2 or later is required, although RStan is known to not work in some respects for versions of R less than 3.2.0 (plots based on ggplot2 will fail, the `rstan.package.skeleton` function will not download the needed files, etc.). The minimal requirement of R version 3.0.2 or later is intended to allow RStan to mostly work on remote servers that may not be able to upgrade to a more recent version of R. RStan is barely tested on anything but the latest stable version of R and the develop version of R. If you have administrative rights to the computer you are using --- including especially anyone who may be participating in a conference workshop involving RStan --- you have no excuse to not use the latest stable version of R, which is available from

* http://www.r-project.org/ 

Follow the download link, then choose a mirror (we recommend https://cloud.r-project.org/ because it redirects to the closest reliable mirror), then click on the link for Windows. On the next page select the link to the "base" package.


#### RStudio

Although it is not required, for most users we strongly recommend installing [RStudio](https://www.rstudio.com/products/rstudio/#Desktop) which has basic support for .stan file 
types and syntax highlighting for Stan 2.10.0 and higher (if using RStudio version >= 0.99.1259).

* [Download RStudio](https://www.rstudio.com/products/rstudio/download/)

## Toolchain

Rtools provides a toolchain for Windows that works well with R. It mainly includes GNU make, GNU gcc, and other utilities 
commonly used on UNIX-ish platforms. 

#### Download Rtools

You can download Rtools from http://cran.r-project.org/bin/windows/Rtools/. If you have 
installed R version 3.3.x, download and run Rtools33.exe. If you have installed R version 
3.2.x or lower, do not use Rtools33.exe but rather choose the most recent "frozen" version 
that supports the version of R you have installed. If you have more than one version of R, 
it is possible to have more than one version of Rtools, but you may have to adjust some
environmental variables to compile a Stan program.

#### Install Rtools   

When installing version of Rtools you downloaded, pay careful attention during the step where 
you can edit the system `PATH`. As shown in the image below, check the box for this 
option (you don't need to type anything, just check the box). This will allow the C++ 
compiler included in Rtools to be used by R.

![editpathrtools](https://raw.github.com/wiki/stan-dev/rstan/editpathrtools.png)

#### Verify that Rtools can be used in R

* Close your current R session.

* Open a new R session.

* Execute `Sys.getenv("PATH")` and check that Rtools is included in system `PATH`. If Rtools is installed 
to `c:\\Rtools` then you should see something like this:
```text
> Sys.getenv('PATH')
[1] "c:\\\\Rtools\\\\bin;c:\\\\Rtools\\\\gcc-4.6.3\\\\bin;...
```
In the example output above, the first few are `c:\\Rtools\\bin` and `c:\\Rtools\\gcc-4.x-y\\bin`.
If Rtools is installed to `c:\\Rtools` (or in some cases `C:\RBuildTools...`) and these 
two do no appear you should make sure you followed the instructions in the **Install Rtools** 
section above. If you followed the instructions without success one option is to reinstall Rtools 
and another option is to edit system `PATH` manually (or using some other tool). For simplicity, 
we suggest reinstalling Rtools and make sure `PATH` is edited (by checking the box as described 
above) during the installation. 

* Check that `g++` can be really called from R. For example, we 
can see the version of gcc in R as follows. 
```
> system('g++ -v')
Using built-in specs.
COLLECT_GCC=c:\Rtools\GCC-46~1.3\bin\G__~1.EXE
COLLECT_LTO_WRAPPER=c:/rtools/gcc-46~1.3/bin/../libexec/gcc/i686-w64-mingw32/4.6.3/lto-wrapper.exe
Target: i686-w64-mingw32
Configured with: /data/gannet/ripley/Sources/mingw-test3/src/gcc/configure --host=i686-w64-mingw32 --build=x86_64-linux-gnu --target=i686-w64-mingw32 --with-sysroot=/data/gannet/ripley/Sources/mingw-test3/mingw32mingw32/mingw32 --prefix=/data/gannet/ripley/Sources/mingw-test3/mingw32mingw32/mingw32 --with-gmp=/data/gannet/ripley/Sources/mingw-test3/mingw32mingw32/prereq_install --with-mpfr=/data/gannet/ripley/Sources/mingw-test3/mingw32mingw32/prereq_install --with-mpc=/data/gannet/ripley/Sources/mingw-test3/mingw32mingw32/prereq_install --disable-shared --enable-static --enable-targets=all --enable-languages=c,c++,fortran --enable-libgomp --enable-sjlj-exceptions --enable-fully-dynamic-string --disable-nls --disable-werror --enable-checking=release --disable-win32-registry --disable-rpath --disable-werror CFLAGS='-O2 -mtune=core2 -fomit-frame-pointer' LDFLAGS=
Thread model: win32
gcc version 4.6.3 20111208 (prerelease) (GCC)

> system('where make')
c:\Rtools\bin\make.exe
```

## Configuration

This subsection is optional in the sense that RStan should work without it. Nevertheless, the following is strongly recommended. 

If you do not already have one, create a personal Makevars file as described at
https://cran.r-project.org/doc/manuals/r-release/R-admin.html#Customizing-package-compilation.
The code below should work to specify this file programmatically from the R GUI, the terminal using command R, 
using the recommended RStudio application:

```R
dotR <- file.path(Sys.getenv("HOME"), ".R")
if (!file.exists(dotR)) 
  dir.create(dotR)
M <- file.path(dotR, "Makevars")
if (!file.exists(M)) 
  file.create(M)
cat("\nCXXFLAGS=-O3 -Wno-unused-variable -Wno-unused-function", 
    file = M, sep = "\n", append = TRUE)
```
Be advised that setting the optimization level to 3 may prevent some other R packages from installing from source if they are only tested with the stock R configuration.

Starting with R version 3.3.x, it is possible to download Rtools for Windows that uses g++ 4.9.x, which supports the C++11 standard. Using the C++11 standard is not currently by supported by Stan for versions of g++ up to and including 4.6 but is believed to work for later versions of g++ and any recent version of clang++. 

Regardless of whether you utilize the C++11 standard, if you use Rtools33 (or higher) then you need
to execute the following once.  Depending on where Rtools is installed, you need to execute one of the following two commands.  If Rtools is installed in `c:\\Rtools`:
```R
cat('Sys.setenv(BINPREF = "C:/Rtools/mingw_$(WIN)/bin/")',
    file = file.path(Sys.getenv("HOME"), ".Rprofile"), 
    sep = "\n", append = TRUE)
```
If Rtools is installed in `C:\RBuildTools...` then this command is:
```R
cat('Sys.setenv(BINPREF = "C:/RBuildTools/mingw_$(WIN)/bin/")',
    file = file.path(Sys.getenv("HOME"), ".Rprofile"), 
    sep = "\n", append = TRUE)
```

If you use g++ version 6 or higher, you may want to turn off some verbose warnings that are not relevant to Stan by
executing
```R
cat("\nCXXFLAGS += -Wno-ignored-attributes -Wno-deprecated-declarations", 
    file = M, sep = "\n", append = TRUE)
```

You can verify that your configuration is correct by executing
```R
cat(readLines(M), sep = "\n")
```
You can also open the file at the path given by
```R
cat(M)
```
in a text editor.


# Installing RStan

You're finally ready to install RStan! 

You can install RStan by following these steps in order:

* Open R (either the R GUI, in the terminal using command R, or by opening the recommended RStudio application).

* Install the latest version of RStan and the packages it depends on and suggests from CRAN _exactly_ like this:
```R
# note: omit the 's' in 'https' if you cannot handle https downloads
install.packages("rstan", repos = "https://cloud.r-project.org/", dependencies=TRUE)
```
Make sure not to omit `dependencies=TRUE`. 

* If all else fails you can try to install the **rstan** package from source via
```R
# note: replace the '4' with the number of cores you want to devote to the build
Sys.setenv(MAKEFLAGS = "-j4") 
install.packages("rstan", type = "source")
```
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