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
For adding new servers, take a look at [plugin.json here](https://github.com/FlyBrainLab/NeuroMynerva/blob/master/schema/plugin.json#L118). You can add your server as a new entry to the list of dictionaries and fill in the various connection details. Depending on your server settings, you will want to change "IP" (url of the processor to connect to), "dataset" (the database name to connect to in the server backend), "user" (username to use in the connection attempt) and "secret" (the password associated with the "user").
