# Installation

The latest installation instructions for the whole FlyBrainLab platform are available [here.](https://github.com/FlyBrainLab/FlyBrainLab/blob/master/README.md)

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

|Property | type | required | default |description|
| ------- | ---- | -------- |  ------- | ---------- |
| `NAME` | string | yes | |Name of the server |
| `AUTH.ssl` | boolean | yes | |Whether to connect over ssl|
| `AUTH.authentication` | boolean | yes | |Whether to authenticate |
| `AUTH.cert` | string | no | ||
| `AUTH.key` | string | no | ||
| `AUTH.chain-cert` | string | no || |
| `AUTH.ca_cert_file` | string | no || |
| `AUTH.intermediate_cert_file` | string | no|| |
| `USER.user` | string | yes|| Username to use in the connection attempt |
| `USER.secret`| string | yes || Password associated with the `user` |
| `SERVER.IP` | string | yes || URL of the crossbar processor to connect to |
| `SERVER.dataset` | array<string> | yes| | Dataset names to connect to in the server backend |
| `SERVER.realm` | string | yes || Crossbar realm, `realm1` should be the value for most cases |
| `DEBUG.debug` | boolean | no || |
| `PRESETS.preset` | `""` / `larva(l1em)` / `adult(flycircuit)` / `adult(hemibrain)` | yes| |  If the preset is one of the three options (other than empty string), then the visualization settings for Neu3D widget will be used as according to [presets](https://github.com/FlyBrainLab/NeuroMynerva/blob/master/src/widgets/neu3d-widget/presets.ts). Otherwise, manual settings are used, see below.|
| `PRESETS.neu3dSettings.resetPosition.x` | number | no | 0|  x coordinate of reset position of Neu3DWidget |
| `PRESETS.neu3dSettings.resetPosition.y` | number | no | 0| y coordinate of reset position of Neu3DWidget |
| `PRESETS.neu3dSettings.resetPosition.z` | number | no | 0| z coordinate of reset position of Neu3DWidget|
| `PRESETS.neu3dSettings.upVector.x` | number | no |  0| x coordinate of vector indicating up direction in Neu3DWidget|
| `PRESETS.neu3dSettings.upVector.y` | number | no |  1| y coordinate of vector indicating up direction in Neu3DWidget|
| `PRESETS.neu3dSettings.upVector.z` | number | no |  0| z coordinate of vector indicating up direction in Neu3DWidget|
| `PRESETS.neu3dSettings.cameraTarget.x` | number | no | 0| x coordinate of location where camera points to in Neu3DWidget|
| `PRESETS.neu3dSettings.cameraTarget.y` | number | no | 0| y coordinate of location where camera points to in Neu3DWidget|
| `PRESETS.neu3dSettings.cameraTarget.z` | number | no | 0| z coordinate of location where camera points to in Neu3DWidget|

