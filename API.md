It's possible to let the Daemon start an API server what will listen on the given IP and Port. In the configuration file are several properties to configure the API server.

## Protocol
The API server is using the WebSocket protocol to transfer data over network.

## Configuration (Server)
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

To enable the API server on each `dapsenv daemon` call, you have to set the value `false` of `api_server` to `true`. When this is done, `dapsenv daemon` will start an API server, what will listen on the port what is specified in `api_server_port`.

The `api_server_port` can be changed to a valid port.

**NOTE: If you'd like to connect to the API server from a different computer, you maybe need to allow incoming TCP connections to that port.**

## Configuration (Client)
Inside the configuration file, you find the following entries:
```
# Sets the default IP address for client. Will be used for actions like `status` or `trigger-build`
api_client_default_ip=127.0.0.1

# Sets the default port for client. Will be used for actions like `status` or `trigger-build`
api_client_default_port=5555
```

As already described in the configuration file, these settings set default values for some commands. All client client commands have `--ip` and `--port` option to override the settings from the configuration file.

## Implemented Client Functions
To communicate with an API server, `dapsenv` has some commands implemented.

**Note: It's not required to provide the `--ip` or `--port` option. These options are optional, since these options have a default value and can be set inside the configuration file.**

**1.** Retrieve Status
The `status` command returns some useful information about what the Daemon is actually doing.
```
dapsenv stauts --ip [API_SERVER_IP] --port [API_SERVER_PORT]
```

**2.** Trigger Build Requests
Build requests can be triggerd by using `trigger-build` command. The command requires to get at least one DC-File what should be built in the `dapsenv` daemon environment.
```
dapsenv trigger-build --ip [API_SERVER_IP] --port [API_SERVER_PORT] DC_FILES [DC_FILES...]
```