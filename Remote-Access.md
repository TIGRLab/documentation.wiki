SSH Access
----------
1. On the computer you want to connect remotely with (e.g. your laptop, home computer, etc), generate an SSH key pair with the command: 

    ```bash
    $ ssh-keygen  
    ```
   You'll be prompted to enter a location for the key and a passphrase. Just press enter and accept the defaults. 
2. Next you'll authorize your public key with your TIGR lab account. Your public key is in `$HOME/.ssh/id_rsa.pub`. Email yourself that file, or copy it on a USB key, etc. Once you have it copied on your TIGR workstation, do the following to authorize it: 

    ```sh
    $ scp ~/Downloads/id_rsa.pub kimsrv:.    # assuming the file went into your Downloads folder
    $ ssh kimsrv "cat id_rsa.pub >> ~/.ssh/authorized_keys"
    ```
3. You should now be able to log in remotely from your computer. Ask one of us techie people for the hostname to ssh to. (We don't want to advertise that here. `:D`)

Remote access for journal articles (SOCKS proxy)
------------------------------------------------
Wouldn't it be nice if you could access journal articles at home, in the same way you do from the university? In this part we'll use the SSH connection to the lab as a route for web traffic. To do this we'll need to a) tell SSH to act as a "web proxy", and b) tell your browser to use the SSH web proxy. 

1. Make an ssh connection to lab, but this time use the option `-D 5048` when you call ssh, e.g. `ssh -D 5048 hostname`. The -D option tells SSH to run a proxy on port 5048. 

2. In your browser, configure it to use a SOCKS proxy on host `localhost` and port `5048`. 

Search "ssh socks proxy <your browser name>" for more detailed instructions, for instance: 

> http://www.cs.columbia.edu/crf/howto/ssh-tunnel-web.html

Remote Desktop Access using X2GO
--------------------------------
All workstations are configured for remote desktop access using [x2go](http://x2go.org). This will allow you to easily use GUI programs from home (and is generally faster than plain x-forwarding a la `ssh -X bob@compukewl.ca`).

**Logging in from inside the RIC network**

If you are already in the lab, do the following:

+ In your x2go client, use the host name `[hostname].kimel.ric`. 
+ Set the session type to `XFCE`. 
+ Use your TIGR lab username for login and password. 

**Logging in from the outside**

From outside, we need to use a 'proxy server' to first connect to the login node (`kimsrv`), and then from there connect to your X2GO server running on the workstation of your choice. Remember, the login node is a WEAKLING and if you run any jobs on it everyone will cry.

This assumes you already have passwordless ssh setup to kimsrv on your machine. If you don't, [set it up!](https://github.com/TIGRLab/documentation/wiki/Remote-Access#ssh-access).

Crucially, `kimsrv` will ALSO need passwordless access to the target workstation you want to access (e.g., the computer you sit at). To do this, generate an RSA key on kimsrv for your user, and copy the `id_rsa.pub` information into `authorized_keys` on the workstation you want to use. Or, do this for *all* the workstations (if you want to be a true player).

Finally:

+ Download an X2GO client: http://wiki.x2go.org/doku.php/doc:installation:x2goclient
+ Click the 'new session' button on the top left corner (looks like a page with a star inside).
+ Everything we need to configure is on the 'session' tab.
+ Turn on 'try auto login' and 'use proxy server'.
+ For server: use the workstation you want to connect to `[hostname].kimel.ric`.
+ For server: login is your username and SSH port is `22`.
+ For proxy: type is SSH. Host is `da55.pet.utoronto.ca` and port is `993`.
+ For proxy: turn on 'same login as on X2Go Server' and 'SSH Agent or default SSH key'.
+ Session type is XFCE.

If you did all of this correctly, you should be able to connect directly to your workstation from home using X2Go without entering any passwords.