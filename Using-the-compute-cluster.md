A compute cluster is a just a pile of computers set up to allow you to easily run processes on them. In the TIGR lab we have access to several different clusters: 

- The CAMH Specialised Computing Centre (SCC): a cluster of about ~20 nodes.
- The TIGR Lab cluster: a cluster made up from our workstations, and the cluster itself is managed by the Grid Engine software. About ~160 cores. 
- U of T's SciNet: a massive cluster of upwards of 3000 nodes, each with 16 hyperthreaded cores. There is also a GPU cluster, and high memory cluster, and others. For more info, see [the SciNet wiki](https://wiki.scinet.utoronto.ca/wiki/index.php/SciNet_User_Support_Library)

## CAMH Specialised Computing Centre (SCC)

For more info and to get a user account, visit: http://info2.camh.net/scc/index.php/Users_Guide

To access the SCC from the Research Imaging Centre network: 
 - login via: `login.scc.camh.net`
 - fila transfer via: `ftp.scc.camh.net`

## TIGR Lab Cluster

### Monitoring job status
- Use `qstat` to see the status of your jobs. 
- Use `qstat -u'*'` to see the status of everyone's jobs. 
- Use `qtop` from the `SGE-extras` module to see an updating display of job status. 
- Use `qdel` to delete your jobs (e.g. `qdel '*'` to delete all jobs, or `qdel 193295` to delete the job with ID 193295)
- Look at the following log file on `mrsdti`: `/var/spool/gridengine/qmaster/messages`. It should have log entries for jobs that are failing. 

### Disabling/enabling computers from the queue
If you need your workstation in order to do local, intensive processing you can remove it from the queue so that jobs are scheduled on it: 

    $ qmod -d main.q@computername    (e.g. qmod -d main.q@davinci.kimel.ric)

And enable it like so: 

    $ qmod -e main.q@computername

### Submitting a job to the queue
- `qsub` is your friend. Use it like so: 

   ```sh 
   qsub -V -cwd <command>     # where <command> is your command line to run
   ```
   There are many many options for `qsub`, check the `man` page for details. 
- A more friendly way of submitting jobs is available from the `SGE-extras` module: 

   ```sh
    sge_batch <command>
   ```

### Submitting many jobs at once
- Use a for-loop to submit many individual jobs. e.g.:

   ```sh
   for i in {0..100}; do 
      sge_batch process_subject $i
   done
   ```
- Use an "array job", which is a single job that has as many parts as you have commands. 
   1. Create a file with all of your commands in it, one per line:

      ```sh
      for i in {0..100}; do 
         echo process_subject $i       # echo the command
      done > commands.txt              # save all commands in a file
      ```
   2. Use `sge_submit_array` from the `SGE-extras` module to submit an single job that runs those commands: 

        ```sh
        sge_submit_array commands.txt
        ```

### Submitting jobs that use lots of memory

When using `qsub`, `sge_batch`, or `sge_submit_array`, use the `-l` option, like so: 

```sh
qsub -V -cwd -l mem_free=8G,virtual_free=8G <command>
```

Set `mem_free` and `virtual_free` to whatever your maximum expected memory consumption will be. Be generous. 

### Submitting jobs that use more than one process
When using `qsub`, `sge_batch`, or `sge_submit_array`, use the `-pe` option, like so: 

```sh
qsub -V -cwd -pe per_node 8 <command>
```

In the example above, we've requested 8 cores per job.
