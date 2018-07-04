
```sh
# terminal 1 (run tng-sdk-package service)
tng-package -s

# terminal 2 (callback dummy)
python misc/callback_mock.py

# terminal 3 (client)
# unpack valid package
curl -X POST -v -H "Content-Type: multipart/form-data" \
    -F callback_url="http://127.0.0.1:8000/api/v1/packages/on-change" \
    -F package="@misc/5gtango-ns-package-example.tgo" \
    http://127.0.0.1:5099/api/v1/packages

# unpack invalid package
curl -X POST -v -H "Content-Type: multipart/form-data" \
    -F callback_url="http://127.0.0.1:8000/api/v1/packages/on-change" \
    -F package="@misc/5gtango-ns-package-example-malformed.tgo" \
    http://127.0.0.1:5099/api/v1/packages
    
# unpack package w. bad checksum
curl -X POST -v -H "Content-Type: multipart/form-data" \
    -F callback_url="http://127.0.0.1:8000/api/v1/packages/on-change" \
    -F package="@misc/5gtango-ns-package-example-bad-checksum.tgo" \
    http://127.0.0.1:5099/api/v1/packages
    
# get status of all known packageing processes
curl -X GET http://127.0.0.1:5099/api/v1/packages/status

# get status of specific packageing process
curl -X GET http://127.0.0.1:5099/api/v1/packages/status/<packager_process_uuid>
```