# TangoPackager Module

The documentation of the `TangoPackager` plugin that can handle the 5GTANGO package format.

## Unpackaging Procedure

1. Extract ZIP file to a temporary working folder
1. Collect all information about the package
    1. Validate `NAPD.yaml` against its schema (if available)
    1. Order of information gathering: `TOSCA.meta` overwritten by `ETSI manifest (e.g.g mynsd.mf)` overwritten by `NAPD.yaml`. This means that information in the `NAPD.yaml` has the highest priority and redundant information is overwritten by the content of the `NAPD.yaml`.
    1. Assert that a minimum set of meatdata is available. If not: Abort with malformed pkg error.
1. Validate checksums (if enabled: abort on missmatch, if disabled: warn on missmatch)
1. Call storage backend for all artifacts that should be returned
    1. Local storage backend will copy the files to `args.output`
    1.  Catalogue backend will upload the files
1. Generate result information (e.g. metadate containing links to artifacts)

## Packaging Procedure

1. find and load project.yml
1. create NAPDR for the new package
1. create a tmp. working directory
1. generate package directory tree
1. copy project files and artifacts to temp filder
1. generate/write NAPD
1. generate/write ETSI MF
1. generate/write TOSCA meta data
1. zip and write package