# Download

PyPoE is a datamining software, written in python by omegak2, thus read this first

http://omegak2.net/poe/PyPoE/installation.html

However, if you use fork, you can just download the whole code using web browser: download the zip option

![](https://cdn.discordapp.com/attachments/873795367550992414/896593294870601747/unknown.png)

Alternatively you can always use

`git clone https://github.com/Project-Path-of-Exile-Wiki/PyPoE.git`

to download so that you can use git again to pull the file from the web again if there is any update.

# Installation

After you have placed the pypoe in the folder you want, navigate to the folder that contains setup.py

and then type

`pip install -e`

alternatively

`pip install -e .[full]`

You can choose to run the command as admin or normal user, in which as admin the setup script will place file inside root, such as C:\Program Files\Python39\Scripts

however, the ui part is under rework since POE 3.11 so that you may not need it. And depends on which fork (or the original version), you may be asked to have specific version of pyside2, edit the setup.py to skip it

# Setup

After the installation, you need to setup the out_dir and temp_dir

`pypoe_exporter config set out_dir "C:\pypoe\out1" pypoe_exporter config set temp_dir "C:\pypoe\temp1"`

Above folder is only an example, you can specify whatever folder you like

You can view the setting via

`pypoe_exporter config print_all`

The script should detect the ggpk automatically

After setting the folder locations, run

`pypoe_exporter setup perform`

And then the pypoe exporter should be ready to go


***
_Credit [@markliu06](https://github.com/markliu06/)_