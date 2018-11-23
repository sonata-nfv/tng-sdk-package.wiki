## Library

This library implements a custom Python logger to produce logs in the 5GTANGO JSON format as described [here](https://github.com/sonata-nfv/tng-gtk-utils).

Its implementation was discussed in [issue #128](https://github.com/sonata-nfv/tng-sdk-package/issues/128) and [issue #69](https://github.com/sonata-nfv/tng-slice-mngr/issues/69).

You can find the code in this file: https://github.com/sonata-nfv/tng-sdk-package/blob/master/src/tngsdk/package/logger.py

## Usage
### Initialize logger:

```python
import logging
from logger import TangoLogger

LOG = TangoLogger.getLogger("logger_name", log_level=logging.INFO, log_json=True)
````

* `name`: Name of the logger, e.g., `__name__`
* `log_level`: The loglevel to be used (Python default logging levels)
* `log_json`: Boolean indicating if you want to have normal log outputs or the 5GTANGO JSON format logs.

### Use logger:

The beauty of this implementation is that the logger can be used in the same way the normal Python logging is used.

Example:

```python
LOG.warning("this is a test message")
````

If JSON logging is enabled, the custom log handler automatically produces something like this:

```json
{
        "type":"W",
        "time_elapsed":"",
        "operation":"setup_logging",
        "status":"",
        "message":"this is a test message",
        "component":"tango.tngsdk.package",
        "processName":"MainProcess",
        "threadName":"MainThread",
        "start_stop":"",
        "lineno":73,
        "timestamp":"2018-11-15 19:25:49.348161 UTC"
    }
```

On top of this you can specify extra fields to add/overwrite the fields of the JSON output format by using the logger like this:

```python
LOG.warning("this is a test message", extra={"start_stop": "START", "status": "201"})
```