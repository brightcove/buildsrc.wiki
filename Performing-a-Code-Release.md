The provided `release` script will perform a code release for your project.

# Defining your version

The version of the software currently in the repository should be defined using a property file that indicates the version. This file will be read from and written to by the `release` script, and in normal use the `release` script should be the primary means of updating the version in this file.
Conventionally this can be accomplished through using `build.properties` file in the root of the project which
contains a line such as:

```bash
VERSION=1.0.0-SNAPSHOT
```

Any filename can be provided for the properties file. Currently the `VERSION` property should match the pattern above. Some level of variation could be supported as needed.

## SNAPSHOT versions

It is recommended the version file normally carries a qualifier such as `-SNAPSHOT`. This makes sure that the
code accurately reflects its associated version, and more importantly that any artifacts produced outside of a release clearly indicate that they are not a release and cannot be confused with any released artifacts with which
they may share a version.

# Configuration

The `release` script should be executable and passed the name of the properties file containing the version.
For example:

```bash
./buildsrc/release build.properties
```

If using make then the recipe should be roughly the same. Most likely some variables will be used instead:

```make
BUILD_SRC := buildsrc/
PROP_FILE := build.properties

.PHONY: release
release: ; ${BUILD_SRC}release ${PROP_FILE}
```


# What `release` does

From the perspective of this script a code release corresponds to a prepared snapshot of your code which should serve as the source for any further published artifacts. The focus of this script is therefore to test that your code is in a consistent state and then create an annotated git tag to represent the release. This includes any steps necessary to ensure that the code that is contained within the tag accurately and completely reflects that state which was used to produce any deliverables produced for the version.

The release script:
* checks that the working directory is fully synchronized with the canonical git ref
* updates the project version (to remove the qualifier and indicate a release version)
* creates and pushes a tag for the version
* updates the project to a post-release version and commits and pushes that change

At the end of this flow the release has been pushed in a relatively atomic way and the working directory is
moved forward to be ready to work on the next version.