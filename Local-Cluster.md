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
