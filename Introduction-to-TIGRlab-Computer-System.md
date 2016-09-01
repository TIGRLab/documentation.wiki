Here are a few introductory notes for new members to the lab. 

## Getting started TODO list: 
- [ ] Request access to the kimel-lab mailing list: send an email to kimel-lab-join@info2.camh.net
- [ ] Get an account set up on the kimel lab network
- [ ] Create a [github account](http://github.com) and send your username to tigrlab@camh.ca
- [ ] Read through the rest of this page and this wiki! Once you have your github account, you may add/edit pages (please do!)

## Issue Tracker

File any issues you have with the system/software/data here: http://github.com/TIGRLab/admin/issues  

## File System

Useful folders on the File System:
  + `/projects`: Shared folder that is backed up nightly and keeps a month’s back up log. Put your important code/data here. 
  + `/scratch`: Shared folder with no back up. This is a good place for working files that can easily be regenerated. Once you know your work is good enough to backup, move it to `/projects`
  + `/archive/data-2.0`: Contains data from past and current studies collected at CAMH.
    + See [Data Organization](https://github.com/TIGRLab/documentation/wiki/Data-Organization) and [Data Naming](https://github.com/TIGRLab/documentation/wiki/Data-Naming) for information on how the data is organized (in great detail!). 
  + `/archive/publications`: Contains a copy of the fully-analyzed data used in a publication.
  + `/external`: Contains data from publicly-available datasets.
  + `/home/${USERNAME}`: Your home folder, which is **unique on each machine**. See below for more information.

### Home Folder

While most files you will use in `/projects` or `/scratch` are shared between machines, the `/home` folders on each machine local. This means **anything in your home folder on machine X will not be available on machine Y**. Your code, data, writing, and figures should therefore be kept in `/projects`, `/scratch`, etc. This is particularly important for the queue, because when your job is sent to another node of the cluster, it won't be able to see any of the files **you** can see in your home folder!

This means you will need to manage two things (aside from any other configuration things you are interested in):

**.bashrc**

This file contains your custom module loads, shortcuts, and paths that you have manually defined. They could be copied between machines manually, or symlinked to a 'master' `.bashrc` you put in `/projects/${USER}/`:

    rm ~/.bashrc
    ln -s ~/.bashrc /projects/${USER}/.bashrc

Note that if you symlink it to `/projects` and the network goes down, you won't be able to log in any longer.

**.ssh/**

This folder controls your remote access. Your old `.ssh/` file is now in `/home` on kimsrv, which is now the master `.ssh/` folder. This will be rsynced across machines automatically. Therefore, to change your `.ssh/` folder, modify the one found on kimsrv.

### Tutorial for Unix and Linux operating system basics
www.ee.surrey.ac.uk/Teaching/Unix/ 

### Useful commands for the terminal

1. `module available`: Check what modules are available.
2. `module load` or `module unload`: Load or unload the module that needs to be used. 
3. `module list`: Show the modules that are currently loaded.
4. `which`: Shows the full path of shell commands. E.g. `which ls` 
5. `<command> --help`: Provides a description of the usage and function of a command. E.g. `ls --help`

### Printing authentication

All printing should be done on `km-bizhub-361`, outside of room 101.

When you print, a dialogue will ask you for your credentials. These will be the credentials you use to log into the CAMH official system, i.e., the windows computers. Your username should start with 'camh\', i.e.:

    camh\joseph_viviano
