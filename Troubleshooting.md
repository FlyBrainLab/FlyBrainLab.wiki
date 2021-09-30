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

#### Windows: Issue with Copy-Pasting the Linux/macOS/Windows Installation Script

You will need to remove the backslashes on Windows, for example as:

```bash
conda create -n mynewflybrainlab python=3.7 -y
conda activate flybrainlab
python -m pip install git+https://github.com/mkturkcan/autobahn-sync.git git+https://github.com/FlyBrainLab/Neuroballad.git git+https://github.com/palash1992/GEM.git git+https://github.com/mkturkcan/nxcontrol flybrainlab[full] neuromynerva
```

## Usage Issues

#### ContextualVersionConflict Error

Make sure that the error refers to packages in your FlyBrainLab environment (the paths should look like miniconda3/envs/flybrainlab/bin/python i.e. they should contain a reference to FlyBrainLab or the custom environment name you used if you used one). You can create a new environment with a new name and follow FlyBrainLab installation instructions, for example with
```bash
conda create -n mynewflybrainlab python=3.7 -y
conda activate mynewflybrainlab 
# For Windows, use `activate mynewflybrainlab` instead
python -m pip install git+https://github.com/mkturkcan/autobahn-sync.git \
                      git+https://github.com/FlyBrainLab/Neuroballad.git \
                      git+https://github.com/palash1992/GEM.git \
                      git+https://github.com/mkturkcan/nxcontrol \
                      flybrainlab\[full\] \
                      neuromynerva
```

, or remove your existing environment by typing
```bash
conda remove --name flybrainlab --all
```
on your command line.

## Ask Us Questions

Do you have any questions that are not addressed yet? Feel free to [join our gitter and ask us questions](https://gitter.im/FlyBrainLab/community), or create GitHub issues at https://github.com/FlyBrainLab/NeuroMynerva/issues (for our frontend), https://github.com/FlyBrainLab/fblclient/issues (for our backend), or https://github.com/FlyBrainLab/flybrainlab/issues (general).