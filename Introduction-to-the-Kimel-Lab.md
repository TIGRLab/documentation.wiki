Here are a few introductory notes for new members to the lab. 

## Getting started TODO list: 
- [ ] Request access to the kimel-lab mailing list: send an email to kimel-lab-join@info2.camh.net
- [ ] Get an account set up on the kimel lab network
- [ ] Create a [github account](http://github.com) and send your username to Jon/Joseph
- [ ] Read through the rest of this page and this wiki! Once you have your github account, you may add/edit pages (please do!)

## Github repository

File any issues you have with the system/software/data here: http://github.com/TIGRLab/admin/issues  

## Lab File System

Useful folders on the File System:
  + `/projects`: Shared folder that is backed up nightly and keeps a month’s back up log. Put your important code/data here. 
  + `/scratch`: Shared folder with no back up. This is a good place for working files that can easily be regenerated. Once you know your work is good enough to backup, move it to `/projects`
  + `/archive/data-2.0`: Contains data from past and current studies.
  + Every study in the archive has the following folders and information. Here I have used the RTMSWM study as an example (`/archive/data-2.0/RTMSWM` folder):
    1.	`qc/`: contains pdf files with information for quality control (including BOLD contrast, head motion, signal-to-fluctuation-noise ratio (SFNR), fMRI slice/TR abnormalities).
    2. 	`metadata/`: 
        + `checklist.csv`: contains the names of files and the person who checked them for quality control.
        + `blacklist.csv`: brain scans that had problems were removed from the study folder and their file names have been stored in this csv. To retrieve any of those files, contact Jon Pipitone.
        + `scans.csv`: contains a mapping of the source name assigned at the time of scan acquisition with the naming convention used in the lab. 
    3.	`data/`:
        + `dicom/`: contains the dicom files with the lab [[Data Naming Convention]]
        + `zips/`: contains the dicom files with the original scan names.
        + `freesurfer/`: Contains the freesurfer subject folders for each subject.
        + `RESOURCES/`: contains Technotes.pdf - please refer to these notes to read about any issues encountered during scan acquisition.
    4. `README.md`: A description of the study.

### Tutorial for Unix and Linux operating system basics
www.ee.surrey.ac.uk/Teaching/Unix/ 

### Useful commands for the terminal

1. `module available`: Check what modules are available.
2. `module load` or `module unload`: Load or unload the module that needs to be used. 
3. `module list`: Show the modules that are currently loaded.
4. `which`: Shows the full path of shell commands. E.g. `which ls` 
5. `<command> --help`: Provides a description of the usage and function of a command. E.g. `ls --help`

### Home Folder

While most files you will use in `/projects` or `/scratch` are shared between machines, the `/home` folders on each machine local. This means **anything in your home folder on machine X will not be available on machine Y**. Your code, data, writing, and figures should therefore be kept in `/projects`, `/scratch`, etc. This is particularly important for the queue, because when your job is sent to another node of the cluster, it won't be able to see any of the files **you** can see in your home folder!

This means you will need to manage two things (aside from any other configuration things you are interested in):

.bashrc
-------
This file contains your custom module loads, shortcuts, and paths that you have manually defined. They could be copied between machines manually, or symlinked to a 'master' `.bashrc` you put in `/projects/${USER}/`:

    rm ~/.bashrc
    ln -s ~/.bashrc /projects/${USER}/.bashrc

Note that if you symlink it to `/projects` and the network goes down, you won't be able to log in any longer.

.ssh/
-----
This folder controls your remote access. Your old `.ssh/` file is now in `/home` on kimsrv, which is now the master `.ssh/` folder. This will be rsynced across machines automatically. Therefore, to change your `.ssh/` folder, modify the one found on kimsrv.

