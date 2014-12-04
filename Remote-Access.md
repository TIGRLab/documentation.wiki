1. On the computer you want to connect remotely with, generate an SSH key pair with the command: 

    ```bash
    $ ssh-keygen   # fine to accept the defaults
    ```
2. Next you'll authorize your public key with your TIGR lab account. Your public key is in `$HOME/.ssh/id_rsa.pub`. Email yourself that file, or copy it on a USB key, etc. Once you have it copied on your TIGR workstation, do the following to authorize it: 

    ```sh
    $ ssh-copy-id -i /path/to/your/id_rsa.pub kimsrv
    ```
3. You should now be able to log in remotely from your computer. Ask one of us techie people for the hostname to ssh to. (We don't want to advertise that here. `:D`)