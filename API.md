It's possible to let the daemon start an API server what will listen on the given IP and port. The configuration file contains several key/values to configure the API server.

## Protocol
The API server communicates with any client using the WebSocket<!-- insert a link? --> protocol.

## Configuration (Server)
Open the configuration file<!-- where? -->. You'll find these entries (by default):

```
# Specifies if an API server should be automatically started when the daemon starts
# valid options: true/false <!-- would remove the following sentence: -->(if an invalid option is specified, the API server won't start!)
api_server=false

# Specifies the API server port to query the daemon for information
# Port range: 2-65535 <!-- is this ok to start from 2? Should the user choose something that is not in the system range? -->
# Default port: 5555
api_server_port=5555
```

To enable the API server on each `dapsenv daemon` call, set the option `api_server` to `true`. When this is done, `dapsenv daemon` starts an API server, that listens on the port specified in the `api_server_port` key.

The `api_server_port` can be changed to any valid port.

**NOTE: If you'd like to connect to the API server from a different computer, you need to allow incoming TCP connections to that port.**

## Configuration (Client)
Inside the configuration file<!-- which/where? -->, you find the following entries:

```
# Default IP address for client. Will be used for actions like `status` or `trigger-build`
api_client_default_ip=127.0.0.1

# Default port for client. Will be used for actions like `status` or `trigger-build`
api_client_default_port=5555
```

As already described in the configuration file, these settings set default values for some commands. All client commands supports the `--ip` and `--port` options to override the settings coming from the configuration file.

## Implemented Client Functions
To communicate with an API server, `dapsenv` has some commands implemented.

**Note: It's not required to provide the `--ip` or `--port` options. When omitted, the default values from the configuration file are taken.**

**1.** Retrieve Status
The `status` command returns some useful information about what the daemon is actually doing.
```
dapsenv status --ip [API_SERVER_IP] --port [API_SERVER_PORT]
```

**2.** Trigger Build Requests
Build requests can be triggerd by using the `trigger-build` subcommand. The subcommand requires at least one DC file. The given DC files are being built in the `dapsenv` daemon environment.
```
dapsenv trigger-build --ip [API_SERVER_IP] --port [API_SERVER_PORT] DC_FILES [DC_FILES...]
```