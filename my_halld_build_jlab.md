Script location at JLab: ```/group/halld/Software/build_scripts/my_halld_build_jlab```

Usage message:
```
my_halld_build_jlab [-h] [-x filename] [-n nthreads] [package_1] [package_2] ...

where:
    -h        show this help text
    -x        set name of version set XML file
              (default: /group/halld/www/halldweb/html/dist/version_jlab.xml)
    -n        set number of threads to use in builds (default: 1)
    -k        keep potentially inconsistent packages in environment
              (default: remove them from the environment)
    package_n package name, choose from:
                  hdds
                  sim-recon
                  halld_recon
                  halld_sim
                  hdgeant4
                  gluex_root_analysis
              if no package name supplied all except sim-recon will be built
```
Examples

1. Build all GlueX packages (hdds, halld_recon, halld_sim, hdgeant4, and gluex_root_analysis):
```
my_halld_build_jlab
```
2. Build halld_recon only, using hdds from the default global build:
```
my_halld_build_jlab halld_recon
```
3. Build halld_recon, halld_sim, and hdgeant4, use hdds from the global build defined in version_3.1_jlab.xml:
```
DIST=group/halld/www/halldweb/html/dist
my_halld_build_jlab -x $DIST/version_3.1_jlab.xml halld_recon halld_sim hdgeant4
```
4. Build halld_sim, using halld_recon from the default global build, using 4 threads:
```
my_halld_build_jlab -n 4 halld_sim
```
5. Build halld_recon, using hdds from the default global build, and retaining environment set-up of halld_sim, hdgeant4, and gluex_root_analysis from the default global build even though the latter three were built against a different version of halld_recon
```
my_halld_build_jlab -k halld_recon
```