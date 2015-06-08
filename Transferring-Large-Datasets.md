In short: don't. 

At least, don't do it from the Research Imaging Centre (RIC) network. The RIC network should not be used to transfer (in or out) datasets more than 100-200GB in a day. 

Instead, transfer via the SCC. 

For example, to copy data to SciNet via the SCC:

```sh
# First, create an empty folder on the SCC 
jp@tigrlab:~$ ssh scc mkdir mnt

# Mount the folder of interest (e.g. /projects/jp)
# The port 9876 can be any number between 1024-66535
jp@tigrlab:~$ ssh -R 9876:localhost:22 scc sshfs jp@localhost:/projects/jp mnt -p 9876

# From a separate terminal, connect to SciNet datamover node
jp@tigrlab:~$ ssh scinet
jp@scinet-login:~$ ssh datamover1

# from the Scinet datamover node, rsync your data from the scc
jp@scinet-datamover:~$ rsync -az scc:mnt/myproject /scratch/.../ 
```