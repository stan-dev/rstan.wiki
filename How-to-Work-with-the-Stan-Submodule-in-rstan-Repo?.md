In this rstan repo, [stan repo](https://github.com/stan-dev/rstan) is configured as a [submodule](http://git-scm.com/book/en/Git-Tools-Submodules). The first time we clone rstan repo, the source of *stan* will not be downloaded by default. So we need to execute the following `git` command.  Here is more doc about [cloning a project with submodules](http://git-scm.com/book/en/Git-Tools-Submodules#Cloning-a-Project-with-Submodules). 

```sh
$ git clone --recurse-submodules https://github.com/stan-dev/rstan.git
```

Later, we can update the submodule if necessary with

```sh
$ git submodule update --remote
```


