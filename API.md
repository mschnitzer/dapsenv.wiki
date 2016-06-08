It's possible to let the Daemon start an API server what will listen on the given IP and Port. In the configuration file are several properties to configure the API server.

## Configuration
Open the configuration file, what gets read on each `dapsenv` call. You'll find these entries (by default):
```
# Specifies if a API server should be automatically started when the daemon starts
# valid options: true/false (if an invalid option is specified, the API server won't be started!)
api_server=false

# Specifies the API server port to query the daemon for information
# Port range: 2-65535
# Default port: 5555
api_server_port=5555
```

To enable the API server on each `dapsenv daemon` call, you have to set the value `false` of `api_server` to `true`. When this is done, `dapsenv daemon` will start in a separate thread an API server, what will listen on the port what is specified in `api_server_port`.

The `api_server_port` can be changed to a valid port.

**NOTE: If you'd like to connect to the API server from a different computer, you maybe need to allow incoming TCP connections to that port.**