Welcome to the `tng-sdk-package` documentation wiki. This component is used to package and unpackage 5GTANGO network service, VNF, and test packages.

## Official Package Format Specification

The official 5GTANGO package format specification can be found on [this](https://github.com/sonata-nfv/tng-schema/wiki/PkgSpec_LATEST)  `tng-schema` wiki page.

The packager is a modular component that can be extended to support different packager plugins, e.g., to support different package formats as well as different storage backends, e.g., storage backends that automatically push unpacked artifacts to a catalog. Details about the different components and configurations are given in the following.

---
## Contents

* [API documentation](https://github.com/sonata-nfv/tng-sdk-package/wiki/APIs)
* [Configuration parameters](https://github.com/sonata-nfv/tng-sdk-package/wiki/Configuration)
* Packager plugins
    * [5GTANGO packager](https://github.com/sonata-nfv/tng-sdk-package/wiki/PackagerPlugins:-TangoPackager)
* Storage Backends
    * [5GTANGO catalog backend](https://github.com/sonata-nfv/tng-sdk-package/wiki/StorageBackend:-TangoCatalogBackend)
    * [5GTANGO local file system project backend](https://github.com/sonata-nfv/tng-sdk-package/wiki/StorageBackend:-TangoProjectFilesystemBackend)
    * [OpenSource MANO (OSM) northbound interface backend](https://github.com/sonata-nfv/tng-sdk-package/wiki/StorageBackend:-OsmNbiBackend)
* Other features
    * [Automated Subfolder Packaging](https://github.com/sonata-nfv/tng-sdk-package/wiki/Automated-Subfolder-Compression)

* Examples
    * [Creating a 5GTANGO package](https://github.com/sonata-nfv/tng-sdk-package/wiki/Example:-Creating-a-package)
    * [Creating a native OSM package](https://github.com/sonata-nfv/tng-sdk-package/wiki/Creating-OSM-Packages)
    * [Creating a native ONAP package (experimental)](https://github.com/sonata-nfv/tng-sdk-package/wiki/Creating-ONAP-Packages)

---
## Lead Developers

The following lead developers are responsible for this repository and have admin rights. They can, for example, merge pull requests.

- Manuel Peuster ([@mpeuster](https://github.com/mpeuster))
- Stefan Schneider ([@StefanUPB](https://github.com/StefanUPB))