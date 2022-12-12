# Introduction
PyPoE is datamining software written in Python by omegak2. You can refer to the original installation documentation at http://omegak2.net/poe/PyPoE/installation.html

# Pre-requisites
Have a recent version of [Python](https://www.python.org/downloads/) installed. As of writing this, 3.9.2 is working well with PyPoE.  
Install [git](https://git-scm.com/downloads).  
Have a basic understanding of git - enough to be able to switch branches, and more if you want to contribute and make pull requests later.  
This guide is for Windows. If you are on a Linux distro, many steps will be similar, but you'll have a different process for installing `libooz` and `magick`. If you have issues, we can probably help you out in the discord.

# Download PyPoE
Create a new folder to house this repository, for example `wiki_PyPoE`

To download this fork of PyPoE, you can use git to clone the repository by going to your desired parent directory and running 

`git clone https://github.com/Project-Path-of-Exile-Wiki/PyPoE.git` 

from the git bash (or another terminal that has git available to it).  
Then you can later update PyPoE by pulling updates from this repository.

Alternatively, you can download the whole code base using a web browser with the Download ZIP option.  
This is not recommended.

![](https://i.imgur.com/IWIxlgt.png)

***
 

# Installation

Now, from the directory you created to house the repository (our example was `wiki_PyPoE`), create a [python virtual environment](https://docs.python.org/3/library/venv.html) (venv) to install PyPoE in. Later, when you want to use PyPoE, you'll activate the venv and run PyPoE. To create a venv in the current directory, run

`python3 -m venv .`

and then activate it with 

`./Scripts/activate`

After you have created the venv, in your terminal, navigate to the folder that contains setup.py. It should be in the `PyPoE` that was created upon cloning the repository.

Now install PyPoE. We recommend doing the full install of the command line interface via

`pip install -e .[cli-full]`

but

`pip install -e`

is another option.


If you're not using a venv, you can choose to run the command as admin or normal user, in which as admin the setup script will place file inside root, such as C:\Program Files\Python39\Scripts

The ui part is under rework since Path of Exile 3.11 so that you may not need it.

This pypoe fork does not requires specific version of pyside2 package. You may be edit the setup.py to skip it for other fork (and OmegaK2's version)

For image exporting, PyPoE expects the [process-image utility](https://github.com/zao/poe-utils/releases) to be callable.  
For map icon exporting, you will need to have [magick](https://imagemagick.org/) installed such that the `convert` and `composite` commands function.  
For general ggpk processing, it expects libooz.dll to be in the path, but ooz.exe will also work (and generate a ton of extra output). You can try to compile these yourself from the [source](https://github.com/zao/ooz) or ask for help in discord to get these.  
If you created a venv, you can place the executables in the `Scripts` folder and you should be set.

# Setup

After the installation, you need to setup the out_dir and temp_dir

`pypoe_exporter config set out_dir "C:\pypoe\out1"`

`pypoe_exporter config set temp_dir "C:\pypoe\temp1"`

Above folder is only an example, you can specify whatever folder you like

You can view the setting via

`pypoe_exporter config print_all`

The script should detect the ggpk / Steam version automatically.  
If you're struggling with Steam version detection, this may help:
> The file structure of a Steam installation and a Standalone installation is identical, the only difference is that the Steam version has the files loose instead of in a GGPK.
> PyPoE's wiki exporter tool already handles this fine despite the config parameter being called `ggpk_path` if you point it to the parent directory of `Bundles2`.
> As for the graphical viewer it may assume more about the source path but that's been a bit rotten for other reasons.  
\- zao May 12, 2022

After setting the folder locations, run

`pypoe_exporter setup perform`

And then the pypoe exporter should be ready to go


***
_Credit [@markliu06](https://github.com/markliu06/)_