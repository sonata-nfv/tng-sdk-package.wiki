# Creating ONAP Packages

1. Create an Onap-project or use [the example](https://github.com/sonata-nfv/tng-sdk-package/tree/master/misc/mixed-ns-project) 
2. Package the project
```sh
tng-sdk-package --format eu.lf.onap -p misc/mixed-ns-project

# output
===============================================================================
P A C K A G I N G   R E P O R T
===============================================================================
Packaged:    misc/mixed-ns-project
Project:     eu.5gtango.mixed-ns-package-example.0.1
Artifacts:   11
Output:      eu.5gtango.mixed-ns-package-example.0.1
Error:       None
Result:      Success.
===============================================================================
```
As output a folder will be created with the packages within.

Which files are added to a package depends on type and tags set in the project.yml. For each file of type application/vnd.onap.nsd a network service package will be created (there is no ns concept in onap yet, so it will just be almost the same package but with slightly different etsi_manifest.mf) and for each file of type application/vnd.onap.vnfd a vnf-package. Files tagged with lf.onap will be added to all packages into the Artifacts folder, if you do not specify another directory with the tag "onap-target:<path/to/folder>".