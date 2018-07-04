Welcome to the `tng-sdk-package` documentation wiki. This component is used to package and unpackage 5GTANGO network service, VNF, and test packages.

## Official Package Format Specification

The official 5GTANGO package format specification can be found on [this](https://github.com/sonata-nfv/tng-schema/wiki/PkgSpec_LATEST)  `tng-schema` wiki page.

The packager is a modular component that can be extended to support different packager plugins, e.g., to support different package formats as well as different storage backends, e.g., storage backends that automatically push unpacked artifacts to a catalog. Details about the different components and configurations are given in the following.

---
## Contents

* [API documentation]()
* [Configuration parameters]()
* Packager plugins
    * [5GTANGO packager]()
* Storage Backends
    * [5GTANGO catalog backend]()
    * [5GTANGO local file system project backend]()
    * [OpenSource MANO (OSM) northbound interface backend]()

---
## Lead Developers

The following lead developers are responsible for this repository and have admin rights. They can, for example, merge pull requests.

- Manuel Peuster ([@mpeuster](https://github.com/mpeuster))
- Stefan Schneider ([@StefanUPB](https://github.com/StefanUPB))
