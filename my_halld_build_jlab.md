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