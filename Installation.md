# buildsrc Installation

## Forces

There are a couple factors to consider when installing buildsrc and these should inform how you choose
to install the scripts.

The first is one of bootstrapping/self-reference. It is likely that the build system in use may help manage
dependencies and may use the scripts herein to do that, resulting in a paradoxical cycle where you'd preferably
be using `buildsrc` to be able to retrieve `buildsrc`.

Another factor is extensibility. These scripts are likely to favor simplicity over flexibility and therefore
some unconventional uses may best be addressed by locally modifying or augmenting the scripts.

Both of the above lead to a situation where there is no one size fits all installation method and one should be
adopted based on relevant parameters and taste.

## Some Options

This is an evolving list...if you have a new option just add it here, ideally with some guidance on suitability.

### Copypasta

The simplest solution is to copy and paste scripts from this repository to your project. Each script herein is
designed to be self-contained to support this use. This has the advantage that there is no required tooling, there
are no impediments to local modifications, and each script can be managed independently. It has the notable disadvantage of introducing third-party code into your source code repository (which is a non-issue if modifications are made to these scripts). Retrieval could also be automated as another installation method.

### Git Submodule

A viable option (if using git) is to pull this dependency in as a submodule.
This has the advantages of being manageable through a simple git command,
keeping this code out of your main source directory, and allowing for controlled updates to the `buildsrc` version.
This is slightly more complex than copypasta, treats all of the contained scripts as a unit (rather than allowing scripts to change independently),
and can complicate extension. An example command to configure this approach could be something like (from the project root):

```shell
mkdir -p buildsrc
git submodule add https://github.com/brightcove/buildsrc buildsrc/bc
```

This would link this project to the `buildsrc/bc` directory which could allow any local build scripts to be added
to the `buildsrc` directory. If looking to do anything beyond pulling in a copy of these scripts,
make sure to have an understanding of [git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules).

A fresh checkout may not include the subnmodule so this can be complemented by a make target such as:

```make
buildsrc/bc/%: ; git submodule init && git submodule update
```

at the top of a Makefile (prior to any includes) which will update the submodule as needed.
