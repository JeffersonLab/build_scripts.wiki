Usage message:
```
usage: my_halld_update.py [-h] [-x XML] [-n NTHREADS]
                          [inputPackages [inputPackages ...]]

positional arguments:
  inputPackages         list of packages to update

optional arguments:
  -h, --help            show this help message and exit
  -x XML, --xml XML     version set xml file name (default: version.xml)
  -n NTHREADS, --nthreads NTHREADS
                        number of threads to use in rebuild (default: 1)
```
Examples

1. Update all private packages as identified by version.xml in the current working directory. Private packages contain a "home" attribute:
```
my_halld_update.py
```
2. Update halld_sim only:
```
my_halld_update.py halld_sim
```
3. Update all private packages as identified by /home/user/project/version_special.xml:
```
my_halld_update.py -x /home/user/project/version_special.xml
```
