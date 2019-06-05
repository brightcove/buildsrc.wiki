# Overview

The `release` script itself is primarily focused on the git transactions necessary to produce a consistent git tag, but there is often likely to be additional logic need to produce those tags.
To support any such logic, the `release` script provides hooks into the tag creation process.

# Handling Hooks

The hooks can be handled by adding **executables** matching an associated pattern the `RELEASE_HOOK_DIR` directory (by default the directory containing the `release` script). The pattern and the parameters for hooks will be documented in the `release` script itself and links to those comments will be provided here.

If you wish to activate any of the handlers included in this project and have already downloaded them during [[Installatiion]], then they most likely just need to be made executable.

# Supported Hooks

## pre_release

After the new version has been selected but prior to pushing the tag, the pre_release hook will be called.
https://github.com/brightcove/buildsrc/blob/master/release#L212
