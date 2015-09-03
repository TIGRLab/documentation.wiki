**Submitting Jobs**

`sge_batch` is a tool used to submit a bunch of jobs through `qsub`, the submission system for Sun Grid Engine's (SGE) scheduler system. It lives in the `SGE-extras` module. 

    module load SGE-extras/1.0

In the simplest case (each job uses less than 4 GB of ram and you don't care about logs):

    sge_batch some_command -l option1 -o option2

**Logging**

`sge_batch` can combine `STDOUT` and `STDERR` logs with the `-k` flag. Specify the output with the `-o` flag.

        sge_batch -k -o somelog.log some_command -l option1 -o option2

**Requesting Resources**

In order to prevent your *super important science* from not freezing all of the other computers, we've set a 4 GB / job limit on the queue. This means that unless you specifically ask for more than 4 GB of RAM, your job will be [KILLed](https://www.youtube.com/watch?v=68DBxTm4ULs) automatically.

You can overcome this with the `-l` flag and some options (`-l` is used to pass a large number of options to `qsub`... [see -l in the qsub MAN page](http://gridscheduler.sourceforge.net/htmlman/htmlman1/qsub.html)). The options to set are `mem_free`, `h_vmem`, and `virtual_free`. As an example, let's say we want 12 gigabytes of RAM for a particular job. The correct command would be:

    sge_batch -l mem_free=20,h_vmem=20G,virtual_free=20G some_command -l option1 -o option2


A compute cluster is a just a pile of computers set up to allow you to easily run processes on them. In the TIGR lab we have access to several different clusters: 

- *The CAMH Specialised Computing Centre (SCC)*: a cluster of about ~20 nodes, ~400 cores.
- *The TIGR Lab cluster*: a cluster made up from our workstations. About 15 nodes, ~160 cores. 
- *U of T's SciNet*: a massive cluster of upwards of 3000 nodes, each with 16 cores. There is also a GPU cluster, and high memory cluster, and others. For more info, see [the SciNet wiki](https://wiki.scinet.utoronto.ca/wiki/index.php/SciNet_User_Support_Library)

**CAMH Specialised Computing Centre (SCC)**
For more info and to get a user account, visit: http://info2.camh.net/scc/index.php/Users_Guide

To access the SCC from the Research Imaging Centre network: 
 - login via: `login.scc.camh.net`
 - fila transfer via: `ftp.scc.camh.net`

**TIGR Lab Cluster**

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

### Submitting jobs that use more than one process
When using `qsub`, `sge_batch`, or `sge_submit_array`, use the `-pe` option, like so: 

```sh
qsub -V -cwd -pe per_node 8 <command>
```

In the example above, we've requested 8 cores per job.

**Submitting Jobs**

`sge_batch` is a tool used to submit a bunch of jobs through `qsub`, the submission system for Sun Grid Engine's (SGE) scheduler system. It lives in the `SGE-extras` module. 

    module load SGE-extras/1.0

In the simplest case (each job uses less than 4 GB of ram and you don't care about logs):

    sge_batch some_command -l option1 -o option2

**Logging**

`sge_batch` can combine `STDOUT` and `STDERR` logs with the `-k` flag. Specify the output with the `-o` flag.

        sge_batch -k -o somelog.log some_command -l option1 -o option2

**Requesting Resources**

In order to prevent your *super important science* from not freezing all of the other computers, we've set a 4 GB / job limit on the queue. This means that unless you specifically ask for more than 4 GB of RAM, your job will be [KILLed](https://www.youtube.com/watch?v=68DBxTm4ULs) automatically.

You can overcome this with the `-l` flag and some options (`-l` is used to pass a large number of options to `qsub`... [see -l in the qsub MAN page](http://gridscheduler.sourceforge.net/htmlman/htmlman1/qsub.html)). The options to set are `mem_free`, `h_vmem`, and `virtual_free`. As an example, let's say we want 12 gigabytes of RAM for a particular job. The correct command would be:

    sge_batch -l mem_free=20,h_vmem=20G,virtual_free=20G some_command -l option1 -o option2

