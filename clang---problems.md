
# Status

## Linux

### g++

Everything looks fine, although utilizing the undefined behavior sanitizer yields things like

> /home/ben/r-devel/library/StanHeaders/include/stan/math/rev/core/operator_addition.hpp:17:37: runtime error: member access within address 0x56268cecef48 which does not point to an object of type 'stan::math::vari'
> 0x56268cecef48: note: object is of type 'stan::math::vari'
>  00 00 00 00  b8 4b 9c 6c d5 7f 00 00  f0 18 ae 58 07 0f fb bf  00 00 00 00 00 00 00 00  b8 4b 9c 6c
>               ^~~~~~~~~~~~~~~~~~~~~~~
>               vptr for 'stan::math::vari'
> /home/ben/r-devel/library/StanHeaders/include/stan/math/rev/scal/fun/exp.hpp:14:58: runtime error: member access within address 0x56268cecef48 which does not point to an object of type 'stan::math::vari'
> 0x56268cecef48: note: object is of type 'stan::math::vari'
>  00 00 00 00  b8 4b 9c 6c d5 7f 00 00  f0 18 ae 58 07 0f fb bf  00 00 00 00 00 00 00 00  b8 4b 9c 6c
>               ^~~~~~~~~~~~~~~~~~~~~~~
>               vptr for 'stan::math::vari'
> /home/ben/r-devel/library/StanHeaders/include/stan/math/rev/core/operator_multiplication.hpp:17:25: runtime error: member access within address 0x56268cecef60 which does not point to an object of type 'stan::math::vari'
> 0x56268cecef60: note: object is of type 'stan::math::vari'
>  00 00 00 00  b8 4b 9c 6c d5 7f 00 00  56 08 c0 39 24 f4 f5 3f  00 00 00 00 00 00 00 00  b8 4b 9c 6c
>               ^~~~~~~~~~~~~~~~~~~~~~~
>               vptr for 'stan::math::vari'
> /home/ben/r-devel/library/StanHeaders/include/stan/math/rev/core/operator_addition.hpp:17:25: runtime error: member access within address 0x56268cecef30 which does not point to an object of type 'stan::math::vari'
> 0x56268cecef30: note: object is of type 'stan::math::vari'
>  00 00 00 00  b8 4b 9c 6c d5 7f 00 00  ae f2 21 32 69 c1 f8 3f  00 00 00 00 00 00 00 00  b8 4b 9c 6c
>               ^~~~~~~~~~~~~~~~~~~~~~~
>               vptr for 'stan::math::vari'
> /home/ben/r-devel/library/StanHeaders/include/stan/math/rev/scal/fun/value_of_rec.hpp:17:58: runtime error: member access within address 0x56268cecef60 which does not point to an object of type 'stan::math::vari'
> 0x56268cecef60: note: object is of type 'stan::math::vari'
>  00 00 00 00  b8 4b 9c 6c d5 7f 00 00  56 08 c0 39 24 f4 f5 3f  00 00 00 00 00 00 00 00  b8 4b 9c 6c
>               ^~~~~~~~~~~~~~~~~~~~~~~
>               vptr for 'stan::math::vari'
> /home/ben/r-devel/library/StanHeaders/include/stan/math/rev/scal/fun/value_of.hpp:23:54: runtime error: member access within address 0x56268cecef60 which does not point to an object of type 'stan::math::vari'
> 0x56268cecef60: note: object is of type 'stan::math::vari'
>  00 00 00 00  b8 4b 9c 6c d5 7f 00 00  56 08 c0 39 24 f4 f5 3f  00 00 00 00 00 00 00 00  b8 4b 9c 6c
>               ^~~~~~~~~~~~~~~~~~~~~~~
>               vptr for 'stan::math::vari'


### clang++

Slow (if using libc++) and slower (if using libstdc++) on toy models and consumes all of your RAM on non-toy models (such as mvn_orange), even though `recover_memory()` gets called. Also `log_prob_grad` returns all zeros.

Using [gctorture](https://cran.r-project.org/doc/manuals/r-release/R-exts.html#Using-gctorture) did not reveal anything.

Using [valgrind](https://cran.r-project.org/doc/manuals/r-release/R-exts.html#Using-valgrind) claimed that there were no memory "leaks", which may suggest that the CPU is just requesting excessive RAM.

Using [DrMemory](http://www.drmemory.org/) on rstan.so and the compiled model shared object did not reveal anything.



### icpc

No reports yet

## Mac

### g++

One report of everything being fine under Catalina. One report of everything being as bad as clang++ under Mojave.

### clang++

Slow on toy models and consumes all of your RAM on non-toy models (such as mvn_orange)

## Windows

No reports yet


# Installation of Packages

You can have unrelated problems if your packages are compiled with different compilers or flags, so whenever you change `~./R/Makevars`, you need to do

```
install.packages(c("Rcpp", "RcppEigen", "RcppParallel"), type = "source")
```

Then, you can install a branch of rstan (originally called for_2.20) that works with 2.21 by doing
```
source("https://raw.githubusercontent.com/stan-dev/rstan/for_2.20/StanHeaders/install-github.R")
install_StanHeaders(rstan_branch = "for_2.20")
remotes::install_github("stan-dev/rstan", ref = "for_2.20", 
                        subdir = "rstan/rstan", force = TRUE)
```

# Examples

## Eight Schools

The 8 schools model should work, although it will seem slow if compiled with clang++

```
schools_data <- list(
  J = 8L,
  y = c(28,  8, -3,  7, -1,  1, 18, 12),
  sigma = c(15, 10, 16, 11,  9, 11, 10, 18)
)
library(rstan)
eight_schools <- stan_model("https://raw.githubusercontent.com/stan-dev/rstan/for_2.20/rstan/rstan/vignettes/schools.stan")
post <- sampling(eight_schools, data = schools_data, chains = 1)
```

## MVN Orange

The MVN Orange example uses matrix algebra and will cause your computer to run out of RAM slowly. The C++ file (mvn_orange.cpp) is attached on the Discourse thread. If you look at its code, it is almost identical to what CmdStan does, except we need a different `new_model` function that takes a context and returns a pointer to the instantiated model.
```
...
typedef model3f9e5f15e131_mvn_orange_namespace::model3f9e5f15e131_mvn_orange stan_model;

#ifndef USING_R

stan::model::model_base& new_model(
        stan::io::var_context& data_context,
        unsigned int seed,
        std::ostream* msg_stream) {
  stan_model* m = new stan_model(data_context, seed, msg_stream);
  return *m;
}

#endif


// [[Rcpp::export]]
Rcpp::XPtr<stan_model> new_model(
        rstan::io::rlist_ref_var_context data_context,
        unsigned int seed) {
  Rcpp::XPtr<stan_model> m(new stan_model(data_context, seed, &Rcpp::Rcout), true);
  return m;
}
```

You can get the pointer in R via
```
Rcpp::sourceCpp("mvn_orange.cpp")
mvn_orange_env <- new.env()
source("https://raw.githubusercontent.com/stan-dev/example-models/master/bugs_examples/vol2/mvn_orange/mvn_orange.data.R", 
       local = mvn_orange_env)
mvn_orange_env$K <- as.integer(mvn_orange_env$K)
mvn_orange_env$N <- as.integer(mvn_orange_env$N)
mvn_orange_env$x <- as.integer(mvn_orange_env$x)
nm <- new_model(as.list(mvn_orange_env), seed = 12345L)
```

From there, you can get the R representation of the model_base class and call `log_prob` or `write_array`, neither of which seem to be a problem with doubles
```
mb <- new(rstan:::model_base, nm)
summary(replicate(10^5, mb$log_prob(rnorm(25))))
summary(replicate(10^5, mb$write_array(rnorm(25), TRUE, TRUE, 0L, 0L)))
```
It isn't necessary to do MCMC to run out of RAM. You can just call the gradient function a bunch of times.
However, with `clang++` the gradient is not actually calculated for some reason.
```
cmd <- new(rstan:::stan_fit, nm, 12345L)
cmd$grad_log_prob(rnorm(25), adjust_jacobian = TRUE) # all 0 from clang++ but various from g++
summary(replicate(10^5, cmd$grad_log_prob(rnorm(25), adjust_jacobian = TRUE)))
```
