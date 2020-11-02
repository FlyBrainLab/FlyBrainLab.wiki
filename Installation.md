# Installation

The latest installation instructions for the whole FlyBrainLab installation are always presented [here.](https://github.com/FlyBrainLab/FlyBrainLab/blob/master/README.md)

## Adding New Servers

### Server Setup with the Frontend
In the frontend, there is a button that allows you to add new servers that you can connect to. You can access the menu by following the image below:
![](https://github.com/FlyBrainLab/Tutorials/blob/master/tutorials/getting_started/images/setup_servera.png)
The UI should then look like this:
![](https://github.com/FlyBrainLab/Tutorials/blob/master/tutorials/getting_started/images/setup_serverb.png)
For more details on how to fill the various fields, read the subsection below.

### Manual Server Setup
The UI for server setup shown in the previous section visualizes a JSON Schema (see section below).

To add a new server to the list, you can either:
1) Use the UI to add a new entry and populate the fields according to the schema,
2) Use the JupyterLab's settings UI to specify the new entry as a dictionary.
![](https://github.com/FlyBrainLab/Tutorials/blob/master/tutorials/getting_started/images/setup_serverc.png)

### Server Setup Schema
The JSON Schema for the server setup is specified in [plugin.json here](https://github.com/FlyBrainLab/NeuroMynerva/blob/master/schema/plugin.json#L118). 

|Property | type | required | description|
| ------- | ---- | -------- | ---------- |
| `NAME` | string | yes | Name of the server |
| `AUTH.ssl` | boolean | yes | Whether to connect over ssl|
| `AUTH.authentication` | boolean | yes | Whether to authenticate |
| `AUTH.cert` | string | no | |
| `AUTH.key` | string | no | |
| `AUTH.chain-cert` | string | no | |
| `AUTH.ca_cert_file` | string | no | |
| `AUTH.intermediate_cert_file` | string | no| |
| `USER.user` | string | yes| Username to use in the connection attempt |
| `USER.secret`| string | yes | Password associated with the `user` |
| `SERVER.IP` | string | yes | URL of the crossbar processor to connect to |
| `SERVER.dataset` | array<string> | yes | Dataset names to connect to in the server backend |
| `SERVER.realm` | string | yes | Crossbar realm, `realm1` should be the value for most cases |
| `DEBUG.debug` | boolean | no | |
