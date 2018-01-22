This page describes the prerequisite installation procedure for RStan on Mac OS X.  

<a name="step1"></a>
### Step 1.  Install or Upgrade R

If you already have R installed to your liking, proceed to [Step 2, Install C++ Toolchain](#step2).

<a name="step1_1"></a>
#### Step 1.1:  Check if R is already installed<a name="step1_1"></a>

* Type __command + space__ to open Spotlight.
* In the upper right of your screen, where Spotlight opens, enter __r__ into the search box.
* If R does not pop up under "Applications" heading, you do not have R installed, and you should proceed to [Step 1.3, Install R](#step1_3).
* If R does pop up, click on **R** under "Applications" heading to open the R GUI and proceed to [Step 1.2, Upgrade R](#step1_2).

<a name="step1_2"></a>
#### Step 1.2:  Upgrade R

* Under the R menu item, click on **Check for R Updates**.
* If the response after the prompt is "Your version of R is up to date", proceed to [Step 2, Install C++ Toolchain](#step2).
* These are very primitive instructions that require you to re-install all of your applications;  suggestions for better approaches would be greatly appreciated (send to stan-dev@mc-stan.org):
    * To uninstall R, follow the official instructions, [Uninstalling R under OS X](http://cran.r-project.org/doc/manuals/R-admin.html#Uninstalling-under-OS-X)
    * Proceed to [Install RStan](https://github.com/stan-dev/rstan/wiki/RStan-Getting-Started#how-to-install-rstan). 

<a name="step1_3"></a>
#### Step 1.3:  Install R

The rather terse official instructions on [Installing R under OS X](http://cran.r-project.org/doc/manuals/R-admin.html#Installing-R-under-OS-X).  This is an expanded version.

* Go to the official [Download R page](http://cran.r-project.org/mirrors.html).

* Choose a mirror and click on it; you can go straight to the [0-cloud CRAN mirror](http://cran.rstudio.com), which is maintained by the RStudio project.

* Click on the link under the bullet item **Download R for (Mac) OS X**.

* Click on the link **R-3.<i>minor.patch</i>.pkg (latest version)** (for some value of <i>minor.patch</i>) to download the latest R package binary.

* Navigate to the package download in the finder (available through the download link at the upper right of Safari), and click on the .pkg file.

* Follow the instructions;  all defaults are OK for RStan, but you probably want the GUI to make your life easier in the future for things like checking for updates.

* Proceed to [Step 2, Install C++ Toolchain](#step2).

<a name="step1_4"></a>
#### Step 1.4 (Optional) Install RStudio

RStudio is an interactive development environment (IDE) for R. 

* Visit the [RStudio Home Page](http://www.rstudio.com) 
* Navigate to the download page by clicking on the **Download Now** button.
* Click on **Download RStudio Desktop**.
* Click on the **64-bit Mac OS install link** under the Recommended for Your System header to download the .dmg installer.
* Double click on the downloaded RStudio .dmg file and follow the installation instructions.

The environment variable `R_ARCH` might not be set appropriately for versions earlier than 0.97.168.
For version 0.97.168 or later, this step can be skipped (the safe way is to execute `Sys.getenv('R_ARCH')`
and see if the result is not empty).  For versions before 0.97.168, it 
must be set to one of the following values _before installing and using Stan_:
```text
# for 64-bit RStudio 
> Sys.setenv(R_ARCH = '/x86_64')
```
```text
# for 32-bit RStudio
> Sys.setenv(R_ARCH = '/i386')
```
If you are unsure whether to use the 32-bit or 64-bit configuration, execute
the following in R: 
```text
> .Platform$r_arch
```

&nbsp;

<a name="step2"></a>
### Step 2.  Install C++ Toolchain

If you already have a C++ compiler and GNU-compatible version make installed that you are happy with, proceed to [Install RStan](https://github.com/stan-dev/rstan/wiki/RStan-Getting-Started#how-to-install-rstan). 

Although it is [possible](http://thecoatlessprofessor.com/programming/openmp-in-r-on-os-x/) to install a FOSS C++ toolchain that supports openMP, Stan does not support openMP yet. So, the simplest way to install a complete C++ toolchain for Mac OS is to use an official Xcode release from Apple. 

<a name="step2_1"></a>
#### Step 2.1  Determine which version of OS X you are running

* Click on <i>Apple logo</i> in upper left of your monitor.
* Scroll down and click on the first menu item, __About this Mac__.
* Read version number.

<a name="step2_2"></a>
#### Step 2.2.  Determine if you already have Xcode installed

* Type __command + space__ to open Spotlight.
* In the upper right of your screen, where Spotlight opens, enter __xcode__ into the search box.
* If Xcode does not pop up under "Applications" heading, you do not have Xcode installed.
    * Proceed to [Step 2.3, Install Xcode](#step2_3).
* If Xcode does pop up under "Applications", make sure you have the latest version.
    * Click __command + space__ to open Spotlight.
    * Enter enter __app store__ into search box for Spotlight in upper right of your screen.
    * Click on __App Store__ under Applications to open.
    * In App Store, click on __Updates__ menu item (below blue downarrow).
    * If Xcode has an update, click to install.
* Proceed to [Install RStan](https://github.com/stan-dev/rstan/wiki/RStan-Getting-Started#how-to-install-rstan). 
   


<a name="step2_3"></a>
#### Step 2.3.  Install Xcode

##### For OS X 10.8 "Mountain Lion" and above

* Open "App Store" application 
 
* Search for 'xcode', choose Xcode, and follow its steps to install Xcode (using all default options is fine for Stan).

* Open Xcode once to accept the license agreement (don't forget this step!!)

* Proceed to [Install RStan](https://github.com/stan-dev/rstan/wiki/RStan-Getting-Started#how-to-install-rstan).

##### For OS X 10.7 "Lion" or Mac OS X 10.6 "Snow Leopard"

This is a much more involved process which requires you to register as an Apple Developer, find the appropriate version of Xcode and the Command-Line Tools, and install it.

* If you are not registered as a developer, click on [Register as an Apple Developer](https://developer.apple.com/register/index.action) and follow the instructions to register;  you will need an Apple ID.

* Go to the [Downloads Page for Developers](https://developer.apple.com/downloads/)

* If you are not logged in to the Developer site with your Apple ID, do so.

* Select the latest available version of Xcode and install it. For example, as of July 10, 2014, for "Lion",
  it is "Xcode 4.6.3". But for "Snow Leopard", it is "Xcode 3.2.6 and iOS SDK 4.3 for Snow Leopard". 

* Install command-line tools if they are not done with installing Xcode 
    - check out if the command-line tools are available to R by using the following R code
    ```
    > system('clang++ -v')
    ```

    If the command-line tools are installed, the above command would print
    the version of clang C++ compiler.  If not installed, the output from the
    above code looks like 

    ```
    > system('clang++ -v')
    /bin/sh: clang++: command not found
    ```
   - install the command-line tools if they are not installed 

    Go to the [Downloads Page for Developers](https://developer.apple.com/downloads/) again. 
    Find the latest "Command Line Tools" for your verion of Mac OS X. For
    example, for OS X Lion, it would be 
    "Command Line Tools (OS X Lion) for Xcode - April 2013" (updated on July 10, 2014). 

&nbsp;
