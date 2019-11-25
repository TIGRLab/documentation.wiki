This page will tell you how our file system is organized and where to find some of the more important things you might need as a lab member.

## How our files and folders are organized
  + `/projects`: This folder is backed up nightly and is accessible from all our computers. Every user in the lab has their own folder with the same name as their account. Put your important code/data there. 
  + `/scratch`: This folder is NOT backed up but is also accessible from all our computers. Like with projects, every user has their own folder here. This is a good place for working files that can easily be regenerated if they get deleted by accident. Once you know your work is good enough to backup, move it to `/projects`
  + `/home/${USERNAME}`: Your home folder, which is **unique on each machine**. While your `/projects` or `/scratch` are shared between machines the `/home` folders on each machine are local to that machine. This means **anything in your home folder on machine X will not be available on machine Y**. Your code, data, writing, and figures should therefore be kept in `/projects` or `/scratch`. This is particularly important for the queue because when your job is sent to another node of the cluster it won't be able to see any of the files **you** can see in your home folder and your job will fail!
  + `/archive/data`: Contains data from past and current studies that the lab manages. See [Data Organization](https://github.com/TIGRLab/documentation/wiki/Data-Organization) and [Data Naming](https://github.com/TIGRLab/documentation/wiki/Data-Naming) for information on how the data is organized (in great detail!) if you would like to know more. 
  + `/external`: Contains data from publicly-available data sets. The subfolder `admindocs` holds all of the access documents for our public data sets. Some of our public data sets have been moved to Scinet. If this is the case there will be a readme file left behind in their folder indicating how to find them.
  + '/archive/resources': This contains a folder of atlases, a folder of some of our clinical data and a guide to using our MRS analysis pipeline

## Our modules
Most people will not need this part but if you want to see our module files or see examples of module files (for instance if you're trying to make a private module) you can find them at `/opt/quarantine/modules/`. Our SCC modules can be found at `/KIMEL/quarantine/modules/`

## Printing
Our printer is outside room 101 (Colin / Erin's office). Its name is km-bizhub-368. All our workstations are automatically configured to print here without requiring your CAMH credentials. If you print from a CAMH computer, however, you may need to find this printer in the list of available ones and log in with your CAMH account (NOT your tigrlab account)