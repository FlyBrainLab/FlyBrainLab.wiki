# Troubleshooting

## Installation Issues

#### I get the following Error: ModuleNotFoundError: No module named [package name]

If you encounter this issue, you are missing a dependency needed for FlyBrainLab. The solution is to run, in your terminal, 
```bash
pip install [package name]
```
where you replace "[package name]" with the name of the package missing. If you encounter an issue like this, contact us so that we can fix our installation scripts! Look at the **Ask Us Questions** section below for how to contact us.

#### conda Commands are not found

Make sure that you are using the correct terminal. In Windows, you want to search for the "Anaconda Prompt" application using the search button in the start bar, which will be able to execute conda commands. In Windows, we would suggest using [Cmder](https://cmder.net/)and following the instructions at https://stackoverflow.com/questions/54959918/anaconda-python-cmder-integration-on-windows-10 to have a nice terminal.

#### Errors occurred when using the installation script

Please try running the content of the installation script line by line in command line.

## Ask Us Questions

Do you have any questions that are not addressed yet? Feel free to [join our gitter and ask us questions](https://gitter.im/FlyBrainLab/community), or create GitHub issues at https://github.com/FlyBrainLab/NeuroMynerva/issues (for our frontend), https://github.com/FlyBrainLab/fblclient/issues (for our backend), or https://github.com/FlyBrainLab/flybrainlab/issues (general).