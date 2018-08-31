These scripts provide two "commands" (aliases for tcsh, functions for bash) that facilitate setting up and tearing down the GlueX software environment at JLab. They serve to "bootstrap" environment setting.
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
### To Take-Down the Environment

To clear all of the GlueX-specific parts of the environment, including GlueX-specific path elements (e. g., those in `PATH`):
```
gxclean
```
This is not guaranteed to completely clean all gluexy things in all circumstances, but should work well when using `gxenv` to do the set-up.

## Why Implement Things This Way?
...or why not just to the set-up in the shell set-up file?

The underlying set-up command, `gluex_env_jlab.(c)sh`, has become a bit heavy. You may not want to have it executed everytime you start a new sub-shell. Also having the version set hard-wired in your initial environment can be confusing if you change version sets depending on what you are working on. For these reasons, putting the set-up in the global shell set-up is not recommended. These scripts are very light-weight and facilitate easy switching from one version set to another. 