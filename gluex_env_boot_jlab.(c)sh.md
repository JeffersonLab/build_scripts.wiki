These scripts provide two "commands" (aliases for tcsh, functions for bash) that facilitate setting up and tearing down the GlueX software environment at JLab.
```
gxenv
gxclean
```
They also provide an environment variable, `DIST`, that points to the directory containing all of the official version set files (the `version_*.xml` files).

## How to Access the Commands

For tcsh, include the following line in your .cshrc or your .login or your .tcshrc:
```
source /group/halld/Software/build_scripts/gluex_env_boot_jlab.csh
```
For bash, include the following line in your .bashrc or .profile:
```
source /group/halld/Software/build_scripts/gluex_env_boot_jlab.sh
```
## How to Use the Commands

Usage is the same for tcsh and for bash.

### To Set-Up the Environment

To get the default environment:
```
gxenv
```
To get the environment for a particular official version set, say `version_3.5_jlab.xml`, use the `DIST` environment variable:
```
gxenv $DIST/version_3.5_jlab.xml
```
To get the environment for an arbitrary xml file, use its path:
```
gxenv /path/to/my_version.xml
```