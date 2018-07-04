

## Example: Locally unpackaging a 5GTANGO package

```sh
# trigger packager and specify output folder
tng-pkg -u misc/5gtango-ns-package-example.tgo -o myworkspace/

# output
2018-07-04 13:58:41 [INFO] [tngprj.py] tng-prj-be: Initialized TangoProjectFilesystemBackend(myworkspace/)
2018-07-04 13:58:41 [INFO] [packager.py] Packager created: TangoPackager(8f04c02d-84de-42d3-8f22-1cd501410386)
2018-07-04 13:58:41 [INFO] [tngprj.py] tng-prj-be: Created 5GTANGO SDK project: myworkspace/5gtango-ns-package-example
2018-07-04 13:58:41 [INFO] [packager.py] Packager done (0.1243s): TangoPackager(8f04c02d-84de-42d3-8f22-1cd501410386) error: None
===============================================================================
U N P A C K A G I N G   R E P O R T
===============================================================================
Unpackaged:  misc/5gtango-ns-package-example.tgo
Project:     eu.5gtango.ns-package-example.0.1
Artifacts:   6
Output:      myworkspace/5gtango-ns-package-example
Error:       None
Result:      Success.
===============================================================================

# result
tree myworkspace/
myworkspace/
└── 5gtango-ns-package-example
    ├── dependencies
    ├── deployment
    ├── project.yml
    └── sources
        ├── Definitions
        │   ├── mynsd.yaml
        │   └── myvnfd.yaml
        ├── Icons
        │   └── upb_logo.png
        ├── Images
        │   └── mycloudimage.ref
        ├── Licenses
        │   └── LICENSE
        └── Scripts
            └── cloud.init
```