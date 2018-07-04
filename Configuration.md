This page documents the configuration options for `tng-sdk-package`.

## Environment Variables

| Name | Default | Comment |
|---|---|---|
|`CATALOGUE_URL`|`http://tng-cat:4011/catalogues/api/v2`| URL to the catalogue enpoint to which package contents are uploaded |
|`STORE_SKIP`| `False` | Disables uploading of artifacts after unpackaging |
|`STORE_BACKEND`| `TangoCatalogBackend` | Storage backend to be used during unpackaging. Available: `TangoCatalogBackend`, `TangoProjectFilesystemBackend`, `OsmNbiBackend` |