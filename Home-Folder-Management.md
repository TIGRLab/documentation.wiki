Previously, network issues would lead to our computers being unusable. This was due to our `/home` folders being networked: if the internet was down the, the `/home` folder would be missing. This is a problem, because the very core of the Ubuntu OS depends on the home folder's presence.

** Your old `/home` folder is now in `/projects/${USER}/home`. **

To get around this, we have make the `/home` folders on each machine local. This means **anything in your home folder on machine X will not be available on machine Y**. Your code, data, writing, and figures should therefore be kept in `/projects`, `/scratch`, etc.

This means you will need to manage two things (aside from any other configuration things you are interested in):

.bashrc
-------
This file contains your custom module loads, shortcuts, and paths that you have manually defined. They could be copied between machines manually, or symlinked to a 'master' `.bashrc` you put in `/projects/${USER}/home/`:

    rm ~/.bashrc
    ln -s ~/.bashrc /projects/${USER}/home/.bashrc

Note that if you symlink it to `/projects` and the network goes down, you won't be able to log in any longer.

.ssh/
-----
This folder controls your remote access. Your old `.ssh/` file is now in `/home` on kimsrv, which is now the master `.ssh/` folder. This will be rsynced across machines automatically. Therefore, to change your `.ssh/` folder, modify the one found on kimsrv.

