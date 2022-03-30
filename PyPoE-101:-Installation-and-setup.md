# Download

PyPoE is a datamining software, written in python by omegak2, thus read this first

http://omegak2.net/poe/PyPoE/installation.html

However, if you use fork, you can just download the whole code using web browser: download the zip option

![](https://i.imgur.com/IWIxlgt.png)

Alternatively you can always use

`git clone https://github.com/Project-Path-of-Exile-Wiki/PyPoE.git`

in your console of your choice (Windows Terminal, etc)

to download so that you can use git again to pull the file from the web again if there is any update.

Note that this repository has specific branch for the release, so that the you need to use git command to switch to right branch you needed


***
 

Before installation, you need Python. You can download the latest Python 3.X here: https://www.python.org/

The latest Python 3.11 is not tested, but pypoe works with 3.9 and probably older Python versions

# Installation

After you have placed the pypoe in the folder you want, navigate to the folder that contains setup.py, or use this command right after the above git command

`cd pypoe`

You should then create a [python virtual environment](https://docs.python.org/3/library/venv.html) (venv) to install PyPoE in and to later run it from. To do this, creating a venv in the current directory run

`python3 -m venv .`

and then activate it with 

`./scripts/activate`

Now install PyPoE. We recommend doing the full install via

`pip install -e .[full]`

but

`pip install -e`

is another option.


If you're not using a venv, you can choose to run the command as admin or normal user, in which as admin the setup script will place file inside root, such as C:\Program Files\Python39\Scripts

The ui part is under rework since Path of Exile 3.11 so that you may not need it.

This pypoe fork does not requires specific version of pyside2 package. You may be edit the setup.py to skip it for other fork (and OmegaK2's version)

For image exporting, PyPoE expects the [process-image utility](https://github.com/zao/poe-utils/releases) to be callable.  
For map icon exporting, you will need to have magick installed such that the `convert` and `composite` commands function.  
For general ggpk processing, it expects libooz.dll to be in the path, but ooz.exe will also work (and generate a ton of extra output). You can try to compile these yourself from the [source](https://github.com/zao/ooz) or ask for help getting these.  
If you created a venv, you can place the executables in the `scripts` folder and you should be set.

# Setup

After the installation, you need to setup the out_dir and temp_dir

`pypoe_exporter config set out_dir "C:\pypoe\out1"`

` pypoe_exporter config set temp_dir "C:\pypoe\temp1"`

Above folder is only an example, you can specify whatever folder you like

You can view the setting via

`pypoe_exporter config print_all`

The script should detect the ggpk / Steam version automatically

After setting the folder locations, run

`pypoe_exporter setup perform`

And then the pypoe exporter should be ready to go


***
_Credit [@markliu06](https://github.com/markliu06/)_