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
